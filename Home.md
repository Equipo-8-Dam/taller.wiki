# Home

## Welcome to the Taller Wiki

This repository is designed to help developers work on Taller, a project developed by Equipo 8 DAM. Here, you'll find essential documentation to help you set up, use, and contribute to the project.

### Table of Contents

### Installation Guide

### Usage Guide

### Contributing

### API Documentation

### Troubleshooting & FAQs

## Installation Guide

### Prerequisites

Before installing, ensure you have the following installed:

[Dependency 1] (e.g., Node.js, Python, Java, etc.)

[Dependency 2] (e.g., Docker, PostgreSQL, etc.)

Any other necessary tools

### Installation Steps


1.Clone the repository:

git clone https://github.com/Equipo-8-Dam/taller.git
cd taller


2.Install dependencies:

[Installation command]  # Example: npm install or pip install -r requirements.txt


3.Set up environment variables (if needed):

Create a file.env in the folder backend ad add the next.

PORT=5000

DB_DIALECT=sqlite

DB_STORAGE=src/database.sqlite

DB_USERNAME=root

DB_PASSWORD=

DB_DATABASE=venta_vehiculos

DB_HOST=127.0.0.1


4. Run the application:

cd backend

npm install

Execute next comand to creat the database and apply the migration.

npx sequelize-cli dbmigrate

server should be runnig in port 5000 of your localhost.



### Running the Project

server should be runnig in port 5000 of your localhost.
After installation server should be runnig in port 5000 of your localhost.



## Contributing
Developed by:
 Ibone
 Guillermo
 David

We welcome contributions! Follow these steps to contribute:

### Steps to Contribute

Fork the repository.

Create a new branch:

git checkout -b feature-branch

Make your changes and commit:

git commit -m "Describe your changes"

Push your changes:

git push origin feature-branch

Create a Pull Request (PR) and describe your changes.



### Troubleshooting & FAQs

Common Issues

Issue 1: Installation Errors

Solution: Ensure all dependencies are installed and environment variables are correctly set.

Issue 2: Application Not Starting

Solution: Check logs using:

[Log command]  # Example: npm run logs or docker logs container_name

Issue 3: Database Connection Failed

Solution: Ensure the database is running and credentials in .env are correct.

For further questions, feel free to open an issue in the repository!

