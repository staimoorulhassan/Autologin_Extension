# AutoLogin Extension — Custom AI Provider Rebuild

**Date:** 2026-05-15  
**Branch:** fix/vercel-static-deploy  
**Status:** Approved, pending implementation

---

## Goal

Replace the current dual-provider AI setup (Pollinations primary + OpenRouter fallback) with a single, user-configured OpenAI-compatible endpoint. All existing extension features remain identical.

---

## What Changes

### 1. `autologin-extension/src/automation/ai-agent.ts`

**Delete:**
- `AI_CONFIG` object (Pollinations + OpenRouter blocks, ~15 lines)
- `getApiKeys()` — reads `pollinations_api_key` / `openrouter_api_key` from storage
- `callAIWithVision()` — 60-line dual-provider vision call with OpenRouter model loop
- `callAIText()` — 70-line dual-provider text call

**Add:**
- `CustomConfig` interface `{ baseUrl: string; apiKey: string; model: string }`
- `getCustomConfig()` — reads `custom_api_base_url`, `custom_api_key`, `custom_model_name` from `chrome.storage.local`
- Simplified `callAIWithVision()` — validates config is set, calls `tryVisionEndpoint()` once
- Simplified `callAIText()` — single POST to `{baseUrl}/chat/completions` with configured model

**Keep unchanged:**
- `tryVisionEndpoint()` — already a generic OpenAI-compatible caller, no changes needed
- All public function signatures: `analyzePageForLogin`, `solveCaptcha`, `analyzeLoginFailure`, `decideNextAction`, `getSiteHintsForUrl`, `logAIInteraction`
- All prompts, JSON parsing, CAPTCHA logic, selector cleaning, action decision rules

**Error contract:** If `baseUrl` or `model` is empty in storage, both `callAIWithVision` and `callAIText` return `{ success: false, error: 'Custom AI not configured — set Base URL and Model in Options' }`.

---

### 2. `autologin-extension/public/options.js`

**Delete:**
- `loadApiKey()` — loads Pollinations + OpenRouter keys, updates two status elements
- `savePollinationsKey()` — saves `pollinations_api_key`
- `saveApiKey()` — saves `openrouter_api_key`
- All event listeners for: `savePollinationsKeyBtn`, `togglePollinationsKey`, `pollinationsKeyInput`, `saveApiKeyBtn`, `toggleApiKey`, `apiKeyInput`

**Add:**
- `loadCustomConfig()` — reads `custom_api_base_url`, `custom_api_key`, `custom_model_name`; populates three inputs; shows status
- `saveCustomConfig()` — writes all three keys at once on button click
- Status: green (`✅ Custom AI configured`) if baseUrl + model set; amber (`⚠️ Set Base URL and Model`) if either missing; grey if all blank
- Event listeners for: `saveCustomConfigBtn`, `toggleCustomKey`, `customKeyInput`

**Keep unchanged:**
- `handleDirectImport()`, `parseCSV()`, `parseColonDelimited()`, `parseCSVLine()`, `showMessage()`
- `confirmClearData()`, `clearAllData()`
- Back-link logic, progress box, DOMContentLoaded listener structure

---

### 3. `autologin-extension/public/options.html`

**Delete:** The entire "AI Settings" `<div class="section">` block (Pollinations key + OpenRouter key inputs, ~40 lines of HTML).

**Add:** New "AI Settings" section with three fields:
```
Base URL       [input text              ] [Save]
API Key        [input password] [Show]   [Save]  (shared Save button)
Model Name     [input text              ] [Save]
Status line: dynamic feedback
```
Single "Save AI Settings" button saves all three at once.

**Keep unchanged:** All other sections (Import Credentials, Settings/Clear Data, About).

---

## What Stays Identical (Untouched Files)

| File | Reason |
|------|--------|
| `background/worker.ts` | Alarm-based state machine, batch orchestration — calls `decideNextAction()` whose signature is unchanged |
| `content/contentMain.ts` | DOM manipulation, `EXECUTE_DOM_ACTION` handler |
| `messaging/types.ts` | All message types |
| `popup/popup.tsx` | React UI, live AI feed, escalation |
| `manifest.json` | Chrome MV3 config |
| `package.json`, build config | No dependency changes |
| All `src/__tests__/` | Test files unchanged |

---

## Storage Key Migration

| Old key (deleted) | New key (added) |
|-------------------|-----------------|
| `pollinations_api_key` | `custom_api_base_url` |
| `openrouter_api_key` | `custom_api_key` |
| _(none)_ | `custom_model_name` |

Old keys are simply no longer read or written — no migration needed since they hold no data the new system needs.

---

## Practical Note: Source Files Not on Disk

The `autologin-extension/` source tree exists in git history but is not present in the current working directory. The first implementation step is to restore it:

```bash
git checkout main -- autologin-extension/
```

This restores the full source tree from the `main` branch so edits can be made to the actual files.

---

## Success Criteria

- Extension loads without errors in Chrome
- Options page shows three fields: Base URL, API Key, Model Name
- Entering a custom endpoint URL + model name and running a batch login uses that endpoint exclusively
- All existing features work: credential import, batch login, CAPTCHA pause/resume, popup live feed, escalation, on-demand export
- No Pollinations or OpenRouter references remain in `ai-agent.ts` or `options.*`
