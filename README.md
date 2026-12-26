# Transport Management System

A comprehensive PHP and MySQL-based transport management system designed for educational institutions to streamline bus route management, student transport applications, and scheduling.

## Screenshots

### Public Portal
<table>
  <tr>
    <td align="center"><img src="photos/landing-page.png" width="100%" alt="Landing Page" /><br /><sub><b>Landing Page</b></sub></td>
    <td align="center"><img src="photos/login-page.png" width="100%" alt="Login Page" /><br /><sub><b>Login Page</b></sub></td>
    <td align="center"><img src="photos/register-page.png" width="100%" alt="Register Page" /><br /><sub><b>Register Page</b></sub></td>
  </tr>
</table>

### Admin Panel
<table>
  <tr>
    <td align="center"><img src="photos/admin-dashboard.png" width="100%" alt="Admin Dashboard" /><br /><sub><b>Dashboard</b></sub></td>
    <td align="center"><img src="photos/admin-routes.png" width="100%" alt="Route Management" /><br /><sub><b>Routes</b></sub></td>
    <td align="center"><img src="photos/admin-buses.png" width="100%" alt="Bus Fleet" /><br /><sub><b>Buses</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="photos/admin-schedules.png" width="100%" alt="Bus Schedules" /><br /><sub><b>Schedules</b></sub></td>
    <td align="center"><img src="photos/admin-students.png" width="100%" alt="Student List" /><br /><sub><b>Students</b></sub></td>
    <td></td>
  </tr>
</table>

### Student Portal
<table>
  <tr>
    <td align="center"><img src="photos/student-dashboard.png" width="100%" alt="Student Dashboard" /><br /><sub><b>Dashboard</b></sub></td>
    <td align="center"><img src="photos/student-transport.png" width="100%" alt="Apply for Transport" /><br /><sub><b>Transport Application</b></sub></td>
    <td align="center"><img src="photos/student-profile.png" width="100%" alt="Student Profile" /><br /><sub><b>Profile</b></sub></td>
  </tr>
</table>

## Features

- **User Management**: Separate roles for administrators and students
- **Route Management**: Define bus routes with start/end points, distances, and fares
- **Bus Fleet Management**: Track buses, drivers, and capacity information
- **Transport Applications**: Students can apply for transport services
- **Schedule Management**: Organize bus departures and routes
- **Payment Tracking**: Record payments via cash

## Technology Stack

- PHP
- MySQL
- HTML/CSS (Bootstrap)
- JavaScript

## Installation

1. Clone the repository
```bash
git clone https://github.com/dev-mojammel-hosain/Transport-Management-System.git
cd transport-management-php-mysql
```

2. Import the database schema
   - Create a MySQL database named `transport_management`
   - Import `setup.phptransport_management.sql` or run it directly in your browser to set up the database structure

3. Configure the database connection
   - Open `setup.php` and update the database credentials:
```php
$servername = "localhost";
$username = "your_username";
$password = "your_password";
$dbname = "transport_management";
```

4. Start your local server (XAMPP, WAMP, MAMP,Laragon etc.)

5. Access the application through your browser
```
http://localhost/transport-management-php-mysql/
```

## Default Admin Access

- Username: admin
- Password: 123456789
- Email: admin@gmail.com

## Database Structure

The system consists of several key tables:
1. **users** - Store user authentication information
2. **profiles** - Contains extended user information
3. **routes** - Defines transport routes with pricing
4. **buses** - Manages bus fleet information
5. **transport_applications** - Tracks student applications for transport
6. **schedule_buses** - Manages bus scheduling

## Usage

### For Administrators

- Manage users and approve student registrations
- Configure routes and pricing
- Manage bus fleet
- Review and approve transport applications
- Set up bus schedules

### For Students

- Register and complete profile
- Browse available routes
- Apply for transport services
- Make payments
- View approved routes and schedules

## Security Notes

- Default password encryption uses MD5, which is not recommended for production use. Consider upgrading to PHP's `password_hash()` function for better security.
- Validate all user inputs to prevent SQL injection.


## Acknowledgments

- Developed for educational institutions to manage transportation services
- Simplifies the management of bus fleets, routes, and student applications
