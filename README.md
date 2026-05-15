🌱 EcoTrack – A Gamified Carbon Footprint Tracker

EcoTrack is a full-stack web application designed to help users track and reduce their carbon footprint through eco-friendly activities and gamification. The platform provides activity-based CO₂ analysis, interactive dashboards, and a responsive user experience to promote sustainable living.

This repository contains a lightweight Express.js server used to serve static frontend files and handle activity logging for demo and testing purposes.

🚀 Features
Track eco-friendly activities and CO₂ savings

Gamified sustainability experience

Responsive frontend interface

REST API integration

Real-time activity management

⚙️ Tech Stack

Frontend: HTML5, CSS3, JavaScript, Tailwind CSS

Backend: Node.js, Express.js

APIs: REST APIs

🛠️ Setup Instructions

Install dependencies:

npm install

Start server:

npm start

Application runs at:

http://localhost:3000
🔗 API Endpoints
GET /api/ping

Health check endpoint.

POST /api/activity

Stores activity data.

GET /api/activities

Retrieves stored activities.

📌 Note

The current implementation uses in-memory storage for demo purposes. Data resets whenever the server restarts.
