**SoftLux** supports LuxCore render shapes. Each shape is a procedural modification of the polygonal mesh object. There is possibility to apply shape over the other shape. But, of course, the very first shape should be simple polygonal mesh. There are 6 shapes:

* ```Bevel```

* ```Edge Detector AOV```

* ```Harlequin```

* ```Subdivision```

* ```Height Displacement```

* ```Vector Displacement```

To add the shape to the polygonal mesh - add the node from ```Luxcore - Shape``` category to the material and connect it to the ```Contour``` material port. **SoftLux** use this port, because this port is not used in other situations.

### Bevel shape

![00](https://user-images.githubusercontent.com/38164660/170073695-7a372043-f1a1-48c2-9113-e4228a18b766.png)

This shape add bevels to the mesh edges. 

### Edge Detector AOV shape

![01](https://user-images.githubusercontent.com/38164660/170074359-dd8c3594-2c43-4236-a03b-90d927c71439.png)

This shape remove internal polygon edges. The effect is visible only with ```luxWireframe``` texture node. Actual geometry is not changed.

### Harlequin shape

![02](https://user-images.githubusercontent.com/38164660/170074886-973894d9-4cc7-4605-b26a-4681047e0aa4.png)

Add random color to each triangle of the mesh. This color can be obtained by using ```luxVertexColor``` texture node. Generated color contains the channel 0. All other channels can contains user-defined vertex colors.

### Subdivision shape

![03](https://user-images.githubusercontent.com/38164660/170075581-0f34a5ea-b7e6-47f6-b865-ca05790c1843.png)

Apply linear subdivision to the mesh. Subdivision can not be applied to the mesh which contains vertex color.

### Height Displacement shape

![04](https://user-images.githubusercontent.com/38164660/170076303-d8e68067-8fd6-499a-8791-477ee760a1e2.png)

Apply displacement along the input texture. It is very useful to use ```Subdivision`` as previous shape and increase the density of polygons.

### Vector Displacement shape

![05](https://user-images.githubusercontent.com/38164660/170077828-d2e70e32-0a39-4040-b13a-4cac06e13807.png)

Add vector displacement to the mesh. As for height displacement, the mesh should contains density geometry. If the mesh does not contains uv-coordinates, then the shape will be disabled.

### Two additional shapes (Pointness and Island AOV)

You can activate ```Include Pointness``` and ```Include Island AOV``` in the render settings in the ```Service``` tab

![06](https://user-images.githubusercontent.com/38164660/170079939-6501d17a-6950-4090-b319-ff131b041738.png)

If the shape is activated, then it will be added to each mesh in the scene. 

```Island AOV``` allows to get random color for each polygon island of the mesh. This color can be obtaind by using ```luxRandomPerIsland``` texture node

![07](https://user-images.githubusercontent.com/38164660/170080507-f05948d6-9eb8-4fe6-b4b3-cbb7fb972efe.png)

```Pointess``` shape generate mask of the mesh corners and write it to the vertex color. So, the mesh should contains actual density geometry. The texture node ```luxPointness``` return this mask

![08](https://user-images.githubusercontent.com/38164660/170081333-9b641679-61fd-44a9-b925-d6c7e5e899a9.png)


