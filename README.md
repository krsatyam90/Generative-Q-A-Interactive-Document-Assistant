# Finding the passage behind a PDF answer

A return policy says a customer has 14 days to send an item back. It says nothing about who pays for shipping. I wanted to see whether a reader could spot that distinction without searching the whole PDF.

## Run the local demo

Use Python 3.11 or 3.12 in a virtual environment.

```sh
python -m pip install -r requirements-local.txt
python local_app.py
```

Open [the local reader](http://127.0.0.1:5055), paste the policy, and ask about the deadline. Then ask about shipping. Look at the passage itself. A high similarity score can still leave the question unanswered.

The app ranks sentences using TF-IDF and cosine similarity and returns up to four excerpts with page numbers. Text PDFs work directly. Scans need OCR. Drafting through a local Ollama model is optional. To run the checks, install pytest and run `python -m pytest test_local.py`.

## Earlier experiment

The [research notebook](document_qa.ipynb) explores Google embeddings, FAISS and a Groq chat model. It uses older LangChain imports and needs separate provider settings. Use only sample documents with hosted providers. The local demo above is the supported starting point.

I extended this exercise in [Document Intelligence](https://github.com/krsatyam90/LLM-Powered-Document-Intelligence-Platform) to check for conflicting time limits across retrieved passages.
