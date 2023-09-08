# Setups

## Angular Setup
### Edit Package JSON
Navigate to the `package.json` file which is located in the `ClientApp` Folder

In this file replace the line starting with `start:windows` with:
```
"start:windows": "ng serve --port 44410 --ssl --ssl-cert \"%APPDATA%\\ASP.NET\\https\\%npm_package_name%.pem\" --ssl-key \"%APPDATA%\\ASP.NET\\https\\%npm_package_name%.key\"",
```
then replace the line starting with `start:default` with:
```
"start:default": "ng serve --port 44410 --ssl --ssl-cert \"$HOME/.aspnet/https/${npm_package_name}.pem\" --ssl-key \"$HOME/.aspnet/https/${npm_package_name}.key\"",
```
This will allow the SPA to run.

### Get Run Script OS
Sometimes the `run-script-os` will be missing, to install this use the following commands:
```
npm config set strict-ssl false
npm install --save-dev run-script-os
npm config set strict-ssl true
```