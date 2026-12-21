# Large Language Models

Python libraries for working with large language models (LLMs): calling hosted models, running models locally, adapting them with fine-tuning, and evaluating the results. For the application patterns built on top of these libraries see [AIAgents](AIAgents) and [RetrievalAugmentedGeneration](RetrievalAugmentedGeneration); the older broad list is [PythonForArtificialIntelligence](PythonForArtificialIntelligence).

## Official API clients

- [openai](https://github.com/openai/openai-python) -- OpenAI's Python client, also used with the many services that expose an OpenAI-compatible API
- [anthropic](https://github.com/anthropics/anthropic-sdk-python) -- official client for the Claude API
- [google-genai](https://github.com/googleapis/python-genai) -- Google's SDK for the Gemini API and Vertex AI

## Local inference and serving

- [transformers](https://github.com/huggingface/transformers) -- the reference library for loading Hugging Face models and tokenizers
- [vLLM](https://github.com/vllm-project/vllm) -- high-throughput serving engine with an OpenAI-compatible server
- [llama.cpp](https://github.com/ggml-org/llama.cpp) -- inference for GGUF models, with [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) bindings
- [Ollama](https://github.com/ollama/ollama) -- local model runner with a REST API and Python client
- [text-embeddings-inference](https://github.com/huggingface/text-embeddings-inference) -- server for Hugging Face embedding and reranking models

## Training and fine-tuning

- [datasets](https://github.com/huggingface/datasets) -- dataset loading and processing
- [accelerate](https://github.com/huggingface/accelerate) -- device placement and distributed launch helpers
- [peft](https://github.com/huggingface/peft) -- LoRA and other parameter-efficient fine-tuning methods
- [trl](https://github.com/huggingface/trl) -- supervised fine-tuning, reward modelling and RL trainers built on transformers
- [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) -- 8-bit and 4-bit quantization for training and inference
- [Unsloth](https://github.com/unslothai/unsloth) -- optimized fine-tuning for popular open models

## Orchestration and structured output

- [LangChain](https://github.com/langchain-ai/langchain) and [LangGraph](https://github.com/langchain-ai/langgraph) -- integrations and stateful agent graphs
- [LlamaIndex](https://github.com/run-llama/llama_index) -- data framework for LLM applications
- [Haystack](https://github.com/deepset-ai/haystack) -- pipelines and agents for search and question answering
- [DSPy](https://github.com/stanfordnlp/dspy) -- declarative modules and optimizers for language model programs
- [Pydantic](https://docs.pydantic.dev/) -- schema validation, widely used for structured outputs and tool arguments

## Evaluation and observability

- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) -- benchmark harness for language models
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) -- framework for evaluating LLM applications
- [Langfuse](https://github.com/langfuse/langfuse) and [Arize Phoenix](https://github.com/Arize-ai/phoenix) -- tracing and evaluation for LLM applications
- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) -- shared attribute names for traces and metrics

## Serving an API

LLM-backed features are commonly wrapped in an HTTP API; see [WebFrameworks](../web/WebFrameworks) for the web frameworks, such as [Flask](../web/Flask) and FastAPI, that are used to serve them.
