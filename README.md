# TypeScript CRUD API

A simple CRUD API built with TypeScript, Express, Sequelize, and MySQL.

## Tech Stack

- TypeScript
- Node.js
- Express
- Sequelize
- MySQL
- Joi
- bcryptjs
- JSON Web Token package installed for future auth work

## Requirements

Before running the project, make sure you have:

- Node.js installed
- npm installed
- MySQL installed and running locally

## Install Dependencies

Clone the project and install all required packages:

```bash
npm install
```

This will generate the `node_modules/` folder from `package.json` and `package-lock.json`.

## Project Configuration

This project reads database settings from `config.json`.

1. Create a local config file by copying the example:

```bash
copy config.example.json config.json
```

2. Open `config.json` and update the values for your local MySQL setup:

```json
{
  "database": {
    "host": "localhost",
    "port": 3306,
    "user": "root",
    "password": "root",
    "database": "typescript_crud_api"
  },
  "jwtSecret": "replace-with-your-own-secret"
}
```

## How Database Setup Works

When the app starts:

- it connects to MySQL using the credentials in `config.json`
- it creates the database if it does not already exist
- it initializes the Sequelize models
- it syncs the tables automatically

That means you do not need to manually create the database first, but MySQL itself must already be running.

## Available Scripts

### Run in development

```bash
npm run start:dev
```

Runs the server directly from TypeScript using `ts-node` and restarts on changes with `nodemon`.

### Build the project

```bash
npm run build
```

Compiles TypeScript from `src/` into JavaScript in `dist/`.

### Run the compiled build

```bash
npm start
```

Starts the compiled server from `dist/server.js`.

## Recommended First-Time Setup

If you are running the project for the first time:

```bash
npm install
copy config.example.json config.json
npm run start:dev
```

## API Base URL

By default the server runs on:

```text
http://localhost:4000
```

## Main API Routes

Base route:

```text
/users
```

Available endpoints:

- `GET /users` - get all users
- `GET /users/:id` - get one user by id
- `POST /users` - create a user
- `PUT /users/:id` - update a user
- `DELETE /users/:id` - delete a user

## Example Create Request

```http
POST /users
Content-Type: application/json

{
  "title": "Mr",
  "firstName": "John",
  "lastName": "Doe",
  "role": "User",
  "email": "john@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}
```

## How To Test The Project

### Current status

The `package.json` file includes this script:

```bash
npm test
```

But the project currently does not contain an actual test file inside `tests/`, so automated tests are not set up yet.

### How to test manually

You can still test the API manually by:

1. Starting the server:

```bash
npm run start:dev
```

2. Using one of these tools:

- Postman
- Insomnia
- Thunder Client in VS Code
- `curl`

3. Sending requests to `http://localhost:4000/users`

### Example manual checks

- Create a user with `POST /users`
- Fetch all users with `GET /users`
- Fetch one user with `GET /users/1`
- Update a user with `PUT /users/1`
- Delete a user with `DELETE /users/1`

## Visual Folder Structure

```text
typescript-crud-api/
|-- src/
|   |-- server.ts
|   |-- _helpers/
|   |   |-- db.ts
|   |   `-- role.ts
|   |-- _middleware/
|   |   |-- errorHandler.ts
|   |   `-- validateRequest.ts
|   `-- users/
|       |-- user.model.ts
|       |-- user.service.ts
|       `-- users.controller.ts
|-- tests/
|-- dist/
|-- config.example.json
|-- config.json
|-- package.json
|-- package-lock.json
|-- tsconfig.json
`-- README.md
```

## Folder And File Explanation

### `src/`

Main application source code written in TypeScript.

### `src/server.ts`

Application entry point. It:

- creates the Express app
- registers middleware
- mounts the `/users` routes
- initializes the database
- starts the server

### `src/_helpers/db.ts`

Database bootstrap logic. It:

- reads `config.json`
- connects to MySQL
- creates the database if missing
- initializes Sequelize
- syncs models to tables

### `src/_helpers/role.ts`

Contains the allowed user role values.

### `src/_middleware/validateRequest.ts`

Runs Joi schema validation for incoming request bodies.

### `src/_middleware/errorHandler.ts`

Central error handler that formats validation, not found, and server errors into JSON responses.

### `src/users/users.controller.ts`

Defines the `/users` routes and validation schemas.

### `src/users/user.service.ts`

Contains business logic for:

- fetching users
- creating users
- updating users
- deleting users
- hashing passwords before saving

### `src/users/user.model.ts`

Defines the Sequelize `User` model and table structure.

### `tests/`

Reserved for automated tests. It is currently empty.

### `dist/`

Generated JavaScript output after running `npm run build`.

### `config.example.json`

Safe example configuration for sharing the project with other developers.

### `config.json`

Local runtime configuration for your machine. This file should stay private and is ignored by Git.

## Notes

- `dist/` is generated, so rebuild it whenever source files change and you want a fresh production build.
- `config.json` contains local secrets and should not be uploaded to GitHub.
- The project currently focuses on user CRUD. JWT is configured as a dependency, but authentication routes are not implemented yet.
"# typescript-crud-api" 
