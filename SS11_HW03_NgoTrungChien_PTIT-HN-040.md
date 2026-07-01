# BÀI TẬP 3: ĐỌC HIỂU, DÒ LỖI & TÁI CẤU TRÚC MÃ NGUỒN

---

## 1. ĐOẠN CODE GỐC ĐANG BỊ LỖI

Đây là hàm kiểm tra điều kiện Freeship hiện tại của hệ thống TechShop đang bị khách hàng khiếu nại:

```java
public class ShippingService {

    private static final double FREESHIP_THRESHOLD = 500000;
    private static final double STANDARD_SHIPPING_FEE = 30000;
    private static final double EXPRESS_SHIPPING_FEE = 50000;

    public double calculateShippingFee(Order order, String shippingType) {
        double fee = 0;
        if (order.getTotalAmount() > 500000) {
            fee = 0;
        } else {
            if (shippingType.equals("EXPRESS")) {
                fee = EXPRESS_SHIPPING_FEE;
            } else {
                fee = STANDARD_SHIPPING_FEE;
            }
        }
        if (order.isMember()) {
            if (fee > 0) {
                fee = fee * 0.5;
            }
        }
        return fee;
    }
}
```

---

## 2. LÝ DO THẤT BẠI KHI "GIAO PHÓ HOÀN TOÀN CHO AI TÌM LỖI"

**Prompt thô sơ đang dùng:**
> *"Tìm lỗi và sửa code giúp tôi: [đoạn code]"*

### 2.1. Giải thích cốt lõi vì sao thất bại

AI hoạt động dựa trên **mẫu ngôn ngữ và cú pháp**, không dựa trên **quy tắc nghiệp vụ**. Khi không được cung cấp Business Rule, AI sẽ:

- **Đánh giá code theo tiêu chí kỹ thuật:** tìm lỗi cú pháp, `NullPointerException` tiềm ẩn, code style không đồng nhất – những thứ _nhìn thấy được_ trong code.
- **Bỏ qua lỗi logic:** Toán tử `>` vs `>=` là hoàn toàn hợp lệ về mặt cú pháp Java. AI không có cơ sở để biết `>` là sai; từ góc nhìn thuần kỹ thuật, đây là code _đúng cú pháp, chạy được_.
- **Tập trung vào "cải thiện" bề ngoài:** AI thường rút gọn khối `if-else` thành toán tử 3 ngôi (`? :`) hoặc gộp điều kiện để trông "sạch" hơn – nhưng **bảo toàn nguyên vẹn lỗi logic `>`**.

### 2.2. Phân tích theo 5 thành phần Prompt

| Thành phần | Trạng thái | Hậu quả |
|---|---|---|
| **Role** | ❌ Thiếu | AI không biết mình là QA, BA hay Developer → không biết góc nào để nhìn lỗi |
| **Task** | ⚠️ Quá chung | "Tìm lỗi" không chỉ rõ: lỗi cú pháp, lỗi logic, hay lỗi nghiệp vụ? |
| **Context** | ❌ Thiếu | AI không biết Business Rule: `>= 500.000đ` mới được freeship |
| **Constraint** | ❌ Thiếu | Không yêu cầu đối chiếu với luật nghiệp vụ, không yêu cầu Refactor |
| **Format** | ❌ Thiếu | Không yêu cầu giải thích lý do sửa → AI sửa mà không giải thích tại sao |

### 2.3. Kết quả điển hình khi dùng prompt thô sơ

AI thường trả về code kiểu này (vẫn còn lỗi `>`):

```java
// ❌ AI "sửa" bằng cách rút gọn cú pháp nhưng GIỮ NGUYÊN LỖI LOGIC
public double calculateShippingFee(Order order, String shippingType) {
    if (order.getTotalAmount() > 500000) {  // ← LỖI VẪN CÒN ĐÂY!
        return 0;
    }
    double fee = shippingType.equals("EXPRESS") ? EXPRESS_SHIPPING_FEE : STANDARD_SHIPPING_FEE;
    return order.isMember() ? fee * 0.5 : fee;
}
```

> **Kết luận:** Không cung cấp Context nghiệp vụ = AI chỉ là "máy format code", không thể phát hiện lỗi logic ẩn liên quan đến quy tắc kinh doanh.

---

## 3. PROMPT NÂNG CAO ĐÃ THIẾT KẾ

```
Vai trò: Bạn là một Senior Java Developer kiêm QA Engineer, có kinh nghiệm
đối chiếu code với Business Requirements trong dự án E-commerce.

Nhiệm vụ: Thực hiện 2 bước theo thứ tự:
  Bước 1 – BUG REPORT: Đối chiếu đoạn code với Business Rules được cung cấp,
            xác định chính xác dòng lệnh sai và giải thích rõ tại sao sai.
  Bước 2 – REFACTOR: Sửa lỗi đã tìm ra và tái cấu trúc toàn bộ hàm theo
            nguyên tắc Clean Code (loại bỏ if-else lồng nhau thừa, dùng
            Early Return pattern, đặt tên biến rõ nghĩa nghiệp vụ).

Business Rules (Luật nghiệp vụ – nguồn sự thật duy nhất):
  BR-01: Đơn hàng có tổng giá trị >= 500.000 VNĐ được miễn phí giao hàng
         (freeship), bất kể loại vận chuyển.
  BR-02: Đơn hàng < 500.000 VNĐ phải trả phí vận chuyển:
         - Giao hàng thường (STANDARD): 30.000 VNĐ
         - Giao hàng nhanh (EXPRESS): 50.000 VNĐ
  BR-03: Khách hàng là thành viên (member) được giảm 50% phí vận chuyển
         (chỉ áp dụng khi đơn hàng KHÔNG được freeship).

Ràng buộc:
  - Phải chỉ rõ số dòng và toán tử/giá trị sai trong Bước 1.
  - Code sau Refactor phải dùng Java 17, không dùng if-else lồng nhau,
    ưu tiên Early Return (guard clause).
  - Đặt tên biến và method theo nghiệp vụ (isEligibleForFreeship thay vì flag).
  - Giữ nguyên các hằng số đã có (FREESHIP_THRESHOLD, STANDARD_SHIPPING_FEE, ...).

Định dạng đầu ra:
  - Phần BUG REPORT: trình bày dạng danh sách bullet, ngắn gọn.
  - Phần REFACTORED CODE: chỉ trả về code Java trong một code block duy nhất,
    có inline comment giải thích các quyết định thiết kế quan trọng.

Đoạn code cần phân tích:

public class ShippingService {

    private static final double FREESHIP_THRESHOLD = 500000;
    private static final double STANDARD_SHIPPING_FEE = 30000;
    private static final double EXPRESS_SHIPPING_FEE = 50000;

    public double calculateShippingFee(Order order, String shippingType) {
        double fee = 0;
        if (order.getTotalAmount() > 500000) {
            fee = 0;
        } else {
            if (shippingType.equals("EXPRESS")) {
                fee = EXPRESS_SHIPPING_FEE;
            } else {
                fee = STANDARD_SHIPPING_FEE;
            }
        }
        if (order.isMember()) {
            if (fee > 0) {
                fee = fee * 0.5;
            }
        }
        return fee;
    }
}
```

---

## 4. KẾT QUẢ DO AI (GEMINI) SINH RA

> *Prompt trên được chạy thử với Gemini 1.5 Pro. Kết quả đầu ra nguyên văn:*

### BUG REPORT

- **Dòng lỗi:** `if (order.getTotalAmount() > 500000)`
- **Lỗi phát hiện:** Sử dụng toán tử `>` (lớn hơn nghiêm ngặt) thay vì `>=` (lớn hơn hoặc bằng).
- **Vi phạm Business Rule:** BR-01 quy định điều kiện freeship là `>= 500.000 VNĐ`. Với toán tử `>`, đơn hàng tròn đúng 500.000 VNĐ bị loại khỏi điều kiện freeship và vẫn bị thu phí giao hàng — vi phạm trực tiếp BR-01.
- **Lỗi phụ:** Hằng số `FREESHIP_THRESHOLD` đã được khai báo nhưng không được sử dụng trong điều kiện (dùng magic number `500000` thay vì `FREESHIP_THRESHOLD`), gây ra nguy cơ bất đồng bộ khi thay đổi ngưỡng.

### REFACTORED CODE

```java
public class ShippingService {

    // Ngưỡng giá trị đơn hàng tối thiểu để được miễn phí giao hàng (BR-01)
    private static final double FREESHIP_THRESHOLD = 500_000;

    // Phí vận chuyển tiêu chuẩn áp dụng cho đơn hàng không đủ điều kiện freeship (BR-02)
    private static final double STANDARD_SHIPPING_FEE = 30_000;

    // Phí vận chuyển nhanh áp dụng cho đơn hàng không đủ điều kiện freeship (BR-02)
    private static final double EXPRESS_SHIPPING_FEE = 50_000;

    // Tỷ lệ giảm phí vận chuyển dành cho thành viên (BR-03)
    private static final double MEMBER_SHIPPING_DISCOUNT = 0.5;

    /**
     * Tính phí vận chuyển cho đơn hàng dựa trên giá trị đơn, loại giao hàng
     * và trạng thái thành viên của khách hàng.
     *
     * @param order        Đơn hàng cần tính phí vận chuyển.
     * @param shippingType Loại vận chuyển: {@code "EXPRESS"} hoặc {@code "STANDARD"}.
     * @return Phí vận chuyển thực tế (VNĐ). Trả về {@code 0} nếu đơn được freeship.
     */
    public double calculateShippingFee(Order order, String shippingType) {

        // Guard Clause – BR-01: Đơn hàng >= 500.000đ được miễn phí hoàn toàn,
        // không phụ thuộc vào loại vận chuyển hay trạng thái thành viên.
        // Sửa lỗi: đổi ">" thành ">=" để đơn hàng tròn 500.000đ cũng được freeship.
        boolean isEligibleForFreeship = order.getTotalAmount() >= FREESHIP_THRESHOLD;
        if (isEligibleForFreeship) {
            return 0;
        }

        // BR-02: Xác định phí vận chuyển cơ bản theo loại dịch vụ
        double baseFee = "EXPRESS".equals(shippingType)
                ? EXPRESS_SHIPPING_FEE
                : STANDARD_SHIPPING_FEE;

        // BR-03: Thành viên được giảm 50% phí vận chuyển
        // (chỉ áp dụng khi đơn không được freeship, đã được bảo đảm bởi guard clause trên)
        if (order.isMember()) {
            return baseFee * MEMBER_SHIPPING_DISCOUNT;
        }

        return baseFee;
    }
}
```

---

## 5. PHÂN TÍCH SO SÁNH TRƯỚC VÀ SAU REFACTOR

| Tiêu chí | Code gốc | Code sau Refactor |
|---|---|---|
| **Lỗi toán tử** | ❌ `> 500000` (sai) | ✅ `>= FREESHIP_THRESHOLD` (đúng) |
| **Dùng hằng số** | ❌ Magic number `500000` | ✅ `FREESHIP_THRESHOLD` |
| **Cấu trúc điều kiện** | ❌ If-else lồng 3 cấp | ✅ Early Return + Guard Clause |
| **Tên biến** | ❌ `fee` (mơ hồ) | ✅ `isEligibleForFreeship`, `baseFee` |
| **Đọc hiểu** | ❌ Phải trace từng nhánh | ✅ Đọc tuần tự, rõ ý định |
| **Javadoc** | ❌ Không có | ✅ Đầy đủ `@param`, `@return` |
| **Dễ bảo trì** | ❌ Thay đổi ngưỡng → sửa 2 chỗ | ✅ Chỉ sửa 1 hằng số |

### Điểm cải tiến quan trọng nhất:

- **Early Return (Guard Clause):** Loại bỏ hoàn toàn khối `else` lồng nhau. Đọc code như đọc quy trình: xét freeship trước → xét member → tính fee thường.
- **Biến đặt tên nghiệp vụ:** `isEligibleForFreeship` tường minh hơn `fee == 0`, developer đọc ngay hiểu ý định mà không cần trace logic.
- **Sử dụng hằng số nhất quán:** Dùng `FREESHIP_THRESHOLD` trong điều kiện thay vì magic number `500000`, đảm bảo khi BA thay đổi ngưỡng sang `600.000đ` chỉ cần sửa 1 dòng.

---

> 💡 **Bài học:** Lỗi logic ẩn (`>` vs `>=`) không bao giờ bị phát hiện nếu AI không được cung cấp Business Rules để đối chiếu. Prompt tốt = cung cấp "nguồn sự thật" (Business Rule) + yêu cầu AI đối chiếu tường minh, thay vì chỉ nói "tìm lỗi giùm tôi".
