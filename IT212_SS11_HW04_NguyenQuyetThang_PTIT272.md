# IT212_SS11_HW04

## Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

---

## 1. Mega-Prompt duy nhất đã sử dụng

```markdown
Đóng vai Senior Java QA Engineer có kinh nghiệm viết Unit Test cho hệ thống E-commerce bằng Java.

Mục tiêu:
Hãy sinh dữ liệu giả lập và mã nguồn Unit Test để kiểm thử phương thức login(String username, String password) của class UserAuthentication.

Ngữ cảnh:
Hệ thống TechShop có chức năng đăng nhập người dùng. Hiện tại chưa có database test, vì vậy cần tạo Mock Data trực tiếp để phục vụ kiểm thử trước khi merge code lên nhánh chính.

Yêu cầu nghiệp vụ:
Phương thức login(String username, String password) được giả định có logic như sau:
- Trả về true nếu username tồn tại, password đúng và tài khoản không bị khóa.
- Trả về false nếu username không tồn tại, password sai hoặc password rỗng.
- Trả về false nếu tài khoản bị khóa.
- Không được cho phép chuỗi đầu vào có dấu hiệu SQL Injection đăng nhập thành công.
- Không kết nối database thật, chỉ dùng mock data.

Yêu cầu dữ liệu:
Sinh một bộ Mock Data chuẩn JSON gồm đúng 5 user đại diện cho 5 kịch bản:
1. Thông tin đăng nhập đúng.
2. Sai mật khẩu.
3. Tài khoản bị khóa.
4. Username chứa chuỗi SQL Injection.
5. Mật khẩu rỗng.

Yêu cầu mã nguồn:
- Sinh mã nguồn JUnit 5 Test Case bằng Java.
- Test case phải đọc dữ liệu từ bộ Mock Data JSON đã sinh.
- Có thể giả định UserAuthentication nhận danh sách user mock qua constructor.
- Sử dụng assertTrue hoặc assertFalse phù hợp với expectedResult của từng test case.
- Không dùng database thật.
- Không thêm logic ngoài phạm vi kiểm thử đăng nhập.
- Code cần rõ ràng, dễ bảo trì.

Định dạng đầu ra:
- Phần 1: Mock Data, đặt trong code block JSON.
- Phần 2: Mã nguồn JUnit 5, đặt trong code block Java.
```

---

## 2. Mock Data do AI sinh ra

```json
[
  {
    "caseName": "Valid login information",
    "username": "john.silver",
    "password": "Password123",
    "storedPassword": "Password123",
    "locked": false,
    "expectedResult": true
  },
  {
    "caseName": "Wrong password",
    "username": "mary.gold",
    "password": "WrongPassword",
    "storedPassword": "SecurePass456",
    "locked": false,
    "expectedResult": false
  },
  {
    "caseName": "Locked account",
    "username": "locked.user",
    "password": "LockedPass789",
    "storedPassword": "LockedPass789",
    "locked": true,
    "expectedResult": false
  },
  {
    "caseName": "SQL Injection attempt",
    "username": "' OR '1'='1",
    "password": "anything",
    "storedPassword": "NoMatchPassword",
    "locked": false,
    "expectedResult": false
  },
  {
    "caseName": "Empty password",
    "username": "empty.password.user",
    "password": "",
    "storedPassword": "ValidPassword999",
    "locked": false,
    "expectedResult": false
  }
]
```

---

## 3. Mã nguồn JUnit 5 do AI sinh ra

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

class UserAuthenticationTest {

    private UserAuthentication userAuthentication;
    private List<UserMockData> mockUsers;

    private static final String MOCK_DATA_JSON = """
        [
          {
            "caseName": "Valid login information",
            "username": "john.silver",
            "password": "Password123",
            "storedPassword": "Password123",
            "locked": false,
            "expectedResult": true
          },
          {
            "caseName": "Wrong password",
            "username": "mary.gold",
            "password": "WrongPassword",
            "storedPassword": "SecurePass456",
            "locked": false,
            "expectedResult": false
          },
          {
            "caseName": "Locked account",
            "username": "locked.user",
            "password": "LockedPass789",
            "storedPassword": "LockedPass789",
            "locked": true,
            "expectedResult": false
          },
          {
            "caseName": "SQL Injection attempt",
            "username": "' OR '1'='1",
            "password": "anything",
            "storedPassword": "NoMatchPassword",
            "locked": false,
            "expectedResult": false
          },
          {
            "caseName": "Empty password",
            "username": "empty.password.user",
            "password": "",
            "storedPassword": "ValidPassword999",
            "locked": false,
            "expectedResult": false
          }
        ]
        """;

    @BeforeEach
    void setUp() throws Exception {
        ObjectMapper objectMapper = new ObjectMapper();

        mockUsers = objectMapper.readValue(
                MOCK_DATA_JSON,
                new TypeReference<List<UserMockData>>() {}
        );

        userAuthentication = new UserAuthentication(mockUsers);
    }

    @Test
    @DisplayName("Should validate login result based on mock data scenarios")
    void shouldValidateLoginUsingMockData() {
        for (UserMockData user : mockUsers) {
            boolean actualResult = userAuthentication.login(
                    user.getUsername(),
                    user.getPassword()
            );

            assertEquals(
                    user.isExpectedResult(),
                    actualResult,
                    "Failed test case: " + user.getCaseName()
            );
        }
    }

    static class UserMockData {
        private String caseName;
        private String username;
        private String password;
        private String storedPassword;
        private boolean locked;
        private boolean expectedResult;

        public String getCaseName() {
            return caseName;
        }

        public String getUsername() {
            return username;
        }

        public String getPassword() {
            return password;
        }

        public String getStoredPassword() {
            return storedPassword;
        }

        public boolean isLocked() {
            return locked;
        }

        public boolean isExpectedResult() {
            return expectedResult;
        }
    }

    /**
     * Mock implementation for testing purpose.
     *
     * This class simulates the assumed behavior of the real UserAuthentication class.
     * It does not connect to a real database and only uses mock data.
     */
    static class UserAuthentication {
        private final List<UserMockData> users;

        public UserAuthentication(List<UserMockData> users) {
            this.users = users;
        }

        public boolean login(String username, String password) {
            if (username == null || password == null || password.isBlank()) {
                return false;
            }

            if (containsSqlInjectionPattern(username)) {
                return false;
            }

            return users.stream()
                    .filter(user -> user.getUsername().equals(username))
                    .filter(user -> !user.isLocked())
                    .anyMatch(user -> user.getStoredPassword().equals(password));
        }

        private boolean containsSqlInjectionPattern(String input) {
            String lowerInput = input.toLowerCase();

            return lowerInput.contains("' or")
                    || lowerInput.contains("\" or")
                    || lowerInput.contains("--")
                    || lowerInput.contains(";")
                    || lowerInput.contains("1=1");
        }
    }
}
```

---

## 4. Kết luận

* Mega-Prompt trên giúp AI thực hiện đồng thời hai nhiệm vụ:

  * Sinh Mock Data chuẩn JSON.
  * Sinh mã nguồn JUnit 5 Test Case bằng Java.
* Prompt đã cung cấp đầy đủ:

  * Vai trò.
  * Mục tiêu.
  * Ngữ cảnh.
  * Yêu cầu nghiệp vụ.
  * Ràng buộc.
  * Định dạng đầu ra.
* Bộ test bao phủ được 5 kịch bản quan trọng:

  * Đăng nhập đúng.
  * Sai mật khẩu.
  * Tài khoản bị khóa.
  * SQL Injection.
  * Mật khẩu rỗng.
* Việc dùng Mock Data giúp kiểm thử độc lập, không phụ thuộc vào database thật, phù hợp với mục tiêu Unit Test trước khi merge code.
