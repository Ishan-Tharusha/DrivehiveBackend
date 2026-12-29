# DriveHive Backend

The Express and MongoDB backend for DriveHive, a vehicle and driver management application. The API is organized into route and controller modules for users, vehicles, drivers, employees, packages, payments, feedback, attendance, and related operations.

## Tech Stack
- Node.js
- Express
- MongoDB and Mongoose
- JWT authentication
- bcryptjs
- Multer for file uploads
- Nodemailer
- cookie-parser and CORS

## Main API Areas
The server mounts route groups for:
- Users
- Vehicles
- Employees
- Drivers
- Packages and customized packages
- Payments
- Feedback
- Salaries

## Getting Started

**Prerequisites:** Node.js, npm, and a MongoDB database.

```bash
git clone https://github.com/Ishan-Tharusha/DrivehiveBackend.git
cd DrivehiveBackend
npm install
```

Create a `.env` file in the project root:

```env
PORT=3000
CONNECT_STR=your_mongodb_connection_string
BASE_URL=http://localhost:5173
```

Set the values to match your local database and frontend origin. Do not commit the real values.

Start the server:

```bash
npm start
```

The server uses the configured `PORT`, defaulting to `3000`.

## Repository Structure
- `controller/` — request handlers and error handling.
- `middleware/` — middleware functions.
- `model/` — Mongoose models.
- `router/` — API route definitions.
- `utils/` — shared utilities.
- `uploads/` — uploaded files served by the API.

## Development Note
The package currently defines a placeholder test script; automated backend tests are not configured through that script yet.