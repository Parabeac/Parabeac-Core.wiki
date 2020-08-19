### Parabeac Core
Parabeac Core(or PBCore) is the tool that translates design files to flutter code. We do this by reading through the complex design file inner-workings to convert the UI elements within the design file to the appropriate Flutter Widgets. You can use this tool via our cli.

### Our Commitment to Quality Code
We would rather be great at one thing than mediocre at many. With that mentality in mind we designed Parabeac Core to export code that not only can be used but also makes sense from the developer perspective. This aligns with our commitment to ensure developers have the most flexibility with the code they export, which is where Parabeac Eggs comes in. Parabeac Eggs, our name for custom defined Plug-ins, allow developers to define their own code exports and allow designers to be even more specific with the way they define the elements PBCore generates. You can learn more about Parabeac Eggs [here](https://github.com/Parabeac/parabeac-core/wiki/Eggs). 

### Our Process
We've divided the code conversion and export process into 3 key phases:
1. Design Phase (Parabeac Design Protocol & Parabeac Design Language)
2. Conversion Phase (Parabeac Interpretation Engine) 
3. Exportation Phase (Parabeac Generation Service)

![Parabeac High Level Animation](https://kindling-sketch.s3.amazonaws.com/parabeac-high-level-animation.gif)

First, in the Design Phase, designers build their UI/UX elements within the design language of their choice (at the moment we only support sketch but have plans to shortly support other platforms like Figma). From here Designers can use the **_Parabeac Design Protocol_** to denote the elements they would like PBCore to generate. After the designs are ready to be converted they are handed to PBCore where we're able to convert the platform specific files into our intermediate design language: **_PBDL_**.  

Next, in the Conversion Phase, the newly created PBDL code is sent to the Parabeac Interpretation Engine within PBCore. This then works to convert the PBDL into **_Parabeac Intermediate Nodes_**, the last form it will take before becoming Flutter Code. The Interpretation Engine is divided into the following three primary services:
1. Parabeac Visual Service
2. Parabeac Layout Service
3. Parabeac Alignment Service

These services work in tandem to create the correct code structure before the elements are generated as Flutter Code. To learn more about these services inner workings look [here](https://github.com/Parabeac/parabeac-core/wiki/Parabeac-Interpretation-Engine-Overview).

Finally, in the Generation Phase, the Parabeac Intermediate Nodes are then converted into their final form: the **_Flutter Project_**. It is here that all the work put together over the last 2 Phases culminates into the final product as the generation service takes the correctly formatted Parabeac Intermediate Nodes and uses them to create the appropriate widgets. 

With a clear picture of how each of the different phases within the Parabeac Export Process works let's take a look at what it takes to run Parabeac Core on your machine [here](https://github.com/Parabeac/parabeac-core/wiki/Running-Parabeac-Core-locally). 



