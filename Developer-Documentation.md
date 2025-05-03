This document is about how to replicate the development environment for this project.

## SDKs and Tools
* Install .NET SDK Version 8 [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) 
* Install Git  [GIT](https://git-scm.com/) 

## Testing
Move inside the directory `cd InvoiceTracker`
Run test command `dotnet test`

## Running
* Move inside the directory `cd InvoiceTracker`
* Run test command `dotnet run`

## Development
* Main branch is protected. If you would like to contribute to the project, please create a separate branch and create a pull request after testing.

## Making a release
* Move inside the directory `cd InvoiceTracker`
   * `dotnet publish`
   * Move inside the bin `cd ./bin/Release/net8.0`
   * Zip the file with `zip -r InvoiceTracker.zip *`
* Create a new release in GitHub with the appropriate version number and notes
 