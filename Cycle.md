# Automated Decision Making

<p align="justify">
Each <code>VWActor</code> (<code>VWCleaningAgent</code> or <code>VWUser</code>) in the <code>VWEnvironment</code> is organised along the lines of the agent architecture described <a href="https://link.springer.com/chapter/10.1007/978-3-540-85029-8_9">here</a>, but simplified for the purposes of this course. Each <code>VWActor</code> has a body to situate them in an environment and a <code>VWMind</code> that provides them with an autonomous decision-making capability. The <code>VWActor</code> runs in a <code>perceive()</code>=><code>revise()</code>=><code>decide()</code>=><code>execute()</code> cycle. The platform provides the implementation of <code>perceive()</code> and <code>execute()</code> for each <code>VWCleaningAgent</code>. On the contrary, <code>revise()</code> and <code>decide()</code> must be implemented in a surrogate mind (i.e., a subclass of <code>VWActorMindSurrogate</code>) which lives inside the <code>VWMind</code> itself. The surrogate mind for each kind of <code>VWCleaningAgent</code> must then be passed to the platform for the simulation to be possible. More information on how to build a surrogate mind and how to pass it to the platform can be found [[here|Installing-and-Running#How to run VacuumWorld]].
</p>

## Revise
**Signature:** `revise(self) -> None`
<p align="justify">
The <code>revise()</code> method may change the internal state of the surrogate mind, given what the <code>VWActor</code> has perceived at a specific cycle. The perceptions of the agent include two main components: <code>VWObservation</code> (what the agent has seen), and <code>Iterable[BccMessage]</code> (what the agent has been told by other agents). This method should be thought of as the agent's ability to draw new knowledge and beliefs from its perceptions. Perceptions (and how to access them) are described in detail <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Perceptions">here</a>.</p>

## Decide
**Signature:** `decide(self) -> Iterable[VWAction]`
<p align="justify">
The <code>decide()</code> method implements a <code>VWActor</code>'s decision making ability. A <code>VWActor</code> may attempt one <code>VWPhysicalAction</code> and one <code>VWCommunicativeAction</code> per cycle. At least one <code>VWAction</code> must be attempted by each <code>VWActor</code> per cycle. As such, <code>decide()</code> must return an <code>Iterable[VWAction]</code> whose contents respect the aforementioned limitations. The preferred paradigm for implementing <code>decide()</code> is the Teleoreactive one, described in detail <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Teleoreactive-Programming">here</a>. A comprehensive list of the actions that may be attempted by a <code>VWActor</code> is available <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Actions">here</a>.</p>

