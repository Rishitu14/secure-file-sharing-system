# Secure File Sharing System

A secure cloud-based file sharing application built with the **MERN Stack** that enables encrypted file storage, controlled sharing, and role-based access management.

The application uses **hybrid encryption (AES-256-GCM + RSA-OAEP)** to ensure files remain encrypted during storage and transmission while allowing secure sharing between authorized users.

---

## Features

- User registration and JWT authentication
- Secure file upload and download
- End-to-end hybrid encryption (AES-256-GCM + RSA-OAEP)
- Role-Based Access Control (RBAC)
- Per-file Access Control Lists (ACL)
- Secure file sharing between users
- MongoDB GridFS storage for large files
- Password-protected private keys
- Browser-side decryption using WebCrypto API
- Rate limiting, Helmet, CORS, and request validation

---

## Tech Stack

### Frontend
- React
- TypeScript
- Vite
- WebCrypto API

### Backend
- Node.js
- Express.js
- TypeScript
- MongoDB + GridFS
- JWT Authentication
- Joi Validation

### Security
- AES-256-GCM
- RSA-OAEP
- PBKDF2
- JWT
- Role-Based Access Control (RBAC)

---

## Project Structure

```
Secure-File-Sharing-System
│
├── backend
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── security
│   ├── storage
│   └── tests
│
└── frontend
    ├── api
    ├── components
    ├── contexts
    ├── hooks
    ├── lib
    └── App.tsx
```

---

## How It Works

1. Users register and receive an RSA key pair.
2. The private key is encrypted using the user's password before storage.
3. Every uploaded file is encrypted with a unique AES-256 key.
4. The AES key is encrypted separately for every authorized user using RSA-OAEP.
5. Files remain encrypted in MongoDB GridFS.
6. Only authorized users can decrypt files locally within the browser.

---

## Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/secure-file-sharing-system.git
cd secure-file-sharing-system
```

### Backend

```bash
cd backend
npm install
cp env.example .env
npm run dev
```

### Frontend

```bash
cd frontend
npm install
echo "VITE_API_BASE_URL=http://localhost:4000" > .env
npm run dev
```

---

## Environment Variables

Backend:

```
MONGO_URI=
JWT_SECRET=
JWT_EXPIRES_IN=
KEY_WRAP_SECRET=
PORT=
CORS_ORIGIN=
```

Frontend:

```
VITE_API_BASE_URL=http://localhost:4000
```

---

## Testing

Backend

```bash
npm test
```

Frontend

```bash
npm run build
```

---

## Security Highlights

- AES-256-GCM encryption for file data
- RSA-OAEP encrypted file keys
- Password-derived encryption for private keys (PBKDF2)
- JWT-based authentication
- Role-Based Access Control (RBAC)
- Per-file Access Control Lists (ACL)
- Helmet security headers
- Joi input validation
- API rate limiting
- Secure browser-side decryption using WebCrypto

---

## Future Improvements

- Audit logging
- Email notifications
- File expiration links
- Multi-factor authentication
- WebAuthn support
- Activity history
- Automated UI testing

---

## Author

Developed as part of a college project and maintained as an independent portfolio project.