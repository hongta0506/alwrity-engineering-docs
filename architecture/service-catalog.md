# Service Catalog

Source snapshot: 2026-07-14. Evidence: tracked `ALwrity` `main@4494b2d2`. This catalog records service relationships from checked-in source; it does not prove live deployment.

## Backend application

Single FastAPI application (`backend/main.py`) exposing all API routes.

| Module/Router | Capability | Port |
|---|---|---:|
| Main app | FastAPI with uvicorn/gunicorn | 8000 |

### API route modules (`backend/routers/`)

| Router | Purpose |
|---|---|
| `seo_tools.py` | SEO toolkit endpoints (sitemap, robots, analysis) |
| `backlink_outreach.py` | Backlink outreach campaign management |
| `bing_analytics.py` | Bing Webmaster Tools analytics |
| `bing_analytics_storage.py` | Bing analytics data storage |
| `bing_insights.py` | Bing insights and reports |
| `bing_oauth.py` | Bing OAuth flow |
| `linkedin.py` | LinkedIn content and publishing |
| `campaign_creator.py` | Campaign creation |
| `content_planning.py` | Content planning/strategy |
| `product_marketing.py` | Product marketing suite |
| `video_studio.py` | Video generation and editing |
| `stability.py` | Stability AI image generation |
| `stability_admin.py` | Stability AI admin/config |
| `stability_advanced.py` | Advanced Stability AI features |
| `wordpress.py` | WordPress integration |
| `wordpress_oauth.py` | WordPress OAuth flow |
| `ai_visibility.py` | AI visibility monitoring |
| `background_jobs.py` | Background job management |
| `error_logging.py` | Error logging |
| `frontend_env_manager.py` | Frontend env var management |
| `gsc_auth.py` | Google Search Console OAuth |
| `platform_analytics.py` | Cross-platform analytics |
| `image_studio/` | Image studio sub-routers (create, edit, upscale, compress, control, face swap, social, convert, transform) |
| `video_studio/` | Video studio sub-routers (create, edit, enhance, extend, avatar, face swap, translate, social, background remover, add audio, tasks) |

### Legacy API modules (`backend/api/`)

| Module | Purpose |
|---|---|
| `blog_writer/` | Blog post generation |
| `content_assets/` | Content asset management |
| `content_planning/` | Content planning (strategy copilot, CRUD, AI generation, autofill) |
| `facebook_writer/` | Facebook content generation |
| `onboarding_utils/` | Onboarding wizard utilities |
| `podcast/` | Podcast script generation |
| `research/` | Web research handlers |
| `story_writer/` | Long-form story generation |
| `subscription/` | Subscription/billing |
| `video_studio/` | Video studio handlers |
| `youtube/` | YouTube content creation |

### Core services (`backend/services/`)

| Service | Purpose |
|---|---|
| `blog_writer/` | AI blog post generation pipeline |
| `seo/` | SEO analysis and optimization |
| `seo_analyzer/` | Deep SEO page analysis |
| `seo_tools/` | SEO toolkit utilities |
| `persona/` | Brand persona creation and management |
| `onboarding/` | User onboarding wizard flow |
| `subscription/` | Subscription/billing management |
| `image_generation/` | AI image generation via multiple providers |
| `image_studio/` | Image editing, upscaling, face swap |
| `video_studio/` | Video generation and editing |
| `linkedin/` | LinkedIn content generation |
| `podcast/` | Podcast script and audio production |
| `story_writer/` | Long-form story generation |
| `campaign_creator/` | Marketing campaign orchestration |
| `content_gap_analyzer/` | SERP keyword/content gap analysis |
| `calendar_generation_datasource_framework/` | Data source abstraction for calendar generation |
| `intelligence/` | Competitive intelligence and monitoring |
| `dubbing/` | Audio dubbing and voice cloning |
| `translation/` | Multi-language translation |
| `product_marketing/` | Product photoshoot, animation, video |
| `quality/` | Content quality scoring |
| `citation/` | Source citation tracking |
| `research/` | Web research and competitor analysis |
| `scheduler/` | Background task scheduling (APScheduler) |
| `cache/` | Caching infrastructure |
| `analytics/` | Analytics data processing |
| `wavespeed/` | WaveSpeed AI provider integration |
| `llm_providers/` | LLM routing (Gemini, HuggingFace, OpenAI) |
| `integrations/` | WordPress, Wix integrations |

## Frontend application

React 18 + TypeScript SPA with Material UI.

### Feature components (`frontend/src/components/`)

| Component | Purpose |
|---|---|
| `BlogWriter/` | Blog post creation interface |
| `SEODashboard/` | SEO analysis dashboard |
| `ContentPlanningDashboard/` | Content planning and calendar |
| `FacebookWriter/` | Facebook content creation |
| `LinkedInWriter/` | LinkedIn content creation |
| `StoryWriter/` | Long-form story creation |
| `YouTubeCreator/` | YouTube content creation |
| `PodcastMaker/` | Podcast creation interface |
| `ImageStudio/` | Image generation and editing |
| `VideoStudio/` | Video creation and editing |
| `ProductMarketing/` | Product marketing suite |
| `BacklinkOutreach/` | Backlink outreach management |
| `OnboardingWizard/` | User onboarding flow |
| `MainDashboard/` | Main application dashboard |
| `Pricing/` | Pricing and subscription |
| `Landing/` | Marketing landing page |

## Shared runtime dependencies

- PostgreSQL 15 (multi-tenant: per-user SQLite for dev, PostgreSQL for production)
- Redis (caching)
- Clerk (authentication)
- Stripe (payments)
- CopilotKit (AI copilot in frontend)
