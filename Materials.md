**SoftLux** supports all materials from the LuxCore render engine. All material shader nodes contains in the ```LuxCore - Shader - Material``` category.

Each material node has ```Visibility``` group of parameters

![00](https://user-images.githubusercontent.com/38164660/170066600-ff27306b-8819-47fe-8475-bd5d3628f8c0.png)

In particular, att allow to use an object with current material as shadow catcher. To do so enable the parameter ```Enable Shadow Catcher```.

Each material (except ```Null```) can emit the light. Connect the special ```luxEmission``` node from ```LuxCore - Shader - Light``` category to the ```emission``` port of the material node

![01](https://user-images.githubusercontent.com/38164660/170067333-458e6b63-d37a-499a-a18d-d3ec17609985.png)

There are three helper texture nodes, which allows to define emisssion intensity and color: ```luxBlackbody```, ```luxIrregularData``` and ```luxLampSpectrum``` from the ```LuxCore - Shader - Light```category. The first one convert temperature value to the color, the second one generate emission from arrays of numeric values , the third one generate emission from a large set of presets.

### Quick renders

![m_00](https://user-images.githubusercontent.com/38164660/170070170-e3941c9f-6880-44b6-b8b9-c9742c71bb9a.png)

![m_01](https://user-images.githubusercontent.com/38164660/170070188-3f9f0b59-7eae-4b3b-aa24-33f35693a369.png)

![m_02](https://user-images.githubusercontent.com/38164660/170070205-43d995d7-128d-4fae-99ef-febadc338d0f.png)

![m_03](https://user-images.githubusercontent.com/38164660/170070237-22655248-2e7c-4add-a18c-3ce0670e8a19.png)

![m_04](https://user-images.githubusercontent.com/38164660/170070260-4134bdea-12f9-4af6-aa9c-04ca67db75d4.png)

![m_04_5](https://user-images.githubusercontent.com/38164660/170070281-546e0d63-af90-4848-bed6-2088ff851636.png)

![m_04_6](https://user-images.githubusercontent.com/38164660/170070296-8056c08c-6519-4548-a17d-6ff4f0010338.png)

![m_05](https://user-images.githubusercontent.com/38164660/170070311-726b3cb3-0de4-44a9-9ad3-dd86837380a2.png)

![m_06](https://user-images.githubusercontent.com/38164660/170070338-9576f4cc-050a-4993-89a2-2a2b3ca3e154.png)

![m_07](https://user-images.githubusercontent.com/38164660/170070354-c7b3c836-fe2d-4fe2-af8b-ce9e9fc90493.png)

![m_08](https://user-images.githubusercontent.com/38164660/170070377-d83dcb45-3662-4734-9eea-c76824f418bf.png)

![m_09](https://user-images.githubusercontent.com/38164660/170070403-5e3d8ea6-dfa3-4b72-a44b-299dafbc3cb2.png)

### Metal material

It requires ```luxFresnel``` node

![02](https://user-images.githubusercontent.com/38164660/170070981-82290990-ccb5-4ca2-9402-7b80243fba4a.png)

This node allows to control metallic surface properties. You can select one of presets or setup metal color. Also there is possibility to select a file with numeric value parameters. 

### Glossy Coating material

This material requires another base material and add coating layer at the top of this base material.