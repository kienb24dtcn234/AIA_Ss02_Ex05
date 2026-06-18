# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

## Mô tả bối cảnh và ý đồ thiết kế quy trình 2 bước

Hệ thống GreenBus cần class `TicketValidator` kiểm tra mã vé xe khách theo quy tắc nghiệp vụ phức tạp (format, mã tỉnh, ngày hợp lệ, không được là ngày quá khứ). Thay vì tin tưởng mù quáng vào code AI sinh ra lần đầu, tôi thiết kế quy trình **2 bước kiểm chứng chéo**:

- **Bước 1 (Code Generation):** Yêu cầu AI sinh mã nguồn đầy đủ với tất cả ràng buộc nghiệp vụ.
- **Bước 2 (AI Auditing):** Dùng một prompt độc lập để AI đóng vai "Kỹ sư kiểm thử bảo mật" rà soát lại code từ Bước 1, tìm lỗi logic tiềm ẩn mà lần sinh đầu có thể bỏ sót.

Quy trình này đảm bảo nguyên tắc "Zero Trust" — không tin tưởng tuyệt đối vào đầu ra AI mà luôn có bước phản biện độc lập.

---

## Bước 1: Prompt sinh mã nguồn (Code Generation Prompt)

> Hãy viết một class `TicketValidator` bằng Java để kiểm tra tính hợp lệ của mã vé xe khách GreenBus. Quy tắc nghiệp vụ:
>
> 1. Mã vé bắt đầu bằng tiền tố "BUS-".
> 2. Tiếp theo là mã tỉnh/thành phố gồm đúng 2 ký tự chữ IN HOA (VD: HN, SG, DN).
> 3. Tiếp theo là dấu "-" và 6 chữ số theo định dạng YYMMDD (năm-tháng-ngày).
> 4. Ngày đi xe KHÔNG được là ngày trong quá khứ (phải >= ngày hiện tại).
>
> Yêu cầu kỹ thuật:
> - Sử dụng `java.time.LocalDate` để xử lý ngày tháng.
> - Xử lý tất cả trường hợp biên: mã vé null, chuỗi rỗng, định dạng ngày không hợp lệ (ngày 32, tháng 13...).
> - Phương thức `validate(String ticketCode)` trả về `boolean`.
> - Viết kèm hàm `main` để kiểm thử với các trường hợp: mã hợp lệ, mã sai format, ngày quá khứ, ngày không tồn tại.

## Bước 2: Prompt kiểm chứng độc lập (AI Auditing Prompt)

> Hãy đóng vai một Kỹ sư Kiểm thử Bảo mật Độc lập (Security QA Engineer). Nhiệm vụ của bạn là rà soát đoạn mã Java class `TicketValidator` dưới đây và tìm ra TẤT CẢ các lỗi logic tiềm ẩn, edge case chưa được xử lý, hoặc rủi ro bảo mật. Cụ thể hãy kiểm tra:
>
> 1. Cách phân tích ngày tháng có gặp lỗi khi chuyển giao năm mới không (VD: 251231 → 260101)?
> 2. Xử lý múi giờ hệ thống có ảnh hưởng đến so sánh ngày không?
> 3. Có nguy cơ NullPointerException khi cắt chuỗi (substring) không?
> 4. Regex hoặc logic validate có bỏ sót trường hợp nào không?
> 5. Ngày 29/02 năm nhuận có được xử lý đúng không?
>
> Sau khi liệt kê lỗi, hãy cung cấp phiên bản code đã sửa hoàn chỉnh.
>
> [DÁN CODE TỪ BƯỚC 1 VÀO ĐÂY]

---

## Minh chứng thực tế

### Bước 1: Mã nguồn Java sinh ra lần đầu

```
Prompt đã gửi: [Prompt Bước 1 như trên]

Phản hồi từ AI:
```

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class TicketValidator {

    public static boolean validate(String ticketCode) {
        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }

        // Kiểm tra tiền tố "BUS-"
        if (!ticketCode.startsWith("BUS-")) {
            return false;
        }

        // Kiểm tra độ dài tổng: BUS-XX-YYMMDD = 13 ký tự
        if (ticketCode.length() != 13) {
            return false;
        }

        // Kiểm tra mã tỉnh: 2 ký tự in hoa tại vị trí 4-5
        String cityCode = ticketCode.substring(4, 6);
        if (!cityCode.matches("[A-Z]{2}")) {
            return false;
        }

        // Kiểm tra dấu gạch ngang tại vị trí 6
        if (ticketCode.charAt(6) != '-') {
            return false;
        }

        // Kiểm tra 6 chữ số ngày tại vị trí 7-12
        String dateStr = ticketCode.substring(7, 13);
        if (!dateStr.matches("\\d{6}")) {
            return false;
        }

        // Parse ngày theo định dạng YYMMDD
        try {
            int year = Integer.parseInt(dateStr.substring(0, 2)) + 2000;
            int month = Integer.parseInt(dateStr.substring(2, 4));
            int day = Integer.parseInt(dateStr.substring(4, 6));

            LocalDate ticketDate = LocalDate.of(year, month, day);
            LocalDate today = LocalDate.now();

            // Ngày đi không được trong quá khứ
            return !ticketDate.isBefore(today);
        } catch (Exception e) {
            return false;
        }
    }

    public static void main(String[] args) {
        System.out.println(validate("BUS-HN-260615")); // true
        System.out.println(validate("BUS-SG-260101")); // true
        System.out.println(validate("BUS-DN-200101")); // false (quá khứ)
        System.out.println(validate(null));              // false
        System.out.println(validate(""));                // false
        System.out.println(validate("TKT-HN-260615")); // false (sai tiền tố)
        System.out.println(validate("BUS-HN-261332")); // false (tháng 13, ngày 32)
    }
}
```

### Bước 2: AI kiểm duyệt chỉ ra lỗi

```
Prompt đã gửi: [Prompt Bước 2 kèm code Bước 1]

Phản hồi từ AI - Các lỗi tiềm ẩn được phát hiện:

1. **Múi giờ (Timezone):** `LocalDate.now()` sử dụng múi giờ mặc định của hệ thống.
   Nếu server đặt ở UTC mà người dùng ở GMT+7, so sánh ngày có thể sai lệch
   vào thời điểm giao ngày (23:00 UTC = 06:00 sáng hôm sau tại Việt Nam).
   → Sửa: Dùng `LocalDate.now(ZoneId.of("Asia/Ho_Chi_Minh"))` để cố định múi giờ.

2. **Catch Exception quá rộng:** `catch (Exception e)` nuốt mọi lỗi kể cả
   NullPointerException, ArrayIndexOutOfBoundsException. Nên bắt cụ thể
   `DateTimeException` để phân biệt lỗi ngày không hợp lệ với lỗi hệ thống.

3. **Năm nhuận 29/02:** Code hiện tại xử lý đúng nhờ `LocalDate.of()` tự ném
   DateTimeException khi ngày không tồn tại. Tuy nhiên cần kiểm thử rõ ràng.

4. **Thiếu kiểm tra danh sách mã tỉnh hợp lệ:** Hiện tại chấp nhận bất kỳ
   2 ký tự in hoa nào (VD: "ZZ", "XX"). Nên có whitelist mã tỉnh thực tế.
```

### Mã nguồn Java tối ưu cuối cùng (sau kiểm duyệt)

```java
import java.time.DateTimeException;
import java.time.LocalDate;
import java.time.ZoneId;
import java.util.Set;

public class TicketValidator {

    private static final Set<String> VALID_CITY_CODES = Set.of(
        "HN", "SG", "DN", "HP", "CT", "HD", "HU", "NA", "BN", "QN"
    );

    private static final ZoneId VIETNAM_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");

    public static boolean validate(String ticketCode) {
        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }

        if (!ticketCode.startsWith("BUS-")) {
            return false;
        }

        if (ticketCode.length() != 13) {
            return false;
        }

        String cityCode = ticketCode.substring(4, 6);
        if (!VALID_CITY_CODES.contains(cityCode)) {
            return false;
        }

        if (ticketCode.charAt(6) != '-') {
            return false;
        }

        String dateStr = ticketCode.substring(7, 13);
        if (!dateStr.matches("\\d{6}")) {
            return false;
        }

        try {
            int year = Integer.parseInt(dateStr.substring(0, 2)) + 2000;
            int month = Integer.parseInt(dateStr.substring(2, 4));
            int day = Integer.parseInt(dateStr.substring(4, 6));

            LocalDate ticketDate = LocalDate.of(year, month, day);
            LocalDate today = LocalDate.now(VIETNAM_ZONE);

            return !ticketDate.isBefore(today);
        } catch (DateTimeException e) {
            return false;
        }
    }

    public static void main(String[] args) {
        System.out.println(validate("BUS-HN-260615")); // true
        System.out.println(validate("BUS-SG-260101")); // true
        System.out.println(validate("BUS-DN-200101")); // false (quá khứ)
        System.out.println(validate(null));              // false
        System.out.println(validate(""));                // false
        System.out.println(validate("TKT-HN-260615")); // false (sai tiền tố)
        System.out.println(validate("BUS-HN-261332")); // false (tháng 13 ngày 32)
        System.out.println(validate("BUS-ZZ-260615")); // false (mã tỉnh không hợp lệ)
        System.out.println(validate("BUS-HN-240229")); // true (năm nhuận 2024)
        System.out.println(validate("BUS-HN-250229")); // false (2025 không nhuận)
    }
}
```
