# 💱 Currency Converter – React App

A modern and responsive **Currency Converter** built using **React**, **Vite**, and **Tailwind CSS**.  
This application allows users to convert amounts between different currencies in real time using live exchange rates.

---

## 🚀 Live Features

- Convert between multiple currencies (USD, INR, EUR, GBP, etc.)
- Real-time exchange rates via public currency API
- Swap currencies instantly
- Clean, responsive UI with modern design
- Built using reusable components and custom hooks

---

## 🛠️ Tech Stack

- **React** (Functional Components & Hooks)
- **Vite** (Fast development & build tool)
- **Tailwind CSS** (Styling)
- **JavaScript (ES6+)**
- **Public Currency API** (Exchange rate data)

---

## 📂 Project Structure


currency-converter-react/
├── src/
│ ├── components/
│ │ └── InputBox.jsx
│ ├── hooks/
│ │ └── useCurrencyInfo.js
│ ├── App.jsx
│ └── main.jsx
├── public/
├── package.json
├── vite.config.js
└── README.md


---

## ⚙️ How It Works

1. User enters an amount and selects a **From** currency
2. Selects a **To** currency
3. On clicking **Convert**, the app:
   - Fetches live exchange rates
   - Calculates the converted amount
   - Displays the result instantly

---

## ▶️ Run Locally

### 1️⃣ Clone the repository
bash
git clone https://github.com/AyushGokani/currency-converter-react.git
2️⃣ Navigate to the project
cd currency-converter-react
3️⃣ Install dependencies
npm install
4️⃣ Start the development server
npm run dev

Open your browser at:

http://localhost:5173
🧠 Key Learnings

Working with custom React hooks

Handling async API data

Managing controlled inputs

Debugging real-world React state issues

Building reusable UI components

📌 Future Improvements

Add loading & error states

Add currency flags

Persist last selected currencies

Deploy live (Netlify / Vercel)

👤 Author

Ayush Gokani

GitHub: https://github.com/AyushGokani

LinkedIn: https://www.linkedin.com/in/ayush-gokani-aa31b623a/
