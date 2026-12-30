<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Plugin Zalo cho Hermes: Nối tài khoản Zalo cá nhân với Hermes Agent qua sidecar Node.js cục bộ"></p>

# Plugin Zalo cho Hermes

[English](README.md) · **Tiếng Việt**

Plugin nền tảng cho [Hermes Agent](https://hermes-agent.nousresearch.com), đọc và gửi tin nhắn từ **tài khoản Zalo cá nhân**. Plugin dùng `zca-js`, một Zalo Web API **không chính thức**. Zalo có thể hạn chế hoặc khoá tài khoản dùng cách này, vì vậy hãy nối tài khoản phụ, không dùng tài khoản chính.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hermes-zalo-plugin-vi.pptx), [PDF](docs/presentation/hermes-zalo-plugin-vi.pdf)

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Zalo → Sidecar → Adapter → Hermes → Phản hồi"></p>

## Cảnh báo quan trọng

- Dự án dùng **API Zalo không chính thức**.
- Hãy dùng **tài khoản Zalo phụ**, không dùng tài khoản chính.
- Kết bạn nhiều hoặc nhắn tin hàng loạt có thể khiến tài khoản bị hạn chế hoặc khoá.
- Bạn tự chịu trách nhiệm khi sử dụng. Hãy tuân thủ Điều khoản sử dụng của Zalo và quy định về dữ liệu cá nhân.

## Tính năng

* Nhận và gửi tin nhắn Zalo cá nhân và nhóm; ảnh, file, sticker, reaction, trạng thái "đang nhập".
* Chế độ chat linh hoạt: `active` / `mention_only` / `listen_only` / `mute` - đổi bằng lệnh `/bot` hoặc nói tự nhiên.
* Persona riêng cho từng nhóm (nhiệm vụ + phong cách), persona chung cho câu hỏi "em là ai".
* Cảnh báo từ khoá trong nhóm, daily digest 8h sáng về DM của chủ.
* Nhắc hẹn động (Osin-style): nhiều mốc giờ, nấc thang nhắc lại, soạn tin bằng LLM toolless + template dự phòng.
* Phễu marketing: quét thành viên nhóm từ link `zalo.me/g/...`, tra SĐT → UID, kết bạn, nhắn tin AI cá nhân hoá, đồng bộ Google Sheet CRM.
* Tạo và gửi file HTML, PDF, PowerPoint, Excel; gửi ảnh có tự động downscale.
* Chào nhóm tự động khi bot được thêm vào; tự động chấp nhận lời mời kết bạn (trong hạn mức ngày).
* Tự nhắn lại khi có cuộc gọi nhỡ; mode bảo trì (`/bot baotri`) thông báo khách tự động.
* eKYC link cũ (`tino.vn/ekyc/...`, `*.hitechcloud.vn/api/vneidekyc/ekyc/...`) tự chuyển sang Zalo mini-app.

## Cài đặt

1. Clone plugin vào thư mục plugin của Hermes:
   ```bash
   git clone https://github.com/hitechcloudvn/hermes-zalo-plugin.git ~/.hermes/plugins/hermes-zalo-plugin
   ```
2. Cài dependencies cho sidecar:
   ```bash
   cd ~/.hermes/plugins/hermes-zalo-plugin/sidecar
   npm ci || npm install
   ```
3. (Tùy chọn) Cài thêm package Python: `google-api-python-client`, `google-auth` (Google Sheet); `Pillow` (downscale ảnh).
4. Copy `.env.example` thành `.env` (hoặc khai báo trong cấu hình Hermes) rồi điền biến môi trường.
5. Khởi động lại Hermes. Lần đầu đăng nhập Zalo bằng QR Code (session lưu tại `ZALO_PERSONAL_SESSION_DIR`).
6. Thiết lập `ZALO_PERSONAL_OWNER_UID` - chỉ UID này được toàn quyền điều khiển bot.

## Cấu hình

Biến môi trường (xem thêm `.env.example`):

| Biến | Bắt buộc | Mặc định | Mô tả |
|---|---|---|---|
| `ZALO_PERSONAL_OWNER_UID` | có | - | Zalo UID của chủ tài khoản (người điều khiển bot). Chỉ user này được toàn quyền. |
| `ZALO_PERSONAL_OWNER_USER_ID` | | = `OWNER_UID` | Hermes user_id để map identity/memory. |
| `ZALO_PERSONAL_ALLOWED_USERS` | | - | Danh sách Zalo UID khác (phẩy ngăn cách) cũng được phép chat. |
| `ZALO_PERSONAL_SIDECAR_PORT` | | `3838` | Port sidecar Node.js (127.0.0.1). |
| `ZALO_PERSONAL_PROXY` | | - | Proxy cho sidecar (`http://user:pass@host:port` hoặc `socks5://...`). Khuyến nghị proxy dân cư cùng quốc gia với số Zalo. |
| `ZALO_PERSONAL_SESSION_DIR` | | `/opt/data/zalo` | Thư mục lưu session + dữ liệu. PHẢI giống nhau cho cả sidecar Node và adapter Python. |
| `ZALO_PERSONAL_MAX_CONCURRENT_DOWNLOADS` | | `4` | Số lượt tải media đồng thời tối đa của sidecar. |
| `HITECHCLOUD_LANDING_BRIDGE_URL` | | `https://mcp.hitechcloud.vn/tools/landing_upload_image` | Endpoint upload ảnh Zalo → landing (server-to-server). |
| `HITECHCLOUD_LANDING_BRIDGE_KEY` | | - | Key riêng chỉ được gọi `landing_upload_image`. Chỉ đọc từ env, không log, không đưa qua model. |
| `ZALO_PERSONAL_GROUP_GREETING` | | `true` | Tự chào cả nhóm khi bot được thêm vào (mỗi group 1 lần). |
| `ZALO_PERSONAL_AUTO_FRIEND_ON_DM` | | `true` | Người lạ DM → tự gửi lời mời kết bạn (dùng chung hạn mức `daily_friend_cap`). |
| `ZALO_PERSONAL_AUTO_FRIEND_MSG` | | `Mình kết bạn để tiện hỗ trợ nhé!` | Lời nhắn kèm lời mời kết bạn tự động. |
| `ZALO_PERSONAL_NAME_TRIGGERS` | | - | Tên gọi kích hoạt bot trong nhóm (phẩy ngăn cách, vd `ông bụt,bụt`) - không cần @tag. |
| `ZALO_OWNER_NICKNAME` | | `sếp` | Cách bot xưng hô với chủ. |
| `ZALO_OWNER_NAME` | | - | Tên thật của chủ cần CHE nếu bot lỡ nhắc. Bỏ trống = không che. |
| `GOOGLE_TOKEN_PATH` | | - | Đường dẫn `google_token.json` (OAuth Google) để bật xuất Google Sheet. |
| `ZALO_PERSONAL_HOME_THREAD` | | - | Thread/chat ID mặc định để cron/notification đẩy về. |
| `ZALO_IMAGE_URL_ALLOWED_HOSTS` | | `mcp.hitechcloud.vn` | Host cho phép khi `zalo_send_image` tải ảnh từ `image_url` (phẩy ngăn cách). Chống SSRF. Nếu set, PHẢI tự kèm `mcp.hitechcloud.vn` nếu vẫn cần gửi QR. |

## Công cụ (Tools)

Bot đăng ký 52 công cụ cho agent. Chú ý: công cụ marketing/quét/kết bạn chỉ dùng cho mục đích hợp pháp, có hạn mức ngày để tránh khoá tài khoản.

| Công cụ | Mô tả |
|---|---|
| `zalo_groups_list` | Liệt kê nhóm bot đã tham gia (group_id, số thành viên, hoạt động gần nhất, shared_session_id). |
| `zalo_set_chat_mode` | Owner-only: đổi mode hành vi của bot cho một chat. |
| `zalo_get_chat_mode` | Xem mode + cài đặt hiện tại của một chat. |
| `zalo_set_digest` | Owner-only: bật/tắt daily digest (tổng hợp 8h sáng) cho một chat. |
| `zalo_set_persona` | Owner-only: cập nhật persona (tên, giới thiệu, tính cách) của bot. |
| `zalo_get_persona` | Xem persona hiện tại của bot. |
| `zalo_reset_persona` | Owner-only: khôi phục persona mặc định. |
| `zalo_set_chat_persona` | Owner-only: set nhiệm vụ + phong cách riêng cho từng group/chat. |
| `zalo_get_chat_persona` | Owner-only: xem persona riêng + persona hiệu lực của một chat. |
| `zalo_group_summary` | Lấy tin nhắn gần đây của nhóm (qua shared session) để tóm tắt / hỏi đáp. |
| `zalo_react` | Thả reaction vào tin nhắn gần nhất trong chat hiện tại. |
| `zalo_send_sticker` | Gửi sticker hợp ngữ cảnh (keyword = từ khoá cảm xúc). |
| `zalo_set_reactions` | Owner-only: bật/tắt thả reaction ở một chat. |
| `zalo_add_keyword_alert` | Owner-only: đăng ký cảnh báo theo từ khoá trong nhóm. |
| `zalo_list_keyword_alerts` | Liệt kê các luật cảnh báo từ khoá. |
| `zalo_remove_keyword_alert` | Owner-only: xoá một luật cảnh báo từ khoá. |
| `zalo_toggle_keyword_alert` | Owner-only: bật/tắt luật cảnh báo mà không xoá. |
| `zalo_list_products` | Liệt kê catalog sản phẩm cho sales mode (owner-only). |
| `zalo_add_product` | Thêm/cập nhật 1 sản phẩm vào catalog (owner-only). |
| `zalo_update_product` | Cập nhật từng phần 1 sản phẩm (owner-only). |
| `zalo_remove_product` | Xoá 1 sản phẩm khỏi catalog (owner-only). |
| `zalo_update_sales_rules` | Cập nhật quy tắc an toàn sales mode (cooldown, quota, avoid keyword). |
| `zalo_record_sales_pitch` | Ghi nhận vừa gửi 1 pitch để cập nhật cooldown + quota ngày. |
| `zalo_sales_quota` | Xem trạng thái sales quota của một nhóm (còn pitch được không, vì sao). |
| `zalo_send_html` | Owner-only: tạo file HTML từ nội dung và gửi vào chat Zalo. |
| `zalo_send_pdf` | Render HTML → PDF (WeasyPrint) rồi gửi vào chat (báo giá, hợp đồng, brochure). |
| `zalo_send_file` | Gửi thẳng file có sẵn (docx, zip, mp3…) từ URL công khai vào chat. |
| `zalo_send_pptx` | Tạo PowerPoint từ spec slides rồi gửi vào chat Zalo. |
| `zalo_send_xlsx` | Tạo Excel từ spec sheets/rows rồi gửi vào chat Zalo. |
| `zalo_send_image` | Gửi ảnh cho khách - ưu tiên `image_url` nội bộ, adapter tự tải (không phình context). |
| `zalo_escalate_to_owner` | Báo sếp qua DM Zalo khi bí / khách cần người thật (có cooldown chống spam). |
| `zalo_friend_add` | Kết bạn với một người (gửi lời mời kết bạn). |
| `zalo_friend_accept` | Chấp nhận lời mời kết bạn từ một uid. |
| `zalo_friend_sync` | Đối chiếu danh bạ - đánh dấu lead đã chấp nhận kết bạn. |
| `zalo_send_dm` | Nhắn tin trực tiếp cho một người, kèm nhiều ảnh nếu cần. |
| `zalo_scan_group` | Quét thành viên nhóm theo link `zalo.me/g/...` (không cần tham gia; quét nền dàn trải ~24h). |
| `zalo_master_sheet` | Lấy link Google Sheet chung quản lý lead + đồng bộ trạng thái mới nhất. |
| `zalo_lookup_phones` | Tra danh sách SĐT → tài khoản Zalo (uid, tên) → tạo lead + Sheet. |
| `zalo_marketing_prepare` | Chuẩn bị đợt kết bạn/nhắn tin theo hạn mức ngày - trả lead + brief cho agent soạn nội dung. |
| `zalo_marketing_send` | Gửi đợt marketing đã soạn SAU KHI sếp duyệt (kèm ảnh tuỳ chọn). |
| `zalo_marketing_settings` | Xem/đổi hạn mức marketing, bật/tắt tự động chấp nhận kết bạn. |
| `zalo_campaign_report` | Báo cáo phễu marketing (đã quét → mời → đồng ý → đã nhắn). |
| `zalo_campaign_sync` | Đồng bộ Google Sheet của chiến dịch từ kho lead. |
| `zalo_create_poll` | Tạo poll (bình chọn) trong nhóm Zalo hiện tại. |
| `zalo_create_note` | Tạo ghi chú lên bảng tin nhóm Zalo (có thể ghim). |
| `zalo_create_reminder` | Tạo nhắc hẹn NATIVE trên Zalo - chỉ khi sếp nói rõ chữ "zalo". |
| `zalo_schedule_reminder` | Đặt lịch nhắc trong nhóm: tới giờ bot tự gửi tin nhắc, tag @người. |
| `zalo_board_action` | Thao tác bảng tin nhóm: list note/poll/reminder, poll_vote, poll_lock, note_edit… |
| `zalo_read_recent_image` | Lấy ảnh gần nhất khách gửi trong chat hiện tại (giữ 5 ảnh/chat). |
| `zalo_upload_recent_image_to_landing` | Đưa ảnh gần nhất khách gửi lên landing demo của hội thoại, trả `image_url` công khai. |
| `set_channel_active` | Owner-only: bật/tắt một kênh bot (vd `telegram-personal`). |
| `zalo_api_call` | Owner-only - power tool: gọi trực tiếp bất kỳ method zca-js nào. |

## Lệnh owner (`/bot`)

Chỉ chủ tài khoản (owner) dùng - nhắn trong DM hoặc trong nhóm mà bot tham gia:

| Lệnh | Tác dụng |
|---|---|
| `/bot status` | Xem trạng thái chat hiện tại (mode, daily_digest, chat_id). |
| `/bot mode <type>` | Đổi mode: `active` / `mention_only` / `listen_only` / `mute` / `default`. |
| `/bot modes` | Liệt kê các mode và ý nghĩa. |
| `/bot digest <on\|off>` | Bật/tắt daily digest cho chat này. |
| `/bot baotri` | Xem trạng thái mode bảo trì. |
| `/bot baotri <câu+giờ>` | BẬT bảo trì với câu thông báo tự gửi khách (vd `Bọn em bảo trì tới 15h30 hôm nay ạ`). |
| `/bot baotri on\|off` | Bật (câu mặc định) / tắt mode bảo trì. |
| `/bot help` | Hiện trợ giúp. |

Các mode chat:

| Mode | Hành vi |
|---|---|
| `active` | Bot phản hồi mọi tin trong chat (không cần tag). |
| `mention_only` | Chỉ phản hồi khi @mention hoặc reply tin của bot (mặc định). |
| `listen_only` | Đọc + lưu context, KHÔNG phản hồi. |
| `mute` | Bỏ qua hoàn toàn chat này. |
| `default` | Theo cấu hình global (`mention_only`). |

Ngoài ra owner có thể nói tự nhiên ("em theo dõi group này tích cực", "đừng phản hồi gì ở đây nữa") - bot tự đổi mode tương ứng.

## Nhắc hẹn (reminders)

* **Nhắc hẹn nhóm** (`zalo_schedule_reminder`): đặt nhiều mốc giờ (`fire_times`), tới giờ bot tự gửi tin nhắn nhắc và tag `@người`. Càng về sau mức nhắc càng mạnh (nấc thang theo lần nhắc).
* **Nhắc hẹn native** (`zalo_create_reminder`): tạo reminder trên bảng tin Zalo - chỉ dùng khi sếp nói rõ chữ "zalo".
* **Soạn tin nhắc** (`reminder_compose.py`): LLM toolless (không agent, không tool) soạn câu nhắc tiếng Việt; lỗi/rỗng → template dự phòng. Toàn bộ nội dung nhắc được xử lý như DỮ LIỆU người dùng (chống injection), `@All` / tag tên chủ bị gỡ ký hiệu `@` trước khi gửi.

## Pipeline media

* **Media đến**: sidecar tải streaming theo hợp đồng `media-contract.js` (giới hạn dung lượng, sniff magic bytes, không tin phần mở rộng file); cache tại `<session_dir>/media-cache/` với tên theo nội dung (`<stem>-<sha256[:12]>.<ext>`).
* **Gửi ảnh** (`zalo_send_image` + `image_url_fetch.py` + `image_resize.py`): chỉ tải ảnh từ host trong `ZALO_IMAGE_URL_ALLOWED_HOSTS` (chống SSRF), xác thực magic bytes, tự downscale cạnh dài về 1024 (mặc định) nếu có Pillow.
* **Bridge landing** (`landing_media_bridge.py`): ảnh khách gửi trong chat được đưa lên landing demo **server-to-server** qua `HITECHCLOUD_LANDING_BRIDGE_URL` + key riêng - KHÔNG chuyển base64 qua LLM. Đọc cache fail-closed: chặn path escape, symlink, file không phải ảnh, file quá lớn.
* **eKYC rewrite**: link eKYC cũ trong tin nhắn ra tự chuyển sang Zalo mini-app (token giữ nguyên ở path).

## Kiểm thử

```bash
# Python (pytest)
python -m pytest -q

# Sidecar Node.js (node:test)
cd sidecar && npm ci || npm install && node --test
```

## Giấy phép & Miễn trừ trách nhiệm

MIT, xem [LICENSE](LICENSE). © 2026 HiTechCloud.VN.

Phần mềm được cung cấp theo nguyên trạng ("AS IS"), không có bất kỳ cam kết hay bảo hành nào. Việc sử dụng API Zalo không chính thức có thể dẫn đến việc tài khoản bị hạn chế hoặc khóa. Người dùng tự chịu trách nhiệm; luôn tuân thủ Điều khoản sử dụng của Zalo và pháp luật hiện hành.

## Kho mã nguồn

[![CI](https://github.com/hitechcloudvn/hermes-zalo-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-zalo-plugin/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hermes-zalo-plugin/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-zalo-plugin/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/hermes-zalo-plugin>
- GitLab: <https://gitlab.com/hitechcloudvn/hermes-zalo-plugin>

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
