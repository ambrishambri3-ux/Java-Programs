<div align="center">

# 🚗 Car Rental System

A simple console-based **Car Rental Management System** built in Java — rent cars, return them, track active rentals, and auto-generate payment receipts, all from an interactive CLI menu.

![Java](https://img.shields.io/badge/Java-8%2B-orange?style=flat-square&logo=openjdk&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-CLI-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

</div>

---

## 📋 Table of Contents

- [Features](#-features)
- [Project Structure](#-project-structure)
- [Class Overview](#-class-overview)
- [Requirements](#-requirements)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Sample Fleet](#-sample-fleet)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## ✨ Features

<table>
<tr>
<td width="50%">

**🚙 Rent a Car**
Browse available cars, pick one, choose the rental duration, and confirm the booking.

**↩️ Return a Car**
Mark a rented car as returned and archive it into rental history.

</td>
<td width="50%">

**📊 View Active Rentals**
See every car currently rented out, along with customer details.

**🧾 Payment Receipts**
Auto-calculates the total cost and prints a clean, formatted receipt.

</td>
</tr>
</table>

---

## 🗂 Project Structure

```
Car Rental System/
├── Car.java              # Car entity: details, availability, and pricing logic
├── Customer.java         # Customer entity: ID and name
├── Rental.java           # Represents a single rental transaction (car + customer + days)
├── Payment.java          # Calculates cost and generates a payment receipt
└── CarRentalSystem.java  # Core system logic and interactive console menu (entry point)
```

---

## 🧩 Class Overview

| Class | Responsibility |
|:---|:---|
| `Car` | Stores car details (ID, brand, model, price/day) and tracks availability |
| `Customer` | Stores customer ID and name |
| `Rental` | Links a `Car` and `Customer` together for a given number of rental days |
| `Payment` | Computes the rental cost and prints a formatted receipt |
| `CarRentalSystem` | Manages the fleet, customers, and rentals; runs the console menu |

---

## ⚙️ Requirements

- Java Development Kit (JDK) 8 or higher

---

## 🚀 Getting Started

**1. Clone the repository**
```bash
git clone https://github.com/ambrishambri3-ux/Java-Programs.git
cd Java-Programs
```

**2. Compile the source files**
```bash
javac *.java
```

**3. Run the application**
```bash
java CarRentalSystem
```

---

## 🖥 Usage

On launch, you'll see an interactive menu:

```
==== CAR RENTAL SYSTEM ====
1. Rent a Car
2. Return a Car
3. View Active Rentals
4. View Completed Rental History
5. Exit
```

Enter the number for your desired action and follow the prompts (name, car ID, rental days, payment mode, etc.).

---

## 🚘 Sample Fleet

<div align="center">

| Car ID | Brand | Model | Price / Day |
|:---:|:---:|:---:|:---:|
| C001 | Toyota | Camry | ₹90.00 |
| C002 | Honda | Civic | ₹80.00 |
| C003 | Ford | Focus | ₹70.00 |

</div>

---

## 🔮 Future Improvements

- [ ] Persist data using a database or file storage instead of in-memory lists
- [ ] Add input validation and error handling for edge cases
- [ ] Support car categories, discounts, and late-return fees
- [ ] Build a GUI or web front-end

---

## 📄 License

<div align="center">

This project is open source and available for personal or educational use.

**Made with ☕ and Java**

</div>
