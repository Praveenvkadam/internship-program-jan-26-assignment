
# **Full-Stack Developer**

**Evaluation Criteria**

* Clarity + practicality of architecture
* Clean data model + API design
* Async job + storage thinking (uploads, outputs, retries)
* Security basics (auth, access control, safe downloads)
* Cost + scalability tradeoffs (MVP → v1)
* Ability to handle ambiguity + user review flows

---

## **Problem 1:** **Video-to-Notes Platform (Architecture Proposal)**

We have long videos (3–4 hours, 200MB+). We need an automated “summary package” per video: **Summary.md + highlights (timestamps) + screenshots/clips references**, organized per video. [READ MORE ABOUT THE PROJECT](./Video-summary-platform.md)

**Task (No code)**

Create a concise architecture proposal for an MVP.

**Your Solution must include**

* Minimal user flow (3–5 steps)
* High-level architecture diagram (UI, API, DB, worker/queue, storage, AI)
* Job lifecycle (queued → processing → success/failed) + progress reporting
* Data model (tables/entities only)
* API list (8–12 endpoints)

**Your Solution for problem 1:**

You need to put your solution here.
**Minimal user flow**
1. Upload Video : User uploads via chunked multipart upload using a presigned S3 URL. Progress                    shown in UI.
2. Job Queued:API creates a Job record (status: queued), returns job_id. UI polls /jobs/:id for status.
3. Processing : Worker picks job from queue: transcribes audio → extracts frames → calls LLM for summary + highlights.
4. Review Package : User receives notification. Views Summary.md, highlight timestamps, and screenshot references in UI.
5. Download / Export : User downloads the full summary package as a ZIP (Summary.md + screenshots + metadata JSON).

**High-level architecture diagram**
┌─────────────┐    ┌──────────────────┐    ┌──────────────┐
│   React UI   │───▶│   API Server     │───▶│  PostgreSQL  │
│  (Next.js)   │◀───│  (Node/FastAPI)  │    │  (jobs, etc) │
└─────────────┘    └────────┬─────────┘    └──────────────┘
                            │ enqueue              │ status
                     ┌──────▼──────┐               │
                     │  Job Queue  │         ┌──────▼──────┐
                     │(BullMQ/SQS) │         │    Redis    │
                     └──────┬──────┘         │  (progress) │
                            │                └─────────────┘
                     ┌──────▼──────┐
                     │   Worker    │──── ffmpeg (frames)
                     │  Service    │──── Whisper ASR (transcription)
                     └──────┬──────┘──── LLM (summary + highlights)
                            │
                     ┌──────▼──────┐
                     │    AWS S3   │
                     │(uploads +   │
                     │ packages)   │
                     └─────────────┘

Layers:
    UI — React / Next.js
    API — Node.js or FastAPI, JWT auth
    DB — PostgreSQL (jobs, videos, transcripts, highlights)
    Cache / Pub-Sub — Redis (progress reporting via pub/sub → SSE)
    Queue — BullMQ (self-hosted) or AWS SQS
    Storage — AWS S3 (raw uploads + output packages)
    AI — OpenAI Whisper (ASR) + Claude / GPT-4o (summarization)
    Real-time — SSE or WebSocket for progress events
    
**Job lifecycle**

   queued → processing → transcribing → extracting → summarizing → packaging → completed
                                                                           ↘ failed (retry ×3)

**Data Model**
  * Users: id, email, password_hash, created_at
  * Jobs : id, video_id, user_id, status, progress_pct, error_message, started_at, completed_at, retry_count
  * Transcripts : id, video_id, full_text, language, s3_key (raw Whisper JSON), created_at
  * Highlights : id, video_id, timestamp_seconds, label, description, frame_s3_key, clip_s3_key
    Ssummary_packages : id, video_id, job_id, summary_md_s3_key, zip_s3_key, signed_url, url_expires_at

**API Endpoints**    
  * POST /auth/register — Register new user
  * POST /auth/login — Login, return JWT
  * POST /videos/upload-url — Request presigned S3 URL for chunked upload
  * POST /videos/:id/confirm — Confirm upload complete, enqueue processing job
  * GET /videos — List current user's videos and job statuses
  * GET /videos/:id — Get video metadata and latest job status
  * GET /jobs/:id — Poll job status, progress_pct, and step label
  * GET /jobs/:id/stream — SSE stream for real-time progress events
  * GET /videos/:id/summary — Get summary package metadata and highlights list
  * GET /videos/:id/download — Get signed ZIP download URL (refreshes if expired)
  * DELETE /videos/:id — Delete video and all associated artifacts from S3 and DB
                     
---

## **Problem 2:** **LinkedIn Automation Platform (Architecture + Prompt Spec)**

User connects LinkedIn, defines persona/tone, provides topics. System generates **3 post drafts**, user approves, schedules, and posts automatically. [READ MORE ABOUT THE PROJECT](./linkedin-automation.md)

**Task (No code)**

Provide:

1. **Architecture proposal** for MVP (auth, scheduling, approvals, posting).
2. How to store prompts provide by GenAI team

**Your Solution must include**

* Minimal flow: connect → persona → generate → approve → schedule → post
* Architecture blocks + key integrations (LinkedIn, LLM, scheduler)
* Data model (User, Persona, Draft, Schedule, PostLog)
* API list (8–12 endpoints)

**Your Solution for problem 2:**

You need to put your solution here.
**Minimal Flow**
  * Connect LinkedIn -- User completes an OAuth 2.0 flow. The access_token and refresh_token are stored encrypted in the database. Required scope: w_member_social.
  * Define Persona -- User fills out a persona form covering tone, industry, writing style, target audience, and example posts. This is saved as a Persona record and reused across all future generations.
  * Generate Drafts -- User submits a topic. The API fetches the active prompt from the prompts table, hydrates it with the user's persona fields and topic, then calls the LLM. Three distinct post drafts are returned.
  * Approve / Edit -- User reviews the 3 drafts in the UI, can edit any inline, and approves one or more. Draft status updates to approved.
  * Schedule -- User picks a date and time for each approved draft. A Schedule record is created. The scheduler service monitors the table and triggers posting at the right time.
  * Post -- The scheduler calls the LinkedIn API at the scheduled time using the stored token. A PostLog record is written capturing success or failure, the LinkedIn post ID, and any error message.

**High-Level Architecture**

┌─────────────┐    ┌──────────────────┐    ┌──────────────┐
│   React UI  │───▶│   API Server     │───▶│  PostgreSQL  │
│  (Next.js)  │◀───│  (Node/FastAPI)  │    │  (all data)  │
└─────────────┘    └────────┬─────────┘    └──────────────┘
                            │
                     ┌──────▼──────┐    ┌──────────────────┐
                     │  LLM Layer  │    │ Scheduler Service │
                     │(Claude/GPT) │    │  (cron / BullMQ) │
                     └─────────────┘    └────────┬─────────┘
                                                 │
                                        ┌────────▼─────────┐
                                        │  LinkedIn API    │
                                        │ (OAuth + Posts)  │
                                        └──────────────────┘

 * LinkedIn OAuth 2.0 — w_member_social scope for posting. Tokens encrypted at rest with AES-256 via KMS.
* LLM API — Claude or GPT-4o for draft generation. Prompt hydrated server-side with persona fields before each call.
* Scheduler — BullMQ delayed jobs or a cron that queries the schedules table every minute for posts that are due.
* Token Refresh — Background job checks expires_at and proactively refreshes LinkedIn tokens before they expire.

**Prompt Storage Strategy**

* Prompts are stored in a dedicated "prompts" table (not hardcoded), enabling version control and A/B testing without code deployments.

* Each prompt record includes:
  * name (slug, e.g., *"linkedin_post_draft")
  * version (integer)
  * system_prompt (contains {{persona}} injection point)
  * user_prompt_template (placeholders like {{topic}}, {{tone}}, {{audience}})
  * is_active (only one active version per "name")
  * created_by (tracks which GenAI team member deployed it)

* At generation time:
  * API fetches the active prompt version.
  * All placeholders are hydrated with user Persona data and submitted topic.
  * The final prompt is sent to the LLM.

* For auditability and regression testing:
  * The "prompt_id" and "version" used are stored on each "Draft" record.

**Data Model**
  * Users : id, email, password_hash, linkedin_user_id, created_at
  * Linkedin_Tokens : id, user_id, access_token (encrypted), refresh_token (encrypted), expires_at, scopes
  * Personas : id, user_id, name, tone, industry, audience, writing_style, example_posts (text[]), is_default
  * Prompts : id, name, version, system_prompt, user_prompt_template, is_active, created_by, created_at
  * Drafts : id, user_id, persona_id, prompt_id, prompt_version, topic, content, status (draft | approved | rejected), created_at
  * Schedules : id, draft_id, user_id, scheduled_at (UTC), status (pending | posted | failed), created_at
  * Post_logs : id, schedule_id, draft_id, linkedin_post_id, status (success | failed), error_message, posted_at

**API Endpoints**
  * GET  /auth/linkedin — Redirect to LinkedIn OAuth consent screen
  * GET  /auth/linkedin/callback — Handle OAuth callback, store encrypted tokens
  * POST  /personas — Create a new persona
  * GET  /personas — List all personas for current user
  * PUT  /personas/:id — Update persona fields
  * POST  /drafts/generate — Submit topic, LLM generates 3 post drafts
  * GET  /drafts — List drafts filtered by status (draft / approved / all)
  * PUT  /drafts/:id — Edit draft content or update status (approve / reject)
  * POST  /schedules — Create a schedule for an approved draft
  * GET  /schedules — List upcoming and past scheduled posts with post log status
  * DELETE  /schedules/:id — Cancel a pending scheduled post
  * GET  /post-logs — Full audit log of all posting attempts with success/failure detail
 
---

## **Problem 3:** **DOCX Template → Bulk DOCX/PDF Generator Architecture**

Users upload Word templates, system detects editable fields, supports **single fill** and **bulk generation via CSV/Sheet**, exports DOCX/PDF, provides ZIP + report. [READ MORE ABOUT THE PROJECT](./docs-template-output-generation.md)

**Task (No code)**

Provide MVP architecture + LLM prompt spec for:

* Template field detection
* Field schema generation (types, required, validations)

**Your Solution must include**

* Flow: upload template → field review → single generate → bulk generate
* Architecture blocks (template parser, worker, storage, export service)
* Data model (Template, TemplateField, BulkRun, RowResult, Artifact)
* Bulk report format (success/fail + reason)

**Your Solution for problem 3:**

You need to put your solution here.

**User Flow**

  * Upload Template -- User uploads a .docx file. The server extracts its raw text using mammoth, then sends it to the LLM to detect placeholder fields and generate a typed field schema.
  * Review Fields -- The detected TemplateField records are shown in the UI. The user can review each field's name, type, required flag, and validation rules, and can add, edit, or remove fields before proceeding.
  *  Single Generate -- User fills in field values in a generated form. The system renders a single DOCX and converts it to PDF via LibreOffice. Both files are immediately available for download.
  *  Bulk Generate -- User uploads a CSV where each column matches a field name. A bulk run job is enqueued. The worker processes each row and generates a DOCX and PDF per row.
  *  Download Report -- When the bulk run completes, the user downloads a ZIP containing all generated files plus a report.csv detailing the status of every row.

**Architecture Blocks**

┌──────────┐  upload  ┌────────────────┐  parse+LLM  ┌─────────────────┐
│  React   │─────────▶│   API Server   │────────────▶│ Template Parser │
│   UI     │◀─────────│  (Node/FastAPI)│◀────────────│ (mammoth + LLM) │
└──────────┘          └───────┬────────┘             └─────────────────┘
                              │ enqueue bulk run
                       ┌──────▼──────┐
                       │  Job Queue  │    ┌──────────────────┐
                       │ (BullMQ/SQS)│───▶│  Worker Service  │
                       └─────────────┘    │ (docx-template + │
                                          │  LibreOffice PDF)│
                              ▼           └────────┬─────────┘
                       ┌──────────────┐            │ outputs
                       │  PostgreSQL  │     ┌──────▼──────┐
                       │ (templates,  │     │    AWS S3   │
                       │  runs, rows) │     │ (templates +│
                       └──────────────┘     │  outputs)   │
                                            └─────────────┘

**Data Model**

  * Users : id, email, password_hash, created_at.
  * Templates : id, user_id, name, original_filename, s3_key, extracted_text, status (pending | ready | error), created_at.
  * Template_Fields : id, template_id, name, label, type, required, default_value, options (jsonb), validation (jsonb), placeholder_variants (text[]), sort_order.
  * Bulk_Runs : id, template_id, user_id, csv_s3_key, total_rows, success_count, fail_count, status (queued | processing | completed | failed), created_at, completed_at.
  * Row_Results : id, bulk_run_id, row_number, input_data (jsonb), status (success | failed), error_reason, docx_s3_key, pdf_s3_key.
  * Artifacts : id, template_id, bulk_run_id (nullable), user_id, type (single | bulk_zip), s3_key, signed_url, url_expires_at, report_csv_s3_key

**Bulk Report Format**
  row_number,input_name,status,output_filename,error_reason
    1,Acme Corp,success,Acme_Corp_contract.pdf,
    2,Beta LLC,success,Beta_LLC_contract.pdf,
    3,Gamma Inc,failed,,Missing required field: "invoice_date"
    4,Delta Co,failed,,Invalid email format in field: "contact_email"
    5,Epsilon Ltd,success,Epsilon_Ltd_contract.pdf,
*row_number — CSV row index, 1-based
*input_name — Value of the first field or a row identifier
*status — success or failed
*output_filename — Name of the generated file inside the ZIP (empty if failed)
*error_reason — Human-readable validation or rendering error (empty if success)
                                            
---

## **Problem 4:** **Character-Based Video Series Generator (Architecture Proposal)**

User defines characters once (image + personality + relationships). For each episode, user provides a short story/situation. System outputs an “episode package” (script, scenes, assets list, voiceover plan) and optionally a final video.  [READ MORE ABOUT THE PROJECT](./char-based-video-generation.md)

**Task (No code)**

Create a small architecture proposal for MVP.

**Your Solution must include**

* Data model for Character, Relationship, Episode, Scene, Asset
* Pipeline flow: story → scene breakdown → dialogues → asset plan → render plan
* Consistency strategy (character memory, style guide, asset reuse)
* MVP scope vs v1 scope (what you would ship first)

**Your Solution for problem 4:**

You need to put your solution here.

**Data Model**
 * Users : id, email, password_hash, created_at
 * series : id, user_id, title, style_guide (jsonb — art_style, color_palette, tone, world_setting), created_at
 * Characters : id, series_id, name, reference_image_s3_key, personality_traits (text[]), speech_patterns, backstory, role (protagonist | antagonist | supporting), created_at
 * Relationships : id, series_id, character_a_id, character_b_id, relationship_type (friend | enemy | romantic | rival | family), description
 * Episodes : id, series_id, episode_number, title, story_prompt, status (draft | generating | ready | rendering | completed), created_at
 * Scenes : id, episode_id, scene_number, setting, mood, duration_seconds_estimate, visual_description, characters_present (uuid[])
 * Dialogues : id, scene_id, sequence_order, character_id, line_text, emotion, delivery_note
 * Assets : id, episode_id, scene_id (nullable), type (background | character_pose | prop | sfx | music), description, source (generated | reused | stock), s3_key, generation_prompt
 * Voiceover_plans : id, episode_id, dialogue_id, character_id, voice_model, ssml_notes, tts_audio_s3_key
 * Render_plans : id, episode_id, status, timeline_json (jsonb), final_video_s3_key, created_at

**Pipeline Flow**

User submits story_prompt for an episode
          │
          ▼
  ┌──────────────────────────────────────────────────────┐
  │  1. Scene Breakdown                                   │
  │                                                       │
  │  LLM reads story_prompt + series style_guide          │
  │  + all character profiles → outputs N scenes          │
  │  (setting, mood, characters_present, duration est.)   │
  └──────────────────────┬───────────────────────────────┘
                         │
                         ▼
  ┌──────────────────────────────────────────────────────┐
  │  2. Dialogue Writer                                   │
  │                                                       │
  │  LLM generates per-scene dialogue lines,              │
  │  respecting each character's speech_patterns          │
  │  and the full relationship graph                      │
  └──────────────────────┬───────────────────────────────┘
                         │
                         ▼
  ┌──────────────────────────────────────────────────────┐
  │  3. Asset Planner                                     │
  │                                                       │
  │  For each scene: query asset reuse store →            │
  │  reuse existing (similarity > 0.85) or queue a new    │
  │  generation prompt for background / pose / props.     │
  │  Output: ordered asset manifest per scene.            │
  └──────────────────────┬───────────────────────────────┘
                         │
                         ▼
  ┌──────────────────────────────────────────────────────┐
  │  4. Voiceover Plan                                    │
  │                                                       │
  │  Map each dialogue line to a voice_model per          │
  │  character. Generate SSML annotations.                │
  │  TTS runs async via ElevenLabs / Azure TTS.           │
  └──────────────────────┬───────────────────────────────┘
                         │
                         ▼
  ┌──────────────────────────────────────────────────────┐
  │  5. Render Plan  (V1 only — skipped in MVP)           │
  │                                                       │
  │  Assemble timeline_json: scenes → assets →            │
  │  audio tracks → transitions.                          │
  │  Trigger renderer (Remotion / RunwayML / ffmpeg).     │
  └──────────────────────────────────────────────────────┘

**Consistency strategy**

**Character Memory**
* Every LLM call involving characters includes a dynamically assembled `character_context` block.
* Built fresh from the `characters` and `relationships` tables (no reliance on session memory).
* Contains:
  * Character names
  * Personality traits
  * Speech patterns
  * Relationships to every other character in the scene
* Ensures consistent voice, motivation, and continuity across episodes.

**Style Guide Injection**
* The `series.style_guide` is injected into:
  * Every image generation prompt
  * Every LLM scene-writing call
* Covers: art style, color palette, tone, world setting.
* Prevents visual and tonal drift between episodes.
* Stored as a structured, user-editable JSON object.
* Versioned per series.

**Asset Reuse Store**
* Before generating a new asset (background, character pose, prop), the system queries the `assets` table.
* Matching criteria: `series_id`, `type`, and `description`.
* Reuse score computed via embedding-based semantic similarity on the `description` field.
* If similarity > 0.85, the existing asset is reused.
* Outcome:
  * Lower generation costs
  * Visual consistency across episodes

 **MVP scope vs v1 scope**
**MVP** 
  * Character setup via name, text personality traits, and a reference image upload
  * Episode generation produces scene breakdown and dialogue text only — no media generation
  * Assets are uploaded manually per scene by the user
  * Voiceover output is text script only; the user records audio or uses their own TTS tool
  * No video rendering — the episode package is exported as a ZIP containing the script and asset plan
  * Consistency enforced through style guide text and character_context injected into every LLM prompt
  * Single user per series

**V1 — After Validation**
 * AI-assisted personality builder with relationship conflict suggestions
 * Automated image generation via DALL-E or Stable Diffusion with the asset reuse store active
 * Integrated TTS via ElevenLabs with per-character voice profiles saved to voiceover_plans
 * Auto-render pipeline via Remotion or RunwayML with in-browser preview
 * Embedding-based asset similarity search and optional character LoRA fine-tuning for visual consistency
 * Multi-user series with role-based access (writer, artist, director)
 * Usage-based credits for generation and rendering compute    
