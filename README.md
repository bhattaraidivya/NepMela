NepMela

Where Premium Talent Meets Grand Events

NepMela is a full-stack, role-based event services marketplace platform that connects customers with professional event service providers such as photographers, videographers, decorators, and planners.

It is designed as a production-style MVC system with real-time features, relational database design, and full authentication + admin control workflows.

🚀 Tech Stack
Layer	Technology
Frontend	EJS Templates + Bootstrap 5
Backend	Node.js + Express.js
Database	PostgreSQL
Authentication	Passport.js (Session-based + 2FA support)
Real-time	Socket.io
File Storage	Cloudinary
Styling	CSS Variables + Responsive UI system
🧠 System Architecture (MVC)

NepMela follows a classic Model–View–Controller (MVC) architecture:

Browser Request
   ↓
Express Router
   ↓
Controller (Business Logic)
   ↓
Model (PostgreSQL Queries)
   ↓
Database Response
   ↓
EJS View Rendering
   ↓
HTML sent to Browser
Core Layers
Models → Database logic + SQL queries + joins
Controllers → Business logic and request handling
Routes → Endpoint mapping
Views (EJS) → Server-rendered UI
Middleware → Auth, roles, guards, and request enhancement
📁 Folder Structure
├── app.js                          # Express entry point + Socket.io
├── config/                         # DB, Passport, Cloudinary configs
├── middleware/                     # Auth, roles, injectors
├── models/                         # 14 relational database models
├── controllers/                    # Business logic layer
├── routes/                         # Route definitions
├── views/                          # EJS templates (pages + partials)
├── public/                         # CSS, JS, images
├── database/                       # Schema, seed, setup, reset scripts
├── package.json
├── .env.example
⚙️ Key Features
👥 Multi-Role System
Customers post jobs and hire talent
Workers create service gigs and apply for jobs
Admin manages users, disputes, KYC, and platform rules
💬 Real-time Communication
Socket.io powered chat system
Live messaging between users
Unread message counters
Real-time notifications
📦 Marketplace System
Job posting & proposal system
Gig-based service listings
Booking lifecycle (pending → confirmed → completed)
Review & rating system
🔐 Authentication & Security
Passport.js session-based authentication
Role-based access control (customer / worker / admin)
2FA (TOTP authentication)
Profile completion enforcement for workers
🪪 KYC & Trust System
Identity verification (document upload)
Admin approval workflow
Public worker profiles with ratings & portfolio
🧾 Admin Panel
User management system
KYC verification dashboard
Booking oversight
Dispute resolution system
Commission configuration
☁️ Media Handling
Cloudinary integration for uploads
Profile images, portfolio media, documents
🎨 UI System
Server-rendered EJS pages
Reusable partial components
Responsive dashboard layout
Light/Dark theme toggle (CSS variables)
🚀 Getting Started
1. Install dependencies
npm install
2. Setup PostgreSQL Database
Option A — pgAdmin (Recommended)
Open pgAdmin
Create database: nepmela
Run:
database/schema.sql
Option B — Terminal
sudo -u postgres psql -c "CREATE DATABASE nepmela;"
sudo -u postgres psql -d nepmela -f database/schema.sql
3. Configure Environment
cp .env.example .env

Update values:

DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/nepmela
SESSION_SECRET=your_secret_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
4. Run Server
npm run dev

Open:

http://localhost:3000
🗄️ Database Overview
Tables
users
profiles
gigs
jobs
bookings
proposals
messages
notifications
transactions
reviews
disputes
categories
commission_settings
gig_packages
conversations
Relationships
Users → Profiles
Users → Jobs → Proposals
Users → Gigs → Gig Packages
Users → Bookings → Transactions / Reviews / Disputes
Users → Conversations → Messages
🧪 Database Scripts
Command	Description
npm run db:setup	Create schema + admin + seed data
npm run db:seed	Insert sample users, gigs, jobs
npm run db:reset	⚠️ Drop and recreate entire DB
🔑 Sample Logins
Role	Email	Password
Admin	admin@nepmela.com	admin123
Customer	aarav.sharma@gmail.com	password123
Customer	sita.thapa@gmail.com	password123
Worker	ram.photography@gmail.com	password123
Worker	priya.decor@gmail.com	password123
📊 Why This Project Stands Out

NepMela demonstrates:

Real-world marketplace architecture
Complex relational PostgreSQL design
MVC backend engineering
Real-time communication system (Socket.io)
Role-based authentication system
Admin-controlled platform ecosystem
Production-style full-stack structure
🔮 Future Enhancements
Payment gateway integration (Khalti / Stripe)
Recommendation engine for gigs/jobs
Microservices-based scaling
React-based frontend migration
AI-based job matching system
🏁 Summary
NepMela is a production-grade event services marketplace system built using Express.js, PostgreSQL, and EJS, designed to simulate a real-world multi-role service ecosystem with real-time communication and full admin governance.