# Module 6 — LangChain with Amazon Bedrock

## What this demo covers

- Basic LangChain model invocation with Amazon Bedrock
- Chaining model + output parser
- Prompt templates with variables
- Conversation history stored in DynamoDB using LangChain's built-in integration

## Prerequisites

```bash
pip install boto3 langchain langchain-aws langchain-community
```

AWS credentials configured with access to Bedrock and DynamoDB in `us-east-1`.

### Required AWS resource

**DynamoDB table** `langchain-conversation-history` — created by the notebook itself (first cell of the DynamoDB section).

## How to run

```bash
jupyter notebook module6.ipynb
```

## Demo steps

### 1. Basic model invocation
Run the **Basic LangChain invoke and chain** cell:
- Initializes `ChatBedrockConverse` via `init_chat_model`
- Sends a system + human message
- Shows the raw LangChain response object (includes metadata)

### 2. Chain with output parser
Run the **Chaining the model with the StrOutputParser** cell:
- Chains `model | StrOutputParser()`
- Shows clean string output instead of the full response object

### 3. Prompt templates
Run the **LangChain PromptTemplates** cell:
- Defines a system template with a `{language}` variable
- Chains `prompt_template | model | StrOutputParser()`
- Invokes with `language="Italian"` and `text="hi!"` — shows Italian response

### 4. DynamoDB conversation history — setup
Run the **Setting up the DynamoDB table** cell — creates the table and enables TTL on `expireAt`.

### 5. Test DynamoDB history
Run the **Testing with DynamoDB** cell — manually adds messages to verify the table works.

### 6. Chain with history
Run the **Setting up the model, prompt template and chain** cell — creates a chain with a `MessagesPlaceholder` for history.

Run the **Adding the message history in the chain** cell — wraps the chain with `RunnableWithMessageHistory` pointing to DynamoDB.

### 7. Send messages
Run the **Setting the session_id and invoking the chain** cell:
- First call: "Hi! I'm Alice."
- Second call: "What's my name?" — model correctly answers "Alice" using stored history

## Key talking points

- LangChain abstracts the Bedrock API into a standard interface
- The pipe operator `|` chains components (LCEL — LangChain Expression Language)
- `RunnableWithMessageHistory` handles loading/saving history automatically
- DynamoDB TTL (`ttl=120` seconds in the demo) auto-expires old sessions
- Same pattern works with any LangChain-supported LLM provider
