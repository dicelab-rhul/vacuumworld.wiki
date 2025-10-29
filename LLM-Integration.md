# LLM integration

<p align="justify">
The LLM API allows agents to interact with a Large Language Model to assist during <code>revise()</code> and <code>decide()</code>.</p>

## General info

<p align="justify">The <code>VWLLMActorMindSurrogate</code> class automatically instantiates a Gemini LLM client upon creation. The model is specified in the <code>config.json</code> file, and should not be changed.</p>

## Getting started

* <p align="justify">Create a Gemini AI API key <a href="https://aistudio.google.com">here</a>.</p>
* <p align="justify">Create a <code>.env</code> file is the same directory where you plan to store your agent mind file. Its contents should be as follows (replace <code><your-gemini-api-key></code> with your actual API key):</p>
```
GEMINI_API_KEY=<your-gemini-api-key>
```
* <p align="justify">Create a new Python file containing a class that inherits from <code>VWLLMActorMindSurrogate</code></p>
* <p align="justify">Override <code>revise()</code>, <code>decide()</code>, and <code>parse_gemini_response()</code>.</p>
* <p align="justify">Use the <a href="#VacuumWorld-LLM-API">VacuumWorld LLM API</a> to send prompts to the LLM, and get responses. You can do that in both <code>revise()</code> and <code>decide()</code>.</p>

### Must override

In addition to the usual <code>revise()</code> and <code>decide()</code>, you must override the following methods in your class:
* <p align="justify"><code>parse_gemini_response(self, response: GenerateContentResponse) -> VWAction</code> is the method that the systems uses to generate a valid <code>VWAction</code> from an LLM response.</p>
* <p align="left"><code>backup_decide_after_llm_error(self, original_prompt: str, error: ClientError, action_superclass: type[VWPhysicalAction | VWCommunicativeAction]) -> VWAction</code> is the method that is called as a backup if the LLM-based decision failed with an error.</p>

## VacuumWorld LLM API

The following methods are available to all classes inheriting from <code>VWLLMActorMindSurrogate</code>.
* <p align="justify"><code>provide_context(self, context: str) -> tuple[PyOptional[GenerateContentResponse], PyOptional[dict[str, Any]]]</code>: Provides context to the Gemini model for generating a response. The <code>context</code> parameter is a string containing the context to be provided to the Gemini model. Returns a tuple where the first element is a <code>PyOptional</code> containing the <code>GenerateContentResponse</code> if the query was successful, or empty if an error occurred. The second element is a <code>PyOptional</code> containing a dictionary with error details if an error occurred, or empty if the query was successful. Useful in <code>revise()</code>.</p>
* <p align="justify"><code>decide_physical_with_ai(self, prompt: str) -> VWPhysicalAction</code>: makes the LLM generate a <code>VWPhysicalAction</code> from a prompt in <code>decide()</code>. The <code>parse_gemini_response()</code> method must be properly overridden for this to work. If an error occurs while querying the Gemini model, the <code>backup_decide_after_llm_error()</code> method (which must be properly overridden) is called to obtain a fallback action.</p>
* <p align="justify"><code>decide_communicative_with_ai(self, prompt: str) -> VWCommunicativeAction</code>: makes the LLM generate a <code>VWCommunicativeAction</code> from a prompt in <code>decide()</code>. The <code>parse_gemini_response()</code> method must be properly overridden for this to work. If an error occurs while querying the Gemini model, the <code>backup_decide_after_llm_error()</code> method (which must be properly overridden) is called to obtain a fallback action.</p>
* <p align="justify"><code>format_llm_response_object(self, response: GenerateContentResponse) -> str</code>: formats a <code>GenerateContentResponse</code> from the Gemini API into a human-readable JSON string with proper indentation. Useful for logging purposes in <code>parse_gemini_response()</code>.</p>
* <p align="justify"><code>format_llm_error(self, error: ClientError) -> str</code>: formats a <code>ClientError</code> from the Gemini API into a human-readable JSON string with proper indentation. Useful for debug purposes in <code>backup_decide_after_llm_error()</code>.</p>

## Example

```python
#!/usr/bin/env python3

from typing import Iterable, override

from vacuumworld import run
from vacuumworld.model.actions.vwactions import VWAction
from vacuumworld.model.actions.vwactions import VWPhysicalAction
from vacuumworld.model.actions.vwactions import VWCommunicativeAction
from vacuumworld.model.actions.vwbroadcast_action import VWBroadcastAction
from vacuumworld.model.actions.vwidle_action import VWIdleAction
from vacuumworld.model.actions.vweffort import VWActionEffort
from vacuumworld.model.actor.mind.surrogate.vw_llm_actor_mind_surrogate import VWLLMActorMindSurrogate

from google.genai.types import GenerateContentResponse
from google.genai.errors import ClientError


class MyMind(VWLLMActorMindSurrogate):
    def __init__(self) -> None:
        # A `.env` file must be present in the same directory as this script, containing the GEMINI_API_KEY variable.
        super(MyMind, self).__init__(dot_env_path=".env")

        # Add here all the attributes you need/want.

    @override
    def revise(self) -> None:
        # Do something with the observation, the messages, and the effort, as needed.

        # For demonstration purposes, we will print perceptions and effort.
        # Remove if not needed, or use a proper logging mechanism.
        print(f"Observation:\n{self.get_latest_observation().pretty_format()}")
        print(f"Messages: {[str(m) for m in self.get_latest_received_messages()]}")
        print(f"Current effort since the beginning of the simulation: {self.get_effort()}.")

    @override
    def decide(self) -> Iterable[VWAction]:
        # Replace this trivial decision process with something meaningful.
        return [self.decide_physical_with_ai(prompt="Unconditionally return 'VWIdleAction' (no quotes)."), VWBroadcastAction(message="Hello!", sender_id=self.get_own_id())]

    @override
    def backup_decide_after_llm_error(self, original_prompt: str, error: ClientError, action_superclass: type[VWPhysicalAction | VWCommunicativeAction]) -> VWAction:
        # Fallback decision process when an error occurs while querying the Gemini model.
        # Do something with the original prompt and the error, if needed.

        # For demonstration purposes, we will print the error details.
        # Remove if not needed, or use a proper logging mechanism.
        print(f"An error occurred while querying the Gemini model for a {action_superclass.__name__} with the prompt:\n{original_prompt}")
        print(f"Error details:\n{self.format_llm_error(error=error)}")

        # Return a default action as a fallback.
        return VWIdleAction()

    @override
    def parse_gemini_response(self, response: GenerateContentResponse) -> VWAction:
        # Parse the response from the Gemini model and return a valid VWAction.

        # For demonstration purposes, we will print the full response.
        # Remove if not needed, or use a proper logging mechanism.
        print(f"Gemini response:\n{self.format_llm_response_object(response=response)}")

        # For demonstration purposes, we will always return VWIdleAction.
        # In a real implementation, you would parse the response content to determine the appropriate action.
        return VWIdleAction()


if __name__ == "__main__":
    run(default_mind=MyMind(), efforts=VWActionEffort.REASONABLE_EFFORTS)
```