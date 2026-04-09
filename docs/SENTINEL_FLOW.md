# PromptGit — Sentinel System: End-to-End Flow

This document describes the complete step-by-step flow of the **Sentinel System** — the pipeline that transforms a raw GitHub repository URL into a high-fidelity AI prompt — from first user input through to final output.

---

## Architecture Overview

```
User Input
    │
    ▼
[1] URL Normalization          (src/app/page.tsx)
    │
    ▼
[2] Client Navigation          (Next.js Router → /{owner}/{repo})
    │
    ▼
[3] API Request                (POST /api/generate)
    │
    ├──► [4a] Deduplication Check   (In-Flight Map)
    │
    └──► [4b] Cache Check           (In-Memory Cache — 24h TTL)
              │  (cache miss)
              ▼
         [5] GitHub Data Fetching   (src/lib/github.ts)
              ├── getRepoMeta()
              ├── getFileTree()     (with main → master fallback)
              └── getReadme()       (with main → master fallback)
              │
              ▼
         [6] Data Transformation    (src/lib/file-tree.ts)
              └── Build ASCII file tree (depth 2)
              │
              ▼
         [7] Context Assembly       (src/app/api/generate/route.ts)
              │
              ▼
         [8] AI Prompt Synthesis    (src/lib/openrouter.ts)
              └── Cascading model fallback via OpenRouter
              │
              ▼
         [9] Cache Write & Response
              │
              ▼
[10] Output Rendered to User    (src/app/[owner]/[repo]/page.tsx)
```

---

## Step-by-Step Breakdown

### Step 1 — User Input & URL Normalization
**File:** `src/app/page.tsx`

The user lands on the home page and pastes any valid GitHub repository URL (or a shorthand `owner/repo` path) into the input field and submits the form.

The client-side `handleSubmit` handler immediately normalises the value:
1. If the value starts with `http`, it is parsed with the `URL` constructor and the pathname is extracted.
2. A trailing `.git` suffix is stripped.
3. The result is a clean `owner/repo` path string (e.g. `vercel/next.js`).

---

### Step 2 — Client-Side Navigation
**File:** `src/app/page.tsx` → `src/app/[owner]/[repo]/page.tsx`

The Next.js router pushes the browser to `/{owner}/{repo}`. Next.js matches this against the `[owner]/[repo]` dynamic segment and renders the repository result page while the extraction begins.

---

### Step 3 — API Request
**File:** `src/app/[owner]/[repo]/page.tsx`

On mount, the result page fires a `POST /api/generate` request with a JSON body:

```json
{ "owner": "<owner>", "repo": "<repo>" }
```

While awaiting the response, the UI enters a **loading state**: an animated progress bar and a rotating set of status messages (e.g. "Extracting deep architectural tree…") give the user visual feedback.

---

### Step 4a — Deduplication Check
**File:** `src/app/api/generate/route.ts`

The API route maintains a module-level `inFlight` map keyed on the lowercase `owner/repo` string. Before doing any work, it checks whether a promise for this key already exists:

- **Hit:** The route awaits the existing promise and returns its result immediately, preventing duplicate GitHub API and LLM calls for concurrent requests to the same repository.
- **Miss:** A new promise is created, stored in the map, and work begins.

---

### Step 4b — Cache Check
**File:** `src/app/api/generate/route.ts`

A second module-level `promptCache` map (also keyed on `owner/repo`) stores previously generated prompts alongside a timestamp.

- **Hit (age < 24h):** The cached prompt is returned immediately — no GitHub API or LLM calls are made.
- **Miss / Expired:** Execution continues to fetch live data.

---

### Step 5 — GitHub Data Fetching
**File:** `src/lib/github.ts`

Three GitHub REST API calls are made (two in parallel):

| Function | Endpoint | Purpose |
|---|---|---|
| `getRepoMeta()` | `GET /repos/{owner}/{repo}` | Fetches description, primary language, topics, and default branch name. |
| `getFileTree()` | `GET /repos/{owner}/{repo}/branches/{branch}` then `GET /repos/{owner}/{repo}/git/trees/{sha}?recursive=1` | Fetches the full recursive file tree from the commit's root tree SHA. |
| `getReadme()` | `GET /repos/{owner}/{repo}/readme?ref={branch}` | Fetches the raw README content (Base64-decoded). |

**Branch fallback:** Both `getFileTree()` and `getReadme()` automatically fall back from `main` to `master` (and vice-versa) on a 404 response, so the system handles repositories using either convention without any user configuration.

If a `GITHUB_TOKEN` environment variable is set, it is attached as an `Authorization` header to raise the API rate limit from 60 to 5000 requests/hour.

---

### Step 6 — Data Transformation
**File:** `src/lib/file-tree.ts`

The raw flat list of file paths returned by the Git Trees API is converted into a human-readable ASCII directory tree:

1. **`filterByDepth()`** — Retains only paths at depth ≤ 2 (configurable), reducing noise from deeply nested files.
2. **`generateFileTree()`** — Builds a nested `TreeNode` structure by splitting each path on `/` and inserting nodes recursively.
3. **`sortTreeNodes()`** — Sorts each level: directories first, then files, both alphabetically.
4. **`treeToString()`** — Renders the tree with ASCII box-drawing characters (`├──`, `└──`, `│`).
5. **`formatAsFilteredTree()`** — Prepends the `owner/repo/` root label and returns the final string.

Example output:
```
vercel/next.js/
├── app/
│   ├── api/
│   └── layout.tsx
├── lib/
│   └── utils.ts
└── README.md
```

---

### Step 7 — Context Assembly
**File:** `src/app/api/generate/route.ts`

All gathered data is assembled into a single structured context string that will be sent to the language model:

```
Repository: {owner}/{repo}
Description: {meta.description}
Language: {meta.language}
Topics: {meta.topics}
(Note: Remote Tree was deeply truncated by GitHub)   ← only if applicable

Root File Tree (depth 2):
```
{ASCII tree}
```

README:
{readmeContent}   ← truncated at 8,000 chars if needed
```

The README is hard-capped at **8,000 characters** to keep the prompt within model context limits. If truncated, a `... (README truncated)` notice is appended.

---

### Step 8 — AI Prompt Synthesis
**File:** `src/lib/openrouter.ts`

The assembled context is sent to the **OpenRouter** API with a system message that instructs the model to act as a "vibe coding" prompt synthesiser. The output must be a plain-language, outcome-focused user message (120–200 words) that a non-technical person might paste into Cursor, Claude Code, or ChatGPT to have the project built in one pass.

The function iterates through a **cascade of free models** in order:

| Priority | Model |
|---|---|
| 1 | `openrouter/free` (any available free model) |
| 2 | `qwen/qwen3.6-plus:free` |
| 3 | `minimax/minimax-m2.5:free` |
| 4 | `stepfun/step-3.5-flash:free` |

If a model call fails (non-2xx response or network error), the loop continues to the next model. If all models fail, an error is thrown.

---

### Step 9 — Cache Write & Response
**File:** `src/app/api/generate/route.ts`

On success:
1. The generated prompt string is written to the `promptCache` map with the current timestamp.
2. The in-flight entry for this key is removed from the `inFlight` map.
3. The API route returns `200 OK` with `{ "prompt": "<generated text>" }`.

On any failure, a structured `{ "error": "<message>" }` JSON response is returned with the appropriate HTTP status code (400, 404, or 500).

---

### Step 10 — Output Rendered to User
**File:** `src/app/[owner]/[repo]/page.tsx`

The result page receives the API response and transitions from the loading state to one of two final states:

**Success state:**
- The generated prompt is rendered inside a read-only `<textarea>` styled as a terminal/code window.
- A **Copy Synthesis** button writes the full prompt to the clipboard with visual confirmation ("Copied").

**Error state:**
- An error panel is shown with the message returned by the API.
- A **Return to Base** button navigates back to the home page.

---

## Data Flow Summary Table

| # | Stage | Component | Input | Output |
|---|---|---|---|---|
| 1 | URL Normalization | `page.tsx` | Raw URL string | `owner/repo` path |
| 2 | Navigation | Next.js Router | `owner/repo` path | Page render at `/{owner}/{repo}` |
| 3 | API Request | `[owner]/[repo]/page.tsx` | `owner`, `repo` | `POST /api/generate` |
| 4a | Deduplication | `route.ts` (inFlight map) | Request key | Existing promise or new execution |
| 4b | Cache Lookup | `route.ts` (promptCache) | Request key | Cached prompt or cache miss |
| 5 | GitHub Fetch | `github.ts` | `owner`, `repo`, `branch` | `meta`, `treeData`, `readmeRaw` |
| 6 | Tree Transform | `file-tree.ts` | Flat file list | ASCII directory tree string |
| 7 | Context Assembly | `route.ts` | meta + tree + README | Structured context string |
| 8 | LLM Synthesis | `openrouter.ts` | Context string | Generated prompt (120–200 words) |
| 9 | Cache Write | `route.ts` | Generated prompt | JSON `{ prompt }` response |
| 10 | UI Render | `[owner]/[repo]/page.tsx` | `{ prompt }` | Displayed prompt + copy button |

---

## Error Handling at Each Stage

| Stage | Condition | Behaviour |
|---|---|---|
| Step 1 | Empty input | Form submission blocked (`required` attribute + guard) |
| Step 5 | Repo not found (404) | `404` response with `"Repository not found"` error |
| Step 5 | Rate limit hit (403) | `500` response with `"GitHub API rate limit exceeded"` error |
| Step 5 | Branch not found | Automatic fallback to alternate default branch |
| Step 8 | All models fail | `500` response with `"All fallback models failed"` error |
| General | Unexpected exception | `500` response with the caught error message |
