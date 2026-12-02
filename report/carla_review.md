# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

Ghi chú chung: mọi giá trị số mới trong mục “Cần cải thiện kịch bản” (khoảng cách, thời gian spawn, cường độ mưa, góc yaw…) chỉ là đề xuất, chưa đo từ ảnh. Góc yaw được hiểu là tương đối so với trục đường; lô không có giá trị yaw nền đo được nên không khẳng định góc hiện tại.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh đúng khung S-01 với đường rộng thoáng, tòa nhà cam bên trái, xe buýt nằm ngang giữa khung và người đi bộ ở nửa phải; trời chập tối, mặt đường phản chiếu nhưng không thấy vệt mưa rõ nên không thể xác nhận mưa 42 từ ảnh.
- Nhận xét nhãn: Bus id1 [224,73,579,242] vis 0,986 và person id3 [528,208,42,128] vis 1,000; mask bám đường biên, box bus rộng 579 px có thể gồm khoảng trống nền hai bên thân xe, còn 11 car và 3 person có bbox null/vis 0, tức không thấy pixel nào trong khung hiện tại (có thể nằm ngoài tầm nhìn hoặc bị che), không phải bỏ sót nhãn.
- Cần cải thiện kịch bản: Cho lần chạy S-01 sau, đặt bus gần như ngang đường với góc yaw tương đối so với trục đường (phương án 75–85°; không có giá trị yaw nền đo được nên không khẳng định góc hiện tại), giữ hoặc tăng khoảng cách 10–12 m để giảm tỉ lệ gần; để bánh tiếp đất cần raycast độ cao mặt đường và cho vật lý ổn định trước khi chụp. Bật đèn pha, tăng mưa hiển thị (đề xuất 55–65) và thêm một frame người bắt đầu khuất sau bus.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cây che mép trái xe buýt, tường đá bên phải và người đứng gần bánh trước bên phải; bố cục vẫn thuộc S-01 nhưng cây làm mất một phần thân bus và không thấy mưa rõ trên ảnh.
- Nhận xét nhãn: Bus id1 [96,52,659,271] vis 0,938 thấp hơn các ảnh khác vì bị tán cây che, person id3 [620,207,48,145] vis 1,000; các id còn lại đều null/0 và không có người/phương tiện hiện rõ nào bị bỏ nhãn.
- Cần cải thiện kịch bản: Giữ tán cây cố định của map và dịch bus/person/camera để tránh che: tăng khoảng cách bus 10–12 m lên 11–13 m, dịch ngang bus +0,5 m và cho person spawn sớm 0,3 s sát bánh trước bên phải; bật đèn pha, giữ mưa 55–70 và kiểm tra lại che khuất.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư thoáng, đèn tín hiệu và nền đường trống, người đi bộ gần đường tâm; cảnh khớp phần “người băng qua trước bus” của S-01 nhưng vắng xe con phía trước và không thấy vệt mưa.
- Nhận xét nhãn: Bus id1 [133,75,569,240] vis 0,987, person id3 [394,210,40,120] vis 0,999; không có car nào hiện, các id 2/4/5/6/7 đều null/0 nên nhãn chỉ gồm bus và person, không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Đề xuất giữ bus ngang nhưng đặt thêm một xe con phía trước 15–20 m đúng mô tả S-01, chỉnh bus yaw 85°, khoảng cách 10–11 m, cho person xuất phát chậm 0,5 s để có pha tiến vào đường tâm, bật đèn pha và tăng mưa hiển thị 55–70.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây bên trái che phần đuôi bus, người đứng trái gần cây nhưng không bị che, xe màu đỏ ở nền phải; cảnh S-01 có thêm xe nền nhưng người chưa thực sự bước ra từ sau bus.
- Nhận xét nhãn: Bus id1 [175,86,533,230] vis 0,926 do cây che, person id3 [264,200,44,123] vis 1,000, car id16 [774,227,129,39] vis 1,000 ở nền phải; các id còn lại null/0, mask người và xe nền bám đường biên, không thấy người/phương tiện rõ bị thiếu nhãn.
- Cần cải thiện kịch bản: Đề xuất kéo xe đỏ vào làn trước cách 20–30 m thay vì chỉ ở nền; giữ cây cố định và dịch bus/person/camera để giảm che khuất; chỉnh bus yaw tương đối so với trục đường (đề xuất 80°), khoảng cách 10–12 m, cho person spawn sau bus 1,5 s; thêm mưa hiển thị 55–70.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất lớn và gần, bánh gần như lơ lửng sát chậu cây bên phải, còn một mẩu xe con rất mỏng dưới bus; đây là bố cục S-01 nhưng tỉ lệ bus và điểm tiếp đất gây lo ngại thị giác, chưa đủ để kết luận lỗi vật lý.
- Nhận xét nhãn: Bus id1 [20,25,713,316] vis 0,987, person id3 [409,205,46,156] vis 0,999, car id4 [444,295,77,5] vis 0,012; mẩu car chỉ cao 5 px nên đề xuất loại khỏi baseline (một cạnh <20 px) nhưng vẫn giữ metadata và test che khuất riêng.
- Cần cải thiện kịch bản: Đề xuất tăng khoảng cách bus lên 11–13 m để giảm tỉ lệ gần; để bánh tiếp đất cần raycast độ cao mặt đường và cho vật lý ổn định. Chỉnh bus yaw tương đối so với trục đường (đề xuất 75–80°), cho person spawn trước 1 s, bật đèn pha và tăng mưa 55–70; giữ mẩu car id4 làm ca nhiễu riêng, không xóa ảnh tối.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ngã tư cong có ngôi nhà trắng bên phải, người đứng lệch phải tâm; cảnh nền và ánh sáng giống S-01 nhưng không có xe con phía trước và cũng không thấy mưa rõ.
- Nhận xét nhãn: Bus id1 [180,69,628,255] vis 0,985, person id3 [560,208,44,138] vis 1,000; toàn bộ id car/person còn lại đều null/0, nhãn chỉ có 2 đối tượng hiện và bám đường biên, không phát hiện người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Đề xuất đặt một xe con trước 15–25 m và một xe cắt ngang, chỉnh bus yaw 80°, khoảng cách 10–12 m, cho person đi từ phải sang trái với spawn sớm 1 s; thêm mưa hiển thị 55–70 và đèn pha.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe màu xanh bị cắt ở mép trái và một mẩu rất mỏng dưới bus; bố cục S-01 có bus ngang, người bên phải nhưng hai xe nền đều nằm sát biên hoặc bị che.
- Nhận xét nhãn: Bus id1 [265,88,554,228] vis 0,986, person id3 [500,211,38,119] vis 1,000, car id12 [0,233,207,71] vis 0,935 bị cắt trái, car id7 [428,283,82,18] vis 0,183; id7 cao 18 px nên đề xuất loại khỏi baseline nhưng giữ metadata, id12 vẫn dùng được cho test vật thể sát biên.
- Cần cải thiện kịch bản: Đề xuất dịch xe xanh vào trong khung 100–150 px hoặc tạo hẳn ca “xe cắt biên”, nâng mẩu id7 thành xe đủ thân, chỉnh bus yaw 85°, khoảng cách 10–12 m và bật đèn pha; thêm mưa hiển thị 55–70.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Đường hầm sáng rực với tường gạch trắng bên phải và trụ lớn bên trái, người hiện đầy đủ bên trái, xe mỏng dưới bus; đây là không gian có mái che nên độ sáng cao không tự nó sai với kịch bản đêm, nhưng môi trường trong hầm không chứng minh được mưa ngoài trời và ảnh này không thấy vệt mưa.
- Nhận xét nhãn: Bus id1 [190,68,606,260] vis 0,986, person id3 [272,208,49,138] vis 1,000, car id2 [240,286,38,9] vis 0,031; car chỉ 38×9 px nên đề xuất loại khỏi baseline, giữ metadata và test riêng, còn person/bus bám đường biên, không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Đề xuất giảm đèn hầm 30–40%, đưa person vào gần tâm hơn, chỉnh bus yaw tương đối so với trục đường (đề xuất 80°) và khoảng cách 10–11 m; thêm một xe con đủ lớn thay cho mẩu id2. Bổ sung các frame ngoài cửa hầm (trước khi vào hoặc sau khi ra) để thể hiện mưa ngoài trời, thay vì đòi mưa trong lòng hầm.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Tòa nhà trắng bên phải, mũi bus sát tường và người đứng bên phải; vẫn là bố cục S-01 nhưng khoảng cách bus–tường quá hẹp và không thấy mưa hay xe con phía trước.
- Nhận xét nhãn: Bus id1 [107,52,614,275] vis 0,988, person id3 [506,209,43,133] vis 1,000; không có car hiện, các id khác null/0, mask bus/person bám đường biên và box bus không có dấu hiệu nuốt tường, không thấy người/phương tiện rõ bị thiếu nhãn.
- Cần cải thiện kịch bản: Đề xuất dịch bus ra khỏi tường 0,5–1 m, giữ khoảng cách 10–12 m, chỉnh yaw 80°, thêm một xe con trước 15–20 m, bật đèn pha và tăng mưa hiển thị lên 55–70.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư, dải cỏ bên phải và người ở bên trái; bối cảnh S-01 nhưng người đã đứng sẵn trên đường, không có pha xuất hiện từ sau bus và cũng không thấy mưa.
- Nhận xét nhãn: Bus id1 [122,67,604,255] vis 0,980, person id3 [318,210,45,129] vis 1,000; chỉ có 2 đối tượng hiện, các person/car còn lại null/0, mask người và bus bám đường biên, không có người/phương tiện rõ nào bị bỏ nhãn trong khung.
- Cần cải thiện kịch bản: Đề xuất cho person đứng trên dải cỏ rồi bước xuống đường (spawn trước bus 2 s), chỉnh bus yaw 70–80° theo độ cong, khoảng cách 10–12 m, thêm một xe đỗ bên phải và bật đèn pha; tăng mưa hiển thị 55–70.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng ngoại ô, tường gạch và cây bên phải, người bên phải; cảnh S-01 đúng hướng nhìn nhưng quá sạch, thiếu xe con phía trước và không thấy vệt mưa.
- Nhận xét nhãn: Bus id1 [157,78,544,239] vis 0,989, person id3 [479,212,38,115] vis 1,000; không có car hiện, các id còn lại null/0, box bus và person gọn theo đường biên, không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Đề xuất thêm xe con đối diện ở 25–35 m và một xe phía trước, giữ bus yaw 85°, khoảng cách 10–12 m, giảm sáng 0,5 EV, bật đèn pha và tăng mưa hiển thị 55–70.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Dãy nhà để xe bên phải, bus rất gần và người đứng trái gần bánh sau; bố cục S-01 nhưng bus chiếm gần hết khung, bánh sát vỉa hè gây cảm giác lơ lửng, chỉ là lo ngại thị giác chứ chưa chứng minh lỗi vật lý.
- Nhận xét nhãn: Bus id1 [46,32,680,302] vis 0,978, person id3 [242,204,52,146] vis 1,000; không có car hiện, các id khác null/0, mask bám đường biên, box bus rộng 680 px có thể gồm khoảng nền giữa các bánh một cách hợp lệ, không có người/phương tiện rõ bị bỏ nhãn.
- Cần cải thiện kịch bản: Đề xuất tăng khoảng cách bus lên 10–12 m để giảm tỉ lệ gần; để bánh tiếp đất cần raycast độ cao mặt đường và cho vật lý ổn định. Chỉnh yaw tương đối so với trục đường (đề xuất 75–80°), thêm một xe con rời gara hoặc chạy trước 15–20 m, cho person spawn sớm 0,5 s; bật đèn pha và tăng mưa 55–70.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tường đá bên phải có điểm đèn pha rất chói, hai mẩu xe nhỏ nằm sau bus bên trái; cảnh S-01 nhưng nguồn sáng mạnh làm mất chi tiết và mưa vẫn không hiện rõ.
- Nhận xét nhãn: Bus id1 [242,94,533,216] vis 0,989, person id3 [513,221,36,113] vis 1,000, car id2 [256,284,80,6] vis 0,028 và car id17 [222,235,23,29] vis 0,265; id2 cao 6 px nên loại khỏi baseline nhưng giữ metadata, id17 giữ làm test che khuất riêng vì vis thấp chứ không xóa ảnh tối.
- Cần cải thiện kịch bản: Đề xuất giảm cường độ đèn pha 30–50%, dời hai xe ra làn nhìn thấy thay vì sau bus, chỉnh bus yaw 85°, khoảng cách 10–12 m, thêm xe con phía trước và tăng mưa hiển thị 55–70.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe thể thao màu đỏ bị cắt ở mép phải, bus băng ngang ngã tư và người bên trái; cảnh S-01 có thêm xe nền nhưng xe đỏ chỉ lộ một phần và không thấy mưa rõ.
- Nhận xét nhãn: Bus id1 [130,66,615,263] vis 0,987, person id3 [354,208,48,140] vis 1,000, car id14 [779,227,181,59] vis 0,968 với x+rộng = 960 nên box chỉ bao phần thấy và bị cắt biên một cách hợp lệ; các id khác null/0, không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Đề xuất dịch xe đỏ vào trong khung 100–150 px hoặc tạo ca cắt biên có chủ đích, đặt thêm xe con trước 15–25 m, giữ bus yaw 80–85°, khoảng cách 10–12 m, cho person spawn sớm 1 s; bật đèn pha và tăng mưa 55–70.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá bên phải, người gần phía trước bên phải bus, mặt đường bóng phản chiếu; bố cục S-01 nhưng chỉ thấy phản chiếu chứ không thấy vệt mưa và thiếu xe con phía trước.
- Nhận xét nhãn: Bus id1 [175,86,564,230] vis 0,981, person id3 [650,211,38,122] vis 0,999; không có car hiện, toàn bộ id còn lại null/0, mask bus/person bám đường biên, không phát hiện người/phương tiện rõ bị bỏ nhãn.
- Cần cải thiện kịch bản: Đề xuất thêm xe con trước 15–25 m, giữ bus yaw 80°, khoảng cách 10–11 m, cho person spawn trước khi bus tới 1 s ở phía trước bên phải, tăng phản chiếu ướt và thể hiện hạt mưa (đề xuất 55–70).

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có thêm một người phụ nữ mặc đồ xanh trên vỉa hè phải gần ghế/thùng rác, người chính đứng gần bánh phải; cảnh S-01 có hai người nhưng cả hai đã hiện đầy đủ, chưa có pha khuất sau bus.
- Nhận xét nhãn: Bus id1 [142,61,629,271] vis 0,978, person id3 [604,207,48,145] vis 0,999, person id7 [759,187,53,187] vis 1,000; cả hai mask người bám đường biên, không có người/phương tiện rõ bị bỏ sót, người thứ hai là đối tượng nền hợp lệ chứ không phải nhãn thiếu.
- Cần cải thiện kịch bản: Đề xuất giữ người phụ nữ nhưng cho spawn từ sau bus lúc 2,5 s và đi dọc vỉa hè, người chính spawn trước 1,5 s, bus yaw 80°, khoảng cách 10–12 m, bật đèn pha và tăng mưa 55–70.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Tường bao gạch bên phải, người gần phía sau bên trái bus; cảnh S-01 nhưng người đã lộ rõ, không có xe con và không thấy mưa.
- Nhận xét nhãn: Bus id1 [139,39,656,298] vis 0,984, person id3 [278,206,53,148] vis 1,000; không có car hiện, các id còn lại null/0, box bus và person gọn theo đường biên, không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Đề xuất cho person bắt đầu sau đuôi bus (vis 0) rồi bước ra sau 2 s, bus yaw 80°, khoảng cách 10–12 m, thêm xe con trước 15–25 m, bật đèn pha và tăng mưa hiển thị 55–70.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rất lớn trải từ vỉa hè trái sang cây bên phải, vạch đường cong ở tiền cảnh và người bên phải; bố cục S-01 nhưng thân bus chiếm gần hết chiều ngang, bánh gần/qua vỉa hè chỉ là lo ngại thị giác, chưa kết luận lỗi vật lý.
- Nhận xét nhãn: Bus id1 [102,46,726,292] vis 0,986, person id3 [530,205,52,163] vis 1,000; không có car hiện, các id khác null/0, mask bám đường biên, box rộng 726 px có thể gồm khoảng nền giữa các bánh một cách hợp lệ, không có người/phương tiện rõ bị thiếu nhãn.
- Cần cải thiện kịch bản: Đề xuất tăng khoảng cách bus lên 12–14 m để giảm tỉ lệ gần; để bánh tiếp đất cần raycast độ cao mặt đường và cho vật lý ổn định. Chỉnh yaw tương đối so với trục đường (đề xuất 75°), thêm xe con và xe nền 20–30 m, cho person spawn trước 1,5 s; bật đèn pha và tăng mưa 55–70.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn có đèn tín hiệu đỏ, người nhìn nghiêng nên thân hẹp, không có hàng xe chờ; cảnh S-01 nhưng giao thông quá vắng và không thấy mưa.
- Nhận xét nhãn: Bus id1 [215,80,582,237] vis 0,988, person id3 [501,210,27,126] vis 1,000; person chỉ rộng 27 px nhưng vẫn theo đường biên, không có car hiện, các id còn lại null/0 và không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Đề xuất đặt 2–3 xe chờ đèn ở 20–30 m, giữ person hơi nghiêng 10–15° để đường biên rõ hơn, chỉnh bus yaw 85°, khoảng cách 10–12 m, đồng bộ chu kỳ đèn đỏ và bật đèn pha; tăng mưa 55–70.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu đường sắt trên cao, trụ gần mũi bus bên phải và người bên phải; bố cục S-01 nhưng trụ chưa tạo che khuất rõ trong khung này và không thấy mưa hay xe con.
- Nhận xét nhãn: Bus id1 [150,63,594,258] vis 0,986, person id3 [583,209,41,128] vis 1,000; không có car hiện, các id khác null/0, box bus có thể gồm khoảng tối của trụ nhưng mask vẫn bám đường biên, không có người/phương tiện rõ bị bỏ nhãn.
- Cần cải thiện kịch bản: Giữ trụ cố định của map và dịch bus/person/camera để trụ che một phần bus, cho person bước ra từ sau trụ; chỉnh bus yaw tương đối so với trục đường (đề xuất 80°), khoảng cách 10–11 m, thêm xe con phía trước, bật đèn pha dưới gầm cầu và tăng mưa 55–70.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe đen nằm một phần sau đuôi bus bên trái, người chính bên trái và một xe cực nhỏ id2; cảnh S-01 có xe nền bị che nhưng người vẫn lộ sẵn, chưa có chuỗi xuất hiện.
- Nhận xét nhãn: Bus id1 [161,60,687,271] vis 0,985, person id3 [255,206,54,154] vis 1,000, car id4 [49,234,129,77] vis 0,580 sau bus trái, car id2 [307,294,6,2] vis 0,001; id2 6×2 px nên loại khỏi baseline nhưng giữ metadata, id4 giữ làm test che khuất vì vis 0,58.
- Cần cải thiện kịch bản: Đề xuất cho xe đen ra khỏi bus hoặc chủ động che 50–70%, chỉnh bus yaw 80°, khoảng cách 10–12 m, cho person spawn sau bus 2 s rồi băng qua, thêm xe con trước 15–25 m; bật đèn pha và tăng mưa 55–70.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, trụ trái che phần sau bus, người bên phải hiện đầy đủ; vẫn là bố cục S-01, đây là không gian có mái che nên không chứng minh được mưa ngoài trời và độ sáng trong hầm không tự nó sai với kịch bản đêm.
- Nhận xét nhãn: Bus id1 [230,74,552,249] vis 0,862 do trụ che, person id3 [574,208,44,137] vis 1,000; không có car hiện, các id khác null/0, box bus có thể gồm khoảng trống của trụ nhưng mask vẫn theo đường biên, không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Giữ trụ cố định của map và dịch bus/person/camera để bus vis khoảng 0,85–0,95, giảm đèn hầm 30–40%, bus yaw tương đối so với trục đường (đề xuất 80°), khoảng cách 10–12 m, cho person bước ra từ sau trụ và thêm xe con; bổ sung frame ngoài cửa hầm để thể hiện mưa ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dầm cầu đường sắt trên cao, dãy gara bên phải và người ở giữa; bố cục S-01 nhưng bus lớn, bánh gần vỉa hè và không thấy xe con hay mưa.
- Nhận xét nhãn: Bus id1 [159,51,683,282] vis 0,984, person id3 [485,206,49,153] vis 1,000; không có car hiện, các id khác null/0, mask bus/person bám đường biên, không có người/phương tiện rõ nào bị bỏ nhãn.
- Cần cải thiện kịch bản: Đề xuất tăng khoảng cách bus 11–13 m, chỉnh yaw 75–80°, thêm một xe rời gara và một xe chạy trước 15–25 m, cho person spawn trước 1,5 s, bật đèn pha dưới dầm cầu; tăng mưa 55–70.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trụ giữa hầm che mạnh bus, người đứng trước trụ trong bóng rất tối nhưng vẫn nhìn thấy toàn thân; cảnh S-01 có che khuất một phần, độ tối trong hầm có mái che làm khó đánh giá chi tiết nhưng không tự nó sai với kịch bản đêm.
- Nhận xét nhãn: Bus id1 [109,59,628,274] vis 0,660 bị trụ che rõ, person id3 [304,207,53,150] vis 1,000; person không bị che hình học dù tối, nên vis 1,0 là đúng, không có car hiện và không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Giữ trụ cố định của map và dịch bus/person/camera, tăng phơi sáng +0,5 EV (hoặc tăng cường độ đèn cục bộ) cho người, giảm đèn hầm 30–40%, bus yaw tương đối so với trục đường (đề xuất 80°), khoảng cách 10–11 m, thêm xe con và cho person bước ra từ bóng trụ; bổ sung frame ngoài cửa hầm để thể hiện mưa ngoài trời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Vạch sang đường tối ở khúc cua, một mẩu xe đỏ bên phải bus và một xe cực nhỏ id2; bố cục S-01 nhưng ảnh tối, chi tiết mưa không rõ và xe nền quá nhỏ.
- Nhận xét nhãn: Bus id1 [145,69,547,248] vis 0,987, person id3 [538,211,33,117] vis 1,000, car id2 [294,283,3,3] vis 0,002, car id6 [664,235,57,36] vis 0,457; id2 3×3 px nên loại khỏi baseline nhưng giữ metadata, id6 giữ làm test che khuất, không xóa ảnh tối hàng loạt.
- Cần cải thiện kịch bản: Đề xuất tăng sáng 0,5–1 EV, đưa xe đỏ id6 vào làn nhìn thấy, giữ bus yaw 80°, khoảng cách 11–12 m, cho person spawn trước 1 s, bật đèn pha và tăng mưa hiển thị 55–70.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường sắt trên cao mở bên trái, xe ở xa rất nhỏ và người bên phải; cảnh S-01 nhưng xe nền chỉ là chấm nhỏ, không thấy mưa.
- Nhận xét nhãn: Bus id1 [211,52,654,279] vis 0,987, person id3 [482,209,48,146] vis 1,000, car id4 [113,230,9,4] vis 1,000; car chỉ 9×4 px, diện tích box 36 px², vis 1,0 nhưng visible_pixels chỉ 27 nên đề xuất loại khỏi baseline và giữ metadata làm ca xe xa, không dùng vis đơn thuần để đánh giá chất lượng.
- Cần cải thiện kịch bản: Đề xuất thêm một xe gần 20–30 m để kiểm tra cả gần và xa, giữ bus yaw 80°, khoảng cách 10–12 m, cho person spawn trước 1,5 s, bật đèn pha và tăng mưa 55–70.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối ra hẹp và tối, tường trái che phần sau bus, người bên trái trong bóng tối nhưng nhìn thấy toàn thân; bố cục S-01 nhưng độ tương phản thấp và mưa không rõ.
- Nhận xét nhãn: Bus id1 [342,78,492,243] vis 0,797 do tường che, person id3 [383,209,29,131] vis 1,000; person rộng 29 px và tối nhưng không bị che hình học, không có car hiện, không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Giữ tường che cố định của map và dịch bus/person/camera, tăng phơi sáng +0,5 EV (hoặc tăng cường độ đèn cục bộ), giảm tương phản, bus yaw tương đối so với trục đường (đề xuất 75–85°), khoảng cách 10–12 m, cho person bước ra từ bóng trái, thêm xe con và bật đèn pha; tăng mưa hiển thị 55–70.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Dãy căn hộ bên phải, người thứ hai đứng xa tít trên vỉa hè phải vẫn nhìn rõ; người chính gần bánh phải; cảnh S-01 có thêm người nền nhưng cả hai đều lộ sẵn.
- Nhận xét nhãn: Bus id1 [97,61,670,274] vis 0,980, person id3 [665,206,53,152] vis 1,000, person id29 [904,207,40,92] vis 0,999; id29 sát mép phải nhưng còn trong khung, mask hai người bám đường biên, không có người/phương tiện rõ bị bỏ nhãn.
- Cần cải thiện kịch bản: Đề xuất giữ người thứ hai làm nền nhưng không để sát biên, cho người chính spawn sau bus lúc 2–3 s rồi băng qua, bus yaw 80°, khoảng cách 10–12 m, thêm xe con trước và bật đèn pha; tăng mưa 55–70.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư thoáng có đèn tín hiệu bên phải, người hơi lệch trái tâm và trông như chồng lên bánh sau bus nhưng thực tế đứng trước, ảnh hơi mờ; cảnh S-01 đúng bố cục nhưng thiếu xe con và mưa.
- Nhận xét nhãn: Bus id1 [227,75,598,245] vis 0,982, person id3 [404,209,40,131] vis 1,000; person nằm trong khoảng x của bus nhưng vis 1,0 xác nhận không bị che hình học, chồng lấn chỉ là thị giác, mask bám đường biên và không có người/phương tiện rõ bị bỏ sót.
- Cần cải thiện kịch bản: Đề xuất tách người khỏi bánh sau thêm 0,5 m, lấy nét lại, giữ bus yaw 85°, khoảng cách 10–11 m, thêm xe con trước 15–25 m, đồng bộ đèn tín hiệu và bật đèn pha; tăng mưa 55–70.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải có điểm sáng chói, bus nhỏ và xa hơn, người bên phải và một xe mỏng dưới bus; bố cục S-01 nhưng nguồn sáng mạnh và không thấy vệt mưa.
- Nhận xét nhãn: Bus id1 [275,89,539,226] vis 0,985, person id3 [599,211,38,117] vis 1,000, car id2 [295,278,81,11] vis 0,094; car cao 11 px nên loại khỏi baseline nhưng giữ metadata và test che khuất riêng, mask bus/person bám đường biên, không thấy người/phương tiện rõ bị thiếu nhãn.
- Cần cải thiện kịch bản: Đề xuất giảm điểm sáng 30–50%, giữ bus ở 12–14 m cho đúng cảm giác xa, chỉnh yaw 80°, thêm xe con đủ lớn, cho person spawn trước 1,5 s và bật đèn pha; tăng mưa hiển thị 55–70.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: **Bố cục bus** — bus thường đặt ngang, rất lớn (rộng 492–726 px, cao 216–316 px, vis 0,660–0,989) và bánh sát/qua vỉa hè tạo cảm giác lơ lửng; đây là lo ngại thị giác, chưa đủ kết luận lỗi vật lý vì không có depth/pose. **Thiếu diễn biến S-01** — person id3 có vis 0,999–1,000 ở cả 30 ảnh, cùng một bộ trang phục, không có chuỗi bắt đầu khuất rồi mới xuất hiện; hai người thêm ở ảnh 16 và 28 cũng đã lộ sẵn; ảnh chỉ có trời chập tối và phản chiếu mặt đường, không thấy vệt mưa rõ nên không thể suy ra mưa 42, mây 66, sương 12, seed 1729, FOV 90° hay khoảng cách 10–12 m từ ảnh; riêng Town03 là metadata kịch bản có sẵn trong SCENARIO.md chứ không suy ra từ ảnh. **Nhãn nhiễu** — nhiều mẩu car chỉ 2–18 px ở một cạnh (id2/id4/id7 với vis 0,001–0,183), trong khi box bus rộng có thể gồm khoảng trống nền/trụ một cách hợp lệ; không xác nhận được người/phương tiện hiện rõ nào bị bỏ nhãn, các đường biên giống hành khách trong bus là mơ hồ chứ không khẳng định thiếu nhãn.
- Tình huống còn thiếu: Toàn bộ 30 ảnh lặp lại cùng vài kiểu cảnh đô thị (ngã tư, khúc cua, hầm, cầu trên cao); Town03 là metadata được cung cấp, không phải suy ra từ ảnh. Lô thiếu bối cảnh Việt Nam, thiếu trẻ em xuất hiện sau bus (G1), thiếu mưa nặng thấy rõ (G2), thiếu sương mù/ngược sáng (G4), thiếu phố đông giờ tan tầm (G5) và thiếu ngõ hẹp (G3); cần phân biệt trần 40 xe/20 người đi bộ là mức tối đa trên toàn bản đồ, không phải mục tiêu mỗi ảnh, vì ảnh hiện tại chỉ có 1 bus + 1–2 person hiện rõ, còn car chỉ có 0–2 box và thường chỉ là mẩu nhỏ chưa đủ rõ để coi là xe nhận diện được, thấp hơn nhiều so với trần đó.
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03/seed 1729 để so sánh nhưng thêm Town05/Town07 cho đa dạng; bus yaw tương đối so với trục đường 70–110°, khoảng cách 8–14 m, dịch ngang −0,5 đến +1,0 m và kiểm tra bánh tiếp đất bằng raycast độ cao mặt đường cùng vật lý ổn định; mưa hiển thị 55–75, mây 60–80, sương 20–35 cho nhóm fog, mặt trời −8° đến −14°, bật đèn pha và giữ phản chiếu ướt; person chính spawn sau bus 1,5–3 s trước khi bus tới, tốc độ 1,2–1,4 m/s, cho vis đi 0 → 0,3 → 1,0, thêm người vỉa hè cách 2–5 m và biến thể trẻ em cho G1; đặt 1 xe trước 15–25 m cùng 2–3 xe nền, hướng tới 8–15 xe và 4–8 người gần camera mỗi ảnh trong khi vẫn giữ trần toàn bản đồ 40 xe/20 người; lấy mẫu thời gian 5–10 s mỗi event ở 5–10 Hz (25–100 frame), gồm trước xuất hiện, xuất hiện, băng qua và thoát, lặp 20–30 clip với 3 góc nhìn.
- Đề xuất lọc nhãn: Với baseline, bỏ qua vật thể có chiều rộng hoặc chiều cao <20 px nhưng vẫn giữ metadata; các mẩu nhỏ, vis thấp như id2/id4/id7 giữ thành bộ test che khuất riêng; không xóa hàng loạt ảnh tối vì ảnh 24/25/27 vẫn có person vis 1,0 và bus bị che một phần; kiểm tra thủ công các box bus rộng 492–726 px để phân biệt khoảng nền/trụ hợp lệ với lỗi nhãn.
