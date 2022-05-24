**SoftLux** recognize the following parameters of the default Softimage camera (selected by green area)

![00](https://user-images.githubusercontent.com/38164660/170048182-b863e829-5f48-4b22-a6d7-ba80cc5e035e.png)

### Camera depth of field

![image_02_denois](https://user-images.githubusercontent.com/38164660/170064359-5708c259-b8e5-4bc6-baf2-cdda2151c23b.png)

LuxCore render supports camera depth of field. This effect is controlled by special shader for the camera object. So, select the camera and open the Render Tree. Next add the shader ```luxBokeh``` from ```LuxCore - Lense``` category and connect it to the input port of the main node

![01](https://user-images.githubusercontent.com/38164660/170052216-4aa7bfd1-cead-4ae3-94eb-db9a86b051c0.png)

### Panoramic camera

To make camera panoramic, connect shader ```luxPanoramic``` from ```LuxCore - Lense``` category to the camera root shader node

![02](https://user-images.githubusercontent.com/38164660/170065571-52b0f1eb-3b90-474a-9336-3b89d9e56c0e.png)

There is only one parameter ```Degrees```. It controls the horizontal view of the panoramic camera.

