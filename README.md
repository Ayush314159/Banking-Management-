# Banking Management System

A backend banking management system built using **Node.js, Express.js, and MongoDB**. The application provides REST APIs for user authentication, bank account management, balance tracking, and secure fund transfers using a ledger-based transaction architecture.

## Features

- **User Authentication:** User registration, login, and logout using JWT-based authentication.
- **Account Management:** Create and manage multiple bank accounts associated with a user.
- **Balance Management:** Calculate account balances dynamically using ledger entries.
- **Fund Transfers:** Transfer funds between accounts with debit and credit ledger entries.
- **Transaction Management:** Track transaction states such as `PENDING` and `COMPLETED`.
- **Idempotency:** Prevent duplicate transaction processing using unique idempotency keys.
- **Database Transactions:** Use MongoDB sessions to maintain consistency during fund transfers.
- **Email Notifications:** Send registration and transaction confirmation emails using Nodemailer.
- **Account Status Management:** Support account statuses such as `ACTIVE`, `FROZEN`, and `CLOSED`.

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Nodemailer | Email notifications |
| dotenv | Environment variable management |
| cookie-parser | Cookie handling |

## Project Structure

```text
Banking-Management/
│
├── src/
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── account.controller.js
│   │   └── transaction.controller.js
│   │
│   ├── middleware/
│   │   └── auth.middleware.js
│   │
│   ├── models/
│   │   ├── user.model.js
│   │   ├── account.model.js
│   │   ├── transaction.model.js
│   │   ├── ledger.model.js
│   │   └── blackList.model.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── account.routes.js
│   │   └── transaction.routes.js
│   │
│   ├── services/
│   │   └── email.service.js
│   │
│   └── app.js
│
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## Getting Started

Follow these instructions to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Ayush314159/Banking-Management-.git
```

### 2. Navigate to the Project Directory

```bash
cd Banking-Management-
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
PORT=3000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

EMAIL_USER=your_email_address
CLIENT_ID=your_google_oauth_client_id
CLIENT_SECRET=your_google_oauth_client_secret
REFRESH_TOKEN=your_google_oauth_refresh_token
```

Replace the placeholder values with your actual credentials.

**Important:** Never commit your `.env` file or expose database credentials, JWT secrets, or OAuth tokens publicly.

### 5. Start the Development Server

```bash
npm run dev
```

Or start the application using:

```bash
npm start
```

The server will run at:

```text
http://localhost:3000
```

You can verify the server using:

```text
GET /
```

Expected response:

```text
Ledger Service is up and running
```

## API Endpoints

### Authentication

Base URL: `/api/auth`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register a new user |
| POST | `/login` | Authenticate an existing user |
| POST | `/logout` | Log out the current user |

### Account Management

Base URL: `/api/accounts`

These endpoints require authentication.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/` | Create a new bank account |
| GET | `/` | Retrieve all accounts belonging to the logged-in user |
| GET | `/balance/:accountId` | Retrieve the balance of a specific account |

### Transactions

Base URL: `/api/transactions`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/` | Transfer funds between accounts |
| POST | `/system/initial-funds` | Create an initial funds transaction |

The initial funds endpoint requires system-user authorization.

## Transaction Architecture

The application follows a ledger-based approach to maintain account balances.

Instead of directly modifying an account's balance, every transaction generates corresponding ledger entries.

### Fund Transfer Workflow

A typical fund transfer follows these steps:

1. Validate transaction details.
2. Check the idempotency key to prevent duplicate processing.
3. Verify that both accounts exist.
4. Check that both accounts are active.
5. Calculate the sender's available balance using ledger entries.
6. Verify sufficient funds.
7. Create a transaction with `PENDING` status.
8. Generate a `DEBIT` entry for the sender.
9. Generate a `CREDIT` entry for the receiver.
10. Mark the transaction as `COMPLETED` and commit the database transaction.
11. Send an email notification.

### Ledger-Based Balance Calculation

The account balance is calculated using the difference between total credit and total debit entries.

```text
Account Balance = Total Credits - Total Debits
```

This approach maintains a transaction history and avoids directly modifying account balances.

## Learning Outcomes

This project provides practical exposure to:

- Designing RESTful APIs using Express.js.
- Implementing JWT-based authentication.
- Working with MongoDB and Mongoose.
- Structuring backend applications using MVC principles.
- Implementing ledger-based financial transaction logic.
- Understanding database transactions and consistency.
- Handling duplicate requests using idempotency keys.
- Integrating third-party email services.

## Future Improvements

- Implement transaction history and statement generation.
- Add pagination and filtering for transaction records.
- Introduce rate limiting and stronger request validation.
- Improve transaction failure handling and automatic rollback.
- Add automated unit and integration tests.
- Implement account freezing and closing APIs.
- Add API documentation using Swagger.

## Disclaimer

This project is developed for educational purposes. It is not intended for handling real-world banking operations or actual financial transactions.

## Author

**Ayush Pandey**

- GitHub: [@Ayush314159](https://github.com/Ayush314159)
- Project Repository: [Banking Management System](https://github.com/Ayush314159/Banking-Management-)
