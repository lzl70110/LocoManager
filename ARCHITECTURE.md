# LocoManager Architecture

## Overview
The solution follows a clean modular structure:
- Domain models in Data
- Business logic in Service
- Persistence through Repositories
- MVC UI in Web
- Localization and ViewModels in separate projects

## Projects

### GCommon
Shared enums, constants, permissions, and role definitions.

### LocoManager.Data
- DbContext
- EF entities
- Fluent configurations
- Migrations

### LocoManager.Repositories
- Repository interfaces
- Repository implementations

### LocoManager.Service
- Business services (repairs, locomotives, permissions, etc.)

### LocoManager.ViewModels
- View models for MVC pages

### LocoManager.Localizer
- SharedResource and .resx files for localization

### LocoManager.Web
- MVC UI
- Identity
- Controllers, Views
- Program.cs startup configuration

### Tests
- `LocoManager.Tests.Unit` — unit tests
- `LocoManager.Tests.Integration` — integration tests

## Layers 
Web  →  Service  →  Repositories  →  Data  →  GCommon
→  ViewModels    →  Localizer


