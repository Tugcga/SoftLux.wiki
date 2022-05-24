**SoftLux** can translate to the LuxCore render engine default Softimage lights and lights with custom light shader. Also it allows use hdr-textures to define environment light.

## Default lights

The renderer recognise the following parameters of default light sources (selected by green area)

![00](https://user-images.githubusercontent.com/38164660/170041082-c402f355-c87f-49ec-9591-95643078c8dc.png)

### Light source parameters

The light type can be ```Infinite```, ```Point``` or ```Spot```. 

For the spot light the parameter ```Cone Angle``` is used.

```Exponent``` numeric parameter used for increase the light intensity. In fact the intensity form the shader parameter is multiplied to 2<sup>e</sup>, where e is exponent value.

```Visible in render``` is used only for the active area lights. The renderer supports only rectangular shape of the are light source. In supports ```Scaling``` and ```Rotation``` parameters for are lights.

### Default light shader

The renderer understand several parameters of the default ```Soft Light``` shader. ```Colors``` and ```Intensity``` values used for define color and intensity of the light.

```Spread Angle``` parameter used for infinite light and define the angle size of the infinite disc.

```Umbra``` parameter used only for the spot light and define the sharpness of the light spot.

## Custom light shader

If you need to define specific parameters of the light sources in LuxCore render engine, then you can replace default ```Soft Light``` shader to the custom ```luxLight``` shader.

![01](https://user-images.githubusercontent.com/38164660/170043652-acbc1656-0d4d-4de8-94df-dab4fc324cab.png)

In this shader you can define all parameters of the light sources, supported by LuxCore render engine.

## Environment light

Environment light is not a separate object, but shader, connected to the render pass. So, select the pass and open Render Tree

![02](https://user-images.githubusercontent.com/38164660/170045201-6dc41685-15f3-4c4b-8123-72e88e37597b.png)

Add the shader ```luxInfinite``` from the ```LuxCore - Pass - Environment``` category and connect it to the ```Environment Shaders``` port. Finally select and image.

![03](https://user-images.githubusercontent.com/38164660/170045895-c7bcab61-9959-4882-81c5-a4377bcebdb3.png)

Alternatively it is possible to use built-in ```Environment``` node

![04](https://user-images.githubusercontent.com/38164660/170046589-1d6ea29b-5f71-45cf-b0c9-9b71a0e348c0.png)

**SoftLux** understand only ```Transformation``` parameters and use ```Image``` value as intensity



