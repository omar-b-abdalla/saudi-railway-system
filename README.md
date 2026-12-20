# Saudi Railway System

ICS 321 (Database Systems) course project, KFUPM, fall 2024 (term 241). A team project by three students.

A train booking system for a Saudi rail network, built on a PostgreSQL schema the team designed from an EER diagram. Passengers search trips, pick seats, pay and print a ticket; staff book on behalf of passengers, manage waitlists and assign crews; managers read reports.

## Features

- **Passengers:** register and sign in, search trips between stations, choose a seat on a seat map (economy or business), add dependents to a booking, pay, print the ticket, and change or cancel a reservation. Confirmation and ticket emails are sent on booking.
- **Staff:** search for a passenger, book through a step-by-step staff flow, see and update every reservation, promote passengers from the waiting list, and assign staff to trains.
- **Reports:** trains running today, the stations of each train, a passenger's reservations, waitlisted loyalty passengers per class, average load factor per train, and dependents travelling on a date.
- **Security:** passwords hashed with bcrypt, JWT sessions, role-restricted routes for staff and admins, and Helmet headers.

## Stack

| Part | Tools |
|---|---|
| Database | PostgreSQL: 12 tables (City, Station, Track, Train, Trip, Person, Passenger, Staff, Booking, Dependent, WaitingList, Payment) |
| Backend | Node.js, Express, `pg`, bcrypt, JSON Web Tokens, Nodemailer |
| Frontend | React 18, React Router, React Query, Tailwind CSS |

The schema is in [`database/schema.sql`](database/schema.sql), sample data in [`database/seed_data.sql`](database/seed_data.sql), and the EER diagram in [`docs/`](docs/).

## Running it

1. Create a PostgreSQL database and load the schema and seed data:
   ```bash
   createdb railway
   psql railway -f database/schema.sql
   psql railway -f database/seed_data.sql
   ```
2. Start the backend. Create `backend/.env` with:
   ```
   DATABASE_URL=postgres://USER:PASSWORD@localhost:5432/railway
   PORT=3001
   JWT_SECRET=any-long-random-string
   EMAIL_HOST=smtp.gmail.com
   EMAIL_USER=your-address@gmail.com
   APP_PASSWORD=an-app-password-for-that-address
   ```
   then:
   ```bash
   cd backend && npm install && npm start
   ```
   The API is served under `/api/v1/` (auth, booking, passenger, trip, reports, payments, admin).
3. Start the frontend. Set the backend address in `frontend/railway/src/utils/api.js` (for example `http://localhost:3001/api`), then:
   ```bash
   cd frontend/railway && npm install && npm start
   ```
