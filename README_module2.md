# Module 2 — Amazon Bedrock Foundation Models & APIs

## What this demo covers

- Listing available Foundation Models via the Bedrock control plane
- Invoking models using the `invokeModel` API (Titan, Llama 3, Mistral, Claude, Nova)
- Using the unified `Converse` API across multiple models

## Prerequisites

```bash
pip install boto3
```

AWS credentials configured with Bedrock access in `us-east-1`.

Enable model access in the AWS Console → Amazon Bedrock → Model access for:
- `amazon.titan-text-express-v1`
- `meta.llama3-70b-instruct-v1:0`
- `mistral.mistral-large-2402-v1:0`
- `anthropic.claude-3-haiku-20240307-v1:0`
- `amazon.nova-lite-v1:0`

## How to run

Open `module2.ipynb` in Jupyter and run cells top to bottom.

```bash
jupyter notebook module2.ipynb
```

## Demo steps

### 1. List Foundation Models
Run the **Listing Foundation Models** cell — shows all models available in your account.

### 2. invokeModel API — Amazon Titan
Run the **Amazon Titan Text** cell — sends a prompt and prints the raw JSON response.

### 3. invokeModel API — Llama 3
Run the **Llama 3's instruct model** cell — note the special `<|begin_of_text|>` prompt format required.

### 4. invokeModel API — Mistral
Run the **Mistral AI** cell — note the `[INST]...[/INST]` prompt format.

### 5. invokeModel API — Claude Haiku 3
Run the **Anthropic Claude Haiku 3** cell — uses the Messages API format with `anthropic_version`.

### 6. invokeModel API — Amazon Nova
Run the **Amazon Nova** cell — uses the `messages` array format with `inferenceConfig`.

### 7. Converse API
Run the **Converse API** cells — demonstrates the unified API that works the same way across all models, eliminating the need for model-specific prompt formats.

## Key talking points

- Each model has its own request/response format with `invokeModel`
- The `Converse` API abstracts those differences — one format for all models
- `bedrock` client = control plane (list models, manage)
- `bedrock-runtime` client = data plane (invoke models)
