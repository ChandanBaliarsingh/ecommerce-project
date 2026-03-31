# Full Stack E-commerce Project

## Tech
- Backend: Node/Express/MongoDB (port 4000)
- Frontend: React (port 3000)
- Admin: ?/admin

## Quick Run (PowerShell)

### Backend
```
cd backend
npm install
npm start
```
- Edit `.env` for custom Mongo (copy from `.env.example`)

### Frontend
```
cd frontend
npm install
npm start
```

## Database
- Atlas `e-commerce`.
- Check: cloud.mongodb.com > Cluster0 > Collections.

## API Test
- GET http://localhost:4000/allproducts

## Setup Mongo (first time)
1. Atlas signup: mongodb.com/cloud/atlas
2. Create cluster M0 free.
3. DB user/password.
4. Network: Add 0.0.0.0/0.
5. Copy connect string to `.env` MONGO_URI.

Frontend opens browser automatically.

Enjoy! 🚀

