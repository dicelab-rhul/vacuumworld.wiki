# The wall

<p align="justify">
VacuumWorld 4.2.2+ include the Wall API. It is a different way to check for the borders of the grid.</p>

<p align="justify">
Each <code>VWLocation</code> that has no neighbour on a particular side (with respect to the <code>Orientation</code> enum), exhibits a wall on that particular side. In particular:</p>

- <p align="justify">Every <code>VWLocation</code> at the top of the grid has a wall on <code>Orientation.north</code>.</p>
- <p align="justify">Every <code>VWLocation</code> at the bottom of the grid has a wall on <code>Orientation.soutth</code>.</p>
- <p align="justify">Every <code>VWLocation</code> at the extreme left of the grid has a wall on <code>Orientation.west</code>.</p>
- <p align="justify">Every <code>VWLocation</code> at the extreme right of the grid has a wall on <code>Orientation.east</code>.</p>

<p align="justify">Sometimes, it is possible for a <code>VWLocation</code> to have two walls (think about the corners).</p>

## Wall API for <code>VWLocation</code>

<p align="justify">Each <code>VWLocation</code> exposes some methods that allow for detailed queries about the wall. In addition to the generic <code>get_wall_info()</code> explained <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Perceptions#vwlocation-api">here</a>, the API is as follows. Suppose a <code>VWLocation</code> named <code>location<code>:</p>

<p align="justify"><code>location.has_wall_on_north()</code></p>
<p align="justify"><code>location.has_wall_on_south()</code></p>
<p align="justify"><code>location.has_wall_on_west()</code></p>
<p align="justify"><code>location.has_wall_on_east()</code></p>
<p align="justify"><code>location.has_wall_on(orientation: Orientation)</code></p>


## Wall API for <code>Observation</code>

<p align="justify">
In addition to <code>VWLocation</code>, the <code>Observation</code> perception also exposes a wall API. Suppose an <code>Observation</code> named <code>observation<code>:</p>

<p align="justify"><code>observation.is_wall_immediately_ahead()</code></p>
<p align="justify"><code>observation.is_wall_immediately_behind()</code></p>
<p align="justify"><code>observation.is_wall_immediately_to_the_left()</code></p>
<p align="justify"><code>observation.is_wall_immediately_to_the_right()</code></p>
<p align="justify"><code>observation.</code></p>
<p align="justify"><code>observation.</code></p>
<p align="justify"><code>observation.</code></p>
<p align="justify"><code>observation.</code></p>
<p align="justify"><code>observation.</code></p>
<p align="justify"></p>
<p align="justify"></p>
<p align="justify"></p>
<p align="justify"></p>
<p align="justify"></p>
<p align="justify"></p>
<p align="justify"></p>
<p align="justify"></p>
<p align="justify"></p>
<p align="justify"></p>