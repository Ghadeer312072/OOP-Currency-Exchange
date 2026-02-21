# 💱 Currency Exchange – Standalone Console Application

A **C++ console application** for managing and converting between multiple currencies.

All data is stored in a plain text file (`Currencies.txt`), and the program provides an intuitive menu to:

- List currencies
- Search currencies
- Update exchange rates
- Perform currency conversions

---

## 🚀 Features

### 📋 List All Currencies
View a formatted table containing:
- Country
- ISO Code
- Currency Name
- Exchange Rate (relative to 1 USD)

---

### 🔎 Find a Currency
Search by:
- Currency code (e.g., `EUR`)
- Country name (case-insensitive)

---

### ✏️ Update Exchange Rate
- Modify the exchange rate of an existing currency.
- The rate represents **how many units of that currency equal 1 USD**.
- Updates are automatically saved to file.

---

### 🧮 Currency Calculator
Convert an amount from one currency to another using **USD as the base currency**.

---

### 💾 Persistent Storage
All currencies are stored in:
Currencies.txt
The file updates automatically when rates change.

---

### 🛡 Input Validation
All user inputs are validated to prevent:
- Crashes
- Invalid values
- Incorrect calculations

---

# 📁 Project Structure
```
Currency Exchange/
│
├── Header Files/
│ ├── core/
│ │ └── clsCurrency.h
│ │
│ ├── lib/
│ │ ├── clsDate.h
│ │ ├── clsInputValidate.h
│ │ ├── clsString.h
│ │ └── clsUtil.h
│ │
│ ├── screens/
│ │ ├── clsCurrencyCalculatorScreen.h
│ │ ├── clsCurrencyMainScreen.h
│ │ ├── clsFindCurrencyScreen.h
│ │ ├── clsListCurrenciesScreen.h
│ │ ├── clsScreen.h
│ │ └── clsUpdateCurrencyScreen.h
│ │
│ └── (other headers if needed)
│
├── Source Files/
│ └── Currency Exchange.cpp
│
├── Resource Files/
├── External Dependencies/
└── Currencies.txt
```
## 🖥 Usage
```
When launching the program, the main menu appears:

Currency Exchange Menue
[1] List Currencies.
[2] Find Currency.
[3] Update Currency.
[4] Currency Calculator.
[5] Main Menue.

Enter Option Between [1 to 5]?
```
---

### 1️⃣ List Currencies

Displays a formatted table of all currencies in `Currencies.txt`.

---

### 2️⃣ Find Currency

Search by:

- Code (USD, EUR)
- Country (United States, Germany)

If found, shows:

- Country
- Code
- Name
- Rate

---

### 3️⃣ Update Currency Rate

- Enter currency code
- Current data is displayed
- Confirm update
- Enter new exchange rate
- Rate is saved automatically

---

### 4️⃣ Currency Calculator

- Enter source currency code
- Enter target currency code
- Enter amount

**Conversion process:**

1. Source → USD
2. USD → Target (if target ≠ USD)

You can repeat calculations or return to menu.

---

### 5️⃣ Main Menue

Returns to main menu or exits program.

---

## 📄 Data File Format (`Currencies.txt`)

Each record uses delimiter:
### Format:`Country#//#Code#//#Name#//#Rate`

### Example:
`United States#//#USD#//#Dollar#//#1`
`Eurozone#//#EUR#//#Euro#//#1.18`
`United Kingdom#//#GBP#//#Pound#//#1.38`
- **Rate** = value of 1 USD in that currency
- **USD rate** = always `1`

### Example:
- 1 USD = 1.18 EUR
- 1 EUR = 1 / 1.18 USD
