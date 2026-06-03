# Hướng dẫn Deploy/Update LeoServerSocketGo trên Server Linux

Áp dụng cho server Ubuntu/Debian, có user SSH `deployer` đã tồn tại.

Khi dùng `manager.sh`, lưu ý:
- User `deployer` là user để đăng nhập SSH, upload file và chạy `sudo`.
- Service mặc định chạy bằng system user `socketservergo`. Script sẽ tự tạo user này nếu chưa có.
- Thư mục cài đặt thật của app là `/opt/socketservergo`, không phải thư mục upload của `deployer`.

Nếu muốn service chạy trực tiếp bằng user `deployer` thay vì user `socketservergo`, sửa dòng này trong `manager.sh` trước khi chạy `install`:
```bash
APP_NAME="deployer"
```

Giữ nguyên:
```bash
SERVICE_NAME="socketservergo"
INSTALL_DIR="/opt/socketservergo"
```

Khi đó `/opt/socketservergo` sẽ được phân quyền cho `deployer:deployer`. Nếu không có yêu cầu đặc biệt, nên giữ mặc định `APP_NAME="socketservergo"` để tách user SSH và user chạy service.

Nếu server đã cài sẵn dịch vụ `socketservergo` qua `deploy/linux/manager.sh`, đường dẫn mặc định là:

- Service systemd: `socketservergo`
- Thư mục cài: `/opt/socketservergo`
- Binary chạy: `/opt/socketservergo/socketservergo`
- File env: `/opt/socketservergo/.env`
- Logs: `/opt/socketservergo/logs/`
- Logs systemd: `journalctl -u socketservergo`

---

## A. Triển khai

Luồng nhanh nhất:
1. Tạo thư mục deploy tạm bằng user `deployer`.
2. Download GitHub Release `.tar.gz`.
3. Giải nén release và đổi binary `socketservergo` thành `socket-server-linux-amd64`.
4. Chạy `manager.sh setup/install/start`.
5. Sửa `/opt/socketservergo/.env`.
6. Mở firewall và kiểm tra `/health`.

### 1. Tạo thư mục deploy tạm bằng user `deployer`

```bash
ssh deployer@<server-ip>
mkdir -p ~/socketservergo-upload
chmod 700 ~/socketservergo-upload
exit
```

### 2. Download GitHub Release và đổi tên binary

Đổi `VERSION` đúng với tag release cần cài:

```bash
ssh deployer@<server-ip>
cd ~/socketservergo-upload

VERSION="v2.0.0"
REPO="vudt95/ServerSocketGoRelease"

curl -fL -o socketservergo-release.tar.gz \
  "https://github.com/${REPO}/releases/download/${VERSION}/LeoServerSocketGo_${VERSION}_linux_amd64.tar.gz"

tar -xzf socketservergo-release.tar.gz
mv -f socketservergo socket-server-linux-amd64
chmod +x manager.sh socket-server-linux-amd64
ls -lh
```

Release đang đóng gói 3 file chính:
- `socketservergo`: binary Linux, sau khi tải về đổi tên thành `socket-server-linux-amd64`.
- `manager.sh`: script cài đặt/quản lý systemd service.
- `.env.example`: cấu hình mẫu để tham khảo.

User `deployer` cần có quyền `sudo`. Kiểm tra nhanh bằng `sudo -v`. Nếu lệnh này báo user không có quyền sudo, cần đăng nhập bằng root hoặc user admin rồi cấp quyền `sudo usermod -aG sudo deployer`, sau đó đăng xuất SSH và đăng nhập lại.

### 3. Cài package nền tảng

Chạy một lần trên server:
```bash
cd ~/socketservergo-upload
sudo ./manager.sh setup
```

Lệnh này chỉ cài các package cần cho vận hành/check như `ca-certificates`, `curl`, `tar`.

### 4. Cài service lần đầu

```bash
cd ~/socketservergo-upload
sudo ./manager.sh install ./socket-server-linux-amd64
```

Script sẽ tự làm các việc sau:
1. Tạo system user theo `APP_NAME` nếu chưa có (mặc định là `socketservergo`; nếu đổi thành `deployer` thì dùng user `deployer` có sẵn).
2. Tạo `/opt/socketservergo` và `/opt/socketservergo/logs`.
3. Copy binary thành `/opt/socketservergo/socketservergo`.
4. Tạo `/opt/socketservergo/.env` nếu file này chưa tồn tại.
5. Set owner theo `APP_NAME` cho `/opt/socketservergo`.
6. Ghi systemd service tại `/etc/systemd/system/socketservergo.service`.
7. Chạy `systemctl daemon-reload` và `systemctl enable socketservergo`.

Kiểm tra các file đã được tạo:
```bash
sudo ls -lah /opt/socketservergo
sudo systemctl status socketservergo --no-pager
```

### 5. Cấu hình `.env`

Mở file cấu hình:
```bash
sudo nano /opt/socketservergo/.env
```

Cấu hình gợi ý:
```env
SERVER_PORT=8023
SERVER_HOST=0.0.0.0
LOG_DIRECTORY=logs
LOG_MAX_SIZE_MB=20
LOG_RETENTION_DAYS=7
LOG_LEVEL=info
MAX_CONNECTIONS=5000
CONNECTION_TIMEOUT=30
RATE_LIMIT_ENABLED=true
RATE_LIMIT_REQUESTS_PER_MINUTE=120
ALLOWED_ORIGINS=*
BROADCAST_TOKEN=
ADMIN_TOKEN=
```

Nếu cần bật trang admin, tạo token mạnh rồi điền vào `ADMIN_TOKEN`:
```bash
openssl rand -hex 32
```

Sau khi sửa `.env`, restart service:
```bash
sudo ./manager.sh restart
```

### 6. Start service và kiểm tra

```bash
cd ~/socketservergo-upload
sudo ./manager.sh start
sudo ./manager.sh status
sudo ./manager.sh health
sudo ./manager.sh logs 100
```

Kiểm tra trực tiếp:
```bash
curl -fsS http://127.0.0.1:8023/health
```

### 7. Mở firewall

Nếu server dùng UFW:
```bash
sudo apt-get install -y ufw
sudo ufw allow OpenSSH
sudo ufw allow 8023/tcp
sudo ufw enable
sudo ufw status verbose
```

Khuyến nghị bảo mật hơn nếu chỉ một server/backend nội bộ cần gọi vào port 8023:
```bash
sudo ufw allow from <ip-tin-cay> to any port 8023 proto tcp
```

Nếu dùng cloud firewall như AWS Security Group, DigitalOcean Firewall, Google Cloud Firewall hoặc firewall của nhà cung cấp VPS, cần mở thêm TCP port `8023` trên dashboard của nhà cung cấp.

### 8. Update thủ công lần sau

Tải release mới hơn, giải nén và đổi tên binary:
```bash
cd ~/socketservergo-upload

VERSION="v2.0.1"
REPO="vudt95/ServerSocketGoRelease"

curl -fL -o socketservergo-release.tar.gz \
  "https://github.com/${REPO}/releases/download/${VERSION}/LeoServerSocketGo_${VERSION}_linux_amd64.tar.gz"

tar -xzf socketservergo-release.tar.gz
mv -f socketservergo socket-server-linux-amd64
chmod +x manager.sh socket-server-linux-amd64
```

Backup binary đang chạy rồi deploy bản mới:
```bash
cd ~/socketservergo-upload
sudo cp /opt/socketservergo/socketservergo /opt/socketservergo/socketservergo.bak.$(date +%Y%m%d-%H%M%S)
sudo ./manager.sh deploy ./socket-server-linux-amd64
sudo ./manager.sh health
```

`deploy` sẽ cài lại binary, giữ nguyên `/opt/socketservergo/.env` nếu file đã tồn tại, restart service và chạy check.

### 9. Rollback nhanh

Liệt kê backup:
```bash
sudo ls -lh /opt/socketservergo/socketservergo.bak.*
```

Rollback về một bản backup:
```bash
sudo systemctl stop socketservergo
sudo cp /opt/socketservergo/socketservergo.bak.<timestamp> /opt/socketservergo/socketservergo
sudo chmod 755 /opt/socketservergo/socketservergo
sudo chown socketservergo:socketservergo /opt/socketservergo/socketservergo
sudo systemctl start socketservergo
sudo ./manager.sh health
```

Nếu đã đổi `APP_NAME="deployer"` thì thay dòng `chown` bằng:
```bash
sudo chown deployer:deployer /opt/socketservergo/socketservergo
```

### 10. Checklist nhanh sau deploy

```bash
sudo systemctl is-enabled socketservergo
sudo systemctl is-active socketservergo
sudo ./manager.sh health
sudo ss -lntp | grep 8023
sudo ufw status verbose
```

---

Các biến quan trọng:
| Biến | Ý nghĩa |
|---|---|
| `SERVER_PORT` | Cổng HTTP/Socket.IO (mặc định 8023) |
| `LOG_DIRECTORY` | Thư mục log (tương đối → `/opt/socketservergo/logs`) |
| `LOG_MAX_SIZE_MB` | Kích thước tối đa mỗi file log trước khi rotate |
| `LOG_RETENTION_DAYS` | Số ngày giữ log trước khi tự xoá |
| `RATE_LIMIT_REQUESTS_PER_MINUTE` | Giới hạn rate limit |
| `ALLOWED_ORIGINS` | CORS origin (`*` cho phép tất cả) |
| `BROADCAST_TOKEN` | Token Bearer truy cập `/internal/broadcast`. **Để trống = không yêu cầu auth cho broadcast.** |
| `ADMIN_TOKEN` | Token Bearer truy cập `/admin` & `/api/*`. **Để trống = vô hiệu hoá trang admin.** |

## B. Trang Admin (Monitor + Logs)

URL: `http://<server-ip>:8023/admin`

Đăng nhập bằng giá trị `ADMIN_TOKEN`. Chức năng:
- **Monitor**: trạng thái server, uptime, số kết nối, metrics (auto refresh 5s).
- **Logs**: liệt kê / xem (tail) / sửa / xoá file log.
- **Config**: xem cấu hình runtime.

API trực tiếp (đính kèm header `Authorization: Bearer <token>`):
```bash
TOKEN="<ADMIN_TOKEN>"
HOST="http://127.0.0.1:8023"

curl -H "Authorization: Bearer $TOKEN" $HOST/api/monitor
curl -H "Authorization: Bearer $TOKEN" $HOST/api/logs
curl -H "Authorization: Bearer $TOKEN" "$HOST/api/logs?name=leoserver_2026-05-06.log&tail=1"
curl -X DELETE -H "Authorization: Bearer $TOKEN" "$HOST/api/logs?name=leoserver_2026-05-06.log"
```

**Khuyến nghị bảo mật:**
- Đặt `ADMIN_TOKEN` đủ mạnh: `openssl rand -hex 32`.
- Đặt `BROADCAST_TOKEN` đủ mạnh nếu backend gọi `/internal/broadcast`.
- Không expose port 8023 ra Internet trực tiếp. Đặt sau Nginx + HTTPS hoặc giới hạn firewall:
  ```bash
  sudo ufw allow from <ip-tin-cậy> to any port 8023 proto tcp
  ```

## C. Rollback nhanh

Trước khi update, backup binary cũ:
```bash
sudo cp /opt/socketservergo/socketservergo /opt/socketservergo/socketservergo.bak
```

Khi cần rollback:
```bash
sudo systemctl stop socketservergo
sudo cp /opt/socketservergo/socketservergo.bak /opt/socketservergo/socketservergo
sudo systemctl start socketservergo
sudo ./deploy/linux/manager.sh status
```

## D. Các lệnh manager.sh hữu ích

| Lệnh | Mô tả |
|---|---|
| `sudo ./manager.sh setup` | Cài gói phụ thuộc (lần đầu) |
| `sudo ./manager.sh install <bin>` | Cài lần đầu (tạo user + service) |
| `sudo ./manager.sh deploy <bin>` | Update binary + restart + check |
| `sudo ./manager.sh start/stop/restart` | Quản lý service |
| `sudo ./manager.sh status` | Xem trạng thái systemd |
| `sudo ./manager.sh logs [n]` | Xem n dòng log journald (mặc định 200) |
| `sudo ./manager.sh health` | Curl `/health` |
| `sudo ./manager.sh check` | Kiểm tra binary, service file, health |
| `sudo ./manager.sh uninstall` | Gỡ hoàn toàn (xoá `/opt/socketservergo`) |

## E. Troubleshooting

**Service không start:**
```bash
journalctl -u socketservergo -n 200 --no-pager
sudo /opt/socketservergo/socketservergo       # chạy trực tiếp xem lỗi
```

**Cổng đã bị chiếm:**
```bash
sudo ss -lntp | grep 8023
```

**Permission denied trên log:**
```bash
sudo chown -R socketservergo:socketservergo /opt/socketservergo
```

**Trang `/admin` trả 503:** chưa set `ADMIN_TOKEN` trong `/opt/socketservergo/.env` → set rồi `restart`.

**Trang `/admin` trả 401:** sai token (kiểm tra lại giá trị trong `.env`, để ý khoảng trắng cuối dòng).
