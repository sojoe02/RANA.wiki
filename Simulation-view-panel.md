#The Live View

The Live view pane uses the QT graphics scene to render a view of the current state of the simulation. This is only useful if a suitable delay has been set as Rana will run a simulation as fast as the hardware allows. The scene will updated approximately once every (realtime) 50[ms].

[[images/rana_ui_liveview.png | width=640px]]

* **Agents**. Active agents are rendered as small X's with their ID displayed on the lower right. Agents can be placed and rendered outside the map, this is typically the case for utility agents so they will not disrupt the visuals. 
* **Map**. The map in this scene is black with green pixels, generating by an environment agent (RGB value of 0,255,0). 
* **Zoom**. It is possible to zoom in on a scene by using the provided slide or the mouse wheel. By default Zoom is  covering the whole map. Zoom level will reset on tab change or main window resizing.
* **Pan**. The user can pan a zoomed in scene by using the left mouse button.
* **Disable Agents**. The user can disable the displaying of agents all-together.
* **Disable IDs**. Disables the display of agent ID's.


