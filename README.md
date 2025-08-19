# Bike E-Commerce – ASP.NET Core MVC

A full-stack e-commerce web app for bike products.

## 🚀 Tech Stack
- ASP.NET Core MVC (.NET 6/7), C#
- Entity Framework Core, SQL Server
- Bootstrap 5, JavaScript, jQuery Datatables
- ASP.NET Identity (Admin & Customer roles)

## 🔑 Features
- **Admin Panel**: Product, Category, Order & User Management (CRUD)
- **User Side**: Product listing, dynamic filters, cart, checkout, order confirmation
- **Security**: Role-based authentication & authorization
- **Responsive UI**: Built with Bootstrap 5 and Razor Views
- **Validation**: Client-side checks with JavaScript

## 🌐 Live Deployment (Plesk + MSSQL)
- Project published via Visual Studio → FTP (FileZilla)
- Database migrated from local to live MSSQL using SSMS
- Connection string configured in `appsettings.json` (placeholders in repo)
- Startup file configured on Plesk for smooth hosting

## ⚙️ Local Setup
1. Clone/download the repo & open solution in **Visual Studio 2022/2024**
2. Update `ConnectionStrings:DefaultConnection` in `appsettings.json`
3. Run EF Core migrations (`Update-Database`) to create DB
4. Run the app (IIS Express / Kestrel)
