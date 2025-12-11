# Meatload (for web)
A web version of the simple inventory management system that I made as a project for a programming class in college.
This project was created for educational purposes and demonstrates CRUD operations, database modeling, stored procedures, and role-based navigation in WebForms.
College Project – Equipo 6

MeatLoad is a web-based management system built with ASP.NET WebForms (VB.NET) and a SQL Server backend.
It was developed as the final project for Unidad 3 – Programación 3, focusing on CRUD operations, stored procedures, and role-based access control.

The system simulates the internal operations of a butcher shop, allowing management of:

🧾 Sales (Ventas)

🛒 Purchases (Compras)

💼 Users & Roles (Usuarios)

🥩 Meat Cuts (Cortes)

📦 Meat Boxes (Cajas de Carne)

📚 Access Logs (RegistroAccesos)

✨ Features
🔐 Login System

User authentication with username and password

Automatic logging of every access

Redirects depending on role: admin or user

👤 User Management

Admins can:

Add, modify, delete, and consult users

View full user lists in a GridView

Users can:

Consult specific user information only

🛒 Purchase Management

Full CRUD operations

Validations:

Maximum 300kg per purchase

Date cannot be earlier than 7 days from the current date

Stores provider, cost, quantity, and meat type

💸 Sales Management

CRUD operations with automatic stock deduction from CajasDeCarne

Special rule:
On day 15, if fewer than 20 sales, apply a 10% discount to prices

Includes:

Total income calculator

Daily sales counter

🥩 Meat Cuts (Cortes)

CRUD for cuts

Reports:

Best-selling meat cut

Kilos sold vs. kilos purchased

📦 Meat Boxes (Cajas de Carne)

CRUD operations

Updated automatically when sales are registered

📝 Access History

Logs every login event

Admins can:

Add

Modify

Delete

Query specific access logs

🗄️ Database Structure

The system uses a SQL Server database named:

Supercarneslacalzada
Main tables

Usuarios

Cortes

Compras

Ventas

CajasDeCarne

RegistroAccesos

Stored Procedures

Every CRUD action is executed through stored procedures, including:

AgregarUsuario, ModificarUsuario, EliminarUsuario, ConsultaUsuario

AgregarVenta, ModificarVenta, EliminarVenta, ConsultaVenta

AgregarCompra, ModificarCompra, EliminarCompra, ConsultaCompra

AgregarCortes, ModificarCortes, EliminarCortes, ConsultaCortes

AgregarCaja, ModificarCaja, EliminarCaja, ConsultaCaja

AgregarRegistro, ModificarRegistro, EliminarRegistro, ConsultaRegistro

🧱 Technologies Used
Technology	Purpose
ASP.NET WebForms (VB.NET)	Backend & UI
SQL Server	Database engine
Stored Procedures	Business logic & CRUD
Master Pages	Reusable layout
GridView + SqlDataAdapter	Data listing
▶️ How to Run

Clone the repo

git clone https://github.com/your-username/MeatLoad.git


Open in Visual Studio

Restore the database

Use the SQL scripts from the repository

Update the connection string

Server=YOUR-SERVER-NAME; Database=Supercarneslacalzada; Integrated Security=True;


Run with IIS Express
