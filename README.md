 # 📦 Inventory Management System

A simple **Java Console-Based Inventory Management System** that helps manage products, update stock, track inventory transactions, and search products efficiently. This project demonstrates the use of **Object-Oriented Programming (OOP)**, Java Collections, and menu-driven programming.

---

## ✨ Features

- ➕ Add New Products
- 📋 View All Products
- 📥 Stock In (Increase Product Quantity)
- 📤 Stock Out (Decrease Product Quantity)
- 📝 View Transaction History
- 🔍 Search Products by ID
- 📊 Inventory Management Using HashMap
- 📑 Transaction Tracking

---

## 🛠️ Technologies Used

- Java
- Object-Oriented Programming (OOP)
- HashMap
- ArrayList
- Scanner Class
- Java Collections Framework

---

## 📂 Project Structure

```
InventoryManagementSystem.java
│
├── InventoryManagementSystem
│   ├── Main Menu
│   ├── Add Product
│   ├── View Products
│   ├── Stock In
│   ├── Stock Out
│   ├── Search Product
│   └── View Transactions
│
├── Product Class
└── Transaction Class
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/inventory-management-system.git
```

### 2. Navigate to the Project

```bash
cd inventory-management-system
```

### 3. Compile the Program

```bash
javac InventoryManagementSystem.java
```

### 4. Run the Program

```bash
java InventoryManagementSystem
```

---

## 📋 Main Menu

```
===== Inventory Management System =====

1. Add Product
2. View Products
3. Stock In
4. Stock Out
5. View Transactions
6. Search Product
7. Exit
```

---

## 📖 Features Overview

### ➕ Add Product

Add a new product by entering:

- Product ID
- Product Name
- Quantity
- Price

### 📋 View Products

Displays all available products along with:

- Product ID
- Product Name
- Quantity
- Price

### 📥 Stock In

Increase the quantity of an existing product.

### 📤 Stock Out

Reduce product quantity while preventing stock from becoming negative.

### 📝 Transaction History

Every stock update is recorded with:

- Transaction ID
- Transaction Type (Stock In / Stock Out)
- Product ID
- Product Name
- Quantity

### 🔍 Search Product

Search for a product quickly using its Product ID.

---

## 🧱 OOP Concepts Used

- Classes & Objects
- Constructors
- Encapsulation
- Static Members
- Method Organization
- Object Composition

---

## 📊 Data Structures Used

| Data Structure | Purpose |
|---------------|---------|
| `HashMap<Integer, Product>` | Stores inventory for fast product lookup |
| `ArrayList<Transaction>` | Stores transaction history |
| `Scanner` | Handles user input |

---

## 💻 Example Output

```
===== Inventory Management System =====

1. Add Product
2. View Products
3. Stock In
4. Stock Out
5. View Transactions
6. Search Product
7. Exit

Enter Your Choice: 1

Enter Product ID: 101
Enter Product Name: Laptop
Enter Quantity: 10
Enter Price: 55000

Product Added Successfully!
```

---

## 🔮 Future Enhancements

- 🗑️ Delete Product
- ✏️ Update Product Details
- 💾 File Handling for Data Persistence
- 🗄️ MySQL Database Integration
- 🔐 User Authentication
- 📉 Low Stock Alerts
- 📈 Inventory Reports
- 📅 Date & Time in Transactions
- 🔎 Search by Product Name
- 🖥️ GUI using Java Swing or JavaFX

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**MADHVENDRA PANDEY** 
