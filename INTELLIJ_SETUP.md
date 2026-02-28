# IntelliJ IDEA Configuration for E-Wallet Project

## ✅ Enable Lombok Annotation Processing

### Step 1: Open Settings
1. **File** → **Settings** (Windows/Linux) or **IntelliJ IDEA** → **Preferences** (macOS)

### Step 2: Navigate to Annotation Processors
**Build, Execution, Deployment** → **Compiler** → **Annotation Processors**

### Step 3: Enable Processing
- ✅ Check **Enable annotation processing**
- ✅ Check **Obtain processors from project classpath**
- ✅ Check **Store generated sources relative to module content root**

## ✅ Set Java Compiler Version

### Step 1: Open Project Settings
**File** → **Project Structure** → **Project**

### Step 2: Set Language Level
- **SDK**: OpenJDK 21
- **Language level**: 21

## ✅ Enable Built-in Lombok Support

### Step 1: Install/Enable Plugin
**File** → **Settings** → **Plugins**

### Step 2: Search and Install
- Search: **Lombok**
- If not installed, click **Install**
- If already installed, ensure it's **Enabled** ✅

## ✅ Configure Module Settings

### Step 1: Open Project Structure
**File** → **Project Structure** → **Modules** → **phonepay-wallet**

### Step 2: Set Java Version
- **Language level**: 21
- **SDK**: OpenJDK 21 or higher

## 🔧 IDE Inspections

### Enable These Inspections
Go to **File** → **Settings** → **Editor** → **Inspections**

Search for:
- ✅ **Lombok** - Enable all Lombok-related inspections
- ✅ **Spring** - Enable Spring framework inspections
- ✅ **Bean** - Enable Spring Bean inspection

## 🔄 Recompile & Refresh

After making these changes:

1. **File** → **Invalidate Caches and Restart...**
2. Select **Invalidate and Restart**
3. Wait for IDE to restart and reindex

## ✅ Verify Setup

### Test Compilation
1. Right-click `src/main/java` folder
2. Select **Compile 'java'**
3. Should complete without errors

### Run Application
1. Open `EWalletApplication.java`
2. Click the green ▶ button next to `main()` method
3. Or press **Ctrl+Shift+F10** (Windows) or **Ctrl+Shift+R** (macOS)

### Check Lombok Generation
1. Navigate to any entity class (e.g., `User.java`)
2. Press **Ctrl+Q** to see quick documentation
3. You should see generated getter/setter methods

## 🐛 If Errors Persist

### Option 1: Clear Cache
1. **File** → **Invalidate Caches and Restart...**
2. Select **Invalidate and Restart**

### Option 2: Rebuild Project
1. **Build** → **Rebuild Project**
2. Wait for completion

### Option 3: Maven Refresh
1. **View** → **Tool Windows** → **Maven**
2. Right-click `phonepay-wallet` project
3. Select **Reimport**

### Option 4: Command Line Build
```bash
cd Z:\E-Wallet
mvnw.cmd clean compile -DskipTests
```

## 📋 IDE Plugins Recommended

| Plugin | Purpose | Status |
|--------|---------|--------|
| Lombok | Annotation processing | **Required** ✅ |
| Spring Boot Helper | Spring Boot utilities | Optional |
| Database Tools | Database management | Useful |
| REST Client | API testing | Optional |

## 🌐 IDE Run Configurations

### Create Run Configuration

1. **Run** → **Edit Configurations**
2. Click **+** to add new configuration
3. Select **Spring Boot**
4. Fill in:
   - **Name**: E-Wallet
   - **Main class**: `com.example.ewallet.EWalletApplication`
   - **VM options**: `-Xmx512m`
   - **Working directory**: `Z:\E-Wallet`

5. Click **OK**

### Run Application
- Click the green ▶ button or press **Shift+F10**

## 💡 Tips

- If IDE shows Lombok errors but Maven works, it's an IDE caching issue
- Use **Invalidate Caches** before rebuilding
- Check that Lombok plugin is enabled in plugins settings
- Ensure Java 21 SDK is installed and selected

## ✨ Verify Everything Works

Once configured:

1. All compilation errors should disappear
2. Code completion should work for generated getters/setters
3. Navigation should work with Lombok-generated methods
4. Application should run without errors
5. Database should auto-create on startup

---

**If configuration is complete**, you're ready to build and run the application!
