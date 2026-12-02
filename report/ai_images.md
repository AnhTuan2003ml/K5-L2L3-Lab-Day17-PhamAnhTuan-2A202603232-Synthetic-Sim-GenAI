# Ảnh sinh bằng AI

## Công cụ và nguồn gốc

Tôi dùng **OpenAI image_gen tích hợp trong Codex** vào ngày 02/12/2026 để sinh ảnh cho bài. Công cụ không trả phiên bản model, seed, số bước hay CFG, nên tôi không gán các thông số đó cho kết quả. Tôi gửi **21 yêu cầu**: **1 yêu cầu bị từ chối ngay ở bước đầu ra và không trả ảnh**, **20 ảnh được nhận, giữ đủ 20, loại 0 ảnh đã nhận**. Lần thất bại không tính là ảnh đã sinh rồi bị loại. Mỗi ảnh đi với một prompt riêng; tôi không dùng ảnh dự phòng của đề và không cắt ảnh ghép thành nhiều ảnh. Tôi giữ PNG gốc **1672×941 px**. Phần rà soát trực quan và gán nhãn tôi thực hiện với hỗ trợ của trợ lý AI trong phiên làm bài; đây là dữ liệu tổng hợp, không phải ảnh camera thực địa.

## Prompt và phân nhóm

Tôi lưu **20 prompt thực tế** ánh xạ đúng tên ảnh tại [ai_images/prompts.json](../ai_images/prompts.json). Mỗi prompt yêu cầu một ảnh dashcam đơn, khung ngang, người và xe có hình học tự nhiên, không ghép ảnh, không vẽ nhãn vào ảnh. Bảng dưới tóm tắt 5 nhóm, mỗi nhóm 4 ảnh; JSON giữ nguyên văn prompt.

| Nhóm | File | Nội dung và biến thể |
|---|---|---|
| G1 · Trẻ em gần xe buýt đỗ | g1_01.png–g1_04.png | Phố dân cư Việt Nam; minibus trắng, vàng, trắng-xanh, xanh; đồng phục/ba lô; đổi phía đỗ và thời điểm. |
| G2 · Đêm mưa, người băng qua | g2_01.png–g2_04.png | Hà Nội ban đêm/đầu tối, mưa và phản chiếu; hai người cầm ô trước taxi/bus, một người cầm ô, người mặc áo mưa, hai người trước minibus. |
| G3 · Ngõ hẹp ban ngày | g3_01.png–g3_04.png | Ngõ dân cư, cửa hàng, tường vàng cũ, ngõ bê tông; xe đỗ hai phía; nhiều người ở các khoảng cách, có người bị xe hoặc người khác che. |
| G4 · Sương mù/ngược sáng | g4_01.png–g4_04.png | Thị trấn miền núi sương dày, ngoại ô sương xám, nắng thấp ngược sáng, đường làng bình minh có sương; đều có bus, car và person. |
| G5 · Giờ tan tầm | g5_01.png–g5_04.png | Phố đông chiều muộn, đại lộ ùn xe, phố chợ, nút giao gần tối; xe buýt, hàng ô tô che nhau, người đi bộ và người lái xe hai bánh. |

Nhóm G1 còn hạn chế về mức độ che khuất: **g1_01** chỉ có trẻ đứng cạnh xe buýt trên vỉa hè, chưa bước ra; **g1_02–g1_04** trẻ đã gần như lộ toàn thân. Tôi giữ g1_01 như pha trước sự kiện, nhưng ảnh này chưa đáp ứng đầy đủ tình huống trẻ bước ra sau xe buýt. Cả nhóm còn thiếu pha chỉ lộ đầu hoặc vai.

## Cách tôi gán nhãn

File nộp là [ai_images/boxes.xml](../ai_images/boxes.xml), định dạng **CVAT for images 1.1**, tác vụ `Day17-ai-images`.

- Tôi chỉ gán `person` cho người đi bộ và người lái xe hai bánh; xe máy và xe đạp không có box riêng.
- `car` gồm ô tô con, van và xe tải; `bus` gồm xe buýt, xe khách và minibus. Vì vậy minibus ở g1_02 và g4_04 vào lớp bus, còn sedan ở g2_03 và g3_03 vào lớp car.
- Tôi đặt box sát phần nhìn thấy, gồm gương khi nhìn rõ, không suy diễn phần sau vật cản và không gộp hai người. Ở g5_04 có 23 box với 18 box `occluded=1` vì các lớp người/xe che nhau; ở g3_03 người sau sedan được đánh dấu occluded thay vì kéo box ra sau xe.
- Tôi bật `occluded=1` khi vật bị vật khác che, kể cả chỉ còn lộ phần trên. Sương, bóng tối và ngược sáng không tính là che hình học: g4_03 (nắng ngược) và g4_04 (sương) đều có 0 box occluded.
- Tôi đánh dấu `truncated` cho vật chạm biên ảnh, ví dụ bus và người ở g5_03, bus và người ở g5_04; box chỉ bao phần còn thấy.
- Tôi bỏ qua vật có một cạnh phần nhìn thấy nhỏ hơn khoảng 20 px ở độ phân giải gốc và không phóng box để đạt ngưỡng. Với g4_02, tôi giữ đúng 3 box cho bus xanh, sedan đỗ và người áo đỏ; không thêm box cho các mảng tối không đủ chắc chắn.
- Sau khi gán, tôi rà lại ảnh phủ box và kiểm tra bằng bộ đọc `simkit.cvat.parse_xml`; kiểm tra cấu trúc không thay cho việc nhìn ảnh.

## Nhận xét ảnh đã giữ

| Nhóm | Điểm đạt và hạn chế |
|---|---|
| G1 | Nhà dân, cây, dây điện, xe đỗ quen thuộc tại Việt Nam. g1_02–g1_04 có trẻ gần vạch qua đường nhưng đã lộ gần toàn thân; g1_01 chỉ đứng cạnh bus. Nhóm này thiếu pha chỉ lộ đầu/vai. |
| G2 | Mưa, giọt nước, mặt đường phản sáng rõ hơn CARLA; có ô/áo mưa. g2_04 là đầu tối, chưa tối sâu như g2_01–g2_03; tay cầm ô và người xa khó tách. |
| G3 | Xe đỗ lấn đường đi bộ; người có nhiều độ sâu và che khuất. g3_03 có người sau sedan; g3_04 có người bị người trước che gần hết. |
| G4 | Sương giảm tương phản theo khoảng cách; g4_03 nắng thấp ngược sáng, g4_04 sương vàng bình minh. Tôi không suy ra tầm nhìn theo mét hay giá trị sương vì đây không phải mô hình cảm biến được hiệu chuẩn. |
| G5 | Hàng xe, bus, người chen nhau tạo nhiều box che khuất; g5_01 có 21 box, g5_04 có 23 box. Chi tiết xa, người sau kính, gương và biển số nhập nhằng; số người/xe thực tế không luôn đúng số đã yêu cầu trong prompt. |

Ở g3_03 và g3_04, một số tay/chân bị che nên tôi chỉ gán theo phần nhìn thấy, không suy diễn hình dáng phía sau vật cản. Ở g5_01 và g5_04, chi tiết xa và người sau kính khó phân biệt. Tôi giữ đủ 20 ảnh sau khi rà soát, đồng thời ghi riêng hạn chế của G1 ở trên; tôi chưa kiểm chứng độ đúng vật lý của ảnh sinh.

## So với CARLA

Ảnh AI bổ sung bối cảnh Việt Nam, trẻ em, ngõ hẹp, mưa rõ, sương/ngược sáng và phố đông mà lô CARLA đang rà soát còn thiếu. CARLA có instance mask, lớp và visibility từ mô phỏng; ảnh AI chỉ có RGB và box tôi đã rà, không có dữ liệu gốc 3D, độ sâu, visibility định lượng hay chuỗi thời gian nhất quán. Prompt không kiểm soát chính xác khoảng cách, vận tốc và che khuất. Bộ 20 ảnh phục vụ thực hành và thăm dò đa dạng; tôi chưa có thí nghiệm chứng minh tăng độ chính xác trên ảnh thực.

## Kết quả kiểm tra

Bộ đọc XML đọc đủ 20 ảnh, đúng kích thước 1672×941, tổng **164 box**: **97 person, 52 car, 15 bus**, trong đó **95 box** có `occluded=1`. Tất cả box nằm trong biên ảnh và đủ ngưỡng kích thước; bộ đọc từ chối các mẫu kiểm tra box vượt biên, sai lớp và thiếu ảnh. Không có ảnh nào bị loại sau khi nhận.
