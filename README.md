# Hermes 备份与恢复

本仓库保存 Hermes Agent 的**加密备份**。仓库必须保持私有。

| 文件 | 说明 |
| --- | --- |
| `hermes-backup.enc` | 标准 `hermes backup` 生成的 zip，经 openssl（AES-256-CBC、PBKDF2、200000 次、SHA-256）加密 |
| `hermes-backup.enc.sha256` | 加密文件的 SHA-256，用来确认下载完整 |

备份里包含配置、密钥（`.env`、`auth.json`）、定时任务、记忆、技能和会话，不含 hermes-agent 程序本身。
没有备份口令就解不开，请把口令单独保管，不要写进仓库。

> 提交历史里还保留着旧格式备份（tar.gz，含 `hermes_home/` 和 `launcher/`）。
> 需要旧版时，在 GitHub 上打开 `hermes-backup.enc` 的历史记录，下载更早的版本，
> 解密后用 `tar xz` 解压，不是 `unzip`。

## 一、日常备份

在 Hermes 所在机器上运行 `backup_hermes.sh`：

```
bash backup_hermes.sh          # 立即备份一次
bash backup_hermes.sh daemon   # 每天北京时间 04:00 自动备份
```

脚本的流程：`hermes backup` 生成 zip，检查 zip 完整，加密，解密回读比对哈希，通过后覆盖本仓库里的两个文件。
配置写在 `~/.hermes-backup.env`（权限 600）：`BACKUP_GH_REPO`、`GH_TOKEN`、`BACKUP_PASSPHRASE`。

## 二、恢复步骤

**先备份，再恢复。** 恢复会覆盖现有配置，所以第一步永远是给当前状态留一份。

### 1. 先备份当前状态

```
hermes backup -o ~/pre-restore.zip
```

新装、还没有任何数据时，这一步也要做，几秒钟就好。

### 2. 停掉正在运行的网关

```
ps -ef | grep -i "[g]ateway run" | cut -c1-60
kill 进程号
```

有些容器环境不允许 `pkill`，用 `kill 进程号`。再确认一次没有残留进程。

### 3. 下载并解密备份

下载 `hermes-backup.enc` 和 `hermes-backup.enc.sha256`（私有仓库需要令牌，令牌用隐藏输入设置，不要写进命令历史）：

```
read -rsp "GH token: " GH_TOKEN; echo; export GH_TOKEN
read -rsp "备份口令: " BACKUP_PASSPHRASE; echo; export BACKUP_PASSPHRASE
mkdir -p ~/hermes-restore && cd ~/hermes-restore
for f in hermes-backup.enc hermes-backup.enc.sha256; do
  curl -fsSL -H "Authorization: Bearer $GH_TOKEN" -H "Accept: application/vnd.github.raw" \
    "https://api.github.com/repos/pzb568/hermes-backup/contents/$f" -o "$f"
done
echo "$(cat hermes-backup.enc.sha256)  hermes-backup.enc" | sha256sum -c -
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -md sha256 -pass env:BACKUP_PASSPHRASE \
  -in hermes-backup.enc -out hermes-backup.zip
```

- 下载返回 `401`：令牌是空的、过期了，或者没有这个仓库的 Contents 读取权限。
- 解密报 `bad decrypt`：口令不对。

### 4. 解压并检查结构

```
mkdir -p ~/hermes-restore/unpacked
unzip -q hermes-backup.zip -d ~/hermes-restore/unpacked
ls -a ~/hermes-restore/unpacked | head -30
```

确认里面是 `config.yaml`、`cron/`、`memories/`、`skills/` 这类文件，对应 `~/.hermes` 下的内容。
如果它们在一层子目录里，下一步的源路径要写到那一层。

### 5. 恢复到 `~/.hermes`

```
cp -a ~/hermes-restore/unpacked/. ~/.hermes/
diff -rq ~/hermes-restore/unpacked ~/.hermes | grep -v "^Only in /root/.hermes"
```

`diff` 没有输出就说明恢复完整。SSH 不稳时分条执行，一条命令跑完再跑下一条，复制被中断的话重新执行即可，可以重复。

### 6. 修正路径

```
grep -n "/home/container" ~/.hermes/config.yaml
```

配置里写死的旧路径要改成现在的路径。常见的是 MCP 服务器的程序路径。

### 7. 重新安装不在备份里的东西

- **github-mcp-server 程序**：从官方发布页下载 Linux 版（`github-mcp-server_Linux_x86_64.tar.gz`，ARM 机器用 `arm64`），
  放到 `~/.hermes/bin/`，并把 `config.yaml` 里的路径指向它。
- **分析用的 Python 包**（用 Hermes 自带的 Python 安装，路径在 `~/.hermes/tools/python-*/bin/python3`）：
  `akshare pandas-ta httpx beautifulsoup4 lxml feedparser trafilatura psutil pypdf pdfplumber openpyxl "numpy==2.2.6"`
  （`numpy==2.2.6` 是因为 pandas-ta 依赖的 numba 不支持更高版本）。
- `watch_sites.txt` 之类的自定义文件如果不在备份里，需要重新放。

### 8. 文件系统不支持 SQLite WAL 时

症状：启动失败，日志里有 `sqlite3.OperationalError: disk I/O error`。
有些容器的 overlay 文件系统不支持 WAL 的共享内存。处理方法：

1. 在 `~/.hermes/config.yaml` 末尾加上：
   ```
   database:
     journal_mode: delete
   ```
2. 如果恢复来的数据库（`kanban.db`、`cron/executions.db`）文件头仍是 WAL，且没有残留的非空 `-wal` 文件，
   先备份这个文件，再把文件头第 18、19 字节从 `2` 改成 `1`，并删除空的 `-wal`、`-shm`。
3. 失败启动时新建的空 `state.db` 可以改名挪开，让 Hermes 重新创建。

### 9. 启动并验证

```
cd ~ && nohup setsid hermes gateway run > ~/gateway.log 2>&1 &
```

- 同一个机器人只能有一个实例在轮询。Telegram 报 `Conflict: terminated by other getUpdates request`，
  说明还有别的进程或别的设备在用同一个令牌。
- 主机负载很高时，首次启动会慢，需要重装依赖，等几分钟。
- 给每个平台（Telegram、微信、QQ）发一条消息，确认有回复。
- `hermes cron list` 确认定时任务都在。

### 10. 清理

确认一切正常后，删除明文的恢复目录：

```
rm -rf ~/hermes-restore
```

`~/pre-restore.zip` 同样含有密钥，确认用不到了就一并删除。

## 三、需要你自己重新做的事

- 微信可能需要重新扫码登录。
- Cloudflare Tunnel 令牌、GitHub 令牌、备份口令只要泄露过就应该更换，更换后更新对应的配置。
- 容器重启后网关不会自动启动，需要再运行一次第 9 步的命令。
