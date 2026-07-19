# ⚡ QuickGPT

A modern AI-powered chat application built with React, Node.js, Express, and OpenAI/Groq APIs. QuickGPT offers a clean and responsive interface for interacting with AI models in real time while maintaining chat history using MongoDB.

---

## 🚀 Features

✨ **Modern UI:** Clean and intuitive chat interface built with React and Vite.

💬 **Real-Time AI Chat:** Generate intelligent responses instantly using OpenAI or Groq models.

📝 **Persistent Chat History:** Store and retrieve conversations using MongoDB.

🗂 **Thread Management:** Create, view, and delete chat sessions seamlessly.

⚡ **Fast Performance:** Powered by Vite for lightning-fast development and optimized builds.

📱 **Responsive Design:** Works smoothly across desktop and mobile devices.

---

# 🛠 Tech Stack

## Frontend

* **Framework:** React
* **Build Tool:** Vite
* **Styling:** CSS
* **State Management:** React Hooks
* **HTTP Requests:** Fetch API

## Backend

* **Runtime Environment:** Node.js
* **Framework:** Express.js
* **Database:** MongoDB
* **ODM:** Mongoose
* **AI Integration:** OpenAI API / Groq API

---

# 📂 Folder Structure

```bash
QuickGPT/
├── Backend/
│   ├── models/          # Mongoose schemas
│   ├── routes/          # Express API routes
│   ├── utils/           # AI integration logic
│   ├── server.js        # Backend entry point
│   ├── package.json
│   └── .env             # Environment variables
│
├── Frontend/
│   ├── public/          # Static assets
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── assets/      # Images and icons
│   │   ├── App.jsx      # Main application component
│   │   └── main.jsx     # Client entry point
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
└── README.md
```

---

# 🔑 Environment Variables

Create a `.env` file inside the `Backend` directory and add the following variables:

```env
# Database

MONGODB_URI=mongodb://127.0.0.1:27017/quickgpt

# AI API Key

GROQ_API_KEY=your_groq_api_key

# Server Port

PORT=8080
```

---

# ⚙️ Installation & Setup

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/QuickGPT.git

cd QuickGPT
```

---

## 2. Setup Backend

```bash
cd Backend

npm install
```

Create a `.env` file and add your API key and MongoDB URI.

Start the backend server:

```bash
nodemon server.js
```

---

## 3. Setup Frontend

```bash
cd ../Frontend

npm install

npm run dev
```

---

## 4. Open the Application

```text
http://localhost:5173
```

---

# 🔄 Project Flow

```text
User
   ↓

React Frontend
   ↓

Express Backend
   ↓

AI API (Groq / OpenAI)
   ↓

MongoDB Database
   ↓

Response to User
```

---

# 🔮 Future Improvements

* 🔐 User Authentication
* 🎙 Voice-to-Text Support
* 🌙 Dark / Light Theme Toggle
* 📂 Export Chat History
* 🤖 Multi-Model Support
* 🖼 AI Image Generation

---

# 🤝 Contribution

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/AmazingFeature
```

3. Commit your changes.

```bash
git commit -m "Add AmazingFeature"
```

4. Push to GitHub.

```bash
git push origin feature/AmazingFeature
```

5. Open a Pull Request.

---

# 📄 License

Distributed under the MIT License.

---

##  Created by Aditya Dubile
