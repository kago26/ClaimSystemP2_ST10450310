# ClaimSystemP2_ST10450310
A comprehensive web-based claims management system built with ASP.NET Core MVC that handles insurance claims processing, user authentication, and document management with a secure file upload system.

Features
User Authentication & Authorization - Secure cookie-based login system

Claims Management - Full CRUD operations for insurance claims

Document Upload System - Secure file storage for claim documents

Database Integration - SQL Server with Entity Framework Core

Responsive Web Interface - MVC architecture with Razor views

Security - HTTPS enforcement and secure session management

Technology Stack
Backend: ASP.NET Core 6.0, Entity Framework Core

Database: Microsoft SQL Server

Authentication: Cookie-based Authentication

Frontend: Razor Views, HTML, CSS, JavaScript

Architecture: MVC Pattern, Repository Pattern with Services

Prerequisites
.NET 6.0 SDK or later

SQL Server (Express, LocalDB, or full version)

Web browser with JavaScript enabled
Usage Guide
For End Users
1. Accessing the System
Navigate to the application URL

You will be automatically redirected to login if not authenticated

Use your credentials to access the system

2. Managing Claims
Access the claims dashboard from the home page

Create new claims with relevant information

Upload supporting documents and evidence

View, edit, and track existing claims

3. File Management
Upload documents through the web interface

All files are securely stored in the uploads directory

System automatically creates the upload folder on first run

For Administrators
Manage user accounts and permissions

Monitor system usage and claim statistics

Maintain database and file system

Security Configuration
Authentication: Cookie-based with 24-hour session timeout

Authorization: Role-based access control (extendable)

HTTPS: Enforced in production environment

Error Handling: Custom error pages for production

File Security: Uploads stored outside web root with validation

Default Routes
Home Page: / or /Home/Index

Login Page: /Account/Login

Access Denied: /Account/AccessDenied

Claims Management: /Claims/*

API Services
The system uses a service layer architecture:

IClaimService interface for business logic abstraction

ClaimService implementation for claim operations

Dependency injection configured in Program.cs
Database Configuration
Entity Framework Core with SQL Server

DbContext registered as ApplicationDbContext

Connection string from configuration

File Upload System
Automatic creation of wwwroot/uploads directory

Static files served from wwwroot

Secure file handling through application logic

Development vs Production
Development: Detailed error pages, HTTP allowed

Production: Custom error pages, HTTPS enforcement, HSTS enabled

Troubleshooting
Common Issues
Database Connection Errors

Verify SQL Server is running

Check connection string in appsettings.json

Ensure database exists and is accessible

Authentication Problems

Clear browser cookies and cache

Verify user accounts exist in database

Check session timeout settings

File Upload Issues

Verify wwwroot/uploads directory exists

Check folder permissions

Validate file size and type restrictions

Migration Errors

Run dotnet ef migrations add InitialCreate

Then dotnet ef database update

Application Logs
Check application logs for:

Authentication and authorization events

Database operation errors

File upload failures

System exceptions

Support and Maintenance
Regular database backups recommended

Monitor disk space for uploads directory

Keep .NET runtime and SQL Server updated

Review application logs periodically

Compliance Notes
This system handles sensitive insurance claim data. Ensure compliance with:

Data protection regulations (GDPR, HIPAA, etc.)

Industry-specific compliance requirements

Organizational security policies

System Version: 1.0
Last Updated: 2024
Built With: ASP.NET Core 6.0, Entity Framework Core, SQL Server
