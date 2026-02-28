# E-Wallet Project Configuration Summary

## 📋 Project Overview
- **Project Name**: PhonePe Wallet Backend (E-Wallet)
- **Location**: `Z:\E-Wallet`
- **Type**: Spring Boot REST API
- **Language**: Java 21
- **Build Tool**: Maven (with Maven Wrapper)

## 🔧 Configuration Updates Applied

### 1. **Spring Boot Version**
- **Updated From**: 3.2.0
- **Updated To**: 3.4.0 (Latest stable)
- **Reason**: Better Java 21 compatibility and latest features

### 2. **Java Version**
- **Updated From**: Java 17
- **Updated To**: Java 21 (LTS)
- **Configuration**:
  ```xml
  <java.version>21</java.version>
  <maven.compiler.source>21</maven.compiler.source>
  <maven.compiler.target>21</maven.compiler.target>
  ```

### 3. **Maven Compiler Plugin**
- **Added explicit configuration** for Lombok annotation processing
- **Source/Target**: Java 21
- **Lombok Version**: 1.18.36

### 4. **OpenAPI/Swagger**
- **Updated From**: 2.3.0
- **Updated To**: 2.4.0
- **Reason**: Better compatibility with Spring Boot 3.4.0

## 📦 Project Structure

### **Locations & Paths**
```
Z:\E-Wallet/
├── src/main/java/com/example/ewallet/
│   ├── EWalletApplication.java
│   ├── config/
│   │   └── SwaggerConfig.java
│   ├── controller/
│   │   ├── UserController.java
│   │   ├── WalletController.java
│   │   └── TransactionController.java
│   ├── service/
│   │   ├── UserService.java
│   │   ├── WalletService.java
│   │   └── TransactionService.java
│   ├── entity/
│   │   ├── User.java
│   │   ├── Wallet.java
│   │   └── Transaction.java
│   └── dto/
│       ├── ApiResponse.java
│       ├── UserRegistrationRequest.java
│       ├── LoginRequest.java
│       ├── SendMoneyRequest.java
│       ├── AddMoneyRequest.java
│       ├── TransactionResponse.java
│       └── WalletResponse.java
├── src/main/resources/
│   └── application.properties
├── pom.xml
├── mvnw / mvnw.cmd
└── target/ (build output)
```

### **Database Configuration**
- **Type**: MySQL
- **Database Name**: `phonepay_db`
- **Host**: localhost:3306
- **Username**: root
- **Password**: root
- **Auto-Create**: Enabled

### **Server Configuration**
- **Port**: 8080
- **Application Name**: E-Wallet
- **Context Path**: /

### **API Endpoints**
- **Base URL**: `http://localhost:8080/api`
- **Swagger UI**: `http://localhost:8080/swagger-ui.html`
- **API Docs**: `http://localhost:8080/v3/api-docs`

#### Available Controllers
1. **User Management** (`/api/users`)
   - POST `/register` - Register new user
   - POST `/login` - User login

2. **Wallet Management** (`/api/wallet`)
   - GET `/{upiId}` - Get wallet balance
   - POST `/add` - Add money to wallet

3. **Transaction Operations** (`/api/transaction`)
   - POST `/send` - Send money
   - GET `/history/{upiId}` - Get transaction history

## 🏗️ Build & Compilation

### **Maven Commands**

**Clean Build**:
```bash
./mvnw clean compile
```

**Build with Tests**:
```bash
./mvnw clean verify
```

**Run Application**:
```bash
./mvnw spring-boot:run
```

**Package as JAR**:
```bash
./mvnw clean package
```

## 📋 DTOs & Entities

### **Entity Classes (All with Lombok @Data)**
1. **User** - User account information
   - Fields: id, name, phoneNumber, upiId, pin, wallet

2. **Wallet** - User wallet
   - Fields: id, user, balance

3. **Transaction** - Transaction records
   - Fields: id, senderUpi, receiverUpi, amount, date, status
   - Enum: TransactionStatus (SUCCESS, FAILED, PENDING)

### **DTO Classes (All with Lombok @Data & Validations)**
1. **ApiResponse** - Unified API response format
   - Fields: success, message, data

2. **UserRegistrationRequest** - User registration
   - Fields: name, phoneNumber, upiId, pin (all with validation)

3. **LoginRequest** - User login
   - Fields: phoneNumber, pin

4. **SendMoneyRequest** - Money transfer
   - Fields: senderUpi, receiverUpi, amount

5. **AddMoneyRequest** - Add money to wallet
   - Fields: upiId, amount

6. **TransactionResponse** - Transaction response
7. **WalletResponse** - Wallet balance response

## 🔒 Security & Validation

- **Input Validation**: All DTOs use Jakarta Bean Validation
- **PIN Format**: 4-6 digits only
- **Phone Number**: 10 digits required
- **UPI ID**: alphanumeric with specific format
- **Amount**: Minimum of 1 unit required

## 📚 Dependencies

### **Core Spring Boot**
- spring-boot-starter-web
- spring-boot-starter-data-jpa
- spring-boot-starter-validation

### **Database**
- MySQL Connector/J (9.1.0)

### **Documentation**
- springdoc-openapi-starter-webmvc-ui (2.4.0)

### **Development**
- Lombok (1.18.36)
- Spring Boot Test Suite

## ✅ Next Steps

1. **Build the Project**:
   ```bash
   cd Z:\E-Wallet
   ./mvnw clean compile
   ```

2. **Create MySQL Database** (if not exists):
   ```sql
   CREATE DATABASE IF NOT EXISTS phonepay_db;
   ```

3. **Run the Application**:
   ```bash
   ./mvnw spring-boot:run
   ```

4. **Access Swagger UI**:
   - Navigate to: `http://localhost:8080/swagger-ui.html`

## 🐛 Troubleshooting

### If Compilation Fails:
1. Ensure Java 21 is installed
2. Clear Maven cache: `mvnw clean`
3. Check Lombok annotation processing is enabled in IDE
4. Rebuild project: `mvnw clean compile`

### If Port 8080 is in Use:
- Modify `src/main/resources/application.properties`:
  ```properties
  server.port=8081
  ```

### If Database Connection Fails:
1. Ensure MySQL is running
2. Check credentials in `application.properties`
3. Verify database `phonepay_db` exists

## 📝 Configuration Files Modified

1. **pom.xml**
   - Updated Spring Boot parent version: 3.4.0
   - Updated Java version: 21
   - Added Maven Compiler Plugin configuration
   - Updated springdoc-openapi version: 2.4.0
   - Added Lombok annotation processor configuration

All paths and configurations are now properly set for your Windows environment at `Z:\E-Wallet`.
