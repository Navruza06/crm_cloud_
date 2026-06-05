# Dern-Support Web Application

A full-stack web application for IT technical support company Dern-Support, featuring support request submission, user authentication, and a knowledge base.

## Features

- **Support Request System**
  - Submit support requests with urgency levels and preferred dates
  - Automatic quote calculation based on urgency
  - Request history tracking
  - Status updates (pending, in-progress, completed)

- **User Authentication**
  - Secure registration and login
  - JWT-based authentication
  - User profile management
  - Account types (business/individual)

- **Knowledge Base**
  - Searchable articles
  - Category filtering (hardware/software)
  - Tag-based organization
  - Responsive article display

## 🚀 Running the Project Locally

Here's how to get Dern-Support up and running on your local machine:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/dern-support.git
    cd dern-support
    ```
    *(Replace `your-username` with the actual repository URL if different)*

2.  **Install Dependencies:**
    This will install all the necessary packages for both frontend and backend.
    ```bash
    npm install
    ```

3.  **Set Up Environment Variables:**
    Create a `.env` file by copying the example:
    ```bash
    cp .env.example .env
    ```
    Now, open the `.env` file and add your specific configurations:
    *   `MONGODB_URI`: **Required.** Your MongoDB connection string (e.g., `mongodb://localhost:27017/dern_support` or a MongoDB Atlas URI).
    *   `JWT_SECRET`: **Required.** A strong, random secret key for JWT token generation (e.g., a long, unguessable string).
    *   `PORT`: Optional. The port the server will run on. Defaults to `3000` if not set.

4.  **Build CSS Assets:**
    This command compiles the Tailwind CSS files. The `--watch` flag keeps it running and automatically rebuilds on changes. For a one-time build, you can stop the command (Ctrl+C) after it successfully compiles.
    ```bash
    npm run build:css
    ```
    *(You'll need to run this in a separate terminal window, or run it once and then stop it if you don't need automatic CSS rebuilding during development.)*

5.  **Start the Server:**
    You have two options:
    *   For development (with automatic server restarts on file changes):
        ```bash
        npm run dev
        ```
    *   For a production-like start:
        ```bash
        npm start
        ```

6.  **Access the Application:**
    Open your web browser and navigate to `http://localhost:PORT` (e.g., `http://localhost:3000` if you're using the default port).

That's it! You should now have the Dern-Support application running locally.

## Tech Stack

- **Frontend**
  - HTML5
  - Tailwind CSS
  - JavaScript (ES6+)
  - Responsive design
  - WCAG 2.1 compliant

- **Backend**
  - Node.js
  - Express.js
  - MongoDB with Mongoose
  - JWT authentication
  - Input validation

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- npm or yarn package manager

## Image Management

The application uses placeholder images that need to be replaced with your own images:

1. Save your images in `/public/assets/`:
   - `hero.jpg` (1200x600px) - Homepage hero image
   - `placeholder.jpg` (300x200px) - Article thumbnails

2. Verify images using the check script:
   ```bash
   node scripts/check-images.js
   ```

3. Update image paths in HTML/JS files if using different filenames.

## API Endpoints

### Authentication
- POST `/api/users/register` - Register new user
- POST `/api/users/login` - User login
- GET `/api/users/profile` - Get user profile
- PUT `/api/users/profile` - Update user profile

### Support Requests
- POST `/api/requests` - Create support request
- GET `/api/requests` - Get user's requests
- GET `/api/requests/:id` - Get specific request
- PATCH `/api/requests/:id/status` - Update request status

### Knowledge Base
- GET `/api/articles` - List articles (with search/filter)
- GET `/api/articles/:id` - Get specific article
- POST `/api/articles` - Create article (admin)
- PUT `/api/articles/:id` - Update article (admin)
- DELETE `/api/articles/:id` - Delete article (admin)

## Example API Calls

### Create Support Request
```bash
curl -X POST http://localhost:3000/api/requests \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "description": "Computer won't start",
    "urgency": "high",
    "preferredDate": "2025-02-20T10:00:00Z",
    "accountType": "business"
  }'
```

### Search Articles
```bash
curl http://localhost:3000/api/articles?search=windows&category=software
```

## Development

- Run in development mode:
  ```bash
  npm run dev
  ```

- Watch CSS changes:
  ```bash
  npm run build:css
  ```

## Testing

Run the test suite:
```bash
npm test
```

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email support@dern-support.com or open an issue in the repository. 