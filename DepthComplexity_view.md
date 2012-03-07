The DepthComplexity view can be accessed in SkeinPyPy with the [DC] button.

## What does Depth Complexity do?
Depth Complexity shows how many "faces" are behind each other. For example, in a normal cube if you look at it from the front, you'll pass the front face first, and then the back face. In this case you passed 2 faces. If the cube was hollow, you would also have passed 2 internal faces. Creating a depth complexity of 4.

The depth complexity view of SkeinPyPy views an even number of faces passed as green. And an uneven number of faces as red. It also increases the color intensity if it passes more faces.

## Why is this feature useful?
This feature is useful for a simple reason. It allows you to spot 2 kinds of errors in your 3D models.
* Holes in the model
* Extra faces in the model

TODO: Add pictures to show feature.