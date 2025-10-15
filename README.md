<h1 align="center">🏙️ Municipal Reporter MVC 🛠️</h1>

<div align="center">

![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8.0-blue?style=for-the-badge&logo=dotnet)
![C#](https://img.shields.io/badge/C%23-12.0-purple?style=for-the-badge&logo=csharp)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.0-blueviolet?style=for-the-badge&logo=bootstrap)
![JSON](https://img.shields.io/badge/JSON-compact-orange?style=for-the-badge&logo=json)

<h3>Empowering Communities with Issue Reporting & Real-Time Chat 💬</h3>

</div>

---

# MunicipalReporterMvc (ASP.NET Core MVC, .NET 8)

## Overview
A simple MVC app to Report Issues (Task 2). Implements a custom Issue data structure stored in a List<Issue>, supports attachments, and includes a Low Data Mode (low-bandwidth engagement strategy).

## Requirements
- .NET 8 SDK
- Visual Studio 2022+ or `dotnet` CLI
- Run on Windows (or any OS that supports .NET 8)

## How to run (Visual Studio)
1. Open the solution in Visual Studio.
2. Build the solution.
3. Run (F5). The app will open in the browser.

## How to run (CLI)
1. `dotnet restore`
2. `dotnet build`
3. `dotnet run` (from project folder)

## Usage
- **Home Page**: main menu links (Report Issues, Community Chat). Events and Status are disabled (coming soon).

- **Report Issues**:
  - Fill **Location**, **Category**, **Description**.
  - Optionally attach files.  
  - If **Low Data Mode** is checked:
    - Attachments are disabled (to save bandwidth).
    - The issue is still stored in-memory and exported as a compact JSON.
    - Compact reports only keep the essential fields.
  - If **Low Data Mode** is unchecked:
    - Attachments are saved to `wwwroot/uploads` (max 3 MB per file).
    - A full report is exported with attachments.
  - After submission, the app always writes a compact minified JSON to `wwwroot/issues-compact.json`.
  - A system message is also sent to the Community Chat notifying all users of the new issue.

- **Community Chat**:
  - Requires login (register or log in with a username/password).
  - Shows sample starter messages from Alice, Bob, and Charlie.
  - Users can send new messages and reply to existing ones.
  - Messages are stored in-memory (via `MessageLinkedList`) for the duration of the session.
  - Issues reported via the Report Issues form also appear here as system messages.

- **View Reports**:
  - All issues (including those in low data mode) can be viewed at `/Issue/List`.
  - The **Compare Reports** page (`/Issue/Compare`) shows a size comparison:
    - **Full Reports** = issues with attachments.
    - **Compressed Reports** = low data mode issues without attachments.
  - The page calculates and displays the total storage saved by using Low Data Mode.
