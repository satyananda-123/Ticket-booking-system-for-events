<div align="center">

# 🎟️ Events — Full-Stack Event Ticket Booking System

**Discover live events, sign in securely with JWT authentication, pick your seats, and manage your bookings in a sleek glassmorphic interface.**

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.4-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/Frontend-HTML_%7C_CSS_%7C_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

[Features](#-key-features) • [Architecture](#%EF%B8%8F-architecture) • [API Reference](#-api-reference) • [Getting Started](#-getting-started) • [Project Structure](#-project-structure)

</div>

---

## 📖 Overview

**Events** is a full-stack web application for browsing upcoming entertainment events and booking tickets online. It pairs a **Spring Boot 3.2.4** REST API secured with **Spring Security + stateless JWT authentication** and **MySQL** persistence with a dark, glassmorphic single-page frontend built using vanilla **HTML, CSS, and JavaScript**.

---

## ✨ Key Features

- 🔐 **Secure User Authentication** — Register and log in with BCrypt-hashed passwords and stateless **HS256 JWT** tokens (10-hour expiry).
- 🎭 **Curated Events Catalog** — Responsive grid showcasing upcoming concerts, dance battles, stand-up comedy shows, acoustic nights, and classical ballet performances with imagery and pricing.
- 🎫 **Interactive Booking Flow** — Select between **1 and 10 tickets** per order with live total calculation inside a modal dialog.
- 💳 **Simulated Checkout Modal** — Supports choosing between **Credit/Debit Card** and **UPI** payment methods with dynamic form toggling before confirming bookings.
- 📋 **My Bookings History** — Authenticated users can view all their saved bookings (Booking ID, event title, date, ticket count, and payment method).
- 🌌 **Modern Glassmorphic UI** — Animated gradient background orbs, sticky translucent navbar, Outfit typography, and responsive CSS Grid layout.

### Featured Events Catalog

| Event | Category | Date | Price (₹) |
| :--- | :---: | :---: | :---: |
| Summer Music Festival (Song) | Concert | 2026-10-15 | ₹1,500 |
| Urban Dance Battle | Dance | 2026-11-20 | ₹800 |
| Weekend Standup Comedy | Comedy | 2026-09-10 | ₹450 |
| Acoustic Song Night | Music | 2026-12-05 | ₹600 |
| Classical Ballet Performance | Dance | 2026-11-28 | ₹1,200 |
| Late Night Comedy Club | Comedy | 2026-10-02 | ₹350 |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    UI["Frontend UI\n(index.html / main.js / style.css)"] -->|REST + Bearer JWT| Filter["JwtFilter\n(OncePerRequestFilter)"]
    Filter --> Security["Spring Security\n(Stateless Session)"]
    Security --> AuthCtrl["AuthController\n(/api/auth)"]
    Security --> BookCtrl["BookingController\n(/api/bookings)"]
    AuthCtrl --> UserRepo["UserRepository (JPA)"]
    BookCtrl --> BookRepo["BookingRepository (JPA)"]
    UserRepo --> DB[("MySQL\nticket_booking")]
    BookRepo --> DB
```

---

## 📡 API Reference

Base URL: `http://localhost:8081/api`

### Authentication (`/api/auth`)

| Method | Endpoint | Auth | Description |
| :---: | :--- | :---: | :--- |
| `POST` | `/auth/register` | Public | Register a new user (`username`, `password`, `email`, `fullName`) |
| `POST` | `/auth/login` | Public | Authenticate user and receive a Bearer JWT `token` |

### Bookings (`/api/bookings`)

| Method | Endpoint | Auth | Description |
| :---: | :--- | :---: | :--- |
| `POST` | `/bookings` | Bearer JWT | Create and persist a new ticket booking for the logged-in user |
| `GET` | `/bookings/my` | Bearer JWT | Fetch all bookings belonging to the authenticated user |

#### Example Booking Request

```json
POST /api/bookings
Authorization: Bearer <your-jwt-token>
Content-Type: application/json

{
  "eventType": "Summer Music Festival (Song)",
  "bookingDate": "2026-10-15",
  "ticketCount": 2,
  "paymentMethod": "UPI"
}
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 3.2.4, Spring Web |
| **Security** | Spring Security, BCrypt Password Encoder, JJWT (`io.jsonwebtoken` 0.11.5) |
| **Database** | MySQL 8 (`mysql-connector-j` 8.0.33), Spring Data JPA / Hibernate |
| **Frontend** | HTML5, CSS3 (Glassmorphism, CSS Grid, Animations), Vanilla JavaScript |
| **Build Tool** | Apache Maven |

---

## 🚀 Getting Started

### Prerequisites

- **Java 17** or higher
- **Maven 3.8+**
- **MySQL 8.0+** running locally on port `3306`

### 1. Clone the repository

```bash
git clone https://github.com/satyananda-123/Ticket-booking-system-for-events.git
cd Ticket-booking-system-for-events
```

### 2. Configure the database

The app automatically creates the `ticket_booking` database on startup. Check `src/main/resources/application.properties` and update credentials if needed:

```properties
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3306/ticket_booking?createDatabaseIfNotExist=true
spring.datasource.driverClassName=com.mysql.cj.jdbc.Driver
spring.datasource.username=root
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
spring.jpa.hibernate.ddl-auto=update
```

### 3. Run the application

```bash
mvn spring-boot:run
```

### 4. Open in your browser

Navigate to:

```
http://localhost:8081
```

> **Note:** `JwtUtil` generates a fresh secret key in memory each time the server starts, so existing JWT tokens in browser `localStorage` will require logging in again after a server restart.

---

## 📁 Project Structure

```text
Ticket-booking-system-for-events/
├── pom.xml
└── src/main/
    ├── java/com/ticketbooking/
    │   ├── TicketBookingApplication.java       # Spring Boot entry point
    │   ├── controller/
    │   │   ├── AuthController.java             # Login & registration endpoints
    │   │   └── BookingController.java          # Booking creation & history endpoints
    │   ├── model/
    │   │   ├── User.java                       # JPA entity (users table)
    │   │   └── Booking.java                    # JPA entity (bookings table)
    │   ├── repository/
    │   │   ├── UserRepository.java             # User lookup by username
    │   │   └── BookingRepository.java          # Booking lookup by username
    │   └── security/
    │       ├── SecurityConfig.java             # Stateless security filter chain
    │       ├── JwtFilter.java                  # Bearer token request filter
    │       ├── JwtUtil.java                    # HS256 token generation & validation
    │       └── CustomUserDetailsService.java   # Spring Security user loader
    └── resources/
        ├── application.properties              # Server & MySQL configuration
        └── static/
            ├── index.html                      # Main UI & modals
            ├── css/style.css                   # Dark glassmorphic styling
            ├── js/main.js                      # Auth, booking & payment logic
            └── images/                         # Event cover images
```

---

## 💡 Ideas for Future Enhancement

- Load events dynamically from a MySQL `events` table with admin CRUD endpoints.
- Move the JWT signing secret into an environment variable (`application.properties`) so sessions survive restarts.
- Track available seat inventory per event and support booking cancellation.
- Integrate a real payment gateway sandbox and downloadable PDF/QR ticket confirmation.

---

## 👨‍💻 Author

**Satyananda Sahoo** — [@satyananda-123](https://github.com/satyananda-123)

<div align="center">

⭐ *If you found this project helpful, consider giving it a star!*

</div>
