# Authentication System (Assignment)

A simple Node.js + Express authentication system with:
- Password hashing using **bcrypt**
- JWT-based authentication
- In-memory user storage

---

## 🚀 Run Instructions

1. Install dependencies:
   ```bash
   npm install
   ```

2. Set a secret (recommended):
   ```bash
   export JWT_SECRET="my_secret_key"   # Linux/Mac
   $env:JWT_SECRET="my_secret_key"     # Windows PowerShell
   ```

3. Start the server:
   ```bash
   node server.js
   ```
   or
   ```bash
   npm run dev
   ```

---

## 📸 API Testing Screenshots

### 1. Register
![Register](C:\Users\HP\OneDrive\Pictures\Saved Pictures/register.png)

### 2. Login
![Login](C:\Users\HP\OneDrive\Pictures\Saved Pictures/login.png)

### 3. Profile
![Profile](C:\Users\HP\OneDrive\Pictures\Saved Pictures/profile.png)

---
## 🔑 Endpoints

### Register
`POST /register`  
Body: `{ "username": "alice", "password": "password123" }`

### Login
`POST /login`  
Body: `{ "username": "alice", "password": "password123" }`  
Returns: `{ "message": "Login Successful", "token": "<JWT_TOKEN>" }`

### Profile (Protected)
`GET /profile`  
Header: `Authorization: Bearer <JWT_TOKEN>`  
Returns: `{ "message": "Welcome alice" }`

