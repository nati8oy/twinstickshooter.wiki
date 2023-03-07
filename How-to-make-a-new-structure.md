### How to add a new structure ###
1. Create the object in 3D
1. Export the asset as an .obj file
1. Import into Unity
1. Create an empty object in your Unity scene
1. Add a box collider component to this
1. Create another empty object inside of that one and name it "RotationTarget"
1. Drag your 3D model into the one name "RotationTarget"
1. Add box collider to your object
1. Create a prefab from this object
1. Right click and create a prefab variant. Name it the same as your object except add "ghost" to the end of the name
1. Click through to this prefab and change the material of the object to be the "ghost" material
1. Add the tag "ghost" to this object.
1. Add the scripts for ObjectTransform, SimpleMovement and PlaceOnMap.
1. Create an empty structure data object and name it something appropriate
1. Drag the original prefab to the "structure model" field. Add the ghost variant to the "ghost model" field.
<img width="447" alt="Screen Shot 2023-03-07 at 10 24 27 pm" src="https://user-images.githubusercontent.com/19835707/223415001-f9399d93-3cb4-4699-ad61-9a047c3dc7f0.png"><br>
