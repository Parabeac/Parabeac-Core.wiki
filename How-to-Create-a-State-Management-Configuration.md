# State Management Logic Implementation 
Most of the state management logic is contained in the generation phase within Parabeac-Core. Some PBIntermediateNodes are going to contain an unconnected graph, without any vertices to connect the nodes. These nodes in the graph represent the different states of the PBIntermediateNode being processed. We can use that information to create any state management configuration that we would like.

In the following section, we will walk through how the Provider and BLoC state management configurations were implemented. Moreover, how you can create your state management configuration within a couple of minutes!

## PBGenerationConfiguration
![State Management UML](https://kindling-sketch.s3.amazonaws.com/v1.3+Parabeac-Core+blog+%26+Wiki/Screen+Shot+2021-01-19+at+10.13.45+AM.png)

As the name suggests, this class provides that configuration necessary for the generation to complete successfully. This class is the basis for custom generation for our project. One thing to note is the available attributes, a FileStructureStrategy, a reference to the PBProject, a set of Middlewares, and the GenerationManager. We will go through each of the classes individually in the following sections. The next thing to notice is the methods available. The two most important methods are the setUpConfiguration() and generateProject().

![Generation Phase](https://kindling-sketch.s3.amazonaws.com/v1.3+Parabeac-Core+blog+%26+Wiki/generation-phase.png)

The generateProject method will get called on with the intention of writing code into the dart files. Most of the time, we don't have to worry about this method at all. Just keep in mind that this method is the entry point for generating the flutter code. It will first call on setUpConfiguration followed by the applyMiddleware method. 

The setUpConfiguration method allows us to initialize resources for the desired configuration. For example, with the help of the fileStructureStrategy, we set up the file structure for the provider and bloc configuration within this method, creating a folder for "models" and another for "bloc". Finally, we use this method to register the middleware the configuration is going to use. 

## FileStructureStrategy
This class provides an abstraction of how the dart files are generating. Most of the time, different state management configurations are going to have unique file structure output. For example, when using a BLoC configuration, we usually have a folder containing the bloc, events, and state of the generated node. To achieve this customizability, we allow the custom PBGenerationConfiguration to supply its own FileStructureStrategy.

## Middleware
Middlewares are the classes that make the actual magic happen. If registered correctly in the PBGenerationConfiguration, they will be supervising each of the nodes being processed. The most important fact to take away is that middleware is the first class to see the node. They could modify the node's definition or create new files on the spot. We leverage that power to write the necessary files. The file that we write will be based on the unconnected graph within each node. For example, in the BLoC middleware, we inject the correct dependencies, import, and generate the necessary files (bloc, states, and events) for a node with a graph. The nodes that are the actual "blocs" or "providers" are going to be a special type of PBIntermediateNode, a PBSharedMasterNode. Moreover, the type PBSharedInstanceIntermediateNode represents where the "bloc" or "provider" is referenced at. When we notice that specific runtime type, we want to generate the code representing a reference for the unconnected graph. For Provider and BLoC, we would create a pointer to the corresponding provider and a BlobBuilder respectively. The last thing to consider is what the middleware method returns, the modified PBIntermediateNode. The screenshots that follow depict the middleware for the available configurations.

![BLoC Middleware](https://kindling-sketch.s3.amazonaws.com/v1.3+Parabeac-Core+blog+%26+Wiki/carbon+(5).png)

![Provider Middleware](https://kindling-sketch.s3.amazonaws.com/v1.3+Parabeac-Core+blog+%26+Wiki/carbon+(7).png)

