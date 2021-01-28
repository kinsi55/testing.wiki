For now™ configuration in Camera2 is done exclusively with config files, this is your manual for that.

All config files related to Camera2 can be found in the `Beat Saber/UserData/Camera2` Folder

You can reload the Camera2 configuration while the game is running by pressing CTRL+Shift+F1

# Camera configs (Camera2/Cameras/*.json)

> viewRect
> > Represents the position of the camera view on your screen, x/y 0/0 is the bottom left corner of the window.

> targetPos / targetRot
> > When this is a positionable camera it represents the position of the camera in the world, when its a first person camera its the offset to the HMD position

> type
> > Can be `FirstPerson` or `Positionable`

> worldCamVisibility
> > Defines the visibility of the positionable camera, can be `Visible`, `OnlyInPause` and `Hidden`