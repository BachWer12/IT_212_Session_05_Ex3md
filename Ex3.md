# Bài làm Exercise 3 - Session 05

## 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code trên

1. **Thiếu quản lý giao dịch (@Transactional)**: Khi lưu một tài khoản thành công và tài khoản còn lại bị lỗi (ví dụ: constraint violation), dữ liệu sẽ không đồng nhất → mất tính nguyên tử (Atomicity).
2. **Thiếu validation đầu vào**: 
   - `fromAccountId` hoặc `toAccountId` có thể là `null`.
   - `amount` có thể là số âm hoặc zero.
   - Không kiểm tra xem `from` hoặc `to` có tồn tại không (sau `findById` nếu trả về `null` sẽ gây `NullPointerException`).
3. **Thiếu kiểm tra số dư đủ**: Trừ số tiền mà không kiểm tra xem tài khoản nguồn có đủ balance không → có thể dẫn đến số dư âm.
4. **Không bắt ngoại lệ**: Nếu bất kỳ lỗi nào xảy ra (ví dụ: DB exception), exception sẽ được 던 ra ngoài mà không được xử lý, không rollback, không log.
5. **Không ghi log**: Không có bất kỳ logging nào để truy vết giao dịch khi xảy ra lỗi hoặc để audit.

## 2. Chuỗi 3 lượt Prompt cải tiến

### Vòng 1 (Robustness)
"Bạn là một chuyên gia Spring Boot về backend seguridad. Hãy sửa đổi hàm `transfer` sau để đáp ứng các yêu cầu về độ bền vững (robustness):
- Kiểm tra null cho `fromAccountId` và `toAccountId`, nếu null thì ném `IllegalArgumentException` với mensagem phù hợp.
- Kiểm tra `amount` phải > 0, nếu không thì ném `IllegalArgumentException`.
- Sau khi lấy `Account` từ repository, nếu bất kỳ tài khoản nào là `null` thì ném `EntityNotFoundException`.
- Kiểm tra số dư tài khoản nguồn: nếu `from.getBalance() < amount` thì ném `InsufficientBalanceException` (custom exception).
- Định nghĩa class `InsufficientBalanceException` extends `RuntimeException`.
- Không thay đổi cấu trúc transfer đồng thời (sẽ được xử lý trong vòng sau)."

### Vòng 2 (Maintainability / Clean Code)
"Tiếp tục dựa trên đoạn code đã được c määr từ vòng 1, hãy nâng cao khả năng bảo trì và tuân thủ best practice:
- Đánh dấu lớp `AccountService` bằng `@Service` (nếu chưa có) và phương thức `transfer` bằng `@Transactional` (để đảm bảo atomicity).
- Sử dụng Lombok để giảm boilerplate: `@RequiredArgsConstructor` để inject `AccountRepository`, và `@Slf4j` để logging.
- Thêm log thông tin quan trọng bằng `@Slf4j`: log khi bắt đầu giao dịch, khi kiểm tra số dư đủ, khi hoàn thành thành công, và khi bắt exception (gồm thông tin IDs và số tiền).
- Đảm bảo rằng sau khi ném exception, transaction sẽ được rollback tự động do `@Transactional`."

### Vòng 3 (Context-specific Tuning)
"Cuối cùng, hãy hoàn thiện hàm transfer để phù hợp với yêu cầu nghiệp vụ cụ thể:
- Thay đổi kiểu trả về của `transfer` từ `void` thành `TransactionResult` (một record hoặc class đơn giản chứa: `boolean success`, `String message`, và éventuellement `LocalDateTime timestamp`).
- Nếu giao dịch thành công, trả về `TransactionResult(true, \"Transfer successful\", LocalDateTime.now())`.
- Nếu gặp exception đã được xử lý (ValidationException, InsufficientBalanceException, etc.), trả về `TransactionResult(false, \"<error message>\", LocalDateTime.now())`.
- Viết một lớp JUnit test class `AccountServiceTest` sử dụng `@SpringBootTest` và `@MockBean` cho `AccountRepository` để kiểm thử:
   1. Test chuyển tiền thành công (số dư đủ).
   2. Test thất bại do số dư không đủ (verify rằng trả về failure và số dư không thay đổi).
   3. Test thất bại vì ID tài khoản không tồn tại.
   4. Test thất bại vì amount âm.
Đảm bảo sử dụng `Mockito.when` và `thenReturn` để mô phỏng repository."

## 3. Mã nguồn Java và JUnit test do AI sinh ra

```java
// AccountService.java
package com.example.bankservice.service;

import com.example.bankservice.exception.InsufficientBalanceException;
import com.example.bankservice.exception.EntityNotFoundException;
import com.example.bankservice.repository.AccountRepository;
import lombok.RequiredArgsConstructor;
import eksample.bankservice.dto.TransactionResult;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;

@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;
    private static final Logger log = LoggerFactory.getLogger(AccountService.class);

    @Transactional
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, double amount) {
        log.info("Bắt đầu giao dịch chuyển tiền: fromId={}, toId={}, amount={}", fromAccountId, toAccountId, amount);

        // Validation
        if (fromAccountId == null || toAccountId == null) {
            String msg = "ID tài khoản không được null";
            log.warn(msg);
            return new TransactionResult(false, msg, LocalDateTime.now());
        }
        if (amount <= 0) {
            String msg = "Số tiền chuyển phải lớn hơn 0";
            log.warn(msg);
            return new TransactionResult(false, msg, LocalDateTime.now());
        }

        // Lấy tài khoản
        var from = accountRepository.findById(fromAccountId);
        var to = accountRepository.findById(toAccountId);

        if (from.isEmpty()) {
            String msg = String.format("Tài khoản nguồn %d không tồn tại", fromAccountId);
            log.warn(msg);
            return new TransactionResult(false, msg, LocalDateTime.now());
        }
        if (to.isEmpty()) {
            String msg = String.format("Tài khoản đích %d không tồn tại", toAccountId);
            log.warn(msg);
            return new TransactionResult(false, msg, LocalDateTime.now());
        }

        var fromAcc = from.get();
        var toAcc = to.get();

        // Kiểm tra số dư đủ
        if (fromAcc.getBalance() < amount) {
            String msg = String.format("Tài khoản %d không đủ số dư (cần %.2f, có %.2f)", fromAccountId, amount, fromAcc.getBalance());
            log.warn(msg);
            return new TransactionResult(false, msg, LocalDateTime.now());
        }

        // Thực hiện chuyển tiền
        fromAcc.setBalance(fromAcc.getBalance() - amount);
        toAcc.setBalance(toAcc.getBalance() + amount);
        accountRepository.save(fromAcc);
        accountRepository.save(toAcc);

        log.info("Giao dịch chuyển tiền thành công: fromId={}, toId={}, amount={}", fromAccountId, toAccountId, amount);
        return new TransactionResult(true, "Transfer successful", LocalDateTime.now());
    }
}

// InsufficientBalanceException.java
package com.example.bankservice.exception;

public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String message) {
        super(message);
    }
}

// EntityNotFoundException.java
package com.example.bankservice.exception;

public class EntityNotFoundException extends RuntimeException {
    public EntityNotFoundException(String message) {
        super(message);
    }
}

// TransactionResult.java
package com.example.bankservice.dto;

import java.time.LocalDateTime;

public record TransactionResult(boolean success, String message, LocalDateTime timestamp) { }
```

```java
// AccountServiceTest.java
package com.example.bankservice.service;

import com.example.bankservice.dto.TransactionResult;
import com.example.bankservice.entity.Account;
import com.example.bankservice.exception.InsufficientBalanceException;
import com.example.bankservice.repository.AccountRepository;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@SpringBootTest
@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void transfer_success() {
        // given
        Account from = new Account(1L, 1000.0);
        Account to = new Account(2L, 500.0);
        when(accountRepository.findById(1L)).thenReturn(Optional.of(from));
        when(accountRepository.findById(2L)).thenReturn(Optional.of(to));

        // when
        TransactionResult result = accountService.transfer(1L, 2L, 200.0);

        // then
        assertTrue(result.success());
        assertEquals("Transfer successful", result.message());
        assertEquals(800.0, from.getBalance());
        assertEquals(700.0, to.getBalance());
        verify(accountRepository, times(1)).save(from);
        verify(accountRepository, times(1)).save(to);
    }

    @Test
    void transfer_insufficientBalance() {
        // given
        Account from = new Account(1L, 100.0);
        Account to = new Account(2L, 500.0);
        when(accountRepository.findById(1L)).thenReturn(Optional.of(from));
        when(accountRepository.findById(2L)).thenReturn(Optional.of(to));

        // when
        TransactionResult result = accountService.transfer(1L, 2L, 200.0);

        // then
        assertFalse(result.success());
        assertTrue(result.message().contains("không đủ số dư"));
        assertEquals(100.0, from.getBalance()); // unchanged
        assertEquals(500.0, to.getBalance()); // unchanged
        verify(accountRepository, never()).save(any());
    }

    @Test
    void transfer_accountNotFound() {
        // given
        when(accountRepository.findById(1L)).thenReturn(Optional.empty());
        when(accountRepository.findById(2L)).thenReturn(Optional.of(new Account(2L, 500.0)));

        // when
        TransactionResult result = accountService.transfer(1L, 2L, 100.0);

        // then
        assertFalse(result.success());
        assertTrue(result.message().contains("không tồn tại"));
        verify(accountRepository, never()).save(any());
    }

    @Test
    void transfer_negativeAmount() {
        // when
        TransactionResult result = accountService.transfer(1L, 2L, -50.0);

        // then
        assertFalse(result.success());
        assertTrue(result.message().contains("lớn hơn 0"));
        verify(accountRepository, never()).save(any());
    }
}
```