# Note list — Homelab / Deploy ôn luyện

Repo trống → dùng làm chỗ ôn các kỹ thuật đã setup trên server nhà (`222.252.2.160`).

Đánh dấu `[x]` khi tự làm lại / giải thích được cho người khác.

---

## A. Kiến trúc (nhớ trước khi làm kỹ thuật)

- [ ] Internet chỉ vào qua vài cổng router: `80`, `443`, `2222` (+ `3478` nếu cần Talk)
- [ ] Nginx là cửa HTTP(S); app Docker chỉ listen `127.0.0.1:PORT`
- [ ] Nhiều domain, 1 IP: phân bằng `server_name` trong Nginx
- [ ] Map thực tế:
  - `datvietthanh.space` → `:11000` (Nextcloud)
  - `vsensmedical.com` → `:7000` (web-vsen)
  - `web.marutek.space` → `:7100` (cla-web)

**Nguyên tắc:** không public Redis/Postgres/app port trực tiếp.

---

## B. Docker & port

- [ ] Phân biệt `0.0.0.0:PORT` (lộ ra ngoài nếu forward) vs `127.0.0.1:PORT` (chỉ local)
- [ ] Viết được `compose.yaml` bind localhost:
  ```yaml
  ports:
    - "127.0.0.1:7100:3000"
  ```
- [ ] Hiểu container nói chuyện nội bộ qua Docker network (`DB_HOST=pgsql`), không cần publish DB
- [ ] Kiểm tra bằng `ss -tln` và scan public IP
- [ ] Next.js production: `output: "standalone"` + multi-stage Dockerfile + `docker compose up -d --build`

---

## C. Nginx reverse proxy

- [ ] Tạo site trong `/etc/nginx/sites-available/` + symlink `sites-enabled/`
- [ ] `proxy_pass http://127.0.0.1:PORT`
- [ ] Header cần nhớ: `Host`, `X-Forwarded-Proto`, `X-Real-IP`, `X-Forwarded-For`, WebSocket (`Upgrade`/`Connection`)
- [ ] `nginx -t` rồi reload — không đoán mò
- [ ] Không sửa lung tung config Nextcloud khi thêm site mới

---

## D. DNS (Cloudflare)

- [ ] Nếu nameserver là Cloudflare → sửa DNS ở Cloudflare, không phải panel Hostinger (dù domain mua ở Hostinger)
- [ ] “Máy chủ tên miền con” ≠ subdomain web
- [ ] Tạo A record: Name `web` → `222.252.2.160`, Proxy **DNS only** lúc đầu
- [ ] Subdomain IP khác domain gốc **không ảnh hưởng** site gốc
- [ ] Check: `getent hosts web.marutek.space` / `dig +short ...`

---

## E. HTTPS (Certbot)

- [ ] `sudo certbot --nginx -d web.marutek.space --redirect`
- [ ] Biết cert nằm `/etc/letsencrypt/live/<domain>/`
- [ ] Biết có auto-renew; dry-run: `sudo certbot renew --dry-run`

---

## F. User `deploy` & quyền

- [ ] SSH key vào `~deploy/.ssh/authorized_keys`, SSH port `2222`
- [ ] `deploy` trong group `docker`
- [ ] Repo thuộc `deploy:deploy`; `safe.directory` nếu cần
- [ ] ACL để đi xuyên `/home/datvietthanh/Project/...` (`setfacl`)
- [ ] `/etc/sudoers.d/deploy` — **NOPASSWD chỉ** script deploy (không sudo all)
- [ ] `visudo -cf` trước khi tin sudoers

---

## G. Lệnh deploy ngắn

- [ ] `/usr/local/bin/deploy` map app → path + branch
- [ ] `cla-web` → branch **`beta`**; `web-vsen` → **`main`**
- [ ] Flow: `fetch` → `checkout` branch → `pull --ff-only` → chạy `deploy.sh` (build + smoke `curl`)
- [ ] Git pull bằng user owner (không pull bằng root để khỏi hỏng `.git`)
- [ ] Từ máy ngoài:
  ```bash
  ssh -p 2222 deploy@222.252.2.160 "deploy cla-web"
  ssh -p 2222 deploy@222.252.2.160 "deploy web-vsen"
  ```

---

## H. Checklist thêm 1 web mới

1. [ ] Docker bind `127.0.0.1:PORT`
2. [ ] Cloudflare A record subdomain → IP server
3. [ ] Nginx `server_name` + proxy
4. [ ] Certbot SSL
5. [ ] (Optional) thêm alias vào `deploy`
6. [ ] Verify site mới + Nextcloud vẫn sống

---

## I. Lệnh cứu hộ nhanh

```bash
docker ps -a
ss -tln
curl -I https://web.marutek.space
curl -I https://datvietthanh.space
deploy cla-web
docker logs -f cla-web
sudo nginx -t && sudo systemctl reload nginx
```

---

## J. Thuật ngữ (flashcard)

| Từ | Ý |
|----|---|
| Reverse proxy | Cửa HTTPS → app nội bộ |
| Bind `127.0.0.1` | Chỉ local gọi được |
| Port forward | Router map WAN→LAN |
| A record | Tên → IPv4 |
| DNS only / Proxied | Thẳng IP / qua Cloudflare |
| Certbot / ACME | Xin chứng chỉ Let's Encrypt |
| sudoers NOPASSWD | Sudo không hỏi pass (giới hạn lệnh) |
| ACL | Quyền từng user ngoài owner/group |
| Smoke test | `curl` sau deploy xem còn sống |

---

## K. Self-test (viết / nói lại không nhìn note)

1. Vì sao không publish Redis ra `0.0.0.0`?
2. Vì sao subdomain `web` trỏ IP khác vẫn không làm hỏng `marutek.space`?
3. Vì sao DNS Hostinger “không hoạt động” khi NS là Cloudflare?
4. Vì sao `git pull` trong `sudo deploy` phải chạy bằng user `deploy`?
5. Vẽ sơ đồ: Client → Router → Nginx → cla-web container.

---

*Nguồn thực hành: setup CLA + siết port + deploy trên server datvietthanh (2026-07).*
