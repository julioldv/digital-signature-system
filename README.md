# Digital Signature System

Academic web application developed to manage PDF documents, cryptographic key pairs, and digital signatures.

## Overview

This project was developed as an academic integration project for Computer Engineering. The system allows users to upload PDF documents, generate cryptographic key pairs, digitally sign documents, verify signatures, and check file integrity using hashes.

The goal of the project was to apply web development, database design, authentication, file management, and basic cryptographic concepts in a practical web application.

## Features

* User authentication
* PDF document upload and management
* Public/private key pair generation
* Digital signature creation and verification
* Document integrity verification using hashes
* Signature tracking by user and document
* Protected views for authenticated users

## Technologies

* PHP
* Laravel
* MySQL
* Blade
* Tailwind CSS
* OpenSSL
* Git

## What I learned

* Building a web application using the MVC pattern
* Managing authentication and protected routes
* Designing relational database tables for users, documents, keys, and signatures
* Handling file uploads and downloads
* Applying digital signature and hash verification concepts
* Organizing controllers, models, migrations, and views in Laravel

## Project status

Academic project completed as a first functional version. Future improvements could include a more polished user interface, better error handling, stronger key management, and a more detailed audit/history system.

This application was developed for educational purposes to explore digital signatures, document integrity, and cryptographic concepts.

It has not undergone a comprehensive security audit and is not intended for production use or the management of sensitive documents.



## Getting started

### Prerequisites

- PHP 8.2 or a compatible newer version
- Composer
- Node.js and npm
- MySQL
- PHP OpenSSL and PDO MySQL extensions
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/julioldv/digital-signature-system.git
cd digital-signature-system
```

Install dependencies:

```bash
composer install
npm install
```

Create the environment configuration:

```bash
cp .env.example .env
php artisan key:generate
```

Create an empty MySQL database and configure the
following variables in `.env`:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=digital_signature_system
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

Run the database migrations:

```bash
php artisan migrate
```

Start the Laravel development server:

```bash
php artisan serve
```

In a separate terminal, start Vite:

```bash
npm run dev
```

Open http://localhost:8000 in your browser.