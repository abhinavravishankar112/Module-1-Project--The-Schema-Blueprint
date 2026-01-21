# BeatHub Backend

A music streaming platform backend built with Node.js, Express, and MongoDB.

## Features

- 🎵 Artist, Album, and Song management
- 👤 User authentication and profiles
- 📝 Playlist creation and management
- ❤️ Favorite artists and songs
- 🔍 Music discovery and streaming

## Tech Stack

- **Runtime**: Node.js
- **Database**: MongoDB with Mongoose ODM
- **Environment**: dotenv for configuration

## Project Structure

```
beathub-backend/
├── models/           # Mongoose schemas
│   ├── Artist.js
│   ├── Album.js
│   ├── Song.js
│   ├── User.js
│   └── Playlist.js
├── scripts/          # Utility scripts
│   └── seed.js       # Database seeding
├── docs/             # Documentation
│   └── DESIGN.md     # Schema design document
├── .env              # Environment variables
├── .gitignore
├── README.md
└── package.json
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   - Copy `.env` and update with your configuration
   - Set `MONGODB_URI` to your MongoDB connection string

4. Seed the database:
   ```bash
   npm run seed
   ```

## Database Schema

The application uses the following models:

- **Artist**: Musicians and bands
- **Album**: Music albums with release information
- **Song**: Individual tracks with metadata
- **User**: Platform users with authentication
- **Playlist**: User-created song collections

For detailed schema information, see [DESIGN.md](docs/DESIGN.md).

## Scripts

- `npm run seed` - Seed the database with sample data

## Environment Variables

- `MONGODB_URI` - MongoDB connection string
- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment (development/production)
- `JWT_SECRET` - Secret key for JWT authentication

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License.
