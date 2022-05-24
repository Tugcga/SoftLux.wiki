Here we will describe some basic method which allows to use LuxcCore render inside the Softimage. 

**Step 0.** First, download the addon from the release page and install it as usual

**Step 1.** Create new empty scene and select ```LuxCore Renderer``` as default render engine

![00](https://user-images.githubusercontent.com/38164660/169866479-730e7670-3c0c-4025-b029-350ba7592354.png)

**Step 2.** Create some simple geometry. Something like this:

![01](https://user-images.githubusercontent.com/38164660/169866629-6af7e6f3-fd92-439e-a590-1255402c7c99.png)

**Step 3.** Draw region render view

![02](https://user-images.githubusercontent.com/38164660/169866750-229bc25e-e92c-4ccb-8e05-fe0b8fea3974.png)

It works! Here we see that the renderer understand
1. Geometry

2. Camera

3. Built-in Softimage directional light

4. Global ambient color

![03](https://user-images.githubusercontent.com/38164660/169867213-a5d6d642-5dfb-416e-a5c8-50e3f78ddb90.png)

**Step 4.** Select geometry object and choose ```Get - Material - Luxcore Materials - Disney``` and setup color and roughness values

![04](https://user-images.githubusercontent.com/38164660/169867411-7a1634cf-fadf-4dea-bbb5-8213a03201dc.png)

**Step 5.** In scene render settings increase the samples count and render

![05](https://user-images.githubusercontent.com/38164660/169867505-122ec933-1048-4c46-861f-4ea4d8a08f16.png)

**Step 6.** Let replace the light to HDRI-map. Delete directional light from the scene and disable ambient color (make it completely black)

![06](https://user-images.githubusercontent.com/38164660/169867758-722e2c72-224b-4095-8334-c6cc1f933a6a.png)

**Step 7.** Select the current pass and open Render Tree (press 7)

![07](https://user-images.githubusercontent.com/38164660/169867866-ab7dff13-0fd3-48ca-9be2-7fa2da85812e.png)

**Step 8.** Add the node ```luxInfinite```, connect it to the ```item``` input port (you should create it) under ```Environment Shaders``` category. Next select some hdr-image and render

![08](https://user-images.githubusercontent.com/38164660/169868196-3c2329cb-0f7c-471a-bfdd-7b6e7d3bd0eb.png)

**Step 9.** Next we will use procedural geometry modification and add bevels to edges of the geometry object. These modifications use so-called ```shapes```. Open the Render Tree with the object material and add the node ```luxBelvel```. Next connect it to the ```Contour``` input port of the main material node. Finally, set the radius value

![12](https://user-images.githubusercontent.com/38164660/169868594-44e3f001-f015-4d56-a2db-b2928f39b9c5.png)

**Step 10.** Select the ground object, open it material and set the parameter ```Enable Shadow Catcher``` inside ```Visibility``` tab to ```true```

![13](https://user-images.githubusercontent.com/38164660/169868829-a1ad6a8d-c5e2-4a13-92d3-c65e9745478f.png)

**Step 11.** For final rendering we will add denoising. Open pass Render Tree and add tow nodes: ```luxOptixDenoiser``` and ```luxGammaCorrection```. Connect it to ports in the ```Output Shaders``` category

![14](https://user-images.githubusercontent.com/38164660/169869115-b925c276-9043-4b9a-b7eb-91e6e3250456.png)

**Step 12.** In the render settings set the sampler type to ```Metropolis``` and increase samples count to ```1024```. Render result with background gradient

![Scene_Default_Pass_Main 1](https://user-images.githubusercontent.com/38164660/169870822-9dfaa8cf-7d37-486f-8e88-3ab9ce0dec8f.png)


