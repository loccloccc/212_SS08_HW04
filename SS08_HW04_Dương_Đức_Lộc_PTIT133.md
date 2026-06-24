BÀI 4: THỰC HÀNH VIẾT UNIT TEST
Kiểm thử TransactionParser và LedgerBalanceCalculator – SecureBank
1. Phác thảo các kịch bản kiểm thử biên cần thiết
Để chuẩn bị đưa phân hệ kiểm soát giao dịch của SecureBank lên môi trường UAT, bộ unit test cần bao phủ cả hai class quan trọng: TransactionParser và LedgerBalanceCalculator.

1.1. Kịch bản kiểm thử cho TransactionParser
TransactionParser có nhiệm vụ đọc chuỗi JSON thô từ hệ thống Core Banking cũ, parse dữ liệu và trả về danh sách TransactionDTO hợp lệ. Vì dữ liệu từ hệ thống cũ có thể lỗi, cần kiểm thử các trường hợp sau:

Trường hợp 1: JSON rỗng hoặc chỉ chứa khoảng trắng
Input:

""
"   "
null
Kỳ vọng:

Không ném exception.
Trả về danh sách rỗng.
Không làm sập tiến trình import.
Trường hợp 2: JSON sai định dạng
Ví dụ:

[
  {"id": "TX001", "amount": 1000, "status": "SUCCESS"
Kỳ vọng:

Parser bắt được lỗi parse JSON.
Trả về danh sách rỗng.
Không ném lỗi ra ngoài làm sập hệ thống.
Trường hợp 3: JSON chứa số tiền âm
Ví dụ:

[
  {
    "id": "TX002",
    "amount": -500,
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T10:15:30"
  }
]
Kỳ vọng:

Giao dịch bị bỏ qua.
Danh sách kết quả rỗng.
Không làm sập toàn bộ tiến trình.
Trường hợp 4: JSON đúng định dạng
Ví dụ:

[
  {
    "id": "TX001",
    "amount": 1500.75,
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T10:15:30"
  }
]
Kỳ vọng:

Trả về danh sách có 1 giao dịch.
id = TX001.
amount = 1500.75.
status = SUCCESS.
localDateTime = 2026-06-24T10:15:30.
1.2. Kịch bản kiểm thử cho LedgerBalanceCalculator
LedgerBalanceCalculator có nhiệm vụ tính tổng số dư tài khoản theo chi nhánh và trạng thái hoạt động.

Trường hợp 1: Danh sách Account null
Input:

accounts = null
Kỳ vọng:

Không ném exception.
Trả về 0.0.
Trường hợp 2: Danh sách Account rỗng
Input:

List.of()
Kỳ vọng:

Trả về 0.0.
Trường hợp 3: Danh sách chứa tài khoản có số dư âm
Input:

Account có balance = -100.
Kỳ vọng:

Tài khoản bị bỏ qua.
Không cộng vào tổng số dư.
Trường hợp 4: Danh sách chứa tài khoản có số dư null
Trường hợp này chỉ áp dụng nếu Account.getBalance() trả về kiểu Double. Nếu trong dự án getBalance() trả về primitive double, thì balance không thể null về mặt kiểu dữ liệu.

Kỳ vọng nếu balance = null:

Không ném NullPointerException.
Tài khoản bị bỏ qua.
Tổng số dư không bị sai lệch.
Trường hợp 5: Kiểm thử lọc theo activeOnly
Input gồm nhiều tài khoản:

Tài khoản ACTIVE.
Tài khoản INACTIVE.
Cùng chi nhánh.
Số dư dương.
Kỳ vọng:

Nếu activeOnly = true: chỉ tính tài khoản ACTIVE.
Nếu activeOnly = false: tính cả tài khoản không active, miễn là đúng chi nhánh và số dư dương.
2. Nội dung Prompt kiểm thử logic do tôi thiết kế
Prompt tối ưu:

Hãy đóng vai trò là một Senior QA Engineer trong dự án Spring Boot của ngân hàng SecureBank.

Tôi cần viết unit test để kiểm thử toàn diện hai class:

TransactionParser: parse chuỗi JSON thô thành List<TransactionDTO>.
LedgerBalanceCalculator: tính tổng số dư tài khoản theo chi nhánh và trạng thái hoạt động.
Công nghệ sử dụng
Java 17.
JUnit 5.
Mockito.
Sử dụng @ExtendWith(MockitoExtension.class).
Sử dụng @Mock và @InjectMocks khi class có dependency cần mock.
Sử dụng Assertions của JUnit 5.
Yêu cầu test cho TransactionParser
Class TransactionParser có dependency là ObjectMapper, dùng để parse JSON. Hãy viết unit test bao phủ các case sau:

JSON rỗng hoặc chỉ chứa khoảng trắng thì trả về danh sách rỗng.
JSON bị lỗi định dạng thì trả về danh sách rỗng, không ném exception.
JSON chứa giao dịch có amount âm thì bỏ qua giao dịch đó.
JSON đúng định dạng thì trả về đúng TransactionDTO.
TransactionDTO là Java record gồm:

String id,
BigDecimal amount,
String status,
LocalDateTime localDateTime
Yêu cầu test cho LedgerBalanceCalculator
Hãy viết unit test bao phủ các case sau:

Danh sách Account null thì trả về 0.0.
Danh sách Account rỗng thì trả về 0.0.
Danh sách chứa tài khoản có số dư âm thì bỏ qua tài khoản đó.
Danh sách chứa tài khoản có số dư null thì bỏ qua tài khoản đó, không ném NullPointerException. Nếu Account.getBalance() trong dự án là primitive double, hãy ghi chú rằng case null balance không áp dụng.
Kiểm thử tính đúng đắn khi activeOnly = true: chỉ cộng tài khoản có status ACTIVE.
Kiểm thử tính đúng đắn khi activeOnly = false: cộng các tài khoản đúng chi nhánh và số dư dương, không cần quan tâm trạng thái active.
Ràng buộc đầu ra
Sinh mã nguồn JUnit 5 test class hoàn chỉnh.
Code sạch, dễ đọc, tên test method rõ nghĩa.
Có chú thích chi tiết bằng tiếng Việt.
Dùng Mockito để mock dependency hoặc mock đối tượng Account khi cần.
Không viết test quá chung chung.
Mỗi test cần có cấu trúc rõ: Arrange – Act – Assert.
Định dạng đầu ra mong muốn
Tóm tắt chiến lược kiểm thử.
Mã nguồn TransactionParserTest.
Mã nguồn LedgerBalanceCalculatorTest.
Giải thích ngắn gọn vì sao bộ test bao phủ tốt dữ liệu biên.
3. Minh chứng chạy thực tế – Text log phản hồi của AI
AI phản hồi
Dưới đây là bộ unit test sử dụng JUnit 5 và Mockito để kiểm thử hai class TransactionParser và LedgerBalanceCalculator.

Bộ test được thiết kế theo nguyên tắc:

Mỗi test case kiểm thử một hành vi rõ ràng.
Tên method thể hiện đúng kỳ vọng.
Có cấu trúc Arrange – Act – Assert.
Dùng Mockito để mock dependency như ObjectMapper và mock Account khi cần.
Bao phủ các trường hợp biên quan trọng trước khi đưa phân hệ lên UAT.
3.1. Mã nguồn TransactionParserTest
import com.fasterxml.jackson.core.JsonParseException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.Mockito.verifyNoInteractions;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private TransactionParser transactionParser;

    private final ObjectMapper realObjectMapper = new ObjectMapper();

    @Test
    @DisplayName("JSON rỗng phải trả về danh sách rỗng")
    void shouldReturnEmptyListWhenJsonIsBlank() {
        // Arrange
        String rawJson = "   ";

        // Act
        List<TransactionDTO> result = transactionParser.parseTransactions(rawJson);

        // Assert
        assertNotNull(result);
        assertTrue(result.isEmpty());

        // Vì input rỗng nên parser không cần gọi ObjectMapper
        verifyNoInteractions(objectMapper);
    }

    @Test
    @DisplayName("JSON sai định dạng phải trả về danh sách rỗng và không ném exception")
    void shouldReturnEmptyListWhenJsonIsMalformed() throws Exception {
        // Arrange
        String malformedJson = "[{\"id\":\"TX001\", \"amount\":1000, \"status\":\"SUCCESS\"";

        when(objectMapper.readTree(malformedJson))
                .thenThrow(new JsonParseException(null, "Unexpected end-of-input"));

        // Act
        List<TransactionDTO> result = transactionParser.parseTransactions(malformedJson);

        // Assert
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Giao dịch có amount âm phải bị bỏ qua")
    void shouldSkipTransactionWhenAmountIsNegative() throws Exception {
        // Arrange
        String rawJson = """
                [
                  {
                    "id": "TX002",
                    "amount": -500,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-24T10:15:30"
                  }
                ]
                """;

        JsonNode jsonNode = realObjectMapper.readTree(rawJson);
        when(objectMapper.readTree(rawJson)).thenReturn(jsonNode);

        // Act
        List<TransactionDTO> result = transactionParser.parseTransactions(rawJson);

        // Assert
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("JSON đúng định dạng phải trả về TransactionDTO hợp lệ")
    void shouldReturnTransactionDtoWhenJsonIsValid() throws Exception {
        // Arrange
        String rawJson = """
                [
                  {
                    "id": "TX001",
                    "amount": 1500.75,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-24T10:15:30"
                  }
                ]
                """;

        JsonNode jsonNode = realObjectMapper.readTree(rawJson);
        when(objectMapper.readTree(rawJson)).thenReturn(jsonNode);

        // Act
        List<TransactionDTO> result = transactionParser.parseTransactions(rawJson);

        // Assert
        assertNotNull(result);
        assertEquals(1, result.size());

        TransactionDTO transactionDTO = result.get(0);

        assertEquals("TX001", transactionDTO.id());
        assertEquals(0, new BigDecimal("1500.75").compareTo(transactionDTO.amount()));
        assertEquals("SUCCESS", transactionDTO.status());
        assertEquals(LocalDateTime.of(2026, 6, 24, 10, 15, 30), transactionDTO.localDateTime());
    }
}
3.2. Mã nguồn LedgerBalanceCalculatorTest
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator ledgerBalanceCalculator;

    @Test
    @DisplayName("Danh sách Account null phải trả về 0")
    void shouldReturnZeroWhenAccountListIsNull() {
        // Arrange
        List<Account> accounts = null;

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", true);

        // Assert
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("Danh sách Account rỗng phải trả về 0")
    void shouldReturnZeroWhenAccountListIsEmpty() {
        // Arrange
        List<Account> accounts = Collections.emptyList();

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", true);

        // Assert
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("Tài khoản có số dư âm phải bị bỏ qua")
    void shouldSkipAccountWithNegativeBalance() {
        // Arrange
        Account negativeBalanceAccount = mockAccount("HN", "ACTIVE", -100.0);
        Account validAccount = mockAccount("HN", "ACTIVE", 500.0);

        List<Account> accounts = List.of(negativeBalanceAccount, validAccount);

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", true);

        // Assert
        assertEquals(500.0, result);
    }

    @Test
    @DisplayName("Tài khoản có số dư null phải bị bỏ qua nếu Account.getBalance() trả về Double")
    void shouldSkipAccountWithNullBalance() {
        // Arrange
        // Test case này áp dụng khi Account.getBalance() trả về kiểu Double.
        // Nếu Account.getBalance() là primitive double thì balance không thể null.
        Account nullBalanceAccount = mockAccount("HN", "ACTIVE", null);
        Account validAccount = mockAccount("HN", "ACTIVE", 700.0);

        List<Account> accounts = List.of(nullBalanceAccount, validAccount);

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", true);

        // Assert
        assertEquals(700.0, result);
    }

    @Test
    @DisplayName("Khi activeOnly = true thì chỉ tính tài khoản ACTIVE")
    void shouldCalculateOnlyActiveAccountsWhenActiveOnlyIsTrue() {
        // Arrange
        Account activeAccount = mockAccount("HN", "ACTIVE", 1000.0);
        Account inactiveAccount = mockAccount("HN", "INACTIVE", 2000.0);
        Account anotherBranchAccount = mockAccount("HCM", "ACTIVE", 3000.0);

        List<Account> accounts = List.of(activeAccount, inactiveAccount, anotherBranchAccount);

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", true);

        // Assert
        // Chỉ activeAccount thuộc chi nhánh HN và trạng thái ACTIVE được tính
        assertEquals(1000.0, result);
    }

    @Test
    @DisplayName("Khi activeOnly = false thì tính tất cả tài khoản đúng chi nhánh có số dư dương")
    void shouldCalculateAllPositiveBalanceAccountsInBranchWhenActiveOnlyIsFalse() {
        // Arrange
        Account activeAccount = mockAccount("HN", "ACTIVE", 1000.0);
        Account inactiveAccount = mockAccount("HN", "INACTIVE", 2000.0);
        Account negativeBalanceAccount = mockAccount("HN", "ACTIVE", -300.0);
        Account anotherBranchAccount = mockAccount("HCM", "ACTIVE", 5000.0);

        List<Account> accounts = List.of(
                activeAccount,
                inactiveAccount,
                negativeBalanceAccount,
                anotherBranchAccount
        );

        // Act
        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN", false);

        // Assert
        // activeAccount + inactiveAccount = 1000 + 2000
        // negativeBalanceAccount bị bỏ qua vì số dư âm
        // anotherBranchAccount bị bỏ qua vì khác chi nhánh
        assertEquals(3000.0, result);
    }

    private Account mockAccount(String branch, String status, Double balance) {
        Account account = mock(Account.class);

        when(account.getBranch()).thenReturn(branch);
        when(account.getStatus()).thenReturn(status);
        when(account.getBalance()).thenReturn(balance);

        return account;
    }
}
4. Ghi chú quan trọng về test case balance null
Nếu class Account trong dự án được khai báo như sau:

public double getBalance()
thì balance là kiểu primitive double, không thể nhận giá trị null. Khi đó test case shouldSkipAccountWithNullBalance() không áp dụng.

Nếu class Account được khai báo như sau:

public Double getBalance()
thì cần giữ test case balance null để đảm bảo LedgerBalanceCalculator không bị NullPointerException.

Trong thực tế hệ thống ngân hàng, nên dùng BigDecimal cho dữ liệu tiền tệ thay vì double hoặc Double để tránh sai số khi tính toán tài chính.

5. Giải thích vì sao bộ test bao phủ tốt dữ liệu biên
Bộ test cho TransactionParser bao phủ các lỗi thường gặp khi import dữ liệu từ hệ thống cũ:

Input rỗng.
JSON sai định dạng.
Dữ liệu nghiệp vụ không hợp lệ như amount âm.
Dữ liệu hợp lệ cần map đúng sang DTO.
Bộ test cho LedgerBalanceCalculator bao phủ các lỗi thường gặp trong xử lý danh sách tài khoản:

Danh sách null.
Danh sách rỗng.
Tài khoản có số dư âm.
Tài khoản có số dư null.
Lọc theo trạng thái hoạt động khi activeOnly = true.
Không lọc trạng thái khi activeOnly = false.
Việc sử dụng Mockito giúp cô lập unit test khỏi các dependency bên ngoài. Với TransactionParser, ObjectMapper được mock để kiểm soát hành vi parse JSON. Với LedgerBalanceCalculator, các đối tượng Account được mock để chủ động tạo dữ liệu biên như branch, status và balance.

6. Kết luận
Prompt kiểm thử logic đã yêu cầu rõ vai trò Senior QA Engineer, công nghệ cần dùng là JUnit 5 và Mockito, các trường hợp biên bắt buộc phải bao phủ, cũng như định dạng đầu ra mong muốn. Bộ test sinh ra có cấu trúc rõ ràng, dễ đọc, có chú thích tiếng Việt và phù hợp để kiểm thử trước khi đưa phân hệ SecureBank lên môi trường UAT.