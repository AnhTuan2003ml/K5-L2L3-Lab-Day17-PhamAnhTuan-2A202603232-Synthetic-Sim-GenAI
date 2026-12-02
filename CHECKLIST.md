# Checklist

**Mở 08:00 ngày 01/12/2026 · Đóng 12:00 ngày 02/12/2026.**

## Chuẩn bị
- [x] Fork repo (public), clone, `pip install -r requirements.txt`
- [x] Đọc `SCENARIO.md`

## Phần 1 · CARLA (50 điểm)
- [x] Đủ 30 ảnh, mỗi ảnh có **Hiện trạng**, **Nhận xét nhãn** và **Cần cải thiện kịch bản**
- [x] Nhận xét riêng theo từng ảnh, có đối chiếu với kịch bản S-01
- [x] Tổng kết cả lô: 3 vấn đề lặp lại, tình huống còn thiếu, đề xuất lần chạy sau

## Phần 2 · Ảnh AI (50 điểm)
- [x] 24 ảnh trong `ai_images/`, đủ 5 nhóm: G1 có 8 ảnh, G2–G5 mỗi nhóm 4 ảnh; g1_05–g1_08 thể hiện trẻ bị xe buýt che một phần
- [x] Gán box `person`, `car`, `bus`; có `ai_images/boxes.xml`
- [x] `report/ai_images.md`: model, prompt, số ảnh sinh và giữ, lỗi thường gặp, so với CARLA

## Nộp
- [x] `git push`, kiểm tra nhánh `main` trên GitHub có đủ 24 ảnh, hai báo cáo, XML và prompt
- [x] Repo **public**, không đưa token, mật khẩu hoặc thông tin cá nhân mới vào bài; ảnh AI là dữ liệu tổng hợp
- [ ] Dán link repo lên LMS trước hạn
