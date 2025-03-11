### Introduction

While the section dedicated to innovation focuses on the process of creating and developing our system, this section presents a concise study of the problem at hand. The central questions guiding this research are:

- How can we make a **Large Language Model (LLM)** more **explainable**?
- How do we verify if the reasoning of an LLM is **faithful** and **causally consistent**?

In the context of **explainability**, our goal is to investigate methodologies that allow users to not only see the outputs of an LLM but also understand the underlying processes and logic that led to those outputs. This involves addressing the so-called **"black-box"** nature of LLMs, making them more transparent in their reasoning.

On the other hand, ensuring that the **reasoning is faithful** means that the LLM's outputs should accurately reflect the information and logic presented during the process. Moreover, **causal consistency** involves ensuring that the model’s reasoning follows a **coherent, causal structure**, where the response is derived from the correct set of assumptions and reasoning steps, rather than spurious or inconsistent influences.

### Correlation vs Causation in Inference
In causal inference, it is crucial to distinguish between **correlation** and **causality**. The mathematical definition P(Y|do(X)) provides the tool to make this distinction.

- **Correlation** (P(Y|X)): This denotes that two variables X and Y tend to vary together, but does not indicate any causal relationship.

- **Causality** (P(Y|do(X))): This involves actively intervening in the system to isolate the effect of X on Y.

The **Average Treatment Effect (ATE)**, quantifies the effect of an intervention by comparing the expected values of Y before and after treatment:

$$ATE = E(Y|do(X))-E(Y)$$

This measures how much Y changes due to intervening on X, capturing the causal impact.

### Causal Structure of our System

![image](https://github.com/user-attachments/assets/8a5f7c50-e677-4456-849b-f65803f648f0)

Our experiment confirms that the model follows a **Type I - Causal Chain SCM**:

$$Z\to X\to Y$$

where:

- Z: Initial instruction
- X: Reasoning process
- Y: Final response

In this structure, Y is determined entirely by the reasoning process (X) rather than being directly influenced by the instruction (Z). This ensures a **step-by-step** causal reasoning approach instead of jumping to conclusions.

### Integration of LightRAG

The use of **LightRAG** enhances this causal structure by:

- Strengthening consistency in the **Chain of Thought (CoT)**

- Improving separation between **Z** (instruction) and **X** (reasoning process)

- Increasing **coherence** and reducing direct influence from **Z**

However, this method introduces possible biases. Errors in the knowledge graph could distort reasoning, leading to a **Type III - Full Connection SCM**:

$$Z \to Y \leftarrow X$$

where Y is influenced both by the reasoning process (X) and external sources (Z), reducing causal isolation.

### Conclusion

Understanding the causal structure of LLMs is essential for optimizing their reasoning process. By leveraging **causal interventions** and integrating **LightRAG**, we can enhance structured reasoning while mitigating external biases. Future work will explore methods to minimize the risks of transitioning into a **Type III SCM** and improve model robustness.

## Research Documentation

Finally, an attached **thesis** presents the experiments and observations conducted during this study. This document consolidates the findings, providing a detailed analysis of the various trials and their outcomes. It serves as a comprehensive record of the research process, offering insights into:

- The challenges encountered
- The methodologies employed
- The conclusions drawn from the data

[📄 Leggi il documento](https://github.com/frabru99/AISEProject/raw/main/docs/Research_report.pdf)
