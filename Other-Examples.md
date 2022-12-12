# Other examples

<p align="justify">Here are a few additional examples of how to code certain behaviours in VacuumWorld.</p>

## Facing the left wall

<p align="justify">The goal of this code is to make the <code>VWCleaningAgent</code> directly face the left wall of the grid.</p>

```python
#!/usr/bin/env python3

from typing import Iterable, Tuple, Union

from pystarworldsturbo.common.message import BccMessage

from vacuumworld import run
from vacuumworld.model.actor.mind.surrogate.vwactor_mind_surrogate import VWActorMindSurrogate
from vacuumworld.model.actions.vwidle_action import VWIdleAction
from vacuumworld.model.actions.vwmove_action import VWMoveAction
from vacuumworld.model.actions.vwturn_action import VWTurnAction
from vacuumworld.model.actions.vwactions import VWAction
from vacuumworld.common.vwobservation import VWObservation
from vacuumworld.common.vworientation import VWOrientation
from vacuumworld.common.vwdirection import VWDirection


class MyMind(VWActorMindSurrogate):
    '''
    The goal of this surrogate mind is to make the actor face the left wall.

    Since it does not use the Wall API, it is not optimal.

    Your task is to improve it by means of the Wall API, so to save some cycles.
    '''

    def __init__(self) -> None:
        super(MyMind, self).__init__()

    def __found_wall(self) -> bool:
        '''If the stored forward observation is a wall return `True`, otherwise `False`.'''

        return self.__observation.get_forward() is None

    def __get_orientation(self) -> VWOrientation:
        '''Returns the `VWOrientation` of the `VWActor` in the stored `VWObservation`.'''

        return self.__me.get_orientation()

    def __facing_left_wall(self) -> bool:
        '''
        Returns whether the `VWActor` is facing the left wall.

        We are facing the left wall if there is a wall in front of us, and we are facing west.
        '''

        return self.__get_orientation() == VWOrientation.west and self.__found_wall()

    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        # Store the observation
        self.__observation = observation
        # Store the observation of yourself (for ease of access).
        self.__me = observation.get_center().get_actor_appearance()

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        # Once we've found the left wall, we can stop.
        if self.__facing_left_wall():
            print("I am at the left wall - success!")
            return VWIdleAction()
        # If we're heading the right way, move forward (in search of a wall).
        elif self.__get_orientation() == VWOrientation.west:
            return VWMoveAction()
        # Otherwise, keep turning until we're oriented correctly.
        # Note: this is not optimal, as sometimes turning left would be faster overall.
        else:
            return VWTurnAction(VWDirection.right)


if __name__ == "__main__":
    run(default_mind=MyMind(), skip=True)

```

## Finding a corner

<p align="justify">The goal of this code is to make the <code>VWCleaningAgent</code> find and go to any corner of the grid.</p>

```python
#!/usr/bin/env python3

from typing import Iterable, Tuple, Union

from pystarworldsturbo.common.message import BccMessage

from vacuumworld import run
from vacuumworld.model.actor.appearance.vwactor_appearance import VWActorAppearance
from vacuumworld.model.actor.mind.surrogate.vwactor_mind_surrogate import VWActorMindSurrogate
from vacuumworld.model.actions.vwidle_action import VWIdleAction
from vacuumworld.model.actions.vwmove_action import VWMoveAction
from vacuumworld.model.actions.vwturn_action import VWTurnAction
from vacuumworld.model.actions.vwactions import VWAction
from vacuumworld.common.vwobservation import VWObservation
from vacuumworld.common.vworientation import VWOrientation
from vacuumworld.common.vwdirection import VWDirection


class MyMind(VWActorMindSurrogate):
    '''
    The goal of this surrogate mind is to make the actor directly face the left wall.
    '''

    def __init__(self) -> None:
        super(MyMind, self).__init__()

        self.__facing_left_wall: bool = False

    def revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None:
        # Store the observation
        self.__observation = observation

        # We are done.
        if not self.__facing_left_wall and self.__get_own_appearance().is_facing_west() and self.__observation.is_wall_immediately_ahead():
            print("I am at the left wall - success!")

            self.__facing_left_wall = True
        # One more step.
        elif not self.__facing_left_wall and self.__get_own_appearance().is_facing_west() and self.__observation.is_wall_one_step_ahead():
            print("Almost there! One more step and I'll be at the left wall.")

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        # Once we have found the left wall, we remain idle.
        if self.__facing_left_wall:
            return VWIdleAction()
        # If we are heading the right way, move forward (in search of a wall).
        elif self.__get_own_appearance().is_facing_west():
            return VWMoveAction()
        # If we are facing north, turn left.
        elif self.__get_own_appearance().is_facing_north():
            return VWTurnAction(VWDirection.left)
        # Otherwise (i.e., facing east or south), turn right.
        else:
            return VWTurnAction(VWDirection.right)

    def __get_own_appearance(self) -> VWActorAppearance:
        '''
        Convenience method to get the `VWActorAppearance` of the `VWActor` this surrogate mind refers to.
        '''
        return self.__observation.get_center().get_actor_appearance()


if __name__ == "__main__":
    run(default_mind=MyMind(), skip=True)

```


## More examples

<p align="justify">More examples can be found in <a href="https://github.com/dicelab-rhul/vacuumworld/tree/main/examples">this</a> folder. You can also find the same examples in the <code>examples</code> directory of your cloned <code>vacuumworld</code> directory.</p>