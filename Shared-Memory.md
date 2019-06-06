# Shared Memory Sample

In this sample, the image acquired by "SceneCapture2D" is displayed as another material via the shared memory.

![203fc2438cc4488ddf9567ad67496f63](https://user-images.githubusercontent.com/8191970/59034465-159bee00-88a6-11e9-9abb-615eb1d88239.gif)

1. The SharedMemory sample is in the "SharedMemory" level
![sharedmemory1](https://user-images.githubusercontent.com/8191970/59034702-9529bd00-88a6-11e9-9a74-55b9036a1c83.png)

1. Please open "Box Actor" to see how to implement


## Read side implementation
1. Prepare textures and materials to display the imported image.
![sharedmemory2](https://user-images.githubusercontent.com/8191970/59035081-711aab80-88a7-11e9-96de-12a6e1b76c9c.jpg)

1. Create an instance of "ObjectDeliverer" and start it.
![sharedmemory3](https://user-images.githubusercontent.com/8191970/59035271-e1293180-88a7-11e9-859e-488205a7080b.jpg)

- Set "ProtocolS shared Memory" to "Protocol". MemorySize specifies the texture buffer size.
- "PacketRule" has "Nodivision" (because it does not divide packets)

3. Rewrites the texture buffer at the event of fetching data from shared memory
![sharedmemory4](https://user-images.githubusercontent.com/8191970/59035611-9a880700-88a8-11e9-93d3-b5891920d0b3.jpg)

## Write side implementation
1. Initializes the array for inserting the image pixel buffer of "TextureRenderTarget".
1. Create an instance of "ObjectDeliverer" and start it.

- Set "ProtocolS shared Memory" to "Protocol". MemorySize specifies the texture buffer size.
- "PacketRule" has "Nodivision" (because it does not divide packets)

![sharedmemory4](https://user-images.githubusercontent.com/8191970/59036537-73cad000-88aa-11e9-9051-d8df6d94cb15.jpg)

3. Fetch the pixel buffer from "TextureRenderTarget" at "Event Tick" and write it to shared memory
![sharedmemory4](https://user-images.githubusercontent.com/8191970/59036949-387cd100-88ab-11e9-87e7-c827c135705c.jpg)