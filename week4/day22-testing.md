# 第22课：单元测试 JUnit 5 + Mockito

> 学习时间：3-4小时 | 难度：⭐⭐⭐

## 📋 本课目标

- 掌握 JUnit 5 核心注解和断言
- 学会用 Mockito Mock 外部依赖
- 能写 Spring Boot 集成测试
- 理解测试覆盖率

## 🔄 前端类比

| Vue / JS 测试 | Java 测试 |
|--------------|----------|
| `describe('UserService', () => {})` | `@SpringBootTest class UserServiceTest {}` |
| `it('should create user', () => {})` | `@Test void shouldCreateUser() {}` |
| `expect(result).toBe(expected)` | `assertEquals(expected, result)` |
| `jest.mock('./api')` | `@MockBean` / `Mockito.mock()` |
| `beforeEach(() => {})` | `@BeforeEach void setUp() {}` |
| Vitest / Jest | JUnit 5 + Mockito + AssertJ |

## 1. JUnit 5 基础

### 核心注解

```java
import org.junit.jupiter.api.*;

@DisplayName("用户服务测试")
class UserServiceTest {

    private UserService userService;

    @BeforeAll  // 所有测试前执行一次（必须是 static）
    static void initAll() {
        System.out.println("开始测试 UserService");
    }

    @BeforeEach  // 每个测试前执行
    void setUp() {
        userService = new UserService();
        System.out.println("准备测试数据");
    }

    @Test
    @DisplayName("应该成功创建用户")  // 给测试起个中文名
    void shouldCreateUser() {
        User user = userService.create("linshen", "0xABC...");
        assertNotNull(user);
        assertEquals("linshen", user.getUsername());
    }

    @Test
    @DisplayName("应该拒绝空地址")
    void shouldRejectEmptyAddress() {
        assertThrows(BusinessException.class, () -> {
            userService.create("linshen", null);
        });
    }

    @Test
    @Timeout(1)  // 超时 1 秒则失败（默认秒）
    void shouldReturnQuickly() {
        User user = userService.findById(1L);
        assertNotNull(user);
    }

    @AfterEach  // 每个测试后执行
    void tearDown() {
        System.out.println("清理测试数据");
    }

    @AfterAll  // 所有测试后执行一次
    static void cleanAll() {
        System.out.println("所有测试完成");
    }
}
```

### 常用断言

```java
import static org.junit.jupiter.api.Assertions.*;
import static org.assertj.core.api.Assertions.*;  // AssertJ（更好用）

class AssertionsDemo {

    @Test
    void basicAssertions() {
        // JUnit 自带断言
        assertEquals(200, result.getCode());
        assertNotNull(result.getData());
        assertTrue(balance.compareTo(BigInteger.ZERO) > 0);
        assertFalse(list.isEmpty());
        assertThrows(BusinessException.class, () -> service.doSomething());

        // AssertJ 流式断言（推荐！更接近 JS 风格）
        assertThat(result.getCode()).isEqualTo(200);
        assertThat(result.getMessage()).isEqualTo("success");
        assertThat(list)
            .hasSize(3)
            .contains(user1, user2)
            .doesNotContainNull();
        assertThat(balance).isPositive();
    }

    @Test
    void groupedAssertions() {
        // 分组断言：一组里面全执行（不会第一个失败就停）
        assertAll("用户验证",
            () -> assertEquals("linshen", user.getUsername()),
            () -> assertTrue(user.getAddress().startsWith("0x")),
            () -> assertNotNull(user.getCreatedAt())
        );
    }

    @Test
    void exceptionTesting() {
        BusinessException ex = assertThrows(BusinessException.class, () -> {
            service.transfer("0xFrom", "0xTo", BigInteger.valueOf(-1));
        });

        assertEquals(400, ex.getCode());
        assertTrue(ex.getMessage().contains("金额"));
    }
}
```

### 参数化测试

```java
class ParameterizedTests {

    // 测试多个地址
    @ParameterizedTest
    @ValueSource(strings = {
        "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
        "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045",
        "0x0000000000000000000000000000000000000000"
    })
    void shouldValidateAddresses(String address) {
        assertTrue(AddressValidator.isValid(address));
    }

    // CSV 数据驱动
    @ParameterizedTest
    @CsvSource({
        "linshen, 0xAAA, 25",
        "alice,   0xBBB, 30",
        "bob,     0xCCC, 28"
    })
    void shouldCreateUsers(String name, String address, int age) {
        User user = new User();
        user.setUsername(name);
        user.setAddress(address);
        user.setAge(age);
        assertNotNull(user);
    }
}
```

## 2. Mockito - Mock 外部依赖

### 为什么需要 Mock？

单元测试只测当前类的逻辑，不应该真的去调 RPC、数据库。

```java
import org.mockito.Mock;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.mockito.Mockito.*;
import static org.mockito.BDDMockito.*;

@ExtendWith(MockitoExtension.class)  // 开启 Mockito
class TransferServiceTest {

    @Mock  // 创建 Mock 对象（假的 Web3j）
    private Web3j web3j;

    @Mock  // 假的 Mapper
    private WalletMapper walletMapper;

    @InjectMocks  // 把 @Mock 的对象注入到被测试的类中
    private TransferService transferService;

    @Test
    @DisplayName("转账成功")
    void shouldTransferSuccessfully() {
        // Given（准备：设定 Mock 的行为）
        Wallet fromWallet = new Wallet();
        fromWallet.setAddress("0xFrom...");
        fromWallet.setBalance(new BigInteger("1000000000000000000"));  // 1 ETH

        Wallet toWallet = new Wallet();
        toWallet.setAddress("0xTo...");
        toWallet.setBalance(BigInteger.ZERO);

        when(walletMapper.selectOne(any()))
            .thenReturn(fromWallet)     // 第一次调用返回 from
            .thenReturn(toWallet);       // 第二次调用返回 to

        // When（执行）
        transferService.transfer("0xFrom...", "0xTo...", Convert.toWei("0.5", Convert.Unit.ETHER).toBigInteger());

        // Then（验证）
        verify(walletMapper, times(2)).selectOne(any());
        verify(walletMapper, times(2)).updateById(any());
        verify(transactionMapper).insert(any());

        // BDD 风格（更推荐）
        // given(walletMapper.selectOne(any())).willReturn(fromWallet);
        // then(walletMapper).should(times(2)).updateById(any());
    }

    @Test
    @DisplayName("余额不足应抛异常")
    void shouldThrowWhenInsufficientBalance() {
        // Given
        Wallet fromWallet = new Wallet();
        fromWallet.setBalance(BigInteger.ZERO);  // 余额为 0

        when(walletMapper.selectOne(any())).thenReturn(fromWallet);

        // When & Then
        BusinessException ex = assertThrows(BusinessException.class, () -> {
            transferService.transfer("0xFrom...", "0xTo...",
                Convert.toWei("1.0", Convert.Unit.ETHER).toBigInteger());
        });

        assertThat(ex.getMessage()).contains("余额不足");
        verify(walletMapper, never()).updateById(any());  // 没执行更新
    }
}
```

### Mockito 常用方法

```java
// === 设定行为 ===
when(mock.someMethod()).thenReturn(value);                 // 返回固定值
when(mock.someMethod()).thenThrow(new RuntimeException()); // 抛异常
when(mock.someMethod(any())).thenReturn(value);            // 任意参数
when(mock.someMethod(eq("specific"))).thenReturn(value);   // 特定参数

// === 验证调用 ===
verify(mock).someMethod();                // 验证调用了 1 次
verify(mock, times(3)).someMethod();      // 验证调用了 3 次
verify(mock, atLeastOnce()).someMethod(); // 至少调用 1 次
verify(mock, never()).someMethod();       // 从未调用

// === Spy（部分 Mock）===
@Spy
private UserService userService;  // 真实的实例，但可以 Mock 部分方法
```

## 3. Spring Boot 集成测试

```java
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.test.web.servlet.MockMvc;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest  // 启动完整的 Spring 容器
@AutoConfigureMockMvc  // 自动配置 MockMvc
class UserControllerIT {  // IT = Integration Test

    @Autowired
    private MockMvc mockMvc;  // 模拟 HTTP 请求

    @MockBean  // 替换 Spring 容器中的 Bean 为 Mock
    private EthereumService ethereumService;

    @Test
    @DisplayName("GET /api/v1/users/1 → 200")
    void shouldGetUser() throws Exception {
        mockMvc.perform(get("/api/v1/users/1")
                .header("Authorization", "Bearer " + testToken))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.code").value(200))
            .andExpect(jsonPath("$.data.username").value("linshen"));
    }

    @Test
    @DisplayName("POST /api/v1/users → 201")
    void shouldCreateUser() throws Exception {
        String json = """
            {
                "address": "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
                "username": "linshen"
            }
            """;

        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(json))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.id").isNumber());
    }

    @Test
    @DisplayName("未登录 → 401")
    void shouldReturn401WithoutToken() throws Exception {
        mockMvc.perform(get("/api/v1/users/1"))
            .andExpect(status().isUnauthorized());
    }
}
```

### 测试分层策略

```java
// ====== @WebMvcTest：只测 Controller 层（轻量） ======
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired private MockMvc mockMvc;
    @MockBean private UserService userService;  // Service 是 Mock

    @Test
    void shouldReturnUser() throws Exception {
        when(userService.findById(1L)).thenReturn(mockUser);
        mockMvc.perform(get("/api/v1/users/1"))
            .andExpect(jsonPath("$.data.username").value("linshen"));
    }
}

// ====== @DataJpaTest / MyBatis-Plus Test：只测数据层 ======
@MybatisPlusTest
class UserMapperTest {
    @Autowired private UserMapper userMapper;

    @Test
    void shouldInsertAndQuery() {
        User user = new User();
        user.setAddress("0xAAA...");
        userMapper.insert(user);
        assertNotNull(user.getId());  // 主键回填
    }
}
```

## 📝 本课作业

1. **单元测试**：给 UserService 写 5 个单元测试
2. **Mock 测试**：Mock Web3j 调用，测试 TransferService
3. **集成测试**：用 MockMvc 测试 UserController
4. **参数化测试**：用 @CsvSource 测试地址校验方法

## 🎯 检查点

- [ ] 会用 JUnit 5 核心注解（@Test、@BeforeEach、@DisplayName）
- [ ] 会用 assertThat 流式断言
- [ ] 会用 Mockito Mock 外部依赖
- [ ] 理解 when/thenReturn 和 verify
- [ ] 能用 MockMvc 测试 Controller

## ⏭️ 下一课

测试写好了，接下来学容器化部署 → [第23课：Docker + CI/CD](./day23-docker.md)
