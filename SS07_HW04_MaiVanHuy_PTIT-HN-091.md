# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## Đáp án lựa chọn: **B**

### Phân tích tại sao phương án B tối ưu nhất dựa trên kỹ năng đặt prompt kiểm thử logic

| Tiêu chí | Phương án B |
|---|---|
| **Vai trò rõ ràng** | Senior QA Engineer – định hướng AI vào góc nhìn kiểm thử chuyên sâu |
| **Framework cụ thể** | JUnit 5, `@ParameterizedTest`, `@ValueSource`, `Assertions` |
| **Bao phủ biên (Edge Cases)** | Liệt kê đầy đủ: null, rỗng, khoảng trắng, 7 ký tự, 21 ký tự, thiếu từng thành phần bắt buộc |
| **Cấu trúc output** | Yêu cầu mã nguồn + giải thích tiếng Việt → dễ kiểm chứng |
| **Không suy diễn sai** | Không yêu cầu sửa logic gốc, chỉ viết test → đúng trọng tâm |

### Lý do loại trừ A và C

**Phương án A** – Quá chung chung: không chỉ rõ framework (JUnit 4 hay 5?), không yêu cầu `ParameterizedTest`, không liệt kê edge cases → AI dễ bỏ sót các trường hợp biên quan trọng (null, thiếu ký tự đặc biệt, 21 ký tự...).

**Phương án C** – Sai hoàn toàn: yêu cầu viết lại hàm `PasswordValidator` thay vì viết unit test, trái với đề bài. Việc dùng regex "ngắn hơn" có thể làm giảm độ chính xác của validation, và đặc biệt là **không sinh test case nào cả**.

---

### Mã nguồn JUnit 5 test class do AI sinh ra (từ prompt B)

```java
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;

class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
        "Abcdef1@",
        "Strong#Pass1",
        "P@ssw0rdLong20!",
        "Aa1@bbbbbbbbbbbbbb"
    })
    void testValidPasswords(String password) {
        Assertions.assertTrue(validator.isValid(password),
            "Password should be valid: " + password);
    }

    @ParameterizedTest
    @ValueSource(strings = {
        "",
        "   ",
        "abcdefgh",
        "ABCDEFGH",
        "12345678",
        "@@@@@@@@",
        "Ab1@def",
        "Abcdef1@abcdefghijklmno"
    })
    void testInvalidPasswords(String password) {
        Assertions.assertFalse(validator.isValid(password),
            "Password should be invalid: " + password);
    }

    @Test
    void testNullPassword() {
        Assertions.assertThrows(IllegalArgumentException.class,
            () -> validator.isValid(null));
    }

    @Test
    void testMissingUppercase() {
        Assertions.assertFalse(validator.isValid("abcdef1@"),
            "Should fail: missing uppercase letter");
    }

    @Test
    void testMissingLowercase() {
        Assertions.assertFalse(validator.isValid("ABCDEF1@"),
            "Should fail: missing lowercase letter");
    }

    @Test
    void testMissingDigit() {
        Assertions.assertFalse(validator.isValid("Abcdefg@"),
            "Should fail: missing digit");
    }

    @Test
    void testMissingSpecialChar() {
        Assertions.assertFalse(validator.isValid("Abcdef12"),
            "Should fail: missing special character");
    }

    @Test
    void testTooShort() {
        Assertions.assertFalse(validator.isValid("Ab1@def"),
            "Should fail: only 7 characters");
    }

    @Test
    void testTooLong() {
        Assertions.assertFalse(validator.isValid("Abcdef1@abcdefghijklmno"),
            "Should fail: 21 characters");
    }
}
```

**Giải thích:** Bộ test bao phủ 6 nhóm trường hợp:
1. **Hợp lệ** – 4 mật khẩu đạt mọi điều kiện, kể cả trường hợp biên 8 và 20 ký tự.
2. **Không hợp lệ tổng quát** – rỗng, khoảng trắng, chỉ một loại ký tự.
3. **Null** – ném `IllegalArgumentException`.
4. **Thiếu từng thành phần** – thiếu chữ hoa, chữ thường, số, ký tự đặc biệt.
5. **Quá ngắn** – 7 ký tự.
6. **Quá dài** – 21 ký tự.
