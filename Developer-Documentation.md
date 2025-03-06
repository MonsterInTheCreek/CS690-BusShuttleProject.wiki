This document is about how to replicate the development environment for this project.
(Copying this verbatim from class - not really a public project, per se, just example for learning.)

### SDK's & Tools
* Install .NET SDK Version 8 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in your Linux distro.
* Install Git from the official page [GIT](https://git-scm.com/) or through pages in your Linux distro.

### Clone the repository in your local:
* Run the following command to clone it in your local
    * `git clone https://github.com/MonsterInTheCreek/CS690-BusShuttleProject.git`

### Testing
* CD into the solution folder
    * `cd BusShuttleProject`
* Run the test command
    * `dotnet test`
If you can see the tests passing, you successfully have the development environment.

### Running
* Go inside the project directory
    * `cd BusShuttleProject` CD into solution
    * `cd BusShuttle` CD into project
    * `dotnet run`

### Development
The repository is protected so you cannot directly commit to the main branch.  Please follow the steps to contribute to the project:
* Create a branch
* Do your changes
* Test locally and make sure that they pass
* Commit/push your branch
* Create a pull request

### Making a release
* Inside the solution directory
    * `dotnet publish`
    * Copy/paste `stops.txt` file to the publish folder noted in the output of the command.
    * `zip -r BusShuttleProject.zip *` to create the zip file of the executables.
* Create a new release in GitHub with the appropriate version number and notes.