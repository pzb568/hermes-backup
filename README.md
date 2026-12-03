# Hermes 加密备份

- `hermes-backup.enc`：tar.gz 压缩包，用 AES-256-CBC 加密（密钥由口令经 PBKDF2-HMAC-SHA256 派生，20 万轮）
- `hermes-backup.enc.sha256`：密文的 SHA-256 校验值，用来确认文件没有损坏
- 压缩包里有两个目录：`hermes_home/`（Hermes 的数据目录原样内容）和 `launcher/`（hermes.env、app.py、cf_workers.txt）

## 在任意 Linux / macOS / Termux 上恢复（需要 curl、openssl、tar）

```bash
export GH_TOKEN=能读本仓库的令牌
export BACKUP_PASSPHRASE=你的备份口令
mkdir -p ~/hermes-restore && cd ~/hermes-restore
curl -fsSL -H "Authorization: Bearer $GH_TOKEN" -H "Accept: application/vnd.github.raw" \
  "https://api.github.com/repos/pzb568/hermes-backup/contents/hermes-backup.enc" -o b.enc
curl -fsSL -H "Authorization: Bearer $GH_TOKEN" -H "Accept: application/vnd.github.raw" \
  "https://api.github.com/repos/pzb568/hermes-backup/contents/hermes-backup.enc.sha256" -o b.sha256
echo "$(cat b.sha256)  b.enc" | sha256sum -c -        # macOS 用：shasum -a 256 -c
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -md sha256 -pass env:BACKUP_PASSPHRASE -in b.enc | tar xz
```

解出 `hermes_home/` 和 `launcher/` 之后：

- **用原来的启动脚本（Pterodactyl）：** 只需上传 app.py，写一个只有 BACKUP_GH_REPO、GH_SYNC_TOKEN、BACKUP_PASSPHRASE 和 RESTORE=1 的 hermes.env，启动一次，脚本会自动完成。
- **正常安装的 Hermes：** `cp -a hermes_home/. ~/.hermes/`（数据目录以你的安装为准），再检查 config.yaml 里有没有写死的旧路径（如 /home/container/...）。
- 口令丢了无法解密，请另外保存。
