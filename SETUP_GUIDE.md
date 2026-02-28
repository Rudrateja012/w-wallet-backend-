# E-Wallet (PhonePe Wallet Backend) - Setup & Build Guide

## 🚀 Quick Start

### Prerequisites
- **Java 21+** (LTS recommended)
- **Maven 3.8.1+** (or use included Maven Wrapper)
- **MySQL 5.7+** running on localhost:3306
- **IDE**: IntelliJ IDEA, Eclipse, or VS Code

### Step 1: Verify Java Installation
```bash
java -version
# Output should show Java 21.x.x
```

### Step 2: Set Up MySQL Database
```sql
CREATE DATABASE IF NOT EXISTS phonepay_db;
```

**Or** let Spring Boot auto-create it (enabled in `application.properties` with `createDatabaseIfNotExist=true`).

### Step 3: Build the Project

#### Option A: Using Maven Wrapper (Recommended for Windows)
```bash
cd Z:\E-Wallet
mvnw.cmd clean compile
```

#### Option B: Using Maven (if installed globally)
```bash
cd Z:\E-Wallet
mvn clean compile
```

### Step 4: Run the Application

#### Option A: Using Maven
```bash
mvnw.cmd spring-boot:run
```

#### Option B: Using IDE
1. Open `EWalletApplication.java`
2. Right-click → Run 'EWalletApplication.main()'

#### Option C: Run JAR File
```bash
mvnw.cmd clean package
java -jar target/phonepay-wallet-1.0.0.jar
```

### Step 5: Verify Application is Running
You should see output like:
```
========================================
PhonePe Wallet Backend Started!
API Base URL: http://localhost:8080/api
Swagger UI: http://localhost:8080/swagger-ui.html
API Docs: http://localhost:8080/v3/api-docs
Database: MySQL (phonepay_db)
========================================
```

## 🌐 API Documentation

Once running, access:
- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **OpenAPI Spec**: http://localhost:8080/v3/api-docs

### Available Endpoints

#### User Management
```
POST   /api/users/register
POST   /api/users/login
```

#### Wallet Operations
```
GET    /api/wallet/{upiId}
POST   /api/wallet/add
```

#### Transactions
```
POST   /api/transaction/send
GET    /api/transaction/history/{upiId}
```

## ⚙️ Configuration

### Database Settings (`src/main/resources/application.properties`)
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/phonepay_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=root
```

### Server Settings
```properties
server.port=8080
spring.application.name=E-Wallet
```

### Change Port
Edit `application.properties` and change:
```properties
server.port=8081  # Change to any available port
```

## 📋 Project Structure

```
Z:\E-Wallet/
├── src/
│   ├── main/
│   │   ├── java/com/example/ewallet/
│   │   │   ├── config/          # Spring configuration
│   │   │   ├── controller/      # REST controllers
│   │   │   ├── service/         # Business logic
│   │   │   ├── entity/          # JPA entities
│   │   │   ├── dto/             # Data transfer objects
│   │   │   ├── repository/      # Data access layer
│   │   │   └── EWalletApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/                    # Test files
├── pom.xml                      # Maven configuration
├── mvnw & mvnw.cmd              # Maven wrapper scripts
└── target/                      # Build output (generated)
```

## 🛠️ Maven Commands

| Command | Purpose |
|---------|---------|
| `mvnw clean` | Remove build artifacts |
| `mvnw compile` | Compile source code only |
| `mvnw test` | Run unit tests |
| `mvnw package` | Create JAR file |
| `mvnw clean package` | Full clean build with JAR |
| `mvnw spring-boot:run` | Run application directly |
| `mvnw dependency:tree` | Show dependency hierarchy |

## 🔍 Troubleshooting

### Issue: "Port 8080 already in use"
**Solution**: Change the port in `application.properties` or kill the process using port 8080

### Issue: "MySQL connection refused"
**Solution**: 
1. Ensure MySQL is running
2. Verify credentials in `application.properties`
3. Check database `phonepay_db` exists

### Issue: "Cannot find symbol" compilation errors
**Solution**:
1. Run `mvnw clean` to clear cache
2. Enable Lombok annotation processing in IDE
3. Rebuild project

**IntelliJ IDEA**:
- Settings → Build, Execution, Deployment → Compiler → Annotation Processors
- Check "Enable annotation processing"

**Eclipse**:
- Right-click Project → Properties → Project Facets
- Ensure Lombok is configured

### Issue: Java version mismatch
**Solution**:
```bash
java -version  # Verify Java 21 is installed
echo %JAVA_HOME%  # Check JAVA_HOME environment variable
```

## 📝 Key Configuration Changes

Your project has been updated with:

1. **Spring Boot 3.4.0** (from 3.2.0) - Latest stable version
2. **Java 21** (from 17) - Latest LTS version
3. **Lombok 1.18.36** - Properly configured with annotation processing
4. **springdoc-openapi 2.4.0** - Latest OpenAPI/Swagger support
5. **Maven Compiler Plugin** - Explicit configuration for Java 21

All paths are configured for Windows environment at `Z:\E-Wallet`.

## 📚 Additional Resources

- [Spring Boot Official Guide](https://spring.io/projects/spring-boot)
- [Spring Data JPA Documentation](https://spring.io/projects/spring-data-jpa)
- [Lombok Documentation](https://projectlombok.org/)
- [OpenAPI/Swagger UI](https://springdoc.org/)

## 🤝 Support

If you encounter any issues:
1. Check the troubleshooting section above
2. Review the build output for specific error messages
3. Ensure all prerequisites are installed
4. Verify MySQL database is running and accessible

---

**Project Location**: `Z:\E-Wallet`  
**Language**: Java 21  
**Framework**: Spring Boot 3.4.0  
**Build Tool**: Maven  
**Last Updated**: January 29, 2026
