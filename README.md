### Setup .env file

```bash
PORT=5000
MONGO_URI=your_mongo_uri
NODE_ENV=development
JWT_SECRET=your_jwt_secre
TMDB_API_KEY=your_tmdb_api_key
```

### Run this app locally
 
### Install Backend Dependencies

```shell
npm install
```

### Install Frontend Dependencies

```shell
cd frontend
npm install
```

### Start Backend Server
From the root directory:

```shell
npm start
```

Starts backend server

Runs on http://localhost:5000

Uses environment variables from .env

### Start Frontend Development Server
From the frontend directory:

```shell
npm run dev
```

Starts frontend in development mode

Hot reload enabled

Usually runs on http://localhost:3000 or http://localhost:5173


### Notes

Backend and frontend run separately in development

Always run backend before frontend

Ensure MongoDB and TMDB API keys are valid