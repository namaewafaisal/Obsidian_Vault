# OpenCode free-keys setup: changelog

Date: 2026-12-10. Machine: Arch Linux, OpenCode 2.5.0 (CLI and desktop, installed from the official Arch repo).

## Summary

OpenCode now reads all four free-tier keys (Google Gemini, Groq, Cloudflare Workers AI, LongCat) from one folder of key files, so the CLI, the TUI and the desktop app use the same credentials. Three of the four pass a live test. LongCat's key is valid but its free quota was used up. A helper script, `ocx`, adds services and runs the tests. Hermes Agent is not installed yet.

## What the system is now

|   |   |
|---|---|
|Path|Purpose|
|`~/.config/ai-keys/`|One file per key (`google`, `groq`, `longcat`, `cloudflare`, `cloudflare.account`), mode 600, folder mode 700|
|`~/.config/opencode/opencode.json`|OpenCode config. Keys are referenced as `{file:~/.config/ai-keys/<name>}`|
|`~/.local/bin/ocx`|Helper script (mine, not part of OpenCode)|
|`~/.config/opencode/opencode.json.bak-*`|Timestamped backups made before each rewrite|
|`~/.config/opencode/.env`|Original plaintext key file. Still present (see To do)|
|`~/.local/share/opencode/auth.json`|OpenCode's own key store. Still holds older `google` and `groq` entries (see To do)|

### Standard OpenCode behavior used

- Google and Groq are built-in providers from OpenCode's catalog; the config only supplies the key.
- `{file:...}` reads a value from a file, so nothing depends on the shell or the GUI launcher's environment.
- LongCat and Cloudflare are custom OpenAI-compatible providers (`@ai-sdk/openai-compatible` plus a `baseURL` and a model list).
- Per-model `limit` and per-provider `blacklist` are documented config options.

### Custom (added by this setup)

- The `ai-keys` folder convention.
- `ocx`: `ocx init`, `ocx test`, `ocx add <id> [label]`, `ocx add <id> <baseURL> <model>...`.
- The test method: one-word prompt, run in a clean environment (`env -i`) and a throwaway directory, so a pass proves the key comes from the file.
- Extra accounts as separate provider IDs (for example `google-work`). This is plain config, not an official multi-account feature. Not yet tested on the real app.

## Provider status at the end of this session

|   |   |   |
|---|---|---|
|Provider|Result|Notes|
|Groq|Pass|`openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `qwen/qwen3.8-27b` are in the catalog. Test used `gpt-oss-20b`|
|Google|Pass|Passed: `gemini-3.6-flash`, `gemini-3.5-flash-lite`, `gemini-3-flash-preview`, `gemini-flash-lite-latest`, `gemma-4-31b-it`. "High demand" (temporary): `gemini-3.8-flash`, `gemini-flash-latest`, `gemini-4-hydrogen`. Zero free quota: `gemini-4-neon`, `gemini-4-carbon`, `gemini-pro-latest`, `gemini-3.1-pro-preview`. `gemini-2.5-flash-lite` is closed to new users|
|Cloudflare|Pass|`@cf/openai/gpt-oss-120b` passes. `@cf/meta/llama-3.3-70b-instruct-fp8-fast` passed once, then failed after the model attempted a tool call (cause unconfirmed)|
|LongCat|Key valid, quota used up|Retry later|
|APIsFreeLLM (`uncensored`)|Dead|HTTP 404 on `/v1/chat/completions`. Removal command was given; confirm it ran|

Google models with no free quota or that are deprecated were hidden from the picker with `blacklist`.

## Changes made, in order

1. **Diagnosis.** Showed the shell and the running GUI had none of the five variables, so `{env:...}` resolved to empty. Tested each key directly against its provider's model-list endpoint; all four keys were valid. Two claims in the earlier AI write-up were wrong: `qwen/qwen3.8-27b` is a valid Groq model, and `llama-3.3-70b-versatile` is not in the Groq list.
2. **Key files.** Copied each key from `.env` into its own file under `~/.config/ai-keys/` without printing it.
3. **First config rewrite.** Switched to `{file:}` and put the account ID into the Cloudflare URL. This version also added Google/Groq model whitelists, which were a mistake and were removed in step 5.
4. **Headless test.** Groq passed with an empty environment. Cloudflare failed on a 32,000-token output request, fixed with a per-model `limit`. LongCat hit its quota.
5. **`ocx` script.** Rebuilt the config from the script (no whitelists), added `add` and `test`, and tested the logic against a mock OpenCode.
6. **Corrections after real runs.** The script assumed `opencode models <provider>` works; on 2.5.0 it does not, so it now filters the full list. Tests now run in a temporary directory because one run let a model write a file to `/tmp/opencode/test.txt` (harmless, but it showed the test was not contained).
7. **Google defaults.** Compared the key's own model list with OpenCode's catalog, tested 12 models, set `gemini-3.6-flash` as the test default and `gpt-oss-120b` for Cloudflare, and applied the `blacklist`.
8. **Side test.** Generated an image through Cloudflare's FLUX.1 schnell endpoint with the same key (worked, about 536 KB). Not part of the OpenCode setup.

## Known limits and uncertainties

- Tests so far were headless from the terminal. The desktop app reading `opencode.json` is supported by evidence (it reached a provider that exists only in that file), but the model picker for each service has not been confirmed in the GUI or TUI.
- Only OpenCode 1 docs could be read. Anything that depends on 2.x behavior comes from this machine's output, not documentation.
- No automatic failover or key rotation; switching models is manual.
- Free-tier limits per service were not looked up.

## To do

1. Confirm `uncensored` is gone: `jq -c '.provider|keys' ~/.config/opencode/opencode.json`.
2. Fully quit and reopen OpenCode Desktop, then check that Google, Groq and Cloudflare appear in the picker and one chat works in each (GUI, then TUI).
3. Remove plaintext copies of the keys once step 2 passes: `~/.config/opencode/.env`, and the old `google` and `groq` entries in `auth.json`. Keep backups only if they contain no keys.
4. Install Hermes Agent. Prefer the official installer or pip over the AUR packages, which were 1-2 days old with almost no votes. Read any install script before running it. Hermes keeps its own settings in `~/.hermes/`, so plan to generate its key file from `~/.config/ai-keys/` instead of retyping keys.
5. Test `ocx add google <label>` with a real second Google key.
6. Retry LongCat after its quota resets; retry the Google models that said "high demand".
7. Decide whether to keep Cloudflare Llama 3.3 (tool-call failure) or rely on `gpt-oss-120b`.
8. Read the OpenCode 2 docs (`https://opencode.ai/docs/llms.txt`) to confirm `{file:}`, `limit`, `blacklist` and whether a native multi-account option exists (an `instanceOf` option appeared only in a fork's pull request).
9. Look up each provider's current free limits.
10. If dotfiles are kept in git: track `opencode.json` and `ocx`, never `~/.config/ai-keys/`. The Cloudflare account ID is inlined in `opencode.json`, so check you are comfortable sharing it.
11. Clean up old `opencode.json.bak-*` files after everything is confirmed.