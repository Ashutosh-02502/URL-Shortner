# URL Shortener

A simple and efficient URL shortening service built with modern web technologies.

## Features

- Shorten long URLs into compact, easy-to-share links
- Custom URL slugs support
- Click tracking and analytics
- User-friendly interface
- API support for integration

## Tech Stack

- Frontend: React.js
- Backend: Node.js with Express
- Database: MongoDB
- Authentication: JWT

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/URL-Shotner.git
cd URL-Shotner
```

2. Install dependencies:
```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

3. Set up environment variables:
Create a `.env` file in the backend directory with:
```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```

4. Start the application:
```bash
# Start backend server
cd backend
npm start

# Start frontend development server
cd frontend
npm start
```

## Usage

1. Visit `http://localhost:3000` in your browser
2. Enter a long URL in the input field
3. Click "Shorten" to generate a shortened URL
4. Copy and share the shortened URL

## API Documentation

### Shorten URL
```http
POST /api/shorten
Content-Type: application/json

{
  "originalUrl": "https://example.com/very-long-url"
}
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information.
