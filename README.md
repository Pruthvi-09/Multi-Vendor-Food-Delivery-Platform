# 🍔 MERN Food Delivery Platform

A comprehensive full-stack food delivery application built with the MERN stack, featuring real-time order tracking, multi-role authentication, live location updates, and intelligent delivery management system.

## ✨ Features

### 👥 **Multi-Role System**
- **Customer**: Browse restaurants, order food, track delivery in real-time
- **Shop Owner**: Manage shop, add items, receive and process orders
- **Delivery Boy**: Accept delivery requests, navigate to customers, confirm deliveries

### 🔐 **Authentication & Security**
- JWT-based authentication with HTTP-only cookies
- Google OAuth integration via Firebase
- OTP verification for password reset
- OTP verification for delivery confirmation
- Role-based access control

### 🛒 **Order Management**
- Multi-shop cart system
- Real-time order notifications via Socket.IO
- Order status tracking (Pending → Preparing → Out for Delivery → Delivered)
- Order history for all user types
- Intelligent delivery boy assignment based on proximity

### 💳 **Payment Integration**
- Razorpay payment gateway integration
- Cash on Delivery (COD) option
- Payment verification and order confirmation

### 📍 **Location & Tracking**
- Real-time delivery boy location tracking
- Interactive maps using Leaflet/React-Leaflet
- Geospatial queries using MongoDB 2dsphere indexes
- 5km radius delivery boy search
- Live location updates via Socket.IO

### 🏪 **Shop Management**
- Create and edit shop profiles
- Upload shop and item images via Cloudinary
- Categorize food items (Veg/Non-veg)
- Multiple food categories (Pizza, Burgers, Chinese, etc.)
- Item rating system

### 🚀 **Real-Time Features**
- Live order notifications
- Real-time order status updates
- Live delivery boy location tracking
- Socket.IO event-driven architecture

---

## 🛠️ Tech Stack

### **Frontend**
- **React** 19.2.6 - UI library
- **Redux Toolkit** - State management
- **React Router Dom** - Routing
- **Axios** - HTTP client
- **Socket.IO Client** - Real-time communication
- **React Leaflet** - Map integration
- **Recharts** - Data visualization
- **Tailwind CSS** - Styling
- **Vite** - Build tool
- **Firebase** - Google authentication

### **Backend**
- **Node.js** - Runtime environment
- **Express.js** 5.2.1 - Web framework
- **MongoDB** with **Mongoose** - Database
- **Socket.IO** - WebSocket communication
- **JWT** - Authentication tokens
- **Bcrypt.js** - Password hashing
- **Razorpay** - Payment gateway
- **Cloudinary** - Image hosting
- **Multer** - File upload handling
- **Nodemailer** - Email service (OTP)

---

## 📂 Project Structure

```
MERN PROJECT/
├── backend/
│   ├── config/
│   │   └── db.js                    # MongoDB connection
│   ├── controllers/
│   │   ├── auth.controller.js       # Authentication logic
│   │   ├── items.controllers.js     # Item CRUD operations
│   │   ├── order.controller.js      # Order management
│   │   ├── shop.controller.js       # Shop operations
│   │   └── user.controller.js       # User management
│   ├── middleware/
│   │   ├── isAuth.middleware.js     # JWT verification
│   │   └── multer.middleware.js     # File upload config
│   ├── models/
│   │   ├── deliveryAssignment.model.js
│   │   ├── item.model.js
│   │   ├── order.model.js
│   │   ├── rating.model.js
│   │   ├── shop.model.js
│   │   └── user.model.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── item.routes.js
│   │   ├── order.routes.js
│   │   ├── shop.routes.js
│   │   └── user.routes.js
│   ├── utils/
│   │   ├── cloudinary.js            # Image upload config
│   │   ├── mail.js                  # Email service
│   │   └── token.js                 # JWT generation
│   ├── socket.js                     # Socket.IO handlers
│   ├── index.js                      # Server entry point
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── assets/                   # Images and icons
    │   ├── components/
    │   │   ├── CartItemCard.jsx
    │   │   ├── CategoryCard.jsx
    │   │   ├── DeliveryBoy.jsx
    │   │   ├── DeliveryBoyOrderCard.jsx
    │   │   ├── DeliveryBoyTracking.jsx
    │   │   ├── FoodCard.jsx
    │   │   ├── Nav.jsx
    │   │   ├── OwnerDashboard.jsx
    │   │   ├── OwnerItemCard.jsx
    │   │   ├── OwnerOrderCard.jsx
    │   │   ├── UserDashboards.jsx
    │   │   └── UserOrderCard.jsx
    │   ├── hooks/                    # Custom React hooks
    │   ├── pages/
    │   │   ├── AddItem.jsx
    │   │   ├── CartPage.jsx
    │   │   ├── CheckOut.jsx
    │   │   ├── CreateEditShop.jsx
    │   │   ├── EditItem.jsx
    │   │   ├── ForgotPassword.jsx
    │   │   ├── Home.jsx
    │   │   ├── MyOrders.jsx
    │   │   ├── OrderPlaced.jsx
    │   │   ├── Shop.jsx
    │   │   ├── SignIn.jsx
    │   │   ├── SignUp.jsx
    │   │   └── TrackOrderPage.jsx
    │   ├── redux/
    │   │   └── userSlice.js          # Redux state management
    │   ├── App.jsx
    │   ├── App.css
    │   └── animations.css
    ├── firebase.js                    # Firebase config
    ├── package.json
    └── vite.config.js

```

---

## 🚀 Getting Started

### **Prerequisites**
- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- npm or yarn
- Cloudinary account
- Razorpay account
- Firebase project (for Google Auth)

### **Installation**

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/mern-food-delivery.git
cd mern-food-delivery
```

2. **Backend Setup**
```bash
cd backend
npm install
```

Create `.env` file in backend directory:
```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_app_password
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

3. **Frontend Setup**
```bash
cd ../frontend
npm install
```

Create `.env` file in frontend directory:
```env
VITE_API_URL=http://localhost:3000
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
```

4. **Run the application**

Backend:
```bash
cd backend
npm run dev
```

Frontend (in a new terminal):
```bash
cd frontend
npm run dev
```

The application will be running at:
- Frontend: `http://localhost:5173`
- Backend: `http://localhost:3000`

---

## 🔑 Key Features Explained

### **1. Intelligent Delivery Assignment**
- Automatic detection of available delivery boys within 5km radius
- Geospatial queries using MongoDB 2dsphere indexes
- Real-time broadcast to available delivery boys
- First-come-first-serve assignment system

### **2. Real-Time Order Flow**
```
Customer Orders → Owner Receives Notification → Owner Prepares
→ Owner Marks "Out for Delivery" → Nearby Delivery Boys Notified
→ Delivery Boy Accepts → Real-Time Tracking → OTP Verification → Delivered
```

### **3. Socket.IO Events**
- `newOrder` - Notify shop owners of incoming orders
- `orderStatusUpdate` - Update all parties on status changes
- `shopOrderUpdate` - Real-time shop order updates
- `newAssignment` - Notify delivery boys of new assignments
- `updateDeliveryLocation` - Live delivery boy location updates

### **4. Geolocation Features**
- MongoDB geospatial indexes for location-based queries
- Real-time location updates from delivery boys
- Interactive map rendering with Leaflet
- Route visualization between shop → delivery boy → customer

---

## 📱 User Flows

### **Customer Journey**
1. Sign up/Sign in (Email or Google)
2. Browse shops by city
3. Add items to cart from multiple shops
4. Checkout with delivery address
5. Choose payment method (Online/COD)
6. Track order in real-time
7. View delivery boy location on map
8. Rate items after delivery

### **Shop Owner Journey**
1. Sign up as shop owner
2. Create shop profile
3. Add food items with images
4. Receive real-time order notifications
5. Update order status (Preparing → Out for Delivery)
6. View available delivery boys
7. Track order completion

### **Delivery Boy Journey**
1. Sign up as delivery boy
2. Enable location tracking
3. Receive delivery assignment notifications
4. Accept assignments
5. Navigate to customer using map
6. Verify delivery with OTP
7. View daily delivery statistics

---

## 🗄️ Database Schema

### **User Model**
- Multi-role support (user, owner, deliveryBoy)
- Geospatial location tracking
- Socket ID for real-time communication
- Online status tracking

### **Order Model**
- Nested shop orders (multi-shop support)
- Payment integration fields
- Delivery address with coordinates
- Status tracking per shop order

### **DeliveryAssignment Model**
- Broadcast mechanism to multiple delivery boys
- Assignment tracking
- Status management (broadcasted → assigned → completed)

---

## 🔒 Security Features

- Password hashing with bcrypt
- JWT stored in HTTP-only cookies
- CORS configuration
- Input validation
- OTP expiration (5 minutes)
- Secure payment verification

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the ISC License.

---



## 🙏 Acknowledgments

- MongoDB for geospatial query capabilities
- Socket.IO for real-time communication
- Razorpay for payment integration
- Cloudinary for image management
- React Leaflet for map integration

---

## 📧 Contact

For any queries or support, please reach out to: pruthvirajsankpal2003@gmail.com

---

**⭐ If you found this project helpful, please give it a star!**
