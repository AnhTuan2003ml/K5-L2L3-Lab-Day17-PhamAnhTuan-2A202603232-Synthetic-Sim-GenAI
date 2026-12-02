# Báo cáo rà soát lô ảnh CARLA

Tôi rà soát 30 ảnh của lô S-01 theo [SCENARIO.md](../SCENARIO.md) và đối chiếu với nhãn mô phỏng trong [objects.json](../labels_carla/objects.json) cùng ảnh overlay. Các nhãn này là nhãn có sẵn của lô, tôi không sửa; mọi con số trong mục “Cần cải thiện kịch bản” là đề xuất cho lần chạy sau, chưa được đo từ ảnh. Ảnh chỉ có RGB nên tôi không suy ra mưa 42, mây 66 hay sương 12 chỉ từ độ sáng và phản chiếu; bbox null nghĩa là không có pixel nào nhìn thấy trong khung, không đồng nghĩa chắc chắn vật bị che; vùng tối không phải che khuất hình học. Tôi không chạy lại CARLA trong bài này.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đường rộng, tòa nhà cam bên trái, bus nằm ngang giữa khung và người đi bộ ở nửa phải. Trời chập tối, mặt đường ướt và có phản chiếu nhưng không thấy hạt mưa nên tôi không xác nhận mưa 42 từ ảnh.
- Nhận xét nhãn: Bus id1 [224,73,579,242] vis 0,986 và person id3 [528,208,42,128] vis 1,000; mask bám mép thân xe và mép người. Box bus rộng 579 px nên có thể ôm cả khoảng nền hai bên thân; 14 id còn lại có bbox null, tức không có pixel nào trong khung, không phải nhãn bị bỏ sót.
- Cần cải thiện kịch bản: Tôi đề xuất tăng khoảng cách bus lên 12–14 m để giảm phần đường bị xe buýt che, và thêm một xe con phía trước 15–20 m đúng mô tả S-01.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Tán cây che mép trái bus, tường đá bên phải, người đứng sát bánh trước bên phải. Mặt đường tối nhưng không có hạt mưa nhìn thấy.
- Nhận xét nhãn: Bus id1 [96,52,659,271] vis 0,938 thấp hơn mặt bằng chung vì tán cây ăn vào mép trái; person id3 [620,207,48,145] vis 1,000. Ba mươi chín id còn lại null/0; ngoài bus và người, khung chỉ còn cây, tường và mặt đường; không có thêm đối tượng nào đủ rõ để gán.
- Cần cải thiện kịch bản: Tôi đề xuất dịch bus và người sang phải 0,5 m để tán cây không cắt mép bus, đồng thời cho người thứ hai bước ra sau đuôi bus ở giây 1,5–2 để có pha khuất.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư thoáng, đèn tín hiệu và nền đường trống, người đi bộ gần đường tâm. Không có xe con phía trước và mặt đường không có vệt mưa.
- Nhận xét nhãn: Bus id1 [133,75,569,240] vis 0,987, person id3 [394,210,40,120] vis 0,999; mask gọn theo thân bus và người. Năm id còn lại null/0; nền chỉ có đèn tín hiệu và mặt đường trống nên nhãn dừng ở bus và person.
- Cần cải thiện kịch bản: Tôi đề xuất thêm một xe con dẫn đường ở 15–20 m và một xe chờ đèn ở 20–30 m; cho người xuất phát chậm 0,5 s để có pha tiến vào đường tâm.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây bên trái che phần đuôi bus, người đứng trái gần cây nhưng không bị che, xe đỏ chỉ ở nền phải. Người chưa thực sự bước ra từ sau bus.
- Nhận xét nhãn: Bus id1 [175,86,533,230] vis 0,926 do cây che; person id3 [264,200,44,123] vis 1,000; car id16 [774,227,129,39] vis 1,000 ở nền phải. Ba mươi bốn id còn lại null/0; mask người và xe nền bám mép; phần còn lại chỉ là cây, nhà và đường.
- Cần cải thiện kịch bản: Tôi đề xuất kéo xe đỏ vào làn trước cách 20–30 m thay vì để ở nền, và cho người xuất phát sau bus 1,5 s rồi mới bước ra.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất lớn và gần, bánh trước gần chậu cây bên phải; một mẩu xe con rất mỏng dưới gầm bus. Điểm tiếp đất của bánh tạo cảm giác lơ lửng nhưng ảnh RGB không đủ kết luận lỗi vật lý.
- Nhận xét nhãn: Bus id1 [20,25,713,316] vis 0,987, person id3 [409,205,46,156] vis 0,999, car id4 [444,295,77,5] vis 0,012. Car id4 chỉ cao 5 px nên tôi đề xuất loại khỏi tập chính, vẫn giữ thông tin gốc làm ca nhiễu.
- Cần cải thiện kịch bản: Tôi đề xuất tăng khoảng cách bus lên 11–13 m và dò độ cao mặt đường để bánh tiếp đất ổn định; giữ mẩu car id4 làm ca nhiễu riêng thay vì xóa ảnh tối.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ngã tư cong, nhà trắng bên phải, người đứng lệch phải tâm. Không có xe con phía trước, mặt đường tối, không bắt được hạt mưa nào.
- Nhận xét nhãn: Bus id1 [180,69,628,255] vis 0,985, person id3 [560,208,44,138] vis 1,000; box bám thân bus và người. Mười id còn lại null/0. Tôi không thấy xe con trong làn phía trước.
- Cần cải thiện kịch bản: Tôi đề xuất thêm một xe con đi trước 15–25 m và một xe cắt ngang ở 20–30 m; người đi từ phải sang trái và vào cảnh sớm 1 s.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe xanh bị cắt ở mép trái, một mẩu rất mỏng dưới bus; bus ngang và người bên phải, hai xe nền đều sát biên hoặc bị che.
- Nhận xét nhãn: Bus id1 [265,88,554,228] vis 0,986, person id3 [500,211,38,119] vis 1,000, car id12 [0,233,207,71] vis 0,935 bị cắt trái, car id7 [428,283,82,18] vis 0,183. Id7 cao 18 px nên tôi đề xuất loại khỏi tập chính, giữ thông tin gốc; id12 vẫn dùng được cho ca vật thể sát biên.
- Cần cải thiện kịch bản: Tôi đề xuất dịch xe xanh vào trong khung 100–150 px hoặc tạo hẳn ca cắt biên có chủ đích, và dịch xe id7 ra khỏi vùng sau bus để phần nhìn thấy cao ít nhất 20 px.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm sáng rực, tường gạch trắng bên phải, trụ lớn bên trái; người hiện đầy đủ bên trái, xe mỏng dưới bus. Không gian có mái che nên độ sáng cao không tự nó sai với kịch bản đêm, nhưng không chứng minh được mưa ngoài trời.
- Nhận xét nhãn: Bus id1 [190,68,606,260] vis 0,986, person id3 [272,208,49,138] vis 1,000, car id2 [240,286,38,9] vis 0,031. Car id2 chỉ 38×9 px nên tôi đề xuất loại khỏi tập chính, giữ thông tin gốc; mask bus và người bám mép.
- Cần cải thiện kịch bản: Tôi đề xuất giảm đèn hầm 30–40% và thêm các khung hình ngay ngoài cửa hầm để đánh giá mưa ngoài trời.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Tòa nhà trắng bên phải, mũi bus sát tường, người đứng bên phải. Khoảng cách bus–tường quá hẹp, không thấy xe con phía trước hay hạt mưa.
- Nhận xét nhãn: Bus id1 [107,52,614,275] vis 0,988, person id3 [506,209,43,133] vis 1,000; box bus không nuốt tường, mask bám mép. Sáu id còn lại null/0; phía trước chỉ có tường và mặt đường nên không có car để gán.
- Cần cải thiện kịch bản: Tôi đề xuất dịch bus ra khỏi tường 0,5–1 m và thêm một xe con trước 15–20 m.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư, dải cỏ bên phải, người đã đứng sẵn trên đường bên trái. Không có pha xuất hiện từ sau bus và mặt đường không có vệt mưa.
- Nhận xét nhãn: Bus id1 [122,67,604,255] vis 0,980, person id3 [318,210,45,129] vis 1,000; chỉ hai đối tượng hiện, ba id còn lại null/0. Mask người và bus bám mép; dải cỏ và mặt đường không có thêm đối tượng.
- Cần cải thiện kịch bản: Tôi đề xuất cho người đứng trên dải cỏ rồi bước xuống đường, bắt đầu trước bus 2 s; thêm một xe đỗ bên phải.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng ngoại ô, tường gạch và cây bên phải, người bên phải. Cảnh quá sạch, thiếu xe con phía trước; mặt đường khô ráo, không có hạt mưa.
- Nhận xét nhãn: Bus id1 [157,78,544,239] vis 0,989, person id3 [479,212,38,115] vis 1,000; box gọn theo thân bus và người. Id còn lại null/0; person có kích thước 38×115 px, đủ ngưỡng kích thước để giữ nhãn.
- Cần cải thiện kịch bản: Tôi đề xuất thêm một xe con đối diện ở 25–35 m và một xe dẫn trước 15–20 m.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Dãy nhà để xe bên phải, bus rất gần chiếm gần hết khung, người đứng trái gần bánh sau. Bánh sát vỉa hè gây cảm giác lơ lửng, nhưng đây chỉ là lo ngại thị giác.
- Nhận xét nhãn: Bus id1 [46,32,680,302] vis 0,978, person id3 [242,204,52,146] vis 1,000; box bus rộng 680 px có thể ôm khoảng nền giữa các bánh một cách hợp lệ. Ba mươi bốn id còn lại null/0; ngoài bus và người, chỉ còn dãy gara bên phải.
- Cần cải thiện kịch bản: Tôi đề xuất đặt bus cách camera 12–14 m và dò độ cao mặt đường để bánh tiếp đất; thêm một xe con rời gara hoặc chạy trước 15–20 m.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tường đá bên phải có điểm đèn pha chói, hai mẩu xe nhỏ nằm sau bus bên trái. Nguồn sáng mạnh làm mất chi tiết; mặt đường chỉ còn vệt sáng, không có hạt mưa.
- Nhận xét nhãn: Bus id1 [242,94,533,216] vis 0,989, person id3 [513,221,36,113] vis 1,000, car id2 [256,284,80,6] vis 0,028 và car id17 [222,235,23,29] vis 0,265. Id2 cao 6 px nên tôi đề xuất loại khỏi tập chính nhưng giữ thông tin gốc; id17 giữ làm ca kiểm tra che khuất vì vis thấp.
- Cần cải thiện kịch bản: Tôi đề xuất giảm cường độ đèn pha 30–50% và dời hai xe ra làn nhìn thấy thay vì để sau bus.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe thể thao đỏ bị cắt ở mép phải, bus băng ngang ngã tư, người bên trái. Xe đỏ chỉ lộ một phần; nền đường không có vệt mưa.
- Nhận xét nhãn: Bus id1 [130,66,615,263] vis 0,987, person id3 [354,208,48,140] vis 1,000, car id14 [779,227,181,59] vis 0,968 với x+rộng = 960 nên box chỉ bao phần thấy và bị cắt biên hợp lệ. Ba mươi id còn lại null/0.
- Cần cải thiện kịch bản: Tôi đề xuất dịch xe đỏ vào trong khung 100–150 px hoặc tạo ca cắt biên có chủ đích, và thêm một xe con trước 15–25 m.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá bên phải, người gần phía trước bên phải bus, mặt đường bóng phản chiếu. Chỉ thấy phản chiếu chứ không thấy vệt mưa, thiếu xe con phía trước.
- Nhận xét nhãn: Bus id1 [175,86,564,230] vis 0,981, person id3 [650,211,38,122] vis 0,999; mask bus và người bám mép. Bốn mươi mốt id còn lại null/0; tiền cảnh chỉ có mặt đường bóng và mép tường.
- Cần cải thiện kịch bản: Tôi đề xuất thêm xe con trước 15–25 m và tăng hạt mưa hiển thị (đề xuất 55–70) để phản chiếu đi kèm mưa nhìn thấy.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Người phụ nữ mặc đồ xanh đứng trên vỉa hè phải gần ghế/thùng rác, người chính gần bánh phải. Cả hai đã hiện đầy đủ, chưa có pha khuất sau bus.
- Nhận xét nhãn: Bus id1 [142,61,629,271] vis 0,978, person id3 [604,207,48,145] vis 0,999, person id7 [759,187,53,187] vis 1,000. Mask hai người bám mép; id7 là đối tượng nền hợp lệ, không phải nhãn thiếu.
- Cần cải thiện kịch bản: Tôi đề xuất cho người phụ nữ xuất hiện từ sau bus lúc 2,5 s rồi đi dọc vỉa hè; người chính vào trước 1,5 s.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Tường bao gạch bên phải, người gần phía sau bên trái bus. Người đã lộ rõ, không có xe con, mặt đường không ghi nhận hạt mưa.
- Nhận xét nhãn: Bus id1 [139,39,656,298] vis 0,984, person id3 [278,206,53,148] vis 1,000; box gọn theo thân bus và người. Id còn lại null/0.
- Cần cải thiện kịch bản: Tôi đề xuất cho người bắt đầu sau đuôi bus với vis 0 rồi bước ra sau 2 s, và thêm xe con trước 15–25 m.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rất lớn trải từ vỉa hè trái sang cây bên phải, vạch đường cong ở tiền cảnh, người bên phải. Thân bus chiếm gần hết chiều ngang và bánh gần vỉa hè.
- Nhận xét nhãn: Bus id1 [102,46,726,292] vis 0,986, person id3 [530,205,52,163] vis 1,000; box bus rộng 726 px có thể ôm khoảng nền giữa các bánh hợp lệ. Hai mươi sáu id còn lại null/0; nền chỉ có vạch đường cong, cây và vỉa hè.
- Cần cải thiện kịch bản: Tôi đề xuất tăng khoảng cách bus lên 12–14 m để giảm tỉ lệ gần và dò độ cao mặt đường cho bánh tiếp đất; thêm một xe con và một xe nền ở 20–30 m.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn có đèn tín hiệu đỏ, người nhìn nghiêng nên thân hẹp, không có hàng xe chờ. Giao thông quá vắng; mặt đường trơ nhựa, không có hạt mưa.
- Nhận xét nhãn: Bus id1 [215,80,582,237] vis 0,988, person id3 [501,210,27,126] vis 1,000; person chỉ rộng 27 px nhưng mask vẫn theo mép. Bốn id còn lại null/0; nền chỉ có đèn tín hiệu đỏ và mặt đường.
- Cần cải thiện kịch bản: Tôi đề xuất đặt 2–3 xe chờ đèn ở 20–30 m và giữ người hơi nghiêng 10–15° để đường biên rõ hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu đường sắt trên cao, trụ gần mũi bus bên phải, người bên phải. Trụ chưa tạo che khuất rõ trong khung này, không thấy xe con hay hạt mưa.
- Nhận xét nhãn: Bus id1 [150,63,594,258] vis 0,986, person id3 [583,209,41,128] vis 1,000; box bus có thể gồm khoảng tối của trụ nhưng mask vẫn bám mép. Mười bốn id còn lại null/0; dưới gầm cầu chỉ có trụ, tường và mặt đường.
- Cần cải thiện kịch bản: Tôi đề xuất dịch camera ngang 0,5 m rồi kiểm tra lại góc trụ che bus, với mục tiêu vis của bus 0,7–0,9; cho người bắt đầu sau trụ rồi bước ra.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe đen nằm một phần sau đuôi bus bên trái, người chính bên trái và một xe cực nhỏ id2. Người đã lộ sẵn, chưa có chuỗi xuất hiện.
- Nhận xét nhãn: Bus id1 [161,60,687,271] vis 0,985, person id3 [255,206,54,154] vis 1,000, car id4 [49,234,129,77] vis 0,580 sau bus trái, car id2 [307,294,6,2] vis 0,001. Id2 6×2 px nên tôi đề xuất loại khỏi tập chính, giữ thông tin gốc; id4 giữ làm ca kiểm tra che khuất.
- Cần cải thiện kịch bản: Tôi đề xuất cho xe đen ra khỏi bus hoặc chủ động che 50–70%, và cho người xuất phát sau bus 2 s rồi băng qua.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, trụ trái che phần sau bus, người bên phải hiện đầy đủ. Không gian có mái che nên không chứng minh được mưa ngoài trời, độ sáng trong hầm không tự nó sai với kịch bản đêm.
- Nhận xét nhãn: Bus id1 [230,74,552,249] vis 0,862 do trụ che, person id3 [574,208,44,137] vis 1,000; box bus có thể gồm khoảng trống của trụ nhưng mask vẫn theo mép. Mười chín id còn lại null/0.
- Cần cải thiện kịch bản: Tôi đề xuất giữ trụ nhưng dịch bus để vis khoảng 0,85–0,95 và cho người bước ra từ sau trụ; bổ sung khung hình ngoài cửa hầm để thể hiện mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dầm cầu đường sắt trên cao, dãy gara bên phải, người ở giữa. Bus lớn, bánh gần vỉa hè, không thấy xe con hay hạt mưa.
- Nhận xét nhãn: Bus id1 [159,51,683,282] vis 0,984, person id3 [485,206,49,153] vis 1,000; mask bus và người bám mép. Id còn lại null/0; dãy gara bên phải đóng kín, không có xe nào lộ ra.
- Cần cải thiện kịch bản: Tôi đề xuất tăng khoảng cách bus 11–13 m và thêm một xe rời gara cùng một xe chạy trước 15–25 m.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trụ giữa hầm che mạnh bus, người đứng trước trụ trong bóng rất tối nhưng vẫn nhìn thấy toàn thân. Độ tối trong hầm làm khó đánh giá chi tiết và không tự nó sai với kịch bản đêm.
- Nhận xét nhãn: Bus id1 [109,59,628,274] vis 0,660 bị trụ che rõ, person id3 [304,207,53,150] vis 1,000. Người tối nhưng không bị che hình học nên vis 1,0 là đúng; id còn lại null/0, ngoài bus, người và trụ hầm không còn đối tượng nào trong khung.
- Cần cải thiện kịch bản: Tôi đề xuất tăng phơi sáng camera 0,5 EV và thêm khung hình ngoài cửa hầm để thấy mưa.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Vạch sang đường tối ở khúc cua, một mẩu xe đỏ bên phải bus và một xe cực nhỏ id2. Ảnh tối, chi tiết mưa không rõ, xe nền quá nhỏ.
- Nhận xét nhãn: Bus id1 [145,69,547,248] vis 0,987, person id3 [538,211,33,117] vis 1,000, car id2 [294,283,3,3] vis 0,002, car id6 [664,235,57,36] vis 0,457. Id2 3×3 px nên tôi đề xuất loại khỏi tập chính, giữ thông tin gốc; id6 giữ làm ca kiểm tra che khuất.
- Cần cải thiện kịch bản: Tôi đề xuất tăng sáng 0,5–1 EV và đưa xe đỏ id6 vào làn nhìn thấy thay vì để sát mép.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường sắt trên cao mở bên trái, xe ở xa rất nhỏ, người bên phải. Xe nền chỉ là chấm nhỏ; mặt đường không có hạt mưa.
- Nhận xét nhãn: Bus id1 [211,52,654,279] vis 0,987, person id3 [482,209,48,146] vis 1,000, car id4 [113,230,9,4] vis 1,000. Car chỉ 9×4 px, diện tích 36 px², visible_pixels 27; vis 1,0 nhưng quá nhỏ nên tôi đề xuất loại khỏi tập chính và giữ thông tin gốc làm ca xe xa.
- Cần cải thiện kịch bản: Tôi đề xuất thêm một xe gần 20–30 m để kiểm tra cả gần và xa, giữ xe nhỏ id4 làm ca biên.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối ra hẹp và tối, tường trái che phần sau bus, người bên trái trong bóng tối nhưng nhìn thấy toàn thân. Độ tương phản thấp; mặt đường tối, không có hạt mưa.
- Nhận xét nhãn: Bus id1 [342,78,492,243] vis 0,797 do tường che, person id3 [383,209,29,131] vis 1,000. Người rộng 29 px và tối nhưng không bị che hình học, nên vis 1,0 là đúng; id còn lại null/0.
- Cần cải thiện kịch bản: Tôi đề xuất tăng phơi sáng camera 0,5 EV và thêm một xe con phía trước; giữ tường che để bảo toàn ca khó.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Dãy căn hộ bên phải, người thứ hai đứng xa trên vỉa hè phải vẫn nhìn rõ, người chính gần bánh phải. Cả hai đều lộ sẵn.
- Nhận xét nhãn: Bus id1 [97,61,670,274] vis 0,980, person id3 [665,206,53,152] vis 1,000, person id29 [904,207,40,92] vis 0,999. Id29 sát mép phải nhưng còn trong khung; mask hai người bám mép; dãy căn hộ phía sau không có thêm đối tượng.
- Cần cải thiện kịch bản: Tôi đề xuất giữ người thứ hai làm nền nhưng không để sát biên, và cho người chính xuất hiện sau bus 2–3 s rồi băng qua.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư thoáng có đèn tín hiệu bên phải, người hơi lệch trái tâm và trông như chồng lên bánh sau bus nhưng thực tế đứng trước. Ảnh hơi mờ, thiếu xe con và hạt mưa.
- Nhận xét nhãn: Bus id1 [227,75,598,245] vis 0,982, person id3 [404,209,40,131] vis 1,000. Person nằm trong khoảng x của bus nhưng vis 1,0 xác nhận không bị che hình học; chồng lấn chỉ là thị giác. Mười id còn lại null/0.
- Cần cải thiện kịch bản: Tôi đề xuất tách người khỏi bánh sau thêm 0,5 m và lấy nét lại; thêm xe con trước 15–25 m.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải có điểm sáng chói, bus nhỏ và xa hơn, người bên phải và một xe mỏng dưới bus. Nguồn sáng mạnh và không thấy vệt mưa.
- Nhận xét nhãn: Bus id1 [275,89,539,226] vis 0,985, person id3 [599,211,38,117] vis 1,000, car id2 [295,278,81,11] vis 0,094. Car cao 11 px nên tôi đề xuất loại khỏi tập chính, giữ thông tin gốc và ca kiểm tra che khuất riêng; mask bus và người bám mép.
- Cần cải thiện kịch bản: Tôi đề xuất giảm điểm sáng 30–50%, giữ bus ở 12–14 m cho đúng cảm giác xa, và thêm một xe con đủ lớn thay cho mẩu id2.

## Tổng kết cả lô

Ba vấn đề tôi thấy rõ nhất trong 30 ảnh:

- **Bus quá lớn và đặt sát vỉa hè.** Ở 96ed17c4.png bus id1 [102,46,726,292] vis 0,986 rộng 726 px; 6274601d.png bus id1 [46,32,680,302] vis 0,978 rộng 680 px; 2b359456.png bus id1 [20,25,713,316] vis 0,987 rộng 713 px. Bánh gần hoặc qua vỉa hè tạo cảm giác lơ lửng, nhưng đây là lo ngại thị giác từ RGB, chưa đủ kết luận lỗi vật lý vì lô không có độ sâu hay tư thế.
- **Thiếu diễn biến xuất hiện và mưa không nhìn thấy.** Person id3 có vis 0,999–1,000 ở cả 30 ảnh; 8a6f0943.png có thêm person id7 [759,187,53,187] vis 1,000 và e04b23dc.png có person id29 [904,207,40,92] vis 0,999, đều đã lộ sẵn. 506e3c94.png cho người đứng sẵn trên đường, còn 0043cbf5.png và 72f550e0.png chỉ có mặt đường ướt phản chiếu mà không có hạt mưa, nên tôi không suy ra mưa 42 từ các ảnh này.
- **Nhiều mẩu car quá nhỏ, dễ thành nhãn nhiễu.** 2b359456.png car id4 [444,295,77,5] vis 0,012; a3cc7d29.png car id2 [307,294,6,2] vis 0,001; cac46a37.png car id2 [294,283,3,3] vis 0,002; 40394169.png car id2 [240,286,38,9] vis 0,031; f49a4e3a.png car id2 [295,278,81,11] vis 0,094; 3c3a5540.png car id7 [428,283,82,18] vis 0,183. Riêng d5f2d73a.png car id4 [113,230,9,4] vis 1,000 nhưng chỉ 36 px² và 27 pixel nhìn thấy, cho thấy vis cao không đồng nghĩa box hữu ích.

Tình huống còn thiếu: 30 ảnh lặp lại vài kiểu cảnh đô thị (ngã tư, khúc cua, hầm, cầu trên cao), chưa có bối cảnh Việt Nam, trẻ em xuất hiện sau bus (G1), mưa nặng thấy rõ (G2), sương mù/ngược sáng (G4), phố đông giờ tan tầm (G5) hay ngõ hẹp (G3). Mật độ cũng thấp so với mô tả: mỗi ảnh chỉ có 1 bus và 1–2 person hiện rõ, car có 0–2 box và thường là mẩu nhỏ; con số tối đa 40 xe/20 người là trần toàn bản đồ, không phải mục tiêu mỗi ảnh, nhưng lô hiện tại vẫn quá thưa để đại diện cho ca đông.

Kế hoạch chạy lại tôi đề xuất, chưa thực hiện: giữ Town03/seed 1729 để so sánh; đặt bus dừng cách camera 10–13 m và kiểm tra bánh tiếp đất bằng độ cao mặt đường cùng trạng thái vật lý. Người chính bắt đầu ở vị trí bị bus che, bước ra sau 1,5–3 s tính từ đầu đoạn quay, đi 1,2–1,4 m/s; mục tiêu là thu được các pha vis 0 → 0,3 → 1,0. Tôi đề xuất thử precipitation 55–75, cloudiness 60–80, sun_altitude_angle −8° đến −14° và bật đèn pha; các giá trị này cần kiểm tra bằng ảnh đầu ra trước khi chọn. Trong vùng camera, tôi đề xuất bố trí 1 xe dẫn trước ở 15–25 m, 2–3 xe nền và 4–8 người, giữ trần toàn bản đồ 40 xe/20 người. Mỗi sự kiện ghi 5–10 s ở 5–10 Hz, tương ứng 25–100 khung hình, bao gồm trước xuất hiện, bước ra, băng qua và rời khung.

Về lọc nhãn, tôi đề xuất bỏ qua vật có chiều rộng hoặc chiều cao dưới 20 px nhưng vẫn giữ thông tin gốc; các mẩu nhỏ, vis thấp như id2/id4/id7 giữ thành bộ kiểm tra che khuất riêng; không xóa hàng loạt ảnh tối vì 24, 25 và 27 vẫn có person vis 1,0 và bus bị che một phần; kiểm tra thủ công các box bus rộng 492–726 px để phân biệt khoảng nền/trụ hợp lệ với lỗi nhãn.
