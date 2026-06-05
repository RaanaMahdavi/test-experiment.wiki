import httpx
from openai import AzureOpenAI

PEM_PATH = "/path/to/your/cert.pem"

AZURE_OPENAI_ENDPOINT = "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0"
dbutils.widgets.text("azure_openai_key", "")
AZURE_OPENAI_KEY = dbutils.widgets.get("azure_openai_key")

LLM_MODEL = "gpt-4.1"

http_client = httpx.Client(verify=PEM_PATH, timeout=120.0)

aoai = AzureOpenAI(
    azure_endpoint=AZURE_OPENAI_ENDPOINT,
    api_key=AZURE_OPENAI_KEY,
    api_version="2024-06-01",
    http_client=http_client,
)

response = aoai.chat.completions.create(
    model=LLM_MODEL,
    messages=[
        {"role": "user", "content": "Say hello in one short sentence."}
    ],
    temperature=0,
    max_tokens=30,
)

print(response.choices[0].message.content)

http_client.close()