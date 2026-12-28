# Experiment 12: Student Management System Using MERN, Docker and Render (Value Added)

## Aim

Build a Student Management System using React (Vite), Express, and MongoDB, containerize the backend with Docker, and deploy on Render.

## Steps to Run Locally

Backend:

```bash
cd Experiment-12-MERN-Student-System/backend
npm install
cp .env.example .env
npm start
```

Frontend:

```bash
cd Experiment-12-MERN-Student-System/frontend
npm install
cp .env.example .env
npm run dev
```

## Deployment & Build Configuration

- **Live Deployment (Render):** Pending — deploy your own services on Render and add the Frontend and Backend URLs here.
  - **Frontend (Static Site):** Build command `npm install && npm run build`, Publish directory `dist`, environment variable `VITE_API_BASE_URL` (set to your deployed backend URL).
  - **Backend (Docker Web Service):** Environment variables `MONGODB_URI` (MongoDB Atlas connection string) and `CLIENT_ORIGIN` (set to your deployed frontend URL).
  - **Endpoints:** Health check at `/health` and Students API at `/api/students` (visiting `/` directly returns Express's default `Cannot GET /`).
- **Docker Build (Backend):** Run `docker build -t sms-backend .` inside `backend/`.
- **Production Build (Frontend):** Run `npm run build` inside `frontend/`.
- **Local Database:** Configure `.env` to point to local MongoDB (`mongodb://127.0.0.1:27017/studentDB`) to test adding, viewing, and deleting student records locally.
- **Output Evidence:** Screenshot saved in `output/Experiment-12.png`.
