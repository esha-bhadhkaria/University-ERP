# University ERP System

A desktop-based **University Enterprise Resource Planning (ERP) system** designed to streamline academic and administrative workflows, including student enrollment, course management, grade recording, and user administration.

Built using **Java Swing, MySQL, and JDBC**, the application incorporates secure authentication, role-based access control, and a dual-database architecture to ensure data separation and integrity.

## Key Features

### 1. Core Functionality
- **Student Management:** Student registration, course enrollment, timetable access, and academic record management.
- **Instructor Management:** Assigned section management, grade entry, class statistics, and grade import/export.
- **Admin Management:** User administration, system maintenance controls, and database backups.
- **Role-Based Workflows:** Separate interfaces and permissions for Administrators, Instructors, and Students.

### 2. Architecture and Security
- **Dual Database Architecture:** Separates authentication data (`erp_auth`) from academic data (`erp_main`).
- **Secure Password Storage:** Passwords are stored as BCrypt hashes using 10 hashing rounds; plaintext passwords are never stored.
- **Role-Based Access Control (RBAC):** Enforced at the service layer through `AccessRuleChecker.java` before write operations.
- **Data Ownership:** Students and instructors can only access or modify records they are authorized to manage.
- **Maintenance Mode:** Administrators can enable a system-wide view-only mode for Student and Instructor roles.

### 3. Additional Security Features
- **Login Lockout:** Accounts are temporarily locked for 15 minutes after five consecutive failed login attempts.
- **Password Management:** Secure password change functionality with password history checks to prevent reuse.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Java |
| User Interface | Java Swing, FlatLaf |
| Database | MySQL 8.0+ |
| Database Connectivity | JDBC, MySQL Connector/J |
| Connection Pooling | HikariCP |
| Authentication | jBCrypt (BCrypt hashing) |
| Layout Management | MigLayout |
| Build Tool | Maven |
| Logging | SLF4J, Logback |
| CSV Processing | OpenCSV |

## Setup and Installation

### Prerequisites
- JDK 11 or later
- MySQL 8.0 or later
- Apache Maven

### 1. Clone the Repository

```bash
git clone <repository-url>
cd University-ERP
```

### 2. Configure the Databases

Create the two required databases:

```sql
CREATE DATABASE erp_auth;
CREATE DATABASE erp_main;
```

Execute the SQL scripts in the following order:

```bash
mysql -u root -p < sql/01_create_auth_db.sql
mysql -u root -p < sql/02_create_erp_db.sql
mysql -u root -p < sql/03_seed_data.sql
```

The scripts create the required tables and insert sample users, courses, and enrollment data.

### 3. Configure Database Credentials

Update `src/main/resources/db.properties` with your local MySQL credentials:

```properties
# Authentication Database
auth.db.host=localhost
auth.db.port=3306
auth.db.name=erp_auth
auth.db.user=root
auth.db.password=your_password

# Academic Database
erp.db.host=localhost
erp.db.port=3306
erp.db.name=erp_main
erp.db.user=root
erp.db.password=your_password
```

### 4. Build and Run

Build the project using Maven:

```bash
mvn clean install
```

Run the generated executable JAR:

```bash
java -jar target/university-erp-1.0.0.jar
```

Replace the JAR filename with the actual generated filename if it differs.

## Default Test Credentials

The sample users created through `03_seed_data.sql` use the following credentials.

**Default password:** `password123`

| Username | Role | Permissions |
|---|---|---|
| `admin1` | ADMIN | Full system control, maintenance mode, backups |
| `inst1` | INSTRUCTOR | Assigned sections, grade entry, class statistics |
| `stu1` | STUDENT | Course registration, timetable |
| `stu2` | STUDENT | Course registration, timetable |

## Testing and Validation

The application includes sample data covering administrators, instructors, students, courses, sections, enrollments, and grades.

The following scenarios were used to validate application behavior:

| Role | Test Scenario | Expected Outcome |
|---|---|---|
| Common | Login with an incorrect password | Login rejected with an appropriate error message |
| Student | Register for a full section | Registration blocked |
| Student | Register for the same section twice | Duplicate registration blocked |
| Student | Drop a section after the deadline | Drop operation blocked |
| Admin | Enable Maintenance Mode | System status updates and Student/Instructor write operations are blocked |
| Admin | Disable Maintenance Mode | Normal system functionality is restored |

## External Libraries and Dependencies

| Library | Purpose |
|---|---|
| FlatLaf | Modern Look and Feel for Java Swing |
| FlatLaf Extras | Additional UI components and utilities |
| MigLayout | Flexible layout management for Swing forms |
| HikariCP | JDBC connection pooling for both databases |
| jBCrypt | Secure one-way password hashing and verification |
| MySQL Connector/J | JDBC connectivity to MySQL |
| SLF4J & Logback | Logging, debugging, and error reporting |
| OpenCSV | CSV import and export for grades and transcripts |

## Project Structure

```text
University-ERP/
│
├── src/
│   └── main/
│       ├── java/edu/univ/erp/
│       │   ├── ErpApplication.java
│       │   ├── auth/           # Authentication, BCrypt, sessions
│       │   ├── access/         # RBAC and maintenance enforcement
│       │   ├── domain/         # Application data models
│       │   ├── data/           # Data Access Objects (DAOs)
│       │   └── service/        # Business logic and workflows
│       │
│       └── resources/
│           └── db.properties   # Database configuration
│
├── sql/
│   ├── 01_create_auth_db.sql
│   ├── 02_create_erp_db.sql
│   └── 03_seed_data.sql
│
├── pom.xml
└── README.md
```

## Troubleshooting

**Database initialization failed**
- Ensure the MySQL service is running.
- Verify database names and credentials in `db.properties`.

**Access denied by MySQL**
- Check the configured username and password.
- Ensure the database user has appropriate permissions on both databases.

**ClassNotFoundException**
- Rebuild the project using `mvn clean install`.
- Verify that the correct executable JAR is being used.

**Login rejected after multiple attempts**
- The account may be temporarily locked after five consecutive failed attempts.
- Wait 15 minutes before trying again.

**Application hangs or crashes**
- Check console logs for SQL errors and connection-related issues.
- Inspect DAO logging output for further details.

---

**Note:** The default test credentials are intended only for local testing. Change or remove sample credentials before deploying the application in a production environment.
