# Real-time Call Center Monitoring System (RCCMS)

A comprehensive real-time call center monitoring system that automatically records calls and displays live data on an admin dashboard.

## 📋 About the Project

RCCMS is a complete monitoring solution that helps maintain transparency in call center employee operations. The system automatically records phone calls, collects call logs, and displays all information in real-time on an admin dashboard.

## 🎯 Main Objectives

- Automatically record employee phone calls
- Real-time call status tracking
- Centralized storage for call logs and recordings
- Complete monitoring capabilities via admin dashboard

## 🏗️ System Architecture

The system is divided into three main components:

```
┌─────────────────────┐
│  Android Client App │
│  (Employee Device)  │
└──────────┬──────────┘
           │
           │ WebSocket + REST API
           │
┌──────────▼──────────┐
│  Central Server     │
│  (Node.js + Socket) │
└──────────┬──────────┘
           │
           │ Real-time Data
           │
┌──────────▼──────────┐
│  Admin Dashboard    │
│  (Web Interface)    │
└─────────────────────┘
```

## 🛠️ Technology Stack

### Mobile Application
- **Framework**: Flutter / Kotlin
- **Features**: Background Service, Call Detection, Audio Recording
- **Permissions**: Phone State, Microphone, Storage, Internet

### Backend Server
- **Runtime**: Node.js
- **Framework**: Express.js
- **Real-time**: Socket.io (WebSocket)
- **File Upload**: Multer
- **Authentication**: API Key based

### Database
- **Options**: MongoDB / MySQL
- **Purpose**: Call logs, User data, Metadata storage

### File Storage
- **Local**: Server storage
- **Cloud**: AWS S3 / Google Cloud Storage (optional)

### Admin Dashboard
- **Frontend**: React.js / Vue.js
- **UI Library**: Material-UI / Tailwind CSS
- **Charts**: Chart.js / Recharts

## ✨ Key Features

### 🔐 Security
- API Key-based authentication
- Encrypted data transmission
- Admin password protection
- Device whitelisting

### 📱 Mobile App
- Automatic call detection
- Background audio recording
- Offline support (sync later)
- Battery optimization

### 🖥️ Admin Dashboard
- Real-time call status
- Call history and search filters
- Audio playback capability
- Report download (CSV/PDF)
- Employee management

### 🔄 Real-time Updates
- WebSocket-based live status
- Instant notifications
- Automatic data synchronization

## 📊 System Workflow

### 1️⃣ Setup & Activation
```
1. Admin generates unique API Key for each employee
2. Employee installs mobile app
3. Login with API Key
4. Grant necessary permissions
5. Background service starts
```

### 2️⃣ Call Detection & Recording
```
1. App detects incoming/outgoing call on phone
2. Sends real-time status to server via WebSocket
3. Automatically starts audio recording
4. Saves call log (number, time, duration)
```

### 3️⃣ Data Synchronization
```
1. Recording stops when call ends
2. Starts uploading call log and audio file to server
3. If no internet, saves locally
4. Auto-syncs when internet is available
```

### 4️⃣ Admin Monitoring
```
1. Admin logs into dashboard
2. Views real-time call status
3. Browses call history
4. Plays/downloads recordings
5. Generates reports
```

## 📦 Installation

### Prerequisites
- Node.js (v16+)
- PostgreSQL
- Android Studio (for mobile app development)
- Git

### Backend Server Setup

```bash
# Clone the repository
git clone https://github.com/your-org/rccms-server.git
cd rccms-server

# Install dependencies
npm install

# Configure environment file
cp .env.example .env
nano .env

# Run database migrations
npm run migrate

# Start the server
npm start
```

### Environment Variables
```env
PORT=3000
DB_URL=mongodb://localhost:27017/rccms
JWT_SECRET=your-secret-key
STORAGE_PATH=/uploads
MAX_FILE_SIZE=50MB
WEBSOCKET_PORT=3001
```

### Mobile App Build

```bash
# Navigate to project directory
cd rccms-mobile

# Install dependencies
flutter pub get

# Build APK
flutter build apk --release

# Or for Kotlin
./gradlew assembleRelease
```

### Admin Dashboard Setup

```bash
# Navigate to dashboard directory
cd rccms-admin

# Install dependencies
npm install

# Start development server
npm run dev

# Production build
npm run build
```

## 🔧 Configuration

### Generate API Key

```javascript
// From Admin Panel or via API
POST /api/admin/generate-key
{
  "employeeId": "EMP001",
  "employeeName": "John Doe",
  "department": "Customer Support"
}
```

### Permission Setup (Android)

```xml
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```

## 📱 API Documentation

### Authentication
```http
POST /api/auth/login
Content-Type: application/json

{
  "apiKey": "your-unique-api-key"
}
```

### Call Log Upload
```http
POST /api/calls/upload
Authorization: Bearer <token>
Content-Type: multipart/form-data

{
  "callType": "incoming",
  "phoneNumber": "+8801234567890",
  "duration": 180,
  "timestamp": "2025-02-05T10:30:00Z",
  "audioFile": <binary>
}
```

### Real-time Status
```javascript
// WebSocket Connection
socket.emit('call-started', {
  employeeId: 'EMP001',
  phoneNumber: '+8801234567890',
  callType: 'outgoing'
});

socket.emit('call-ended', {
  employeeId: 'EMP001',
  duration: 180
});
```

## 🔒 Security Best Practices

1. **Use HTTPS**: Server must be secured with SSL certificate
2. **API Key Rotation**: Regularly rotate API Keys
3. **Data Encryption**: Encrypt sensitive data at rest
4. **Access Control**: Implement role-based access control
5. **Audit Logs**: Log all activities

## 🚀 Deployment

### Server Deployment (Ubuntu)

```bash
# Install PM2
npm install -g pm2

# Start application
pm2 start server.js --name rccms-server

# Configure Nginx
sudo nano /etc/nginx/sites-available/rccms

# Setup SSL certificate
sudo certbot --nginx -d yourdomain.com
```

### Docker Deployment

```bash
# Build Docker image
docker build -t rccms-server .

# Run container
docker run -d -p 3000:3000 --name rccms rccms-server
```

## 📊 Database Schema

### Users Table
```sql
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  employee_id VARCHAR(50) UNIQUE,
  name VARCHAR(100),
  api_key VARCHAR(255) UNIQUE,
  department VARCHAR(100),
  status ENUM('active', 'inactive'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Call Logs Table
```sql
CREATE TABLE call_logs (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT,
  phone_number VARCHAR(20),
  call_type ENUM('incoming', 'outgoing'),
  duration INT,
  recording_url VARCHAR(500),
  timestamp TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## 🐛 Troubleshooting

### Recording Not Working
- Check microphone permission
- Verify background service is running
- Exclude app from battery optimization

### Data Not Syncing
- Check internet connection
- Verify API Key is correct
- Review server logs

### WebSocket Not Connecting
- Check firewall settings
- Verify WebSocket port (3001) is open

## 🤝 Contributing

If you want to contribute to this project:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.



## 📞 Support

For any issues or questions, contact us:

- Email: support@yourcompany.com
- Issue Tracker: [GitHub Issues](https://github.com/your-org/rccms/issues)
- Documentation: [Wiki](https://github.com/your-org/rccms/wiki)

## 🗺️ Roadmap

- [x] Basic call recording functionality
- [x] Real-time monitoring dashboard
- [x] API Key authentication
- [ ] Multi-language support
- [ ] Advanced analytics & reporting
- [ ] Mobile app for iOS
- [ ] AI-powered call analysis
- [ ] Integration with CRM systems

## 📝 Technical Implementation Details

### Call Recording Implementation (Android)

```kotlin
class CallRecorderService : Service() {
    private val mediaRecorder = MediaRecorder()
    
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        // Detect call state
        val telephonyManager = getSystemService(TELEPHONY_SERVICE) as TelephonyManager
        telephonyManager.listen(phoneStateListener, PhoneStateListener.LISTEN_CALL_STATE)
        
        return START_STICKY
    }
    
    private fun startRecording() {
        mediaRecorder.apply {
            setAudioSource(MediaRecorder.AudioSource.VOICE_COMMUNICATION)
            setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP)
            setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB)
            setOutputFile(getRecordingFilePath())
            prepare()
            start()
        }
    }
}
```

### WebSocket Integration (Server)

```javascript
const io = require('socket.io')(server);

io.on('connection', (socket) => {
    console.log('Client connected:', socket.id);
    
    socket.on('call-started', (data) => {
        // Broadcast to admin dashboard
        io.emit('employee-call-status', {
            employeeId: data.employeeId,
            status: 'on-call',
            phoneNumber: data.phoneNumber,
            timestamp: new Date()
        });
    });
    
    socket.on('call-ended', (data) => {
        // Update call status
        io.emit('employee-call-status', {
            employeeId: data.employeeId,
            status: 'available',
            duration: data.duration,
            timestamp: new Date()
        });
    });
});
```

### File Upload Handler (Server)

```javascript
const multer = require('multer');
const path = require('path');

const storage = multer.diskStorage({
    destination: (req, file, cb) => {
        cb(null, 'uploads/recordings/');
    },
    filename: (req, file, cb) => {
        const uniqueName = `${Date.now()}-${req.body.employeeId}.mp3`;
        cb(null, uniqueName);
    }
});

const upload = multer({ 
    storage: storage,
    limits: { fileSize: 50 * 1024 * 1024 } // 50MB
});

app.post('/api/calls/upload', upload.single('audioFile'), async (req, res) => {
    try {
        const callLog = {
            userId: req.user.id,
            phoneNumber: req.body.phoneNumber,
            callType: req.body.callType,
            duration: req.body.duration,
            recordingUrl: req.file.path,
            timestamp: req.body.timestamp
        };
        
        await CallLog.create(callLog);
        res.json({ success: true, message: 'Call log uploaded successfully' });
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});
```

## 🔍 Monitoring & Analytics

### Dashboard Metrics
- Total calls per day/week/month
- Average call duration
- Employee performance metrics
- Call distribution by time of day
- Peak hours analysis

### Real-time Indicators
- Active calls count
- Employees currently on call
- Queue status
- System health monitoring

## ⚙️ Advanced Configuration

### Call Quality Settings
```javascript
// config/recording.js
module.exports = {
    audioFormat: 'mp3',
    bitRate: 128000,
    sampleRate: 44100,
    channels: 1, // mono
    compression: 'high'
};
```

### Notification Settings
```javascript
// config/notifications.js
module.exports = {
    realTimeAlerts: true,
    emailNotifications: true,
    smsAlerts: false,
    thresholds: {
        longCallDuration: 600, // 10 minutes
        missedCallAlert: true
    }
};
```

## 🧪 Testing

### Run Unit Tests
```bash
npm test
```

### Run Integration Tests
```bash
npm run test:integration
```

### Mobile App Testing
```bash
flutter test
```

## 📈 Performance Optimization

- Implement CDN for audio file delivery
- Use Redis for caching frequently accessed data
- Implement database indexing for faster queries
- Compress audio files before upload
- Use lazy loading in admin dashboard

## 🌐 Localization Support

Currently supports:
- English (en)
- Bengali (bn)

To add more languages, edit the locale files in `/locales` directory.

---

**⚠️ Important Notice**: Before using this system, ensure compliance with local laws and privacy regulations. Employee consent may be required for call recording.

---

Made with ❤️ by [Your Company Name]