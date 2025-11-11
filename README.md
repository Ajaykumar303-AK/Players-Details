# Players Details Management System

## 📋 Project Overview
A Java Swing-based desktop application for managing player information with full CRUD (Create, Read, Update, Delete) operations. The system provides an intuitive GUI to manage player records stored in a MySQL database.

## ✨ Features
- **Add Players**: Insert new player records with name, role, team, and country information
- **Update Players**: Modify existing player details
- **Delete Players**: Remove player records with confirmation dialog
- **View Records**: Display all players in an organized table format
- **Interactive Table**: Click on table rows to populate form fields for editing
- **Database Integration**: Persistent data storage using MySQL

## 🛠️ Technologies Used
- **Java**: Core programming language
- **Java Swing**: GUI framework
- **MySQL**: Database management system
- **JDBC**: Database connectivity
- **NetBeans IDE**: Development environment

## 📁 Project Structure
```
Players-Details/
├── Players details/
│   ├── build/              # Compiled classes
│   ├── dist/               # Distributable JAR files
│   ├── nbproject/          # NetBeans project files
│   ├── src/
│   │   ├── design/
│   │   │   ├── Players.java     # Main application class
│   │   │   └── Players.form     # GUI form file
│   │   └── icons/          # Application icons
│   ├── build.xml           # Build configuration
│   └── manifest.mf         # Manifest file
└── README.md
```

## 🗄️ Database Schema

**Database Name**: `players`

**Table Name**: `players_details`

| Column  | Type         | Description           |
|---------|--------------|----------------------|
| id      | INT (PK)     | Auto-increment ID    |
| name    | VARCHAR      | Player name          |
| role    | VARCHAR      | Player role          |
| team    | VARCHAR      | Team name            |
| country | VARCHAR      | Country name         |

## ⚙️ Setup Instructions

### Prerequisites
- Java JDK 8 or higher
- MySQL Server
- NetBeans IDE (recommended) or any Java IDE
- MySQL JDBC Driver (mysql-connector-java)

### Database Setup
1. Create a MySQL database:
```sql
CREATE DATABASE players;
```

2. Create the players_details table:
```sql
USE players;

CREATE TABLE players_details (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    role VARCHAR(50),
    team VARCHAR(100),
    country VARCHAR(50)
);
```

3. Create a MySQL user (or update connection details in the code):
```sql
CREATE USER 'jp'@'localhost' IDENTIFIED BY 'Jp@123';
GRANT ALL PRIVILEGES ON players.* TO 'jp'@'localhost';
FLUSH PRIVILEGES;
```

### Application Setup
1. Clone the repository:
```bash
git clone https://github.com/Ajaykumar303-AK/Players-Details.git
```

2. Open the project in NetBeans or your preferred IDE

3. Add MySQL JDBC driver to the project libraries

4. Update database connection details in `Players.java` if necessary:
```java
con = DriverManager.getConnection("jdbc:mysql://localhost/players","jp","Jp@123");
```

5. Build and run the project

## 🚀 Usage

1. **Adding a Player**:
   - Fill in the Name, Role, Team, and Country fields
   - Click the "Add" button
   - A success message will appear

2. **Updating a Player**:
   - Click on a row in the table to populate the form fields
   - Modify the desired fields
   - Click the "Update" button
   - Confirm the changes

3. **Deleting a Player**:
   - Click on a row in the table to select it
   - Click the "Delete" button
   - Confirm the deletion in the dialog box

4. **Viewing Players**:
   - All player records are displayed in the table automatically
   - The table updates after each operation

## 📸 Application Interface

The application features:
- **Left Panel**: Player Registration form with input fields and action buttons
- **Right Panel**: Players Records table displaying all entries
- **Color Scheme**: Purple and blue themed interface

## 👨‍💻 Author
**PRAVEEN** (Ajaykumar303-AK)

## 📝 License
This project is open source and available for educational purposes.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

## 📞 Support
For any queries or issues, please create an issue in the GitHub repository.

---
**Note**: Make sure to update the database credentials in the source code before running the application.
