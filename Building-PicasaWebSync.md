I use IntelliJ, so can't comment on other IDEs.

1. Import the project.
2. Sync Maven 
3. Edit the configurations to run it.
4. In the project settings, add a new artefact. Choose 'copy to output and link with manifest' for the dependent Jars.
5. Download the Appbundler from https://java.net/projects/appbundler and put it in a folder called 'lib' in the project folder.
6. Right-click Build.xml and add as an Ant task.

Build the project, the artefacts and run the Ant task, and it'll give you a .app file that can be run on OSX.