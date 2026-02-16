# Hospital/Healthcare Management System (HDCH)

A comprehensive Java-based desktop application for managing hospital operations, built with Java Swing for the GUI. This system provides role-based access control and streamlines various hospital management tasks.

## 👤 Author
**Hina Amin**

## 📋 Features

### User Roles & Capabilities

#### 🔐 Login System
- Secure authentication for different user types
- Role-based access control

#### 👨‍💼 Admin Panel
- Add and manage customers/patients
- Add and manage equipment
- View customer records
- View equipment inventory
- Comprehensive system oversight

#### 👨‍⚕️ Doctor Panel
- View assigned tasks
- Manage appointments
- Access patient booking information

#### 📊 Manager Panel
- Allocate appointments to doctors
- Cancel appointments when necessary
- View booking records
- Oversee operational workflows

#### 👤 Customer/Patient Panel
- Create new bookings/appointments
- View personal booking history
- Manage appointment schedules

## 🛠️ Technologies Used

- **Language:** Java
- **GUI Framework:** Java Swing
- **IDE:** NetBeans IDE
- **Build Tool:** Apache Ant (build.xml)
- **Database:** (Add your database details if applicable)

## 📁 Project Structure

```
HDCH/
├── src/hdch/           # Source files
│   ├── HDCH.java       # Main application entry point
│   ├── login.java      # Login form handler
│   ├── AdminPanel.java
│   ├── DoctorPanel.java
│   ├── ManagerPanel.java
│   ├── CustomerPanel.java
│   ├── AddBooking.java
│   ├── AddCustomer.java
│   ├── AddEquipment.java
│   ├── AllocateAppointment.java
│   ├── CancelAppointment.java
│   ├── ViewBooking.java
│   ├── ViewCustomer.java
│   ├── ViewEquipment.java
│   ├── ViewTask.java
│   └── *.form files    # GUI form designs
├── build.xml           # Ant build configuration
└── manifest.mf         # Manifest file
```

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK) 8 or higher
- NetBeans IDE (recommended) or any Java IDE
- Apache Ant (for building)

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/HDCH.git
   cd HDCH
   ```

2. **Open in NetBeans**
   - Open NetBeans IDE
   - File → Open Project
   - Navigate to the HDCH folder and select it

3. **Build the Project**
   ```bash
   ant build
   ```
   Or use NetBeans: Right-click project → Build

4. **Run the Application**
   ```bash
   ant run
   ```
   Or use NetBeans: Right-click project → Run

## 💻 Usage

1. Launch the application to see the login screen
2. Enter credentials based on your role (Admin/Doctor/Manager/Customer)
3. Access role-specific features from the respective panel
4. Navigate through different modules using the GUI interface

## 🔧 Configuration

(Add database configuration details if applicable)

## 📸 Screenshots

(Consider adding screenshots of your application here)

## 🤝 Contributing

This is an academic/portfolio project. Suggestions and feedback are welcome!

## 📄 License

This project is open source and available for educational purposes.

## 📞 Contact

**Hina Amin**
- GitHub: [@hinaamin375](https://github.com/hinaamin375)
- (Add other contact details if desired)

## 🙏 Acknowledgments

- Built as part of healthcare management system project
- Designed to demonstrate Java Swing GUI development and OOP principles

---

⭐ If you find this project useful, please consider giving it a star!
