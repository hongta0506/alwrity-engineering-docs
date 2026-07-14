# External Providers

Source snapshot: 2026-07-14. Backend evidence: tracked `ALwrity` `main@4494b2d2`. `Confirmed` means source use was found. No credential values are documented.

## LLM Providers

| Provider | Evidence | Purpose | Source |
|---|---|---|---|
| Google Gemini | Confirmed | Text generation, structured JSON, grounded search | `backend/services/llm_providers/gemini_provider.py` |
| HuggingFace (Cerebras) | Confirmed | Text via hosted models (GPT-OSS, Llama, Mistral) | `backend/services/llm_providers/huggingface_provider.py` |
| OpenAI | Confirmed | OpenAI-compatible API (also proxies) | `backend/services/llm_providers/openai_provider.py` |
| Anthropic | Dependency only | Configured but usage not confirmed | `backend/.env.example` |

## Image/Video/Audio Providers

| Provider | Evidence | Purpose | Source |
|---|---|---|---|
| WaveSpeed AI | Confirmed | Image and video generation | `backend/services/llm_providers/wavespeed_provider.py` |
| Stability AI | Confirmed | Image generation | `backend/routers/stability.py` |
| SuperTonic TTS | Confirmed | Text-to-speech | `backend/services/llm_providers/supertonic_tts.py` |
| gTTS | Confirmed | Google Text-to-Speech | `backend/services/llm_providers/` |
| pyttsx3 | Confirmed | Offline TTS | `backend/services/llm_providers/` |

## Search Providers

| Provider | Evidence | Purpose | Source |
|---|---|---|---|
| Exa | Confirmed | Neural web search | `backend/services/` |
| Tavily | Optional | Web search API | `backend/.env.example` |
| Serper | Optional | Web search API | `backend/.env.example` |

## Authentication & Payments

| Provider | Evidence | Purpose | Source |
|---|---|---|---|
| Clerk | Confirmed | User authentication (JWT) | `backend/`, `frontend/` |
| Stripe | Confirmed | Subscription billing | `backend/`, `frontend/` |

## Platform Integrations

| Provider | Evidence | Purpose | Source |
|---|---|---|---|
| Google Search Console | Confirmed | SEO analytics, OAuth | `backend/routers/gsc_auth.py` |
| Bing Webmaster Tools | Confirmed | SEO analytics, OAuth | `backend/routers/bing_oauth.py` |
| WordPress | Confirmed | Content publishing, OAuth | `backend/services/integrations/wordpress_*.py` |
| Wix | Confirmed | Platform integration, OAuth | `backend/services/integrations/wix/` |
| LinkedIn | Confirmed | Content publishing | `backend/services/linkedin/` |
| Facebook | Confirmed | Content creation | `backend/api/facebook_writer/` |
| YouTube | Confirmed | Content creation | `backend/api/youtube/` |

## AI Copilot

| Provider | Evidence | Purpose | Source |
|---|---|---|---|
| CopilotKit | Confirmed | In-app AI copilot | `frontend/` (`@copilotkit/react-*`) |

## Provider contract standard

Each active provider record must define:

- Owning service and business purpose.
- API/version and sandbox availability.
- Credential owner and approved secret reference (never value).
- Timeout, retry/backoff, circuit breaker, rate limit, and concurrency.
- Failure/degraded behavior, alert, and runbook.
- Staging isolation from production accounts.
