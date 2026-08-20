# AI-Ment — AI-Powered Career Guidance Platform

AI-Ment is an AI-powered career guidance platform designed to help students and job seekers improve their careers through personalized recommendations, interview preparation, and smart resume building.

The platform combines **Next.js, MongoDB, Clerk Authentication, and Google Gemini AI** to provide an interactive and personalized career assistance experience.

### Live🔗: https://ai-ment.vercel.app/

---

## 🚀 Features

- 🤖 AI-powered career guidance
- 🎯 AI-powered personalized future skill recommendations
- 📝 AI-powered resume creation
- 💬 AI-generated interview questions and answers
- 📊 Career-related insights and suggestions
- 🔐 Secure authentication with Clerk
- 👤 User profile management
- 📱 Responsive and modern UI
- 🗄️ MongoDB database integration

---

## 🛠️ Tech Stack

### Frontend

- Next.js
- React.js
- JavaScript
- Tailwind CSS

### Backend

- Next.js API Routes
- Node.js
- MongoDB
- Mongoose

### AI & Authentication & External Integration

- Google Gemini AI
- Clerk Authentication
- Inngest

### Tools

- Git & GitHub
- VS Code
- Postman

---

## ⚙️ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/AI-Ment.git
```

### 2. Navigate to the Project
```bash
cd AI-Ment
```

### 3. Install dependencies
```bash
npm install || npm i
```

### 4. Configure Environment Variables
Create a .env.local or .env file in the root directory:
```bash
MONGODB_URI=your_mongodb_connection_string

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

NEXT_PUBLIC_CLERK_SIGN_IN_URL=your_signin_route
NEXT_PUBLIC_CLERK_SIGN_UP_URL=your_sign-up_route
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=after_signin_goto_which_route
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=after_signup_goto_which_route

GEMINI_API_KEY=your_gemini_api_key
```
Never commit your .env.local file or expose API keys publicly.

### 5. Run the Development server
```bash
npm run dev
```
Open the application in your browser:
```bash
http://localhost:3000
```

## 👨‍💻 Author

### Ansh Parmar

Computer Science Graduate | Full-Stack Developer

Interested in building modern web applications, AI-powered products, and scalable software solutions.


## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
