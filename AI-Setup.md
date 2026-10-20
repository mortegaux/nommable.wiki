# AI Setup

Nommable's AI features are optional. When configured, AI powers recipe generation, meal-plan suggestions, ingredient substitutions, recipe enhancement, pantry photo scanning, and AI food photography. Everything else in the app works fully without AI.

## Shared key vs. per-user keys

Your admin picks one of two key modes in **Settings → AI Settings → Instance AI Settings**, under **Key mode**:

- **Shared (site-wide)** — Everyone uses the one key configured by the admin. This is the simplest setup for a household or small team.
- **Per-user (BYOK)** — Each user adds their own API key under **Settings → AI Settings → Your AI Key**. The shared key below is ignored. Users without a key can't use AI features.

Switching modes takes effect for everyone on the instance, so coordinate with your household or team before changing it.

## Admin: setting up the shared key

1. Go to **Settings → AI Settings → Instance AI Settings**.
2. Under **Key mode**, select **Shared (site-wide)**.
3. Under **AI Provider**, pick a provider:
   - **OpenAI (GPT-4o, o1, GPT-4)**
   - **Anthropic (Claude)**
   - **Google AI (Gemini)**
   - **OpenRouter** — one key gives access to models from many providers (OpenAI, Anthropic, Google, and more) through a single account, for both text and image generation.
   - **Ollama (Local)** — runs on your own hardware; no cloud API key needed.
   - **None (Disable AI)** — turns AI features off.
4. For cloud providers, paste your key into **API Key**. The field is blank every time you open the page — leave it blank to keep the existing key.
5. For Ollama, enter the **Base URL** of your Ollama server (for example `http://localhost:11434`). Enter the base URL only — do not include `/api/generate`.
6. Pick a **Text & Recipe Generation Model**. Leave it on **Default** unless you want a specific model. Click **Refresh models** to fetch the latest models from the provider, or choose **Custom model (enter manually)...** to type any model identifier your provider supports.
7. Optionally pick an **Image Generation Model**, independent of the text model. With OpenRouter, the same key covers image models too, so no separate image key is needed. If your text provider is Google, Anthropic, or Ollama but you want images from OpenAI, an **OpenAI API Key for Images (Optional)** field appears — fill it in to use an OpenAI image model (such as DALL-E or GPT-Image) alongside another text provider.
8. Check **Enable AI Features**.
9. Click **Save Settings**, then **Test Connection** to confirm the key and model work.

Where to get a key (links shown on the settings page itself):

- OpenAI: platform.openai.com/api-keys
- Anthropic: console.anthropic.com/settings/keys
- Google AI: makersuite.google.com/app/apikey
- OpenRouter: openrouter.ai/keys
- Ollama: make sure Ollama is running, then pull a model, for example `ollama pull llama3.2`

## Per-user keys (BYOK)

If the instance uses per-user keys, each person sets up their own:

1. Go to **Settings → AI Settings**. Admins see the section titled **Your Personal AI Key**; everyone else sees **Your AI Key**.
2. If the instance is in shared mode, the page simply says **Using the instance shared key** — there is nothing for you to set up, and AI features just work.
3. In per-user mode, pick your **AI Provider** (OpenAI, Anthropic, Google AI, OpenRouter, or Ollama).
4. Paste your **API Key** (or enter the **Base URL** for Ollama).
5. Check **Enable AI features with this key**.
6. Click **Save key**, then **Test connection** to verify it.

To stop using AI, click **Remove key** — you'll be asked to confirm, and AI features will stop working until you add a new key.

## Text vs. image models

Text and image generation use separate model settings:

- **Text & Recipe Generation Model** drives recipe generation, meal-plan suggestions, substitutions, enhancements, and pantry scanning.
- **Image Generation Model** drives recipe photo generation only. Defaults depend on the provider — OpenAI defaults to GPT-Image 1.5; Google defaults to Gemini 2.0 Flash / Imagen 3. Note: Google Imagen 3 requires billing enabled on your Google Cloud project.

You can mix providers: for example, use Google for text and OpenAI for images by adding the optional image API key described above.

> **Ollama and image generation:** Ollama itself cannot generate images — only the OpenAI and Google providers have image generation in Nommable. If your text provider is Ollama, pick an OpenAI or Google image model in **Image Generation Model** and add the matching key (the **OpenAI API Key for Images** field appears when you pick an OpenAI image model). Without an OpenAI or Google key, image generation fails with "Image generation requires Google AI (Gemini/Imagen) or OpenAI (DALL-E)". Text features keep working on Ollama regardless.

## Where keys are stored

- Provider keys are stored in the app's database, encrypted at rest with AES-256-GCM using the server's `ENCRYPTION_KEY`.
- A key is never shown in full after saving — you see only a masked version, and leaving the key field blank keeps the existing key.
- The server admin sets `ENCRYPTION_KEY` in the server's environment. It must be exactly 64 hex characters. Generate one with:
  ```
  openssl rand -hex 32
  ```
- A server admin can also set provider keys as environment variables (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_AI_API_KEY`, `OLLAMA_BASE_URL`). Keys entered in the settings UI take precedence over environment variables.

## What happens with no AI configured

Nothing breaks. The app works fully without AI. AI buttons (such as **Generate with AI**) show a setup badge and appear dimmed, and opening an AI feature shows a message pointing you to **Settings → AI Settings**. To turn AI off entirely, an admin can set the provider to **None (Disable AI)**.

## See also

- [Recipes](https://github.com/mortegaux/nommable/wiki/Recipes)
- [Pantry](https://github.com/mortegaux/nommable/wiki/Pantry)
- [Meal Planning](https://github.com/mortegaux/nommable/wiki/Meal-Planning)
- [Getting Started](https://github.com/mortegaux/nommable/wiki/Getting-Started)
- [Users & Sharing](https://github.com/mortegaux/nommable/wiki/Users-and-Sharing)
