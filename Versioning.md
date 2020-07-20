# Versioning
This project tries to follow [Semantic Versioning](https://semver.org/) to prevent backwards incompatible changes.

## Creating a new release
Releases and a changelog can be found in the [Releases](https://github.com/PascalHonegger/HeyImIn/releases) section in GitHub. The current application version can be found in the following files:
* Backend: [WebApplication.csproj](https://github.com/PascalHonegger/HeyImIn/blob/DotNetCore/Backend/WebApplication/WebApplication.csproj)
* Frontend: [package.json](https://github.com/PascalHonegger/HeyImIn/blob/DotNetCore/Frontend/package.json)

## API Versioning
All backend API endpoints have an API version attached. This is meant to circumvent problems regarding browser caches or older progressive web app installations.