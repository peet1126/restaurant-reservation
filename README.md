# Restaurant Reservation API

A REST API for managing restaurant reservations, built to practice and refresh core backend concepts — Express, TypeScript, and SQLite — following a whiteboard exercise from a technical interview.

## The Original Problem

The challenge was to design a restaurant reservation system from the guest perspective. A user selects a restaurant, picks a date, time, and party size, and the system either confirms or rejects the booking. No cancellations, no alternative time suggestions, no table-specific seating — just a clean availability check with clear business rules.

## What I Built

A fully working implementation of that whiteboard design, built from scratch as a learning exercise.

## Tech Stack

- **TypeScript**
- **Node.js** with **Express** for routing
- **SQLite** via `better-sqlite3`

## Project Structure

```
src/
├── db/
│   ├── client.ts      — SQLite connection
│   ├── schema.ts      — table definitions, run on startup
│   └── seed.ts        — sample restaurant data
├── entities/
│   └── types.ts       — TypeScript interfaces
├── services/
│   └── reservation.service.ts  — availability logic and booking
├── routes/
│   ├── restaurants.ts
│   └── reservations.ts
└── index.ts           — entry point
```

## Getting Started

```bash
npm install
npm run dev
```

Server runs at `http://localhost:3000`

## API

### Restaurants

```
GET /restaurants          — list all restaurants
GET /restaurants/:id      — get a single restaurant
```

### Reservations

```
POST /reservations            — attempt to book a table
GET  /reservations?phone=     — look up reservations by phone number
```

#### POST /reservations

Request body:

```json
{
  "restaurantId": 1,
  "name": "Pete McDonald",
  "phone": "5125550000",
  "date": "2026-06-01",
  "time": "18:37",
  "partySize": 2
}
```

Response — confirmed (201):

```json
{
  "id": 1,
  "restaurantId": 1,
  "name": "Pete McDonald",
  "phone": "5125550000",
  "date": "2026-06-01",
  "timeSlot": "18:30",
  "partySize": 2,
  "status": "confirmed",
  "createdAt": "2026-05-30 19:18:32"
}
```

Response — rejected (409):

```json
{
  "error": "No tables available at that time"
}
```

## Business Rules

- Requested times are snapped to the nearest 30-minute slot before saving
- Each reservation lasts 90 minutes — overlapping reservations are counted against total table capacity
- Party size cannot exceed the restaurant's maximum
- Reservation must fall within the restaurant's operating hours
- Maximum one reservation per phone number per day

## Key Design Decisions

- **Availability check** — rather than tracking individual tables, the system counts how many confirmed reservations overlap the requested time window and compares that against total table count
- **Time snapping** — normalizing times to 30-minute slots before writing to the database keeps overlap calculations clean and consistent
- **Synchronous database calls** — `better-sqlite3` is synchronous by design, which simplifies the code significantly at this scale
- **Row mappers** — explicit functions convert snake_case database rows to camelCase API responses, keeping the database schema and API contract independent of each other
# restaurant-reservation
