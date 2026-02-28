# E-Wallet Project Architecture & Flow

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                           │
│                   (Browser / Mobile / Postman)                  │
└────────────┬────────────────────────────────────────────────────┘
             │ HTTP/REST Requests & JSON
             ↓
┌─────────────────────────────────────────────────────────────────┐
│                     SPRING BOOT APPLICATION                      │
│                   (EWalletApplication.java)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              PRESENTATION LAYER                         │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │  • UserController       → /api/users/*                  │   │
│  │  • WalletController     → /api/wallet/*                 │   │
│  │  • TransactionController → /api/transaction/*           │   │
│  │  • SwaggerConfig        → API Documentation            │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              ↓↑                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              BUSINESS LOGIC LAYER (Services)            │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │  • UserService          → Registration, Login          │   │
│  │  • WalletService        → Balance, Add Money           │   │
│  │  • TransactionService   → Send Money, History          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              ↓↑                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │          DATA ACCESS LAYER (Repositories)               │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │  • UserRepository       → Spring Data JPA              │   │
│  │  • WalletRepository     → Spring Data JPA              │   │
│  │  • TransactionRepository → Spring Data JPA             │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              ↓↑                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │           ENTITY/MODEL LAYER (JPA Entities)            │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │  • User       → userId, name, phone, upiId, pin       │   │
│  │  • Wallet     → walletId, userId, balance             │   │
│  │  • Transaction→ txId, senderUpi, receiverUpi, amount   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└──────────────────────────┬───────────────────────────────────────┘
                           │ SQL Queries / Transactions
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│                      DATABASE LAYER                             │
│                  MySQL (phonepay_db)                            │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐            │
│  │   users     │  │   wallets   │  │ transactions │            │
│  │ TABLE       │  │ TABLE       │  │ TABLE        │            │
│  ├─────────────┤  ├─────────────┤  ├──────────────┤            │
│  │ id (PK)     │  │ id (PK)     │  │ id (PK)      │            │
│  │ name        │  │ user_id (FK)│  │ senderUpi    │            │
│  │ phoneNumber │  │ balance     │  │ receiverUpi  │            │
│  │ upiId       │  │             │  │ amount       │            │
│  │ pin         │  │             │  │ date         │            │
│  │             │  │             │  │ status       │            │
│  └─────────────┘  └─────────────┘  └──────────────┘            │
│       ↑                ↑                  ↑                      │
│       └────────────────┴──────────────────┘                     │
│         Relationships: User ← 1:1 → Wallet                     │
│                        User ← 1:* → Transaction                │
└─────────────────────────────────────────────────────────────────┘
```

## 📊 Request-Response Flow

### User Registration Flow
```
1. CLIENT
   ↓ POST /api/users/register
   │ {name, phoneNumber, upiId, pin}
   ↓
2. USER CONTROLLER
   ↓ validate input
   ↓ call userService.registerUser()
   ↓
3. USER SERVICE
   ↓ check phone exists
   ↓ check UPI exists
   ↓ create User entity
   ↓ save to database
   ↓ create Wallet (balance = 0)
   ↓ save wallet to database
   ↓
4. REPOSITORY LAYER
   ↓ userRepository.save(user)
   ↓ walletRepository.save(wallet)
   ↓
5. DATABASE
   ↓ INSERT into users
   ↓ INSERT into wallets
   ↓
6. RESPONSE (Success)
   ↓ HTTP 201 CREATED
   ↓ {success: true, message: "User registered", data: {User object}}
   ↓
7. CLIENT
```

### Money Transfer Flow
```
1. CLIENT
   ↓ POST /api/transaction/send
   │ {senderUpi, receiverUpi, amount}
   ↓
2. TRANSACTION CONTROLLER
   ↓ validate input
   ↓ call transactionService.sendMoney()
   ↓
3. TRANSACTION SERVICE
   ↓ find sender wallet
   ↓ find receiver wallet
   ↓ check sender balance ≥ amount
   ↓ deduct from sender: sender.balance -= amount
   ↓ add to receiver: receiver.balance += amount
   ↓ create Transaction record
   ↓ save all in transaction (atomic operation)
   ↓
4. REPOSITORIES
   ↓ walletRepository.save(senderWallet)
   ↓ walletRepository.save(receiverWallet)
   ↓ transactionRepository.save(transaction)
   ↓
5. DATABASE (All changes atomic)
   ↓ UPDATE wallets SET balance = ?
   ↓ UPDATE wallets SET balance = ?
   ↓ INSERT into transactions
   ↓
6. RESPONSE (Success)
   ↓ HTTP 200 OK
   ↓ {success: true, message: "Money sent", data: {Transaction}}
   ↓
7. CLIENT
```

## 🔄 Key Components & Relationships

### Entity Relationships
```
User (1) ←──────→ (1) Wallet
 ↓
 └─────→ (1 to Many) ← Transaction
          ├─ senderUpi (references User)
          └─ receiverUpi (references User)
```

### DTO Flow
```
REQUEST DTO              SERVICE LAYER           RESPONSE DTO
─────────────────        ─────────────────       ──────────────

UserRegistrationRequest  UserService             User (Entity)
├─ name                  ├─ registerUser()       ├─ id
├─ phoneNumber           │  ├─ validate         │  ├─ name
├─ upiId                 │  ├─ create User      │  ├─ phoneNumber
└─ pin                   │  └─ create Wallet    │  ├─ upiId
                         └─ return User         └─ pin

SendMoneyRequest         TransactionService      TransactionResponse
├─ senderUpi             ├─ sendMoney()          ├─ transactionId
├─ receiverUpi           │  ├─ validate          ├─ senderUpi
└─ amount                │  ├─ transfer          ├─ receiverUpi
                         │  └─ record            ├─ amount
                         └─ return Transaction   ├─ date
                                                 └─ status

AddMoneyRequest          WalletService           WalletResponse
├─ upiId                 ├─ addMoney()           ├─ walletId
└─ amount                │  ├─ validate          ├─ upiId
                         │  ├─ add to balance    └─ balance
                         │  └─ save
                         └─ return Wallet
```

## 🔐 Data Flow & Validation

```
INPUT → VALIDATION → BUSINESS LOGIC → DATABASE → RESPONSE
 ↓         ↓              ↓              ↓         ↓
 │         │              │              │         │
DTOs   jakarta.validation  Services   Repositories ResponseDTOs
       @NotBlank           @Transactional Spring   @Data
       @Pattern            Atomic ops    JPA      Lombok
       @NotNull            Error handling Queries
       @DecimalMin
```

## 📦 Package Structure

```
com.example.ewallet/
├── config/
│   └── SwaggerConfig.java
│       └── Configures OpenAPI/Swagger UI
│
├── controller/
│   ├── UserController.java
│   │   ├── POST /register
│   │   ├── POST /login
│   │   └── GET /profile
│   ├── WalletController.java
│   │   ├── GET /{upiId}
│   │   └── POST /add
│   └── TransactionController.java
│       ├── POST /send
│       └── GET /history/{upiId}
│
├── service/
│   ├── UserService.java
│   │   ├── registerUser()
│   │   ├── login()
│   │   └── getUserProfile()
│   ├── WalletService.java
│   │   ├── getWalletBalance()
│   │   └── addMoney()
│   └── TransactionService.java
│       ├── sendMoney()
│       ├── getTransactionHistory()
│       └── createTransaction()
│
├── entity/
│   ├── User.java
│   │   ├── @Entity @Table(name="users")
│   │   └── @Data (Lombok) generates getters/setters
│   ├── Wallet.java
│   │   ├── @Entity @Table(name="wallets")
│   │   └── @OneToOne User relationship
│   └── Transaction.java
│       ├── @Entity @Table(name="transactions")
│       └── @Enumerated(EnumType.STRING) status
│
├── dto/
│   ├── ApiResponse.java (Universal response wrapper)
│   ├── UserRegistrationRequest.java
│   ├── LoginRequest.java
│   ├── SendMoneyRequest.java
│   ├── AddMoneyRequest.java
│   ├── TransactionResponse.java
│   └── WalletResponse.java
│
├── repository/
│   ├── UserRepository extends JpaRepository<User, Long>
│   ├── WalletRepository extends JpaRepository<Wallet, Long>
│   └── TransactionRepository extends JpaRepository<Transaction, Long>
│
└── EWalletApplication.java
    └── @SpringBootApplication main entry point
```

## 🔄 API Endpoint Mapping

```
METHOD  ENDPOINT                           CONTROLLER METHOD      SERVICE METHOD
──────  ────────────────────────────────   ──────────────────     ──────────────────
POST    /api/users/register                registerUser()         registerUser()
POST    /api/users/login                   login()                login()
GET     /api/users/profile/{upiId}         getUserProfile()       getUserProfile()
GET     /api/wallet/{upiId}                getWalletBalance()     getWalletBalance()
POST    /api/wallet/add                    addMoney()             addMoney()
POST    /api/transaction/send              sendMoney()            sendMoney()
GET     /api/transaction/history/{upiId}   getTransactionHistory()getTransactionHistory()
```

## 🗄️ Database Schema

```
CREATE TABLE users (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  phone_number VARCHAR(10) UNIQUE NOT NULL,
  upi_id VARCHAR(255) UNIQUE NOT NULL,
  pin VARCHAR(10) NOT NULL
);

CREATE TABLE wallets (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT UNIQUE NOT NULL,
  balance DECIMAL(19,2) DEFAULT 0.00,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE transactions (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  sender_upi VARCHAR(255) NOT NULL,
  receiver_upi VARCHAR(255) NOT NULL,
  amount DECIMAL(19,2) NOT NULL,
  date DATETIME NOT NULL,
  status VARCHAR(20) NOT NULL,
  FOREIGN KEY (sender_upi) REFERENCES users(upi_id),
  FOREIGN KEY (receiver_upi) REFERENCES users(upi_id)
);
```

## 🔑 Key Design Patterns Used

1. **Controller-Service-Repository Pattern**
   - Separation of concerns
   - Easy testing
   - Maintainability

2. **Dependency Injection (DI)**
   - @RequiredArgsConstructor for constructor injection
   - Spring manages bean lifecycle

3. **DTO Pattern**
   - Separate request/response structures from entities
   - Validation at boundary layer

4. **Repository Pattern**
   - Spring Data JPA handles CRUD operations
   - Custom queries for complex searches

5. **Transactional Pattern**
   - @Transactional ensures atomic operations
   - All-or-nothing for money transfers

## 📊 Configuration Files

```
pom.xml (Maven Configuration)
├── Parent: spring-boot-starter-parent:3.4.0
├── Java: 21
├── Dependencies
│   ├── spring-boot-starter-web
│   ├── spring-boot-starter-data-jpa
│   ├── spring-boot-starter-validation
│   ├── mysql-connector-j:9.1.0
│   ├── lombok:1.18.36
│   ├── springdoc-openapi-starter-webmvc-ui:2.4.0
│   └── spring-boot-starter-test
└── Plugins
    ├── maven-compiler-plugin (Java 21, Lombok processor)
    └── spring-boot-maven-plugin

application.properties
├── spring.application.name=E-Wallet
├── server.port=8080
├── spring.datasource.url=jdbc:mysql://localhost:3306/phonepay_db
├── spring.datasource.username=root
├── spring.datasource.password=root
├── spring.jpa.hibernate.ddl-auto=update
└── spring.jpa.show-sql=true
```

---

This architecture ensures:
✅ Clean separation of concerns
✅ Easy to test (mock services)
✅ Scalable design
✅ Maintainable codebase
✅ Follows Spring Boot best practices
✅ RESTful API design
✅ Proper validation
✅ Transaction safety
