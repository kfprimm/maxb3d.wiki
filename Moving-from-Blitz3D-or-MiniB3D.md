MaxB3D has a very different syntax than Blitz3D/MiniB3D. This was done in order to make things more standard.

As a general rule, any function that set a property (i.e. **EntityColor**) now has 'Set' added to the beginning (**SetEntityColor**). See [[Function Name Changes]] for a complete list of changes.

For each 'Set' function, a corresponding 'Get' function has been added.

## BSP
Limited BSP support has been added. **LoadBSP** is no **LoadBSPModel** and currently only accepts a TBSPTree object, which is defined in [Prime.BSP](https://github.com/kfprimm/prime.mod/blob/master/bsp.mod/bsp.bmx). Texturing support has not yet been implemented and the rendering is not optimized based on the camera position.

Check the [LoadBSPModel](https://github.com/kfprimm/maxb3d/blob/master/functions.mod/doc/loadbspmodel.bmx) example for usage.

In addition to the built-in BSP rendering, a TBSPTree can also be passed in as **url** for **LoadMesh** and a standard TMesh will be returned.

There are no immediate plans to implement loading BSP trees from files. However, if someone would like to contribute code, it will be welcomed.

## Entity
**PointEntity** accepts, in addition to a TEntity, coordinates stored in a Float[].

## Camera
For the most part, cameras have remained the same with the exception of two things: no more **CameraClsColor**, and the addition of exponential fog.

**CameraClsColor** has been removed in favor of **SetEntityColor** to cut down on the redundancy in functions.

In addition to the linear fog model supported in Blitz3D, **SetCameraFogMode** now accepts FOG_EXPONENTIAL and a new function, **SetCameraFogDensity** has been added.

## MD2
MD2 loading and animation have been merged with the 'normal' animation system and are no different than any other loaded mesh.

## Mesh
**LoadAnimMesh** has been removed in favor of simply calling **LoadMesh**.

## Sprite
* RotateSprite -> SetSpriteAngle
* HandleSprite -> SetSpriteHandle

## Surface
For consistency, all previous vertex and triangle manipulation functions have been moved under the surface namespace.
