# Simple PHP E-Commerce Application Setup (macOS/LAMP)

This project is a basic demonstration of deploying a PHP-based e-commerce web application connected to a MariaDB database. 

It was originally designed for CentOS/RHEL Linux servers, but this repository contains the adapted instructions and setup for a local **macOS development environment** using **Homebrew**.

## Tech Stack
*   **OS:** macOS (acting as the Linux layer)
*   **Web Server:** Apache (`httpd` via Homebrew)
*   **Database:** MariaDB 
*   **Backend:** PHP

---

##  Deployment & Configuration Guide (macOS)

### 1. Pre-Requisites
Ensure you have [Homebrew](https://brew.sh/) installed. Install the required LAMP packages:
```bash
brew install httpd mariadb php
brew services start httpd
brew services start mariadb


# BrewCommerce Project Board

This board is used to track the development and deployment of the BrewCommerce application.

## Tech Stack
*   **OS:** macOS (Homebrew)
*   **Web Server:** Apache (`httpd`)
*   **Database:** MariaDB
*   **Backend:** PHP

## Setup Summary
The application is deployed locally. The database (`ecomdb`) is populated using a SQL script, and the PHP backend connects using credentials stored in a secure `.env` file. 

## To-Do List
- [ ] Initialize LAMP stack on macOS
- [ ] Create and populate MariaDB database
- [ ] Configure Apache to read `.env` and route PHP
- [ ] Push initial code to GitHub
- [ ] Add e-commerce product UI
