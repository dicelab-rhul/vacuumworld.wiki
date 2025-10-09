# LLM API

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
* Your class must override <code>revise()</code>, <code>decide()</code>, and <code>parse_gemini_response()</code>.
* Use the <a href="#VacuumWorld-LLM-API">VacuumWorld LLM API</a> to send prompts to the LLM, and get responses. You can do that in both <code>revise()</code> and <code>decide()</code>. 
* <code>parse_gemini_response(self, response: GenerateContentResponse) -> VWAction</code> is the method that you should use to generate a valid <code>VWAction</code> from an LLM response within <code>decide()</code>.

## VacuumWorld LLM API
* <p align="justify"><code></code></p>
* <p align="justify"><code></code></p>
* <p align="justify"><code></code></p>
* <p align="justify"><code></code></p>
* <p align="justify"><code></code></p>
* <p align="justify"><code></code></p>
* <p align="justify"><code></code></p>
* <p align="justify"><code></code></p>