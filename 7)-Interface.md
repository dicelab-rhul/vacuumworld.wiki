# Interface

After running *VacuumWorld* you will be presented the
following:

![*VacuumWorld* Main
Menu](figs/main_menu.png){width=".5\\textwidth"}

[\[fig:main\_menu\]]{#fig:main_menu label="fig:main_menu"}

Press `Start` to continue to the simulation interface, see
figure [4](#fig:ui){reference-type="ref" reference="fig:ui"} below. The
simulation interface is described in detail in the subsequent sections.

![*VacuumWorld* Simulation
Interface[]{label="fig:ui"}](figs/ui.png){#fig:ui width=".5\\textwidth"}

## Agents, Dirts and Locations

-   `Agents` and `dirts` can be dragged with
    the mouse onto a `location`.

    -   A `location` can contain both an
        `agent` an a `dirt`,
        `dirt` will be placed behind the
        `agent`.

    -   Dragging onto an already filled `location` (e.g. an
        `agent` onto another `agent`) will
        replace the old `agent` (or `dirt`).

-   `Agents` and `dirts` can be removed by
    double clicking on their `location`.

-   Clicking on a `location` will select it.

-   An `agent` can be move rotated by selecting its
    `location` and pressing `->` or
    `D` to rotate clockwise and `<-` or
    `A` to rotate anti-clockwise.

## Buttons

### Save, Load

To save a specific configuration, write the file name in the text box
above the save and load buttons and press save. To load a previously
saved configuration, write the file name in the text box and and press
load. See appendix [9](#sec:tips){reference-type="ref"
reference="sec:tips"} to see how to perform a quick load.

[\[fig:my\_label\]]{#fig:my_label label="fig:my_label"}

### Simulation Control

Details of each button in the interface is given in figure
[\[fig:buttons1\]](#fig:buttons1){reference-type="ref"
reference="fig:buttons1"}.

## Additional Options and Information

-   The `size` slider can be used to change the size of the
    grid, `3 <= n <= 13`.

-   Hovering over a location will display its coordinate. **Remember**:
    The origin `(0,0)` is at the top left most location.