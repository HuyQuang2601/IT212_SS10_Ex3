# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## Prompt thiết kế cho Antigravity

``` text
Vai trò (Role):
Bạn là một Senior System Analyst có kinh nghiệm phân tích mã nguồn Java và xây dựng tài liệu SRS cho các hệ thống thương mại điện tử.

Mục tiêu (Objective):
Dựa trên code đã được Antigravity index, hãy phân tích module CartService và cập nhật tài liệu SRS bằng cách phát hiện lỗ hổng logic, đồng thời đề xuất các Business Rules để nhóm phát triển triển khai bản vá.

Ngữ cảnh (Context):
- Hệ thống: Guai-api
- Module: Cart
- Đoạn mã đã được index là CartService.java.
- Chức năng addToCart(Long userId, Long productId, int quantity) chịu trách nhiệm thêm sản phẩm vào giỏ hàng.

Yêu cầu thực hiện:
1. Phân tích luồng xử lý hiện tại.
2. Chỉ ra các lỗ hổng logic trong code.
3. Đặc biệt kiểm tra:
   - quantity <= 0 (âm hoặc bằng 0).
   - quantity vượt quá số lượng tồn kho (Inventory).
4. Giải thích hậu quả của từng lỗ hổng.
5. Sinh danh sách Business Rules theo chuẩn SRS để Dev có thể vá lỗi.
6. Không thay đổi nghiệp vụ ngoài phạm vi dữ liệu đã cung cấp.

Định dạng đầu ra:
- Logic Issues
- Impact
- Business Rules (BR-ID, Rule, Description)
- Recommended Validation
```

------------------------------------------------------------------------

## Business Rules (SRS)

``` text
BR-01: Sản phẩm phải tồn tại
Hệ thống chỉ cho phép thêm sản phẩm vào giỏ hàng khi Product tồn tại trong cơ sở dữ liệu. Nếu không tồn tại phải trả về lỗi "Product not found".

BR-02: Số lượng phải lớn hơn 0
Giá trị quantity phải là số nguyên dương (>0). Nếu quantity nhỏ hơn hoặc bằng 0, hệ thống từ chối yêu cầu và trả về thông báo dữ liệu không hợp lệ.

BR-03: Không vượt quá tồn kho
Tổng số lượng sản phẩm trong giỏ sau khi thêm không được lớn hơn số lượng tồn kho (Inventory) hiện có. Nếu vượt quá, hệ thống phải từ chối thao tác và trả về thông báo "Insufficient inventory".

BR-04: Cập nhật số lượng khi sản phẩm đã tồn tại
Nếu sản phẩm đã có trong giỏ hàng, hệ thống cộng thêm quantity vào số lượng hiện tại nhưng vẫn phải kiểm tra giới hạn tồn kho trước khi lưu.

BR-05: Tạo mới mục giỏ hàng
Nếu sản phẩm chưa tồn tại trong giỏ hàng, hệ thống tạo CartItem mới với quantity hợp lệ và không vượt quá tồn kho.

BR-06: Chỉ lưu dữ liệu hợp lệ
CartRepository.save() chỉ được gọi khi toàn bộ điều kiện kiểm tra nghiệp vụ đều đạt. Nếu bất kỳ điều kiện nào không hợp lệ thì không được ghi dữ liệu.

BR-07: Ghi nhận lỗi nghiệp vụ
Các trường hợp quantity không hợp lệ hoặc vượt quá tồn kho phải được trả về bằng ngoại lệ nghiệp vụ phù hợp và có thể ghi log để phục vụ kiểm tra.

BR-08: Bảo đảm tính nhất quán dữ liệu
Sau khi thêm sản phẩm, số lượng trong giỏ hàng phải luôn phản ánh trạng thái hợp lệ và không được tạo ra dữ liệu âm hoặc vượt quá Inventory.
```
