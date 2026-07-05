- Account
```java
@Entity
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long accountId;

    private String accountNumber;

    private String fullName;

    private String phone;

    private String email;

    private String citizenId;

    private String status;

}
```
- RegisterAccountRequest
```java
public class RegisterAccountRequest {

    @NotBlank
    private String fullName;

    @NotBlank
    private String phone;

    @Email
    private String email;

    @Pattern(regexp = "\\d{12}")
    private String citizenId;

}
```
- AccountRepository
```java
public interface AccountRepository extends JpaRepository<Account,Long>{

    boolean existsByCitizenId(String citizenId);

}
```
- AccountService
```java
public interface AccountService {

    RegisterAccountResponse register(RegisterAccountRequest request);

}
```
- AccountController
```java
@RestController
@RequestMapping("/api/accounts")
public class AccountController {

    @PostMapping("/register")
    public ResponseEntity<RegisterAccountResponse> register(
            @Valid @RequestBody RegisterAccountRequest request){

        return ResponseEntity.ok(service.register(request));

    }

}
```