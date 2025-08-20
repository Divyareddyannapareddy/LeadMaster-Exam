# LeadMasters Exam - Backend (Express + MongoDB)

## Setup
1. `cd backend`
2. `npm install`
3. Copy `.env.example` to `.env` and set:
   - `MONGO_URI=mongodb://localhost:27017/leadmasters_exam`
   - `JWT_SECRET=<your strong secret>`
   - `PORT=4000`
4. Run MongoDB locally or point to Atlas.
5. Seed sample questions:
   ```bash
   npm run seed
   ```
6. Start the server (dev):
   ```bash
   npm run dev
   ```

## API Base
`http://localhost:4000`

## Endpoints
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET  /api/exam/questions?count=10` (JWT required)
- `POST /api/exam/submit` (JWT required)
- `GET  /api/results/me` (JWT required)
- `GET  /api/results/:id` (JWT required)

## Postman
Import `LeadMasters-Exam.postman_collection.json` from the repo root.
