# EduHacks - Modern Educational Platform

A modern, secure, and scalable educational web application built with Node.js and Express.

## 🚀 Features

- **Modern Architecture**: Built with ES modules and latest Express.js
- **Security First**: Helmet.js, CORS, rate limiting, and input validation
- **API-First Design**: RESTful API endpoints for educational content
- **Static File Serving**: Efficient serving of HTML, CSS, and assets
- **Environment Configuration**: Flexible configuration via environment variables
- **Health Monitoring**: Built-in health check endpoints
- **Error Handling**: Comprehensive error handling and logging

## 📋 Prerequisites

- Node.js >= 18.0.0
- npm >= 8.0.0

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd edukack
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

## 🏃‍♂️ Available Scripts

- `npm start` - Start the production server
- `npm run dev` - Start the development server with auto-reload
- `npm test` - Run tests (placeholder)

## 🌐 API Endpoints

### Health Check
- `GET /health` - Server health status

### Users
- `GET /api/users` - Get all users
- `POST /api/users` - Create a new user

### Educational Content
- `GET /api/subjects` - Get available subjects

### Static Files
- `GET /` - Main application page
- `GET /css/*` - CSS files
- `GET /images/*` - Image files

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | `3000` |
| `NODE_ENV` | Environment mode | `development` |
| `ALLOWED_ORIGINS` | CORS allowed origins | `http://localhost:3000,http://localhost:5000` |
| `RATE_LIMIT_WINDOW_MS` | Rate limit window | `900000` (15 minutes) |
| `RATE_LIMIT_MAX_REQUESTS` | Max requests per window | `100` |

## 🛡️ Security Features

- **Helmet.js**: Security headers
- **CORS**: Cross-origin resource sharing
- **Rate Limiting**: API request throttling
- **Input Validation**: Request data validation
- **Error Handling**: Secure error responses

## 📁 Project Structure

```
edukack/
├── app.js                 # Main application file
├── package.json           # Dependencies and scripts
├── .env                   # Environment variables
├── .gitignore            # Git ignore rules
├── README.md             # Project documentation
├── css/                  # Stylesheets
│   ├── styles.css
│   └── chatbot.css
├── images/               # Image assets
├── *.html               # HTML pages
└── *.js                 # JavaScript files
```

## 🔄 API Response Format

All API responses follow a consistent format:

### Success Response
```json
{
  "success": true,
  "data": {...},
  "count": 1,
  "message": "Operation successful"
}
```

### Error Response
```json
{
  "success": false,
  "error": "Error message",
  "path": "/api/endpoint"
}
```

## 🚀 Deployment

### Production Setup

1. Set `NODE_ENV=production` in your environment
2. Configure production environment variables
3. Use a process manager like PM2:
   ```bash
   npm install -g pm2
   pm2 start app.js --name "edukack"
   ```

### Docker Deployment

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the ISC License.

## 🆘 Support

For support and questions, please open an issue in the repository.

---

**Built with ❤️ for modern education**