# Shipify — E-Commerce Web Application

Shipify is a full-stack e-commerce web application built during my internship at **CodeQuotient**. The project provides a complete shopping workflow with product management, user interactions, image uploads, email communication, and database-backed data management.

The application was developed using **Node.js, Express.js, EJS, MySQL, and related web technologies**, with cloud services used for database hosting and deployment.

## Features

* E-commerce product listing and browsing
* Dynamic product pages
* User-oriented shopping workflow
* Product image upload and management
* Server-side rendering using EJS
* MySQL database integration
* Email functionality using Mailjet
* File upload handling using Multer
* Cloud-hosted MySQL database using Aiven
* Web application deployment using Render
* RESTful backend architecture using Express.js

## Tech Stack

### Frontend

* HTML
* CSS
* JavaScript
* EJS

### Backend

* Node.js
* Express.js

### Database

* MySQL
* Aiven MySQL

### Additional Technologies

* Multer — file/image upload handling
* Mailjet — email services
* Render — application deployment

## Project Architecture

```text
User
  │
  ▼
Frontend (HTML / CSS / JavaScript / EJS)
  │
  ▼
Express.js Server
  │
  ├── Routes
  ├── Controllers / Application Logic
  ├── Multer
  └── Mailjet
  │
  ▼
MySQL Database
  │
  ▼
Aiven Cloud Database
```

## How It Works

1. Users interact with the e-commerce interface through dynamically rendered web pages.
2. Requests are sent to the Express.js backend.
3. The backend processes application logic and communicates with the MySQL database.
4. Product and other application data are retrieved from or stored in the database.
5. Multer handles required file/image uploads.
6. Mailjet is used for application email functionality.
7. The application is deployed online using Render.

## Installation & Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd Shipify
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root and add the required configuration:

```env
PORT=3000

DB_HOST=your_database_host
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_NAME=your_database_name

MAILJET_API_KEY=your_mailjet_api_key
MAILJET_SECRET_KEY=your_mailjet_secret_key
```

> Use the environment variable names required by the application's source code. Do not commit credentials or API keys to GitHub.

### 4. Start the application

```bash
npm start
```

The application will run locally at:

```text
http://localhost:3000
```

## Deployment

The application was deployed using **Render**, while the MySQL database was hosted through **Aiven**.

Deployment requires the appropriate environment variables and database configuration to be added to the hosting platform.

## What I Worked With

This project gave me practical experience with:

* Building a full-stack web application
* Backend development with Node.js and Express.js
* Server-side rendering with EJS
* Relational database management using MySQL
* Working with cloud-hosted databases
* Handling file uploads
* Integrating third-party email services
* Managing environment variables and application configuration
* Deploying a web application to the cloud

## Project Status

**Completed — August 2026**

Shipify was developed as part of my **CodeQuotient internship project**.

## By

**Jyotsana**

BCA Final-Year Student | Data Analytics | Python | SQL | Excel | Power BI
