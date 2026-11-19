## AI Provider DeepSeek

Use DeepSeek models for writing, chat, and reasoning in Backdrop. Compatible models can also call tools supplied by an AI feature.

## Set up Backdrop

1. Install and enable this module with AI and Key. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Create a DeepSeek API key and store it as an Authentication key in Backdrop. [DeepSeek API keys](https://platform.deepseek.com/api_keys) Manage Backdrop keys at `admin/config/system/keys`.
3. Open **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`). Select the DeepSeek key and save.
4. Choose a provider and model for the relevant operation in **Default Models** (`admin/config/ai/settings/defaults`), or select the model in the module that uses it.

## Use and troubleshoot

Start with a short chat prompt. Select the model from the discovered catalog. The adapter uses the OpenAI-compatible API at `https://api.deepseek.com`. You can set `base_url` in `ai_provider_deepseek.settings` through configuration management when using a proxy.

The catalog comes from `/models`. The adapter has no built-in fallback model list, so an empty catalog warrants checking the key and the API or proxy connection. The endpoint exposes no capability metadata. The adapter offers all returned models for chat, tool calling, and thinking. Review or override assignments in **Model Capabilities** at `admin/config/ai/settings/capabilities/deepseek`.

The adapter supports streaming chat and sends completions as a single chat message. JSON schema requests use JSON mode, so callers should validate the returned structure. Current models default to thinking mode. The adapter always sends temperature, which DeepSeek ignores in thinking mode. Tool-enabled requests return `reasoning_content` so caller tool loops can send it back as required by DeepSeek.

Vision, embeddings, image generation, moderation, and speech operations are unavailable through this adapter.
