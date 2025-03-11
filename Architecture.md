## What is GraphRAG?

**Retrieval-Augmented Generation (RAG)** is a technology designed to accurately interpret a query and retrieve relevant information to incorporate into the response (**Patrick Lewis et al., 2020, arXiv:2005.11401**).

This approach leverages **vectorization** of both the query and a knowledge base (KB), measures the **similarity** between the query vector and KB vectors, and uses a **ranking mechanism** to extract the most relevant information. RAG was developed to **reduce hallucinations** typical of LLMs and to **"replace" fine-tuning** when resources and time for training are limited. Although this approach helps the model in the challenging task of being **explainable**, it struggles in certain situations. For example, **RAG has difficulty connecting multiple points** within a knowledge base and **understanding holistic knowledge**, making it less effective when dealing with **large documents and extensive KBs**.

To address these issues, Microsoft has explored a new approach that extends the classic RAG by integrating **knowledge graphs** (Zirui Guo et al., 2024, [[10.48550/arXiv.2402.16130](https://doi.org/10.48550/arXiv.2402.16130)]. The primary purpose of knowledge graphs is to uncover hidden relationships across different heterogeneous data repositories. This process was traditionally time-consuming and manual but highly valuable for various tasks. With the advent of LLMs and recent studies, knowledge graphs have become an extremely useful tool for enhancing the capabilities of RAG-based LLM systems. Specifically, the knowledge graph serves as:

- A **data store** for information retrieval.
- A **semantic structure** for extracting vector chunks.

Traditional RAG systems search for relationships and similarities in a text database. **GraphRAG** enhances this approach by incorporating the graph into the database. It not only searches for entities similar to the user's query but also retrieves related entities and descriptions, thereby adding more contextually relevant information.

The advantages of **GraphRAG** are:

1. **Structured Representation**: Unlike vectors in a database, GraphRAG uses graphs composed of nodes (entities) and edges (relationships) to create a network that captures the complexity of contextual dependencies.
2. **Contextual Knowledge**: It is ideal for recognizing triple relationships such as subject-predicate-object.
3. **Explainability**: It improves the model's transparency by showing the relationships and entities used, helping users gain more trust in the system.

## Architecture Overview

Let us recall our goal: we aim to create a tool that can assist users in summarizing and verifying whether the terms and conditions of websites and services comply with the GDPR. The decisions and engineering process behind the development of the tool have been documented in another document (link, if available); below, we will instead outline the architectural solution adopted and the results obtained through a small testing campaign. The architecture is as follows:

### Version 1.0.0
![Diagramma senza titolo drawio](https://github.com/user-attachments/assets/04bdb239-3385-4012-9774-8803bfe065d6)

### Version 1.1.0
![Screenshot 2025-03-08 174829](https://github.com/user-attachments/assets/72eb2766-f7a7-4969-9d39-c2bb26ed447d)

The difference between the two architectures is mainly related to the use of DeepSeek as a Reasoner, whose purpose, with reference to the CaCo-CoT paradigm, is to evaluate the LLM's response: if the evaluation outcome is negative, the LLM will have to reformulate the response.

The user will input instructions through a web page created with **Streamlit**. The system will then send the prompt to the framework used, **LightRag** (Zirui Guo et al., 2024, https://doi.org/10.48550/arXiv.2410.05779), an environment that combines the simple RAG (Retrieval-Augmented Generation) approach with a newer approach called **GraphRAG**. The model, leveraging this framework, will create a graph of entities and relationships using the data available in the knowledge base. This graph, along with the data in the knowledge base, will be consulted to respond to the user's query. 

As previously mentioned, our model has been built using a **multi-agent approach**. Specifically, there is a **single agent** that responds to the user's query (in our case, it will be Llama). However, the response is not only provided to the client but is also evaluated by a **second agent**, which acts as the model's **evaluator** (in our case, it will be DeepSeek). The core idea is that the **evaluator**, using a **CoT approach**, assesses the correctness of the first agent’s response. If the response **passes the evaluator’s check**, the execution ends. Otherwise, the evaluator prompts the **reasoning agent** to generate a new response.