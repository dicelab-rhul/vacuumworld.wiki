# Interface

<p align="justify">After running VacuumWorld you will be presented the following:</p>

<div align="center">
[[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/meta-imgs/main_menu.png]] 
</div>

* <p align="justify">Press <code>Start</code> to continue to the simulation interface, see figure below. The simulation interface is described in detail in the subsequent sections.</p>
* <p align="justify">Press <code>Guide</code> to open a link to the project's GitHub page in a new browser window.</p>
* <p align="justify">Press <code>Exit</code> to close VacuumWorld.</p>

<div align="center">
[[https://github.com/dicelab-rhul/vacuumworld/blob/master/vacuumworld/res/meta-imgs/ui.png]] 
</div>

## Actors, Dirts, and Locations

- <p align="justify"><code>actor</code> and <code>dirts</code> can be dragged with the mouse onto a <code>location</code>.</p>

    - <p align="justify">A <code>location</code> can contain both an <code>actor</code> (<code>agent</code> or <code>user</code>) and a <code>dirt</code>, in which case the <code>dirt</code> will be placed behind the <code>actor</code>.</p>

    - <p align="justify">Dragging onto an already filled <code>location</code> (e.g. an <code>actor</code> onto another <code>actor</code>) will replace the old <code>actor</code>. Same for <code>dirts</code>.</p>

- <p align="justify"><code>Actors</code> and <code>dirts</code> can be removed by double clicking on their <code>location</code>.</p>

- <p align="justify">Clicking on a <code>location</code> will select it.</p>

- <p align="justify">An <code>actor</code> can be move rotated by selecting its <code>location</code> and pressing <code>Left</code>, or <code>D</code> to rotate clockwise, and <code>Right</code>, or <code>A</code> to rotate anti-clockwise.</p>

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

<p align="justify">
The details of each in-simulation control button can be found below.</p>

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

- <p align="justify">The <code>size</code> slider can be used to change the size of the grid, <code>3 &le; n &le; 13</code>.</p>

<div align="center">
[[images/slider.png]]
</div>

- <p align="justify">Hovering over a location will display its coordinate in the bottom right. <b>Remember</b>: the origin <code>(0,0)</code> is at the top-left location. The coordinate <code>x</code> increases eastwards, while the coordinate <code>y</code> increases southwards.</p>