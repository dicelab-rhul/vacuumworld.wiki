# The wall

<p align="justify">
The wall API is a clever and efficient way to check for the borders of the grid.</p>

<p align="justify">
Each <code>VWLocation</code> that has no neighbour on a particular side (with respect to the <code>VWOrientation</code> enum), exhibits a wall on that particular side. In particular:</p>

- <p align="justify">Every <code>VWLocation</code> at the top of the grid has a wall on <code>VWOrientation.north</code>.</p>
- <p align="justify">Every <code>VWLocation</code> at the bottom of the grid has a wall on <code>VWOrientation.south</code>.</p>
- <p align="justify">Every <code>VWLocation</code> at the extreme left of the grid has a wall on <code>VWOrientation.west</code>.</p>
- <p align="justify">Every <code>VWLocation</code> at the extreme right of the grid has a wall on <code>VWOrientation.east</code>.</p>

<p align="justify">Sometimes, it is possible for a <code>VWLocation</code> to have two walls (think about the corners).</p>

## Wall API for <code>VWObservation</code>

<p align="justify">
For general tasks that do not require fine-grained inspection of <code>VWLocation</code> instances, the <code>VWObservation</code> perception exposes a wall API. Suppose an <code>VWObservation</code> named <code>observation</code>:</p>

- <p align="justify"><code>observation.is_wall_immediately_ahead()</code>: <code>True</code> if the <code>VWLocation</code> occupied by the current <code>VWActor</code> has a wall on the forward side (relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise.</p>

- <p align="justify"><code>observation.is_wall_immediately_behind()</code>: <code>True</code> if the <code>VWLocation</code> occupied by the current <code>VWActor</code> has a wall on the back side (relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise.</p>
- <p align="justify"><code>observation.is_wall_immediately_to_the_left()</code>: <code>True</code> if the <code>VWLocation</code> occupied by the current <code>VWActor</code> has a wall on the left side (relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise.</p>
- <p align="justify"><code>observation.is_wall_immediately_to_the_right()</code>: <code>True</code> if the <code>VWLocation</code> occupied by the current <code>VWActor</code> has a wall on the right side (relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise.</p>
- <p align="justify"><code>observation.is_wall_one_step_ahead()</code>: <code>True</code> if the <code>VWLocation</code> in front of the one occupied by the current <code>VWActor</code> exists, and has a wall on the forward side (relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise. In particular, note that this method returns <code>False</code> if such <code>VWLocation</code> does not exist (i.e., the wall is immediately ahead).</p>
- <p align="justify"><code>observation.is_wall_one_step_to_the_left()</code>: <code>True</code> if the <code>VWLocation</code> to the left of the one occupied by the current <code>VWActor</code> exists, and has a wall on the left side (relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise. In particular, note that this method returns <code>False</code> if such <code>VWLocation</code> does not exist (i.e., the wall is immediately to the left).</p>
- <p align="justify"><code>observation.is_wall_one_step_to_the_right()</code>: <code>True</code> if the <code>VWLocation</code> to the right of the one occupied by the current <code>VWActor</code> exists, and has a wall on the right side (relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise. In particular, note that this method returns <code>False</code> if such <code>VWLocation</code> does not exist (i.e., the wall is immediately to the right).</p>
- <p align="justify"><code>observation.is_wall_visible_somewhere_ahead()</code>: <code>True</code> if the current <code>VWActor</code> can see a wall somewhere ahead (i.e., either in the forward direction of its <code>VWLocation</code>, or in the forward direction of the forward <code>VWLocation</code>, if it exists - all relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise.</p>
- <p align="justify"><code>observation.is_wall_visible_somewhere_to_the_left()</code>: <code>True</code> if the current <code>VWActor</code> can see a wall somewhere to the left (i.e., either in the left direction of its <code>VWLocation</code>, or in the left direction of the <code>VWLocation</code> to the left of its own, if it exists - all relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise.</p>
- <p align="justify"><code>observation.is_wall_visible_somewhere_to_the_right</code>: <code>True</code> if the current <code>VWActor</code> can see a wall somewhere to the right (i.e., either in the right direction of its <code>VWLocation</code>, or in the right direction of the <code>VWLocation</code> to the right of its own, if it exists - all relative to the <code>VWOrientation</code> of the <code>VWActor</code>), <code>False</code> otherwise.</p>
- <p align="justify"><code>observation.is_wall_visible_ahead(immediately_ahead: bool)</code>: if <code>immediately_ahead</code> is <code>True</code>, it returns the result of <code>is_wall_immediately_ahead()</code>. Otherwise, it returns the result of <code>is_wall_one_step_ahead()</code>, if the relative <code>VWLocation</code> exists, <code>False</code> otherwise.</p>
- <p align="justify"><code>observation.is_wall_visible_to_the_left(immediately_to_the_left: bool)</code>: if <code>immediately_to_the_left</code> is <code>True</code>, it returns the result of <code>is_wall_immediately_to_the_left()</code>. Otherwise, it returns the result of <code>is_wall_one_step_to_the_left()</code> if the relative <code>VWLocation</code> exists, <code>False</code> otherwise.</p>
- <p align="justify"><code>observation.is_wall_visible_to_the_right(self, immediately_to_the_right: bool)</code>: if <code>immediately_to_the_right</code> is <code>True</code>, it returns the result of <code>is_wall_immediately_to_the_right()</code>. Otherwise, it returns the result of <code>is_wall_one_step_to_the_right()</code> if the relative <code>VWLocation</code> exists, <code>False</code> otherwise.</p>

## Wall API for <code>VWLocation</code>

<p align="justify">For tasks requiring a more fine-grained inspection of <code>VWLocation</code> instances, each <code>VWLocation</code> exposes a list of methods that allow for detailed queries about the wall. In addition to the generic <code>get_wall_info()</code> explained <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Perceptions#vwlocation-api">here</a>, the API is as follows. Suppose a <code>VWLocation</code> named <code>location</code>:</p>

- <p align="justify"><code>location.has_wall_on_north()</code>: <code>True</code> if <code>location</code> has a wall on its northern side, <code>False</code> otherwise.</p>
- <p align="justify"><code>location.has_wall_on_south()</code>: <code>True</code> if <code>location</code> has a wall on its southern side, <code>False</code> otherwise.</p>
- <p align="justify"><code>location.has_wall_on_west()</code>: <code>True</code> if <code>location</code> has a wall on its western side, <code>False</code> otherwise.</p>
- <p align="justify"><code>location.has_wall_on_east()</code>: <code>True</code> if <code>location</code> has a wall on its eastern side, <code>False</code> otherwise.</p>
- <p align="justify"><code>location.has_wall_on(orientation: VWOrientation)</code>: <code>True</code> if <code>location</code> has a wall on the side specified by <code>orientation</code>, <code>False</code> otherwise.</p>
- <p align="justify"><code>location.has_wall_somewhere()</code>: <code>True</code> if <code>location</code> has a wall on at least one of its sides (with respect to <code>VWOrientation</code>), <code>False</code> otherwise.</p>
- <p align="justify"><code>location.is_corner()</code>: <code>True</code> if <code>location</code> has at least two consecutive sides (with respect to <code>VWOrientation</code>) exhibiting a wall, <code>False</code> otherwise.</p>
- <p align="justify"><code>location.is_edge()</code>: <code>True</code> if <code>location</code> has exactly one side (with respect to <code>VWOrientation</code>) exhibiting a wall, <code>False</code> otherwise.</p>