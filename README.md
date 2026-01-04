# SauceDemo Cucumber BDD Automation

## Project Overview

This project is a BDD test automation framework built to automate the SauceDemo application using Selenium WebDriver, Java, and Cucumber.

The goal of the project is to validate a complete user journey:
- Login
- Product sorting
- Add and remove items from cart
- Checkout process
- Order confirmation

Cucumber is used to write readable test scenarios, while Selenium handles browser automation.

## Tools & Technologies

- Java
- Selenium WebDriver
- Cucumber (BDD)
- JUnit
- Maven
- Git & GitHub

## Test Coverage

The automated scenario verifies that a user can:
- Log in successfully
- Sort products (Low to High)
- Add and remove items from the cart
- Complete checkout
- See a confirmation message after order completion

## Project Structure
```
saucedemo-cucumber-bdd
│
├── .idea
├── .mvn
│
├── src
│   └── test
│       ├── java
│       │   ├── com.saucedemo
│       │   │   └── TestRunner.java
│       │   │
│       │   └── stepdefinitions
│       │       └── SauceDemoShopping.java
│       │
│       └── resources
│           └── features
│               └── sauceDemoShopping.feature
│
├── target
├── .gitignore
├── pom.xml
└── README.md
```

## How to Run the Tests

Make sure Java and Maven are installed, then run:
```bash
mvn clean test
```

## Author

**Olajide Abiodun**  
QA Automation Engineer  
GitHub: [https://github.com/olajideabiodun116](https://github.com/olajideabiodun116)