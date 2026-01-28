# 🏦 React-Redux Bank

A simple yet powerful **React + Redux Toolkit** demo application that simulates basic banking operations. This project is built to understand modern Redux patterns such as **slices, async thunks, store setup, and state management best practices**.

---

## 📌 Repository Description

> A learning-focused React + Redux Toolkit banking app featuring customer creation, deposits with currency conversion, withdrawals, loan management, and clean state management using slices and async actions.

---

## ✨ Features

- 👤 Create customer profile
- 💰 Deposit money (supports currency conversion to USD via API)
- 💸 Withdraw funds
- 🏦 Request and repay loans
- ⏳ Loading state during async operations
- 🧠 Built with modern Redux Toolkit patterns
- 🧩 Clean, modular feature-based structure

---

## 🛠️ Tech Stack

- **React** (Vite setup)
- **Redux Toolkit**
- **React-Redux**
- **JavaScript (ES6+)**
- External API: [Frankfurter Currency API]

---

## 📂 Project Structure

```
src/
├── features/
│   ├── accounts/
│   │   ├── AccountOperations.jsx
│   │   ├── BalanceDisplay.jsx
│   │   └── accountSlice.js
│   └── customers/
│       ├── CreateCustomer.jsx
│       ├── Customer.jsx
│       └── customerSlice.js
├── store.js
├── App.jsx
└── main.jsx
```

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/react-redux-bank.git
cd react-redux-bank
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start development server

```bash
npm run dev
```

---

## 🧠 What This Project Demonstrates

- Redux store setup using `configureStore`
- Creating slices using `createSlice`
- Using `prepare` callbacks in reducers
- Writing async logic using thunk-style action creators
- Global state access with `useSelector`
- Dispatching actions with `useDispatch`
- Managing UI loading state properly

---

## 📸 Screens (optional)

> You can add screenshots here later

---

## 📈 Future Improvements (optional ideas)

- Persist state using localStorage
- Add transaction history UI
- Add authentication
- Improve UI with Tailwind or CSS modules
- Add unit tests (Jest + RTL)

---

## 📄 License

This project is for learning purposes.

---

## 🙌 Acknowledgements

Built while learning modern Redux patterns and state management best practices.
