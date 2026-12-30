<p align="center"><img src="images/banner-vi.png" alt="Plugin Zalo cho Hermes"></p>

# Showcase: Plugin Zalo cho Hermes

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Nối tài khoản Zalo cá nhân với Hermes Agent qua sidecar Node.js cục bộ.

Tải về: [PowerPoint](hermes-zalo-plugin-vi.pptx) · [PDF](hermes-zalo-plugin-vi.pdf)

## Giúp nhóm nhỏ làm được gì

| Trước đây | Với dự án này |
| --- | --- |
| Khách nhắn Zalo khi không ai trực | Agent trả lời, hoặc chuyển việc cho chủ tài khoản |
| Nhắc việc trong nhóm phụ thuộc vào trí nhớ của ai đó | Bot đăng nhắc đúng giờ và tag đúng người |
| Báo giá phải soạn bằng Office rồi mới gửi | Agent tạo tệp PDF, PowerPoint, Excel và gửi luôn |

## Chức năng chính

<img src="images/features-vi.png" alt="Chat riêng và nhóm; Bốn chế độ chat; Persona theo nhóm; Nhắc hẹn và bản tin; Tạo tệp; Chăm sóc liên hệ">

## Đường đi của một tin nhắn

<img src="images/flow-vi.png" alt="Zalo → Sidecar → Adapter → Hermes → Phản hồi">

## Kho gồm những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| adapter.py và các module Python | Adapter nền tảng, công cụ, nhắc hẹn, tạo tệp |
| sidecar/ | Tiến trình Node.js với zca-js và quy ước media |
| plugin.yaml | Khai báo plugin và biến môi trường |
| tests/, sidecar/*.test.js | Test Python và Node.js chạy trong CI |
| .env.example | Mẫu thiết lập để chép |

## Kết nối lần đầu

1. Clone vào ~/.hermes/plugins và cài gói cho sidecar
2. Điền Zalo UID của chủ tài khoản vào .env
3. Khởi động lại Hermes và quét mã QR bằng tài khoản phụ

```bash
# clone this repository into ~/.hermes/plugins first
cd ~/.hermes/plugins/hermes-zalo-plugin/sidecar
npm ci || npm install

cd .. && cp .env.example .env
# set ZALO_PERSONAL_OWNER_UID, restart Hermes,
# then scan the QR code with the Zalo app
```

## Rủi ro bạn chấp nhận

- **API không chính thức.** Zalo có thể thay đổi bất cứ lúc nào và có thể khoá tài khoản
- **Nhắn hàng loạt có rủi ro.** Hạn mức ngày giúp giảm rủi ro, không loại bỏ được rủi ro
- **Phải tuân thủ luật dữ liệu cá nhân.** Bạn chịu trách nhiệm về sự đồng ý khi quét nhóm hoặc nhắn tin

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hermes-zalo-plugin-vi.pdf)
