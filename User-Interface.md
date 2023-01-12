# User Interface

## Initial window

<p align="justify">After running VacuumWorld you will be presented with the initial window, as shown in the figure below.</p>

<div align="center">
[[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/meta-imgs/main_menu.png]] 
</div>

* <p align="justify">Press <code>Start</code> to deploy the simulation window where you can drag and drop the entities of the <code>VWEnvironment</code>, or load a previously saved configuration. The simulation interface is described in detail in the subsequent sections.</p>
* <p align="justify">Press <code>Guide</code> to open a link to the project's GitHub page in a new browser window.</p>
* <p align="justify">Press <code>Exit</code> to close VacuumWorld.</p>


## Simulation window

<p align="justify">
After pressing the <code>Start</code> button, you will be presented with the simulation window, as shown in the figure below.</p>

<div align="center">
[[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/meta-imgs/ui.png]] 
</div>

### Actors, Dirts, and Locations

- <p align="justify"><code>VWActor</code> and <code>VWDirt</code> icons can be dragged with the mouse onto a <code>VWLocation</code> area.</p>

    - <p align="justify">A <code>VWLocation</code> area can contain both a <code>VWActor</code> (<code>VWCleaningAgent</code> or <code>VWUser</code>) icon, and a <code>VWDirt</code> icon, in which case the <code>VWDirt</code> icon will be placed behind the <code>VWActor</code> icon.</p>

    - <p align="justify">Dragging a <code>VWActor</code> icon onto a <code>VWLocation</code> area that already contains a <code>VWActor</code> icon will cause the latter icon to replace the former one, and the latter <code>VWActor</code> to replace the former one.</p>

    - <p align="justify">Similarly, if a <code>VWDirt</code> icon is dragged onto a <code>VWLocation</code> area that already contains a <code>VWDirt</code> icon, then the latter icon will replace the former one, and the latter <code>VWDirt</code> will replace the former one.</p>

- <p align="justify"><code>VWActor</code> icons, and <code>VWDirt</code> icons (and, therefore, the corresponding <code>VWActor</code>s, and <code>VWDirt</code>s) can be removed by double clicking on the <code>VWLocation</code> areas where they are placed.</p>

- <p align="justify">Clicking on a <code>VWLocation</code> area will select it.</p>

- <p align="justify">A <code>VWActor</code> icon (and, therefore, the corresponding <code>VWActor</code>) can be rotated by selecting its <code>VWLocation</code> area, and pressing <code>Left</code>, or <code>A</code> to rotate counterclockwise, and <code>Right</code>, or <code>D</code> to rotate clockwise.</p>

### Buttons

#### Save, Load

<p align="justify">
To save a specific configuration, write the file name in the text box above the save and load buttons and press save . To load a previously saved configuration, write the file name in the text box and and press load. It is possible to perform a quick load on boot. Click <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Tips">here</a> to learn more about that.


 <table style="width:100%">
  <tr>
    <th> Save </th>
    <th>[[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/save.png]]</th>
    <td> Saves the current configuration. If no filename is specified, a random one will be chosen.</td>
  </tr>
  <tr>
    <th> Load </th>
    <th>[[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/load.png]]</th>
    <td> Loads a previously saved configuration. </td>
  </tr>
</table> 


#### Simulation Control

<p align="justify">
The details of each in-simulation control button can be found below.</p>

<table style="width:100%">
  <tr>
    <th> Play </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/play.png]] </th>
    <td> Starts the simulation. </td>
  </tr>
   <tr>
    <th> Pause </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/pause.png]] </th>
    <td> Pauses the simulation. </td>
  </tr>
  <tr>
    <th> Stop </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/stop.png]] </th>
    <td> Stops the simulation. Stopping the simulation will reset each <code>VWMind</code> (including the internal state of all the surrogates). </td>
  </tr>
  <tr>
    <th> Speed </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/fast.png]] </th>
    <td> Increases the simulation speed (will be reset when the simulation stops). </td>
  </tr>
  <tr>
    <th> Reset </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/reset.png]] </th>
    <td> Clears the grid (and the corresponding <code>VWEnvironment</code>) by removing everything.</td>
  </tr>
  <tr>
    <th> Difficulty </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/difficulty.png]] </th>
    <td> Switches the cognitive capacity of any <code>VWUser</code> from basic to advanced, or vice versa.</td>
  </tr>
  <tr>
    <th> Guide </th>
    <th> [[https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/guide.png]] </th>
    <td> Opens a link to the project's GitHub page in a new browser window.</td>
  </tr>
</table> 

### Additional Options and Information

- <p align="justify">The <code>size</code> slider can be used to change the size of the grid, <code>3 &le; n &le; 13</code>.</p>

<div align="center">
[[images/slider.png]]
</div>

- <p align="justify">Hovering over a location will display its coordinate in the bottom right. <b>Remember</b>: the origin <code>(0,0)</code> is at the top-left location. The coordinate <code>x</code> increases eastwards, while the coordinate <code>y</code> increases southwards.</p>