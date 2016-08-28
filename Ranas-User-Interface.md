#Rana's simulation user interface.

The user interface is split into three different panes

* **[Simulation](#simulation)**. Used setting up the simulation and starting a simulation, and simulation statistics and agent output.
* **[Live View](#live-view)**. Gives a graphical view of active agents and the map as the simulation is run.
* **Advanced**. Allows for more advanced maps to be generated, setting the amount of execution threads and more (this is still very much a work in progress so functionality is still very limited (threading is still disabled).


##Live View

The Live view pane uses the QT graphics scene to render a view of the current state of the simulation. This is only useful if a suitable delay has been set as Rana will run a simulation as fast as the hardware allows. The scene will updated approximately once every (realtime) 50[ms].

[[images/rana_ui_liveview.png | width=640px]]

* **Agents**. Active agents are rendered as small white X with their ID displayed on the lower right. Agents can be placed and rendered outside the map (see agent #1), this is typically the case for utility agents so they will not disrupt the visuals. 
* **Map**. The map in this scene is black with red dots on it (RGB value of 255,0,0). 
* **Zoom**. It is possible to zoom in on a scene by using the provided slide or the mouse wheel.
* **Pan**. The user can pan a zoomed in scene by using the left mouse button.
* **Disable Agents**. The user can disable the displaying of agents.


