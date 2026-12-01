# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đường phố rộng 4 làn, bên trái là tòa nhà gạch nhiều tầng, bên phải là nhà dân. Trời chập tối có đèn đường nhưng mặt đường khô ráo, không thấy hạt mưa hay vũng nước nên chưa đúng mức mưa 42 của kịch bản S-01. Xe buýt Fuso Rosa đỗ chắn ngang đường đúng khoảng cách, người đi bộ mặc đồ kaki bước ngang phía trước xe buýt và nhìn thấy toàn bộ người, nhưng cảnh vắng hẳn xe cộ dù kịch bản đặt tối đa 40 xe và 20 người.
- Nhận xét nhãn: Mask và box của `bus #1` (vis=0.99) và `person #3` (vis=1.00) bám sát vật thể; cạnh phải box xe buýt hơi rộng ra ngoài đầu xe do bao luôn cả phần gương chiếu hậu thò ra. Trong `objects.json` có khai báo thêm xe con và người khác nhưng đều có `bbox_xywh = null` do bị khuất hoàn toàn. Không có vật thể nào nhìn thấy mà bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng lượng mưa (`precipitation` lên khoảng 70-80) và độ ướt mặt đường (`wetness`, `precipitation_deposits` lên 60-80) để thấy rõ mưa đêm; chỉnh lại vị trí xe con phía trước lệch sang làn cạnh để lọt vào khung hình thay vì bị xe buýt che kín.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường sát bờ tường đá bên phải, tán cây trên vỉa hè bên trái vươn ra che một phần góc trên đuôi xe buýt. Mặt đường bóng ướt, phản chiếu ánh đèn đường và đèn gầm khá giống trời mưa tối dù vẫn không thấy hạt mưa rơi. Người đi bộ đi ngang qua ngay trước bánh trước xe buýt, xung quanh vẫn không thấy xe chạy tự do nào.
- Nhận xét nhãn: Mask của `bus #1` tách chuẩn phần cành lá cây che phía trước nên visibility giảm còn 0.94, box vẫn bao đúng phần thân xe nhìn thấy. Box `person #3` (vis=1.00) sát người, không dư nền. Không thấy vật nào bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Giữ kiểu mặt đường ướt phản chiếu như ảnh này cho cả lô, đồng thời đặt thêm một người đi bộ bước ra từ mép đầu xe buýt (bị che khoảng một nửa người) để đúng tình huống khuất tầm nhìn nguy hiểm của S-01.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ở ngã tư lớn có cột đèn giao thông và tòa nhà trắng phía sau, đèn đường chiếu khá sáng. Mặt đường khô xám, không có dấu hiệu mưa. Xe buýt nằm ngang giữa ngã tư, người đi bộ (vẫn cùng một nhân vật mặc đồ kaki như hai ảnh đầu) đi ngang trước thân xe; cả ngã tư hoàn toàn trống trải, sai lệch nhiều so với mật độ giao thông yêu cầu.
- Nhận xét nhãn: Hai nhãn `bus #1` (vis=0.99) và `person #3` (vis=1.00) đều có box và mask khớp sát vật, không có nhãn thừa hay thiếu.
- Cần cải thiện kịch bản: Ở ngã tư nên cho xe buýt dừng gần vạch qua đường và đặt thêm vài ô tô chờ đèn đỏ ở các làn lân cận; kiểm tra lại bộ spawn phương tiện để xe phụ xuất hiện gần khu vực camera thay vì tản ra xa trên bản đồ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Khung cảnh tối hơn, bên phải là tường kè đá được đèn rọi sáng, bên trái có thân cây to trên vỉa hè che khuất một phần đuôi xe buýt. Người đi bộ đang ở gần bánh sau xe buýt; phía xa bên phải xuất hiện thêm một ô tô con (`car #16`) đang bật đèn pha, giúp cảnh bớt trống hơn các ảnh trước, nhưng trời vẫn không mưa.
- Nhận xét nhãn: Mask `bus #1` (vis=0.93) trừ đúng phần thân cây và tán lá che khuất; box `person #3` và `car #16` (vis=1.00) đều ôm sát đối tượng. Nhãn đầy đủ, nên giữ cả 3 box.
- Cần cải thiện kịch bản: Có thể tận dụng hàng cây ven đường hoặc đầu xe buýt để tạo thêm các frame người đi bộ bị che khuất một phần (visibility khoảng 0.4-0.6), và tăng hiệu ứng hạt mưa trước ống kính.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường đi cạnh khu quảng trường lát gạch có bồn hoa bên phải và dãy nhà cao tầng phía sau. Xe buýt đặt quá gần camera nên choán gần hết chiều ngang khung hình (ước chừng dưới 8-9 m thay vì 10-12 m theo kịch bản). Người đi bộ đi ngang ở giữa xe buýt, mặt đường khô.
- Nhận xét nhãn: Ngoài `bus #1` và `person #3` có nhãn sát vật, dưới gầm xe buýt xuất hiện nhãn `car #4` (vis=0.01) chỉ là một vệt rất mảnh cao khoảng 5 px nhìn xuyên qua gầm xe, cần lọc bỏ khi huấn luyện. Khối màu đỏ phía sau đầu xe buýt bên phải là quầy ki-ốt trên quảng trường và chậu hoa nên không có nhãn `car` là đúng.
- Cần cải thiện kịch bản: Giới hạn chặt khoảng cách đặt xe buýt trong khoảng 10-12 m tính từ camera để xe không bị dí sát ống kính, và thêm quy tắc lọc bỏ các box có visibility quá nhỏ (ví dụ dưới 0.10 hoặc chiều cao dưới 20 px).

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường khu dân cư ngoại ô với nhà mái ngói đỏ bên phải, tường rào bên trái, trời tối nhẹ và có chút sương mù ở xa đúng với thông số sương 12. Tuy nhiên mặt đường vẫn khô, không thấy mưa, và ngoài xe buýt cùng một người đi bộ quen thuộc thì không có phương tiện nào khác trong tầm mắt.
- Nhận xét nhãn: Box và mask của `bus #1` (vis=0.98) cùng `person #3` (vis=1.00) đều chuẩn, sát rìa vật thể. Không có đối tượng nhỏ hay thiếu nhãn.
- Cần cải thiện kịch bản: Bổ sung ô tô đỗ ven lề hoặc xe chạy ngược chiều bật đèn pha, đồng thời đổi mẫu nhân vật người đi bộ khác (quần áo tối màu, trẻ em, người cầm ô) để tránh lặp một mẫu duy nhất.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Phố có tòa nhà gạch đỏ bên phải, bên trái có một xe sedan (`car #12`) đang di chuyển và dưới gầm xe buýt thấy ánh đèn đỏ hắt xuống mặt đường của một xe khác phía sau. Bố cục giao thông hợp lý hơn các frame trống, chỉ thiếu hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1`, `person #3` và `car #12` (vis=0.94, bị cắt nhẹ ở mép trái khung hình) đều có nhãn tốt, nên giữ. Riêng `car #7` (vis=0.18) chỉ lộ một dải gầm và bánh xe cao khoảng 18 px dưới gầm xe buýt, quá hẹp và khó nhận diện bằng mắt nên lọc bỏ.
- Cần cải thiện kịch bản: Dịch vị trí xe `car #7` lùi về phía đuôi hoặc tiến qua đầu xe buýt một chút để lộ ít nhất 30-50% thân xe thay vì chỉ lộ gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh chụp bên trong hầm đường bộ (cột bê tông lớn bên trái, tường gạch trắng bên phải, đèn trần hầm rất sáng). Mặt đường dưới hầm lại bóng loáng như ướt mưa trong khi trong hầm kín không thể có mưa rơi, không phù hợp với kịch bản "đêm mưa" ngoài trời S-01.
- Nhận xét nhãn: `bus #1` và `person #3` có box, mask chính xác. Nhãn `car #2` (vis=0.03) chỉ là một mảnh rất nhỏ (cao chưa tới 10 px) lấp ló dưới gầm đuôi xe buýt ngay cạnh chân người đi bộ, cần loại bỏ.
- Cần cải thiện kịch bản: Loại các điểm spawn nằm trong đường hầm của bản đồ Town03 khỏi kịch bản mưa đêm, chỉ chọn các đoạn đường ngoài trời.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước dãy chung cư màu trắng lắp nhiều cục nóng điều hòa. Ánh sáng đèn khu vực này khá mạnh làm cảnh sáng rõ, giảm cảm giác đêm tối; mặt đường khô và vắng bóng các xe phụ. Người đi bộ đi ngang ở phía nửa phải xe buýt.
- Nhận xét nhãn: Chỉ có 2 đối tượng `bus #1` (vis=0.99) và `person #3` (vis=1.00), cả box lẫn mask đều sát và sạch, không sót vật thể nào.
- Cần cải thiện kịch bản: Hạ góc mặt trời sâu hơn (ví dụ `-12°` đến `-15°`) hoặc giảm bớt đèn môi trường để tạo độ tương phản tối của ban đêm, đồng thời tăng lượng mưa và số xe lưu thông gần camera.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc đường cong khu ngoại ô có bãi cỏ và nhà thấp tầng, trời tối đúng chất chập tối hơn ảnh 09. Xe buýt chắn ngang đoạn cua, bật đèn chiếu sáng vệt cỏ bên phải; người đi bộ bước ngang qua phần thân có chữ CARLA. Tuy vậy đường vẫn khô và không có xe con nào xuất hiện.
- Nhận xét nhãn: Box và mask của `bus #1` (vis=0.98) và `person #3` (vis=1.00) khớp tốt, không dư thừa và không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ mức ánh sáng tối tự nhiên như frame này nhưng bật thêm mưa lớn và thêm 1-2 xe con đi theo chiều cong của làn đường.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường dọc hàng rào gạch đỏ và hàng cây, phía xa có lớp sương mờ nhẹ. Đường khô, không thấy mưa. Kiểm tra `objects.json` thấy cả cảnh chỉ có đúng 1 xe buýt và 1 người đi bộ (không hề có xe con hay người phụ nào được sinh ra), không đạt mật độ kịch bản.
- Nhận xét nhãn: Nhãn `bus #1` (vis=0.99) và `person #3` (vis=1.00) bám sát vật thể, không có lỗi gán nhãn.
- Cần cải thiện kịch bản: Cần kiểm tra lỗi không spawn được phương tiện phụ ở một số frame (bắt buộc có ít nhất xe con phía trước và một vài xe lưu thông xung quanh trước khi ghi nhận ảnh).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đoạn phố cạnh tòa nhà nhiều tầng có dãy cửa cuốn tầng trệt bên phải. Đèn đường sáng rõ, mặt đường khô hoàn toàn. Xe buýt đặt hơi gần camera (tương tự ảnh 05) nên thân xe chiếm phần lớn khung hình; người đi bộ bước qua gần bánh sau.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) đều có mask và box chuẩn xác, chữ nhãn hơi đè lên logo CARLA nhưng không ảnh hưởng dữ liệu JSON/mask. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lùi vị trí spawn xe buýt ra đúng cự ly 10-12 m và xoay nhẹ góc đỗ của xe buýt (ví dụ nghiêng 30-60 độ thay vì lúc nào cũng vuông góc 90 độ cứng nhắc giữa đường).

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh bờ tường đá bên phải lặp lại giống ảnh 02 và 04, đèn pha xe buýt chiếu chói một mảng sáng tròn lên tường. Phía sau đuôi xe buýt bên trái có một ô tô con đang ló đầu ra, tạo được tình huống che khuất thực tế. Mặt đường vẫn khô và không thấy mưa.
- Nhận xét nhãn: `car #17` (vis=0.27, kích thước 23x29 px) bị đuôi xe buýt che hơn hai phần ba nhưng vẫn nhìn rõ phần đầu xe và đèn nên giữ lại làm mẫu bị che khuất. Ngược lại `car #2` (vis=0.03, cao 6 px) chỉ là khe hẹp dưới gầm xe buýt, nên lọc bỏ. `bus #1` và `person #3` sát vật.
- Cần cải thiện kịch bản: Giảm tần suất lặp lại đoạn đường sát tường đá này, đồng thời áp dụng cách đặt xe bị che một phần như `car #17` cho cả lớp `person` (người ló ra từ sau xe buýt).

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Vẫn là tuyến đường cạnh tường kè đá (lặp bối cảnh lần thứ 4), lần này bên phải đầu xe buýt có một xe con kiểu coupe (`car #14`) đang chạy ngang qua. Trời tối vừa phải, mặt đường khô ráo không giống trời đang mưa.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #14` (vis=0.97, chạm mép phải ảnh) đều có box và mask sát, sạch, không có mảnh nhãn vụn dưới gầm.
- Cần cải thiện kịch bản: Đa dạng hóa vị trí chụp trên bản đồ Town03 để không lấy quá nhiều ảnh cùng một đoạn tường đá; tăng hiệu ứng mưa và phản xạ mặt đường.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường có tường đá bên phải và vỉa hè rộng bên trái, nhưng mặt đường ở frame này có độ bóng ướt giống ảnh 02. Người đi bộ đã đi gần tới đầu xe buýt phía bên phải, vẫn nhìn thấy trọn vẹn cả người.
- Nhận xét nhãn: Box của `bus #1` (vis=0.98) và `person #3` (vis=1.00) sát vật. Khối đen nhỏ thò ra ngay sau bánh sau xe buýt là phần chân đế cột đèn đường trên vỉa hè phía sau nên không gán nhãn là đúng.
- Cần cải thiện kịch bản: Cho người đi bộ xuất phát từ phía sau xe buýt bước vòng qua đầu xe thay vì đi dọc hết chiều dài phía trước xe, nhờ đó thu được khoảnh khắc người bị đầu xe buýt che khuất một nửa.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu phố dân cư có nhà gạch đá bên trái, hàng rào cây, ghế công viên và thùng rác trên vỉa hè bên phải. Đây là frame hiếm hoi có thêm người đi bộ thứ hai (`person #7`) đứng trên vỉa hè gần đầu xe buýt, giúp dữ liệu lớp `person` bớt đơn điệu, dù mặt đường vẫn khô.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (vis=0.98), `person #3` (vis=1.00) và `person #7` (vis=1.00) đều ôm rất sát từng người và thân xe, không thiếu đối tượng nào.
- Cần cải thiện kịch bản: Nhân rộng kiểu bố trí nhiều người đi bộ với trang phục, giới tính, tư thế khác nhau như ảnh này cho toàn lô, kết hợp thêm xe con lưu thông và hiệu ứng mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng gần khu cầu thép phía xa bên trái và tường gạch dài bên phải. Mặt đường có vài mảng ẩm loang nhẹ nhưng nhìn các ô texture lát đường khá giả và lặp đều. Cảnh chỉ có duy nhất xe buýt và người đi bộ ở gần bánh sau, hoàn toàn vắng xe khác.
- Nhận xét nhãn: Hai nhãn `bus #1` (vis=0.98) và `person #3` (vis=1.00) chính xác, sát biên vật thể.
- Cần cải thiện kịch bản: Tăng độ chi tiết vũng nước mưa (`precipitation_deposits`) để che bớt vân mặt đường lặp đơn điệu, và đảm bảo luôn spawn được xe phụ trong khung nhìn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường hai làn có hàng rào trắng và cây xanh bên phải, mặt đường kẻ mũi tên rẽ phải. Xe buýt đặt hơi gần (chiều ngang box hơn 720 px trên ảnh 960 px), người đi bộ bước ngang giữa thân xe. Ánh sáng đều, không có mưa hạt và không thấy xe con nào dù trong JSON có nhiều xe bị khuất ngoài tầm nhìn.
- Nhận xét nhãn: Box và mask của `bus #1` (vis=0.99) và `person #3` (vis=1.00) đều tốt, không có mảnh nhãn thừa.
- Cần cải thiện kịch bản: Đẩy xe buýt ra xa thêm khoảng 2 m để thấy trọn bối cảnh hai bên lề đường, thêm người đi bộ đi theo hướng ngược lại (từ phải sang trái) để cân bằng hướng di chuyển.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giữa giao lộ lớn có đèn tín hiệu giao thông đang đỏ, xung quanh là các dãy phố kiểu châu Âu bật đèn cửa sổ ấm. Mặt đường sẫm màu và có vệt loang ướt nhẹ hơn các ảnh trước, nhưng cả ngã tư rộng không có lấy một chiếc ô tô dừng đèn đỏ nào ngoài chiếc xe buýt chắn ngang.
- Nhận xét nhãn: `person #3` đang ở nhịp bước chụm hai chân nên box hẹp (27x126 px), bám rất sát dáng người; `bus #1` (vis=0.99) chuẩn xác. Không sót vật thể.
- Cần cải thiện kịch bản: Đặt hàng xe con dừng chờ đèn đỏ ở làn đối diện và làn bên cạnh để bối cảnh ngã tư ban đêm giống thực tế hơn và có thêm hiệu ứng chói đèn pha.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường nằm dưới gầm cầu cạn/đường sắt trên cao, bên phải có trụ bê tông to sát đầu xe buýt và nhà gạch. Vì nằm dưới gầm cầu nên khu vực này có mái che, không phù hợp để mô phỏng trời mưa rơi trực tiếp xuống mặt đường.
- Nhận xét nhãn: Nhãn `bus #1` (vis=0.99) và `person #3` (vis=1.00) đều khớp sát vật thể, không thiếu hay thừa nhãn.
- Cần cải thiện kịch bản: Hạn chế lấy các vị trí dưới gầm cầu cạn cho kịch bản mưa (hoặc nếu giữ để lấy bóng đổ phức tạp thì cho người đi bộ đứng lấp sau trụ cầu để tăng ca che khuất).

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường lớn gần cầu vượt thép phía sau, bên trái đuôi xe buýt có một chiếc ô tô xanh (`car #4`) đang bật đèn pha chiếu sáng mặt đường, người đi bộ đi ngang ở phía đuôi xe buýt. Bố cục có tương tác che khuất giữa xe buýt và xe con khá tốt, nhưng trời vẫn không mưa.
- Nhận xét nhãn: `car #4` bị đuôi xe buýt che một phần bên phải (vis=0.58), box ôm đúng phần nhìn thấy nên rất tốt để giữ lại huấn luyện. Ngược lại `car #2` (vis=0.00, chỉ có 6x2 px ngay sát mép bánh sau xe buýt) là nhiễu nhãn vài pixel, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Bật ngưỡng lọc diện tích tối thiểu khi xuất nhãn mô phỏng để loại tự động các mảnh vài pixel như `car #2`, đồng thời tăng cường độ mưa cho cảnh.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh chụp trong đường hầm sáng đèn; lỗi nặng nhất là phần đuôi xe buýt bị đặt đâm xuyên thẳng vào khối trụ tường hầm bên trái (lỗi xuyên vật thể phi vật lý), đồng thời trong hầm cũng không thể có mưa như kịch bản S-01.
- Nhận xét nhãn: Mask `bus #1` (vis=0.86) tự động cắt theo mép tường hầm và `person #3` (vis=1.00) sát người, tuy nhiên do bản thân bức ảnh bị lỗi xe đâm xuyên tường hầm nên cần loại bỏ cả frame này khỏi tập dữ liệu.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm hình học (collision check) khi spawn xe buýt chắn ngang đường để không sinh ra xe nằm xuyên vào tường, cột hoặc vỉa hè cao; bỏ các điểm spawn trong hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới gầm cầu sắt trên cao (tương tự ảnh 20), hai bên có ghế gỗ, hàng cây bụi và mặt tiền cửa hàng kính. Đèn chiếu sáng ở khu vực này quá mạnh khiến toàn cảnh sáng trưng gần như ban ngày, mất hẳn tính chất đêm tối của S-01; cảnh cũng chỉ có 1 xe buýt và 1 người.
- Nhận xét nhãn: Box và mask của `bus #1` (vis=0.98) và `person #3` (vis=1.00) đều chính xác, sát vật.
- Cần cải thiện kịch bản: Giảm độ sáng đèn khu vực gầm cầu hoặc loại bỏ các điểm quá sáng khi cần thu dữ liệu ban đêm, đồng thời bổ sung thêm phương tiện và người đi bộ phụ.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi rất nặng trong hầm nhiều cột: thân xe buýt bị spawn xuyên qua giữa một trụ bê tông khổng lồ, bánh xe lơ lửng trên mặt đất. Người đi bộ đứng ngay trước mặt tối của trụ bê tông nên khi xem ảnh gốc RGB gần như chìm hẳn vào nền đen, rất khó nhìn thấy bằng mắt thường.
- Nhận xét nhãn: Dù `person #3` có `visibility = 1.00` (vì không bị vật gì che phía trước camera) nhưng độ tương phản với nền trụ tối gần bằng không; `bus #1` bị trụ cắt đôi (vis=0.66). Cả ảnh bị lỗi xuyên cột bê tông nên phải loại bỏ hoàn toàn.
- Cần cải thiện kịch bản: Không đặt xe buýt tại khu vực hầm có hàng cột trụ giữa đường, bật kiểm tra va chạm khi spawn và kiểm tra thêm độ sáng tối thiểu trên vùng đối tượng để tránh nhãn vô hình trong bóng tối đặc.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ tối có vạch kẻ người đi bộ trắng rõ ràng phía trước, mặt đường ướt tối, phía sau đầu xe buýt có xe con (`car #6`) bật đèn pha chiếu sáng mặt đường. Đây là một trong những ảnh sát tinh thần ban đêm và tình huống qua đường thực tế nhất của lô, chỉ tiếc là vẫn chưa thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1`, `person #3` và `car #6` (vis=0.46, lộ nửa đầu xe phía sau xe buýt) đều có nhãn tốt, đáng giữ lại. Riêng `car #2` (vis=0.00, kích thước chỉ 3x3 px ngay mép bánh sau xe buýt) là nhiễu điểm ảnh, phải lọc bỏ.
- Cần cải thiện kịch bản: Ưu tiên sinh nhiều frame tại các giao lộ có vạch qua đường và ánh sáng tối chân thực như ảnh này, chỉ cần tăng hiệu ứng hạt mưa và lọc bỏ các box vài pixel như `car #2`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lại là đoạn đường dưới gầm cầu sắt trên cao (lặp lại bối cảnh với ảnh 20 và 23), mặt đường có độ bóng phản chiếu nhẹ. Người đi bộ bước ngang giữa thân xe buýt; tít phía xa dưới gầm cầu bên trái có một chiếc xe nhỏ.
- Nhận xét nhãn: `bus #1` và `person #3` sát vật. Đối tượng `car #4` ở quá xa có kích thước chỉ 9x4 px (diện tích 27 px vuông, nhỏ hơn nhiều ngưỡng 20x20 px), dù `visibility = 1.00` nhưng quá bé để huấn luyện nên cần lọc bỏ.
- Cần cải thiện kịch bản: Không chỉ lọc theo `visibility` mà cần lọc theo cả kích thước tối thiểu của box (bỏ các vật ở quá xa dưới 20x20 px); giảm số frame trùng dưới gầm cầu.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh rất tối cạnh khối tường lớn bên trái che khuất một phần ba góc trái khung hình; phần đuôi xe buýt tiếp tục bị lỗi cắm xuyên vào khối tường bên trái. Người đi bộ đứng sát vùng bóng tối ở đuôi xe nên trên ảnh RGB gần như không phân biệt được đầu và thân người với nền đen.
- Nhận xét nhãn: `bus #1` còn vis=0.80 do phần đuôi nằm chìm trong tường, `person #3` có vis=1.00 nhưng quá tối không nhìn rõ hình dáng trên ảnh gốc. Frame này vừa lỗi vật lý vừa quá tối nên cần loại bỏ.
- Cần cải thiện kịch bản: Bật đèn pha của xe gắn camera (ego vehicle headlights) chiếu về phía trước như xe thật ban đêm để người đi bộ trong phạm vi 10-12 m được chiếu sáng hợp lý, và kiểm tra không cho xe buýt giao cắt với tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Khu phố có các tòa nhà căn hộ và cửa hiệu bên phải. Người đi bộ chính (`person #3`) đang bước ngang ngay sát đầu xe buýt, ngoài ra sát mép phải trên vỉa hè có thêm một người đi bộ thứ hai (`person #29`) mặc áo sơ mi đỏ quay lưng lại. Mặt đường hơi bóng ẩm nhưng không có hạt mưa.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (vis=0.98), `person #3` (vis=1.00) và `person #29` (vis=1.00) đều có kích thước lớn, rõ ràng, box và mask bám sát đối tượng.
- Cần cải thiện kịch bản: Bố cục có 2 người đi bộ như frame này rất tốt; chỉ cần dịch `person #3` lùi ra phía sau đầu xe buýt khoảng nửa bước chân để tạo ca người ló ra từ điểm mù xe buýt đúng mục tiêu bài toán.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ rộng có dải phân cách, hàng cây bên trái và đèn tín hiệu bên phải. Mặt đường khô ráo hoàn toàn, ánh sáng phẳng, không thấy mưa. Người đi bộ bước ngang ở gần bánh sau xe buýt, xung quanh không có bất kỳ ô tô nào khác lọt vào khung hình.
- Nhận xét nhãn: Nhãn `bus #1` (vis=0.98) và `person #3` (vis=1.00) khớp sát vật, phần dư nhỏ bên phải box xe buýt là do cần gương chiếu hậu. Không thiếu hay thừa nhãn.
- Cần cải thiện kịch bản: Đổi hướng người đi bộ, đổi trang phục/độ tuổi nhân vật và bổ sung xe đang lưu thông qua giao lộ cùng mặt đường ướt mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lại quay về đúng đoạn đường sát tường kè đá bên phải có vệt đèn pha tròn trên tường (trùng địa điểm với các ảnh 02, 04, 13, 14, 15). Mặt đường khô xám, không mưa, người đi bộ ở gần bánh trước xe buýt.
- Nhận xét nhãn: `bus #1` và `person #3` sát vật. Dưới gầm đuôi xe buýt có nhãn `car #2` (vis=0.09, kích thước 81x11 px) chỉ thấy một khe gầm mỏng và vệt đèn đỏ phía sau, chiều cao quá bé nên lọc bỏ.
- Cần cải thiện kịch bản: Giới hạn số lần lặp lại cùng một vị trí trên bản đồ, lọc bỏ các box có chiều cao nhỏ dưới 20 px và đặt xe con lệch sang làn bên cạnh để thấy rõ thân xe.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Thiếu hẳn sự đa dạng và tình huống che khuất của người đi bộ:** Cả 30 ảnh đều dùng đúng một mẫu người đi bộ mặc bộ đồ kaki, cùng dáng bước từ trái sang phải và luôn đi hoàn toàn phía trước xe buýt (`visibility = 1.00`). Chỉ có 2/30 ảnh xuất hiện thêm người thứ hai trên vỉa hè (ảnh 16, 28) và không có ảnh nào thu được cảnh người đi bộ đang ló ra một phần từ phía sau xe buýt như mục tiêu kịch bản S-01.
  2. **Hiệu ứng đêm mưa và mật độ giao thông chưa đạt yêu cầu:** Thông số mưa 42 gần như không tạo ra hạt mưa trên ảnh, đa số frame mặt đường khô ráo; có tới 6 ảnh chụp trong hầm hoặc dưới gầm cầu cạn (08, 20, 22, 23, 24, 26) là nơi không có mưa rơi, thậm chí có ảnh sáng trưng như ban ngày (23). Dù khai báo tối đa 40 xe và 20 người nhưng hầu hết ảnh trống vắng, còn xe con phía trước thường bị xe buýt che kín hoặc chỉ lộ khe gầm cao vài pixel (ảnh 05, 07, 08, 13, 21, 25, 30) gây nhiễu nhãn.
  3. **Đặt vị trí xe buýt thiếu tự nhiên và lỗi va chạm vật lý:** Có 3 ảnh xe buýt bị spawn đâm xuyên thẳng vào tường hoặc cột bê tông trong hầm (ảnh 22, 24, 27), một số ảnh đặt quá gần camera dưới 10 m (05, 12, 18), tất cả xe buýt đều cùng một màu trắng xanh và luôn chắn ngang 90 độ giữa lòng đường; ngoài ra bối cảnh bờ tường đá lặp đi lặp lại ở ít nhất 6 ảnh.
- Tình huống còn thiếu: Người đi bộ (đặc biệt là trẻ em thấp nhỏ, người mặc áo mưa hoặc che ô) bước ló ra một phần từ đầu hoặc đuôi xe buýt đang đỗ sát lề (visibility khoảng 0.3-0.7); nhiều người cùng qua đường theo cả hai chiều trái-phải; mưa lớn có hạt mưa, mặt đường ướt phản chiếu đèn pha gây chói, sương mù dày hoặc ngược nắng gắt; đường phố đông đúc giờ cao điểm và ngõ hẹp có nhiều xe đỗ hai bên.
- Đề xuất kịch bản cho lần chạy sau:
  - Về thời tiết và ánh sáng: Tăng `precipitation` lên 75-90, `precipitation_deposits` và `wetness` lên 70-85 để thấy rõ hạt mưa và vũng nước phản chiếu; bật đèn chiếu gần của xe gắn camera ban đêm; loại bỏ hoàn toàn các điểm spawn trong đường hầm và dưới gầm cầu cạn.
  - Về bố trí xe buýt và kiểm tra vật lý: Bật kiểm tra va chạm (collision check) khi spawn để không sinh ra xe xuyên tường/cột; đa dạng hóa góc đỗ xe buýt (đỗ sát lề phải để đón trả khách hoặc nghiêng 30-75 độ ở giao lộ) và giữ đúng khoảng cách 10-12 m.
  - Về người đi bộ và mật độ phương tiện: Chọn ngẫu nhiên nhiều blueprint người đi bộ (cả người lớn, trẻ em, trang phục tối màu), đi cả hai chiều, và thiết lập quỹ đạo đi từ sau đầu/đuôi xe buýt bước ra lòng đường để thu được các frame bị che khuất 30-70%; ép spawn xe con và người phụ trong bán kính 30-50 m trước ống kính camera.
  - Về quy tắc lọc nhãn tự động: Trước khi đưa vào tập huấn luyện, lọc bỏ các đối tượng có `visibility < 0.15` hoặc kích thước box nhỏ hơn `20x20 px` (hoặc chiều rộng/cao dưới 15 px như các mảnh gầm xe `car #2`), đồng thời kiểm tra độ sáng tối thiểu trong vùng box để loại các nhãn chìm hoàn toàn vào bóng tối (như ảnh 24, 27).
