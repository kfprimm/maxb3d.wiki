As a general rule, all functions in Blitz3D that set properties (such as EntityColor) have simply had 'Set' add to them (i.e. SetEntityColor). Below are exceptions to that rule.

### Entity
* ScaleEntity -> SetEntityScale
* PositionEntity -> SetEntityPosition
* RotateEntity -> SetEntityRotation
* EntityX/EntityY/EntityZ -> GetEntityPosition
* EntityPitch/EntityYaw/EntityRoll -> GetEntityRotation

### Camera
* CameraClsColor -> SetEntityColor

### Light
* LightColor -> SetEntityColor
* LightConeAngles -> SetLightAngles

### Sprite
* RotateSprite -> SetSpriteAngle
* HandleSprite -> SetSpriteHandle