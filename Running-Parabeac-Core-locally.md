### What You'll need
You'll need the following tools to run Parabeac Core, as well as a text editor or IDE of your choice (we recommend Visual Studio Code with the Dart and Flutter Extensions)
* Git
* Dart 
    - Install latest version (If using Visual Studio Code simply install the Dart Extension)
* Flutter Latest version
    - Install latest version (If using Visual Studio Code simply install the Dart Extension)
* Docker
    - You don't need to have a Docker account but Docker does need to be running
### Running PBCore
Follow these steps in order to run PBCore on your local environment:
1. Clone PBCore repo in order to get the code on your machine
2. Make sure you have docker running
3. Within your terminal navigate to the sketch-to-svg folder within the Parabeac Core root directory. From here run `docker build -t sketch .`
4. Within the same sketch-to-svg directory run `docker run -p 5555:8081 -d sketch` 
 > :warning: **Steps 3 and 4 create a docker container in the background, we know this is not ideal and are working to remove this currently. To remove the docker instance run `docker ps` to identify the container Id and then `docker kill <containerId>` to remove it. Please see the Docker docs for more details.**
3. If you have any plugins make sure to put the plugins in the plugin folder
4. In your terminal move to the root PBCore directory and run:
``` bash
 $dart parabeac.dart -p <Absolute Path To Design File> -n <ProjectName> 
```

And your done! Keep an eye on the terminal and your flutter project should ready to use in only a few moments. 