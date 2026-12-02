# 🏦 SL-Bank – Modern Banking Application

A full-stack banking management application designed to provide users with a secure and convenient digital banking experience. The application supports account management, fund transfers, transaction tracking, card services, and currency conversion through a modern web interface.

## ✨ Key Features

### 🔐 User Authentication
- Secure JWT-based authentication
- User registration and login
- Role-based access control

### 💳 Account Management
- Create and manage multiple bank accounts
- View account balances
- Track transaction history
- Transfer funds between accounts

### 💰 Card Management
- Virtual and physical card management
- Card activation and deactivation
- Transaction limit management

### 🌍 Currency Exchange
- Real-time currency exchange rates
- Currency conversion functionality

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite, React Router |
| Styling | Tailwind CSS |
| API Integration | Axios |
| Backend | Java, Spring Boot 3.x |
| Security | Spring Security, JWT |
| Database | PostgreSQL |
| ORM | Spring Data JPA |
| Build Tool | Maven |
| Testing Tools | Postman, Insomnia |
| Code Quality | ESLint, Prettier |
| Version Control | Git, GitHub |

## 📁 Project Structure

```text
SL-Bank/
│
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── mvnw
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── README.md
```

## ⚙️ Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

Make sure you have installed:

- Node.js (v16 or higher)
- Java JDK 17 or higher
- PostgreSQL (v12 or higher)
- Maven (v3.8 or higher)

### 1. Clone the Repository

```bash
git clone https://github.com/Jagruti1115/SL-Bank.git
cd SL-Bank
```

### 2. Backend Setup

**Step 1: Configure PostgreSQL**

Create a database:

```sql
CREATE DATABASE slbank;
```

**Step 2: Configure Database Connection**

Update the database credentials and connection URL in:

```text
backend/src/main/resources/application.properties
```

**Step 3: Run the Backend**

```bash
cd backend
./mvnw spring-boot:run
```

On Windows PowerShell, use:

```powershell
.\mvnw.cmd spring-boot:run
```

Backend URL:

`http://localhost:8080`

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend URL:

`http://localhost:5173`

## 🧪 Testing

### Backend Testing

```bash
cd backend
./mvnw test
```

### Frontend Testing

```bash
cd frontend
npm test
```

*Run the frontend test command only if the corresponding test script is configured in package.json.*

## 📚 API Documentation

If Swagger/OpenAPI is configured, API documentation can be accessed at:

`http://localhost:8080/swagger-ui.html`

## 🔒 Security Considerations

- Keep database credentials outside public source code.
- Never commit passwords, API keys, or JWT secrets.
- Use environment variables for sensitive configuration.
- Follow secure authentication and authorization practices.

## 🤝 Contributing

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Submit a Pull Request.

## 📄 License

Refer to the repository's [LICENSE](LICENSE) file for licensing information.

## 🙏 Acknowledgements

This project is based on the original SL-Bank repository by [Amhar-code](https://github.com/Amhar-code/SL-Bank).

Thanks to the original author and contributors for making this project available.

---

**Developed and maintained by [Jagruti Patil](https://github.com/Jagruti1115)**

