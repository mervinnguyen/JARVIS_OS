# JARVIS Neural AI Operating System
## Production Architecture — All Phases

```
 ██╗ █████╗ ██████╗ ██╗   ██╗██╗███████╗
 ██║██╔══██╗██╔══██╗██║   ██║██║██╔════╝
 ██║███████║██████╔╝██║   ██║██║███████╗
██ ██║██╔══██║██╔══██╗╚██╗ ██╔╝██║╚════██║
╚████╔╝██║  ██║██║  ██║ ╚████╔╝ ██║███████║
 ╚═══╝ ╚═╝  ╚═╝╚═╝  ╚═╝  ╚═══╝  ╚═╝╚══════╝
 Neural AI Operating System v4.1.0
```

---

## Table of Contents

1. [System Philosophy & Architecture Principles](#1-system-philosophy)
2. [Monorepo Structure](#2-monorepo-structure)
3. [Phase 1: Core Architecture & Infrastructure](#3-phase-1-core-architecture)
4. [Phase 2: Backend Services & AI Orchestration](#4-phase-2-backend)
5. [Phase 3: Frontend Shell & UI System](#5-phase-3-frontend)
6. [Phase 4: Voice & Real-Time Streaming](#6-phase-4-voice)
7. [Phase 5: Agent Framework & Memory System](#7-phase-5-agents)
8. [Phase 6: Production Deployment](#8-phase-6-production)
9. [Database Schemas](#9-database-schemas)
10. [API Contracts](#10-api-contracts)
11. [Environment Variables](#11-environment-variables)

---

## 1. System Philosophy

JARVIS is architected as a **polyglot microservice mesh** with an event-driven backbone. Every design decision follows these axioms:

| Principle | Implementation |
|-----------|----------------|
| **Determinism** | CRDT state, idempotent APIs, event sourcing |
| **Composability** | Plugin SDK, capability-based permissions |
| **Observability** | OpenTelemetry spans on every service boundary |
| **Resilience** | Circuit breakers, bulkheads, exponential backoff |
| **Performance** | Streaming-first, lazy hydration, GPU-accelerated UI |

### Architecture Style: Event-Driven Microservices + Clean Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                             │
│  Next.js 15 · React 19 · Three.js · GSAP · Framer Motion    │
└──────────────────────────┬──────────────────────────────────┘
                           │ WebSocket / HTTP2 / SSE
┌──────────────────────────▼──────────────────────────────────┐
│                 API GATEWAY (Node.js)                       │
│      JWT Auth · Rate Limiting · Request Routing             │
│      WebSocket Hub · SSE Manager · gRPC Proxy               │
└──────┬──────────┬──────────┬──────────┬────────────────────-┘
       │          │          │          │
  ┌────▼───┐ ┌───▼────┐ ┌───▼────┐ ┌──▼───────┐
  │  AI    │ │ Voice  │ │ Agent  │ │ Memory   │
  │Orchestr│ │Service │ │Service │ │ Service  │
  │(Python)│ │(Python)│ │(Python)│ │ (Python) │
  └────┬───┘ └───┬────┘ └───┬────┘ └──┬───────┘
       │          │          │          │
       └──────────┴──────────┴──────────┘
                           │
              ┌────────────▼────────────┐
              │    MESSAGE BUS (Redis)  │
              │  Pub/Sub · Streams ·    │
              │  Distributed Cache      │
              └────────────┬────────────┘
                           │
       ┌───────────────────┼───────────────────┐
  ┌────▼─────┐       ┌─────▼──────┐     ┌──────▼──────-┐
  │PostgreSQL│       │  Qdrant    │     │    Minio     │
  │(Prisma)  │       │(Vector DB) │     │(Object Store)│
  └──────────┘       └────────────┘     └─────────────-┘
```

---

## 2. Monorepo Structure

```
jarvis-os/
├── apps/
│   ├── web/                          # Next.js 15 frontend
│   ├── gateway/                      # Node.js API gateway
│   ├── ai-orchestrator/              # Python FastAPI — LLM routing
│   ├── voice-service/                # Python FastAPI — speech pipeline
│   ├── agent-service/                # Python FastAPI — autonomous agents
│   ├── memory-service/               # Python FastAPI — vector memory
│   ├── vision-service/               # Python FastAPI — computer vision
│   └── plugin-sandbox/              # Sandboxed plugin runtime
│
├── packages/
│   ├── @jarvis/ui/                   # Shared React component library
│   ├── @jarvis/config/               # Shared ESLint/TypeScript configs
│   ├── @jarvis/types/                # Shared TypeScript types
│   ├── @jarvis/sdk/                  # Plugin developer SDK
│   ├── @jarvis/proto/                # gRPC protobuf definitions
│   └── @jarvis/telemetry/            # Shared observability utilities
│
├── infra/
│   ├── docker/                       # Dockerfiles per service
│   ├── k8s/                          # Kubernetes manifests
│   ├── terraform/                    # Infrastructure as Code
│   └── nginx/                        # Reverse proxy config
│
├── scripts/
│   ├── dev-up.sh                     # Start full dev environment
│   ├── migrate.sh                    # Run DB migrations
│   └── seed.sh                       # Seed development data
│
├── .github/
│   └── workflows/                    # CI/CD pipelines
│
├── docker-compose.yml
├── docker-compose.prod.yml
├── turbo.json                        # Turborepo pipeline config
├── pnpm-workspace.yaml
└── README.md
```

---

## 3. Phase 1: Core Architecture

### 3.1 Tech Stack Rationale

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Frontend Framework** | Next.js 15 (App Router) | RSC for initial load perf, streaming UI, edge runtime support |
| **UI State** | Zustand + Immer | Minimal boilerplate, atomic selectors, no re-render storms |
| **Animation** | Framer Motion + GSAP | FM for component-level, GSAP for timeline orchestration |
| **3D** | React Three Fiber + Three.js | Declarative GPU rendering, R3F handles React lifecycle |
| **AI Routing** | LangChain (Python) | Provider-agnostic, tool-calling, chain composition |
| **Vector DB** | Qdrant | Rust performance, HNSW indexing, filterable payloads |
| **Message Bus** | Redis Streams | Low-latency pub/sub, persistent consumer groups, no Kafka ops overhead |
| **API Gateway** | Node.js + Fastify | Non-blocking I/O, WebSocket multiplexing, plugin ecosystem |
| **AI Services** | FastAPI (Python) | Native async, Pydantic validation, OpenAPI docs, Uvicorn/Gunicorn |

### 3.2 Service Communication Matrix

```
Service              → Gateway    → AI Orch   → Voice     → Agent     → Memory
Gateway              ←           ← gRPC      ← WebSocket ← gRPC      ← gRPC
AI Orchestrator      → HTTP/SSE  ←           →Redis      → gRPC      → gRPC
Voice Service        → WebSocket →Redis      ←           →Redis      ×
Agent Service        → SSE       → gRPC      ×           ←           → gRPC
Memory Service       × gRPC      ← gRPC      ×           ← gRPC      ←
```

Legend: `→` initiates, `←` responds, `×` no direct communication, uses Redis

### 3.3 Data Flow: Conversational Query

```
1. User types query → WebSocket → Gateway
2. Gateway validates JWT, rate-limits, routes to AI Orchestrator
3. AI Orchestrator:
   a. Embeds query → Memory Service (vector search, top-K=8)
   b. Retrieves relevant episodic context
   c. Builds prompt with memory + system context
   d. Routes to selected LLM provider (Claude/OpenAI/Gemini/Ollama)
   e. Streams tokens → Gateway → WebSocket → Client
4. On completion:
   a. AI Orchestrator publishes to Redis Stream: "conversation.completed"
   b. Memory Service subscribes, indexes new exchange
   c. Agent Service checks for actionable intents
```

---

## 4. Phase 2: Backend Services

### 4.1 API Gateway (`apps/gateway/`)

**Technology:** Node.js 22 + Fastify 4 + TypeScript

```typescript
// apps/gateway/src/server.ts
import Fastify from 'fastify';
import { fastifyWebsocket } from '@fastify/websocket';
import { fastifyJwt } from '@fastify/jwt';
import { fastifyRateLimit } from '@fastify/rate-limit';
import { fastifyCors } from '@fastify/cors';
import { WebSocketHub } from './ws/WebSocketHub';
import { ServiceRegistry } from './registry/ServiceRegistry';
import { CircuitBreaker } from './resilience/CircuitBreaker';
import { trace } from '@opentelemetry/api';

const tracer = trace.getTracer('jarvis-gateway', '1.0.0');

export async function buildServer() {
  const app = Fastify({
    logger: {
      transport: {
        target: 'pino-pretty',
        options: { colorize: true, translateTime: 'HH:MM:ss' }
      }
    },
    trustProxy: true
  });

  await app.register(fastifyJwt, { secret: process.env.JWT_SECRET! });
  await app.register(fastifyRateLimit, {
    global: true,
    max: 200,
    timeWindow: '1 minute',
    redis: redisClient,
    keyGenerator: (req) => req.user?.id ?? req.ip
  });
  await app.register(fastifyCors, {
    origin: process.env.ALLOWED_ORIGINS?.split(',') ?? ['http://localhost:3000'],
    credentials: true
  });
  await app.register(fastifyWebsocket, {
    options: {
      maxPayload: 1048576,
      perMessageDeflate: true
    }
  });

  // Auth hook
  app.addHook('onRequest', async (req, reply) => {
    const public_paths = ['/health', '/auth/login', '/auth/register'];
    if (!public_paths.includes(req.url)) {
      try {
        await req.jwtVerify();
      } catch {
        reply.status(401).send({ error: 'UNAUTHORIZED', code: 'JWT_INVALID' });
      }
    }
  });

  // WebSocket Hub — multiplexes all real-time communication
  const wsHub = new WebSocketHub(app);
  app.decorate('wsHub', wsHub);

  // Service registry with health checking
  const registry = new ServiceRegistry({
    services: {
      'ai-orchestrator': process.env.AI_ORCHESTRATOR_URL!,
      'voice-service': process.env.VOICE_SERVICE_URL!,
      'agent-service': process.env.AGENT_SERVICE_URL!,
      'memory-service': process.env.MEMORY_SERVICE_URL!,
    },
    healthCheckInterval: 5000
  });

  // Register route modules
  await app.register(import('./routes/chat'), { prefix: '/api/v1/chat' });
  await app.register(import('./routes/agents'), { prefix: '/api/v1/agents' });
  await app.register(import('./routes/memory'), { prefix: '/api/v1/memory' });
  await app.register(import('./routes/voice'), { prefix: '/api/v1/voice' });
  await app.register(import('./routes/system'), { prefix: '/api/v1/system' });

  return app;
}
```

```typescript
// apps/gateway/src/ws/WebSocketHub.ts
import type { FastifyInstance } from 'fastify';
import type { WebSocket } from 'ws';
import { Redis } from 'ioredis';
import { EventEmitter } from 'events';

export interface WSClient {
  id: string;
  userId: string;
  socket: WebSocket;
  subscriptions: Set<string>;
  connectedAt: Date;
  lastPing: Date;
}

export type WSMessage<T = unknown> = {
  type: string;
  payload: T;
  requestId?: string;
  timestamp: number;
};

export class WebSocketHub extends EventEmitter {
  private clients = new Map<string, WSClient>();
  private userSessions = new Map<string, Set<string>>();
  private redis: Redis;

  constructor(private app: FastifyInstance) {
    super();
    this.redis = new Redis(process.env.REDIS_URL!);
    this.setupRoutes();
    this.subscribeToRedisStreams();
    this.startPingLoop();
  }

  private setupRoutes() {
    this.app.get('/ws', { websocket: true }, (socket, req) => {
      const clientId = crypto.randomUUID();
      const client: WSClient = {
        id: clientId,
        userId: req.user.id,
        socket,
        subscriptions: new Set(),
        connectedAt: new Date(),
        lastPing: new Date()
      };

      this.clients.set(clientId, client);
      const userSet = this.userSessions.get(req.user.id) ?? new Set();
      userSet.add(clientId);
      this.userSessions.set(req.user.id, userSet);

      this.send(clientId, {
        type: 'CONNECTION_ESTABLISHED',
        payload: { clientId, serverTime: Date.now() },
        timestamp: Date.now()
      });

      socket.on('message', (raw) => this.handleMessage(clientId, raw));
      socket.on('close', () => this.handleDisconnect(clientId));
      socket.on('pong', () => { client.lastPing = new Date(); });
    });
  }

  private handleMessage(clientId: string, raw: Buffer | string) {
    try {
      const msg: WSMessage = JSON.parse(raw.toString());
      this.emit(`client:${msg.type}`, { clientId, ...msg });
    } catch (err) {
      this.app.log.error({ clientId, err }, 'WS parse error');
    }
  }

  send<T>(clientId: string, msg: WSMessage<T>) {
    const client = this.clients.get(clientId);
    if (client?.socket.readyState === 1) {
      client.socket.send(JSON.stringify(msg));
    }
  }

  broadcast<T>(userId: string, msg: WSMessage<T>) {
    const sessions = this.userSessions.get(userId);
    if (!sessions) return;
    for (const clientId of sessions) {
      this.send(clientId, msg);
    }
  }

  private subscribeToRedisStreams() {
    // Subscribe to AI streaming tokens from Python services
    const sub = this.redis.duplicate();
    sub.subscribe('jarvis:stream:tokens', 'jarvis:agent:updates', 'jarvis:system:events');
    sub.on('message', (channel, message) => {
      const data = JSON.parse(message);
      if (data.userId) {
        this.broadcast(data.userId, {
          type: this.channelToWSType(channel),
          payload: data,
          timestamp: Date.now()
        });
      }
    });
  }

  private channelToWSType(channel: string): string {
    const map: Record<string, string> = {
      'jarvis:stream:tokens': 'AI_TOKEN_STREAM',
      'jarvis:agent:updates': 'AGENT_STATUS_UPDATE',
      'jarvis:system:events': 'SYSTEM_EVENT'
    };
    return map[channel] ?? 'UNKNOWN';
  }

  private startPingLoop() {
    setInterval(() => {
      const now = new Date();
      for (const [id, client] of this.clients) {
        const staleSecs = (now.getTime() - client.lastPing.getTime()) / 1000;
        if (staleSecs > 30) {
          client.socket.terminate();
          this.handleDisconnect(id);
        } else {
          client.socket.ping();
        }
      }
    }, 10_000);
  }

  private handleDisconnect(clientId: string) {
    const client = this.clients.get(clientId);
    if (!client) return;
    this.userSessions.get(client.userId)?.delete(clientId);
    this.clients.delete(clientId);
    this.emit('client:disconnected', { clientId, userId: client.userId });
  }
}
```

### 4.2 AI Orchestrator (`apps/ai-orchestrator/`)

**Technology:** Python 3.12 + FastAPI + LangChain + asyncio

```python
# apps/ai-orchestrator/src/orchestrator/router.py
from __future__ import annotations
import asyncio
from typing import AsyncIterator, Literal
from dataclasses import dataclass, field
from enum import Enum

from langchain_anthropic import ChatAnthropic
from langchain_openai import ChatOpenAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_community.llms import Ollama
from langchain_core.messages import BaseMessage, HumanMessage, AIMessage, SystemMessage
from langchain_core.callbacks import AsyncCallbackHandler

from .context_builder import ContextBuilder
from .tool_registry import ToolRegistry
from ..memory.client import MemoryServiceClient
from ..telemetry import get_tracer

tracer = get_tracer(__name__)

class ModelProvider(str, Enum):
    CLAUDE = "claude"
    OPENAI = "openai"
    GEMINI = "gemini"
    OLLAMA = "ollama"

@dataclass
class InferenceRequest:
    conversation_id: str
    user_id: str
    messages: list[dict]
    model: str = "claude-sonnet-4-20250514"
    provider: ModelProvider = ModelProvider.CLAUDE
    tools: list[str] = field(default_factory=list)
    temperature: float = 0.7
    max_tokens: int = 4096
    stream: bool = True
    use_memory: bool = True

@dataclass
class InferenceMetrics:
    prompt_tokens: int = 0
    completion_tokens: int = 0
    latency_ms: float = 0.0
    provider: str = ""
    model: str = ""

class StreamingTokenHandler(AsyncCallbackHandler):
    """Broadcasts tokens to Redis for WebSocket relay."""

    def __init__(self, redis_client, user_id: str, conversation_id: str):
        self.redis = redis_client
        self.user_id = user_id
        self.conversation_id = conversation_id
        self._buffer = []

    async def on_llm_new_token(self, token: str, **kwargs) -> None:
        self._buffer.append(token)
        # Publish every token for ultra-low latency streaming
        await self.redis.publish(
            "jarvis:stream:tokens",
            json.dumps({
                "userId": self.user_id,
                "conversationId": self.conversation_id,
                "token": token,
                "type": "TOKEN"
            })
        )

    async def on_llm_end(self, response, **kwargs) -> None:
        full_text = "".join(self._buffer)
        await self.redis.publish(
            "jarvis:stream:tokens",
            json.dumps({
                "userId": self.user_id,
                "conversationId": self.conversation_id,
                "type": "STREAM_END",
                "full_text": full_text
            })
        )

class AIRouter:
    """
    Multi-provider AI router with automatic fallback, load balancing,
    and memory-augmented context injection.
    """

    def __init__(
        self,
        memory_client: MemoryServiceClient,
        tool_registry: ToolRegistry,
        redis_client,
    ):
        self.memory = memory_client
        self.tools = tool_registry
        self.redis = redis_client
        self._providers = self._init_providers()
        self._fallback_chain = [
            ModelProvider.CLAUDE,
            ModelProvider.OPENAI,
            ModelProvider.OLLAMA,
        ]

    def _init_providers(self) -> dict:
        return {
            ModelProvider.CLAUDE: ChatAnthropic(
                model="claude-sonnet-4-20250514",
                anthropic_api_key=settings.ANTHROPIC_API_KEY,
                streaming=True,
                max_tokens=4096,
            ),
            ModelProvider.OPENAI: ChatOpenAI(
                model="gpt-4o-2025",
                api_key=settings.OPENAI_API_KEY,
                streaming=True,
                temperature=0.7,
            ),
            ModelProvider.GEMINI: ChatGoogleGenerativeAI(
                model="gemini-ultra-2",
                google_api_key=settings.GEMINI_API_KEY,
                streaming=True,
            ),
            ModelProvider.OLLAMA: Ollama(
                model="llama3.3:70b",
                base_url=settings.OLLAMA_BASE_URL,
            ),
        }

    async def route(
        self, request: InferenceRequest
    ) -> AsyncIterator[str]:
        with tracer.start_as_current_span("ai_router.route") as span:
            span.set_attribute("model", request.model)
            span.set_attribute("provider", request.provider.value)

            # 1. Memory augmentation
            context_messages = await self._build_context(request)

            # 2. Tool binding
            llm = self._providers[request.provider]
            if request.tools:
                tools = [self.tools.get(t) for t in request.tools]
                llm = llm.bind_tools(tools)

            # 3. Streaming handler
            handler = StreamingTokenHandler(
                self.redis, request.user_id, request.conversation_id
            )

            # 4. Invoke with automatic fallback
            for attempt, provider in enumerate(self._fallback_chain):
                try:
                    async for chunk in self._providers[provider].astream(
                        context_messages,
                        config={"callbacks": [handler]}
                    ):
                        if hasattr(chunk, 'content') and chunk.content:
                            yield chunk.content
                    return
                except Exception as exc:
                    if attempt == len(self._fallback_chain) - 1:
                        raise
                    span.add_event(f"fallback_{attempt}", {"reason": str(exc)})
                    continue

    async def _build_context(
        self, request: InferenceRequest
    ) -> list[BaseMessage]:
        messages: list[BaseMessage] = [
            SystemMessage(content=JARVIS_SYSTEM_PROMPT)
        ]

        if request.use_memory:
            # Semantic recall from vector store
            user_query = request.messages[-1].get("content", "")
            memories = await self.memory.search(
                user_id=request.user_id,
                query=user_query,
                top_k=8,
                score_threshold=0.75,
            )
            if memories:
                memory_block = "\n".join(
                    f"[MEMORY {i+1}]: {m.content}"
                    for i, m in enumerate(memories)
                )
                messages.append(SystemMessage(
                    content=f"Relevant memory context:\n{memory_block}"
                ))

        # Convert conversation history
        for msg in request.messages:
            if msg["role"] == "user":
                messages.append(HumanMessage(content=msg["content"]))
            elif msg["role"] == "assistant":
                messages.append(AIMessage(content=msg["content"]))

        return messages

JARVIS_SYSTEM_PROMPT = """You are JARVIS, an advanced AI operating system assistant.
You are precise, highly capable, and speak with calm authority.
You have access to tools for browser automation, code execution, file system access, and system monitoring.
Always be direct, technical, and helpful. Think step by step for complex requests.
Format code with proper syntax highlighting. Use markdown for structured output."""
```

### 4.3 Memory Service (`apps/memory-service/`)

```python
# apps/memory-service/src/memory/vector_store.py
from __future__ import annotations
import hashlib
from typing import Optional
from datetime import datetime
from dataclasses import dataclass

from qdrant_client import AsyncQdrantClient
from qdrant_client.models import (
    Distance, VectorParams, PointStruct, Filter,
    FieldCondition, MatchValue, SearchRequest
)
from sentence_transformers import SentenceTransformer
import numpy as np

@dataclass
class MemoryEntry:
    id: str
    user_id: str
    content: str
    memory_type: str  # "episodic" | "semantic" | "working"
    score: float = 0.0
    metadata: dict = None
    created_at: datetime = None

class VectorMemoryStore:
    """
    Hierarchical memory system:
    - Episodic: timestamped conversation history
    - Semantic: distilled facts and user preferences
    - Working: short-term context window buffer (Redis)
    """

    COLLECTION_NAME = "jarvis_memory"
    EMBEDDING_DIM = 1536  # text-embedding-3-large

    def __init__(self, qdrant_url: str, redis_client, openai_client):
        self.qdrant = AsyncQdrantClient(url=qdrant_url)
        self.redis = redis_client
        self.openai = openai_client
        # Local model for fast sync embedding fallback
        self._local_encoder = SentenceTransformer('all-MiniLM-L6-v2')

    async def initialize(self):
        collections = await self.qdrant.get_collections()
        existing = {c.name for c in collections.collections}
        if self.COLLECTION_NAME not in existing:
            await self.qdrant.create_collection(
                collection_name=self.COLLECTION_NAME,
                vectors_config=VectorParams(
                    size=self.EMBEDDING_DIM,
                    distance=Distance.COSINE,
                    on_disk=True  # Persist to disk for durability
                ),
                hnsw_config={"m": 16, "ef_construct": 100},
                quantization_config={"scalar": {"type": "int8"}}  # 4x compression
            )
            # Payload indexes for efficient filtering
            await self.qdrant.create_payload_index(
                collection_name=self.COLLECTION_NAME,
                field_name="user_id",
                field_schema="keyword"
            )
            await self.qdrant.create_payload_index(
                collection_name=self.COLLECTION_NAME,
                field_name="memory_type",
                field_schema="keyword"
            )

    async def store(
        self,
        user_id: str,
        content: str,
        memory_type: str = "episodic",
        metadata: dict | None = None,
    ) -> str:
        # Deduplicate: hash-based
        content_hash = hashlib.sha256(
            f"{user_id}:{content}".encode()
        ).hexdigest()[:16]
        point_id = int(content_hash, 16) % (2**63)  # Qdrant uint64

        vector = await self._embed(content)
        payload = {
            "user_id": user_id,
            "content": content,
            "memory_type": memory_type,
            "created_at": datetime.utcnow().isoformat(),
            **(metadata or {})
        }

        await self.qdrant.upsert(
            collection_name=self.COLLECTION_NAME,
            points=[PointStruct(id=point_id, vector=vector, payload=payload)],
            wait=False  # Async indexing for low write latency
        )

        # Also cache in Redis working memory (TTL: 2 hours)
        if memory_type == "working":
            await self.redis.setex(
                f"wm:{user_id}:{content_hash}",
                7200,
                json.dumps(payload)
            )

        return str(point_id)

    async def search(
        self,
        user_id: str,
        query: str,
        top_k: int = 8,
        score_threshold: float = 0.7,
        memory_types: list[str] | None = None,
    ) -> list[MemoryEntry]:
        query_vector = await self._embed(query)

        filter_conditions = [
            FieldCondition(key="user_id", match=MatchValue(value=user_id))
        ]
        if memory_types:
            filter_conditions.append(
                FieldCondition(key="memory_type", match=MatchValue(value=memory_types[0]))
            )

        results = await self.qdrant.search(
            collection_name=self.COLLECTION_NAME,
            query_vector=query_vector,
            query_filter=Filter(must=filter_conditions),
            limit=top_k,
            score_threshold=score_threshold,
            with_payload=True,
        )

        return [
            MemoryEntry(
                id=str(r.id),
                user_id=r.payload["user_id"],
                content=r.payload["content"],
                memory_type=r.payload["memory_type"],
                score=r.score,
                metadata={k: v for k, v in r.payload.items()
                          if k not in ("user_id", "content", "memory_type")},
                created_at=datetime.fromisoformat(r.payload["created_at"])
            )
            for r in results
        ]

    async def _embed(self, text: str) -> list[float]:
        """Embed with OpenAI text-embedding-3-large, fallback to local."""
        try:
            response = await self.openai.embeddings.create(
                input=text,
                model="text-embedding-3-large",
                dimensions=self.EMBEDDING_DIM
            )
            return response.data[0].embedding
        except Exception:
            # Fallback: local SentenceTransformer + zero-pad to target dim
            local_vec = self._local_encoder.encode(text).tolist()
            padded = local_vec + [0.0] * (self.EMBEDDING_DIM - len(local_vec))
            return padded[:self.EMBEDDING_DIM]
```

---

## 5. Phase 3: Frontend Shell

### 5.1 Project Structure (`apps/web/`)

```
apps/web/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── layout.tsx                # Root layout with providers
│   │   ├── page.tsx                  # Boot screen → main redirect
│   │   ├── (dashboard)/
│   │   │   ├── layout.tsx            # Dashboard shell
│   │   │   ├── page.tsx              # Main JARVIS interface
│   │   │   ├── agents/page.tsx
│   │   │   ├── memory/page.tsx
│   │   │   └── settings/page.tsx
│   │   └── api/
│   │       └── auth/[...nextauth]/   # NextAuth.js handlers
│   │
│   ├── components/
│   │   ├── core/
│   │   │   ├── AIOrb/                # Three.js holographic AI sphere
│   │   │   ├── HUDFrame/             # Cinematic viewport frame
│   │   │   ├── ParticleField/        # WebGL particle system
│   │   │   └── ScanLines/            # CRT scanline overlay
│   │   │
│   │   ├── panels/
│   │   │   ├── ChatPanel/            # Streaming conversation UI
│   │   │   ├── TelemetryPanel/       # Real-time system metrics
│   │   │   ├── AgentPanel/           # Agent task management
│   │   │   ├── MemoryPanel/          # Memory browser
│   │   │   └── CommandPanel/         # Left navigation
│   │   │
│   │   ├── dock/
│   │   │   └── CommandDock/          # Bottom application dock
│   │   │
│   │   └── shared/
│   │       ├── GlassCard/            # Glassmorphic container
│   │       ├── HoloButton/           # Futuristic button variant
│   │       ├── MetricBar/            # Animated telemetry bar
│   │       ├── StreamText/           # Token-by-token text renderer
│   │       └── WaveformViz/          # Audio waveform visualizer
│   │
│   ├── hooks/
│   │   ├── useJarvisWS.ts            # WebSocket connection + message routing
│   │   ├── useAIStream.ts            # Streaming response accumulator
│   │   ├── useTelemetry.ts           # Real-time system metrics
│   │   ├── useVoice.ts               # Microphone + VAD + wake word
│   │   └── useMemory.ts              # Memory search + recall
│   │
│   ├── stores/
│   │   ├── chat.store.ts             # Conversation state
│   │   ├── agents.store.ts           # Agent task state
│   │   ├── system.store.ts           # System telemetry state
│   │   └── ui.store.ts               # Panel layout, dock state
│   │
│   ├── lib/
│   │   ├── ws-client.ts              # WebSocket singleton
│   │   ├── api-client.ts             # HTTP client with retries
│   │   └── animations.ts             # GSAP timeline definitions
│   │
│   └── styles/
│       ├── globals.css               # CSS custom properties, base styles
│       └── animations.css            # Keyframe library
│
├── tailwind.config.ts
├── next.config.ts
└── tsconfig.json
```

### 5.2 AI Orb Component (Three.js + R3F)

```tsx
// apps/web/src/components/core/AIOrb/AIOrb.tsx
'use client';

import { useRef, useMemo, useEffect } from 'react';
import { Canvas, useFrame, useThree } from '@react-three/fiber';
import { EffectComposer, Bloom, ChromaticAberration } from '@react-three/postprocessing';
import * as THREE from 'three';
import { useSystemStore } from '@/stores/system.store';

// Vertex shader for holographic ripple effect
const vertexShader = `
  uniform float uTime;
  uniform float uPulse;
  varying vec3 vNormal;
  varying vec3 vPosition;
  varying float vNoise;

  float noise(vec3 p) {
    return fract(sin(dot(p, vec3(127.1, 311.7, 74.7))) * 43758.5453);
  }

  void main() {
    vNormal = normal;
    vPosition = position;

    vec3 pos = position;
    float n = noise(pos * 2.0 + uTime * 0.3);
    vNoise = n;

    // Breathing displacement
    float pulse = sin(uTime * 2.0 + pos.y * 4.0) * 0.015 * uPulse;
    pos += normal * pulse;
    pos += normal * n * 0.02;

    gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
  }
`;

const fragmentShader = `
  uniform float uTime;
  uniform vec3 uColor;
  uniform float uIntensity;
  varying vec3 vNormal;
  varying vec3 vPosition;
  varying float vNoise;

  void main() {
    vec3 viewDir = normalize(cameraPosition - vPosition);
    float fresnel = pow(1.0 - dot(vNormal, viewDir), 3.0);

    // Holographic color shift
    vec3 baseColor = uColor;
    vec3 shiftColor = mix(
      vec3(0.0, 0.4, 1.0),
      vec3(0.0, 1.0, 0.9),
      sin(uTime * 0.5 + vPosition.y * 3.0) * 0.5 + 0.5
    );

    vec3 finalColor = mix(baseColor, shiftColor, fresnel * 0.6);
    finalColor += vec3(vNoise * 0.1);
    float alpha = fresnel * 0.85 + 0.15;

    gl_FragColor = vec4(finalColor * uIntensity, alpha);
  }
`;

function OrbCore({ state }: { state: 'idle' | 'thinking' | 'speaking' }) {
  const meshRef = useRef<THREE.Mesh>(null);
  const materialRef = useRef<THREE.ShaderMaterial>(null);

  const uniforms = useMemo(() => ({
    uTime: { value: 0 },
    uPulse: { value: 1.0 },
    uColor: { value: new THREE.Color('#00d4ff') },
    uIntensity: { value: 1.2 },
  }), []);

  useFrame(({ clock }) => {
    if (!materialRef.current || !meshRef.current) return;
    const t = clock.getElapsedTime();

    uniforms.uTime.value = t;

    const targetPulse = state === 'thinking' ? 2.5 : state === 'speaking' ? 1.8 : 1.0;
    const targetIntensity = state === 'thinking' ? 1.8 : state === 'speaking' ? 1.5 : 1.2;

    uniforms.uPulse.value += (targetPulse - uniforms.uPulse.value) * 0.05;
    uniforms.uIntensity.value += (targetIntensity - uniforms.uIntensity.value) * 0.05;

    meshRef.current.rotation.y = t * 0.15;
    meshRef.current.rotation.x = Math.sin(t * 0.1) * 0.1;
  });

  return (
    <mesh ref={meshRef}>
      <icosahedronGeometry args={[1.2, 4]} />
      <shaderMaterial
        ref={materialRef}
        vertexShader={vertexShader}
        fragmentShader={fragmentShader}
        uniforms={uniforms}
        transparent
        side={THREE.DoubleSide}
        depthWrite={false}
        blending={THREE.AdditiveBlending}
      />
    </mesh>
  );
}

function EnergyRings() {
  const groupRef = useRef<THREE.Group>(null);

  useFrame(({ clock }) => {
    if (!groupRef.current) return;
    groupRef.current.rotation.z = clock.getElapsedTime() * 0.3;
    groupRef.current.rotation.x = Math.sin(clock.getElapsedTime() * 0.2) * 0.15;
  });

  return (
    <group ref={groupRef}>
      {[1.8, 2.2, 2.6].map((r, i) => (
        <mesh key={i} rotation={[Math.PI / 2 + i * 0.3, 0, i * 1.0]}>
          <torusGeometry args={[r, 0.005, 8, 128]} />
          <meshBasicMaterial
            color="#00d4ff"
            transparent
            opacity={0.15 - i * 0.04}
          />
        </mesh>
      ))}
    </group>
  );
}

export function AIOrb() {
  const { orbState } = useSystemStore();

  return (
    <div style={{ width: 240, height: 240 }}>
      <Canvas
        camera={{ position: [0, 0, 4], fov: 50 }}
        gl={{ antialias: true, alpha: true, powerPreference: 'high-performance' }}
        dpr={[1, 2]}
      >
        <ambientLight intensity={0.1} />
        <pointLight position={[0, 0, 3]} intensity={2} color="#00d4ff" />
        <OrbCore state={orbState} />
        <EnergyRings />
        <EffectComposer>
          <Bloom
            intensity={1.5}
            luminanceThreshold={0.1}
            luminanceSmoothing={0.9}
            radius={0.8}
          />
          <ChromaticAberration offset={[0.0008, 0.0008]} />
        </EffectComposer>
      </Canvas>
    </div>
  );
}
```

### 5.3 Zustand State Architecture

```typescript
// apps/web/src/stores/chat.store.ts
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';
import { subscribeWithSelector } from 'zustand/middleware';

export type MessageRole = 'user' | 'assistant' | 'system';
export type MessageStatus = 'streaming' | 'complete' | 'error';

export interface Message {
  id: string;
  conversationId: string;
  role: MessageRole;
  content: string;
  status: MessageStatus;
  model?: string;
  tokens?: { prompt: number; completion: number };
  createdAt: Date;
}

export interface Conversation {
  id: string;
  title: string;
  messages: Message[];
  model: string;
  createdAt: Date;
  updatedAt: Date;
}

interface ChatState {
  conversations: Map<string, Conversation>;
  activeConversationId: string | null;
  streamingMessageId: string | null;

  // Actions
  createConversation: () => string;
  setActive: (id: string) => void;
  addMessage: (conversationId: string, message: Omit<Message, 'id' | 'createdAt'>) => string;
  appendToken: (messageId: string, token: string) => void;
  finalizeMessage: (messageId: string, tokens?: Message['tokens']) => void;
  setStreamingMessage: (id: string | null) => void;
}

export const useChatStore = create<ChatState>()(
  subscribeWithSelector(
    immer((set, get) => ({
      conversations: new Map(),
      activeConversationId: null,
      streamingMessageId: null,

      createConversation: () => {
        const id = crypto.randomUUID();
        set(state => {
          state.conversations.set(id, {
            id,
            title: 'New Conversation',
            messages: [],
            model: 'claude-sonnet-4-20250514',
            createdAt: new Date(),
            updatedAt: new Date(),
          });
          state.activeConversationId = id;
        });
        return id;
      },

      setActive: (id) => set(state => { state.activeConversationId = id; }),

      addMessage: (conversationId, partial) => {
        const id = crypto.randomUUID();
        set(state => {
          const conv = state.conversations.get(conversationId);
          if (!conv) return;
          conv.messages.push({ id, createdAt: new Date(), ...partial });
          conv.updatedAt = new Date();
        });
        return id;
      },

      appendToken: (messageId, token) => {
        set(state => {
          const conv = state.conversations.get(state.activeConversationId!);
          if (!conv) return;
          const msg = conv.messages.find(m => m.id === messageId);
          if (msg) msg.content += token;
        });
      },

      finalizeMessage: (messageId, tokens) => {
        set(state => {
          const conv = state.conversations.get(state.activeConversationId!);
          if (!conv) return;
          const msg = conv.messages.find(m => m.id === messageId);
          if (msg) {
            msg.status = 'complete';
            if (tokens) msg.tokens = tokens;
          }
          state.streamingMessageId = null;
        });
      },

      setStreamingMessage: (id) => set(state => { state.streamingMessageId = id; }),
    }))
  )
);
```

---

## 6. Phase 4: Voice Pipeline

### 6.1 Voice Service Architecture

```python
# apps/voice-service/src/pipeline/voice_pipeline.py
"""
Full-duplex voice pipeline:
1. Browser MediaStream → WebSocket → VAD → Whisper (STT)
2. Wake word detection ("JARVIS")
3. Transcript → AI Orchestrator
4. AI response → ElevenLabs/Coqui (TTS) → WebSocket → Browser AudioContext
"""

import asyncio
import numpy as np
from collections import deque
from faster_whisper import WhisperModel
from pyannote.audio import Model as PyannoteModel
from elevenlabs import AsyncElevenLabs

class VoiceActivityDetector:
    """Silero VAD for real-time speech endpoint detection."""

    CHUNK_SIZE_MS = 32
    SAMPLE_RATE = 16_000
    SPEECH_PAD_MS = 300

    def __init__(self):
        import torch
        self.model, self.utils = torch.hub.load(
            'snakers4/silero-vad',
            'silero_vad',
            force_reload=False
        )
        self.get_speech_timestamps = self.utils[0]
        self._buffer = deque(maxlen=int(0.5 * self.SAMPLE_RATE))  # 500ms buffer
        self._speaking = False
        self._silence_frames = 0

    def process_chunk(self, audio_bytes: bytes) -> tuple[bool, bool]:
        """
        Returns (is_speaking, speech_ended).
        speech_ended = True when a complete utterance is detected.
        """
        import torch
        chunk = np.frombuffer(audio_bytes, dtype=np.int16).astype(np.float32) / 32768.0
        self._buffer.extend(chunk)

        if len(self._buffer) < int(0.032 * self.SAMPLE_RATE):
            return False, False

        buffer_tensor = torch.tensor(list(self._buffer))
        speech_prob = self.model(buffer_tensor, self.SAMPLE_RATE).item()

        was_speaking = self._speaking
        self._speaking = speech_prob > 0.5

        if not self._speaking and was_speaking:
            self._silence_frames += 1
            if self._silence_frames > 8:  # ~256ms silence = utterance end
                self._silence_frames = 0
                return False, True
        else:
            self._silence_frames = 0

        return self._speaking, False


class WakeWordDetector:
    """Lightweight keyword spotting for "JARVIS" wake word."""

    WAKE_PHRASES = {"jarvis", "hey jarvis", "ok jarvis"}

    async def check(self, transcript: str) -> bool:
        normalized = transcript.lower().strip()
        return any(phrase in normalized for phrase in self.WAKE_PHRASES)


class VoicePipeline:
    def __init__(self, redis_client, ai_orchestrator_client):
        self.redis = redis_client
        self.ai = ai_orchestrator_client
        self.vad = VoiceActivityDetector()
        self.wake_word = WakeWordDetector()
        self.stt = WhisperModel(
            "large-v3",
            device="cuda",
            compute_type="float16"
        )
        self.tts = AsyncElevenLabs(api_key=settings.ELEVENLABS_API_KEY)
        self._audio_buffer: list[bytes] = []
        self._active = False

    async def process_audio_stream(
        self,
        audio_generator,
        user_id: str,
        conversation_id: str,
        websocket
    ):
        """Main processing loop for a voice session."""
        async for audio_chunk in audio_generator:
            is_speaking, speech_ended = self.vad.process_chunk(audio_chunk)

            if is_speaking:
                self._audio_buffer.append(audio_chunk)

                # Publish VAD state to client for visual waveform
                await self.redis.publish(
                    "jarvis:stream:tokens",
                    json.dumps({
                        "userId": user_id,
                        "type": "VAD_STATE",
                        "speaking": True
                    })
                )

            if speech_ended and self._audio_buffer:
                audio_data = b"".join(self._audio_buffer)
                self._audio_buffer.clear()

                # Transcribe
                transcript = await self._transcribe(audio_data)
                if not transcript:
                    continue

                # Publish transcript
                await websocket.send_json({
                    "type": "TRANSCRIPT",
                    "text": transcript,
                    "conversationId": conversation_id
                })

                # Wake word required if not already active
                if not self._active:
                    if await self.wake_word.check(transcript):
                        self._active = True
                        await self._speak("JARVIS online. How may I assist?", websocket)
                    continue

                # Route to AI
                async for response_chunk in self.ai.stream_response(
                    user_id=user_id,
                    conversation_id=conversation_id,
                    message=transcript
                ):
                    pass  # Tokens already streamed via Redis pub/sub

                # Synthesize speech response
                full_response = await self.ai.get_last_response(conversation_id)
                if full_response:
                    await self._speak(full_response, websocket)

    async def _transcribe(self, audio_data: bytes) -> str:
        import io
        audio_array = np.frombuffer(audio_data, dtype=np.int16).astype(np.float32) / 32768.0
        segments, _ = self.stt.transcribe(
            audio_array,
            language="en",
            beam_size=5,
            vad_filter=True,
        )
        return " ".join(s.text.strip() for s in segments)

    async def _speak(self, text: str, websocket):
        """Stream TTS audio back to client."""
        audio_stream = await self.tts.text_to_speech.convert(
            text=text,
            voice_id=settings.ELEVENLABS_VOICE_ID,  # JARVIS-Neural-V2
            model_id="eleven_turbo_v2_5",
            stream=True,
            optimize_streaming_latency=4,
        )
        async for chunk in audio_stream:
            await websocket.send_bytes(chunk)
```

---

## 7. Phase 5: Agent Framework

### 7.1 Autonomous Agent System

```python
# apps/agent-service/src/agents/planner.py
"""
ReAct-style agent with:
- Goal decomposition into atomic tasks
- Tool selection and execution
- Self-reflection and error recovery
- Multi-agent communication via Redis
"""

from enum import Enum
from dataclasses import dataclass, field
from typing import Any, Callable, Awaitable

class TaskStatus(str, Enum):
    PENDING = "pending"
    RUNNING = "running"
    BLOCKED = "blocked"
    COMPLETE = "complete"
    FAILED = "failed"

@dataclass
class AgentTask:
    id: str
    description: str
    tool: str
    parameters: dict
    dependencies: list[str] = field(default_factory=list)
    status: TaskStatus = TaskStatus.PENDING
    result: Any = None
    error: str | None = None
    attempts: int = 0
    max_attempts: int = 3

@dataclass
class AgentPlan:
    goal: str
    tasks: list[AgentTask]
    reflection: str = ""
    completed: bool = False

class AutonomousAgent:
    """
    General-purpose agent that decomposes goals, executes tools,
    reflects on results, and retries on failure.
    """

    MAX_ITERATIONS = 20

    def __init__(
        self,
        agent_id: str,
        tools: dict[str, Callable],
        ai_client,
        redis_client,
        user_id: str,
    ):
        self.id = agent_id
        self.tools = tools
        self.ai = ai_client
        self.redis = redis_client
        self.user_id = user_id

    async def execute_goal(self, goal: str) -> str:
        """Main agent loop: plan → execute → reflect → complete."""
        await self._publish_status("PLANNING", {"goal": goal})

        plan = await self._plan(goal)
        iteration = 0

        while not plan.completed and iteration < self.MAX_ITERATIONS:
            iteration += 1
            pending = [t for t in plan.tasks if t.status == TaskStatus.PENDING]

            if not pending:
                break

            # Execute tasks with resolved dependencies
            executable = [
                t for t in pending
                if all(
                    any(dep_t.id == dep and dep_t.status == TaskStatus.COMPLETE
                        for dep_t in plan.tasks)
                    for dep in t.dependencies
                )
            ]

            if not executable:
                # Deadlock: re-plan
                plan = await self._replan(goal, plan)
                continue

            # Execute in parallel where possible
            results = await asyncio.gather(
                *[self._execute_task(task) for task in executable],
                return_exceptions=True
            )

            for task, result in zip(executable, results):
                if isinstance(result, Exception):
                    task.status = TaskStatus.FAILED
                    task.error = str(result)
                    task.attempts += 1
                    if task.attempts < task.max_attempts:
                        task.status = TaskStatus.PENDING  # Retry
                else:
                    task.status = TaskStatus.COMPLETE
                    task.result = result

                await self._publish_status("TASK_UPDATE", {
                    "taskId": task.id,
                    "status": task.status.value,
                    "description": task.description
                })

            # Reflect: are we done?
            plan.completed = all(
                t.status == TaskStatus.COMPLETE for t in plan.tasks
            )

        return await self._synthesize_result(goal, plan)

    async def _plan(self, goal: str) -> AgentPlan:
        """Ask LLM to decompose goal into tool-executable tasks."""
        response = await self.ai.complete(
            system=PLANNER_SYSTEM_PROMPT,
            user=f"Goal: {goal}\nAvailable tools: {list(self.tools.keys())}",
            response_format={"type": "json_object"}
        )
        plan_data = json.loads(response)
        tasks = [
            AgentTask(
                id=t["id"],
                description=t["description"],
                tool=t["tool"],
                parameters=t["parameters"],
                dependencies=t.get("dependencies", [])
            )
            for t in plan_data["tasks"]
        ]
        return AgentPlan(goal=goal, tasks=tasks)

    async def _execute_task(self, task: AgentTask) -> Any:
        task.status = TaskStatus.RUNNING
        if task.tool not in self.tools:
            raise ValueError(f"Unknown tool: {task.tool}")
        return await self.tools[task.tool](**task.parameters)

    async def _publish_status(self, event_type: str, data: dict):
        await self.redis.publish(
            "jarvis:agent:updates",
            json.dumps({
                "userId": self.user_id,
                "agentId": self.id,
                "type": event_type,
                **data
            })
        )

PLANNER_SYSTEM_PROMPT = """You are a task planning system. Break down the given goal into
concrete, executable steps using the available tools. Return JSON:
{
  "tasks": [
    {
      "id": "t1",
      "description": "Brief description",
      "tool": "tool_name",
      "parameters": {"param": "value"},
      "dependencies": []
    }
  ]
}
Only use tools from the provided list. Minimize task count."""
```

---

## 8. Phase 6: Production Deployment

### 8.1 Docker Compose (Development)

```yaml
# docker-compose.yml
version: '3.9'

services:
  web:
    build: { context: apps/web, dockerfile: ../../infra/docker/Dockerfile.web }
    ports: ["3000:3000"]
    environment:
      - NEXT_PUBLIC_WS_URL=ws://localhost:4000/ws
      - NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
    volumes: ["./apps/web:/app", "/app/node_modules", "/app/.next"]
    depends_on: [gateway]

  gateway:
    build: { context: apps/gateway, dockerfile: ../../infra/docker/Dockerfile.node }
    ports: ["4000:4000"]
    env_file: .env
    depends_on: [redis, postgres]

  ai-orchestrator:
    build: { context: apps/ai-orchestrator, dockerfile: ../../infra/docker/Dockerfile.python }
    ports: ["8001:8001"]
    env_file: .env
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    depends_on: [redis, qdrant]

  voice-service:
    build: { context: apps/voice-service, dockerfile: ../../infra/docker/Dockerfile.python }
    ports: ["8002:8002"]
    env_file: .env
    deploy:
      resources:
        reservations:
          devices: [{ driver: nvidia, count: 1, capabilities: [gpu] }]

  agent-service:
    build: { context: apps/agent-service, dockerfile: ../../infra/docker/Dockerfile.python }
    ports: ["8003:8003"]
    env_file: .env
    depends_on: [redis, ai-orchestrator]

  memory-service:
    build: { context: apps/memory-service, dockerfile: ../../infra/docker/Dockerfile.python }
    ports: ["8004:8004"]
    env_file: .env
    depends_on: [qdrant, redis]

  redis:
    image: redis:7.2-alpine
    ports: ["6379:6379"]
    command: redis-server --appendonly yes --maxmemory 2gb --maxmemory-policy allkeys-lru
    volumes: [redis_data:/data]

  postgres:
    image: pgvector/pgvector:pg16
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: jarvis
      POSTGRES_USER: jarvis
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes: [postgres_data:/var/lib/postgresql/data]

  qdrant:
    image: qdrant/qdrant:latest
    ports: ["6333:6333", "6334:6334"]
    volumes: [qdrant_data:/qdrant/storage]
    environment:
      QDRANT__SERVICE__GRPC_PORT: 6334

  nginx:
    image: nginx:alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./infra/nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./infra/nginx/ssl:/etc/nginx/ssl:ro
    depends_on: [web, gateway]

volumes:
  redis_data:
  postgres_data:
  qdrant_data:
```

### 8.2 Kubernetes Manifests

```yaml
# infra/k8s/ai-orchestrator/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-orchestrator
  namespace: jarvis
  labels:
    app: ai-orchestrator
    version: v4.1.0
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: ai-orchestrator
  template:
    metadata:
      labels:
        app: ai-orchestrator
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8001"
        prometheus.io/path: "/metrics"
    spec:
      containers:
        - name: ai-orchestrator
          image: jarvis/ai-orchestrator:v4.1.0
          ports:
            - containerPort: 8001
          env:
            - name: REDIS_URL
              valueFrom:
                secretKeyRef:
                  name: jarvis-secrets
                  key: redis-url
            - name: ANTHROPIC_API_KEY
              valueFrom:
                secretKeyRef:
                  name: jarvis-secrets
                  key: anthropic-api-key
          resources:
            requests:
              memory: "2Gi"
              cpu: "1000m"
              nvidia.com/gpu: "1"
            limits:
              memory: "8Gi"
              cpu: "4000m"
              nvidia.com/gpu: "1"
          livenessProbe:
            httpGet:
              path: /health
              port: 8001
            initialDelaySeconds: 30
            periodSeconds: 15
          readinessProbe:
            httpGet:
              path: /ready
              port: 8001
            initialDelaySeconds: 10
            periodSeconds: 5
          volumeMounts:
            - name: model-cache
              mountPath: /root/.cache
      volumes:
        - name: model-cache
          persistentVolumeClaim:
            claimName: model-cache-pvc
      nodeSelector:
        accelerator: nvidia-a100
      tolerations:
        - key: "nvidia.com/gpu"
          operator: "Exists"
          effect: "NoSchedule"
```

### 8.3 GitHub Actions CI/CD

```yaml
# .github/workflows/deploy.yml
name: JARVIS Deploy Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_PREFIX: ${{ github.repository_owner }}/jarvis

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run lint typecheck test --parallel

  test-python:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [ai-orchestrator, voice-service, agent-service, memory-service]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.12' }
      - run: |
          pip install uv
          cd apps/${{ matrix.service }}
          uv sync
          uv run pytest --cov=src --cov-report=xml -x
      - uses: codecov/codecov-action@v4

  build-push:
    needs: [test, test-python]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    strategy:
      matrix:
        service: [web, gateway, ai-orchestrator, voice-service, agent-service, memory-service]
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          context: apps/${{ matrix.service }}
          push: true
          tags: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}-${{ matrix.service }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-push
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: azure/k8s-set-context@v3
        with:
          kubeconfig: ${{ secrets.KUBECONFIG }}
      - run: |
          for service in web gateway ai-orchestrator voice-service agent-service memory-service; do
            kubectl set image deployment/$service \
              $service=${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}-$service:${{ github.sha }} \
              -n jarvis
            kubectl rollout status deployment/$service -n jarvis --timeout=5m
          done
```

---

## 9. Database Schemas

### 9.1 Prisma Schema

```prisma
// apps/gateway/prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id           String         @id @default(cuid())
  email        String         @unique
  name         String?
  passwordHash String
  role         UserRole       @default(USER)
  preferences  Json           @default("{}")
  createdAt    DateTime       @default(now())
  updatedAt    DateTime       @updatedAt

  conversations Conversation[]
  agents        AgentSession[]
  apiKeys       ApiKey[]

  @@index([email])
}

enum UserRole {
  USER
  ADMIN
  SYSTEM
}

model Conversation {
  id        String    @id @default(cuid())
  userId    String
  title     String    @default("New Conversation")
  model     String    @default("claude-sonnet-4-20250514")
  metadata  Json      @default("{}")
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt

  user     User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  messages Message[]

  @@index([userId, updatedAt(sort: Desc)])
}

model Message {
  id             String      @id @default(cuid())
  conversationId String
  role           MessageRole
  content        String
  tokensPrompt   Int?
  tokensCompletion Int?
  model          String?
  latencyMs      Int?
  createdAt      DateTime    @default(now())

  conversation Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)

  @@index([conversationId, createdAt])
}

enum MessageRole {
  USER
  ASSISTANT
  SYSTEM
  TOOL
}

model AgentSession {
  id           String        @id @default(cuid())
  userId       String
  goal         String
  status       AgentStatus   @default(PENDING)
  plan         Json?
  result       String?
  errorLog     String?
  startedAt    DateTime      @default(now())
  completedAt  DateTime?

  user  User         @relation(fields: [userId], references: [id])
  tasks AgentTask[]

  @@index([userId, status])
}

enum AgentStatus {
  PENDING
  PLANNING
  RUNNING
  COMPLETE
  FAILED
  CANCELLED
}

model AgentTask {
  id          String      @id @default(cuid())
  sessionId   String
  tool        String
  description String
  parameters  Json
  result      Json?
  status      TaskStatus  @default(PENDING)
  attempts    Int         @default(0)
  startedAt   DateTime?
  completedAt DateTime?

  session AgentSession @relation(fields: [sessionId], references: [id], onDelete: Cascade)
}

enum TaskStatus {
  PENDING
  RUNNING
  COMPLETE
  FAILED
  BLOCKED
}

model Plugin {
  id          String       @id @default(cuid())
  name        String       @unique
  version     String
  description String
  manifest    Json
  entrypoint  String
  permissions String[]
  enabled     Boolean      @default(false)
  createdAt   DateTime     @default(now())

  @@index([enabled])
}

model ApiKey {
  id          String    @id @default(cuid())
  userId      String
  name        String
  keyHash     String    @unique
  permissions String[]
  expiresAt   DateTime?
  lastUsed    DateTime?
  createdAt   DateTime  @default(now())

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

---

## 10. API Contracts

### 10.1 REST API

```
POST   /api/v1/auth/login             → { token, user }
POST   /api/v1/auth/register          → { token, user }

GET    /api/v1/conversations          → Conversation[]
POST   /api/v1/conversations          → Conversation
GET    /api/v1/conversations/:id      → Conversation
DELETE /api/v1/conversations/:id      → 204

POST   /api/v1/chat/message           → { messageId } (streams via WS)
POST   /api/v1/chat/interrupt         → 200 (cancel current stream)

GET    /api/v1/agents                 → AgentSession[]
POST   /api/v1/agents                 → { sessionId } (async execution)
GET    /api/v1/agents/:id             → AgentSession
DELETE /api/v1/agents/:id/cancel      → 200

GET    /api/v1/memory/search?q=...    → MemoryEntry[]
DELETE /api/v1/memory/:id             → 204

GET    /api/v1/system/metrics         → SystemMetrics
GET    /api/v1/plugins                → Plugin[]
POST   /api/v1/plugins/:id/enable     → Plugin
```

### 10.2 WebSocket Message Types

```typescript
// Client → Server
type ClientMessage =
  | { type: 'CHAT_MESSAGE'; payload: { conversationId: string; content: string; model?: string } }
  | { type: 'VOICE_CHUNK'; payload: ArrayBuffer }
  | { type: 'AGENT_CANCEL'; payload: { sessionId: string } }
  | { type: 'SUBSCRIBE'; payload: { channels: string[] } }

// Server → Client
type ServerMessage =
  | { type: 'CONNECTION_ESTABLISHED'; payload: { clientId: string } }
  | { type: 'AI_TOKEN_STREAM'; payload: { token: string; messageId: string; conversationId: string } }
  | { type: 'STREAM_COMPLETE'; payload: { messageId: string; tokens: { prompt: number; completion: number } } }
  | { type: 'AGENT_STATUS_UPDATE'; payload: { sessionId: string; taskId: string; status: string } }
  | { type: 'VAD_STATE'; payload: { speaking: boolean } }
  | { type: 'TRANSCRIPT'; payload: { text: string } }
  | { type: 'SYSTEM_EVENT'; payload: { event: string; data: unknown } }
  | { type: 'ERROR'; payload: { code: string; message: string } }
```

---

## 11. Environment Variables

```bash
# .env.example

# ─── Application ─────────────────────────────────────────
NODE_ENV=development
APP_NAME=JARVIS
APP_VERSION=4.1.0

# ─── Security ────────────────────────────────────────────
JWT_SECRET=your-256-bit-secret-here
JWT_EXPIRES_IN=7d
ENCRYPTION_KEY=your-32-byte-aes-key-here

# ─── Database ────────────────────────────────────────────
DATABASE_URL=postgresql://jarvis:password@localhost:5432/jarvis
REDIS_URL=redis://localhost:6379

# ─── Vector DB ───────────────────────────────────────────
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=your-qdrant-api-key

# ─── AI Providers ────────────────────────────────────────
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-proj-...
GEMINI_API_KEY=AIzaSy...
OLLAMA_BASE_URL=http://localhost:11434

# ─── Voice ───────────────────────────────────────────────
ELEVENLABS_API_KEY=your-elevenlabs-key
ELEVENLABS_VOICE_ID=EXAVITQu4vr4xnSDxMaL
WHISPER_MODEL=large-v3
WHISPER_DEVICE=cuda

# ─── Services ────────────────────────────────────────────
AI_ORCHESTRATOR_URL=http://ai-orchestrator:8001
VOICE_SERVICE_URL=http://voice-service:8002
AGENT_SERVICE_URL=http://agent-service:8003
MEMORY_SERVICE_URL=http://memory-service:8004

# ─── Object Storage ──────────────────────────────────────
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=jarvis-files

# ─── Observability ───────────────────────────────────────
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
OTEL_SERVICE_NAME=jarvis-gateway
PROMETHEUS_PORT=9090

# ─── Frontend (Next.js) ──────────────────────────────────
NEXT_PUBLIC_WS_URL=ws://localhost:4000/ws
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
NEXT_PUBLIC_APP_NAME=JARVIS

# ─── Allowed Origins ─────────────────────────────────────
ALLOWED_ORIGINS=http://localhost:3000,https://jarvis.yourdomain.com
```

---

## Quick Start

```bash
# 1. Clone and install
git clone https://github.com/your-org/jarvis-os
cd jarvis-os
pnpm install

# 2. Configure environment
cp .env.example .env
# Edit .env with your API keys

# 3. Start infrastructure
docker compose up -d redis postgres qdrant

# 4. Run database migrations
pnpm run migrate

# 5. Start all services (dev mode)
pnpm run dev
# OR start full stack with Docker
docker compose up --build

# 6. Access JARVIS
# Web UI: http://localhost:3000
# API: http://localhost:4000/api/v1
# API docs: http://localhost:8001/docs
```

---

*JARVIS Neural AI OS — Architecture v4.1.0*
*Built for the era of embodied AI*
