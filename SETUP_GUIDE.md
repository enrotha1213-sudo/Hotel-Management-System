# 🚀 Complete Setup Guide for Beginners

## Where to Run This Code?

### **Backend (Java Code):**
- Run on your **Windows, Mac, or Linux computer**
- Requires: Java IDE (IntelliJ IDEA or Eclipse)

### **Frontend (XAML Code):**
- Run on **Windows only**
- Requires: Visual Studio

### **Database:**
- Run on **Windows, Mac, or Linux**
- Can be on same computer or different server

---

## 📦 Step 1: Install Required Software

### For Windows Users (Complete Setup):

#### 1. Install Java Development Kit (JDK)
```
Download from: https://www.oracle.com/java/technologies/downloads/
- Download: Java SE 17 or higher
- Run the installer
- Click Next → Next → Install
- Close when done
```

**Verify Installation:**
- Press `Windows Key + R`
- Type: `cmd`
- Type: `java -version`
- You should see: `java version "17.x.x"`

#### 2. Install IDE (Choose ONE):

**Option A: IntelliJ IDEA (Recommended for Beginners)**
```
Download: https://www.jetbrains.com/idea/download/
- Download Community Edition (FREE)
- Run installer → Next → Finish
- Open IntelliJ
```

**Option B: Eclipse**
```
Download: https://www.eclipse.org/downloads/
- Download Eclipse IDE for Java Developers
- Extract folder
- Double-click eclipse.exe
```

#### 3. Install MySQL Database
```
Download: https://dev.mysql.com/downloads/mysql/
- Download MySQL Community Server
- Run installer
- Choose Setup Type: Developer Default
- Click Next through all screens
- When asked for password, set it to: "admin" (remember this!)
- Complete installation
```

**Verify MySQL Installation:**
- Press `Windows Key + R`
- Type: `cmd`
- Type: `mysql -u root -p`
- Enter password: `admin`
- You should see: `mysql>`
- Type: `exit`

#### 4. Install Visual Studio (For XAML UI)
```
Download: https://visualstudio.microsoft.com/downloads/
- Download Visual Studio Community (FREE)
- Run installer
- Select: ".NET desktop development" workload
- Click Install
- Wait for completion (takes 15-20 minutes)
```

#### 5. Install Maven
```
Download: https://maven.apache.org/download.cgi
- Download: apache-maven-3.9.x-bin.zip
- Extract to: C:\Program Files\apache-maven-3.9.x
- Add to Windows PATH:
  - Right-click "This PC" → Properties
  - Advanced system settings
  - Environment Variables
  - New → Variable name: MAVEN_HOME
  - Variable value: C:\Program Files\apache-maven-3.9.x
```

---

## 💾 Step 2: Create the Database

### Using MySQL Command Line:

1. **Open Command Prompt (CMD)**
   - Press `Windows Key + R`
   - Type: `cmd`
   - Press Enter

2. **Login to MySQL**
   ```
   mysql -u root -p
   ```
   - Enter password: `admin`

3. **Create Database**
   ```sql
   CREATE DATABASE hotel_management;
   USE hotel_management;
   ```

4. **Copy all SQL from `database/schema.sql`**
   - Open the schema.sql file
   - Copy everything
   - Paste in MySQL command line
   - Press Enter

5. **Test if it worked**
   ```sql
   SHOW TABLES;
   ```
   - You should see: `guests`, `rooms`, `bookings`, `staff`

---

## 🖥️ Step 3: Run Java Backend

### In IntelliJ IDEA:

1. **Open the Project**
   - File → Open
   - Select `Hotel-Management-System` folder
   - Click "Open as Project"

2. **Configure Database Connection**
   - Open: `src/utils/DatabaseConnection.java`
   - Change these lines:
   ```java
   String url = "jdbc:mysql://localhost:3306/hotel_management";
   String user = "root";
   String password = "admin";  // Your MySQL password
   ```

3. **Run a Service**
   - Right-click `GuestService.java`
   - Click "Run 'GuestService.main()'"
   - It should execute without errors

### In Eclipse:

1. **Import Project**
   - File → Import → Existing Maven Projects
   - Browse to `Hotel-Management-System` folder
   - Click Finish

2. **Same database configuration as above**

3. **Run**
   - Right-click file → Run As → Java Application

---

## 🎨 Step 4: Run XAML Frontend

### In Visual Studio:

1. **Open Solution**
   - File → Open → Project/Solution
   - Select `HotelManagementUI.sln`

2. **Restore NuGet Packages**
   - Tools → NuGet Package Manager → Manage NuGet Packages for Solution
   - Click "Restore"

3. **Run Application**
   - Press `F5` or click green Play button
   - Application window opens

4. **Connect to Java Backend**
   - Update connection string in code to your Java service IP/Port

---

## 📋 Different Ways to Run the Code

### **Option 1: Everything on One Computer (EASIEST FOR BEGINNERS)**
```
Your Computer:
├─ MySQL (Database)
├─ Java (Backend Services)
└─ Visual Studio (Frontend UI)
```

**Steps:**
1. Install all software
2. Create database with SQL scripts
3. Run Java services in IDE
4. Run XAML app in Visual Studio
5. Everything communicates locally

### **Option 2: Java Backend on Linux Server (ADVANCED)**
```
Your Windows PC:
└─ Visual Studio (Frontend)

Linux Server:
├─ MySQL (Database)
└─ Java (Backend Services)
```

**Steps:**
1. Deploy Java code to Linux server
2. Run with: `java -jar HotelManagement.jar`
3. Connect from Windows UI to server IP

### **Option 3: Cloud Deployment (MOST PROFESSIONAL)**
```
Cloud Server (AWS, Azure, Google Cloud):
├─ MySQL Database
└─ Java Backend

Your Computer:
└─ Visual Studio (Frontend)
```

---

## 🧪 Testing If Everything Works

### Test 1: Database Connection
```java
// Run this Java code
import java.sql.*;

public class TestConnection {
    public static void main(String[] args) {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            Connection conn = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/hotel_management",
                "root", "admin");
            
            System.out.println("✅ Database connected successfully!");
            conn.close();
        } catch (Exception e) {
            System.out.println("❌ Error: " + e.getMessage());
        }
    }
}
```

### Test 2: View Database Tables
```sql
-- Run in MySQL
USE hotel_management;
SHOW TABLES;
DESC guests;
DESC rooms;
```

### Test 3: Insert Test Data
```sql
-- Run in MySQL
INSERT INTO guests (first_name, last_name, email, phone)
VALUES ('John', 'Doe', 'john@email.com', '1234567890');

SELECT * FROM guests;
```

---

## ⚠️ Common Problems & Solutions

### Problem: "java: command not found"
**Solution:** Java not installed. Download from oracle.com and install JDK

### Problem: "mysql: command not found"
**Solution:** MySQL not in PATH. Reinstall MySQL or add to PATH manually

### Problem: "Cannot connect to database"
**Solution:** 
- Check MySQL is running: `mysql -u root -p`
- Check credentials in DatabaseConnection.java
- Verify database exists: `SHOW DATABASES;`

### Problem: XAML app won't start
**Solution:**
- Install Visual Studio with ".NET desktop development"
- Update NuGet packages
- Clean solution and rebuild

### Problem: Port already in use
**Solution:**
- Change port in Java code
- Or: `netstat -ano | findstr :8080` to find what's using port

---

## 🎯 Quick Reference Commands

| Task | Command |
|------|---------|
| Start MySQL | `mysql -u root -p` |
| View databases | `SHOW DATABASES;` |
| Select database | `USE hotel_management;` |
| View tables | `SHOW TABLES;` |
| Compile Java | `javac *.java` |
| Run Java class | `java ClassName` |
| Maven build | `mvn clean install` |
| Maven run | `mvn spring-boot:run` |

---

## 🎓 What Each Component Does

### Database (MySQL)
- **Stores** all guest, room, booking data
- **Runs 24/7** to keep data safe
- **Accessed** by Java backend

### Java Backend
- **Processes** business logic (check-in, payments, etc.)
- **Connects** Java code to database
- **Handles** calculations and validations
- **Serves** requests from XAML UI

### XAML Frontend
- **Shows** beautiful user interface
- **Takes** user input (clicks, typing)
- **Sends** requests to Java backend
- **Displays** results on screen

---

## 📞 Getting Help

If you get errors:
1. Read the error message carefully
2. Google the error message
3. Check Stack Overflow
4. Ask on GitHub Issues

---

## ✅ Checklist Before Starting

- [ ] Java JDK installed
- [ ] IDE installed (IntelliJ or Eclipse)
- [ ] MySQL installed and running
- [ ] Visual Studio installed (for XAML)
- [ ] Maven installed
- [ ] Database created with schema.sql
- [ ] DatabaseConnection.java updated with your password

**Once all checked, you're ready to start coding! 🚀**
