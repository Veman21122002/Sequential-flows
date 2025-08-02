# 🤖 LangGraph LLM Workflows

This repository showcases two simple LangGraph workflows built using [LangChain](https://www.langchain.com/), [LangGraph](https://github.com/langchain-ai/langgraph), and [Ollama](https://ollama.com/) with the `mistral` model. These workflows demonstrate how to construct graph-based LLM pipelines for modular and interpretable reasoning.

## 📂 Notebooks Included

### 1. `llms_langgraph.ipynb`

This notebook implements a **basic LangGraph flow**:

- Accepts a question as input.
- Sends the question to an LLM (Mistral via Ollama).
- Returns the generated answer.

#### Graph Flow:

START ➝ llm_qa ➝ END

- The `llm_qa` node formats the prompt and calls the model.
- The final state contains both the input question and the generated answer.

---

### 2. `prompt_chaining.ipynb`

This notebook demonstrates **chaining multiple prompt steps** using LangGraph. Useful for:

- Multi-stage reasoning
- Decomposing prompts
- Prompt engineering experiments

The structure allows for extending more complex workflows by combining different types of LLM prompts and processing logic.

---

## 🛠️ Setup Instructions

### 1. Install Dependencies

```bash
pip install langgraph langchain langchain_ollama
```
2. Run Ollama with Mistral
Make sure Ollama is installed and running:
```
ollama run mistral
```
✅ Example Usage

In llms_langgraph.ipynb, try this input:


initial_state = {
    "question": "How far is the moon from Earth (in kilometers)? Answer in 10 words."
}

Example Output:
The moon is around 384,400 kilometers away from Earth.

### 📈 Graph Visualization
LangGraph provides Mermaid-based visualization to see the flow structure:

workflow.get_graph().draw_mermaid_png()
This helps in understanding and debugging your graph logic visually.

### 📄 Files
File Name -------->	Description

llms_langgraph.ipynb---->	Single-node graph for question answering

prompt_chaining.ipynb	---->Multi-step prompt chaining using LangGraph

.gitignore	---->Ignores cache files and unnecessary artifacts
