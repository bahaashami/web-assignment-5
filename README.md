# web-assignment-5   


# Backend Project

## Description
This is a simple backend application using Express and Sequelize.

The project has two models:
- Author
- Book

Each author can have many books, and each book belongs to one author.

The project supports basic CRUD operations (Create, Read, Update, Delete).

---

## Setup

1. Install dependencies:
npm install

2. Run migrations:
npx sequelize-cli db:migrate

---

## Run the project

npm run dev

The server will run on:
http://localhost:3000

---

## API Endpoints

### Authors
- POST /authors
- GET /authors
- GET /authors/:id
- PUT /authors/:id
- DELETE /authors/:id

### Books
- POST /books
- GET /books
- GET /books/:id
- PUT /books/:id
- DELETE /books/:id

---

## Notes
This project uses SQLite database and Sequelize ORM.
