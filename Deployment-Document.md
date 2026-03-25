# Deployment Document
## Release v1.1.1
### Download
The current release of the travel planning application can be downloaded [here](https://github.com/mualexander/CS690-ADayInTheLifeOfAva/releases/tag/v1_1_1
), under the "Assets" section.

There is a zip file with all of the files needed for this release if you choose not to clone and build from the repository.

### Run the application from archive

To run the application from the zip file, unzip the contents of the archive and from that directory, and on Windows run:
```
./TravelPlanner.Cli
```

## Getting Started
### Prerequisites
* .NET 10 SDK
* Windows / macOS / Linux

### Check install:
```
dotnet --version
```
### Build the project
From the solution root:
```
dotnet build
```

### Run the application
```
dotnet run --project TravelPlanner.Cli
```

### Data storage

The app stores data in:
```
data/trips.json
```

Created automatically on first run. It is safe to delete if you want a fresh start