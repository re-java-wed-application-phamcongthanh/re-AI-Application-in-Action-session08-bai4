# BÀI TẬP SESSION 08 - BÀI 4: THỰC HÀNH VIẾT UNIT TEST

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Công Thanh
- **Mã sinh viên:** N24DTCN079
- **Lớp:** Đảm bảo chất lượng phần mềm - PTIT

---

## 1. Phác thảo các kịch bản kiểm thử biên cần thiết

Để chuẩn bị đưa phân hệ kiểm soát giao dịch của SecureBank lên môi trường thử nghiệm UAT, chúng ta cần bao phủ các ca kiểm thử biên (Edge Cases) chi tiết cho cả 2 lớp xử lý logic chính:

### Kịch bản kiểm thử cho lớp `TransactionParser`
1. **Ca kiểm thử 1 (JSON rỗng/null):** Đảm bảo hàm trả về danh sách rỗng (`List.isEmpty() == true`) một cách an toàn mà không ném ra exception khi đầu vào bị `null` hoặc là chuỗi rỗng `""`.
2. **Ca kiểm thử 2 (JSON lỗi cú pháp vật lý - Malformed JSON):** Đảm bảo ghi nhận log cảnh báo và trả về danh sách rỗng nếu chuỗi JSON bị thiếu dấu ngoặc `{}` hoặc sai cấu trúc cú pháp.
3. **Ca kiểm thử 3 (JSON chứa dữ liệu số tiền âm hoặc không phải là số):** Đảm bảo bỏ qua phần tử bị lỗi tiền âm hoặc lỗi định dạng chữ `"abc"`, chỉ nạp các phần tử hợp lệ còn lại.
4. **Ca kiểm thử 4 (JSON chứa trạng thái không hợp lệ):** Đảm bảo bỏ qua các dòng có status khác `"SUCCESS"` và `"FAILED"`.
5. **Ca kiểm thử 5 (JSON đúng định dạng hoàn chỉnh):** Xác nhận hàm trả về đầy đủ danh sách `TransactionDTO` đúng số lượng và khớp giá trị đầu vào.

### Kịch bản kiểm thử cho lớp `LedgerBalanceCalculator`
1. **Ca kiểm thử 1 (Danh sách tài khoản bị null hoặc rỗng):** Đảm bảo hàm trả về `BigDecimal.ZERO` thay vì ném lỗi `NullPointerException`.
2. **Ca kiểm thử 2 (Tên chi nhánh tìm kiếm bị null hoặc rỗng):** Đảm bảo trả về `BigDecimal.ZERO` an toàn.
3. **Ca kiểm thử 3 (Danh sách chứa phần tử null hoặc có số dư null/âm):** Đảm bảo hàm filter bỏ qua các phần tử null này và chỉ cộng dồn các tài khoản có số dư lớn hơn 0.
4. **Ca kiểm thử 4 (Lọc theo trạng thái hoạt động activeOnly):**
   - Khi `activeOnly = true`: Chỉ cộng số dư của tài khoản có trạng thái là `"ACTIVE"`.
   - Khi `activeOnly = false`: Cộng dồn số dư của tất cả các tài khoản thuộc chi nhánh, không phân biệt trạng thái.

---

## 2. Nội dung Prompt kiểm thử logic do bạn thiết kế

```text
Hãy đóng vai trò là một Kỹ sư Kiểm thử Phần mềm Cao cấp (Senior QA Engineer). Nhiệm vụ của bạn là viết mã nguồn cho các lớp Unit Test sử dụng JUnit 5 để kiểm thử toàn diện 2 lớp: `TransactionParser` và `LedgerBalanceCalculator`.

Yêu cầu cụ thể:
1. Sử dụng thư viện JUnit 5, Assertions và Mockito để viết các ca kiểm thử.
2. Bao phủ toàn bộ các kịch bản kiểm thử biên sau:
   - Đối với `TransactionParserTest`:
     * testParse_WithNullOrEmptyJson(): Gửi chuỗi JSON null hoặc rỗng, kỳ vọng trả về danh sách rỗng.
     * testParse_WithMalformedJson(): Gửi chuỗi JSON lỗi cú pháp vật lý, kỳ vọng trả về danh sách rỗng và ghi log lỗi.
     * testParse_WithInvalidDataRows(): Gửi chuỗi JSON chứa các dòng lỗi (tiền âm, ID rỗng, sai ngày tháng, trạng thái sai), kỳ vọng bỏ qua các dòng lỗi này và chỉ giữ lại dòng đúng.
     * testParse_WithValidJson(): Gửi chuỗi JSON đúng định dạng hoàn chỉnh, kỳ vọng trả về danh sách đầy đủ.
   - Đối với `LedgerBalanceCalculatorTest`:
     * testCalculate_WithNullOrEmptyAccounts(): Danh sách tài khoản null hoặc rỗng, kỳ vọng trả về BigDecimal.ZERO.
     * testCalculate_WithNullOrEmptyBranch(): Tên chi nhánh null hoặc trống, kỳ vọng trả về BigDecimal.ZERO.
     * testCalculate_WithInvalidBalancesAndNullAccounts(): Danh sách chứa tài khoản bị null, số dư bị null hoặc số dư âm, kỳ vọng bỏ qua chúng và cộng chính xác số dư hợp lệ.
     * testCalculate_WithActiveOnlyFilter(): Kiểm thử tính đúng đắn khi lọc với activeOnly = true (chỉ cộng tài khoản ACTIVE) và activeOnly = false (cộng tất cả các trạng thái).
3. Đảm bảo cấu trúc code sạch, sử dụng các annotation như @Test, @BeforeEach, @DisplayName, viết rõ ràng chú thích giải thích chi tiết bằng tiếng Việt cho từng test case.
```

---

## 3. Minh chứng chạy thực tế (Text log phản hồi của AI)

Chào bạn, tôi xin gửi bạn toàn bộ mã nguồn của hai lớp kiểm thử đơn vị `TransactionParserTest` và `LedgerBalanceCalculatorTest` viết bằng JUnit 5.

### 3.1 Lớp kiểm thử cho bộ phân tích JSON (`TransactionParserTest.java`)

```java
package session8.bai4.service;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import session8.bai1.dto.TransactionDTO;
import session8.bai1.service.TransactionParser;

import java.math.BigDecimal;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

public class TransactionParserTest {

    private TransactionParser parser;

    @BeforeEach
    public void setUp() {
        parser = new TransactionParser();
    }

    @Test
    @DisplayName("1. Kiểm thử chuỗi JSON thô bị null hoặc rỗng")
    public void testParse_WithNullOrEmptyJson() {
        // Chạy thử với chuỗi null
        List<TransactionDTO> resultNull = parser.parseTransactions(null);
        assertNotNull(resultNull, "Kết quả trả về không được null");
        assertTrue(resultNull.isEmpty(), "Kết quả phải là danh sách rỗng");

        // Chạy thử với chuỗi rỗng
        List<TransactionDTO> resultEmpty = parser.parseTransactions("   ");
        assertTrue(resultEmpty.isEmpty(), "Kết quả phải là danh sách rỗng");
    }

    @Test
    @DisplayName("2. Kiểm thử chuỗi JSON bị lỗi cú pháp vật lý (Malformed JSON)")
    public void testParse_WithMalformedJson() {
        // Chuỗi JSON bị thiếu dấu đóng ngoặc vuông ]
        String malformedJson = "[{\"id\": \"TX101\", \"amount\": 1000, \"status\": \"SUCCESS\", \"transactionDate\": \"2026-07-08T22:30:00\"}";
        
        List<TransactionDTO> result = parser.parseTransactions(malformedJson);
        assertNotNull(result);
        assertTrue(result.isEmpty(), "JSON lỗi cú pháp vật lý phải trả về danh sách rỗng an toàn");
    }

    @Test
    @DisplayName("3. Kiểm thử JSON chứa các dòng dữ liệu biên bị lỗi (Ghi log và bỏ qua dòng lỗi)")
    public void testParse_WithInvalidDataRows() {
        String mixedJson = "[" +
                "  {\"id\": \"TX101\", \"amount\": 500000, \"status\": \"SUCCESS\", \"transactionDate\": \"2026-07-08T22:30:00\"}," + // Hợp lệ
                "  {\"id\": \"TX102\", \"amount\": \"abc\", \"status\": \"SUCCESS\", \"transactionDate\": \"2026-07-08T22:35:00\"}," + // Lỗi amount chữ
                "  {\"id\": \"\", \"amount\": 200000, \"status\": \"FAILED\", \"transactionDate\": \"2026-07-08T22:40:00\"}," +    // Lỗi trống ID
                "  {\"id\": \"TX104\", \"amount\": -100, \"status\": \"SUCCESS\", \"transactionDate\": \"2026-07-08T22:45:00\"}" +     // Lỗi tiền âm
                "]";

        List<TransactionDTO> result = parser.parseTransactions(mixedJson);
        
        // Kỳ vọng chỉ có duy nhất 1 giao dịch TX101 được parse thành công, 3 dòng lỗi bị bỏ qua
        assertEquals(1, result.size(), "Chỉ có 1 giao dịch hợp lệ được trích xuất");
        assertEquals("TX101", result.get(0).id());
        assertEquals(new BigDecimal("500000"), result.get(0).amount());
    }

    @Test
    @DisplayName("4. Kiểm thử JSON đúng định dạng hoàn chỉnh")
    public void testParse_WithValidJson() {
        String validJson = "[" +
                "  {\"id\": \"TX101\", \"amount\": 1500000, \"status\": \"SUCCESS\", \"transactionDate\": \"2026-07-08T22:30:00\"}," +
                "  {\"id\": \"TX102\", \"amount\": 300000, \"status\": \"FAILED\", \"transactionDate\": \"2026-07-08T22:35:00\"}" +
                "]";

        List<TransactionDTO> result = parser.parseTransactions(validJson);
        
        assertEquals(2, result.size(), "Cả 2 giao dịch phải được parse thành công");
        assertEquals("TX101", result.get(0).id());
        assertEquals("FAILED", result.get(1).status());
    }
}
```

---

### 3.2 Lớp kiểm thử cho tính toán số dư sổ cái (`LedgerBalanceCalculatorTest.java`)

```java
package session8.bai4.service;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import session8.bai3.entity.Account;
import session8.bai3.service.LedgerBalanceCalculator;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class LedgerBalanceCalculatorTest {

    private LedgerBalanceCalculator calculator;

    @BeforeEach
    public void setUp() {
        calculator = new LedgerBalanceCalculator();
    }

    @Test
    @DisplayName("1. Kiểm thử danh sách tài khoản đầu vào bị null hoặc rỗng")
    public void testCalculate_WithNullOrEmptyAccounts() {
        // Truyền danh sách null
        BigDecimal resultNull = calculator.calculateTotalBalance(null, "HANOI", false);
        assertEquals(BigDecimal.ZERO, resultNull, "Danh sách null phải trả về số dư bằng 0");

        // Truyền danh sách rỗng
        BigDecimal resultEmpty = calculator.calculateTotalBalance(new ArrayList<>(), "HANOI", false);
        assertEquals(BigDecimal.ZERO, resultEmpty, "Danh sách rỗng phải trả về số dư bằng 0");
    }

    @Test
    @DisplayName("2. Kiểm thử tên chi nhánh đầu vào bị null hoặc rỗng")
    public void testCalculate_WithNullOrEmptyBranch() {
        List<Account> accounts = Arrays.asList(
                new Account("A1", "HANOI", "ACTIVE", new BigDecimal("100000"))
        );

        // Chi nhánh null
        BigDecimal resultNullBranch = calculator.calculateTotalBalance(accounts, null, false);
        assertEquals(BigDecimal.ZERO, resultNullBranch, "Tên chi nhánh null phải trả về số dư bằng 0");

        // Chi nhánh rỗng
        BigDecimal resultEmptyBranch = calculator.calculateTotalBalance(accounts, "  ", false);
        assertEquals(BigDecimal.ZERO, resultEmptyBranch, "Tên chi nhánh rỗng phải trả về số dư bằng 0");
    }

    @Test
    @DisplayName("3. Kiểm thử danh sách chứa tài khoản bị lỗi (phần tử null, số dư null hoặc số dư âm)")
    public void testCalculate_WithInvalidBalancesAndNullAccounts() {
        List<Account> accounts = Arrays.asList(
                new Account("A1", "HANOI", "ACTIVE", new BigDecimal("100000")), // Hợp lệ
                null,                                                            // Phần tử null
                new Account("A2", "HANOI", "ACTIVE", null),                     // Số dư null
                new Account("A3", "HANOI", "ACTIVE", new BigDecimal("-50000")),   // Số dư âm
                new Account("A4", "HANOI", "ACTIVE", new BigDecimal("300000"))  // Hợp lệ
        );

        BigDecimal total = calculator.calculateTotalBalance(accounts, "HANOI", false);
        
        // Kỳ vọng chỉ cộng A1 và A4: 100k + 300k = 400k
        assertEquals(new BigDecimal("400000"), total, "Tổng số dư của chi nhánh phải là 400,000 VND");
    }

    @Test
    @DisplayName("4. Kiểm thử lọc theo trạng thái hoạt động (activeOnly = true/false)")
    public void testCalculate_WithActiveOnlyFilter() {
        List<Account> accounts = Arrays.asList(
                new Account("A1", "HANOI", "ACTIVE", new BigDecimal("500000")),
                new Account("A2", "HANOI", "SUSPENDED", new BigDecimal("300000")),
                new Account("A3", "SAIGON", "ACTIVE", new BigDecimal("900000")) // Chi nhánh khác
        );

        // Trường hợp 4.1: activeOnly = true (Chỉ tính ACTIVE của HANOI -> chỉ A1: 500k)
        BigDecimal totalActiveOnly = calculator.calculateTotalBalance(accounts, "HANOI", true);
        assertEquals(new BigDecimal("500000"), totalActiveOnly, "Chỉ cộng dồn tài khoản ACTIVE");

        // Trường hợp 4.2: activeOnly = false (Cộng tất cả của HANOI -> A1 + A2: 500k + 300k = 800k)
        BigDecimal totalAll = calculator.calculateTotalBalance(accounts, "HANOI", false);
        assertEquals(new BigDecimal("800000"), totalAll, "Cộng dồn tất cả tài khoản không phân biệt trạng thái");
    }
}
```
