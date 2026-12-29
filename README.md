### SHIFT BALANCE ##
Computer science thesis project.

## Overview
ShiftBalance is a .NET 8 web application designed to assist in managing and balancing work shifts efficiently.
The tool aims to optimize shift assignments using linear programming optimization, ensuring fair distribution of work hours among employees.
Automatically assigns shifts to employees based on predefined criteria to ensure balanced workloads, generates a .xlsx file with the full schedule using either a matrix algoritm or linear programming optimization.

For the linear programming optimization I used Google OR-TOOLS library: https://developers.google.com/optimization/install/dotnet

## Project structure
![immagine](https://github.com/user-attachments/assets/acce360e-51e5-4447-8ddd-f252be34e7a6)

## The problem

Every working day needs one person to open and one to close. Weekends and national holidays need two people on call. The schedule also has to respect vacations, give people rest after weekend on-call duty, and take into account how many shifts each person has already worked.

## The two solvers

**Matrix solver.** A custom algorithm that assigns openings, closings and on-call duty in rotation, pairing a senior and a junior for on-call. It then swaps shifts to resolve conflicts with vacations and rest days. It includes Italian national holidays, with Easter Monday calculated for each year.

**CP-SAT solver.** A constraint programming model built with [Google OR-Tools](https://developers.google.com/optimization):

- each shift has exactly one employee
- an employee works at most one shift a day
- nobody works while on vacation
- weekend on-call duty is followed by rest

The objective favours employees who have worked fewer openings, closings and on-call shifts in the past.

## Getting started

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) and PostgreSQL. Run the application on your own machine: the Excel file is saved and opened on the computer that hosts it.

1. Clone the repository.

   ```bash
   git clone https://github.com/Sebaspiss/ShiftBalance.git
   cd ShiftBalance/ShiftBalance
   ```

2. Create a PostgreSQL database called `ShiftBalance`. Connect to it and run the table section of `Database_create_script.sql` (from `-- TABELLE --` onwards).

3. Load the sample data from `psql`, in this order:

   ```
   \copy "Employee" FROM 'EmployeeData.csv' WITH (FORMAT csv)
   \copy "EmployeeVacations" FROM 'EmployeeVacationsData.csv' WITH (FORMAT csv)
   ```

4. Set your credentials in `ShiftBalance.MVC/appsettings.json`, under `ConnectionStrings:DefaultConnection`.

5. Create a folder called `ShiftBalance` inside your Documents folder. Schedules are saved there.

6. Start the application and open http://localhost:5206.

   ```bash
   dotnet run --project ShiftBalance.MVC
   ```

On the Shift page, select the employees and the dates, then generate the schedule from the Matrix Solver or CP-SAT Solver tab.
