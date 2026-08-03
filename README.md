# SIT725 5.1P — Books Catalog (MVC)

A minimal read-only Books API and client built using the MVC (Model-View-Controller) architecture, following the structure introduced in the Week 5 prac.

## Overview

This project demonstrates the MVC pattern using:

- **Model** — `services/books.service.js` stores the book data in memory and provides access functions.
- **Controller** — `controllers/books.controller.js` handles requests and sends responses.
- **Routes** — `routes/books.routes.js` maps URLs to controller functions (no logic here).
- **View/Client** — `public/index.html` fetches book data and renders it in the browser.

Built with **Node.js**, **Express**, and **vanilla HTML/CSS/JS** — no frameworks or UI libraries.

## Project Structure

```
sit725-5.1p/
├── services/
│   └── books.service.js
├── controllers/
│   └── books.controller.js
├── routes/
│   └── books.routes.js
├── public/
│   └── index.html
├── server.js
├── package.json
└── README.md
```

## Book Fields

| Field    | Type   |
|----------|--------|
| id       | string |
| title    | string |
| author   | string |
| year     | number |
| genre    | string |
| summary  | string |

## API Endpoints

| Method | Endpoint          | Description              |
|--------|-------------------|--------------------------|
| GET    | `/api/books`      | Returns all books        |
| GET    | `/api/books/:id`  | Returns a single book by ID |

Example:
```
GET /api/books/b1
```

## Getting Started

### 1. Install dependencies
```bash
npm install
```

### 2. Run the server
```bash
npm start
```

### 3. Open in browser
- Web client: [http://localhost:3000](http://localhost:3000)
- API (all books): [http://localhost:3000/api/books](http://localhost:3000/api/books)
- API (single book): [http://localhost:3000/api/books/b1](http://localhost:3000/api/books/b1)

## Tech Stack

- Node.js
- Express.js
- Vanilla HTML/CSS/JavaScript (no frameworks)

## Author

Yousuf — Master of IT, Deakin University (SIT725: Applied Software Engineering)
