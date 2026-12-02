# Bài tập 4 – Phân rã Shopee theo khả năng kinh doanh

*Môn Microservices · Session 1*

## 1. Phân rã từ trên xuống (top-down)

Trong mô hình đề xuất cho Shopee, tôi chia hoạt động của sàn thành bốn nhóm năng lực gồm tổ chức bán hàng, hỗ trợ chọn mua, thực hiện giao dịch và chăm sóc sau bán. Trong mỗi nhóm, tôi xác định service theo quyết định nghiệp vụ mà nó chịu trách nhiệm. Ví dụ, Danh mục trả lời câu hỏi “Shop bán mẫu áo này với những cỡ nào?”, còn Tồn kho trả lời “Có thể giữ một chiếc cỡ M cho khách này không?”.

| Nhóm năng lực | Module (service) | Trách nhiệm nghiệp vụ |
| --- | --- | --- |
| **Tổ chức bán hàng** | Quản lý gian hàng (Shop Management) | Xét duyệt mở shop, quản lý hồ sơ và quyết định trạng thái hoạt động của gian hàng. |
| Tổ chức bán hàng | Danh mục sản phẩm (Product Catalog) | Quản lý sản phẩm shop đăng bán, các phân loại như màu và cỡ, mô tả và giá niêm yết của từng phân loại. |
| Tổ chức bán hàng | Quản lý tồn kho (Inventory) | Theo dõi số lượng có thể bán theo shop và phân loại hàng. Quyết định có thể giữ đủ số lượng khách đặt hay không, đồng thời giải phóng phần đã giữ khi đơn bị hủy. |
| **Hỗ trợ chọn mua** | Giỏ hàng (Shopping Cart) | Lưu sản phẩm, phân loại và số lượng khách dự định mua. Thêm hàng vào giỏ chỉ ghi nhận lựa chọn của khách. Đến lúc đặt đơn, Tồn kho mới xác nhận giữ hàng. |
| Hỗ trợ chọn mua | Khuyến mãi (Promotion) | Quản lý điều kiện, hạn mức sử dụng voucher và xác định số tiền được giảm cho các mặt hàng đủ điều kiện. |
| **Thực hiện giao dịch** | Quản lý đơn hàng (Order Management) | Tạo đơn theo từng shop, lưu mặt hàng, số lượng, giá và khoản giảm đã chốt lúc mua. Quản lý vòng đời đơn, gồm các quyết định xác nhận, hủy và hoàn tất đơn. |
| Thực hiện giao dịch | Thanh toán (Payment) | Tạo giao dịch thu hoặc hoàn tiền, đối chiếu kết quả với nhà cung cấp thanh toán và ghi nhận số tiền thực thu, thực hoàn. |
| Thực hiện giao dịch | Vận chuyển (Shipping) | Tạo vận đơn, sắp xếp lấy hàng và theo dõi hành trình kiện hàng. Ghi nhận kết quả giao thành công, giao thất bại hoặc vận chuyển hàng trả. |
| **Chăm sóc sau bán** | Trả hàng và khiếu nại (After-sales) | Tiếp nhận yêu cầu của người mua, xem xét bằng chứng và quyết định phương án xử lý. Khi duyệt hoàn tiền, module này xác định số tiền được duyệt và chuyển yêu cầu thực hiện cho Thanh toán. |

## 2. Kiểm tra ranh giới bằng một đơn hàng

Giả sử khách chọn một chiếc áo giá **200.000 đồng**, dùng voucher **20.000 đồng** và được miễn phí vận chuyển.

1. **Trước khi mua**, Danh mục cung cấp giá niêm yết 200.000 đồng. Giỏ hàng ghi nhận khách chọn một áo cỡ M. Khi khách đặt mua, Tồn kho xác nhận giữ một chiếc đúng cỡ, còn Khuyến mãi xác nhận voucher giảm 20.000 đồng.
2. **Khi giao dịch**, Đơn hàng lưu mức giá và khoản giảm tại thời điểm mua, chốt số tiền phải trả là 180.000 đồng. Nếu giao dịch bị từ chối, khách vẫn còn phải trả 180.000 đồng và số thực thu là 0 đồng. Trong ví dụ này, giao dịch thành công và Thanh toán xác nhận đã thu đủ 180.000 đồng.
3. **Sau khi nhận hàng**, khách phát hiện shop giao sai cỡ. Bộ phận sau bán xem xét bằng chứng và duyệt trả hàng, hoàn 180.000 đồng khi shop nhận lại áo. Vận chuyển ghi nhận kiện trả đã giao về shop. Thanh toán thực hiện hoàn tiền và xác nhận kết quả để bộ phận sau bán đóng hồ sơ.

**Quy tắc phân ranh giới** là mỗi quyết định có một module chịu trách nhiệm cuối cùng. Chẳng hạn, khách có thể xem trên cùng một màn hình rằng hồ sơ đã được duyệt và tiền đang chờ hoàn. Kết quả xét duyệt do bộ phận sau bán cung cấp, còn trạng thái giao dịch hoàn tiền do Thanh toán cung cấp. Nhờ đó, hai module có thể phối hợp mà vẫn giữ trách nhiệm riêng.
