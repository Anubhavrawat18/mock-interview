# 🧠 HireOn – AI Interview Platform

**HireOn** is an AI-powered interview application that helps users prepare for real-world interviews. It allows users to create, take, and review AI-conducted interviews with real-time feedback, analytics, and voice interaction.

Built with:

- ⚛️ **React / Next.js** – Frontend
- 🔥 **Firebase Firestore** – Database
- 🔐 **Auth.js (Clerk)** – Authentication
- 🧩 **Node.js** – Backend
- 🤖 **Gemini API** – AI question generation and feedback
- 🎙️ **Google APIs** – Voice input/output

---

## 🚀 Features

- Create and take mock interviews powered by AI
- Voice-based Q&A sessions using Gemini API
- Real-time feedback and performance analytics
- Secure authentication and user session management
- Dashboard for tracking interview history and progress

---

## 🧩 Tech Stack

| Layer          | Technology                   |
| -------------- | ---------------------------- |
| Frontend       | React + Vite                 |
| Backend        | Node.js                      |
| Database       | Firebase Firestore           |
| Authentication | Clerk (Auth.js)              |
| AI             | Gemini API                   |
| Hosting        | Firebase / Vercel (optional) |

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/hireon.git
cd hireon
2. Install Dependencies
bash
Copy code
npm install
3. Configure Environment Variables
Create a .env file in the project root and add the following:

bash
Copy code
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_KEY=your_firebase_auth_key
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
VITE_GEMINI_API_KEY=your_gemini_api_key
⚠️ Make sure you never commit your .env file to version control.

4. Run the Development Server
bash
Copy code
npm run dev
Your app will be available at:
👉 http://localhost:5173

5. Build for Production
bash
Copy code
npm run build
To preview the production build:

bash
Copy code
npm run preview
🧠 How to Use HireOn
Sign In / Sign Up using your Clerk account.

Create a New Interview – choose topic and difficulty.

Start Interview – the AI will ask questions using voice.

Respond verbally or via text.

Receive Feedback instantly after completion.

View Analytics on your dashboard to track performance trends.

🧰 Troubleshooting
Make sure all .env variables are correctly set.

If Firebase authentication fails, check if your API keys are enabled for the correct domain.

If Gemini API doesn’t respond, verify your API quota and key permissions.
```
