# Full-Stack Authentication System

<div align="center">
  <p>A full-featured authentication system built with the latest web technologies.</p>

  
  ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
  ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
  ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
  ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=json-web-tokens&logoColor=white)

</div>

---

## ✨ Features

-   **User Authentication**:
    -   [x] User Signup with input validation
    -   [x] User Login with JWT and API integration
    -   [x] User Logout
-   **Password Management**:
    -   [x] Forgot Password functionality
    -   [x] Reset Password with email verification
-   **User Profile**:
    -   [x] Protected Profile pages
    -   [x] User profile updates
-   **Email Verification**: 
    - [x] Email verification via token
-   **Modern Tech Stack**:
    -   [x] Next.js 13+ App Router
    -   [x] TypeScript for type safety
    -   [x] Tailwind CSS for modern and responsive UI
    -   [x] Axios for HTTP requests
    -   [x] React Hot Toast for notifications

---

## ➡️ Getting Started

### Prerequisites

-   Node.js (v18.x or higher)
-   npm or yarn
-   MongoDB instance (local or cloud)

### 1. Clone the Repository

```bash
# This step is already done if you are reading this :)
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Configure Environment Variables

Create a `.env` file in the root of the project and add the following variables:

```
# MongoDB Connection String
MONGODB_URI=your_mongodb_connection_string

# JWT Secret Key
JWT_SECRET=your_super_secret_jwt_key

# Application Domain
DOMAIN=http://localhost:3000

# SMTP Configuration for Nodemailer (using Mailtrap for testing)
SMTP_HOST=sandbox.smtp.mailtrap.io
SMTP_PORT=2525
SMTP_USER=your_mailtrap_username
SMTP_PASS=your_mailtrap_password
```

**Note:** You can also use other email services like Gmail, SendGrid, etc. by updating the SMTP configuration.

### 4. Run the Development Server

```bash
npm run dev
```

Your application should now be running at [http://localhost:3000](http://localhost:3000).

---

## 🛠️ Tech Stack

-   **Framework**: [Next.js](https://nextjs.org/)
-   **Language**: [TypeScript](https://www.typescriptlang.org/)
-   **Styling**: [Tailwind CSS](https://tailwindcss.com/)
-   **Database**: [MongoDB](https://www.mongodb.com/) with [Mongoose](https://mongoosejs.com/)
-   **Authentication**: [JWT (JSON Web Tokens)](https://jwt.io/)
-   **API Communication**: [Axios](https://axios-http.com/)
-   **Notifications**: [React Hot Toast](https://react-hot-toast.com/)
-   **Email**: [Nodemailer](https://nodemailer.com/)

---

## 📁 Directory Structure

```
.env                # Environment variables
next.config.ts      # Next.js configuration
package.json        # Project dependencies
src/
|-- app/
|   |-- api/        # API routes
|   |-- (pages)/    # Next.js pages
|-- components/     # React components
|-- helpers/        # Helper functions
|-- models/         # Mongoose models
|-- styles/         # Global styles
middleware.ts       # Middleware for protected routes
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to open an issue or submit a pull request.

---

## 📝 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Khalid Saifullah**

-   **GitHub**: [@ks9128](https://github.com/ks9128)
-   **LinkedIn**: [Khalid Saifullah](https://www.linkedin.com/in/khalidsaifullah-ks/)
