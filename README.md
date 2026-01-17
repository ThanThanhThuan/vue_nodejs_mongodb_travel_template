# BusTraveller project

🚌 Project: BusTraveller

BusTraveller is a full-stack web application for a travel agency. It transforms a static HTML design into a dynamic Single Page Application (SPA) where users can book trips, receive email confirmations,
and administrators can view booking records.
Many thanks to the author of the template: https://themewagon.com/themes/bustraveller/

<img width="1746" height="1050" alt="image" src="https://github.com/user-attachments/assets/cfde82d4-0341-4f63-af7a-2add440a4860" />


**1. Technology Stack (MEVN)**
   
Layer	Technology	Purpose
Frontend	Vue.js 3 (Vite)	Core UI framework.
	Vue Router	Client-side routing (Home vs. Admin pages).
	Axios	HTTP client for API communication.
	ScrollReveal	Entrance animations for UI elements.
Backend	Node.js & Express	REST API server.
	Nodemailer	Sending automated confirmation emails.
	Mongoose	Object Data Modeling (ODM) for MongoDB.
Database	MongoDB	NoSQL database to store booking data.

**2. Key Features**
   
🌍 Public User Experience

    Responsive Landing Page: A modern, mobile-friendly interface with navigation, hero section, and tour showcases.

    Scroll Animations: Elements fade and slide in as the user scrolls down.

    Interactive Booking: Users can open a pop-up modal to book a trip.

    Instant Feedback: Upon successful booking, the modal closes and alerts the user.

⚙️ Backend Logic

    API Endpoints:

        POST /api/book: Receives booking data, saves to DB, triggers email.

        GET /api/bookings: Retrieves the history of all bookings.

    Email Automation: Automatically sends a confirmation email to the user (via Gmail/SMTP) containing their trip details immediately after booking.

🛡️ Admin Capabilities

    Admin Dashboard: A dedicated private route (/admin).

    Data Visualization: Renders a clean table of all customer bookings fetched dynamically from the database.

**3. Final Project Structure**

The project is split into two independent folders: client and server.

bus_travel/
│
├── client/ (Frontend)
│   ├── public/img/           # Images moved here
│   ├── src/
│   │   ├── assets/           # Global CSS (style.css)
│   │   ├── components/
│   │   │   └── BookingModal.vue  # The form popup
│   │   ├── router/
│   │   │   └── index.js      # Routes: '/' (Home) and '/admin' (Dashboard)
│   │   ├── views/
│   │   │   ├── Home.vue      # Main landing page logic
│   │   │   └── AdminDashboard.vue # Admin table logic
│   │   ├── App.vue           # Root container (renders <router-view>)
│   │   └── main.js           # Entry point
│   └── package.json
│
├── server/ (Backend)
│   ├── models/
│   │   └── Booking.js        # MongoDB Schema (Name, Email, Date, etc.)
│   ├── .env                  # Secrets (Mongo URI, Email Password) - IGNORED BY GIT
│   ├── .gitignore            # Security rules
│   ├── index.js              # Server logic, Routes, Nodemailer config
│   └── package.json

**4. How Data Flows**

    Booking:

        User fills form in BookingModal.vue.

        Vue sends POST request to localhost:5000/api/book.

        Express validates data and saves it to MongoDB.

        Express uses Nodemailer to send an email to the user's address.

        Server responds with 201 Created.

    Admin Viewing:

        Admin navigates to /admin.

        AdminDashboard.vue sends GET request to localhost:5000/api/bookings.

        Server fetches array from MongoDB.

        Vue renders the array into an HTML Table.

**5. Setup & Running Instructions**

1. Database & Config
Ensure your server/.env file contains:

MONGO_URI=mongodb://localhost:27017/bus-travel
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password

2. Start Backend

cd server
node index.js
- Output: Server running on port 5000 / MongoDB Connected

3. Start Frontend

cd client
npm run dev
- Output: Local: http://localhost:5173/

4. Access

    Home: http://localhost:5173/

    Admin: http://localhost:5173/admin
