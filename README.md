# Inventory Management System

A Java-based web application for managing product inventory, stock movements, and access to administrative and manager functions. Developed as an Advanced Java academic project.

The `v-1.0` branch contains the application implementation, including the controllers, DAO layer, models, utilities, and web application files.

## Features

- User login and logout with session-based authentication
- Role-based access for administrators and managers
- Separate admin and manager dashboards
- Product addition and updates
- Inventory stock updates and movement records
- Manager account management
- Database-backed inventory and user data

## Technology Stack

| Layer | Technology |
| --- | --- |
| Backend | Java, Servlets |
| Views | JSP |
| Database access | JDBC |
| Database | PostgreSQL |
| Architecture | MVC, Data Access Object (DAO) |
| Tooling | Eclipse project structure, Git |

## Architecture

```mermaid
flowchart LR
    U[User / Browser] --> C[Java Servlet Controllers]
    C --> D[DAO Layer]
    D --> P[(PostgreSQL)]
    C --> V[JSP Views]
    V --> U
```

Controllers process requests and coordinate application logic. The DAO layer separates database operations from request handling, and JSP pages provide the user interface.

## Project Structure

```text
src/main/
├── java/
│   ├── com/inventory/
│   │   ├── controller/
│   │   │   ├── AddProductServlet.java
│   │   │   ├── AdminDashboardServlet.java
│   │   │   ├── LoginServlet.java
│   │   │   ├── LogoutServlet.java
│   │   │   ├── ManageManagerServlet.java
│   │   │   ├── ManagerDashboardServlet.java
│   │   │   ├── StockMovementServlet.java
│   │   │   └── UpdateProductServlet.java
│   │   ├── dao/
│   │   ├── model/
│   │   └── utils/
│   └── db.properties.example
└── webapp/
```

## Getting Started

### Prerequisites

- Java Development Kit (JDK)
- Eclipse IDE with Enterprise Java / web development tooling, or an equivalent IDE
- A servlet container compatible with the project's Servlet API imports (for example, Apache Tomcat)
- PostgreSQL and the PostgreSQL JDBC driver

### Local Setup

1. Clone the repository and check out the application branch:

   ```bash
   git clone --branch v-1.0 https://github.com/nagendraworks/inventory-management.git
   cd inventory-management
   ```

2. Import the existing project into your IDE and configure the servlet container and JDBC driver.
3. Create a PostgreSQL database and restore or create the tables expected by the DAO classes.
4. Use `src/main/java/db.properties.example` as the template for a local `db.properties` file. Configure the database connection values to match your local instance.
5. Configure the project's deployment settings for the servlet container.
6. Start the server and open the application's deployed context path in a browser.

The exact JDK/container versions, database schema, and deployment path should be verified against the source before running. No demo credentials or hosted deployment are provided here.

## Application Workflow

1. A user signs in using their account credentials.
2. The application establishes a session and directs the user to the relevant role-based dashboard.
3. Authorized users manage products, review stock information, and record stock movements.
4. Servlet controllers use the DAO layer to retrieve or update persisted data.
5. The user logs out when finished.

## Configuration Hygiene

Keep database credentials local and exclude real configuration secrets from version control. If any real credentials were previously committed, rotate them and remove them from repository history before sharing the project.

## Project Status

Academic project; the implementation is preserved in the [v-1.0 branch](https://github.com/nagendraworks/inventory-management/tree/v-1.0). Local deployment has not been revalidated.
