# Document retrieval with LangChain

These notebooks explore the retrieval step of retrieval-augmented generation (RAG). They turn documents into smaller passages and use embeddings to find passages related to a query.

## Notebook guide

| Start here | What to look for |
| --- | --- |
| [Document loaders](document.ipynb) | How text files, folders and PDFs become LangChain documents with metadata |
| [Chunking practice](practice.ipynb) | How a recursive text splitter divides PDF content into passages |
| [PDF retrieval](pdf_loader.ipynb) | How Sentence Transformers, Chroma and cosine similarity support semantic search |

## Try an experiment

Open the notebooks in Jupyter, review the dependency cells and replace local file paths with a PDF you can use. Run the cells in order. The embedding model may need to download on the first run.

Pick a sentence from the PDF and write a question that paraphrases it. Compare the retrieved passages for the sentence and the question. Then vary the chunk size and check whether the top result still contains enough context to answer the question.

Written by Ashmit Rana.

## License

The [MIT License](LICENSE) covers original notebook code. Input documents, extracted text and third-party embedding models retain their own terms.
