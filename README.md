# 📦 Office Supply Management System

A full-stack web application for managing office supply requests. Employees can raise supply requests, and admins can approve or reject them with automatic inventory deduction.

---

## 🗂 Project Structure

```
Office Supply System/
├── office-supply-backend/    # Spring Boot REST API (Java 17)
└── office-supply-frontend/   # React 18 frontend
```

---

## ✨ Features

| Role     | Capabilities                                                              |
| -------- | ------------------------------------------------------------------------- |
| Employee | Login, submit supply requests, view personal request history              |
| Admin    | Login, view all requests, approve/reject with reason, view full inventory |

---

## 🛠 Tech Stack

| Layer    | Technology                                       |
| -------- | ------------------------------------------------ |
| Backend  | Java 17, Spring Boot 3.2, Spring Data JPA, MySQL |
| Frontend | React 18, Axios                                  |
| Build    | Maven 3.x, npm / React Scripts 5                 |

---

## ⚙️ Prerequisites

Make sure the following are installed on your machine:

| Tool         | Version | Download                               |
| ------------ | ------- | -------------------------------------- |
| Java JDK     | 17+     | https://adoptium.net/                  |
| Apache Maven | 3.8+    | https://maven.apache.org/download.cgi  |
| Node.js      | 18+     | https://nodejs.org/                    |
| MySQL Server | 8.0+    | https://dev.mysql.com/downloads/mysql/ |
| Git          | latest  | https://git-scm.com/                   |

> **Verify installations:**
>
> ```bash
> java -version
> mvn -version
> node -version
> npm -version
> mysql --version
> ```

---

## 🗄️ Database Setup

### Option A — Automatic (Recommended)

Spring Boot will create the `office_supply_db` database and all tables automatically on first startup using JPA. No manual SQL needed.

### Option B — Manual

1. Open MySQL Workbench or your MySQL client.
2. Run the schema file:
   ```sql
   source office-supply-backend/src/main/resources/schema.sql
   ```
   This creates the database, tables, and inserts sample data.

### Default MySQL credentials used by the app

| Setting  | Default          |
| -------- | ---------------- |
| Host     | localhost        |
| Port     | 3306             |
| Database | office_supply_db |
| Username | root             |
| Password | root             |

> If your MySQL credentials differ, update `office-supply-backend/src/main/resources/application.properties`:
>
> ```properties
> spring.datasource.username=YOUR_USERNAME
> spring.datasource.password=YOUR_PASSWORD
> ```
>
> Or set environment variables `DB_USERNAME` and `DB_PASSWORD` before starting the backend.

---

## 🚀 Running the Application

### Step 1 — Start the Backend

```bash
cd office-supply-backend
mvn spring-boot:run
```

The backend starts on **http://localhost:8080**

> Expected output: `Started OfficeSupplyApplication in X.XXX seconds`

### Step 2 — Start the Frontend

Open a **new terminal** window:

```bash
cd office-supply-frontend
npm install        # only needed on first run
npm start
```

The frontend opens automatically at **http://localhost:3000**

---

## 🔑 Default Login Credentials

No password is required. Just enter a name and select a role.

| Name          | Role     | Notes                    |
| ------------- | -------- | ------------------------ |
| Admin User    | ADMIN    | Pre-seeded admin account |
| Alice Johnson | EMPLOYEE | Pre-seeded employee      |
| Bob Smith     | EMPLOYEE | Pre-seeded employee      |

> You can also type any new name — the system will auto-register the user.

---

## 🌐 API Endpoints

Base URL: `http://localhost:8080`

### Users

| Method | Endpoint       | Description              |
| ------ | -------------- | ------------------------ |
| POST   | `/users/login` | Login or register a user |
| GET    | `/users`       | Get all users (admin)    |
| GET    | `/users/{id}`  | Get user by ID           |

### Requests

| Method | Endpoint                 | Description                                |
| ------ | ------------------------ | ------------------------------------------ |
| POST   | `/requests`              | Submit a new supply request                |
| GET    | `/requests`              | Get all requests (admin)                   |
| GET    | `/requests/user/{id}`    | Get requests by employee                   |
| PUT    | `/requests/{id}/approve` | Approve a request (auto-deducts inventory) |
| PUT    | `/requests/{id}/reject`  | Reject a request with reason               |

### Inventory

| Method | Endpoint     | Description             |
| ------ | ------------ | ----------------------- |
| GET    | `/inventory` | Get all inventory items |

---

## 🏗 Build for Production

### Backend (JAR)

```bash
cd office-supply-backend
mvn clean package -DskipTests
# Output: target/office-supply-backend-1.0.0.jar
java -jar target/office-supply-backend-1.0.0.jar
```

### Frontend (Static files)

```bash
cd office-supply-frontend
npm run build
# Output: build/ folder — deploy to any static host (Nginx, Apache, Vercel, etc.)
```

---

## 🐞 Troubleshooting

| Problem                                                | Solution                                                                     |
| ------------------------------------------------------ | ---------------------------------------------------------------------------- |
| `Access denied for user 'root'@'localhost'`            | Update MySQL credentials in `application.properties`                         |
| `Port 8080 already in use`                             | Kill the process on 8080 or change `server.port` in `application.properties` |
| `Port 3000 already in use`                             | React will prompt to use another port — press `Y`                            |
| `npm install` fails                                    | Delete `node_modules/` and `package-lock.json`, then re-run `npm install`    |
| Frontend shows "Login failed. Is the backend running?" | Make sure the backend is started first on port 8080                          |
| Tables not created                                     | Ensure MySQL is running and the user has CREATE DATABASE privileges          |

---

## 📁 Key Source Files

```
office-supply-backend/src/main/java/com/officesupply/
├── OfficeSupplyApplication.java       # Entry point
├── config/CorsConfig.java             # CORS configuration
├── controller/                        # REST controllers
│   ├── UserController.java
│   ├── InventoryController.java
│   └── RequestController.java
├── service/                           # Business logic
├── entity/                            # JPA entities (User, Inventory, Request)
├── repository/                        # Spring Data JPA repositories
└── dto/                               # Data Transfer Objects

office-supply-frontend/src/
├── App.js                             # Root component + routing logic
├── pages/
│   ├── LoginPage.js                   # Login screen
│   ├── EmployeeDashboard.js           # Employee view
│   └── AdminDashboard.js              # Admin view
└── api/api.js                         # Centralized Axios API calls
```

---

## 👤 Author

Developed by **Ranvijay Singh Rathour**
