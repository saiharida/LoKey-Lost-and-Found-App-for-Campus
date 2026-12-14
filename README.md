# LoKey – Campus Lost & Found Management System

LoKey is a web-based Campus Lost & Found Management System designed to help students report, search for, and recover lost belongings within a college campus.

The platform provides a centralized system for managing lost and found reports, improving communication between students, and simplifying the item recovery process.

## Tech Stack

**Frontend**
- React.js
- Vite
- React Router
- Axios
- HTML5 and CSS3

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcryptjs

## Implemented Features – Sprint 1

- **User Registration:** Registration using institutional campus email addresses.
- **Secure Authentication:** Password hashing using bcrypt and JWT-based authentication.
- **Lost Item Reporting:** Students can report items they have lost.
- **Found Item Reporting:** Students can report items they have found.
- **Item Listing:** View reported lost and found items.
- **Search and Filtering:** Search and filter items based on their details and status.
- **Role-Based Access:** Separate access for students and administrators.
- **Claim Verification:** Supports verification during the item recovery process.
- **User Management:** Administrative functionality for managing users.
- **Notifications:** Notification functionality for relevant application activities.

## Upcoming Development – Sprint 2

Sprint 2 focuses on improving item discovery, verification, and recovery.

- **Cloudinary Image Upload:** Allow users to upload images of lost and found items.
- **AI-Generated Images:** Explore AI-generated visual assistance for item reporting.
- **Rule-Based Matching Engine:** Identify potential matches between lost and found reports using item attributes.
- **Hidden-Field Verification:** Introduce private item details to help verify ownership.
- **Enhanced Claim Management:** Improve the item claiming and verification workflow.
- **Administrative Moderation:** Enhance administrative controls for reviewing and managing reports.

## Project Architecture

The application follows a client-server architecture.

- **Client:** React frontend for user interaction.
- **Server:** Express.js backend for API handling and application logic.
- **Database:** MongoDB for storing user accounts, item reports, and related information.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/saiharida/Lost-and-Found-App-for-Campus.git
cd Lost-and-Found-App-for-Campus
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside the `server` directory and configure the required environment variables.

```env
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Add any additional credentials required by the application's configured services.

Start the backend:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd client
npm install
npm run dev
```

The frontend will run at:

`http://localhost:5173`

### 4. Backend Health Check

Visit:

`http://localhost:5001/api/health`

A successful response should return:

```json
{
  "status": "ok"
}
```

## Future Improvements

- Automated unit and integration testing.
- Improved input validation and error handling.
- Performance optimization.
- Enhanced user experience and accessibility.
