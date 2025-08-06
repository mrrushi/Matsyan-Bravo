# Fishing Compliance Dashboard

A comprehensive web dashboard for regulatory bodies to track fishing activity, catch limits, and regulation compliance. Built with a modern marine theme using blue and white UI colors.

## Features

### 🚢 Real-time Vessel Tracking
- Track vessels in real-time with GPS coordinates
- Monitor vessel speed, heading, and position
- View vessel registry with detailed information
- Add and manage vessel profiles

### 📋 Electronic Catch Logbooks
- Digital catch log management system
- Track fishing trips and catch data
- Monitor compliance with catch limits
- Record fishing areas and gear types
- Generate compliance reports

### 📊 Compliance Analytics
- Comprehensive compliance monitoring
- Visual analytics with charts and graphs
- Track compliance trends over time
- Analyze compliance by vessel type and fishing area
- Generate detailed compliance reports

### 🔔 Customizable Alerts
- Create custom alerts for various compliance scenarios
- Multiple notification channels (Email, SMS, Dashboard, Webhook)
- Alert severity levels (Low, Medium, High, Critical)
- Real-time alert triggering and monitoring

## Technology Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** for data storage
- **Socket.IO** for real-time communication
- **JWT** for authentication

### Frontend
- **React.js** with Material-UI
- **Recharts** for data visualization
- **Socket.IO Client** for real-time updates
- **Responsive design** for mobile and desktop

## Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd fishing-compliance-dashboard
   ```

2. **Install dependencies**
   ```bash
   # Install server dependencies
   npm install
   
   # Install client dependencies
   cd client
   npm install
   cd ..
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   MONGODB_URI=mongodb://localhost:27017/fishing-compliance
   PORT=5000
   JWT_SECRET=your-secret-key
   ```

4. **Start the application**
   ```bash
   # Start both server and client in development mode
   npm run dev
   
   # Or start them separately:
   # Server: npm run server
   # Client: cd client && npm start
   ```

5. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000
   - Login credentials: admin / admin123

## Project Structure

```
fishing-compliance-dashboard/
├── server/
│   ├── models/           # Database models
│   ├── routes/           # API routes
│   └── index.js          # Server entry point
├── client/
│   ├── src/
│   │   ├── components/   # React components
│   │   ├── App.js        # Main app component
│   │   └── index.js      # React entry point
│   └── public/           # Static files
├── package.json          # Server dependencies
└── README.md
```

## API Endpoints

### Vessels
- `GET /api/vessels` - Get all vessels
- `GET /api/vessels/:id` - Get vessel by ID
- `POST /api/vessels` - Create new vessel
- `PUT /api/vessels/:id` - Update vessel
- `POST /api/vessels/:id/position` - Update vessel position

### Catch Logs
- `GET /api/catch-logs` - Get all catch logs
- `POST /api/catch-logs` - Create new catch log
- `GET /api/catch-logs/stats/summary` - Get catch statistics

### Compliance
- `GET /api/compliance/overview` - Get compliance overview
- `GET /api/compliance/trends` - Get compliance trends
- `GET /api/compliance/violations` - Get compliance violations

### Alerts
- `GET /api/alerts` - Get all alerts
- `POST /api/alerts` - Create new alert
- `PATCH /api/alerts/:id/toggle` - Toggle alert status

## Features in Detail

### 1. Real-time Vessel Tracking
- Interactive map interface (placeholder for actual map integration)
- Real-time position updates via WebSocket
- Vessel status monitoring (Active, Suspended, Under Investigation)
- Compliance score tracking per vessel

### 2. Electronic Catch Logbooks
- Digital trip management
- Catch species and quantity tracking
- Compliance status monitoring
- Fishing area and gear type recording
- Automatic compliance checking

### 3. Compliance Analytics
- Visual charts and graphs
- Compliance trend analysis
- Vessel type performance comparison
- Fishing area violation rates
- Compliance score distribution

### 4. Customizable Alerts
- Multiple alert types (Catch Limit, Vessel Position, License Expiry, etc.)
- Configurable severity levels
- Multiple notification channels
- Alert history and statistics

## Deployment

### Production Build
```bash
# Build the client
cd client
npm run build

# Start the server
npm start
```

### Environment Variables for Production
```env
NODE_ENV=production
MONGODB_URI=your-production-mongodb-uri
PORT=5000
JWT_SECRET=your-production-secret
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please contact the development team.

---

**Note**: This is a demonstration application. For production use, implement proper security measures, data validation, and error handling. 