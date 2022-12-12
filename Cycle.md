# Automated Decision Making

<p align="justify">
Each actor in the environment is organised along the lines of the agent architecture described <a href="https://link.springer.com/chapter/10.1007/978-3-540-85029-8_9">here</a>, but simplified for the purposes of this course. Actors have a body to situate them in an environment and a mind that provides them with an autonomous decision-making capability. The mind runs in a <code>perceive()</code>=><code>revise()</code>=><code>decide()</code>=><code>execute()</code> cycle. While <code>perceive()</code> and <code>execute()</code> are provided at the platform level, <code>revise()</code> and <code>decide()</code> must be implemented in a surrogate mind which lives inside the mind itself. The surrogate mind for each kind of agent must then be passed to the platform for the simulation to be possible. More information on how to build a surrogate mind and how to pass it to the platform can be found [[here|Installing-and-Running#How to run VacuumWorld]].
</p>

## Revise
**Signature:** `revise(self, observation: VWObservation, messages: Iterable[BccMessage]) -> None`
<p align="justify">
The revise method changes the internal state of the mind, if applicable, given what the agent has perceived at a specific cycle. The perceptions of the agent include two main components:  observations -- what the agent has seen, and messages -- what the agent has been told by other agents. This method should be thought of as the agent's ability to draw new knowledge and beliefs from its perceptions. If you simply record the most recent observations in revise and do not implement any further processing/reasoning of these observations by updating additional variables, then you obtain a purely reactive agent. Perceptions are desribed in detail <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Perceptions">here</a>.</p>

## Decide
**Signature:** `decide(self) -> Union[VWAction, Tuple[VWAction]]`
<p align="justify">
The decide method implements an agent's decision making ability. An agent may attempt one physical action and one communicative action per environment cycle. The preferred paradigm for implementing the <code>decide()</code> method is the Teleoreactive one, described in detail <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Teleoreactive">here</a>. A comprehensive list of the actions that may be attempted by an agent is available <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Actions">here</a>.</p>

