# Blaze TTS — phiên bản tối thiểu (mobile)

`version.json` là phiên bản **tối thiểu** được phép chạy. App Blaze TTS (iOS / Android) đọc file này lúc mở và khi quay lại app sau 30 phút; thấp hơn ⇒ màn bắt buộc cập nhật.

- Chỉ nâng `ios.version` / `android.version` **sau khi** bản đó đã duyệt xong và tải được trên App Store / Google Play. Nâng sớm ⇒ người dùng bấm Cập nhật, store còn bản cũ, kẹt ở màn chặn.
- Hai nền tảng nâng riêng.
- So `major.minor.patch` theo số; không ghi build number.
- `notes`: ghi chú hiện trên màn cập nhật, mỗi dòng một ý (`vi`, `en`, `ja`, `ko`, `zh`, `es`, `pt`, `fr`, `de`, `id`, `hi`; thiếu thì `en`, rồi `vi`).
- Có hiệu lực sau tối đa ~5 phút (cache CDN của raw.githubusercontent).
