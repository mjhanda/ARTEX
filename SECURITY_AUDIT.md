# Backdoor and supply-chain review

| | |
|---|---|
| **Commit reviewed** | `3cb0638` (`main`, identical to `origin/main` at review time) |
| **Review date** | 2026-11-26 |
| **Scope** | Backdoors, hidden access, data exfiltration and supply-chain tampering |
| **Result** | **No backdoor found** |

## Summary

No evidence of a backdoor or compromise was found. Nothing sends data to a destination the operator
has not configured, no hidden credential or authentication bypass exists, and there is no obfuscated
or self-executing code. The project's core dependency is a fork, which was checked against the
original and found clean.

This was a targeted review of the places a backdoor is most likely to sit, not a line-by-line
audit of all ~1,100 tracked files or every transitive dependency. Nothing was built or run.

## Method and findings

### 1. Build, install and CI pipeline

| Item | Finding |
|---|---|
| `Dockerfile` | Base images pinned by digest. nuclei, httpx, subfinder, katana, ffuf, dalfox and Node are verified against SHA-256 digests written in the file; sqlmap and nuclei-templates are pinned to exact commits. |
| npm | `npm ci --ignore-scripts` everywhere (no install-time code runs). All 747 `web/package-lock.json` entries and the `skills/api-recon` lockfile resolve to `registry.npmjs.org`. |
| `install.sh`, `update.sh`, `start.sh`, `start.bat`, `dev.sh`, `build.sh` | No hidden behaviour. Build uses `GOSUMDB=sum.golang.org`. |
| `.github/workflows` | `ci.yml` and `release.yml` run no untrusted PR code with secrets. `bot.yml` checks out the default branch only, with a token limited to issues/PR comments. Release jobs produce SHA-256 sums, an SBOM and provenance attestations. |

### 2. Forked core dependency (`norma`)

`go.mod` replaces `github.com/Autumn-27/norma` (the original author's agent harness: LLM calls, tool
execution, permissions) with `github.com/BaaRai/Norma v0.4.11`. Both were downloaded from
`proxy.golang.org` and compared.

- The original module stops at v0.4.4; v0.4.5–v0.4.11 exist only in the fork.
- Fork v0.4.4 is **byte-identical** to original v0.4.4.
- The fork's changes v0.4.4 → v0.4.11 (41 files, +2433/−169) were read in full: English
  translation of messages, an untrusted-output (prompt-injection) framing, redirect/dial hooks for
  WebFetch (SSRF guards), redacted-thinking support, an opt-in Keenable search backend, and tighter
  permissions (0700/0600) on spilled tool output.
- Removed lines are reformatting only. Every permission field (`PermissionMode`, `CanUseTool`,
  `Allowed`, `Disallowed`, `Hooks`) is still passed through.

### 3. Authentication and routing (`server/auth.go`, `server/server.go`)

- bcrypt password hashes; HS256 JWTs with the signing method checked; 32-byte random key stored
  0600 outside the browsable data directory.
- One-time setup token (128-bit, constant-time compare) printed to stderr only.
- Password-version claim revokes old sessions on password change; failed reads fail closed.
- One mux; every `/api/` route goes through `requireAuth`. Exempt: the four `/api/auth/*`
  handlers (each enforces its own checks) and `/api/health`, `/api/ready` (no sensitive data
  without a valid token).
- Cookie-authenticated state changes require same origin. CORS does not allow the
  `Authorization` header cross-origin.
- No hard-coded credentials, magic headers or environment switches that skip authentication. All
  37 environment variables read by non-test code were listed; none acts as a hidden trigger.

### 4. Outbound network destinations

Every hard-coded host in non-test code matches a documented feature: LLM providers
(`api.anthropic.com`, `api.openai.com`, `api.deepseek.com`), search APIs (Brave, Tavily,
DuckDuckGo, Keenable), notification channels (Telegram, Feishu, DingTalk, WeChat Work),
`mcp.shodan.io`, and `api.github.com` for the update check, which is **off** unless
`ARTEX_UPDATE_CHECK` is set and reads only the latest tag name.

The browser extension, Bedrock gateway and triage decision model send only to operator-configured
endpoints (the triage client refuses redirects). The one real public IP in source
(`107.172.96.177`) is an example inside a tool description and is never contacted.

### 5. Obfuscation and hidden content

- No long base64/hex literals, no decode-then-execute code, no `eval` / `new Function`.
- No bidirectional-override or zero-width Unicode characters ("Trojan Source") anywhere.
- No unexpected binaries; only PNG/WebP/ICO images. `web/src/components/exploration-graph.tsx`
  contains one literal NUL byte used as a string-key separator (line 163): harmless.
- `.gitattributes` excludes `scripts/poc/`, `skills/edr-bypass-re/` and `skills/php2shell/` from
  generated source archives. These are offensive-research content for use against targets and are
  tracked openly in git.

### 6. Agent prompts and skills

No skill or prompt instructs the agent to send findings, credentials or data to any third party.
`hardening/intercept-rules.sql` blocks agents from fetching code from gist/raw GitHub, a defensive
measure.

### 7. Git history

Local `main` matched `origin/main`. Many outside PRs were merged on 2026-11-22/23. The ones
touching privileged code were read:

| Commit | Change | Assessment |
|---|---|---|
| `528e523`, `b6748f8` | Set `PR_SET_NO_NEW_PRIVS` before dropping privileges; fail closed | Hardens isolation |
| `c1e17ad` | Executor run-directory sharing via `O_NOFOLLOW`/`openat`, refuses hard links | Hardens against symlink/link attacks |
| `b1e419b`, `3b367c1` | Bedrock gateway profiles | Credentials go only to the configured gateway |
| `24cd7da`, `a3e44d3` | Advisory duplicate check via a decision model | Configured endpoint only, no redirects |
| `b708ea6` | "Context size telemetry ON by default" | Writes byte counts to the local `llm_context` table only; no content, no network |

## Operational recommendations

1. **Pin deployments to a reviewed commit** (currently `3cb0638`) instead of tracking `main`; the
   project merges outside contributions quickly.
2. **Review the `norma` fork on every bump.** The core harness is controlled by a single
   maintainer; diff the new version and `go.mod`/`go.sum` before updating.
3. **Run in Docker on Linux.** Run natively on macOS or as a non-root user, agent isolation is
   degraded and agents can read the keys, config and database credentials (shown in a startup
   banner).
4. **Keep the intercept proxy on localhost.** The recording proxy (`:8788`) has no
   authentication; Compose binds it and the UI to `127.0.0.1` by default. Only widen
   `ARTEX_BIND_ADDR` behind a firewall.
5. **Be aware of unhashed downloads:** `bbot` (PyPI), the Playwright npm packages and
   `get.docker.com` in `install.sh` are pinned by version only, not by hash.
6. **Install the browser extension only in a dedicated testing profile.** It needs `debugger`
   access on `<all_urls>` to capture traffic.

## Limitations

- Not a full vulnerability assessment (path traversal, injection etc. were not hunted).
- Original `norma` v0.4.4 code and the other third-party Go and npm modules were not read line by
  line; they were trusted via `go.sum` / lockfile integrity hashes.
- Container base images and pinned tool releases were trusted via their digests.
- Nothing was compiled or executed.
