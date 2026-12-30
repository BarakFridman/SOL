# AI Document RAG Portal

A deployable prototype for Render using FastAPI and OpenAI File Search. Supports PDF, DOCX, XLSX/XLSM, TXT. Word and Excel are converted to text for indexing; formatting, charts and images are not preserved. Legacy DOC/XLS are not supported.

## Setup
1. Create an OpenAI API key in your OpenAI project.
2. Create a vector store using the OpenAI dashboard or Python SDK:
   `from openai import OpenAI; print(OpenAI().vector_stores.create(name='Support Knowledge').id)`
3. Set environment variables: `OPENAI_API_KEY`, `OPENAI_VECTOR_STORE_ID`, `PORTAL_TOKEN` (long random secret), and optionally `OPENAI_MODEL` (default `gpt-4.1-mini`).
4. Install dependencies: `pip install -r requirements.txt`
5. Run locally: `uvicorn app:app --host 0.0.0.0 --port 8000`
6. Open http://localhost:8000 and enter the PORTAL_TOKEN.

## Deploy to Render
Push these files to a **private** GitHub repository. Create a Render Python Web Service linked to the repository. Build command: `pip install -r requirements.txt`; start command: `uvicorn app:app --host 0.0.0.0 --port $PORT`. Configure the environment variables as secrets. Render provides an HTTPS URL. Do not put your OpenAI API key in frontend code.

## Security / operational limits
This is a single shared-token pilot, not a production multi-user system. All authenticated users share one vector store and can delete documents. Add SSO, per-user roles, audit logging, upload scanning, rate limits, cost quotas, and file lifecycle controls before business use. Do not upload confidential, personal, or identifying Shamir data without IT/security/legal approval. Data is transmitted to OpenAI for indexing and inference. Set spending limits in OpenAI. Uploaded original files remain in OpenAI Files even when removed from vector store; implement explicit file deletion/retention governance for production. PDFs with scanned pages may require OCR. Maximum upload is 15 MB per file. Indexing is synchronous and may time out on slow deployments. The code has not been end-to-end tested with a live OpenAI key.
