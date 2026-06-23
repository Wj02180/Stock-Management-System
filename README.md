# 📦 Stock Management System (SMS) 🏪

## 📋 Overview 💡
This project is a comprehensive Stock Management System (SMS) developed in Java. The main objective of the system is to accurately track and manage inventory on a continual basis for a retail shop. While the foundational requirement was to manage refrigerators and TVs, the application has been extended to support additional product types and features an interactive Graphical User Interface (GUI).

## ✨ Features 🚀
* **👋 Welcome Interface:** Displays a welcoming launch screen, the current date and time, and the names of the group members.
* **👤 User Identification:** Prompts the user to enter their full name and dynamically generates a unique user ID based on their input.
* **➕ Product Addition:** Allows users to add various types of products to the inventory through an intuitive, interactive menu.
* **📦 Stock Operations:** Provides robust functions to instantly add stock, deduct stock, and permanently discontinue a product line.
* **📊 Inventory View:** Displays the current products in the system along with their specific details, specifications, and calculated inventory value.
* **🛡️ Exception Handling:** Includes strict error handling for invalid input formats, ensuring numerical inputs for prices and quantities are valid.
* **🖥️ Graphical User Interface (GUI):** Features a modern JavaFX-based user interface enhanced with custom CSS styling.

## 🏗️ Object-Oriented Design & Class Hierarchy 🗂️
The system is built using strong object-oriented design principles, including single responsibility, inheritance, and encapsulation. 

* **🏷️ Product (Abstract Class):** The base class containing common fields like name, price, quantity, item number, and status. 
* **❄️ Refrigerator:** A subclass of `Product` that stores specific details like door design, color, and capacity.
* **📺 TV:** A subclass of `Product` that stores details such as screen type, resolution, and display size.
* **♨️ Oven (Extension):** A subclass of `Product` that stores oven type, timer type, and capacity.
* **🌀 Fan (Extension):** A subclass of `Product` that stores fan type and the number of blades.
* **☕ CoffeeMachine (Extension):** A subclass of `Product` that stores machine type, water tank capacity, and whether it features a built-in grinder.
* **🧑‍💼 UserInfo:** A dedicated class that manages the user's name and generates a unique user ID.
* **⚙️ StockManagement:** The main application class that controls the flow of the SMS, displays the JavaFX GUI, and manages the array of products.

## 💻 Tech Stack 🛠️
* **Language:** Java
* **GUI Framework:** JavaFX
* **Styling:** CSS (`styles.css`)
* **IDE:** Eclipse IDE (as recommended by the assignment guidelines)

## 👨‍💻 Contributors 👥
This project was developed collaboratively by Group 86. 
* 🎓 Owi Wilson
* 🎓 Tan Cheng Lock
* 🎓 Ng Wei Jie
* 🎓 Yee Hao Zhe
