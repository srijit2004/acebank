# How to Run AceBank Lite

## 1. Prerequisites

- **Java 21**
- **Maven** (to build)
- **MySQL 8** running locally with a database (e.g. `acebank_lite` or create it)
- **Tomcat 10+** (for Jakarta Servlet 6), or use **Smart Tomcat** in the IDE

## 2. Database

- Create a database (if it doesn’t exist):
  ```sql
  CREATE DATABASE IF NOT EXISTS acebank_lite;
  ```
- Ensure `src/main/resources/application-dev.properties` has the correct URL, user, and password for your MySQL.

## 3. Build the app

From the project root:

```bash
mvn clean package -DskipTests
```

This produces `target/ace-bank-lite.war`.

## 4. Start the server

### Option A: Smart Tomcat (recommended in Cursor/VS Code / IntelliJ)

1. Install the **Smart Tomcat** extension (if not already).
2. Configure Smart Tomcat to use your **Tomcat 10** installation and this project.
3. Use **Run** / **Debug** with the **Smart Tomcat** configuration (e.g. “ace-bank-lite” or your configured app name).
4. Wait until the server is fully started (see the Run/Debug console).

### Option B: Manual Tomcat

1. Copy `target/ace-bank-lite.war` into Tomcat’s `webapps/` folder.
2. Start Tomcat (e.g. run `bin/catalina.bat start` on Windows or `bin/catalina.sh start` on Linux/Mac).
3. Wait until the app is deployed (Tomcat may extract the WAR on first start).

## 5. Open the app in the browser

- **If the app is deployed with context path `/ace-bank-lite`** (default when the WAR name is `ace-bank-lite.war`):
  - **URL:** `http://localhost:8080/ace-bank-lite/`
- **If the app is deployed as root** (e.g. context `/` or WAR named `ROOT.war`):
  - **URL:** `http://localhost:8080/`

In Cursor/VS Code you can use **Run and Debug** and choose **“Open AceBank (Chrome)”** to open the first URL. **Start the server with Smart Tomcat before launching Chrome**, or the page will not load.

## 6. If “it’s not running / not opening”

- **Server not starting**
  - Check that **port 8080** is free (no other Tomcat or app using it).
  - Check the **Run/Debug** or **Tomcat** console for errors (e.g. port in use, class not found, config error).
- **Page not loading**
  - Confirm the **correct URL** (see step 5). Using only `http://localhost:8080` often fails; use `http://localhost:8080/ace-bank-lite/` unless you deployed as root.
  - In Smart Tomcat, check the **context path** shown when the server starts; that path must be part of the URL (e.g. `/ace-bank-lite`).
- **Errors after opening the app**
  - Ensure **MySQL** is running and the database exists.
  - Ensure **application-dev.properties** exists under `src/main/resources` and has correct DB and (if used) mail settings.
