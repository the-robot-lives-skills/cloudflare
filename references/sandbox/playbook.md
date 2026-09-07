# Cloudflare Sandbox SDK

Build secure, isolated code execution environments on Cloudflare Workers.

## FIRST: Verify Installation

```bash
npm install @cloudflare/sandbox
docker info  # Must succeed - Docker required for local dev
```

## Retrieval Sources

Your knowledge of the Sandbox SDK may be outdated. **Prefer retrieval over pre-training** for any Sandbox SDK task.

| Resource | URL |
|----------|-----|
| Docs | https://developers.cloudflare.com/sandbox/ |
| API Reference | https://developers.cloudflare.com/sandbox/api/ |
| Examples | https://github.com/cloudflare/sandbox-sdk/tree/main/examples |
| Get Started | https://developers.cloudflare.com/sandbox/get-started/ |

When implementing features, fetch the relevant doc page or example first.

## Required Configuration

**wrangler.jsonc** (exact - do not modify structure):

```jsonc
{
  "containers": [{
    "class_name": "Sandbox",
    "image": "./Dockerfile",
    "instance_type": "lite",
    "max_instances": 1
  }],
  "durable_objects": {
    "bindings": [{ "class_name": "Sandbox", "name": "Sandbox" }]
  },
  "migrations": [{ "new_sqlite_classes": ["Sandbox"], "tag": "v1" }]
}
```

**Worker entry** - must re-export Sandbox class:

```typescript
import { getSandbox } from '@cloudflare/sandbox';
export { Sandbox } from '@cloudflare/sandbox';  // Required export
```

## Quick Reference

| Task | Method |
|------|--------|
| Get sandbox | `getSandbox(env.Sandbox, 'user-123')` |
| Run command | `await sandbox.exec('python script.py')` |
| Run code (interpreter) | `await sandbox.runCode(code, { language: 'python' })` |
| Write file | `await sandbox.writeFile('/workspace/app.py', content)` |
| Read file | `await sandbox.readFile('/workspace/app.py')` |
| Create directory | `await sandbox.mkdir('/workspace/src', { recursive: true })` |
| List files | `await sandbox.exec('ls -la /workspace')` (no SDK list method) |
| Expose port | `await sandbox.exposePort(8080, { hostname: 'your-worker.example.com' })` |
| Public URL (tunnel) | `await sandbox.tunnels.get(8080)` — recommended for most public URLs |
| List exposed ports | `await sandbox.getExposedPorts()` |
| Destroy | `await sandbox.destroy()` |

## Core Patterns

### Execute Commands

```typescript
const sandbox = getSandbox(env.Sandbox, 'user-123');
const result = await sandbox.exec('python --version');
// result: { stdout, stderr, exitCode, success }

// Streaming: real-time output via callbacks or an event stream
await sandbox.exec('npm install', { stream: true, onOutput: (stream, data) => console.log(`[${stream}] ${data}`) });
const stream = await sandbox.execStream('npm run build');
for await (const ev of parseSSEStream(stream)) { /* start | stdout | stderr | complete | error */ }
```

### Code Interpreter (Recommended for AI)

Use `runCode()` for executing LLM-generated code with rich outputs:

```typescript
const ctx = await sandbox.createCodeContext({ language: 'python' });

await sandbox.runCode('import pandas as pd; data = [1,2,3]', { context: ctx });
const result = await sandbox.runCode('sum(data)', { context: ctx });
// result.results[0].text = "6"
```

**Languages**: `python`, `javascript`, `typescript`

State persists within context. Create explicit contexts for production.

### Sessions (Isolated Shell Contexts)

Sessions give independent cwd/env within one sandbox. A default session exists unless you pass `enableDefaultSession: false` to `getSandbox()` (recommended for isolation). Methods on the returned session object run in that session:

```typescript
const session = await sandbox.createSession({ id: 'build', cwd: '/workspace' });
await session.exec('npm test');  // session exposes sandbox methods, bound to it
```

### File Operations

```typescript
await sandbox.mkdir('/workspace/project', { recursive: true });
await sandbox.writeFile('/workspace/project/main.py', code);
const file = await sandbox.readFile('/workspace/project/main.py');
// No SDK list method — list directories via exec:
const files = await sandbox.exec('ls -la /workspace/project');
```

## When to Use What

| Need | Use | Why |
|------|-----|-----|
| Shell commands, scripts | `exec()` | Direct control, streaming |
| LLM-generated code | `runCode()` | Rich outputs, state persistence |
| Build/test pipelines | `exec()` | Exit codes, stderr capture |
| Data analysis | `runCode()` | Charts, tables, pandas |

## Extending the Dockerfile

**Pin the image tag to your `@cloudflare/sandbox` npm version** — the SDK checks version compatibility on startup and mismatched versions break. Current stable line: 0.12.x (npm/Docker Hub `0.12.9` as of 2026-08; docs examples may still show `0.7.0`). The image ships Python, Node.js, and common tools (verify per tag).

Add dependencies by extending the Dockerfile:

```dockerfile
FROM docker.io/cloudflare/sandbox:0.12.9  # match your installed @cloudflare/sandbox version

# Python packages
RUN pip install requests beautifulsoup4

# Node packages (global)
RUN npm install -g typescript

# System packages
RUN apt-get update && apt-get install -y ffmpeg && rm -rf /var/lib/apt/lists/*

EXPOSE 8080  # Required for local dev port exposure
```

Keep images lean - affects cold start time.

## Public URLs (Tunnels + Port Exposure)

**Tunnels are the docs-recommended path for most public-URL use cases** (named tunnels for production traffic, webhooks, OAuth callbacks; quick tunnels for dev/demos):

```typescript
const tunnel = await sandbox.tunnels.get(8080);                    // quick: random *.trycloudflare.com URL
const stable = await sandbox.tunnels.get(8080, { name: 'app' });   // named: https://app.your-zone.com (needs CLOUDFLARE_API_TOKEN)
```

**exposePort** fronts the URL with your Worker instead of Cloudflare's edge — requires a `hostname` option (your Worker's domain):

```typescript
const { port, url, name } = await sandbox.exposePort(8080, { hostname: 'your-worker.example.com' });
```

**Production requirement (exposePort)**: needs a custom domain with wildcard DNS (`*.yourdomain.com`). The `.workers.dev` domain does not support preview URL subdomains.

**1.0 preview**: `@cloudflare/sandbox@next` + image line `cloudflare/sandbox:next` exists — do not mix preview package with stable image tags.

See: https://developers.cloudflare.com/sandbox/guides/expose-services/

## Untrusted-Code Security Notes

- **Never bake secrets into the image or sandbox env** — pass per-process env (`startProcess(cmd, { env: { API_KEY: env.API_KEY } })`) or use outbound handlers so the sandbox never sees the real credential.
- **Don't interpolate user input into shell commands** — write input to a file via the file API, or allowlist-sanitize (command injection).
- **Isolation**: each sandbox is its own VM with CPU/memory/disk quotas; per-user isolation comes from separate sandbox IDs, not processes within one sandbox.
- **You own app-level auth**: authentication, rate limiting, input validation are your responsibility (see https://developers.cloudflare.com/sandbox/concepts/security/).
- Exposed URLs are public until unexposed; a container restart rotates the hostname.

## OpenAI Agents SDK Integration

The SDK provides helpers for OpenAI Agents at `@cloudflare/sandbox/openai`:

```typescript
import { Shell, Editor } from '@cloudflare/sandbox/openai';
```

See `examples/openai-agents` for complete integration pattern.

## Sandbox Lifecycle

- `getSandbox()` returns immediately - container starts lazily on first operation
- Containers sleep after 10 minutes of inactivity (configurable via `sleepAfter`)
- Use `destroy()` to immediately free resources
- Same `sandboxId` always returns same sandbox instance

## Anti-Patterns

- **Don't use internal clients** (`CommandClient`, `FileClient`) - use `sandbox.*` methods
- **Don't skip the Sandbox export** - Worker won't deploy without `export { Sandbox }`
- **Don't hardcode sandbox IDs for multi-user** - use user/session identifiers
- **Don't forget cleanup** - call `destroy()` for temporary sandboxes

## Detailed References

- **[api-quick-ref.md](./api-quick-ref.md)** - Full API with options and return types
- **[examples.md](./examples.md)** - Example index with use cases
