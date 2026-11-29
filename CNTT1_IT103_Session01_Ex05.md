# Sửa sơ đồ đổi địa chỉ giao hàng 
### **4. Yêu cầu đầu ra**

Sinh viên thực hiện 3 bước ngắn gọn (thời gian làm bài: 25 phút):

1.  **Bước 1: Chỉ ra 3 điểm hạn chế của sơ đồ cũ.**
    -  Nêu ngắn gọn 3 điểm lỗi (không kiểm tra trạng thái đơn hàng, thiếu nút quay lại/lối thoát, và nhánh báo lỗi bị cụt).
     Cho phép bấm đổi địa chỉ bất kể tài xế đã nhận đồ và đang đi giao hay chưa.
  Không có nút Hủy/Quay lại ở bước nhập địa chỉ nếu khách đổi ý muốn giữ nguyên địa chỉ cũ.
Khi vượt quá 5 km, thông báo lỗi cụt ngủn, không giải thích lý do khoảng cách và không cho nhập lại.
2.  **Bước 2: Vẽ lại User Flow hoàn chỉnh trên FigJam.**
    -   Đặt hình thoi kiểm tra trạng thái đơn: `Tài xế đã lấy hàng chưa?` (Nếu `Rồi` $\rightarrow$ khóa thao tác, gợi ý gọi hỗ trợ).
    -   Ở màn hình `Nhập địa chỉ mới`, thêm nhánh quay lại (`Hủy thao tác` $\rightarrow$ giữ nguyên địa chỉ cũ).
    -   Kiểm tra `Khoảng cách $\le 5$ km?`: Nhánh `Không` có mũi tên quay lại ô nhập địa chỉ; Nhánh `Có` dẫn tới bước `Cập nhật địa chỉ` $\rightarrow$ `Cập nhật thành công`.
    -   Dùng đúng 4 ký hiệu chuẩn và có nhãn rõ ràng trên mọi mũi tên rẽ nhánh.
3.  **Bước 3: Viết thông báo lỗi thân thiện khi địa chỉ mới cách 7,2 km.**
    -   Áp dụng Heuristic #9: Nêu rõ khoảng cách thực tế (7,2 km), giải thích vượt quá bán kính phục vụ (5 km) và gợi ý hành động chọn lại ($\le 80$ ký tự, ghi số ký tự đã đếm): khi áp dụng #9 khoảng cách 7,2km đã vượt quá bán kính phục vụ 5km quý khách vui lòng chọn lại bán kính phù hợp trong khoảng 5km.
