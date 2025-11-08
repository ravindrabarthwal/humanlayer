---
date: 2025-11-08T12:27:22Z
researcher: claude
git_commit: 8632ba9cd08a0a3a00716e602112bc40e591695e
branch: claude/research-model-providers-011CUvQyHCich2hGprXSyHmW
repository: humanlayer
topic: "Alternative Models and Model Providers Architecture"
tags: [research, codebase, model-providers, vercel-ai-sdk, proxy, anthropic, openrouter, baseten]
status: complete
last_updated: 2025-11-08
last_updated_by: claude
---

# Research: Alternative Models and Model Providers Architecture

**Date**: 2025-11-08T12:27:22Z
**Researcher**: claude
**Git Commit**: 8632ba9cd08a0a3a00716e602112bc40e591695e
**Branch**: claude/research-model-providers-011CUvQyHCich2hGprXSyHmW
**Repository**: humanlayer

## Research Question
How are alternative models and model providers enabled in the codebase? What is the possibility of embedding Vercel AI SDK as an alternative model provider?

## Summary

The HumanLayer codebase implements a sophisticated **proxy-based model provider architecture** that enables switching between multiple AI providers (Anthropic, OpenRouter, Baseten) at the session level. The system uses a multi-layered abstraction:

1. **Claude Code Client Layer** - Only understands Anthropic models (opus/sonnet/haiku)
2. **Proxy Transformation Layer** - Converts between Anthropic and OpenAI API formats
3. **Provider Routing Layer** - Dynamically routes requests to appropriate providers based on configuration
4. **Session Configuration Layer** - Persists provider settings per session

Regarding **Vercel AI SDK integration**: The original Vercel AI SDK integration (`humanlayer-ts-vercel-ai-sdk/`) mentioned in CLAUDE.md **no longer exists** - it was removed in PR #646. However, the current architecture would support Vercel AI SDK as an additional provider through the existing proxy mechanism.

## Detailed Findings

### Model Provider Architecture

#### Core Model Abstraction (`/home/user/humanlayer/claudecode-go/types.go:12-19`)

The base model abstraction defines three Anthropic models as a simple enum:

```go
type Model string

const (
    ModelOpus   Model = "opus"
    ModelSonnet Model = "sonnet"
    ModelHaiku  Model = "haiku"
)
```

The Claude Code client operates exclusively with these model types, unaware of alternative providers.

#### Session-Level Configuration (`/home/user/humanlayer/hld/store/store.go:74-122`)

Each session stores provider configuration in the database:

```go
type Session struct {
    Model                 string  // Anthropic model name
    ModelID               string  // Full model identifier
    ProxyEnabled       bool
    ProxyBaseURL       string
    ProxyModelOverride string
    ProxyAPIKey        string
}
```

This enables different sessions to use different providers simultaneously.

#### Proxy Routing Logic (`/home/user/humanlayer/hld/api/handlers/proxy.go:133-169`)

The proxy handler implements a priority-based routing system:

1. **Session-specific proxy** - If `ProxyEnabled` and `ProxyBaseURL` are set
2. **OpenRouter** - If `OPENROUTER_API_KEY` environment variable exists
3. **Baseten** - If `BASETEN_API_KEY` environment variable exists
4. **Anthropic** - Default passthrough

```go
if session.ProxyEnabled && session.ProxyBaseURL != "" {
    targetURL = session.ProxyBaseURL + "/v1/chat/completions"
    needsTransform = true
} else if os.Getenv("OPENROUTER_API_KEY") != "" {
    targetURL = "https://openrouter.ai/api/v1/chat/completions"
    needsTransform = true
} else if os.Getenv("BASETEN_API_KEY") != "" {
    targetURL = "https://inference.baseten.co/v1/chat/completions"
    needsTransform = true
} else {
    targetURL = "https://api.anthropic.com/v1/messages"
    needsTransform = false
}
```

### Format Transformation System

#### Anthropic to OpenAI Transformation (`/home/user/humanlayer/hld/api/handlers/proxy_transform.go:12-146`)

The transformation layer converts:
- **System messages** - Anthropic's `system` field → OpenAI's system message role
- **Tool definitions** - Anthropic's `input_schema` → OpenAI's `parameters` format
- **Tool choice** - Maps between different tool selection syntaxes
- **Model names** - Uses `ProxyModelOverride` or provider-specific defaults

#### Response Transformation (`/home/user/humanlayer/hld/api/handlers/proxy_transform.go:209-290`)

Converts OpenAI responses back to Anthropic format:
- Message structure mapping
- Tool call format conversion
- Token usage field mapping

### Environment Injection Mechanism

#### Claude Process Configuration (`/home/user/humanlayer/hld/session/manager.go:383-409`)

When proxy is enabled, the session manager:
1. Sets `ANTHROPIC_BASE_URL` to point to the daemon's proxy endpoint
2. Injects a dummy `ANTHROPIC_API_KEY` (actual auth handled by proxy)

```go
proxyURL := fmt.Sprintf("http://localhost:%d/api/v1/anthropic_proxy/%s", httpPort, sessionID)
claudeConfig.Env["ANTHROPIC_BASE_URL"] = proxyURL
claudeConfig.Env["ANTHROPIC_API_KEY"] = "proxy-handled"
```

This redirects Claude CLI's API calls through the proxy without modifying Claude itself.

### UI Integration

#### Model Selector Component (`/home/user/humanlayer/humanlayer-wui/src/components/internal/SessionDetail/components/ModelSelector.tsx`)

The UI provides:
- Provider selection (Anthropic, OpenRouter, Baseten)
- Model configuration per provider
- API key management (stored in localStorage)
- Real-time session updates

```typescript
const handleApply = async () => {
  if (provider === 'anthropic') {
    proxyConfig = {
      proxyEnabled: false,
      proxyBaseUrl: undefined,
      proxyModelOverride: undefined,
    }
  } else if (provider === 'openrouter') {
    proxyConfig = {
      proxyEnabled: true,
      proxyBaseUrl: 'https://openrouter.ai/api/v1',
      proxyModelOverride: customModel || '',
      proxyApiKey: apiKey || undefined,
    }
  } // ... similar for baseten
}
```

### Authentication Patterns

#### Provider-Specific Auth (`/home/user/humanlayer/hld/api/handlers/proxy.go:34-83`)

Different providers use different authentication methods:
- **Anthropic**: `x-api-key` header
- **OpenRouter/Baseten**: `Authorization: Bearer` token

Priority order for API keys:
1. Session-specific `ProxyAPIKey`
2. Environment variables (`OPENROUTER_API_KEY`, `BASETEN_API_KEY`)

## Vercel AI SDK Integration Analysis

### Current State

The original Vercel AI SDK integration mentioned in CLAUDE.md **does not exist** in the current codebase:
- Directory `humanlayer-ts-vercel-ai-sdk/` is absent
- Main TypeScript SDK (`humanlayer-ts/`) was removed in PR #646
- Documentation still references it in `/home/user/humanlayer/docs/docs.knowledge.md:246-271`

### Integration Possibilities

The current proxy architecture **would support** Vercel AI SDK integration through several approaches:

#### Option 1: Vercel AI SDK as a Proxy Provider

Add Vercel AI SDK as another proxy target alongside OpenRouter and Baseten:

```go
// In proxy.go routing logic
} else if os.Getenv("VERCEL_AI_API_KEY") != "" {
    targetURL = "https://api.vercel.ai/v1/chat/completions"
    needsTransform = true
```

This would require:
1. Adding Vercel AI SDK API endpoint configuration
2. Implementing any Vercel-specific transformation logic
3. Adding UI support for Vercel provider selection

#### Option 2: Vercel AI SDK as a Client Library

Since Vercel AI SDK is primarily a client-side abstraction over various providers, it could be integrated at the TypeScript layer:

1. Install `@vercel/ai` package in `humanlayer-wui/` or `hlyr/`
2. Use Vercel AI SDK's provider abstraction for model selection
3. Route requests through the existing proxy architecture

#### Option 3: Direct Vercel AI SDK Integration

Recreate the removed `humanlayer-ts-vercel-ai-sdk/` package:
1. Build a new integration package using Vercel AI SDK
2. Implement HumanLayer approval flows using Vercel's streaming APIs
3. Provide as a separate NPM package

The documentation in `docs/docs.knowledge.md:246-271` shows previous patterns for:
- Tool parameter format (raw JSON schema)
- Streaming with `OpenAIStream` and `StreamingTextResponse`
- `TransformStream` for message injection

## Architecture Strengths

### Multi-Layer Abstraction
- Clean separation between Claude client and provider logic
- Session-level provider configuration without client modification
- Format transformation decoupled from routing

### Provider Flexibility
- Easy to add new providers through proxy configuration
- Supports both environment and session-specific configuration
- Unified interface regardless of backend provider

### Security Considerations
- API keys stored securely (encrypted in DB, not logged)
- Session-specific authentication isolation
- Proxy prevents direct exposure of provider endpoints

## Code References

### Core Components
- Model types: `/home/user/humanlayer/claudecode-go/types.go:12-19`
- Session storage: `/home/user/humanlayer/hld/store/store.go:74-122`
- Proxy handler: `/home/user/humanlayer/hld/api/handlers/proxy.go:85-422`
- Format transformation: `/home/user/humanlayer/hld/api/handlers/proxy_transform.go:12-290`
- Session manager: `/home/user/humanlayer/hld/session/manager.go:383-409`
- Model selector UI: `/home/user/humanlayer/humanlayer-wui/src/components/internal/SessionDetail/components/ModelSelector.tsx:52-296`

### Configuration Files
- OpenAPI schema: `/home/user/humanlayer/hld/api/openapi.yaml:1311-1410`
- Model context limits: `/home/user/humanlayer/hld/rpc/types_constants.go`

### Test Files
- OpenRouter integration: `/home/user/humanlayer/hld/daemon/daemon_openrouter_integration_test.go`
- Proxy transformation tests: `/home/user/humanlayer/hld/api/handlers/proxy_transform_test.go`
- Client tests: `/home/user/humanlayer/claudecode-go/client_test.go`

## Historical Context

Based on code references:
- The HumanLayer TypeScript SDK was removed in PR #646 (`/home/user/humanlayer/humanlayer.md:5`)
- External SDK now published to NPM as `@humanlayer/sdk` (version 0.7.7)
- Local daemon SDK exists at `/home/user/humanlayer/hld/sdk/typescript/`

## Open Questions

1. Are there plans to re-implement Vercel AI SDK integration given the removal in PR #646?
2. Would Vercel integration be better as a proxy provider or client-side library?
3. Should the CLAUDE.md file be updated to remove the outdated reference to `humanlayer-ts-vercel-ai-sdk/`?
4. Are there specific Vercel AI SDK features that would benefit the current architecture?