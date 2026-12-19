# SOP Chatbot

An n8n workflow that ingests PDF or CSV documents, creates embeddings, stores document chunks in an in-memory vector store, and exposes a chat flow that retrieves relevant chunks for an AI Agent.

## Problem and scope

Standard operating procedures can be long and difficult to search. This workflow demonstrates retrieval-augmented question answering over documents supplied by the user. It is an n8n workflow export, not a standalone web application or a persistent knowledge-base service.

## Implemented features

- n8n form trigger accepting `.pdf` and `.csv` uploads.
- Default binary document loader and OpenAI embeddings node.
- Shared in-memory vector store for document insertion and retrieval.
- Chat trigger connected to an AI Agent, OpenRouter chat model (`meta-llama/llama-3.1-8b-instruct`), and a retrieval tool.

## Architecture

```mermaid
flowchart LR
    F[Form upload: PDF or CSV] --> L[Default Data Loader]
    L --> E[OpenAI embeddings]
    E --> V[In-memory vector store: insert]
    C[Chat trigger] --> A[AI Agent]
    A --> M[OpenRouter chat model]
    A --> Q[Vector-store retrieval tool]
    Q --> E
    Q --> V
```

## End-to-end workflow

1. Import `SOP Chatbot.json` into an n8n instance.
2. Configure credentials for OpenAI embeddings and OpenRouter chat, then review the workflow's system prompt.
3. Execute the upload/form flow with a PDF or CSV file. The loader prepares document content; the embedding node converts it into vectors stored in the in-memory vector store under the workflow's shared memory key.
4. Open the chat flow and ask a question. The AI Agent can call the vector-store retrieval tool; the same embeddings configuration is used for indexed documents and queries.
5. The chat model uses retrieved context to draft an answer. Verify important answers against the source SOP.

## Setup

Requirements: a compatible n8n instance with the LangChain AI nodes enabled, an OpenAI credential for embeddings, and an OpenRouter credential for the chat model.

1. Import `SOP Chatbot.json` (the committed filename; there is no `workflow.json`).
2. Select or create your own credentials in the corresponding nodes. Credential records are not included in this repository.
3. Review the upload form, system prompt, model choice, and n8n execution settings before running.

There are no shell installation steps or application environment variables in this repository. Configure provider credentials through n8n's credential manager rather than committing keys.

## Directory structure

```text
.
├── SOP Chatbot.json   # n8n workflow export
└── README.md
```

## Error handling and security

- The workflow requires valid provider credentials and compatible n8n node versions; the export does not include credentials or an independently tested n8n deployment.
- The vector store is in memory. Do not assume indexed content survives process restarts or is shared across separate workflow executions.
- Uploaded documents and questions may be sent to external embedding and chat providers. Use only material you are authorized to process; do not upload confidential, personal, or government information without approval.
- Retrieval can miss relevant passages, and generated answers can be incomplete or incorrect. Check answers against the source document.
- Treat retrieved document text as untrusted input. Review the system prompt and restrict who can upload documents or invoke the chat flow before deployment.
- No secrets were found in the repository's exported workflow by the checks run for this review; configure private credentials only in n8n.

## Testing and evaluation

No automated tests are included. Import the workflow into a non-production n8n instance, test with a non-sensitive sample PDF and CSV, verify that retrieval works for known questions, and confirm that unsupported questions are not answered as if grounded.

## Limitations and future work

- In-memory storage is not durable or multi-user.
- No chunking/retrieval parameters, citations, source metadata display, OCR, access control, or evaluation dataset are configured in the export.
- A production-oriented extension could use a persistent vector database, return source references, add ingestion validation, and evaluate retrieval quality with a curated non-sensitive question set.

## License and attribution

No license file is present. The workflow uses n8n nodes and external OpenAI/OpenRouter services; follow their applicable terms. All rights are reserved unless the repository owner adds a license.
