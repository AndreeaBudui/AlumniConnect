
# 🎓 AlumniConnect

### Full-Stack Alumni Networking Platform

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## 📖 About the Project

AlumniConnect is a full-stack web application designed to strengthen the connection between university graduates and their academic community.

The project was developed as part of my Bachelor's Thesis in Business Informatics at Alexandru Ioan Cuza University of Iași, Faculty of Economics and Business Administration (FEAA).

The platform supports professional networking, career development, community engagement, and academic initiatives.

## ✨ Key Features

- **Authentication** — User registration, login, session management, and password hashing.
- **Alumni Community** — Professional networking and personalized user profiles.
- **Discussion Forum** — Community questions, answers, and comments.
- **Career Opportunities** — Job listings and career-related statistics.
- **Analytics Dashboard** — Interactive charts displaying career trends and top employers.
- **Events** — Alumni reunions, conferences, and workshops.
- **Donations** — A dedicated form for supporting academic initiatives.

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | PHP |
| Database | PostgreSQL |
| Data Visualization | Chart.js |
| Development Environment | XAMPP, Apache |
| Database Management | pgAdmin 4 |
| Version Control | Git, GitHub |
| IDE | Visual Studio Code |
| UI Icons | Font Awesome |

## 🏗️ Application Architecture

```mermaid
flowchart TD
    A[User] --> B[Frontend]
    B --> C[PHP Backend]
    C --> D[(PostgreSQL Database)]
    D --> C
    C --> B
    B --> E[Chart.js Dashboard]
```

## ⚙️ Getting Started

### Prerequisites

- PHP
- PostgreSQL
- XAMPP or another compatible local web server
- pgAdmin 4 or DBeaver

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/AndreeaBudui/AlumniConnect.git
   ```

2. Create a PostgreSQL database and import `database/LicentaMea.sql`.

3. Configure the database connection in `config/bazaDeDate.php` using your local credentials.

4. Move the project into the `htdocs` directory of XAMPP.

5. Start Apache and the PostgreSQL service.

6. Open the application in your browser:

   ```text
   http://localhost/AlumniConnect/public/
   ```

## Project Structure

```text
AlumniConnect/
├── public/       Web pages, PHP endpoints and browser assets
│   └── assets/images/
├── config/       Database connection configuration
├── database/     PostgreSQL schema
└── README.md
```

For deployment, configure the web server document root to `public/`.

## 🧪 Software Quality

The application was evaluated using quality characteristics from the ISO/IEC 25010 standard:

- Functional suitability
- Performance efficiency
- Usability

## 📚 Academic Context

| | |
|---|---|
| Project Type | Bachelor's Thesis |
| University | Alexandru Ioan Cuza University of Iași |
| Faculty | Economics and Business Administration |
| Specialization | Business Informatics |
| Year | 2025 |

## 👩‍💻 Author

**Andreea-Alexandra Budui**

Master's Student in Business Information Systems

[![GitHub](https://img.shields.io/badge/GitHub-AndreeaBudui-181717?style=for-the-badge&logo=github)](https://github.com/AndreeaBudui)

---

Developed as an academic project with a focus on software development, database management, and business information systems.
