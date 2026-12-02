# Ảnh sinh bằng AI

## Công cụ và nguồn gốc

- Công cụ: **OpenAI image_gen tích hợp trong Codex**, ngày 02/12/2026. Công cụ không trả phiên bản model, seed, số bước hay CFG; không gán những thông số không biết cho kết quả.
- Sinh từng ảnh bằng prompt riêng, không dùng ảnh fallback của đề, không cắt collage thành nhiều ảnh. Giữ PNG gốc **1672×941 px**.
- **21 yêu cầu sinh**, gồm **1 yêu cầu bị từ chối ở bước đầu ra**, không trả ảnh. **20 ảnh sinh thành công, giữ 20, loại 0 ảnh đã nhận**. Lần thất bại không tính như một ảnh đã sinh rồi loại.
- Rà soát trực quan và gán nhãn với sự hỗ trợ của trợ lý AI trong phiên làm bài. Đây là dữ liệu tổng hợp, không phải ảnh camera thực địa.

## Prompt và phân nhóm

Toàn bộ **20 prompt thực tế**, ánh xạ đúng tên ảnh, lưu tại [ai_images/prompts.json](../ai_images/prompts.json). Mỗi prompt yêu cầu một ảnh dashcam đơn, khung ngang, người và xe có hình học tự nhiên, không collage, không vẽ nhãn vào ảnh. Bảng sau tóm tắt các biến thể; JSON chứa nguyên văn prompt.

| Nhóm | File | Nội dung và biến thể |
|---|---|---|
| G1 · Trẻ em gần xe buýt đỗ | g1_01.png–g1_04.png | Phố dân cư Việt Nam; minibus trắng, vàng, trắng-xanh, xanh; đồng phục/ba lô; đổi phía đỗ và thời điểm. Ảnh 01 là pha trẻ còn đứng cạnh xe trên vỉa hè; ảnh 02–04 là pha bước ra gần vạch sang đường. |
| G2 · Đêm mưa, người băng qua | g2_01.png–g2_04.png | Hà Nội ban đêm/đầu tối, mưa và phản chiếu; hai người cầm ô trước taxi/bus, một người cầm ô, người mặc áo mưa, hai người trước minibus. |
| G3 · Ngõ hẹp ban ngày | g3_01.png–g3_04.png | Ngõ dân cư, cửa hàng, tường vàng cũ, ngõ bê tông; xe đỗ hai phía; nhiều người ở các khoảng cách, có người bị xe hoặc người khác che. |
| G4 · Sương mù/ngược sáng | g4_01.png–g4_04.png | Thị trấn miền núi sương dày, ngoại ô sương xám, nắng thấp ngược sáng, đường làng bình minh có sương; đều có bus, car và person. |
| G5 · Giờ tan tầm | g5_01.png–g5_04.png | Phố đông chiều muộn, đại lộ ùn xe, phố chợ, nút giao gần tối; xe buýt, hàng ô tô che nhau, người đi bộ và người lái xe hai bánh. |

G1 được điều chỉnh sang cảnh an toàn gần vạch sang đường sau lần gọi đầu thất bại. Ảnh 01 chưa thể hiện bước ra, nên giữ như pha trước sự kiện; một ảnh tĩnh cũng không chứng minh diễn biến trước/sau hay vận tốc.

## Quy tắc gán nhãn

File nộp: [ai_images/boxes.xml](../ai_images/boxes.xml), **CVAT for images 1.1**, task `Day17-ai-images`.

Kết quả kiểm tra: **164 box** gồm **97 person, 52 car, 15 bus**; **95 box** có `occluded=1`. Cả 20 tên ảnh và kích thước khớp XML, mọi box trong biên và đủ ngưỡng kích thước. Bộ đọc cũng từ chối các mẫu kiểm tra box vượt biên, sai lớp và thiếu ảnh. Đã mở lại thành công đủ 20 ảnh bằng lệnh dưới đây.

- `person`: người đi bộ và người lái xe hai bánh; không gán box cho xe máy/xe đạp. Bóng người sau kính xe không xác định là người đi bộ/người lái hai bánh không đưa vào nhóm này.
- `car`: ô tô con, van, xe tải; `bus`: xe buýt và xe khách/minibus chở khách.
- Box sát phần cơ thể/thân xe **nhìn thấy**, gồm gương xe khi nhìn rõ; không suy diễn phần sau vật cản, không gộp hai người. Ô và túi rời không dùng để kéo rộng box người.
- Bật `occluded` khi vật bị vật khác che, kể cả người chỉ còn lộ phần trên. Sương, bóng tối và ngược sáng tự thân không phải che khuất hình học. Vật chạm biên ảnh có `truncated`.
- Bỏ qua vật có một cạnh phần nhìn thấy nhỏ hơn khoảng 20 px ở độ phân giải gốc; không phóng box để đạt ngưỡng. Chi tiết xa không đủ chắc chắn để phân biệt người với xe được bỏ qua.
- Rà lại ảnh phủ box và kiểm tra bằng `simkit.cvat.parse_xml`, sau đó mở lại bằng công cụ của repo. Kiểm tra cấu trúc XML không thay thế nhìn ảnh.

## Nhận xét ảnh đã giữ

| Nhóm | Điểm đạt và hạn chế |
|---|---|
| G1 | Nhà dân, cây, dây điện, xe đỗ quen thuộc tại Việt Nam. Ảnh 02–04 có trẻ gần vạch qua đường; độ che còn nhẹ, có ảnh đã thấy gần toàn thân. Cần thêm pha chỉ lộ đầu/vai để bù ca khó của CARLA. |
| G2 | Mưa, giọt nước, mặt đường phản sáng rõ hơn CARLA; có ô/áo mưa. Ánh sáng đôi chỗ có cảm giác dàn dựng; người xa và tay cầm ô khó phân biệt. Ảnh 04 là đầu tối, chưa tối sâu như 01–03. |
| G3 | Xe đỗ lấn đường đi bộ; người có nhiều độ sâu và che khuất. Ảnh 03 có người sau xe bên phải; ảnh 04 có người bị người trước che gần hết. Cần tránh gộp phần cơ thể nhỏ vào người gần camera. |
| G4 | Sương giảm tương phản theo khoảng cách; hai ảnh còn lại có nắng thấp và lóa. Không thể suy ra tầm nhìn theo mét hay giá trị fog; đây không phải mô hình cảm biến được hiệu chuẩn. |
| G5 | Hàng xe, bus, người chen nhau tạo nhiều box che khuất. Chi tiết xa, người sau kính, gương và biển số nhập nhằng; số người/xe thực tế không luôn đúng số đã yêu cầu trong prompt. |

Lỗi thường gặp là chữ/biển số và chi tiết xa thiếu nhất quán, tay/chân bị che khó xác định, phản chiếu đôi lúc quá sạch, bố cục thiên về ảnh minh họa đẹp. Không phát hiện ảnh trả về bị hỏng nặng đến mức phải loại cả ảnh theo tiêu chí đề; vẫn ghi các hạn chế trên, không coi hình đẹp là bằng chứng đúng vật lý.

## So với CARLA

Ảnh AI bổ sung bối cảnh Việt Nam, trẻ em, ngõ hẹp, mưa rõ, sương/ngược sáng và phố đông. Ngoại hình người, nhà cửa, xe và thời tiết đa dạng hơn lô CARLA đang review.

CARLA có instance mask, lớp và visibility từ mô phỏng. Ảnh AI chỉ có RGB và box đã rà; không có ground truth 3D, depth, visibility định lượng hay chuỗi thời gian nhất quán. Prompt không kiểm soát chính xác khoảng cách, vận tốc và che khuất. Bộ 20 ảnh phục vụ thực hành và thăm dò đa dạng; chưa có thí nghiệm chứng minh tăng độ chính xác trên ảnh thực.

## Mở lại để kiểm tra

Từ repo, dùng môi trường đã cài `requirements.txt`:

```powershell
.venv/Scripts/python -X utf8 scripts/label_ai.py --resume ai_images/boxes.xml
```

Mở `out/label_ai.html` để xem và sửa từng box. Không đổi tên hoặc thêm/bớt ảnh sau khi chốt XML nếu chưa cập nhật nhãn tương ứng.
