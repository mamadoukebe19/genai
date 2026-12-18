# Module 5 — RAG (Retrieval-Augmented Generation) the Hard Way

## What this demo covers

Building a full RAG pipeline manually:
1. Extract text from a PDF
2. Chunk the text with overlap
3. Generate embeddings with Amazon Titan Embeddings
4. Index chunks into OpenSearch Serverless
5. Search with k-NN vector similarity
6. Augment the prompt with retrieved context
7. Generate an answer with Amazon Nova

## Prerequisites

```bash
pip install boto3 PyPDF2 opensearch-py
```

AWS credentials configured with access to Bedrock and OpenSearch Serverless in `us-east-1`.

### Required AWS resources (create before demo)

1. **OpenSearch Serverless collection** with a vector index named `financial-documents`
   - Index mapping must include an `embedding` field (knn_vector, dimension 1024)
   - Update `collection_endpoint` in the notebook with your collection URL
2. **IAM permissions** for `aoss` (Amazon OpenSearch Serverless)

The input file `input/AnyCompany_financial_10K.pdf` must be present (already included).

## How to run

```bash
jupyter notebook module5.ipynb
```

## Demo steps

### 1. Extract text from PDF
Run the **Extract text from PDF file** cell — reads all pages from the 10K report.

### 2. Chunk the text
Run the **Split text into overlapping chunks** cell — creates 287 chunks of 1000 chars with 200-char overlap.

### 3. Generate embeddings
Run the **Function to get embedding** cell — defines the function using `amazon.titan-embed-text-v2:0`.

Run the **Test the function** cell — shows the first chunk text and its 1024-dimension embedding vector.

### 4. Index into OpenSearch
Run the **Initialize OpenSearch Serverless client** cell — sets up authenticated connection using SigV4.

Run the **Test the indexing** cell — indexes the first chunk to verify connectivity.

Run the **Embed and index each chunk** cell — indexes all 287 chunks (takes ~2-3 minutes).

### 5. Search (Retrieval)
Run the **Search for a single document** cell — searches for "liquid cash" and returns the most relevant chunk.

### 6. Augment the prompt
Run the **Augmented** cells — wraps the retrieved chunks as document blocks in the Converse API message format.

### 7. Generate the answer
Run the **Generation** cell — sends the augmented prompt to Nova and gets a grounded answer about AnyCompany's investments.

## Key talking points

- Without RAG: the model doesn't know about AnyCompany's private financial data
- With RAG: the model answers accurately using retrieved document chunks
- Chunk size and overlap are tunable parameters that affect retrieval quality
- The embedding model converts text to vectors — semantically similar text has similar vectors
- k-NN search finds the closest vectors (most relevant chunks) to the query
