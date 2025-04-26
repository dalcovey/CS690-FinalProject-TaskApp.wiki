This document provides instruction on how to download and use the application.

## SDKs and Tools
- Install .NET 8 on your environment, can be downloaded [here](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks)
- Install Git, can be downloaded [here](https://git-scm.com/)

## Clone the Repository
- Run this command to clone the repo locally:
  - `git clone https://github.com/dalcovey/CS690-FinalProject-TaskApp`

## Testing (will be implemented in v2)
- CD into the solution directory
  - `cd TaskAppSolution`
- Run the test command
  - `dotnet test`

Passing tests will indicate that the environment has been setup correctly!

## Run the Application
- Navigate to the project directory
  - `cd TaskAppSolution` change directory to solution
  - `cd TaskApp` change directory to project 
  - `dotnet run`

## Exit the Application
- Enter `exit` at any point in the application to return to the previous menu.
- Entering `exit` at the main menu will exit the application completely.

## Development
The repository is protected so that the main branch cannot be committed to directly. Follow these steps to contribute:
1. Create a branch with your changes
2. Test locally
3. Commit your branch and create a pull request

## Make a Release
- Run `dotnet publish` in the solution directory
- CD to the `Release/net8.0` directory then run `zip -r TaskApp.zip *` to create a zip with the .dll's
- Create a new release in GitHub with new versioning and release notes.