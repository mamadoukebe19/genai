# Module 4 — Inference Profiles, Batch Inference & Prompt Caching

## What this demo covers

- Cross-region inference profiles (built-in)
- Custom application inference profiles
- Batch inference jobs with S3
- Prompt caching with Amazon Nova
- Document Q&A via the Converse API
- Conversation history stored in DynamoDB

## Prerequisites

```bash
pip install boto3
```

AWS credentials configured with access to Bedrock, S3, and DynamoDB in `us-east-1`.

### Required AWS resources (create before demo)

1. **S3 bucket** named `batch-data-inference` (or update `bucket_name` in the notebook)
2. **IAM role** `BedrockBatchRole` with S3 read/write and Bedrock permissions
   - Run `setup_batch_role.py` to create it automatically:
     ```bash
     python setup_batch_role.py
     ```
3. **DynamoDB table** `conversation-history` — created by the notebook itself

Update `accountnumber` in the batch inference cell with your AWS account ID.

## How to run

```bash
jupyter notebook module4.ipynb
```

## Demo steps

### 1. Inference profile — cross-region
Run the **Invoking cross-region inference profile** cell — uses `us.amazon.nova-lite-v1:0` prefix which automatically routes across US regions for higher availability.

### 2. Custom inference profile
Run the **Use your own inference profile** cells:
- Creates a custom profile from the cross-region profile
- Invokes it using the returned ARN
- Deletes it at the end (cost cleanup)

### 3. Batch inference
Run the **Batch Inference** cells in order:
1. Upload `input/city-reviews-manifest.jsonl` to S3
2. Create a batch job with `create_model_invocation_job`
3. Check job status — it will show `Validating` then `InProgress`
4. Switch to the pre-completed job ARN to show results immediately
5. Download output files to `batch-output/`
6. Stop the newly created job to avoid charges

### 4. Prompt caching
Run the **Prompt Caching with Nova Lite** cells:
- First request: `cacheWriteInputTokens > 0` — context is written to cache
- Second request: `cacheReadInputTokens > 0` — context is read from cache (faster & cheaper)
- Compare usage stats between the two requests

### 5. Document Q&A
Run the **Converse on documents** cells:
- Using `bytes`: reads PDF locally and sends as bytes
- Using `s3Location`: uploads PDF to S3 and references it by URI

### 6. Conversation history with DynamoDB
Run the **Conversation history** cells:
- Creates a DynamoDB table with TTL
- Sends two messages — second message proves the model remembers the first

## Key talking points

- Cross-region profiles improve resilience with no code change
- Batch inference is ideal for large offline workloads (200+ requests)
- Prompt caching reduces cost and latency for repeated large contexts
- DynamoDB TTL automatically expires old conversations
