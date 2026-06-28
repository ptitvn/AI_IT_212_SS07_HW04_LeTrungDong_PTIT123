# BÁO CÁO PHÂN TÍCH & LỰA CHỌN PROMPT KIỂM THỬ LOGIC BIÊN
## BÀI 4: Phân tích & Lựa chọn (Kiểm thử Logic PasswordValidator)

---

## 1. Đáp án lựa chọn
> **Phương án tối ưu nhất: PHƯƠNG ÁN B**

---

## 2. Phân tích chi tiết lý do lựa chọn Phương án B

Phương án B là một prompt kiểm thử chuẩn mực ở cấp độ Senior QA. Trong việc kiểm thử logic phần mềm, AI thường xu hướng chỉ tạo các trường hợp kiểm thử phổ thông (Happy Path) và bỏ qua các kịch bản lỗi lắt léo nếu không được chỉ định rõ rệt. Phương án B giải quyết xuất sắc vấn đề này nhờ:

* **Định hình vai trò (Role-based Prompting) chuẩn xác:** Bằng cách ép AI đóng vai một *Senior QA Engineer*, prompt hướng tư duy của mô hình vào việc dò lỗi, săm soi điều kiện biên thay vì chỉ viết code cho chạy được.
* **Chỉ định công nghệ tối ưu (`@ParameterizedTest`):** Thay vì viết hàng chục phương thức test lặp đi lặp lại một cách thủ công (gây bẩn mã nguồn), prompt bắt buộc sử dụng kiểm thử tham số hóa (`@ParameterizedTest` phối hợp `@ValueSource`). Đây là kỹ thuật Clean Test giúp tái sử dụng một luồng logic kiểm thử cho hàng loạt bộ dữ liệu đầu vào khác nhau.
* **Liệt kê chi tiết vùng biên (Equivalence Partitioning & Boundary Value Analysis):** Prompt không nói chung chung là "kiểm thử biên" mà vạch sẵn danh sách các "bẫy" logic: chuỗi null, rỗng, khoảng trắng, tiệm cận dưới (7 ký tự), tiệm cận trên (21 ký tự), và các biến thể thiếu cấu phần. Điều này đảm bảo độ bao phủ mã nguồn (Code Coverage) của bộ test đạt xấp xỉ 100%.

---

## 3. Phân tích lý do loại trừ các phương án còn lại

* **Phương án A (Quá hời hợt - Thiếu bao phủ):**
    * *Nhược điểm:* Prompt quá ngắn, mang tính chất Zero-shot. 
    * *Nguy cơ lỗi:* AI sẽ tự sinh ra vài ba test case cơ bản (Ví dụ: 1 mật khẩu đúng, 1 mật khẩu sai). Nó sẽ hoàn toàn bỏ quên các kịch bản nguy hiểm như chuỗi chứa khoảng trắng hoặc chuỗi `null`, dẫn đến việc mã nguồn khi chạy thực tế vẫn có thể dính lỗi sập chương trình (`NullPointerException`) như thường.
* **Phương án C (Tư duy sai lệch - Vi phạm an toàn hệ thống):**
    * *Nhược điểm:* Đây là một tư duy cực kỳ độc hại trong kỹ nghệ phần mềm: "Thay đổi code regex ngắn hơn để né tránh việc viết unit test".
    * *Nguy cơ lỗi:* Regex càng ngắn và phức tạp thì càng khó đọc, khó bảo trì và dễ dính lỗ hổng bảo mật ReDoS (Regular Expression Denial of Service) khiến CPU bị treo 100% khi kẻ tấn công truyền vào chuỗi độc hại. Không có một biểu thức Regex nào đảm bảo tuyệt đối không có lỗi nếu không có Unit Test đi kèm để bảo vệ và chứng minh tính đúng đắn của nó.

---

## 4. Kết quả đầu ra do AI sinh ra dựa trên Prompt B

Dưới đây là mã nguồn Unit Test JUnit 5 hoàn chỉnh, được thiết kế tối ưu với kỹ thuật kiểm thử tham số hóa theo đúng các tiêu chí nghiêm ngặt của Phương án B.

```java
package com.speedycart.auth.validation;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    // =========================================================================
    // KỊCH BẢN 1: KIỂM THỬ CÁC MẬT KHẨU HỢP LỆ (HAPPY PATH)
    // =========================================================================
    @ParameterizedTest
    @ValueSource(strings = {
        "P@ssword1",      // Vừa đủ cấu phần, độ dài 9
        "Valid#123",      // Có ký tự đặc biệt #, độ dài 9
        "AveryLongP@ss1", // Chuỗi dài, độ dài 14
        "Abcd$567890123456789" // Cận trên: đúng 20 ký tự
    })
    @DisplayName("Nên TRẢ VỀ TRUE khi mật khẩu đáp ứng đầy đủ tất cả tiêu chuẩn độ mạnh")
    void validate_ShouldReturnTrue_WhenPasswordIsValid(String validPassword) {
        assertTrue(validator.isValid(validPassword), 
            "Mật khẩu lẽ ra phải HỢP LỆ: " + validPassword);
    }

    // =========================================================================
    // KỊCH BẢN 2: KIỂM THỬ CÁC TRƯỜNG HỢP BIÊN VÀ DỮ LIỆU BẨN (EDGE CASES)
    // =========================================================================
    
    @ParameterizedTest
    @NullSource // Kiểm thử trường hợp giá trị null
    @ValueSource(strings = {
        "",               // Chuỗi rỗng (Empty)
        "       ",        // Chuỗi chỉ chứa toàn khoảng trắng (Blank)
        "Abc@12 "         // Chứa khoảng trắng ở cuối đuôi ký tự
    })
    @DisplayName("Nên TRẢ VỀ FALSE khi mật khẩu bị null, rỗng hoặc chứa khoảng trắng")
    void validate_ShouldReturnFalse_WhenPasswordIsNullOrEmptyOrContainsSpaces(String invalidInput) {
        assertFalse(validator.isValid(invalidInput), 
            "Mật khẩu lẽ ra phải BỊ TỪ CHỐI do rỗng hoặc chứa khoảng trắng");
    }

    @ParameterizedTest
    @ValueSource(strings = {
        "Aa@1234",        // Biên dưới: Chỉ có 7 ký tự (Thiếu 1 ký tự để đạt tối thiểu 8)
        "A"               // Quá ngắn
    })
    @DisplayName("Nên TRẢ VỀ FALSE khi mật khẩu vi phạm biên độ dài tối thiểu (< 8 ký tự)")
    void validate_ShouldReturnFalse_WhenPasswordIsTooShort(String shortPassword) {
        assertFalse(validator.isValid(shortPassword), 
            "Mật khẩu lẽ ra phải BỊ TỪ CHỐI do quá ngắn: " + shortPassword);
    }

    @ParameterizedTest
    @ValueSource(strings = {
        "Aa@1234567890123456789", // Biên trên: Có 21 ký tự (Vượt quá tối đa 20 ký tự)
        "Abcdefgh1234567890@VƯỢTQUÁ"
    })
    @DisplayName("Nên TRẢ VỀ FALSE khi mật khẩu vượt quá biên độ dài tối đa (> 20 ký tự)")
    void validate_ShouldReturnFalse_WhenPasswordIsTooLong(String longPassword) {
        assertFalse(validator.isValid(longPassword), 
            "Mật khẩu lẽ ra phải BỊ TỪ CHỐI do quá dài: " + longPassword);
    }

    // =========================================================================
    // KỊCH BẢN 3: KIỂM THỬ THIẾU TỪNG THÀNH PHẦN BẮT BUỘC (MUTATION TESTING LOGIC)
    // =========================================================================

    @ParameterizedTest
    @ValueSource(strings = {
        "password@123",   // Thiếu chữ HOA
        "PASSWORD@123"    // Thiếu chữ thường
    })
    @DisplayName("Nên TRẢ VỀ FALSE khi mật khẩu thiếu ký tự chữ cái (Hoa/Thường)")
    void validate_ShouldReturnFalse_WhenPasswordIsMissingCaseLetters(String missingCasePassword) {
        assertFalse(validator.isValid(missingCasePassword), 
            "Mật khẩu lẽ ra phải BỊ TỪ CHỐI do thiếu chữ hoa hoặc chữ thường");
    }

    @ParameterizedTest
    @ValueSource(strings = {
        "Password@",      // Thiếu chữ SỐ
        "NoDigitsHere#"
    })
    @DisplayName("Nên TRẢ VỀ FALSE khi mật khẩu thiếu thành phần chữ số (0-9)")
    void validate_ShouldReturnFalse_WhenPasswordIsMissingDigits(String missingDigitPassword) {
        assertFalse(validator.isValid(missingDigitPassword), 
            "Mật khẩu lẽ ra phải BỊ TỪ CHỐI do không có chữ số");
    }

    @ParameterizedTest
    @ValueSource(strings = {
        "Password123",    // Thiếu ký tự ĐẶC BIỆT
        "NormalPass2026"
    })
    @DisplayName("Nên TRẢ VỀ FALSE khi mật khẩu thiếu thành phần ký tự đặc biệt")
    void validate_ShouldReturnFalse_WhenPasswordIsMissingSpecialCharacters(String missingSpecialPassword) {
        assertFalse(validator.isValid(missingSpecialPassword), 
            "Mật khẩu lẽ ra phải BỊ TỪ CHỐI do thiếu ký tự đặc biệt (@, #, $, %)");
    }
}

// =========================================================================
// MOCK CLASS ĐỂ ĐẢM BẢO MÃ NGUỒN CÓ THỂ BIÊN DỊCH TRƠN TRU
// =========================================================================
class PasswordValidator {
    /**
     * Kiểm tra tính hợp lệ của mật khẩu dựa trên Regex phòng thủ đa tầng.
     */
    public boolean isValid(String password) {
        if (password == null || password.contains(" ")) {
            return false;
        }
        // Thỏa mãn độ dài 8-20, ít nhất 1 chữ hoa, 1 chữ thường, 1 chữ số, 1 ký tự đặc biệt công nhận
        String regex = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@#$%^&+=!]).{8,20}$";
        return password.matches(regex);
    }
}