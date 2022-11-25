# Other examples

<p align="justify">Here are a few additional examples of how to code certain behaviours in VacuumWorld.</p>

## Facing the left wall

<p align="justify">The goal of this code is to make the <code>VWCleaningAgent</code> directly face the left wall of the grid. It is accomplished without using the <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Wall">Wall API</a>. Therefore, it is not optimal. How to make it optimal is left to the reader as an exercise.</p>

```python
#!/usr/bin/env python3

from typing import Iterable, Tuple, Union, Optional

from pystarworldsturbo.common.message import BccMessage

from vacuumworld import run
from vacuumworld.model.actor.vwactor_appearance import VWActorAppearance
from vacuumworld.model.actor.actor_mind_surrogate import ActorMindSurrogate
from vacuumworld.model.actions.idle_action import VWIdleAction
from vacuumworld.model.actions.move_action import VWMoveAction
from vacuumworld.model.actions.turn_action import VWTurnAction
from vacuumworld.model.actions.vwactions import VWAction
from vacuumworld.common.observation import Observation
from vacuumworld.common.orientation import Orientation
from vacuumworld.common.direction import Direction


class MyMind(ActorMindSurrogate):
    '''
    The goal of this surrogate mind is to make the actor face the left wall.

    Since it does not use the Wall API, it is not optimal.

    Your task is to improve it by means of the Wall API, so to save some cycles.
    '''

    def __init__(self) -> None:
        super(MyMind, self).__init__() 

    def __found_wall(self) -> bool:
        '''If the stored forward observation is a wall return True, otherwise False.'''

        return self.__observation.get_forward() is None

    def __get_orientation(self) -> Optional[Orientation]:
        '''Returns the `Orientation` of the `VWActor` in the stored `Observation`.'''

        return self.__me.get_orientation() if self.__me is not None else None

    def __facing_left_wall(self) -> bool:
        '''
        Returns whether the `VWActor` is facing the left wall.

        We are facing the left wall if there is a wall in front of us, and we are facing west.
        '''

        return self.__get_orientation() == Orientation.west and self.__found_wall()

    def revise(self, observation: Observation, messages: Iterable[BccMessage]) -> None:
        # Store the observation
        self.__observation: Observation = observation
        # Store the observation of yourself (for ease of access).
        self.__me: Optional[VWActorAppearance] = observation.get_center().get_actor_appearance() if observation.get_center() is not None else None

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        # Once we've found the left wall, we can stop.
        if self.__facing_left_wall():
            print("I am at the left wall - success!")
            return VWIdleAction()
        # If we're heading the right way, move forward (in search of a wall).
        elif self.__get_orientation() == Orientation.west:
            return VWMoveAction()
        # Otherwise, keep turning until we're oriented correctly.
        # Note: this is not optimal, as sometimes turning left would be faster overall.
        else:
            return VWTurnAction(Direction.right)


if __name__ == "__main__":
    run(default_mind=MyMind(), skip=True)

```

## Finding a corner

<p align="justify">The goal of this code is to make the <code>VWCleaningAgent</code> find any corner of the grid. It is accomplished without using the <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Wall">Wall API</a>. Therefore, it is not optimal. How to make it optimal is left to the reader as an exercise.</p>

```python
#!/usr/bin/env python3

from typing import Iterable, Tuple, Union
from unittest import skip

from pystarworldsturbo.common.message import BccMessage

from vacuumworld import run
from vacuumworld.model.actor.actor_mind_surrogate import ActorMindSurrogate
from vacuumworld.model.actions.idle_action import VWIdleAction
from vacuumworld.model.actions.vwactions import VWAction
from vacuumworld.model.actions.move_action import VWMoveAction
from vacuumworld.model.actions.turn_action import VWTurnAction
from vacuumworld.common.observation import Observation
from vacuumworld.common.direction import Direction


class MyMind(ActorMindSurrogate):
    '''
    The goal of this surrogate mind is to find any corner of the grid.

    Since it does not use the Wall API, it is not optimal.

    Your task is to improve it by means of the Wall API, so to save some cycles.
    '''

    def __init__(self) -> None:
        super(MyMind, self).__init__()

    def revise(self, observation: Observation, messages: Iterable[BccMessage]) -> None:
        # We store our observation.
        self.__observation: Observation = observation

    def decide(self) -> Union[VWAction, Tuple[VWAction]]:
        # If we've found a corner, don't do anything else.
        if self.__in_corner():
            print("I found a corner")
            return VWIdleAction()
        # If we can see a wall, turn.
        # Note: this is not optimal, as sometimes turning left would be faster overall.
        elif self.__wall_ahead():
            return VWTurnAction(Direction.right)
        # Otherwise move forward.
        else:
            return VWMoveAction()

    def __wall_ahead(self) -> bool:
        '''
        Returns whether or not the forward location exists.

        Equivalent to `self.__observation.is_wall_immediately_ahead()` via Wall API.
        '''

        return self.__observation.get_forward() is None

    def __wall_right(self) -> bool:
        '''
        Returns whether or not the right location exists.

        Equivalent to `self.__observation.is_wall_immediately_to_the_right()` via Wall API.
        '''

        return self.__observation.get_right() is None

    def __wall_left(self) -> bool:
        '''
        Returns whether or not the left location exists.

        Equivalent to `self.__observation.is_wall_immediately_to_the_left()` via Wall API.
        '''

        return self.__observation.get_left() is None

    def __in_corner(self) -> bool:
        '''
        Returns whether or not the actor is in a corner of the grid.

        We know we're looking at a corner when there's a wall in front of us, and on
        one of our sides.
        '''

        return self.__wall_ahead() and (self.__wall_left() or self.__wall_right())


if __name__ == "__main__":
    run(default_mind=MyMind(), skip=True)

```


## More examples

<p align="justify">More examples can be found in <a href="https://github.com/dicelab-rhul/vacuumworld/tree/main/examples">this</a> folder. You can also find the same examples in the <code>examples</code> directory of your cloned <code>vacuumworld</code> directory.</p>