# Safari-Yuk

SafariYuk is a web application for booking tickets to Taman Safari. Visitors can browse tour packages, book tickets for a specific visit date, and receive an **e-ticket with a QR code**. Admins can manage the available ticket packages.

![Database Schema](schema.drawio.png)

## Features

**Visitors (customer)**
- Register and log in (passwords hashed with bcrypt)
- Browse tour packages along with their categories
- Search packages by name and sort A–Z / Z–A
- Book a ticket by choosing a visit date (past dates are not allowed)
- Automatically receive a unique booking code and an e-ticket with a QR code
- View your own bookings and their status (Active / Past)
- Cancel a booking

**Admin**
- View all ticket packages
- Edit a package's name, description, and categories
- Delete ticket packages

## Tech Stack

| Part           | Used                              |
| -------------- | --------------------------------- |
| Server         | Node.js, Express                  |
| Views          | EJS                               |
| Database       | PostgreSQL                        |
| ORM            | Sequelize, Sequelize CLI          |
| Authentication | express-session, bcryptjs         |
| E-ticket       | qrcode                            |

## Database Structure

| Table              | Description                                                 |
| ------------------ | ----------------------------------------------------------- |
| `Users`            | Login accounts (email, password, role `admin`/`customer`)   |
| `Profiles`         | User personal details (full name, phone number), one-to-one |
| `Tickets`          | Tour packages (name, description)                           |
| `Categories`       | Package categories                                          |
| `TicketCategories` | Many-to-many junction table between Ticket ↔ Category       |
| `Bookings`         | Ticket bookings (visit date, unique booking code)           |

## Getting Started

### 1. Prerequisites
- Node.js
- A running PostgreSQL instance

### 2. Install dependencies
```bash
npm install
```

### 3. Configure the database connection
Set the username, password, and database name in [config/config.json](config/config.json) to match your local PostgreSQL setup.

### 4. Create the database, run migrations, and seed initial data
```bash
npx sequelize-cli db:create
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all
```

### 5. Run the app
```bash
npm start      # normal mode
npm run dev    # development mode (auto-restart with nodemon)
```

Open in your browser: http://localhost:3000

## Demo Accounts

The following accounts are created by the seeder (from [data/users.json](data/users.json)):

| Role     | Email                 | Password     |
| -------- | --------------------- | ------------ |
| Admin    | admin@safariyuk.com   | admin12345   |
| Admin    | mike@mail.com         | mike12345    |
| Customer | budi@mail.com         | budi12345    |

## Routes

| Method | Route                       | Access    | Description                   |
| ------ | --------------------------- | --------- | ----------------------------- |
| GET    | `/`                         | Public    | Landing page                  |
| GET    | `/register`                 | Public    | Registration form             |
| POST   | `/register`                 | Public    | Handle registration           |
| GET    | `/login`                    | Public    | Login form                    |
| POST   | `/login`                    | Public    | Handle login                  |
| GET    | `/logout`                   | Logged in | Log out                       |
| GET    | `/tickets`                  | Logged in | Package list (search & sort)  |
| GET    | `/tickets/:id/book`         | Logged in | Booking form                  |
| POST   | `/tickets/:id/book`         | Logged in | Handle booking                |
| GET    | `/bookings`                 | Logged in | My bookings                   |
| GET    | `/bookings/:id`             | Logged in | E-ticket + QR code            |
| POST   | `/bookings/:id/cancel`      | Logged in | Cancel a booking              |
| GET    | `/admin/tickets`            | Admin     | Manage ticket packages        |
| GET    | `/admin/tickets/:id/edit`   | Admin     | Edit package form             |
| POST   | `/admin/tickets/:id/edit`   | Admin     | Save package changes          |
| POST   | `/admin/tickets/:id/delete` | Admin     | Delete a package              |

## Folder Structure

```
SafariYuk/
├── app.js            # Application entry point
├── config/           # Database configuration
├── controllers/      # Feature logic (User, Ticket, Booking)
├── data/             # JSON data for seeders
├── helpers/          # Utility functions (bcrypt, date formatting, booking code)
├── migrations/       # Sequelize migrations
├── models/           # Sequelize models
├── public/css/       # CSS files
├── routes/           # Route definitions
├── seeders/          # Sequelize seeders
└── views/            # EJS templates
```
