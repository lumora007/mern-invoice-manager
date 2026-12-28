# MERN Invoice Manager

A full-stack invoicing app built on MongoDB, Express, React and Node. Users sign up, manage customers, create and edit invoices, and print or save invoices as PDFs.

**Live demo:** https://invoice-manager-mern.netlify.app/signin
Demo login: `testinvoiceapp@gmail.com` / `PASSword_90`

## Features

- **Accounts**: sign up, email verification, sign in with JWT, and forgot/reset password with emails sent through SendGrid.
- **Customers**: create, view, edit and delete.
- **Invoices**: create and edit with line items and dates (react-datepicker), list all invoices, view reports, and print or save to PDF (react-to-print).
- **Dashboard** with a sidebar to move between sections.

## Project layout

```
client/   React 17 app (React Router v5, Bootstrap 5, axios)
server/   Express API (Mongoose, Joi validation, bcrypt, JWT)
```

### API

| Route | Methods |
|---|---|
| `/api/auth` | `POST`: sign in, returns a JWT |
| `/api/users` | `POST`: sign up · `GET /me` |
| `/api/customers` | `GET` · `POST` · `GET/PUT/DELETE /:id` |
| `/api/invoices` | `GET` · `POST` · `GET/PUT/DELETE /:id` |
| `/api/forgot-password` · `/api/reset-password` | `POST` |

Protected routes expect the token in the `x-auth-token` header.

## Run locally

**Server**

```bash
cd server
npm install
```

Create `server/.env`:

```
MONGODB_URL=mongodb+srv://...
JWT_KEY=a-long-random-secret
SENDGRID_API_KEY=SG.xxxx
PORT=3000
```

```bash
npm start
```

**Client**

```bash
cd client
npm install
npm start
```

Point the client at your API in [`client/src/config.json`](client/src/config.json).
