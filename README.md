# My Portfolio Website

This is the source code for my personal portfolio. Built it with React and Node.js.

## Setup

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend  
cd client
npm install
npm run dev
```

Backend runs on `http://localhost:5000`  
Frontend runs on `http://localhost:5173`

## Environment Files

Need to create `.env` files in both folders:

**backend/.env**
```env
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173

EMAIL_SERVICE=gmail
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
EMAIL_TO=satishpandeycpj@gmail.com

GOOGLE_SHEETS_CLIENT_EMAIL=service-account@project.iam.gserviceaccount.com
GOOGLE_SHEETS_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
GOOGLE_SPREADSHEET_ID=your-sheet-id

RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=5000
```

**client/.env**
```env
VITE_API_URL=http://localhost:5000/api
```

## Stack

- React + Vite
- Express + Node.js
- Nodemailer for emails
- Google Sheets API for storing contact form data

## Contact

Satish Pandey  
satishpandeycpj@gmail.com
