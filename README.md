# Wescomplie

Dành cho AYN Thor có RAM từ 12 GB trở lên.

## Chạy trên máy

1. Cài APK trong mục [Releases](https://github.com/whynot4444/re9-thor/releases). App tên "Wescomplie", mã `dev.nxnative.android.wescomplie`, không đụng tới app khác.
2. Cấu hình cho RE9 đã có sẵn trong app, không cần chép file.
3. Trong app, chọn driver Turnip cho Adreno 7xx (file zip AdrenoTools). Đừng dùng driver gốc Qualcomm ở lần thử đầu.
4. **Add game**, chọn bản dump RE9 của bạn, rồi **Prepare**. Có khoảng 74.000 shader nên bước này rất lâu: cắm sạc và để máy mát.
5. Bật **Settings › Debug logs**, bấm **Play**. Sau đó vào ⋯ › **Storage › Share log** để lấy log.

## Xem gì trong log

- `output built-in 7`: phần PrimitiveId chưa có hiệu lực (sai APK).
- `is not drawn through compute`: còn mesh shader khác chưa hỗ trợ.
- `mesh geometry was lost`: vùng nhớ mesh quá nhỏ.
- `GPU hang`: ghi lại số frame và cảnh đang chơi.

## Giấy phép

APK theo GPL-3.0-or-later. Nếu chia sẻ APK, phải kèm mã nguồn (`wescomplie-source`) và ghi công: Asterwake (Link-248), Nackquack, PRAGMATA Android Lab (sefaydwn), Banana Native, nxnative (seedds), Hokkaido (pavelgajdo), Ryujinx.
