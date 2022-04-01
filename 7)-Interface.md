# Interface

After running Vacuum World you will be presented the
following:


<div align="center">
[[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/meta-imgs/main_menu.png]] 
</div>

* Press `Start` to continue to the simulation interface, see figure below. The simulation interface is described in detail in the subsequent sections.
* Press `Guide` to open a link to the project's GitHub page in a new browser window.
* Press `Exit` to close VacuumWorld.

<div align="center">
[[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/meta-imgs/ui.png]] 
</div>

## Actors, Dirts, and Locations

-   `actor` and `dirts` can be dragged with
    the mouse onto a `location`.

    -   A `location` can contain both an
        `actor` (`agent` or `user`) and a `dirt`,
        `dirt` will be placed behind the
        `actor`.

    -   Dragging onto an already filled `location` (e.g. an
        `actor` onto another `actor`) will
        replace the old `actor`. Same for `dirts`.

-   `Actors` and `dirts` can be removed by
    double clicking on their `location`.

-   Clicking on a `location` will select it.

-   An `actor` can be move rotated by selecting its
    `location` and pressing `Left` or
    `D` to rotate clockwise and `Right` or
    `A` to rotate anti-clockwise.

## Buttons

### Save, Load

<p align="justify">
To save a specific configuration, write the file name in the text box above the save and load buttons and press save . To load a previously saved configuration, write the file name in the text box and and press load. It is possible to perform a quick load on boot. Click <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/A)-Tips">here</a> to learn more about that.


 <table style="width:100%">
  <tr>
    <th> Save </th>
    <th>[[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/save.png]]</th>
    <td> Save the current configuration. If no filename is specified, a random one will be chosen.</td>
  </tr>
  <tr>
    <th> Load </th>
    <th>[[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/load.png]]</th>
    <td> Load a previously saved configuration. </td>
  </tr>
</table> 


### Simulation Control

Details of each button in the interface is given in figure


<table style="width:100%">
  <tr>
    <th> Play </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/play.png]] </th>
    <td> Start the simulation. </td>
  </tr>
   <tr>
    <th> Pause </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/pause.png]] </th>
    <td> Pause the simulation. </td>
  </tr>
  <tr>
    <th> Stop </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/stop.png]] </th>
    <td> Stop the simulation. Stopping the simulation will reset all of the agents. </td>
  </tr>
  <tr>
    <th> Speed </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/fast.png]] </th>
    <td> Increase the simulation speed (will be reset when the simulation stops). </td>
  </tr>
  <tr>
    <th> Reset </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/reset.png]] </th>
    <td> Reset the configuration (remove any agents and dirts from the grid). </td>
  </tr>
  <tr>
    <th> Difficulty </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/difficulty.png]] </th>
    <td> Increases the cognitive capacity of the user actor. </td>
  </tr>
  <tr>
    <th> Guide </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/guide.png]] </th>
    <td> Opens a link to the project's GitHub page in a new browser window. </td>
  </tr>
</table> 

## Additional Options and Information

-   The `size` slider can be used to change the size of the
    grid, `3 <= n <= 13`.

<div align="center">
[[images/slider.png]]
</div>

-   Hovering over a location will display its coordinate in the bottom right. **Remember**:
    The origin `(0,0)` is at the top-left location. The coordinate `x` increases eastwards, while the coordinate `y` increases southwards.