# Developer Documentation

Welcome to the developer documentation for Sniffr! This page will help you get started with contributing, understanding the codebase, and setting up your local development environment.


## Project Overview
This application is used to manage the important aspects of a user's pets. Medications, vaccines, vet visits, and reminders can be tracked by using Sniffr.

## Tech Stack
This application was developed with the C# standard library and the Spectre.Console .NET library

## Getting Started

To get started, first clone the repository into a local folder using your terminal
```
git clone https://github.com/andrewmyton/CS690-FinalProject-Sniffr
```

Using your code editor, install the Spectre.Console library into the project
```
> dotnet add package Spectre.Console
> dotnet add package Spectre.Console.Cli
```

After that you will need to reference the Spectre.Console and Spectre.Console.Cli namespaces. Once that is done, you can start using all the available features.
```
using Spectre.Console;

public static class Program
{
    public static void Main(string[] args)
    {
        AnsiConsole.Markup("[underline red]Hello[/] World!");
    }
}
```

## Contributing
If you want to contribute, create your own branch and start developing!
```
git checkout -b feature/your-feature-name
```
