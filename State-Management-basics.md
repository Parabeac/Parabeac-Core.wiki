The following guide will show how to use Parabeac-Core to generate Flutter projects with State Management configurations.

# Naming convention

In order for your Component (Figma) or Symbol (Sketch) to get detected as a state management component, simply create a component/symbol with the following naming notation:

* `<component_name>/<state_name>`
    * Ex: button/blue

Using this notation, you can create multiple states for a single component. For example, having two components named `button/blue` and `button/green` will cause Parabeac-Core to create two states (blue, green) for the component `button` in any of the supported configurations.

# Example
`Note: this example was done using Figma. However, the same process applies when using Sketch.`

This example will focus on the following page:

![Community Groups](https://user-images.githubusercontent.com/42812006/108613472-a9ca2380-73af-11eb-8032-1729533321be.png)

As seen in the `High School Groups` and `Programming` cards in the image above, there are many circular images displaying the profile picture of individuals. We want to be able to change the state of these images to display different ones using State Management.

Going to the `Symbols` page, where we have decided to store our components, we can see the following:

![Symbols Page](https://user-images.githubusercontent.com/42812006/108613563-66bc8000-73b0-11eb-8f22-071c1ec34068.png)

We have multiple Components that represent a user profile picture. Since we want to apply state management to these Components, we will use the naming notation as described [above](#naming-convention). In this case, the naming notation will be `person/<state_name>`, where `person` is the name we chose for these components.

Once the components have been renamed, they will look like this:

![Symbols Page SM](https://user-images.githubusercontent.com/42812006/108613688-74263a00-73b1-11eb-95ad-2cf8cd779650.png)

After the Components are named, your state management configuration is ready to be run by Parabeac-Core! For brief instructions on how to change state-management and run parabeac-core, please refer to [Using State Management Configuration](https://github.com/Parabeac/Parabeac-Core/blob/stable/README.md#using-state-management-configuration)

