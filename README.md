# Selenium Automation Testing – Ndosi Website

---

## 📌 ABOUT THE PROJECT

This repository contains my first practical **Selenium WebDriver automation testing project**, developed as part of my journey into Software Test Automation.

I am currently attending a Test Automation Bootcamp, where the second month focused on Selenium fundamentals and the core principles of web automation. After completing the second month of training and earning my certificate of completion, I started putting the concepts I had learned into practice through this project.

The project focuses on automating a user journey on the **Ndosi Web Application**, covering everything from logging into the application to navigating through the website and placing an order.

This project represents my first hands-on implementation of Selenium automation and demonstrates how I have applied the theoretical concepts learned during my training.

---

## 🎯 PROJECT OVERVIEW

The main objective is to automate a basic user purchasing journey while exploring the structure and organization of a Selenium automation framework.

**Automated scenarios include:**

- User login using valid credentials.
- Navigating through the application.
- Interacting with different web elements.
- Completing the purchase flow.
- Placing an order.

---

## 📂 PROJECT STRUCTURE

The project follows a structured approach using the **Page Object Model (POM)**, with separate packages for page classes, test cases, test data, utilities and reporting.

![Project Structure](https://github.com/user-attachments/assets/7f891c0e-3c70-4a12-84a0-bcaaf30e8df8)

---

## ⚙️ FRAMEWORK & CONCEPTS IMPLEMENTED

### 1. Page Object Model (POM)

Implemented the Page Object Model design pattern to organize the automation framework. Page classes contain the web elements and interactions associated with different pages, helping separate page functionality from test execution.

### 2. Web Elements & Locators

Worked with Selenium WebElements and different locator strategies to identify and interact with elements on the application.

### 3. Excel Test Data Management

Used **Apache POI** to read test data from an Excel spreadsheet (`TestData.xlsx`), particularly user login credentials, instead of hardcoding the data directly into test methods.

### 4. Screenshots

Implemented screenshot functionality to capture images during test execution, providing visual evidence of test activities and assisting with debugging.

### 5. WebDriverWait

Applied explicit waits using `WebDriverWait` to handle synchronization and ensure that elements are ready for interaction before executing actions.

### 6. TestNG

Explored TestNG features, including:

- Test method priorities.
- Test dependencies.
- Organizing and executing test cases.

### 7. Test Reporting

Created an initial reporting structure using **Extent Reports**. Report configuration and integration are still in progress.

---

## 💡 WHAT THIS PROJECT DEMONSTRATES

Through this project, I have gained practical exposure to:

- Building and organizing a Selenium automation testing project.
- Applying the Page Object Model design pattern.
- Automating login and purchasing workflows.
- Managing external test data using Excel.
- Working with Selenium WebElements and locators.
- Handling synchronization using explicit waits.
- Capturing screenshots during test execution.
- Managing test execution using TestNG priorities and dependencies.
- Exploring external test reporting with Extent Reports.

---

## 🛠️ TECHNOLOGIES AND TOOLS

| Technology | Purpose |
|:---|:---|
| **Java** | Programming language used for automation scripts. |
| **Selenium WebDriver** | Browser automation and interaction with web elements. |
| **TestNG** | Test execution, priorities and test dependencies. |
| **Maven** | Project and dependency management. |
| **Apache POI** | Reading test data from Excel spreadsheets. |
| **Extent Reports** | External test reporting (configuration in progress). |
| **IntelliJ IDEA** | Development environment. |
| **Git & GitHub** | Version control and project management. |

---

## 🙌 ACKNOWLEDGMENTS

This project was developed as part of my learning experience through the **Ndosi Test Automation Bootcamp**.

It represents the practical application of the Selenium fundamentals covered during my second month of training and the beginning of my journey towards becoming a **Software Test Automation Engineer**.

**One project at a time. One concept at a time. Always learning!**
