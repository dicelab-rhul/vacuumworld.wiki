Automated Decision Making
=========================

<p align="justify">
Each actor in the environment is organised along the lines of the agent architecture described <a href="https://link.springer.com/chapter/10.1007/978-3-540-85029-8_9">here</a>, but simplified for the purposes of this course. Actors have a body to situate them in an environment and a mind that provides them with an autonomous decision-making capability. The mind runs in a <code>perceive</code>-<code>revise</code>-<code>decide</code>-<code>execute</code> cycle. While <code>perceive</code> and <code>execute</code> are provided at the platform level, revise and decide must be implemented in a surrogate mind which lives inside the mind itself. The surrogate mind for each kind of agent must then be passed to the platform for the simulation to be possible. More information on how to build a surrogate mind and how to pass it to the platform can be found [[here|6)-Installing-and-Running#run]].
</p>


## Revise
**Signature:** `revise(self, observation: Observation, messages: Iterable[BccMessage]) -> None`
<p align="justify">
The revise method changes the internal state of the mind, if applicable, given what the agent has perceived at a specific cycle. The perceptions of the agent include two main components:  observations -- what the agent has seen, and messages -- what the agent has been told by other agents. This method should be thought of as the agent's ability to draw new knowledge and beliefs from its perceptions. If you simply record the most recent observations in revise and do not implement any further processing/reasoning of these observations by updating additional variables, then you obtain a purely reactive agent. Section <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/4)-Perceptions">4 Prceptions</a> provides more details on agent perception.</p>


## Decide
**Signature:** `decide(self) -> Union[VWAction, Tuple[VWAction]]`
<p align="justify">
The decide method implements an agent's decision making ability. An agent may attempt one physical action and one communicative action per environment cycle. Section <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/8)-Teleoreactive"> 8 Teleoreactivity </a> provides details of a paradigm that you may choose to follow when writing the decide method. Section <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/5)-Actions"> 5 Actions </a> provides details on the actions that may be attempted by an agent.</p>

