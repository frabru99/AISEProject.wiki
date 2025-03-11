# SysML
####  Block Diagram (first version)
![BD_v1 0 0](https://github.com/user-attachments/assets/64227f36-e47e-47f7-9f04-53f667f7db7d)

The diagram represents the architecture of **LightPrivacy**, a Retrieval-Augmented Generation (RAG) system that integrates language models and a web interface for user interaction. At its core, **LightRAG** manages knowledge insertion and querying through a Knowledge Base, storing generated responses in a JSON cache. To process data, LightRAG relies on **RAG**, a module that utilizes a Knowledge Graph to structure information and handles JSON files containing documents, text chunks, and entity relationships.

Interaction with the language model is facilitated through **Ollama**, which serves as a REST interface for communicating with **Llama3.1**, an 8-billion-parameter model with a maximum context window of 32,768 tokens. To support semantic retrieval, the system employs **nomic-embed-text**, an embedding module with a vector dimension of 768 and a maximum token capacity of 8,192.

Overall, LightPrivacy combines graph-based search techniques with artificial intelligence to provide precise responses, leveraging an efficient system for storing and retrieving information.

## Block Diagram (last version)
![BD_v1 1 0](https://github.com/user-attachments/assets/af8df498-4bbf-4c5e-a65a-24e150ad1718)

The main difference with respect to the previous diagram is the introduction of **DeepSeek-R1**, which suggests an improvement in handling **longer-context reasoning** and **enhanced embedding capabilities**, allowing for more efficient knowledge-based interactions. This architecture is designed to offer a **scalable and efficient AI-powered knowledge retrieval system**.

# UML
## Sequence Diagram 1.0.0 version
![1 0 0](https://github.com/user-attachments/assets/b84efd9e-9846-4bf6-b60a-13ed352aed1e)

## Sequence Diagram 1.1.0 version
![1 1 0](https://github.com/user-attachments/assets/639ef9b0-ea92-4d0f-8b37-1c43ac74e9b6)

These two diagrams describe the workflow of a generic user interation with LightPrivacy: as previously mentioned, the 1.1.0 version differs from the oldest (1.0.0) due to the use of a LLM Reasoner in order to evaluate the LLM's response.
