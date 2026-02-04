# AgriGuard Frontend - Smart Agriculture Management System

A React-based frontend application for agricultural management with AI-powered plant disease detection.

## Project Structure

```
agr/
└── Frontend/          # React.js frontend application
```

## Frontend

The frontend is built with:
- React 19
- Vite
- Tailwind CSS
- Material-UI
- Framer Motion
- AI-powered plant disease detection

## Getting Started

### Frontend Setup

```bash
cd Frontend
npm install
npm run dev
```

## Features

- User Authentication & Authorization
- Plant Disease Detection using AI
- Material Management
- Dashboard Analytics
- Responsive Design
- Real-time Notifications

## Environment Variables

Create a `.env` file in the Frontend directory:

```
VITE_API_BASE_URL=your_backend_url
VITE_CROP_API_KEY=your_crop_api_key
```

## Deployment

The frontend can be deployed to:
- Vercel (recommended)
- Netlify
- Firebase Hosting
- GitHub Pages

### Deployment Instructions

1. Point your deployment service to the `/Frontend` directory
2. Set build command: `npm run build`
3. Set output directory: `dist`
4. Add environment variables in your deployment platform