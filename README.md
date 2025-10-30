MySQL Database CRUD Operations
A Python application for performing CRUD (Create, Read, Update, Delete) operations on a MySQL database with a command-line interface.

Features
Insert Records: Add new records to the database

View Records: Display all records in a formatted table

Update Records: Modify existing records by field

Delete Records: Remove records from the database

User-Friendly Interface: Simple menu-driven command-line interface

Prerequisites
Before running this application, ensure you have the following installed:

Python 3.x

MySQL Server

Required Python packages (install using pip):

bash
pip install mysql-connector-python
pip install tabulate
Database Setup
Create a MySQL database named dummy

Create a table called datas with the following structure:

sql
CREATE TABLE datas (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    address VARCHAR(255),
    contact VARCHAR(15),
    mail VARCHAR(100)
);
Configuration
Update the database connection details in the code:

python
con = mysql.connector.connect(
    host="localhost", 
    user="root", 
    password="Rithvik12345", 
    database="dummy"
)
Change the password and other connection parameters as needed for your MySQL setup.

Usage
Run the script and choose from the following options:

Insert Record: Add a new record by entering:

Name

Age

Address

Contact

Email

Select Record: View all records in a formatted table using the tabulate library with various table formats available.

Update Record: Modify existing records by selecting which field to update:

Name (1)

Age (2)

Address (3)

Contact (4)

Email (5)

Delete Record: Remove a record by specifying its ID.

Exit: Quit the application.

Table Formats
The application uses the tabulate library with the following table format options (currently using "presto"):

github - GitHub flavored markdown

grid - grid format

presto - Presto CLI style

Code Structure
insert(): Handles adding new records

select(): Displays all records

update(): Modifies existing records

delete(): Removes records

Main loop: Provides the user interface

Security Note
For production use, consider:

Using environment variables for database credentials

Implementing input validation and sanitization

Using parameterized queries (already implemented) to prevent SQL injection

Error Handling
The application includes basic error handling for database operations and user input validation.

Dependencies
mysql-connector-python: MySQL database connector for Python

tabulate: Library for formatting tabular data in Python

License
This project is open source and available under the MIT License.

