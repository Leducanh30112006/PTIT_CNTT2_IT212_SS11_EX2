# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của prompt cũ

Prompt:

> "Giải thích hàm này làm gì và thêm comment vào code giúp tôi."

**Hạn chế:**
- Không có vai trò (Role).
- Không có ngữ cảnh dự án.
- Không có ràng buộc về nghiệp vụ.
- Không yêu cầu định dạng đầu ra.
- AI dễ giải thích chung chung và không đúng nghiệp vụ.

---

## 2. Prompt tối ưu

```text
[Role]
Đóng vai Senior Java Developer.

[Goal]
Giải thích đoạn code, sinh Javadoc và comment để dễ bảo trì.

[Context]
Đây là hàm tính chiết khấu của hệ thống bán hàng. Các biến:
- b = 1 là khách Silver
- b = 2 là khách Gold
- c là voucher freeship

[Constraints]
- Giải thích đúng nghiệp vụ.
- Sinh Javadoc chuẩn.
- Thêm comment cho các dòng xử lý quan trọng.
- Không thay đổi logic của code.

[Format]
- Giải thích ngắn gọn chức năng.
- Trả về mã Java có đầy đủ Javadoc và comment.
```

---

## 3. Kết quả AI sinh ra

```java
/**
 * Tính số tiền sau khi áp dụng chiết khấu.
 *
 * @param a Giá trị đơn hàng
 * @param b Loại khách hàng (1: Silver, 2: Gold)
 * @param c Có sử dụng voucher freeship hay không
 * @return Số tiền sau khi giảm giá
 */
public double cD(double a, int b, boolean c) {

    // Giảm giá theo hạng thành viên
    if (b == 1) {
        a *= 0.95; // Silver giảm 5%
    } else if (b == 2) {
        a *= 0.90; // Gold giảm 10%
    }

    // Nếu có voucher freeship thì giảm thêm
    if (c) {
        a -= 30000;
    }

    return a;
}
```