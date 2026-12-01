# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối xám, đèn đường mờ; mặt đường có vệt bóng ướt ở giữa nhưng không thấy hạt hay vệt mưa. Xe buýt nằm ngang đường, ước tính chỉ cách ~5 m (box cao 242 px) chứ không phải 10–12 m. Người đi bộ áo nâu đi ngang trước thân xe, thấy toàn thân. Không có xe con nào lộ ra (11 xe trong danh sách đều bị che hết). Đúng ý "bus chắn ngang + người băng qua", sai khoảng cách, thiếu mưa và thiếu xe con phía trước.
- Nhận xét nhãn: bus#1 (vis 0.99) và person#3 (vis 1.00) có box ôm khít mask. Không thấy vật nào thiếu nhãn. Giữ cả hai.
- Cần cải thiện kịch bản: Lùi xe buýt ra 10–12 m; thêm 1 xe con trong làn của xe mình, cách 15–20 m; tăng precipitation từ 42 lên ≥70 và bật precipitation_deposits ~60 để mưa và vũng nước hiện rõ trên ảnh.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn đường bật, mặt đường có vũng phản chiếu ánh đèn, trông ướt rõ hơn ảnh 01. Lỗi mô phỏng nặng: cây bên đường mọc xuyên qua nóc xe buýt, đuôi xe đè lên vỉa hè bên trái, đầu xe gần chạm tường đá bên phải. Xe rất gần (~4,6 m, box rộng 659 px, chiếm 69% chiều ngang). Người đi bộ đứng sát bánh trước. Không thấy xe con.
- Nhận xét nhãn: bus#1 vis 0.94: mask đã trừ phần lá cây che, box vẫn bao đủ thân xe, đúng. person#3 đè lên bánh trước nhưng mask tách riêng, box khít. Nhãn không sai, nhưng ảnh nên loại khỏi tập train (hoặc gắn cờ lỗi va chạm) vì cây xuyên xe không có ngoài đời.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn: bounding box xe buýt không được giao với cây, tường, vỉa hè. Ảnh này gần trùng ảnh 15 (cùng bức tường đá, dHash lệch 8/64 bit), nên bớt frame ở vị trí này.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Chập tối, hai cột đèn đường, nhà cao tầng phía xa có sương mỏng. Mặt đường gần như khô, chỉ hơi bóng, không thấy mưa. Xe buýt nằm vuông góc giữa đường (~5 m), người đi ngang trước bánh sau, thấy toàn thân. Ngoài xe buýt không có xe nào (5 xe khác đều bị che). Bố cục đúng S-01 nhưng sai khoảng cách, thiếu mưa, thiếu xe con.
- Nhận xét nhãn: Hai box khít mask, không có vật thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Bố cục gần như y hệt ảnh 11, 18, 28 (bus giữa khung, người trước bánh). Nên cho xe buýt xoay ngẫu nhiên 60–120° thay vì luôn 90°, và lệch trái/phải trong khung để đa dạng hơn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn mặt bằng chung (độ sáng trung bình 72/255). Có cây lớn sát camera bên trái, đèn pha chiếu tường nhà phía sau. Xe buýt lệch trái, đuôi xe vượt lên vỉa hè sau thân cây. Người đi bộ đứng trước bánh sau. Xa bên phải có một xe con đỏ (~18 m). Mặt đường hơi ướt, không thấy hạt mưa.
- Nhận xét nhãn: car#16 (129×39 px, vis 1.00) có nhãn đúng, box khít. bus#1 vis 0.93 do thân cây và người che, box vẫn bao phần nhìn thấy. person#3 khít. Giữ cả ba.
- Cần cải thiện kịch bản: Đuôi bus đè lên vỉa hè → ràng buộc spawn trong lòng đường. Xe con đỏ đỗ ngoài làn, chưa phải "một xe con phía trước"; cần spawn xe con trong làn của xe mình.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt quá gần (~3,9 m, box 713×316 px, gần 75% chiều ngang khung). Đầu xe chồm lên mép vỉa hè lát gạch có chậu hoa, thân xe hơi nghiêng. Người đi bộ đứng trước thân xe. Sau đầu xe có một vật màu đỏ giống thùng xe tải/xe bán hàng (vùng x≈700–735, y≈200–245). Mặt đường khô, không thấy mưa.
- Nhận xét nhãn: car#4 chỉ là vệt 77×5 px lộ ra dưới gầm xe buýt (vis 0.01) → lọc. Vật màu đỏ sau đầu xe không có nhãn: nếu đó là xe đỗ tĩnh của bản đồ (không phải actor) thì đây là thiếu nhãn `car`, cần xem lại. bus#1 và person#3 khít.
- Cần cải thiện kịch bản: Tăng khoảng cách bus lên 10–12 m. Sau khi spawn cho chạy vài tick vật lý để bánh tiếp đất rồi mới chụp; chỉ đặt bus trên làn xe.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Chập tối, khu nhà thấp mái đỏ, hàng rào bên trái. Mặt đường xám và khô, hầu như không có phản chiếu; không thấy mưa. Xe buýt cách ~4,9 m, người đi ngang trước bánh trước, thấy toàn thân. Không có xe con nào.
- Nhận xét nhãn: Hai box khít mask; không có vật thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Mưa 42 gần như không hiện trên ảnh: nên đặt precipitation 80+, wetness 80, precipitation_deposits 50 để có vũng nước và vệt phản chiếu. Cảnh quá "sạch" so với mật độ yêu cầu → thêm xe con và người phụ quanh xe buýt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ảnh có cảm giác "đêm mưa" rõ nhất lô: mặt đường ướt, phản chiếu vệt đèn đỏ dưới gầm xe. Bên trái có sedan tối màu đỗ trên vỉa hè, bị cắt ở mép trái. Xe buýt cách ~5,5 m, đầu xe sát góc tòa nhà gạch đỏ. Người đi ngang giữa thân xe.
- Nhận xét nhãn: car#12 (vis 0.94, chạm mép trái) có nhãn đúng, nên đánh dấu truncated. car#7 chỉ là dải 82×18 px dưới gầm (vis 0.18) → lọc vì cao dưới 20 px. bus#1, person#3 khít.
- Cần cải thiện kịch bản: Sedan đỗ trên vỉa hè chứ không phải "xe con phía trước" → đặt xe con trong làn của xe mình. Có thể lấy độ ướt mặt đường của ảnh này làm chuẩn cho cả lô.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm trong hầm chui: tường gạch men trắng, đèn hầm rất sáng (nửa trên ảnh sáng trung bình 106/255), cột bê tông lớn bên trái. Mặt đường loang ướt nhưng trong hầm không thể có mưa → sai kịch bản "đêm mưa". Đầu xe buýt đâm vào tường hầm. Người đi bộ trước bánh sau.
- Nhận xét nhãn: car#2 là vệt 38×9 px dưới gầm (vis 0.03) → lọc. bus#1 và person#3 khít. Nhãn dùng được nhưng ảnh không thuộc kịch bản mưa.
- Cần cải thiện kịch bản: Bỏ các điểm spawn trong hầm/dưới cầu khi chạy kịch bản mưa (raycast lên trời, có mái che thì bỏ). Nếu cần ca trong hầm thì tách thành kịch bản riêng, đừng gộp vào S-01.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Chập tối, tòa nhà trắng bên phải, mặt đường bóng ướt nhẹ. Đầu xe buýt cắm vào tường tòa nhà, mất một phần đầu xe → lỗi va chạm. Xe cách ~4,5 m, người đi qua trước bánh trước, thấy toàn thân. Không có xe con.
- Nhận xét nhãn: bus#1 vis 0.99 dù đầu xe chui vào tường: visibility chỉ tính che khuất giữa các actor nên không bắt được phần bị hình học tòa nhà "nuốt". Box ôm phần nhìn thấy nên vẫn dùng được. person#3 khít.
- Cần cải thiện kịch bản: Kiểm tra bounding box bus không giao với nhà/tường trước khi chụp; dời bus ra giữa lòng đường, cách mép nhà ≥1 m.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong có đảo cỏ, nhà thấp và cây phía sau; khá tối (trung bình 70/255). Xe buýt nằm chéo trên đoạn cong, đuôi xe chồm lên mép đảo cỏ bên trái. Người đi bộ sát bánh sau. Mặt đường khô, không thấy mưa. Cả danh sách chỉ có 5 actor, không có xe hay người nào khác.
- Nhận xét nhãn: Hai box khít mask, không thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Mật độ quá thấp (5 actor) so với yêu cầu 40 xe/20 người → spawn xe và người trong bán kính ~50 m quanh xe mình thay vì rải đều toàn bản đồ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng có cột đèn, cây lá vàng, tường gạch. Mặt đường loang ướt, có vệt phản chiếu. Xe buýt nghiêng, bánh trước bên phải nhấc khỏi mặt đường như đè lên vật cản. Người đi ngang giữa thân xe. Chỉ có 3 actor: không xe con, không người phụ.
- Nhận xét nhãn: Hai box khít. Nhãn đúng nhưng ảnh có lỗi vật lý → gắn cờ, cân nhắc loại.
- Cần cải thiện kịch bản: Chạy vài tick vật lý sau khi spawn để bánh tiếp đất. Ảnh gần giống ảnh 03 (dHash lệch 10), không cần giữ cả hai.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khu chung cư, dãy gara cửa cuốn bên phải; chập tối, đường hơi ướt. Xe buýt rất gần (~4,1 m, box 680×302 px). Người đi bộ đi trước bánh sau, thân che lên chữ CARLA. Không thấy xe con dù danh sách có 21 xe (đều bị che).
- Nhận xét nhãn: person#3 có box khít dù nền phía sau là thân xe trắng, đây là ca tốt cho "người trước vật lớn". bus#1 khít. Giữ.
- Cần cải thiện kịch bản: Gần trùng ảnh 05 (dHash lệch 10) → đổi điểm spawn. Lùi bus ra xa để thấy làn đường phía sau và xe chạy qua.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn pha trên tường bên phải rất chói (có vùng cháy sáng), đầu xe buýt sát tường kè đá. Mặt đường hơi ướt. Sau đuôi xe buýt lấp ló một xe con. Người đi trước bánh trước, thấy toàn thân.
- Nhận xét nhãn: car#17 (23×29 px, vis 0.27) ở đuôi bus: giữ làm ca che khuất (đặt occluded) hoặc lọc nếu áp ngưỡng vis 0.3. car#2 là vệt 80×6 px dưới gầm (vis 0.03) → lọc. bus#1, person#3 khít.
- Cần cải thiện kịch bản: Đèn chói là ca khó có ích, nhưng bus phải cách tường ≥1 m. Thêm vài frame xe con này chạy ra khỏi đuôi bus (lộ 30–70%).

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Chập tối, tường đá bên phải, cột đèn bên trái. Một xe con đỏ đỗ ở mép phải, sau đầu xe buýt. Mặt đường khô, vài vệt ướt nhỏ. Người đi ngang giữa đường, cách ~5,8 m.
- Nhận xét nhãn: car#14 chạm mép phải (truncated), vis 0.97, box khít. bus#1, person#3 khít. Giữ cả ba.
- Cần cải thiện kịch bản: Xe đỏ đỗ ngoài làn của xe mình, trong khi kịch bản cần xe con ở phía trước. Người đi bộ vẫn là model áo nâu như mọi ảnh → random blueprint walker.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Cùng bức tường đá và hàng cây như ảnh 02 (gần trùng, dHash lệch 8/64). Đầu xe buýt ép vào tường. Người đi bộ đứng sát đầu xe, nửa thân trước bánh trước. Mặt đường khô, không thấy mưa. Không có xe con.
- Nhận xét nhãn: Hai box khít. Nhãn đúng, nhưng vì trùng ảnh 02 nên chỉ giữ một trong hai cho tập train.
- Cần cải thiện kịch bản: Giãn khoảng cách lấy mẫu giữa các frame hoặc đổi điểm spawn để tránh lặp nền.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ảnh đa dạng nhất lô: có thêm một người phụ nữ áo xanh đứng trên vỉa hè bên phải (model khác), ghế đá, thùng rác, bụi cây. Đầu xe buýt chồm lên vỉa hè. Người chính áo nâu đi ngang trước bánh trước. Chập tối, đường hơi bóng.
- Nhận xét nhãn: person#7 (53×187 px, vis 1.00) có nhãn đúng, box khít. Tuy nhiên người này đứng trên vỉa hè cạnh xe buýt chứ không "khuất sau xe buýt" như kịch bản. bus#1, person#3 khít.
- Cần cải thiện kịch bản: Thêm frame người phụ đứng sau đầu xe buýt, chỉ ló nửa người (vis 0.3–0.6), đúng ca nguy hiểm kịch bản muốn có.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt rất gần (~4,2 m) và nghiêng rõ: bánh trước bên phải nhấc khỏi mặt đường. Người đi bộ đi trước bánh sau, che lên logo. Mặt đường loang ướt. Chỉ có 3 actor, không có xe con.
- Nhận xét nhãn: Hai box khít. Nhãn đúng, gắn cờ lỗi vật lý.
- Cần cải thiện kịch bản: Ép bus tiếp đất (spawn thấp rồi để vật lý ổn định); tăng mật độ xe quanh xe mình.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Có mũi tên quay đầu sơn trên đường, hàng rào gỗ và cây bên phải. Xe buýt rất gần (~4,3 m, box rộng 726 px). Người đi bộ đi giữa làn, thấy toàn thân. Ảnh khá sáng (trung bình 97/255) so với "chập tối". Không thấy mưa.
- Nhận xét nhãn: Hai box khít mask. Giữ.
- Cần cải thiện kịch bản: Hạ góc mặt trời xuống −15…−20° để ra đêm thật. Bố cục trùng ảnh 03, 28 → đổi góc xoay và vị trí bus.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu đỏ, dãy nhà gạch sáng đèn cửa sổ. Mặt đường có mảng ướt loang nhưng không có vũng hay hạt mưa. Xe buýt chắn ngang giữa ngã tư, người đi ngang trước bánh trước. Không có xe con. Bối cảnh gần với kịch bản nhất.
- Nhận xét nhãn: Hai box khít. person#3 rộng chỉ 27 px nhưng cao 126 px, vẫn giữ.
- Cần cải thiện kịch bản: Thêm xe con dừng đèn đỏ phía trước và người chờ sang đường ở góc ngã tư; tăng mưa.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm đường trên cao, trụ bê tông bên phải; đầu xe buýt cắm vào trụ. Mặt đường loang ướt, đèn vàng. Người đi bộ đứng sát bánh trước.
- Nhận xét nhãn: bus#1 vis 0.99 dù đầu xe chui vào trụ: visibility không bắt được lỗi này. Hai box khít.
- Cần cải thiện kịch bản: Kiểm tra giao cắt với công trình tĩnh. Dưới cầu cạn không có mưa → loại khỏi kịch bản mưa hoặc ghi rõ là ca có mái che.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Nền là đường ray trên cao. Một sedan tối màu bật đèn ở bên trái, nửa xe khuất sau đuôi xe buýt. Người đi bộ đi trước bánh sau. Mặt đường hơi ướt, chập tối.
- Nhận xét nhãn: car#4 (vis 0.58) đúng, box khít phần nhìn thấy → giữ, đặt occluded. car#2 có box 6×2 px mà vis 0.00 (chỉ 12 px) → mâu thuẫn, phải lọc.
- Cần cải thiện kịch bản: Thêm bước lọc tự động khi xuất nhãn: bỏ box có vis < 0.1 hoặc cạnh < 20 px. Sedan này nên chạy trong làn của xe mình để đúng "xe con phía trước".

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm chui, cột bê tông lớn ở tiền cảnh trái che đuôi xe buýt; nửa dưới ảnh tối (trung bình 57/255). Đầu xe đâm vào tường hầm. Người đi ngang trước bánh trước. Trong hầm nên không có mưa.
- Nhận xét nhãn: bus#1 vis 0.86 do cột che, box bao phần nhìn thấy, khít. person#3 khít. Giữ làm ca che khuất bởi hạ tầng, nhưng không thuộc "đêm mưa".
- Cần cải thiện kịch bản: Giống ảnh 08: bỏ điểm spawn có mái che khi chạy kịch bản mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất lô (trung bình 114/255), giống chiều muộn hơn là chập tối. Đầu xe buýt chồm lên vỉa hè, chạm tòa nhà cửa cuốn xanh; nền là kết cấu thép đường trên cao. Mặt đường bóng như ướt. Người đi bộ đi giữa thân xe. Vật tối ở mép phải là cột/thùng, không phải xe.
- Nhận xét nhãn: Hai box khít, không thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Giảm ánh sáng môi trường cho đúng chập tối; đặt bus trong lòng đường, không chạm nhà.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm/bãi ngầm, trụ bê tông ở tiền cảnh che giữa thân xe buýt; nửa dưới ảnh rất tối (35% pixel gần đen). Người đi bộ đứng trước trụ, gần như chìm vào bóng tối, mắt thường rất khó thấy.
- Nhận xét nhãn: person#3 vis 1.00 vì visibility chỉ tính che khuất hình học, không tính độ tối → nhãn không phản ánh độ khó. Giữ làm hard case nhưng thêm cờ low-light. bus#1 vis 0.66, một box bao cả hai phần trái/phải trụ, đúng quy tắc một vật một box.
- Cần cải thiện kịch bản: Giữ dạng ca này (người chìm trong bóng tối) nhưng chuyển ra ngoài trời có mưa, đèn đường yếu. Nên lưu thêm độ sáng trung bình trong box vào nhãn để lọc ca low-light.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Tối (trung bình 40/255), có vạch qua đường và vòng xoay đảo cỏ bên phải. Người đi bộ ở trước bánh trước nhưng không đi trên vạch qua đường. Một xe con bên phải khuất nửa sau đầu xe buýt. Ánh đỏ đèn hậu dưới gầm xe, mặt đường hơi ướt.
- Nhận xét nhãn: car#6 (57×36 px, vis 0.46) giữ, đặt occluded. car#2 box 3×3 px, vis 0.00 → lọc. bus#1, person#3 khít.
- Cần cải thiện kịch bản: Cho người đi trên vạch qua đường (ca thực tế hơn). Độ tối của ảnh này mới đúng "chập tối/đêm", nên dùng làm chuẩn ánh sáng cho lô.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường ray trên cao, đèn vàng; đầu xe buýt chạm góc tường gạch đỏ. Mặt đường sáng bóng như ướt. Người đi bộ giữa làn. Xa phía trái có một xe rất nhỏ.
- Nhận xét nhãn: car#4 có box 9×4 px (vis 1.00): vật quá nhỏ (dưới 20 px) → lọc. bus#1, person#3 khít.
- Cần cải thiện kịch bản: Cùng khu đường trên cao với ảnh 23 (dHash lệch 12) → bớt frame khu này. Đặt bus cách tường ≥1 m.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối nhất lô (trung bình 31/255, 45% pixel gần đen). Đường hẹp giữa tường cao bên trái và kè đá bên phải; tường trái che đuôi xe buýt (bus vis 0.80). Người đi bộ ở mép đuôi xe, nằm trong bóng tường, chỉ thấy lờ mờ. Đèn chiếu mặt đường ướt phía trước.
- Nhận xét nhãn: person#3 vis 1.00 nhưng thực tế rất khó thấy vì tối → giữ làm hard case, gắn cờ low-light. bus#1 box chỉ ôm phần nhìn thấy, khít.
- Cần cải thiện kịch bản: Ca hiếm, giá trị cao: sinh thêm nhiều frame ở điều kiện này kèm mưa thật, và cho người bước ra từ sau xe buýt.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Khu cao tầng, dãy gara. Ngoài người chính (sát bánh trước) có thêm một người đàn ông áo kẻ đứng ở vỉa hè xa bên phải (model khác). Mặt đường khô. Không thấy xe con dù danh sách có 22 xe.
- Nhận xét nhãn: person#29 (40×92 px, vis 1.00) có nhãn, box khít, gần mép phải nhưng không bị cắt. Giữ cả ba box.
- Cần cải thiện kịch bản: Người phụ nên đứng sau xe buýt và bị che một phần, thay vì đứng trên vỉa hè. Ảnh gần trùng ảnh 16 (dHash lệch 10).

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu, cây tối bên trái, cột đèn cao bên phải. Người đi bộ đi ngang giữa thân xe. Mặt đường khô màu xám, không thấy mưa, chỉ có ánh đỏ đèn hậu dưới gầm. Xe buýt cách ~5 m.
- Nhận xét nhãn: Hai box khít mask, không thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Thêm xe con ngược chiều bật đèn pha (gây chói) và xe con trong làn phía trước; tăng mưa và độ ướt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đèn pha chiếu chói kè đá bên phải (có vùng cháy sáng), đầu xe buýt áp sát kè. Cột đèn bên trái. Người đi trước bánh trước. Một xe con nấp sau xe buýt, chỉ lộ dải dưới gầm. Mặt đường hơi ướt.
- Nhận xét nhãn: car#2 chỉ là dải 81×11 px (vis 0.09) → lọc. bus#1, person#3 khít.
- Cần cải thiện kịch bản: Đặt bus cách kè ≥1 m; cho xe con phía sau lộ ra rõ hơn (lùi xe hoặc đổi góc) để có ca che khuất một phần có ích.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Xe buýt sai vị trí và lỗi vật lý.** Ước tính từ chiều cao box (f ≈ 480 px, xe Rosa cao ~2,6 m), xe buýt chỉ cách camera ~4–6 m ở cả 30 ảnh, trong khi kịch bản yêu cầu 10–12 m. Xe luôn gần vuông góc và chiếm 55–75% chiều ngang khung. 10/30 ảnh xe buýt chạm, đâm hoặc xuyên vào tường, nhà, trụ, cây (02 cây xuyên nóc; 08, 09, 13, 15, 20, 22, 23, 26, 30 đầu xe dính vào tường/trụ), và nhiều ảnh xe chồm lên vỉa hè hoặc bánh nhấc khỏi mặt đường (02, 04, 05, 10, 11, 16, 17).
  2. **Không thấy mưa, đêm chưa ra đêm.** Không ảnh nào có hạt hay vệt mưa, chỉ một số ảnh có mặt đường bóng ướt (07, 08, 19, 26…). 26/30 ảnh có độ sáng trung bình 70–114/255, trông như chiều muộn; 4 ảnh dưới 70 (10, 24, 25, 27), trong đó chỉ 24, 25, 27 thật sự tối. Có 5 ảnh trong hầm hoặc dưới đường trên cao (08, 20, 22, 24, 26), nơi không thể có mưa.
  3. **Thiếu đa dạng và mật độ.** Người chính là cùng một model áo nâu ở cả 30 ảnh, luôn thấy trọn (vis 1.00 ở 30/30) và luôn đứng trước xe buýt. Chỉ 2/30 ảnh có người phụ (16, 28), mà cả hai đứng trên vỉa hè chứ không khuất sau xe buýt. 20/30 ảnh không có box xe con nào (24/30 nếu bỏ các vệt dưới gầm và chấm xa ở 05, 08, 26, 30), và không ảnh nào có xe con trong làn phía trước. Danh sách actor có 3–43 vật mỗi ảnh nhưng gần như tất cả bị che hết. Nền lặp lại: các cặp 02–15, 03–11, 05–12, 16–28 gần trùng (dHash lệch ≤10/64).
  - Về nhãn: box và mask khớp nhau ở cả 30 ảnh (box = biên của mask, class PNG đúng lớp), nhưng có 8 box nên lọc vì quá nhỏ hoặc gần như không nhìn thấy: 05 car#4, 07 car#7, 08 car#2, 13 car#2, 21 car#2, 25 car#2, 26 car#4, 30 car#2. Ngoài ra visibility chỉ tính che khuất hình học nên không phản ánh độ tối (ảnh 24, 27: người gần như chìm trong bóng nhưng vis = 1.00).
- Tình huống còn thiếu:
  - Người bị xe buýt che một phần (vis 0,2–0,7) đang bước ra từ đầu hoặc đuôi xe, tức đúng ca nguy hiểm của kịch bản.
  - Trẻ em, nhóm nhiều người, người mặc đồ tối, che ô hoặc mặc áo mưa.
  - Xe con chạy phía trước trong cùng làn và xe ngược chiều bật đèn pha gây chói.
  - Mưa to thật: vũng nước, nước bắn, giọt mưa trên kính; và đêm thật (trời tối, chỉ có đèn đường và đèn xe).
  - Xe buýt ở khoảng cách 10–20 m, góc xoay khác 90°, đỗ sát lề thay vì chắn ngang toàn bộ đường.
  - Bối cảnh khác Town03 và nền không lặp lại.
- Đề xuất kịch bản cho lần chạy sau:

  | Tham số | Lô hiện tại | Đề xuất |
  |---|---|---|
  | Khoảng cách xe buýt | ~4–6 m thực tế | 10–12 m như yêu cầu, thêm một phần ở 15–20 m |
  | Góc xoay xe buýt | luôn ~90° | ngẫu nhiên 60–120°; 30% frame bus đỗ dọc lề |
  | Kiểm tra spawn | không có | bounding box bus không giao nhà/tường/cây/vỉa hè; chạy 10 tick vật lý cho bánh tiếp đất; bỏ điểm spawn có mái che (hầm, gầm cầu) |
  | Mưa | precipitation 42, không thấy | precipitation 80–100, precipitation_deposits 60, wetness 80, wind 30 |
  | Mặt trời | −8° nhưng ảnh còn sáng | −15…−20° để ra đêm thật, giữ 20% frame ở −8° |
  | Người chính | 1 model, vis 1.00 | random trong toàn bộ walker blueprint, có trẻ em; 50% frame bị bus che 30–70% |
  | Người phụ | 2/30 ảnh, đứng vỉa hè | 1–3 người, ít nhất một người sau xe buýt |
  | Xe con | 20/30 ảnh không có | 1 xe trong làn phía trước 15–25 m + 1 xe ngược chiều bật đèn |
  | Mật độ | 40 xe/20 người rải cả bản đồ | spawn trong bán kính 50 m quanh xe mình |
  | Bản đồ, lấy mẫu | Town03, frame gần trùng | thêm Town05, Town10HD; bỏ frame có dHash lệch < 10 so với frame đã giữ |
  | Lọc nhãn | giữ cả box 3×3 px | bỏ box có cạnh < 20 px hoặc vis < 0.1; thêm cờ low-light khi độ sáng trong box < 30/255 |
