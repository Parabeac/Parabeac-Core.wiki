The Parabeac-Core development team uses [Visual Studio Code](https://code.visualstudio.com/) to develop. This tutorial will show you how to set up a debug environment on Visual Studio Code to test and develop Parabeac-Core. 

# Extensions
The following Visual Studio Code extensions are used for developing and debugging Parabeac-Core
## Required extensions
* [Dart](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) - This extension provides editing tools for writing Dart code, as well as the necessary debugger that makes testing code easier.
* [Flutter](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) - This extension provides editing tools for Flutter code, including Widget inspectors and editors, and a debugger for running the generated code by Parabeac-Core. Installing this extension will also install the Dart extension mentioned above.

## Recommended extensions
These extensions are not mandatory to debug Parabeac-Core but are recommended if you wish to contribute to Parabeac-Core.
* [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - This extension makes using Git much easier. It provides tools to help visualize file changes, see commits, push to repos, inspect file history, among many other great tools, all without having to use the terminal.

# Setting up the environment and running Parabeac-core
The following steps assume you have already cloned the Parabeac-Core repository along with the Sketch Asset Converter (SAC) submodule. For a guide on how to do that, please click [here](https://github.com/Parabeac/Parabeac-Core).
1. In the Parabeac-Core root directory, create a directory named `TestingSketch`. This directory will contain any Sketch files you want to store and test. This directory is in Parabeac-Core's .gitignore file, preventing accidental committing of sketch files. 
1. ***Creating a launch.json file***

    Click on the ***debug*** icon ![](https://user-images.githubusercontent.com/42812006/107864026-d3b2a180-6e15-11eb-8f30-5f5bb1df6097.png). You should see the following:
![](https://user-images.githubusercontent.com/42812006/107864052-15dbe300-6e16-11eb-9d1f-23c605926479.png)

    Click on ***create a launch.json file***. If prompted to select your environment, be sure to select ***Dart & Flutter***. This should open up ***launch.json*** created in a directory named ***.vscode***

    The launch.json file should look something like this:
![](https://user-images.githubusercontent.com/42812006/107864291-19706980-6e18-11eb-85f2-a04cbee2e9f6.png)

    ---

    Alternatively, if you already have a launch.json you may also see an image similar to this:
![](https://user-images.githubusercontent.com/42812006/107864152-eaa5c380-6e16-11eb-8e30-6e47a441d584.png)

    If this is the case, click on the ***gear*** icon ![](https://user-images.githubusercontent.com/42812006/107864240-6d2e8300-6e17-11eb-81bb-0f5b58577463.png) to open launch.json, select `Add Configuration...` ![Add Configuration...](https://user-images.githubusercontent.com/42812006/107864263-b088f180-6e17-11eb-9269-19cada24fc88.png) and select ***Dart: Launch***

3. ***Populating launch.json***

    For sketch configuration, use the following template inside the configuration created:

    ![](https://user-images.githubusercontent.com/42812006/107864427-3194b880-6e19-11eb-8234-a1c3dab6b7da.png)

    Here it is in text format:
    ```
    {
        "name": "Sketch",
        "type": "dart",
        "request": "launch",
        "program": "lib/main.dart",
        "args": [
            "-p",
            "/path/to/TestingSketch/file.sketch",
            "-n",
            "debug-example"
        ]
    }
    ````

    > You can simply copy this configuration, place it under the `configurations` attribute in launch.json, and replace the relevant fields.
    ---


    For a Figma configuration, use the following template:

    ![](https://user-images.githubusercontent.com/42812006/107864490-cbf4fc00-6e19-11eb-92cd-ec1d6ca7c747.png)
    
    In text format:
    ```
    {
        "name": "Figma",
        "type": "dart",
        "request": "launch",
        "program": "lib/main.dart",
        "args": [
            "-f",
            "cmaAGe2hwCp7A5pmEQ2C80",
            "-k",
            "APIKEY",
            "-o",
            "/path/to/TestingSketch/",
        ],
    }
    ```

    > You can simply copy this configuration, place it under the `configurations` attribute in launch.json, and replace the relevant fields.

3. Running Parabeac-Core

    From the debug menu in Visual Studio code, you should now see a screen similar to this: 
    ![](https://user-images.githubusercontent.com/42812006/107864534-69503000-6e1a-11eb-8172-1e57ff0ca13f.png)
    
    From this dropdown, you can select the configuration you wish to run. Pressing the ***play*** button ![](https://user-images.githubusercontent.com/42812006/107864558-a87e8100-6e1a-11eb-853e-878960a2fed5.png) will run Parabeac-Core in the selected configuration, and will stop at any exceptions, or at any breakpoints placed.

