# Sandbox SDK API Reference

Detailed API for `@cloudflare/sandbox`. For full docs: https://developers.cloudflare.com/sandbox/api/

## Lifecycle

```typescript
getSandbox(binding: DurableObjectNamespace<Sandbox>, sandboxId: string, options?: SandboxOptions): Sandbox

interface SandboxOptions {
  sleepAfter?: string;     // Duration before auto-sleep (default: "10m")
  keepAlive?: boolean;     // Prevent auto-sleep (default: false)
  normalizeId?: boolean;   // Lowercase IDs for preview URLs (default: false)
}

await sandbox.destroy(): Promise<void>  // Immediately terminate and delete all state
```

## Commands

```typescript
await sandbox.exec(command: string, options?: ExecOptions): Promise<ExecResult>

interface ExecOptions {
  cwd?: string;           // Working directory
  env?: Record<string, string>;  // Environment variables
  timeout?: number;       // Timeout in ms (no default; runs without timeout if unset)
  stdin?: string;         // Input to command
  stream?: boolean;       // Enable streaming callbacks (default: false)
  onOutput?: (stream: 'stdout' | 'stderr', data: string) => void;  // With stream: true
}

interface ExecResult {
  stdout: string;
  stderr: string;
  exitCode: number;
  success: boolean;       // exitCode === 0
}

// Event-stream variant:
const stream = await sandbox.execStream(command: string, options?: ExecOptions): Promise<ReadableStream>
// Emits ExecEvent objects (start | stdout | stderr | complete | error); parse with parseSSEStream from '@cloudflare/sandbox'.
```

## Code Interpreter

```typescript
await sandbox.createCodeContext(options?: CreateContextOptions): Promise<CodeContext>

interface CreateContextOptions {
  language?: 'python' | 'javascript' | 'typescript';  // default: 'python'
  cwd?: string;           // Working directory (default: '/workspace')
  envVars?: Record<string, string>;
  timeout?: number;       // Request timeout in ms (default: 30000)
}

await sandbox.runCode(code: string, options?: RunCodeOptions): Promise<ExecutionResult>

interface RunCodeOptions {
  context?: CodeContext;  // Reuse context for state persistence
  language?: 'python' | 'javascript' | 'typescript';
  timeout?: number;       // Execution timeout in ms (default: 60000)
}

interface ExecutionResult {
  code: string;
  logs: { stdout: string[]; stderr: string[] };
  results: RichOutput[];  // text, html, png, json, etc.
  error?: { name: string; value: string; traceback: string[] };
  executionCount: number;
}
```

## Files

```typescript
await sandbox.writeFile(path: string, content: string, options?: WriteFileOptions): Promise<void>
await sandbox.readFile(path: string, options?: ReadFileOptions): Promise<ReadFileResult | ReadFileStreamResult>
await sandbox.exists(path: string): Promise<FileExistsResult>
await sandbox.mkdir(path: string, options?: MkdirOptions): Promise<void>
await sandbox.deleteFile(path: string): Promise<void>
await sandbox.renameFile(oldPath: string, newPath: string): Promise<void>
await sandbox.moveFile(sourcePath: string, destinationPath: string): Promise<void>
```

**No `listFiles()` SDK method** — list/enumerate directories via `exec`:

```typescript
const res = await sandbox.exec('ls -la /workspace/project');
```

## Sessions

```typescript
const session = await sandbox.createSession(options?: SessionOptions): Promise<ExecutionSession>
const session = await sandbox.getSession(sessionId: string): Promise<ExecutionSession>
await sandbox.deleteSession(sessionId: string): Promise<SessionDeleteResult>

interface SessionOptions {
  id?: string;             // Custom session ID (auto-generated if omitted)
  env?: Record<string, string | undefined>;
  cwd?: string;            // Working directory (default: '/workspace')
  commandTimeoutMs?: number;
}
```

`ExecutionSession` exposes the sandbox methods bound to that session (`session.exec(...)`, `session.runCode(...)`). A default session exists unless disabled — docs recommend `getSandbox(ns, id, { enableDefaultSession: false })` for explicit-session isolation.

## Ports

```typescript
await sandbox.exposePort(port: number, options: ExposePortOptions): Promise<ExposePortResponse>

interface ExposePortOptions {
  hostname: string;   // Required: your Worker's domain (preview URLs need wildcard DNS in prod)
  name?: string;      // Friendly name
  token?: string;     // Custom token: 1-16 chars [a-z0-9_-]
}

interface ExposePortResponse {
  port: number;
  url: string;        // Preview URL
  name: string;
}

await sandbox.unexposePort(port: number): Promise<void>
await sandbox.getExposedPorts(): Promise<GetExposedPortsResponse>
// GetExposedPortsResponse: { ports: Array<{ port: number; url: string; name: string }> }
```

**Tunnels** (recommended for most public-URL use cases — quick `*.trycloudflare.com` or named stable hostnames):

```typescript
const tunnel = await sandbox.tunnels.get(port: number, options?: { name?: string }): Promise<TunnelInfo>
const tunnels = await sandbox.tunnels.list(): Promise<TunnelInfo[]>
await sandbox.tunnels.destroy(portOrInfo: number | TunnelInfo): Promise<void>
```

Full docs: https://developers.cloudflare.com/sandbox/api/tunnels/

## Error Handling

Errors include context about the operation:

```typescript
try {
  await sandbox.exec('invalid-command');
} catch (error) {
  // error.message includes command and sandbox context
}
```

For `runCode()`, check `result.error` instead of catching:

```typescript
const result = await sandbox.runCode('1/0', { language: 'python' });
if (result.error) {
  console.error(result.error.name);  // "ZeroDivisionError"
}
```
