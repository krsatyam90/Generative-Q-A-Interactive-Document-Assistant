# GemmaDoc

**Document Q&A** · [Portfolio](https://github.com/krsatyam90/product-portfolio)

Can a reader verify a PDF answer without rereading the entire document?

```mermaid
flowchart LR
  A["PDF pages"] --> B["FAISS search"] --> C["Answer and excerpts"]
  style A fill:#fff2cb,stroke:#87532c,color:#241d18
  style B fill:#ffcfba,stroke:#a23f20,color:#241d18
  style C fill:#28221e,stroke:#28221e,color:#ffffff
```

## Where to start

```bash
git clone https://github.com/krsatyam90/Generative-Q-A-Interactive-Document-Assistant.git gemmadoc
cd gemmadoc
```

Open the [document Q&A notebook](Generative_Q%26A_Interactive_Document_Assistantipynb.ipynb) and review the [interface preview](overlook.png). The notebook is the entry point. Install the dependencies in an isolated notebook environment using the filename in this repository.

```bash
python -m pip install -r Requrement.txt
```

The workflow uses LangChain to load PDF pages, Google embeddings to represent passages, FAISS to retrieve them and ChatGroq to draft the response. Configure GROQ_API_KEY and GOOGLE_API_KEY privately. Use public sample documents because text can leave your machine. Review notebook cells before running any sharing or tunnel commands.

## A two-question test

Create a one-page policy with the sentence “Returns are accepted within 14 days of delivery.”

| Ask | What a reviewer should see |
| --- | --- |
| How long do I have to return an item? | 14 days from delivery, with the original passage |
| Who pays for return shipping? | A clear statement that the page leaves this unspecified |

If the right passage is absent, inspect retrieval first. If it appears beside an invented shipping rule, focus on the answer step. Score these failures separately.

[Explore a related simulation on stale citations](https://github.com/krsatyam90/product-portfolio/tree/main/projects/claim-check)
