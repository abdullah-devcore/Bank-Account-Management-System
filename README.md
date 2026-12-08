# 🏦 SmartBank – Bank Account Management System

A Python-based banking management system built using Object-Oriented Programming (OOP) with a Streamlit web interface and JSON file storage.

---

## 🛠️ Tech Stack

- **Language:** Python
- **Frontend:** Streamlit
- **OOP:** Classes, Inheritance, Encapsulation, Abstraction, Polymorphism
- **Storage:** JSON files

---

## 📦 Features

### Week 1 – Account Management
- Create new customer accounts
- Generate unique account numbers
- View account details
- Update customer information

### Week 2 – Authentication System
- Customer registration and login
- Admin login
- Password verification
- Change password
- Logout functionality

### Week 3 – Banking Transactions
- Deposit money
- Withdraw money
- Check account balance
- Validate transaction amounts
- View personal transaction history
- Save transaction records

### Week 4 – Admin Dashboard & Reports
- View all registered accounts
- Search accounts by name or account number
- Activate or block accounts
- Display total customers
- Display total bank balance

---

## 📁 Project Structure

```
SmartBank/
├── app.py
├── requirements.txt
├── README.md
├── bank_system/
│   ├── __init__.py
│   ├── account_management.py
│   ├── authentication_system.py
│   ├── banking_transactions.py
│   └── admin_dashboard_reports.py
└── data/
    ├── customers.json
    ├── accounts.json
    ├── transactions.json
    └── admins.json
```

---

## ▶️ How to Run

1. **Clone the repository**
```bash
git clone https://github.com/abdullah-devcore/Bank-Account-Management-System.git
cd Bank-Account-Management-System
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Run the app**
```bash
streamlit run app.py
```

---

## 🔐 Default Admin Login

| Field    | Value      |
|----------|------------|
| Username | `admin`    |
| Password | `admin123` |

---

## 📌 Notes

- All data is stored in JSON files — no database required.
- Successful transactions are saved permanently and cannot be edited or deleted by customers.
- Scope is limited to the four feature blocks defined in the project plan.

---

## 👨‍💻 Developed For

OOP Lab Project — 4-Week Plan
