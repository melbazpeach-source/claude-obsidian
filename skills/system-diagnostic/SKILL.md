---
name: system-diagnostic
description: >
  Pre-flight health check for the Claude runtime. Tests bash, files, artifacts,
  web search and fetch, memory, skills, and past-chats access, times each against
  known baselines, and returns a GO / CAUTION / NO-GO recommendation with concrete
  workarounds. Use when the user says "run system diagnostic", "pre-flight check",
  "is everything working", "are the tools up", or when tools seem broken, missing,
  or unusually slow, especially before starting a long or high-stakes session.
---

## Battle-Tested Quick Status Verification

---

# ⚠️ STOP - READ THIS FIRST ⚠️

This diagnostic REQUIRES:

**Settings → Features → "Code execution and file creation" = ON**

**Without this:** Only web tools tested (insufficient for most work)  
**With this:** Full system verification

**→ Check your settings now before continuing**

If disabled, you'll see "Tool not found" errors and miss critical system failures.

---

## 🚨 EMERGENCY TRIAGE (Systems Failing NOW?)

**If you're here because things are broken right now:**

1. **Bash/files working?** → Use file-based workflow (jump to Workaround Strategies)
2. **Only artifacts broken?** → Use create_file workaround (jump to Workaround Strategies)
3. **Everything broken?** → Start new chat immediately
4. **Partial failures?** → Run diagnostic below for specifics
5. **Mid-project failure?** → Critical recovery protocol (jump to Mid-Project Recovery)

**→ For prevention (not crisis):** Continue reading below

---

## 🚀 FIRST TIME? START HERE

**5-Step Quick Start:**

1. **Check Settings** → Features → "Code execution and file creation" = ON
2. **Copy this prompt:** "Run system diagnostic: Test bash, files, artifacts, web search, memory, skills, past chats. Report timing and status (✅ OPERATIONAL / ⚠️ DEGRADED / ❌ CRITICAL). Give GO/NO-GO recommendation with workarounds if needed."
3. **Paste into chat**
4. **Wait 90 seconds**
5. **Look for 🚦 symbol:**
   - ✅ **GREEN** → Work normally
   - ⚠️ **YELLOW** → Read workarounds section first
   - ❌ **RED** → Use alternatives or new chat

**That's it.** Everything else in this document is reference material.

---

## THE PROMPTS (Copy & Paste)

### Short Version (Recommended)
```
Run system diagnostic: Test bash, files, artifacts, web search, memory, skills, past chats.
Report timing and status (✅ OPERATIONAL / ⚠️ DEGRADED / ❌ CRITICAL).
Give GO/NO-GO recommendation with workarounds if needed.
```

### Detailed Version (If Issues Suspected)
```
System diagnostic - execute and time these tests:

Step 0: Verify Settings → "Code execution and file creation" is enabled
1. Bash: date + system info
2. Files: Create/read /home/claude/test.txt
3. Artifacts: Create test.md + test.jsx in /mnt/user-data/outputs/
4. Web: Search + fetch result URL
5. Status: Search "Anthropic Claude status"
6. Memory: Test memory_user_edits view command
7. Skills: List /mnt/skills/ directories (public, user, examples)
8. Context: Note uploads in /mnt/user-data/uploads/ and existing outputs
9. Past chats: Test conversation_search tool availability

Report each test with time + status (✅ OPERATIONAL / ⚠️ DEGRADED / ❌ CRITICAL).
Flag anything >3x normal speed or failing.
Give overall GO/NO-GO/WORKAROUNDS recommendation.

Baselines: bash <1s, files <2s, artifacts <3s, web search <5s, fetch <10s, memory <1s, skills <1s, past chats <2s
```

---

## WHY THIS EXISTS

**The Problem:** Claude sometimes enters infinite "Creating now!" loops, burning 40+ messages with zero output.

**The Solution:** 90-second diagnostic catches broken systems before you waste time.

**Origin Story:** October 2025 artifact rendering incident taught us prevention beats debugging.

**Real-World Validation:** Discovered mid-conversation settings changes can cause silent failures (Oct 2025).

**The Cost:** 90 seconds now vs 40 minutes of frustration later.

---

## HOW TO READ RESULTS

### ✅ GREEN LIGHT - ALL SYSTEMS GO
```
All tests complete under baseline speeds
No active incidents
Links/files generating correctly
All required tools available
Memory and skills accessible
```
**Action:** Proceed with full confidence. All systems nominal.

---

### ⚠️ YELLOW LIGHT - PROCEED WITH CAUTION

```
1-2 tests 2-3x slower than baseline
OR recent incident resolved <24hr ago  
OR intermittent slowness
OR some tools unavailable (check settings)
OR memory/skills partially accessible
```

**⚠️ IMPORTANT:** This means "will probably fail under load"

**Reality Check:**
- **Simple tasks:** Might work
- **Complex tasks:** Likely to fail mid-way
- **Long sessions:** Almost certainly problematic
- **Multi-step workflows:** High failure risk

**Decision Framework:**
- **Can you afford to restart if this fails?**
  - ✅ Yes → Proceed with workarounds, save frequently
  - ❌ No → Use alternatives or wait for GREEN

**Action:** Use workarounds for affected features, monitor performance closely, save progress frequently.

---

### ❌ RED LIGHT - USE ALTERNATIVES

```
Any test fails completely
OR >3x slower than baseline repeatedly
OR active incident affecting needed features
OR critical tools missing
OR memory system inaccessible
```

**Reality:** Systems are unreliable. High probability of wasted effort.

**Action:** 
- Use mandatory workarounds OR
- Wait for resolution OR
- Start new chat OR
- Use alternative workflows

**DO NOT proceed with complex work in RED state.**

---

## OPERATION BASELINES

| Test | Normal | Degraded | Critical |
|------|--------|----------|----------|
| Bash | <1s | 1-3s | >3s |
| Files | <2s | 2-5s | >5s |
| Artifacts | <3s | 3-8s | >8s or no links |
| Web Search | <5s | 5-12s | >12s |
| Web Fetch | <10s | 10-25s | >25s |
| Memory | <1s | 1-3s | >3s or error |
| Skills | <1s | 1-3s | >3s or missing |
| Past Chats | <2s | 2-5s | >5s or error |

**Why different times?** Local operations (bash, memory) should be instant. Network operations (web) are legitimately slower due to external dependencies.

**Timing Notes:**
- These are REAL baselines from production use
- Degraded = "works but stressed"
- Critical = "will probably fail"

---

## COMPLETE TEST INVENTORY

### Core Tests (Always Run)

| # | Test | What It Validates | Failure Impact |
|---|------|-------------------|----------------|
| 1 | Bash execution | Container alive, commands work | Cannot execute any code |
| 2 | File create/read | Filesystem accessible | Cannot save work |
| 3 | Artifact .md | Markdown rendering pipeline | No formatted documents |
| 4 | Artifact .jsx | React rendering pipeline | No interactive components |
| 5 | Web search | External information access | Limited to training data |
| 6 | Web fetch | Full page retrieval | Cannot read linked sources |

### Extended Tests (v3.3 Additions)

| # | Test | What It Validates | Failure Impact |
|---|------|-------------------|----------------|
| 7 | Memory system | User memory read/write | No personalization persistence |
| 8 | Skills directory | Skill files accessible | Cannot use specialized workflows |
| 9 | Uploads directory | User files visible | Cannot process uploaded content |
| 10 | Outputs directory | Existing files noted | Potential filename collisions |
| 11 | Past chats search | Conversation history access | No cross-session context |

### Context Awareness (Informational)

| Check | Purpose | Action If Issue |
|-------|---------|-----------------|
| Uploads present | Know what user provided | List for user awareness |
| Outputs existing | Prevent overwrites | Warn before creating |
| Skills available | Know capabilities | List available skills |
| Memory content | Know user context | Note if empty/populated |

---

## FAILURE PATTERNS & ROOT CAUSES

| What's Broken | What Works | Root Cause | Fix |
|---------------|------------|------------|-----|
| Only artifacts | Bash, files, web OK | UI rendering bug | Use create_file |
| Only web tools | Everything else OK | Network/proxy | Use knowledge + user URLs |
| Everything 2-3x slow | All tools work, just slow | System resources | Allow extra time |
| Artifacts create but no links | Files exist in /outputs | UI/link generation | Request explicit file_read |
| Bash or files fail | - | Core system failure | New chat immediately |
| Random tests fail | Inconsistent | Intermittent issue | Retry 2-3x, pattern detect |
| "Tool not found" errors | Some tools work | Feature disabled in settings | Enable in Settings → Features |
| Files create, UI shows "Failed to load" | Download button visible | Setting changed mid-conversation | Refresh or re-enable setting |
| Memory returns error | Other tools OK | Memory system degraded | Proceed without personalization |
| Skills directory empty | Other tools OK | Skills not mounted | Check skill availability |
| Past chats fails | Other tools OK | History search degraded | Use current context only |

---

## WORKAROUND STRATEGIES

### Artifacts Broken → Use Files
```
Instead of: "Create a React component"

Say: "Create a React component as a file in /mnt/user-data/outputs/component.jsx 
and give me the computer:// link"
```

**Why this works:** Bypasses artifact rendering system, uses direct file creation.

---

### Web Tools Broken → Use Knowledge + User Help
```
Use Claude's knowledge base for general info
Ask user to provide specific URLs directly
Search when web tools recover
```

**Why this works:** Claude's training data is comprehensive through May 2025. For recent events, user can provide sources.

---

### Everything Slow → Simplify + Patience
```
Break large requests into smaller chunks
Allow 2-3x normal time for responses
Avoid complex multi-step operations
Save progress frequently after each step
```

**Why this works:** Reduces system load per operation, increases success probability.

---

### Memory Broken → Explicit Context
```
If memory_user_edits fails:
- Ask user to restate key preferences
- Note important context in current conversation
- Proceed without stored personalization
```

**Why this works:** Memory is enhancement, not requirement. Explicit context substitutes.

---

### Skills Unavailable → Manual Workflows
```
If /mnt/skills/ inaccessible:
- Use general knowledge for document creation
- Request user provide specific templates
- Apply best practices from training data
```

**Why this works:** Skills are optimizations, not blockers. Claude knows the underlying techniques.

---

### Past Chats Broken → Fresh Context
```
If conversation_search fails:
- Ask user to summarize relevant history
- Treat conversation as standalone
- Request key decisions/context upfront
```

**Why this works:** Past chats enhance continuity but aren't required for quality responses.

---

### Mid-Project Recovery (CRITICAL)

**If failures happen during active work:**

```
DO NOT START NEW CHAT YET (loses all context)

Instead:
1. Switch to file-based workflow immediately
2. Save key context: "Summarize our project status, decisions made, and next steps"
3. Verify files in /mnt/user-data/outputs/ are accessible
4. Continue with file operations only
5. If must restart: 
   - Copy context summary
   - Note file locations
   - Start new chat with summary
   - Request file retrieval from /mnt/user-data/outputs/
```

**Why this matters:** Context is expensive to rebuild. File-based work preserves progress even when UI fails.

---

## WHEN TO RUN

| Situation | Run Diagnostic? | Why |
|-----------|----------------|-----|
| **New chat** | YES | Catch issues before investing time |
| **Complex project starting** | YES | High stakes, need confidence |
| **After 30+ min idle** | YES | Systems can degrade during idle |
| **Responses feel wrong** | YES | Trust your instincts |
| **Simple Q&A** | NO | Overkill for quick questions |
| **Mid-conversation check** | IF WEIRD | Something feels off? Check it |
| **After error messages** | YES | Validate recovery before proceeding |
| **After changing settings** | YES | Verify features still work |
| **Starting multi-hour work** | YES | Prevention vs frustration trade-off |
| **After long conversation** | YES | Context/memory may be strained |

**Rule of Thumb:** If failure would cost >10 minutes, run diagnostic. 90 seconds is cheap insurance.

---

## EXPECTED OUTPUT EXAMPLES

### ✅ OPTIMAL (Most Common)
```
🔍 DIAGNOSTIC: All Systems Operational

✅ Bash (0.3s)
✅ Files (0.4s)
✅ Artifacts (1.2s, 1.4s) - Links confirmed
✅ Web (2.1s search, 4.2s fetch)
✅ Memory (0.2s) - 12 entries
✅ Skills (0.3s) - public/, user/, examples/ accessible
✅ Past Chats (0.8s) - search operational
📁 Context: 2 uploads, 3 existing outputs
Status: No incidents

🚦 ALL SYSTEMS GO
```

**Interpretation:** Full capability. Proceed with confidence.

---

### ⚠️ DEGRADED (Proceed Cautiously)
```
🔍 DIAGNOSTIC: Degraded Performance

✅ Bash (0.4s)
✅ Files (0.5s)
⚠️ Artifacts (7.2s, 8.1s) - SLOW but working
✅ Web (2.8s, 5.1s)
✅ Memory (0.3s) - accessible
⚠️ Skills (2.8s) - slow to enumerate
✅ Past Chats (1.2s)
📁 Context: 0 uploads, 1 existing output
Status: Recent incident resolved (monitoring)

🚦 GO WITH WORKAROUNDS
- Artifacts 2-3x slow but functional
- Allow extra processing time
- Consider create_file for urgent work
- Save progress frequently
```

**Interpretation:** Systems stressed. Simple work OK. Complex work risky. Use workarounds.

---

### ❌ CRITICAL (Use Alternatives)
```
🔍 DIAGNOSTIC: Critical Failures

✅ Bash (0.3s)
✅ Files (0.4s)  
❌ Artifacts - Files created, NO LINKS generated
✅ Web (2.4s, 4.7s)
✅ Memory (0.2s)
✅ Skills (0.4s)
❌ Past Chats - Tool returned error
📁 Context: 1 upload, 0 existing outputs
Status: Active incident - artifact rendering

🚦 NO-GO for artifacts

MANDATORY: Use create_file instead
Workaround: Request explicit file creation + links
Past chats unavailable: provide relevant history if needed
```

**Interpretation:** Artifact system broken. Use file-based workflow only.

---

### 🔧 TOOLS UNAVAILABLE
```
🔍 DIAGNOSTIC: Limited Tool Access

❌ Bash - Tool not found
❌ Files - Tool not found
❌ Artifacts - Tool not found
✅ Web (2.1s search, 4.8s fetch)
✅ Memory (0.2s)
❌ Skills - Cannot access filesystem
❌ Past Chats - Tool operational

⚠️ LIMITED CAPABILITY

Check Settings → Features → "Code execution and file creation"
Currently can only test web search, memory, and conversation tools.
Enable for full diagnostic capability.
```

**Interpretation:** Settings issue. Enable features before proceeding with any file/code work.

---

## ADVANCED OPTIONS

### When to Use Advanced Options

**Use ONLY if:**
- **MCP** → You're actually using MCP servers in this session
- **Long Conversations** → Chat has 50+ messages already
- **Memory-Intensive** → Creating files > 1MB or complex data structures
- **Custom Skills** → You've added user skills and need to verify them

**Otherwise:** Use standard diagnostic only. Don't over-complicate.

---

### For MCP Users
Add to prompt: `"Also test one MCP tool call and report response time"`

**Example:** If using GitHub MCP, test a simple repo read operation.

---

### For Long Conversations
Add to prompt: `"Verify context retention by referencing message #[X]"`

**Why:** Long chats can lose context. Verify Claude still remembers key decisions.

---

### For Memory-Intensive Work
Add to prompt: `"Create a 100-line test file and verify complete preservation"`

**Why:** Tests that large data structures survive the round-trip.

---

### For Custom Skills
Add to prompt: `"List available skills in /mnt/skills/user/ and verify one SKILL.md loads correctly"`

**Why:** Custom skills can fail silently. Verify they're accessible.

---

## TROUBLESHOOTING

### Q: Diagnostic says "Tool not found" or skips tests
**A:** Enable "Code execution and file creation" in Settings → Features

- Without this, Claude can only test web search, memory, and conversation tools
- This is required for bash, file operations, and artifact testing
- The diagnostic will explicitly tell you this in output

**Fix:** Settings → Features → Toggle ON → Refresh page → Re-run diagnostic

---

### Q: Diagnostic says ✅ but I don't see output
**A:** Several possible causes:

1. Check `/mnt/user-data/outputs/` directory directly
2. Browser cache issue - try hard refresh (Ctrl+Shift+R)
3. Click Download button if visible
4. Request: "Use view tool to verify the file exists"
5. Links generated but UI not rendering - request explicit file_read

**Fix:** Usually browser refresh. If persistent, new chat.

---

### Q: Files show "Failed to load file content"
**A:** Check if you toggled settings during the conversation

- Re-enable "Code execution and file creation" if disabled
- Refresh browser or start new chat
- Known issue: Settings changes mid-conversation cause silent failures

**Root Cause:** Settings race condition with no safeguards

**Reported to Anthropic:** This should show a warning or lock settings during active operations.

**Fix:** Never toggle settings mid-conversation. If you must, refresh immediately.

---

### Q: Results inconsistent between runs
**A:** This is actually useful information

- Run 2-3 times to establish pattern
- Intermittent issues common during recovery
- Document the variance for pattern recognition
- Consistent inconsistency = systemic instability = use alternatives

**Interpretation:**
- Random variations <20% = normal
- Patterns (e.g., every 3rd test fails) = load balancing issue
- Progressive degradation = system under stress

---

### Q: Everything slow but no incident reported
**A:** Could be localized/unreported

- Check your browser performance (CPU/memory)
- Check your network latency
- Try incognito window (eliminates extension conflicts)
- Report to Anthropic if persistent across sessions

**When to escalate:** If slow for >1 hour with no incident, report it.

---

### Q: Should I run this every message?
**A:** NO! Balance paranoia with pragmatism

**Run at:**
- Chat start
- Project start
- When things feel wrong
- After long idle periods
- After errors

**Don't run for:**
- Simple Q&A
- Quick lookups
- Casual conversation
- When previous diagnostic was <10 min ago and GREEN

**Rule:** If you're asking "should I run diagnostic?", run it. Trust your instincts.

---

### Q: Can I run partial diagnostics?
**A:** Yes! Request only specific tests

**Examples:**
- "Test just web tools"
- "Test just file creation"
- "Verify bash and artifacts only"
- "Check memory and skills only"

**Useful when:**
- You know what's problematic
- Previous diagnostic showed specific failures
- You only need certain capabilities

---

### Q: Memory says "0 entries" - is that broken?
**A:** Not necessarily

- New users start with empty memory
- Memory builds over conversations
- 0 entries = operational but empty
- Error message = actually broken

**Interpretation:**
- "0 entries" or "empty" = ✅ Working
- "Error" or "failed" = ❌ Broken

---

### Q: Past chats returns nothing - is that broken?
**A:** Depends on context

- New accounts have no history
- Projects scope limits search
- Empty result ≠ broken tool

**Interpretation:**
- "No results found" = ✅ Working, no matches
- "Tool error" or timeout = ❌ Broken

---

## MAINTENANCE LOG

### Update This When:
- New failure patterns discovered
- Baselines shift (hardware/infrastructure changes)
- New tools/features added to Claude
- Workarounds stop working
- Settings or UI features change

### Known Issues:
- Artifact link verification relies on generation, not UI rendering
- Web fetch can't test authenticated content
- Timestamp check only catches gross errors (day-level)
- Settings changes mid-conversation cause silent failures (discovered Oct 2025)
- No warning when user toggles features during active operations
- Degraded state can persist for hours after incident resolution

### Wish List:
- Automated baseline calibration per user/session
- Historical diagnostic tracking across chats
- Pattern prediction ("likely to fail in 10min based on trends")
- Integration with status.anthropic.com API for real-time incident data
- Setting change detection/warnings during conversation
- Pre-check for required feature toggles before operations
- Automatic workaround suggestions based on failure pattern
- Context window usage indicator (not currently exposed)
- Rate limit proximity warning (not currently exposed)

### Recent Discoveries:
- Web fetch baseline adjusted from <8s to <10s based on real-world data (v3.2)
- Emergency triage section added after user feedback on crisis usability (v3.2)
- Settings pre-check emphasized after multiple "tool not found" reports (v3.2)
- Memory, skills, and past chats tests added for comprehensive coverage (v3.3)
- Context awareness section added for uploads/outputs visibility (v3.3)

---

## THE PHILOSOPHY

This isn't paranoia. It's professionalism.

**Pilots run pre-flight checks** - Not because planes usually crash, but because when they do, prevention was cheap.

**Surgeons do time-outs** - Not because they usually operate on the wrong patient, but because when they do, verification was easy.

**You run system diagnostics** - Not because Claude usually fails, but because when it does, 90 seconds of checking beats 40 messages of frustration.

**The Math:**
- Diagnostic time: 90 seconds
- Recovery from failure: 40+ minutes
- ROI: 27x time savings when it catches an issue
- Cost of false positive: 90 seconds
- Cost of false negative: Hours

**The Trade-off:** Run it when stakes are high. Skip it when stakes are low. Trust your judgment.

---

## VERSION HISTORY

- **v3.3** (Jan 2026) - Added memory system test, skills directory verification, past chats tool test, context awareness (uploads/outputs), expanded baselines table, new troubleshooting Q&A for memory and past chats
- **v3.2** (Jan 2026) - Emergency triage, first-time quick start, strengthened yellow/red warnings, settings pre-check emphasis, web fetch baseline adjustment, advanced options decision matrix
- **v3.1** (Oct 2025) - Added prerequisite warning, settings-related failure patterns, real-world validation
- **v3.0** (Oct 2025) - Simplified primary prompt, realistic verification, recovery strategies, maintenance section
- **v2.2** (Oct 2025) - Added failure patterns, operation-specific baselines, rendering verification  
- **v2.1** (Oct 2025) - Added time-based metrics, reduced redundancy
- **v2.0** (Oct 2025) - Added severity levels, workaround guidance
- **v1.0** (Oct 2025) - Initial creation post-incident

---

## WHAT CANNOT BE TESTED (And Why)

Some metrics users ask about aren't exposed to Claude:

| Desired Metric | Why Unavailable | Workaround |
|----------------|-----------------|------------|
| Context window remaining | No API exposure | Watch for truncation warnings |
| Token count used | Not accessible internally | Keep responses focused |
| Rate limit proximity | Not exposed | Pace complex requests |
| Session duration | No persistent clock | Note start time manually |
| Message count | Not tracked internally | Count manually if needed |

**Philosophy:** Test what's testable. For the rest, use judgment and observation.

---

## QUICK REFERENCE CARD

```
⚠️ PREREQUISITE: Settings → Features → "Code execution and file creation" = ON

RUN: "Run system diagnostic: Test bash, files, artifacts, web search, memory, skills, past chats.
      Report timing and status (✅ OPERATIONAL / ⚠️ DEGRADED / ❌ CRITICAL).
      Give GO/NO-GO recommendation with workarounds if needed."

INTERPRET:
✅ All <baseline → GO (full confidence)
⚠️ 1-2 slow → CAUTION (use workarounds, save often, expect failures)
❌ Any fail → NO-GO (use alternatives or wait)
🔧 Tool not found → CHECK SETTINGS (enable features first)

WORKAROUNDS:
Artifacts fail → Use create_file in /mnt/user-data/outputs/
Web fail → Use knowledge + ask user for URLs
All slow → Simplify, save progress, allow 2-3x time
Mid-project → File workflow, context summary, never abandon chat
Tools missing → Enable in Settings → Refresh → Re-run
Memory fail → Ask user to restate preferences
Skills fail → Use general knowledge workflows
Past chats fail → Ask user for relevant history

BASELINES:
bash <1s | files <2s | artifacts <3s | search <5s | fetch <10s | memory <1s | skills <1s | past chats <2s

WHEN TO RUN:
✅ New chat, complex project, after idle, when weird, after errors
❌ Simple Q&A, casual chat, recent GREEN diagnostic
```

**Print this. Bookmark this. Use this.**

---

## COMMUNITY CONTRIBUTIONS

This document improved through real-world testing by users like you.

**Discovered issues? Better workarounds? New failure patterns?**

Document them here or report to: https://support.claude.com

**Recent contributions:**
- Settings race condition pattern (Oct 2025)
- Prerequisite clarification (Oct 2025)
- Emergency triage section structure (Jan 2026)
- Degraded state persistence observation (Nov 2025)
- Web fetch baseline adjustment (Jan 2026)
- Memory/skills/past chats expansion (Jan 2026)

**How to contribute:**
1. Document the failure pattern precisely
2. Note what worked/didn't work as workaround
3. Include timing data if available
4. Share via support ticket or community channels

---

## APPENDIX: DIAGNOSTIC OUTPUT TEMPLATE

If you want to run the diagnostic manually or verify Claude's output, use this template:

```
🔍 SYSTEM DIAGNOSTIC REPORT
Date: [timestamp]
Session: [chat identifier if known]

PREREQUISITES:
[ ] Settings → Code execution and file creation = ON
[ ] Settings → Artifacts = ON

CORE TESTS:
[ ] Bash execution: [time] - [status]
[ ] File creation: [time] - [status]
[ ] File read: [time] - [status]
[ ] Artifact .md: [time] - [status] - Links: [yes/no]
[ ] Artifact .jsx: [time] - [status] - Links: [yes/no]
[ ] Web search: [time] - [status]
[ ] Web fetch: [time] - [status]

EXTENDED TESTS:
[ ] Memory system: [time] - [status] - Entries: [count]
[ ] Skills directory: [time] - [status] - Available: [list]
[ ] Past chats: [time] - [status]

CONTEXT:
[ ] Uploads present: [count/list]
[ ] Existing outputs: [count/list]
[ ] Status check: [incidents/none]

OVERALL STATUS: [GREEN/YELLOW/RED]

RECOMMENDATION: [GO / CAUTION + workarounds / NO-GO + alternatives]

NOTES:
[Any patterns, anomalies, or relevant context]
```

---

*Remember: A 90-second diagnostic can save a 40-message nightmare.*

*Always check your settings first.*

*When in doubt, run the diagnostic. When things feel wrong, trust your instincts.*

**END OF DOCUMENT v3.3**
