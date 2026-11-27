# Requirement Management System

A Windows desktop app for tracking software requirements across projects: who owns them, which version they are at, and which other requirements they depend on. Built as a course project for an Agile Development module.

## Features

- **Projects**: create and edit projects that group requirements.
- **Requirements**: add requirements to a project with a name, version and open/done status. Created and updated dates are stored automatically.
- **Dependencies**: link a requirement to the requirements it depends on.
- **Users and roles**: manage users and assign roles to them (`user`, `user_role` tables).
- **Input validation**: models are checked with .NET data annotations before they are saved (`Presenter/ModelDataValidation.cs`).

## Architecture

The app uses the **Model-View-Presenter (MVP)** pattern with a repository layer:

```
View/            WinForms forms and view interfaces (IMainView, ...)
Presenter/       Presenters that connect views to repositories, plus validation
Model/           Plain data classes: Project, Requirement, Dependency, User
Repo-Database/   Repository interfaces and MySQL implementations
```

Views only talk to presenters, and presenters reach the data through repository interfaces (`IProjectRepo`, `IRequirementRepo`, ...). The views and the database can each change without the other changing. All queries use parameterised `MySqlCommand`s.

## Tech stack

C# · .NET Framework 4.7.2 · Windows Forms · MySQL (MySql.Data 8.3)

## Running it

1. Open `3.csproj` in Visual Studio and restore NuGet packages.
2. Start a local MySQL server and create a database named `ms` with the tables `project`, `requirement`, `dependencies`, `user` and `user_role`.
3. The connection string is in each class in `Repo-Database/` (local `root` user, empty password). Change it to match your MySQL setup.
4. Build and run.
