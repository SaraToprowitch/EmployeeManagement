# Employee Management System

A full-stack application for managing employees and their roles.

## Features
- Add, view, edit and delete employees
- Assign roles to employees and manage the list of roles
- Export the employee list to Excel

## Tech stack
- **Client:** React 18, Redux, Material UI, React Hook Form, Yup, Axios
- **Server:** ASP.NET Core Web API (.NET 7), Entity Framework Core, AutoMapper, Swagger
- **Database:** SQL Server (LocalDB)
- **Structure:** separate API, Core, Data and Service layers

## Run it
Server, from `EmployeeManagment-App/EmployeeManagement`:
```bash
dotnet ef database update --project EmployeeManagement.Data --startup-project EmployeeManagement.Api
dotnet run --project EmployeeManagement.Api --launch-profile https
```
Client, from `EmployeeManagment-App/Employee-management.Client`:
```bash
npm install
npm start
```
The client expects the API at `https://localhost:7094`.
