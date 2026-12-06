<div align="center">

# UltraGPT

**Leading AI models, tools and creative engines in one intelligent workspace — and one developer API.**

[Website](https://ultragpt.pro/) · [Open UltraGPT](https://app.ultragpt.pro/chat) · [Developer docs](https://developers.ultragpt.pro/docs) · [Models](https://developers.ultragpt.pro/models) · [API status](https://developers.ultragpt.pro/status)

</div>

## About UltraGPT

UltraGPT brings AI chat, research, coding and creative tools into one workspace. Developers can reach models from many providers through a single API with **OpenAI- and Anthropic-compatible** interfaces.

- **UltraGPT Workspace** — chat, create, research, code and generate with leading AI models in one place.
- **Ultra Switch** — change models in the middle of a conversation without losing context.
- **Ultra Fusion** — a master model combines the strongest insights from several models into one answer.
- **UltraGPT API** — chat, streaming, embeddings, images, audio, video and more through one key and one base URL.

## Start building

1. Create an API key in the [developer portal](https://developers.ultragpt.pro/), add credits and set a spend cap.
2. Pick a chat model from the [model catalog](https://developers.ultragpt.pro/models).
3. Use the official OpenAI or Anthropic SDK — just change the base URL.

```python
import os
from openai import OpenAI  # pip install openai

client = OpenAI(base_url="https://api.ultragpt.pro/v1", api_key=os.environ["ULTRAGPT_API_KEY"])
response = client.chat.completions.create(
    model=os.environ["ULTRAGPT_MODEL"],  # a model ID from the catalog
    messages=[{"role": "user", "content": "Explain UltraGPT in one sentence."}],
)
print(response.choices[0].message.content)
```

Requests are billed from your credit balance — including requests made with test keys.

## Repositories

| Repository | What's inside |
| --- | --- |
| [**ultragpt-examples**](https://github.com/ultragptAI/ultragpt-examples) | Runnable Python, Node.js and cURL examples — OpenAI- and Anthropic-compatible, streaming — plus a Postman collection |
| [**ultragpt-api**](https://github.com/ultragptAI/ultragpt-api) | API guides: authentication, errors, rate limits, endpoints — validated against the live OpenAPI spec |
| [**ultragpt-community**](https://github.com/ultragptAI/ultragpt-community) | Bug reports, feature requests and community discussions |

## Developer resources

| Resource | Link |
| --- | --- |
| Quickstart | [Get started](https://developers.ultragpt.pro/docs/quickstart) |
| API reference | [Reference](https://developers.ultragpt.pro/docs/reference) |
| OpenAPI 3.1 | [Live specification](https://developers.ultragpt.pro/openapi.json) |
| Integrations | [Claude Code, Cursor, Cline and more](https://developers.ultragpt.pro/integrations) |
| Models and pricing | [Model catalog](https://developers.ultragpt.pro/models) |
| Support | [Developer support](https://developers.ultragpt.pro/support) |
| Security | [Security and disclosure](https://ultragpt.pro/security) |

## Connect

[Website](https://ultragpt.pro/) · [Telegram](https://t.me/UltraGPT_pro) · [X](https://x.com/UltraGPT)

<sub>Model names belong to their respective providers. Availability and prices change; the developer portal is the source of truth. Never share API keys or customer data in public issues — report vulnerabilities privately via <a href="https://ultragpt.pro/security#disclosure">our disclosure process</a>.</sub>
