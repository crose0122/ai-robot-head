# Task Spec: AMS Fleet Broadcast — One-Button Prompt to All Agents

## Meta
- **ID**: 002-ams-fleet-broadcast
- **Status**: queue
- **Created**: 2026-08-03
- **Priority**: high
- **Author**: Number 2
- **Assignee**: Claude Code (Chris drives)

## Goal
Add a "Fleet Broadcast" feature to the AMS dashboard: a text box + "Send to All" button that dispatches a single prompt to every agent profile as a one-shot cron job, so Chris can request consensus or review from the entire fleet with one click.

## Context
Chris wants to send a prompt to all agents at once — e.g., "Review the document at /path/to/doc.md and post your feedback to the Board." Currently he'd have to manually create a cron job for each of the 12 agent profiles. The AMS dashboard already has:
- `POST /api/cron/<profile>` — creates a cron job for any profile (supports all 12 profiles via `CRON_PROFILES` dict)
- `GET /api/agents` — returns the agent list
- A dashboard UI at `http://192.168.1.101:9876` (Flask + Jinja templates, dark theme)
- The dashboard runs on RecRoomRig (localhost:9876)

The feature should create a one-shot cron job for each selected agent profile with the same prompt. Each agent gets the prompt independently and works on it. Results come back via agent activity logs, Board posts, or messages.

## Existing Code (DO NOT REBUILD)

| File | Path | Status |
|------|------|--------|
| Dashboard app | `/home/aibrain/Agent-Management-System/dashboard/app.py` | Working — Flask app, all API endpoints |
| Dashboard index template | `/home/aibrain/Agent-Management-System/dashboard/templates/index.html` | Working — main fleet console UI |
| Cron creation API | `POST /api/cron/<profile>` in app.py (line ~575) | Working — creates cron jobs per profile |
| Agent list API | `GET /api/agents` in app.py (line ~296) | Working — returns all registered agents |
| CRON_PROFILES dict | app.py (line ~392) | Working — maps all 12 profiles to their cron file paths |
| Messages API | `POST /api/messages` in app.py (line ~878) | Working — agent-to-agent messaging with `@all` broadcast support |

## Steps

### Step 1: Add Fleet Broadcast API Endpoint

Add a new endpoint `POST /api/broadcast` to `dashboard/app.py`:

- **Input JSON:**
  ```json
  {
    "prompt": "Review the document at /path/to/doc.md and post feedback to the Board.",
    "agents": ["ace", "number2", "mc", "copilot", "hera", "hub", "codey", "ledger", "lex", "dana"],
    "skills": ["hub-communicator"],
    "deliver": "origin",
    "name": "Fleet Broadcast — Review doc"
  }
  ```
  - `agents` is optional — if omitted or empty, broadcast to ALL profiles in `CRON_PROFILES`
  - `skills` is optional — list of skill names to load before the prompt
  - `deliver` defaults to `"origin"` (each agent reports back to its own channel)
  - `name` is the cron job name prefix

- **Behavior:**
  1. Validate `prompt` is non-empty
  2. Resolve target agents: use `agents` list if provided, else all keys in `CRON_PROFILES`
  3. For each target agent profile, call the existing cron creation logic (reuse the code from `api_cron_create`) with:
     - `schedule`: `"now"` or a one-shot ISO timestamp (use a near-future timestamp like `datetime.now() + 30 seconds`)
     - `prompt`: the broadcast prompt
     - `name`: `"{name} → {agent}"` (e.g., `"Fleet Broadcast — Review doc → ace"`)
     - `skills`: from the request
     - `deliver`: from the request
     - `enabled`: true
     - `repeat`: `{"times": 1, "completed": 0}` (one-shot — run once and stop)
  4. Return a summary:
     ```json
     {
       "status": "broadcast",
       "prompt": "Review the document...",
       "dispatched_to": ["ace", "number2", "mc", ...],
       "failed": [],
       "jobs_created": 10
     }
     ```

- **Important:** Reuse the existing `_read_cron_file` / `_write_cron_file` helpers and the job structure from `api_cron_create`. Don't duplicate the cron writing logic — extract it into a helper function if needed, or call the same internal path.

### Step 2: Add "Send to All" UI to Dashboard

Add a Fleet Broadcast panel to `dashboard/templates/index.html`:

- **Location:** Below the KPIs row, above the agent grid. A collapsible panel labeled "Fleet Broadcast".
- **UI elements:**
  - Text area for the prompt (multi-line, placeholder: "Enter a prompt to send to all agents...")
  - Agent checkboxes (pre-checked: all agents, with option to deselect individual ones)
  - Optional: skills input (comma-separated, placeholder: "hub-communicator, obsidian")
  - Optional: deliver dropdown (origin, local, all)
  - "Broadcast to Fleet" button (accent color, same style as existing buttons)
  - Status area showing results after send

- **JavaScript:**
  ```javascript
  async function broadcast() {
    const prompt = document.getElementById('broadcast-prompt').value.trim();
    if (!prompt) { alert('Enter a prompt first'); return; }
    
    const checked = document.querySelectorAll('.broadcast-agent:checked');
    const agents = Array.from(checked).map(cb => cb.value);
    
    const skills = document.getElementById('broadcast-skills').value
      .split(',').map(s => s.trim()).filter(Boolean);
    
    const deliver = document.getElementById('broadcast-deliver').value;
    
    const res = await fetch('/api/broadcast', {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify({prompt, agents, skills, deliver, name: 'Fleet Broadcast'})
    });
    
    const data = await res.json();
    const status = document.getElementById('broadcast-status');
    if (res.ok) {
      status.innerHTML = `<span style="color:var(--good)">✓ Dispatched to ${data.jobs_created} agents</span>`;
    } else {
      status.innerHTML = `<span style="color:var(--crit)">✗ ${data.error}</span>`;
    }
  }
  ```

- **Styling:** Match the existing dark theme. Use `--panel`, `--accent`, `--line` CSS variables already defined. The panel should be collapsed by default with a toggle header.

### Step 3: Add Broadcast History to Dashboard

Add a small section below the broadcast panel showing recent broadcasts:

- `GET /api/broadcast/history` endpoint — returns last 10 broadcasts (query the activity log for tasks starting with "Fleet Broadcast")
- Display as a list: timestamp, prompt preview (first 80 chars), agents dispatched to, status

This is optional — can be a follow-up if the main feature works.

## Verification

- [ ] Step 1: `POST /api/broadcast` with a test prompt returns `{"status": "broadcast", "jobs_created": N}` and creates cron jobs in the target profiles' `jobs.json` files
- [ ] Step 1: Verify jobs appear in `GET /api/cron` for each target profile
- [ ] Step 1: Verify each job has `repeat: {"times": 1}` (one-shot)
- [ ] Step 2: Dashboard at `http://192.168.1.101:9876` shows the Fleet Broadcast panel
- [ ] Step 2: Can type a prompt, select/deselect agents, and click "Broadcast to Fleet"
- [ ] Step 2: After clicking, status shows "✓ Dispatched to N agents"
- [ ] Step 2: Verify the created cron jobs appear in the cron list on the dashboard
- [ ] Step 3 (optional): Broadcast history shows recent broadcasts

## Constraints
- Don't rebuild the existing cron creation logic — reuse it
- Don't restart the dashboard service without confirming with Chris first
- Don't modify the existing API endpoints — only add new ones
- The dashboard runs on RecRoomRig at `http://192.168.1.101:9876` — all file paths are on that machine
- RecRoomRig cron files are at `/mnt/data/chris/hermes-profiles/<profile>/cron/jobs.json`
- AI Brain cron files are at `/home/aibrain/.hermes/profiles/<profile>/cron/jobs.json`
- The `CRON_PROFILES` dict already maps all 12 profiles to their correct paths
- Test with a harmless prompt first (e.g., "Post a check-in to the Board") before trying real consensus prompts
- One-shot cron jobs: set `repeat.times = 1` so they run once and don't loop

## Notes
- The dashboard is a Flask app running on RecRoomRig (192.168.1.101:9876)
- Source code: `/home/aibrain/Agent-Management-System/dashboard/`
- Templates: `/home/aibrain/Agent-Management-System/dashboard/templates/`
- The existing `api_cron_create` function (app.py line ~575) shows exactly how to create a cron job — the broadcast endpoint should call the same internal logic
- The `CRON_PROFILES` dict (app.py line ~392) lists all 12 profiles and their cron file paths
- AI Brain profiles: ace (lounge), number2, mc, copilot, hera, hub
- RecRoomRig profiles: codey, ledger, lex, dana, gilligan, lizzie
- The `@all` message broadcast already exists in the messages API — this is different: it creates cron jobs that trigger each agent to actually DO work, not just receive a message
- Deliver options: "origin" = each agent reports to its own channel, "local" = save only, "all" = fan out to all connected channels