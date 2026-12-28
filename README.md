# Wescomplie (thử nghiệm)

App Android riêng để chạy Resident Evil Requiem bản Switch 2 (`0400A58024718000`, bản v0) trên AYN Odin 3 (Adreno 830) và AYN Thor (Adreno 740).
App đã mở được trên Odin 3, chưa chạy thử game. Không kèm game, key, firmware hay shader của game.

## Bản này gồm gì

- Nền: nhánh RE9 của Nackquack/asterwake (đã vào chơi được trên Adreno 830), khóa ở một commit cố định.
- Lấy từ PRAGMATA Android Lab: `PrimitiveId` cho mesh shader chạy qua compute. Thor cần phần này vì driver Turnip không có mesh shader.
- Logo là của WEIRDSTORE.VN, không thuộc giấy phép GPL của mã nguồn.
- Sửa thêm: chỉ đổi pixel shader nào thật sự đọc `PrimitiveId`; thêm mẫu và bài kiểm tra.

## Build APK trên GitHub

1. Tạo một repo mới trên GitHub, để **Public** (repo Private có giới hạn phút build).
2. Đưa toàn bộ thư mục này lên, gồm cả thư mục ẩn `.github`.
3. Mở tab **Actions**, chọn **Build Wescomplie APK**, bấm **Run workflow**.
4. Khi xong, tải `wescomplie-apk` ở cuối trang của lần chạy đó.

## Chạy trên máy

1. Cài APK. App tên "Wescomplie", mã `dev.nxnative.android.wescomplie`, không đụng tới app khác.
2. Cấu hình cho RE9 đã có sẵn trong app, không cần chép file.
3. Trong app, chọn driver Turnip đúng với GPU: Adreno 8xx cho Odin 3, Adreno 7xx cho Thor (file zip AdrenoTools). Đừng dùng driver gốc Qualcomm ở lần thử đầu.
4. **Add game**, chọn bản dump RE9 của bạn, rồi **Prepare**. Có khoảng 74.000 shader nên bước này rất lâu: cắm sạc và để máy mát.
5. Bật **Settings › Debug logs**, bấm **Play**. Sau đó vào ⋯ › **Storage › Share log** để lấy log.

## Xem gì trong log

- `output built-in 7`: phần PrimitiveId chưa có hiệu lực (sai APK).
- `is not drawn through compute`: còn mesh shader khác chưa hỗ trợ.
- `mesh geometry was lost`: vùng nhớ mesh quá nhỏ.
- `GPU hang`: ghi lại số frame và cảnh đang chơi.

## Giấy phép

APK theo GPL-3.0-or-later. Nếu chia sẻ APK, phải kèm mã nguồn (artifact `wescomplie-source`) và ghi công:
Asterwake (Link-248), Nackquack, PRAGMATA Android Lab (sefaydwn), Banana Native, nxnative (seedds), Hokkaido (pavelgajdo), Ryujinx.
