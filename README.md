
# CyberLab

An object-oriented programming take on cybersecurity infrastructure simulaton, developed in C#. It focuses on Blue Team operations, network security, honeypots and threat detection and malware analysis.

## Project Goal

The goal is to create an interactive environment in which users can configure a simulated network, experiment with security mechanisms, observe security events and evaluate defensive decisions without interacting with real external systems.

The project also aims to demonstrate object-oriented programming, SOLID principles and software design patterns.

### Prerequisites

- .NET 10.0 SDK

## Technology Stack

| Technology | Purpose |
| --- | --- |
| C# / .NET 8 | Application logic and runtime |
| Avalonia UI | Cross-platform desktop interface |
| MVVM | Separation of presentation and application logic |
| xUnit | Automated testing |
| JSON | Planned scenario and configuration storage |
| Git / GitHub | Version control |
| WSL / VS Code | Development environment |

### Installation

```bash
git clone https://github.com/AsteerD/Cyber-lab.git
cd Cyber-lab
dotnet restore
dotnet build
```

### Running the Application

Console application:

```bash
dotnet run --project CyberLab.Console
```

Desktop application:

```bash
dotnet run --project CyberLab.Desktop
```

Running tests:

```bash
dotnet test
```
