MaxB3D has a very different syntax than Blitz3D/MiniB3D. This was done in order to make things more standard.

As a general rule, any function that set a property (i.e. **EntityColor**) now has 'Set' added to the beginning (**SetEntityColor**). See [[Function Name Changes]] for a complete list of changes.

For each 'Set' function, a corresponding 'Get' function has been added.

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


## Surface
For consistency, all previous vertex and triangle manipulation functions have been moved under the surface namespace.