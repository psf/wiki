# AI Agents

An AI agent is a program that puts a language model in a loop: the model is given a goal, a set of tools it may call, and the history so far. On each turn it either calls a tool or returns an answer, and the loop continues until the goal is reached or a step limit is hit. The model decides when to call a tool through function calling: each tool is described as a name with a JSON schema for its arguments.

## Building blocks

- **Tools** -- ordinary Python functions with typed arguments, or remote tool servers accessed through the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP). The official Python SDK is [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk).
- **State and memory** -- the message history, a scratchpad, or an external store such as a vector database for longer-term memory.
- **Control flow** -- the loop itself: a single agent with tools, a graph or state machine, or several agents handing work to each other.
- **Guardrails and limits** -- validation of tool arguments, human approval for sensitive actions, and token or step budgets.

## Frameworks

| Framework | Notes |
| --- | --- |
| [LangGraph](https://github.com/langchain-ai/langgraph) | stateful graph orchestration for long-running agents, from the LangChain project |
| [LangChain](https://github.com/langchain-ai/langchain) | high-level agent abstractions and a large catalogue of integrations |
| [LlamaIndex](https://github.com/run-llama/llama_index) | data framework with workflows and agents for document-centric applications |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | lightweight agents, handoffs, guardrails and tracing; provider-agnostic |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | type-safe agents and structured outputs built around Pydantic |
| [CrewAI](https://github.com/crewAIInc/crewAI) | role-playing multi-agent crews organised around tasks |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | Microsoft's successor to AutoGen and Semantic Kernel, for Python and .NET |
| [Google ADK](https://github.com/google/adk-python) | Agent Development Kit: code-first agents with evaluation and deployment tooling |
| [smolagents](https://github.com/huggingface/smolagents) | minimal agent library from Hugging Face, focused on code-writing agents |
| [DSPy](https://github.com/stanfordnlp/dspy) | declarative modules and optimizers for language model programs |
| [Haystack](https://github.com/deepset-ai/haystack) | pipelines and agents with a focus on retrieval |

[AutoGen](https://github.com/microsoft/autogen) is archived and no longer maintained by Microsoft; new projects are directed to the Microsoft Agent Framework.

## Evaluation and observability

- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) -- evaluate agent trajectories and tool use
- [Langfuse](https://github.com/langfuse/langfuse) and [Arize Phoenix](https://github.com/Arize-ai/phoenix) -- tracing of model calls and tool calls
- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) -- shared attribute names for traces and metrics
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) -- validators for model outputs

## See also

- [LargeLanguageModels](LargeLanguageModels) -- model clients, local inference and fine-tuning
- [RetrievalAugmentedGeneration](RetrievalAugmentedGeneration) -- giving agents access to documents
- [PythonForArtificialIntelligence](PythonForArtificialIntelligence) -- broader AI and machine learning library list
