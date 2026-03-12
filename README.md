# Node Express EJS CRUD Blog App

A simple blog application built with **Node.js**, **Express**, **EJS**, **MongoDB**, and **Mongoose**.  
This project demonstrates a complete CRUD workflow for blog posts using RESTful routes and server-side rendering.

## Features

- Create a new blog post
- Read and view all blog posts
- View a single blog post in detail
- Edit and update existing blog posts
- Delete blog posts
- Server-side rendering with EJS
- MongoDB data storage with Mongoose
- Method override support for `PUT` and `DELETE` requests
- Input sanitization using `express-sanitizer`
- Docker and Docker Compose support

## Tech Stack

- Node.js
- Express.js
- EJS
- MongoDB
- Mongoose
- Body Parser
- Method Override
- Express Sanitizer
- Nodemon
- Docker Compose

## Project Structure

```bash
.
├── app.js
├── Dockerfile
├── docker-compose.yml
├── package.json
├── public/
│   └── stylesheet/
│       └── app.css
└── views/
    ├── edit.ejs
    ├── index.ejs
    ├── new.ejs
    ├── show.ejs
    └── partials/
        ├── footer.ejs
        └── header.ejs
```

## Routes

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/` | Redirects to blog list |
| GET | `/blogs` | Display all blog posts |
| GET | `/blogs/new` | Show form to create a new blog |
| POST | `/blogs` | Create a new blog |
| GET | `/blogs/:id` | Show a single blog |
| GET | `/blogs/:id/edit` | Show form to edit a blog |
| PUT | `/blogs/:id` | Update a blog |
| DELETE | `/blogs/:id` | Delete a blog |

## Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [MongoDB](https://www.mongodb.com/) or Docker
- [Docker](https://www.docker.com/) and Docker Compose (optional, recommended)

## Installation

### Run locally

1. Clone the repository:
   ```bash
   git clone koda-b6-orche1
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Make sure MongoDB is running.

4. Start the application:
   ```bash
   npm start
   ```

5. For development mode with auto-reload:
   ```bash
   npm run dev
   ```

6. Open your browser and visit:
   ```bash
   http://localhost:3000
   ```

## Run with Docker Compose

This project includes a `docker-compose.yml` file that starts both the Node.js app and a MongoDB container.

1. Build and start the containers:
   ```bash
   docker compose up --build
   ```

2. Open the app in your browser:
   ```bash
   http://localhost:3000
   ```

3. Stop the containers:
   ```bash
   docker compose down
   ```

## Database

The application connects to MongoDB using:

```bash
mongodb://mongo:27017/myBlog-DB
```

When using Docker Compose, the `mongo` hostname is provided by the MongoDB service container.

## Available Scripts

In `package.json`, the following scripts are available:

```bash
npm start
```
Runs the app with Node.js.

```bash
npm run dev
```
Runs the app with Nodemon for automatic reload during development.

## Notes

- The application uses EJS templates for rendering pages.
- Static assets are served from the `public` directory.
- Form methods such as update and delete are supported through `method-override`.
- Blog content is sanitized before being processed.

## Author

**Tweneboah**

## License

ISC
