# Databricks OpenAI API smoke test

import httpx
from openai import AzureOpenAI

# 1. CONFIG
PEM_PATH = "/path/to/your/cert.pem"  # change this if already defined elsewhere

AZURE_OPENAI_ENDPOINT = "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0"

dbutils.widgets.text("azure_openai_key", "")
AZURE_OPENAI_KEY = dbutils.widgets.get("azure_openai_key")

LLM_MODEL = "gpt-4.1"
EMB_MODEL = "text-embedding-3-large"

LLM_CALL_COUNTER = {"n": 0}

# 2. OPENAI / AZURE CONFIG
http_client = httpx.Client(
    verify=PEM_PATH,
    timeout=120.0
)

aoai = AzureOpenAI(
    azure_endpoint=AZURE_OPENAI_ENDPOINT,
    api_key=AZURE_OPENAI_KEY,
    api_version="2024-06-01",
    http_client=http_client,
)

# 3. TEST CHAT COMPLETION
try:
    LLM_CALL_COUNTER["n"] += 1

    chat_response = aoai.chat.completions.create(
        model=LLM_MODEL,
        messages=[
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": "Reply with exactly: OpenAI connection works."}
        ],
        temperature=0,
        max_tokens=20,
    )

    print("Chat test successful")
    print(chat_response.choices[0].message.content)
    print("LLM calls:", LLM_CALL_COUNTER["n"])

except Exception as e:
    print("Chat test failed")
    print(type(e).__name__)
    print(str(e))


# 4. TEST EMBEDDINGS
try:
    embedding_response = aoai.embeddings.create(
        model=EMB_MODEL,
        input="This is a test embedding request."
    )

    embedding = embedding_response.data[0].embedding

    print("Embedding test successful")
    print("Embedding dimensions:", len(embedding))
    print("First 5 values:", embedding[:5])

except Exception as e:
    print("Embedding test failed")
    print(type(e).__name__)
    print(str(e))


# 5. CLEAN UP
http_client.close()