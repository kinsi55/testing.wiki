# Camera configs (Camera2/Cameras/*.json)

## viewRect
Represents the position of the camera view on your screen, x/y 0/0 is the bottom left corner of the window.

## targetPos / targetRot
When this is a positionable camera it represents the position of the camera in the world, when its a first person camera its the offset to the HMD position

## FOV / antiAliasing / renderScale
I wonder what these ones could do...

## layer
The Z-Layer of the camera display, the higher the number the further on top it is above overlapping camera views

## type
Can be `FirstPerson` or `Positionable` (Third person)

## worldCamVisibility
Defines the visibility of the positionable camera, can be `Visible`, `OnlyInPause` and `Hidden`

## visibleObjects
### Walls
Can be `Visible`, `Transparent` or `Hidden`

Rest should be self-explanatory. Keep in mind "Notes" is not compatible with custom notes.