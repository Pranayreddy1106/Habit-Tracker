# Habits Tracker - Professional Habit Management Application

A modern, production-ready web application for tracking and managing daily habits with professional analytics, built with Node.js, React, and MongoDB.

## Overview

Habits Tracker is a comprehensive habit management system designed for professionals and individuals looking to build and maintain better habits. The application provides intuitive tracking, detailed analytics, and professional insights into habit formation patterns.

**Key Highlights:**
- Professional, modern UI with dark mode support
- Real-time habit tracking and logging
- Advanced analytics with multiple chart types
- Responsive design for all devices
- Secure JWT-based authentication
- RESTful API architecture

## Features

### User Management
- User registration with email validation
- Secure login with JWT authentication
- Persistent sessions with token management
- Profile customization (name, bio, timezone, theme preference)

### Habit Creation & Management
- Create habits with custom properties
- 8 habit categories (Health, Fitness, Learning, Productivity, Wellness, Social, Finance, Other)
- Customizable icons and colors for visual distinction
- Set frequency (daily, weekly, monthly)
- Define targets with different units (times, minutes, hours, km, pages, cups)
- Optional reminder times

### Habit Tracking
- Mark habits as complete/incomplete
- Log with optional notes and mood tracking
- Daily habit logging with timestamp
- Update historical logs

### Analytics & Insights
- **Daily Analytics**: 30-day completion trends
- **Weekly Analytics**: 12-week performance overview
- **Monthly Analytics**: 12-month historical view
- **Yearly Analytics**: 3-year long-term tracking
- **Habit Performance**: Individual habit metrics (Completion %, streaks, total completions)
- **Dashboard Statistics**: Real-time completion rates and consistency metrics

### Data Visualization
- **Charts**: Line, Bar, Area, and Pie charts for comprehensive trend analysis
- **Progress Rings**: Real-time completion rates
- Interactive tooltips and legends

### User Interface
- Professional dashboard with at-a-glance metrics
- Dark/Light theme toggle
- Mobile-friendly responsive design
- Toast notifications and loading states

## Technology Stack

### Frontend
- **React**: UI library and component framework
- **Vite**: Fast build tool and dev server
- **Tailwind CSS**: Utility-first CSS framework
- **Shadcn/ui**: High-quality UI components
- **Recharts**: Composable charting library
- **Lucide React**: Icon library

### Backend
- **Node.js**: JavaScript runtime
- **Express.js**: Web framework
- **MongoDB**: NoSQL database
- **Mongoose**: MongoDB object modeling
- **JWT**: Secure authentication

## Deployment

### Frontend Deployment

#### Vercel (Recommended)
```bash
npm install -g vercel
cd client
vercel
```

#### Netlify
```bash
npm install -g netlify-cli
cd client
npm run build
netlify deploy --prod --dir dist
```

### Backend Deployment

#### Heroku
```bash
heroku create your-app-name
heroku config:set JWT_SECRET=your-secret
heroku config:set MONGODB_URI=your-mongodb-uri
git push heroku main
```

#### DigitalOcean/AWS/GCP
1. Create a Node.js application
2. Set environment variables
3. Install dependencies: `npm install --production`
4. Start server: `npm start`
5. Use PM2 for process management

### Database Deployment
1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free cluster
3. Get connection string and set as `MONGODB_URI` in environment variables

---
**Built with passion for habit tracking and personal growth. Start building better habits today!**
