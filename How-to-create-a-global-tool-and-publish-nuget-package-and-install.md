
### Create a global tool and Install


**To create a console app under dotnet 6/7**
- `dotnet new console -o MigrationClassGenerator`

**To use the commandLine package install**

- `dotnet add package System.CommandLine --prerelease` or
- `NuGet\Install-Package System.CommandLine -Version 2.0.0-beta4.22272.1`

***Go to Your .Csporj, Add this***


`````````
    <PackAsTool>true</PackAsTool>
    <ToolCommandName>migrate-mongo</ToolCommandName>
    <PackageId>MigrationClassGenerator</PackageId>
    <Version>0.0.1</Version>
    <Authors>Atiqur-Himel</Authors>
    <Company>Selise</Company>
    <PackageDescription>This package will create a specific class which is used for as migration file</PackageDescription>
    <RepositoryUrl>https://github.com/Md-Atiqur-Rahman/MigrationClassGenerator</RepositoryUrl>
    <Title>Migration Class Creator</Title>

`````````

***Now create Package by this command***

   - `dotnet pack ` or 
   - `dotnet pack --configuration Release`

  ***To Install global tool***

  Now check your Nuget Package where is located,By this Location you can install and test your Global tools without publishing your package.

   - `dotnet tool install --global --add-source ./nupkg MigrationClassGenerator` or
   - `dotnet tool install --global --add-source ./bin/debug MigrationClassGenerator` or
   - `dotnet tool install --global --add-source ./bin/Release MigrationClassGenerator`

***To get final output to your own command***

   - `migrate-mongo --create <classname>`

 ***Uninstall global tool***

 - `dotnet tool uninstall --global MigrationClassGenerator`

### Publish your Nuget package into Git hub
	  
	   - //Create a nuget.config file in your solution
   
        <?xml version="1.0" encoding="utf-8" ?>
    <configuration>
      <packageSources>
        <clear />
        <add key="github" value="https://nuget.pkg.github.com/<UserName>/index.json" />
      </packageSources>
      <packageSourceCredentials>
        <github>
          <add key="Username" value="<UserName>" />
          <add key="ClearTextPassword" value="<TOKEN>" />
        </github>
      </packageSourceCredentials>
    </configuration>
     

You must replace:
-   `<USERNAME>`  with the name of your personal account on GitHub.
-   `<TOKEN>`  with your personal access token (classic).

***Push***

 - `dotnet nuget push "bin/debug/MigrationClassGenerator.0.0.1.nupkg" --source "github"` or
 - `dotnet nuget push "bin/Debug/MigrationClassGenerator.0.0.1.nupkg" -k <TOKEN> -s https://nuget.pkg.github.com/<USERNAME>/index.json`

Now you can check on your Github repository


### To Download this Package
- Now add your Package settings-->**Tools**>**Manager Nuget Manage for solution**>**Settings**> **Add button** >**Name** and **source** > **Update**
 
 - `Name : Migrate`
 - `Source: https://nuget.pkg.github.com/<USERNAME>/index.json`

 ***Adding then  pop  up dialogue will come***
  - `userName - <USERNAME>`
  - `Password - <TOKEN>`

   or this shortcut help you 

 ` - dotnet nuget add source https://nuget.pkg.github.com/<USERNAME>/index.json --name <NAME> --username <USERNAME> --password <PAT>`
 
### Add this code into csproj

    <ItemGroup>
        <DotNetCliToolReference Include="MigrationClassGenerator" Version="0.0.1" />
      </ItemGroup>


### Install Package

 - `dotnet restore`
 - `dotnet tool install --global MigrationClassGenerator`

  or 

 - `dotnet tool install -g MigrationClassGenerator --version 1.0.0`

 ### To get Final output

 - `migrate-mongo --create <classname>`

 ### Uninstall Pckage
 - `dotnet tool uninstall --global MigrationClassGenerator`
 


### Reference:
- Commandline- https://learn.microsoft.com/en-us/dotnet/standard/commandline/get-started-tutorial

- Global tool - https://learn.microsoft.com/en-us/dotnet/core/tools/global-tools

- Publish a package - https://learn.microsoft.com/en-us/nuget/quickstart/create-and-publish-a-package-using-the-dotnet-cli

- Youtube - https://www.youtube.com/watch?v=Ik9O954AlsE

- ChatGPT