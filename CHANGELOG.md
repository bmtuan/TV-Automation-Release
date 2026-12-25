# Changelog

## v1.5.2 — 2026-12-25

- chore: bỏ dòng "Báo cáo số liệu" khỏi Nhật ký (v1.5.2)
  Tab Nhật ký không còn ghi mỗi lần gửi số liệu lên Licensify Hub; việc gửi số liệu không đổi.

## v1.5.1 — 2026-12-24

- fix: không còn bật cửa sổ cmd khi chạy ffmpeg/ffprobe (v1.5.1)
  Backend chạy không có console nên mỗi ffmpeg/ffprobe con bị Windows cấp một cửa sổ riêng; nay spawn với CREATE_NO_WINDOW.

## v1.5.0 — 2026-12-23

- Cập nhật tự động kiểu mới: ứng dụng tự kiểm tra bản mới, tải, cài đặt rồi khởi động lại. Trong Cài đặt chỉ cần bấm "Tải và cài đặt".
- Bản cập nhật được ký số, ứng dụng chỉ cài bản có chữ ký hợp lệ.
