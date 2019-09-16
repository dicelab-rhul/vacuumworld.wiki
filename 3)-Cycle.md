Automated Decision Making
=========================

Each actor in the environment is organised along the lines of the agent
architecture described in [@Stefano2008], but simplified for the
purposes of this course. Actors have a *body* to situate themselves in
an environment and a *mind* that provides them with an autonomous
decision-making capability. The *mind* runs in a cycle calling the
following methods:

-   `revise`: The `revise` method changes the
    internal state of the mind, if applicable, given the perceptions of
    the agent at a specific cycle. Revise should be thought of as the
    agents ability to revise is beliefs about the environment and other
    agents. Belief revision may not be required, it is possible that an
    agent is purely reactive, acting based only on its most recent
    observation.

-   `do`: The `do` method is responsible for
    *physical* action. The returned action will be executed in the
    current environment cycle.

-   `speak`: The `speak` method is responsible
    for `communicative` action. The agent should decide on a message to
    send and where to send it. The returned action will be executed in
    the current environment cycle.
