# Project

## Kelivo Baseline and UX Audit

### Architecture Context & Migration Strategy
The architectural strategy relies on an In\-Place Evolution, adhering strictly to a Migration\-First policy\. Rather than building a parallel YLAgents runtime and bridging it to Kelivo, the extension wraps Kelivo’s existing capabilities in new hierarchical boundaries\. All agent execution, schedules, and orchestrations will initially remain as internal modules within the existing application architecture\.

The application's dependency injection and state tree must be shifted from a global context to a `Workspace` context\.

All downstream components \(Chats, Agents, Tools\) must resolve their data and configurations relative to the active Workspace\.

The multi\-agent orchestration engine must execute entirely within the existing application process as a middleware layer\.

The orchestrator must intercept user inputs, invoke Sub\-Agents via the existing Provider interfaces, and yield combined outputs to the existing UI streaming components\.

The storage system must be extended to support a hybrid model where agent definitions are natively represented as local Markdown/JSON files but parsed into reactive application state at runtime\.

TODO: Identify the specific UI framework, state management library, and desktop/mobile bridge used in the current Kelivo codebase to define the precise `WorkspaceContext` injection mechanism\.

#### Subsystem Deltas
The extension categorizes interface boundaries into three paths: retained, extended, and created\.

**Provider Connectors \(Retained\):** Existing API implementations for OpenAI, Anthropic, Gemini, Ollama, and local model bindings are preserved without internal modification\.

**UI Rendering \(Retained\):** Existing Markdown renderers, syntax highlighters, and message\-bubble streaming mechanics are preserved as encapsulated UI components\.

**Storage I/O Mechanics \(Retained\):** The underlying file system adapters and database connection wrappers are preserved for reading and writing payload blobs\.

**Storage Schemas \(Extended\):** Existing flat data tables and local stores must be injected with `workspaceId` associations and migrated to the multi\-file schema\.

**MCP Client \(Extended\):** The existing MCP execution flow must be modified to require an `AgentId` authorization check, enforcing per\-agent tool permissions instead of global access\.

**Backup System \(Extended\):** The backup payload generator must be updated to package `.ylworkspace` and `.agent` structured bundles, reusing existing compression logic\.

**Agent Orchestration Engine \(Created\):** A new internal controller interface that receives a task, delegates to Sub\-Agents, manages context window construction for each step, and streams aggregated outputs to the UI\.

**Bot Channel Gateway \(Created\):** A local multiplexer service running alongside the UI loop to maintain outbound polling or WebSocket connections to external platforms like Telegram and Discord\.

**Agent Factory Interface \(Created\):** A state\-management contract bridging visual UI wizard inputs to the local file\-system writes required to build a multi\-file agent entity\.

### Cross\-Boundary Data Models
The following shared models define the strict structural interfaces that bridge the local storage, orchestration middleware, and UI routing layers\.

#### System Identifiers
```typescript
export type WorkspaceId = string & { readonly __brand: unique symbol };
export type AgentId = string & { readonly __brand: unique symbol };
export type ThreadId = string & { readonly __brand: unique symbol };
export type ChannelId = string & { readonly __brand: unique symbol };
export type ProviderId = string & { readonly __brand: unique symbol };

```

#### Agent Type
```typescript
export type AgentType = 
  | "LEAD" 
  | "SUB_AGENT" 
  | "STANDALONE";

```

#### Workspace
```typescript
export interface Workspace {
  id: WorkspaceId;
  name: string;
  themeConfiguration: Record<string, unknown>;
  defaultProviders: Record<string, ProviderId>;
  agents: Record<AgentId, AgentGenome>;
  knowledgeBaseAssetIds: string[];
  mcpProfileIds: string[];
  channelIds: ChannelId[];
}

```

#### Agent Genome
```typescript
export interface AgentGenome {
  id: AgentId;
  workspaceId: WorkspaceId;
  type: AgentType;
  identity: AgentIdentity; 
  soul: string;
  role: string;
  memory: AgentMemory;
  tools: ToolPermission[];
  schedule: ScheduledTask[];
}

```

#### Agent Identity
```typescript
export interface AgentIdentity {
  name: string;
  avatarUrl?: string;
  description: string;
}

```

#### Agent Memory
```typescript
export interface AgentMemory {
  permanentFacts: string[];
  recentContextThreadIds: ThreadId[];
}

```

#### Tool Permission
```typescript
export interface ToolPermission {
  toolId: string;
  mcpProfileId: string;
  requiresManualApproval: boolean;
}

```

#### Scheduled Task
```typescript
export interface ScheduledTask {
  taskId: string;
  cronExpression: string;
  actionPrompt: string;
  enabled: boolean;
}

```

#### Normalized Task Event
```typescript
export type TaskSource = "ui_local" | "telegram" | "discord" | "slack" | "webhook";

export interface TaskAttachment {
  mimeType: string;
  uri: string;
}

export interface NormalizedTaskEvent {
  eventId: string;
  threadId: ThreadId;
  targetAgentId: AgentId;
  source: TaskSource;
  senderIdentifier: string;
  textContent: string;
  attachments: TaskAttachment[];
  receivedAt: Date;
}

```

#### Thinking Trace Chunk
```typescript
export interface ThinkingTraceChunk {
  chunkType: "thinking_trace";
  agentId: AgentId;
  status: "searching" | "reading" | "delegating" | "drafting" | "completed";
  detailMessage: string;
  durationMs?: number;
}

```

### Data Migration Mapping
The synchronous first\-launch upgrade must non\-destructively transform the existing flat data storage into the new hierarchical `Workspace` root entity\.

Existing entities must be automatically synthesized into `AgentGenomes` placed within a new default "Personal Workspace"\.

All existing chat threads must be re\-parented to this default workspace to prevent data loss\.

TODO: Retrieve the exact existing database schema or JSON struct definitions for Kelivo's Assistant, Chat, and Settings entities to finalize the programmatic migration script mapping\.

| Source Kelivo Entity | Target YLAgents Entity | Migration Rule |
|---|---|---|
| **Global Application DB** | **Personal Workspace** | Create a root `Workspace` record\. Assign all migrated resources to this `workspaceId`\. |
| **Assistant Record** | **Agent Genome** | Map base properties\. Assign default `AgentType` of `STANDALONE`\. |
| **Assistant System Prompt** | **Agent Soul & Role** | Split content via heuristics if headers exist, otherwise default entire string into `role.md` and generate empty `soul.md`\. |
| **Chat Thread** | **Task / Thread** | Inject `workspaceId` foreign key\. Maintain existing message array structure\. |
| **Global Tools Config** | **Workspace MCP Profile** | Map existing tool configurations to a default MCP profile owned by the Personal Workspace\. |
| **Assistant Tool Links** | **Agent ToolPermission** | Map existing boolean tool toggles to specific `ToolPermission` objects linked to the Agent\. |
### Workspace & Agent Layout Injection
The application layout must structurally transition from a single\-view chat application into a nested multi\-pane productivity environment\.

The application root must initialize the `ActiveWorkspace` state before rendering downstream routes\.

Legacy UI components \(e\.g\., Chat message renderer, Settings toggles\) must be wrapped to consume data via contextual props rather than querying deprecated global singletons\.

Local user files and attachments currently stored in a flat directory must be programmatically moved into workspace\-isolated subdirectories during initialization\.

TODO: Define whether the UI transition to the Workspace\-first layout and navigation map will be managed via parallel feature toggles or deployed as a single hard cutover\.

#### Navigation Routing Tree
```text
Root State Provider (Storage Sync / Auth)
 ├── Global Settings (App Settings, Storage Providers, Backup)
 └── Workspace Context Provider (Injected with Active Workspace State)
      ├── Workspace Switcher
      ├── Dashboard / Home (Activity feed)
      ├── Agent Hub
      │    ├── Grid View (All active agents)
      │    ├── Agent Dashboard (Details, Analytics, Logs)
      │    └── Agent Factory (Visual Wizard / Raw Editor)
      ├── Orchestration Studio (Visual flow designer)
      ├── Chats / Threads (Standard conversation interface)
      ├── Knowledge Base (Workspace files, URLs)
      ├── MCP / Skills Marketplace
      └── Bot Channels (Gateway settings per agent)

```

### Multi\-Agent Orchestration Interception
The new Orchestration Engine acts as a middleware loop, abstracting the multi\-agent delegation from the frontend layout and the backend providers\.

The orchestrator must accept normalized task events regardless of their source \(UI or external Bot Channel\)\.

The orchestrator must parse the Lead Agent's output, identify sub\-agent delegation requests, and manage the sub\-agent prompt lifecycles internally\.

The orchestrator must stream standard text chunks directly to the legacy renderer, ensuring compatibility with the existing Markdown parser\.

The orchestrator must inject structured `ThinkingTraceChunk` events into the stream to visualize intermediate orchestration logic without breaking the text buffer\.

TODO: Determine the exact programmatic interfaces, event signatures, and streaming contracts currently utilized by Kelivo's Provider abstraction layer and MCP client to guarantee the new Orchestration Engine can intercept them cleanly\.

#### Flow Diagram: Orchestration and Stream Augmentation
```mermaid
sequenceDiagram
    participant UI as Legacy Chat UI
    participant Gateway as Bot Channel Gateway
    participant Orch as Orchestration Engine
    participant Prov as Legacy Provider Layer
    participant Sub as Sub-Agent Thread Context

    UI->>Orch: NormalizedTaskEvent (from UI)
    Gateway->>Orch: NormalizedTaskEvent (from Telegram)
    
    Orch->>Orch: Identify Task & Load Lead Agent
    Orch->>UI: Stream ThinkingTraceChunk (status: 'delegating')
    
    Orch->>Prov: Execute Lead Agent Prompt
    Prov-->>Orch: Lead Agent determines Sub-Agent X needed
    
    Orch->>Sub: Isolate Context for Sub-Agent X
    Orch->>UI: Stream ThinkingTraceChunk (status: 'reading')
    
    Orch->>Prov: Execute Sub-Agent X Prompt
    Prov-->>Orch: Sub-Agent X Response Stream
    
    Orch->>Orch: Aggregate Sub-Agent Results into Lead Context
    Orch->>UI: Stream ThinkingTraceChunk (status: 'completed')
    
    Orch->>Prov: Execute Final Lead Agent Prompt
    Prov-->>Orch: Final Response Stream (Text/Markdown)
    Orch-->>UI: Yield Standard Text Stream Chunks

```

### System\-Level Verification Strategy
The architecture must be verified in small, independent loops focusing on integration boundaries before full end\-to\-end integration occurs\.

**Data Migration Integrity:** Execute a standalone `kelivo-migration-probe` CLI script against a legacy SQLite/JSON user database backup\.

The migration script must assert that the resulting `AgentGenome` count equals the legacy `Assistant` count with zero data loss\.

All legacy chat threads must validate as safely re\-parented to the newly generated default `WorkspaceId`\.

**Stream Interception Resiliency:** Execute a headless `stream-injector-harness` to mock the Kelivo Provider Abstraction output\.

The stream harness must pipe a mix of standard markdown text and new `ThinkingTraceChunk` JSON payloads into the legacy UI renderer\.

The legacy Markdown parser must be verified to gracefully display or safely ignore the trace chunks without throwing rendering exceptions or corrupting the chat buffer\.

**UI State Decoupling:** Mount the legacy Chat UI in an isolated component sandbox\.

The sandbox must inject a hardcoded mock `WorkspaceContext` without initializing the legacy global application state\.

The legacy Chat UI must successfully render history and accept input purely from inherited props, proving it is decoupled from global singletons\.

**Gateway Payload Normalization:** Execute a standalone transport loop fetching static JSON payloads from a local `bot-payload-fixtures` directory containing captured Telegram and Discord messages\.

The normalizer must successfully translate the raw platform structures into the strict `NormalizedTaskEvent` format\.

The test must assert that no platform\-specific identifiers or raw API shapes leak into the output payload\.

### Additional Documents
TODO: Child MDS for Agent Runtime & Orchestration \- Internal context window assembly, token mathematics, sub\-agent thread isolation, prompt string manipulation, and infinite\-loop detection\.
TODO: Child MDS for Storage & Sync Infrastructure \- Specific SQL queries for data migration, file\-watcher sync loops for Markdown persistence, schema versioning strategy, and Phase 9 cross\-device sync queues\.
TODO: Child MDS for Bot Channel Local Gateway \- Polling interval backoff logic, platform\-specific parsing nuances, connection lifecycle, rate\-limiting handling, and webhook listener boundaries\.

## YLAgents Product Specification

### Product Vision and Extension Boundaries
The product is evolving from a single\-assistant chat application \(Kelivo\) into a local\-first, multi\-agent workspace \(YLAgents\)\. Users will transition from managing isolated chat sessions to orchestrating teams of specialized AI agents that can autonomously break down tasks, utilize tools, and run schedules\. This document outlines the product requirements for extending the existing architecture while adhering to a strict migration\-first mandate\.

#### The Kelivo\-First Mandate
The transition to YLAgents must follow an in\-place evolution strategy, reusing existing capabilities over creating parallel systems\.

The product must maintain a zero\-backend execution footprint, ensuring all multi\-agent processing, schedules, and local OS file storage operations execute entirely within the local application process\.

The product must retain its strict privacy and local\-first philosophy, utilizing local storage by default and allowing users to bring their own API keys\.

#### Boundary Context
The existing Provider API abstraction layer supporting OpenAI, Anthropic, Gemini, and Ollama remains unchanged and is reused as the core LLM execution engine\.

Existing User Interface Chat components, including Markdown parsing, syntax highlighting, and stream rendering mechanics, are fully retained\.

The product extends the application boundaries by replacing the global chat view with a nested Workspace context\.

The product introduces a new internal Multi\-Agent Orchestration Engine acting as middleware to handle task delegation between agents before sending combined outputs to the legacy UI components\.

### Stakeholders and Actors
#### Product Actors
End Users require the ability to construct, manage, and interact with autonomous AI agents across their local devices and external platforms \(Telegram, Discord\) without relying on centralized cloud hosting or advanced server administration\.

Community Creators require a portable, human\-readable format to easily build, export, and share robust agent configurations with the broader user community\.

External Platform Users require seamless interaction with deployed agents via familiar messaging platforms without needing to know the agent is hosted locally on the End User's machine\.

#### Delivery Stakeholders
The Development Team requires safe, non\-destructive migration pathways to refactor global application state into workspace\-centric data models without destroying legacy data\.

The Development Team requires explicit verification loops, sandboxes, and offline test fixtures to validate that new multi\-agent orchestration logic does not break existing chat streaming or UI rendering boundaries\.

### Product Capabilities
#### Workspace and Migration Safeties
The application must automatically detect legacy Kelivo database schemas upon the first launch following the update\.

The application must silently provision a default Personal Workspace during the first launch sequence\.

The application must automatically create an immutable backup copy of the legacy database \(e\.g\., a `.bak` file\) to the local file system before executing any structural data migrations\.

The legacy global settings, chat threads, and tool connections must be non\-destructively re\-parented into the new Personal Workspace context\.

Existing legacy Assistant records must be automatically transformed into Agent Genome models initialized with the Standalone agent type\.

The application must provide a clear fallback user interface displaying a "Migration Failed" state accompanied by a button to export the raw legacy database backup if the automatic migration loop encounters a fatal error\.

The primary application layout must pivot from a chat\-centric interface to a multi\-pane workspace layout containing navigation options for the Home Dashboard, Agent Hub, Orchestration Studio, Chat, Knowledge, Skills, and Settings\.

#### Agent Genome and Factory Operations
Agents must be represented and persisted locally as portable, human\-readable `.agent` multi\-file bundles containing distinct text and JSON files for Identity, Soul, Role, Memory, Tools, and Schedules\.

The product must provide a visual guided wizard \(Agent Factory\) enabling users to construct an agent's role, define its personality, assign local memory facts, and toggle tool permissions without directly interacting with code or plain text files\.

The product must enforce strict agent classification typing, allowing an agent to be defined as a Lead \(receives direct user input and delegates\), a Sub\-Agent \(receives isolated tasks strictly from a Lead\), or a Standalone agent \(single\-purpose execution with no team context\)\.

Model Context Protocol \(MCP\) tool approvals and capability assignments must be strictly scoped to individual Agent Genomes rather than configured as global application permissions\.

TODO: Determine the maximum allowed file size or token allocation for an individual agent's permanent memory file to prevent context window overflow before delegation occurs\.

#### Multi\-Agent Execution and Chat UI
The Multi\-Agent Orchestration Engine must intercept complex user prompts submitted to a Lead Agent and securely spin up isolated context windows for designated Sub\-Agents\.

The Orchestration Engine must aggregate the individual outputs from multiple Sub\-Agents and supply them as context back to the Lead Agent to generate a final synthesized response\.

The application must stream collapsible Thinking Trace chunks to the chat interface to visualize intermediate background logic \(e\.g\., "Delegating to Writer Agent\.\.\.", "Searching the web\.\.\."\)\.

The legacy text streaming and markdown rendering pipeline must successfully ingest and display the final aggregated response text alongside the new visual Thinking Trace elements without disruption\.

#### Storage and Channel Infrastructures
The application must maintain a strict visual and architectural separation between app\-level infrastructure configuration \(Storage and Sync Providers like Google Drive or local file directories\) and agent\-level capabilities \(the MCP Tool Marketplace\)\.

Users must be able to deploy designated agents to external platforms \(Telegram, Discord\) through a dedicated Channel Gateway settings panel\.

The Bot Channel Gateway must utilize a Local Gateway execution mode by default, maintaining outbound transport connections \(long\-polling or WebSocket\) to external platforms to eliminate the need for webhook configuration or local port forwarding\.

The internal routing architecture must normalize all inbound network payloads from external messaging platforms into a strict internal task event schema before passing the message to the multi\-agent runtime\.

### Implementation Readiness and Reviewability
#### Development Try and Inspect Loops
The product must feature an Agent Playground sandbox accessible directly from the Agent Profile UI, allowing users and developers to test multi\-agent delegation, prompt splicing, and tool execution against live LLMs\.

The Agent Playground must simulate full orchestration logic and display accurate token cost calculations without writing data to the permanent Agent Memory or the Workspace chat history\.

The product must feature a Raw Editor Pane accessible via an "Advanced Mode" toggle in the Agent Factory\.

The Raw Editor Pane must display the underlying `.agent` Markdown and JSON files in a split\-view, updating the plain text synchronously in real\-time as the user alters visual wizard inputs\.

#### Automated Verification and UI Sandboxes
The delivery pipeline must include a headless data migration probe tool capable of ingesting a legacy SQLite or JSON database fixture and deterministically verifying that the count of resulting Agent Genomes matches the legacy Assistant count with zero data loss\.

The development environment must provide an isolated stream injection sandbox that mounts the legacy Chat UI component decoupled from the live LLM provider\.

The stream injection sandbox must feed mixed fixtures of standard markdown text and mocked Thinking Trace JSON chunks directly into the Chat UI to verify graceful rendering and ensure backward compatibility\.

The development environment must include a local folder of captured raw Telegram and Discord JSON payloads to offline loop the Gateway transport parser, proving external normalization succeeds without active platform API keys\.

#### Production Gating Rules
The Agent Playground and the Raw Editor Pane \(via Advanced Mode\) must be fully exposed and shipped to End Users in production as core capabilities\.

The headless data migration probe must be executed implicitly during the first\-launch migration sequence but its explicit CLI tooling interface must be stripped from the production build\.

The stream injection UI sandbox and the offline Gateway transport fixtures must be strictly limited to local development and CI/CD environments, completely removed from production deployments\.

### Assumptions
The integration of external platform webhooks \("Minimal Server Mode"\) for Bot Channels is deferred to a future development phase, limiting immediate channel support strictly to the Local Gateway outbound polling mode\.

The execution of background autonomous schedules \(e\.g\., "Summarize daily news at 8 AM"\) is entirely dependent on the underlying OS allowing the application process to run in the background; if the user completely terminates the application, scheduled tasks will not execute\.

While the Agent Playground suppresses memory writes and chat history persistence, any MCP tools or external API calls invoked during a Playground trial session will execute normally against their live targets\.

## Files Plan

### apps
#### desktop
##### src
###### main\.ts
###### App\.tsx
###### router
####### Router\.tsx
###### context
####### WorkspaceProvider\.tsx
####### FallbackUI\.tsx
###### layouts
####### WorkspaceLayout\.tsx
###### views
####### DashboardView\.tsx
####### AgentHubView\.tsx
####### AgentDashboardView\.tsx
####### OrchestrationStudioView\.tsx
####### ChatThreadView\.tsx
####### KnowledgeBaseView\.tsx
####### settings
######## GlobalSettings\.tsx
######## BotChannels\.tsx
######## MCPMarketplace\.tsx
###### ipc
####### bridge\.ts
####### background\-scheduler\.ts
##### index\.html
#### ui\-sandbox
##### src
###### index\.tsx
###### MockWorkspaceContext\.tsx
###### stream\-injector\-harness\.tsx
##### vite\.config\.ts
### packages
#### core\-domain
##### src
###### identifiers\.ts
###### workspace\.ts
###### agent\.ts
###### events\.ts
###### trace\.ts
###### legacy\-schema\.ts
###### schemas
####### agent\.validator\.ts
####### event\.validator\.ts
###### scheduled\-task\.ts
#### orchestration
##### src
###### engine\.ts
###### router\.ts
###### middleware
####### delegation\-loop\.ts
####### stream\-multiplexer\.ts
####### infinite\-loop\-detector\.ts
####### sub\-agent\-runner\.ts
###### context\-assembler\.ts
###### token\-math\.ts
##### tests
###### token\-math\.test\.ts
#### storage
##### src
###### adapters
####### agent\-file\-parser\.ts
####### legacy\-sqlite\-wrapper\.ts
####### fs\-adapter\.ts
###### workspace\-manager\.ts
###### backup\-bundler\.ts
###### sync
####### file\-watcher\.ts
#### migration
##### src
###### pipeline\.ts
###### mappers
####### assistant\-mapper\.ts
####### prompt\-synthesizer\.ts
####### thread\-reparenting\.ts
###### fallback\-controller\.ts
##### tests
###### prompt\-synthesizer\.test\.ts
#### gateway
##### src
###### multiplexer\.ts
###### polling\-manager\.ts
###### parsers
####### telegram\-parser\.ts
####### discord\-parser\.ts
###### webhook\-base\.ts
###### attachment\-handler\.ts
#### providers
##### src
###### connectors
####### openai\.ts
####### anthropic\.ts
####### ollama\.ts
####### gemini\.ts
#### mcp\-client
##### src
###### client\.ts
###### permissions\.ts
###### local\-executor\.ts
###### marketplace\-api\.ts
#### ui\-shared
##### src
###### components
####### legacy\-chat
######## MarkdownRenderer\.tsx
######## MessageBubble\.tsx
####### agent\-factory
######## Wizard\.tsx
######## RawEditorPane\.tsx
######## MemoryEditor\.tsx
######## ToolSelector\.tsx
####### trace\-visualizer
######## ThinkingTraceAccordion\.tsx
####### playground
######## AgentPlayground\.tsx
####### atoms
######## AgentAvatar\.tsx
######## ThinkingSpinner\.tsx
###### markdown\-plugins
####### strip\-traces\.ts
### tools
#### migration\-probe
##### src
###### kelivo\-migration\-probe\.ts
###### verify\-reparenting\.ts
##### fixtures
###### legacy\-db\-mock\.sqlite
#### gateway\-tester
##### src
###### payload\-normalizer\-loop\.ts
##### fixtures
###### telegram\-raw\-payload\.json
###### discord\-raw\-payload\.json
### package\.json
### turbo\.json
### tsconfig\.base\.json
### vitest\.workspace\.ts
### \.eslintrc\.cjs
### README\.md

## Implementation Plan

### Milestone 1: Foundation & Data Preservation
Establish the strictly typed data contracts that bridge legacy persistence, runtime memory, and orchestration boundaries\. De\-risk the in\-place evolution by proving legacy data migration is safe, lossless, and strictly separated from application execution\.

#### Phase 1: Core Domain & System Schemas
Initialize the monorepo core domain package and establish immutable Zod\-backed data shapes to combat type\-safety erosion across architectural boundaries\.

##### Align Domain Types with Existing Kelivo Structures
Inspect existing legacy Kelivo modules to understand current data structures \(Assistant, System Prompt, Chats\)\. Compare planned Workspace and AgentGenome schemas against the existing logic to ensure identifiers and relationships can be mapped\. Document alignment findings and present to User for confirmation before scaffolding core models\.

##### Implement System Identifiers
Implement system\-wide branded types in identifiers\.ts \(WorkspaceId, AgentId, ThreadId, ChannelId, ProviderId\) to enforce strict nominal typing across the monorepo\.

##### Implement Workspace Domain Models
Define the Workspace typescript interface and related settings profiles in workspace\.ts reflecting the target multi\-agent environment\.

##### Implement Agent Genome Models
Define the AgentGenome, AgentIdentity, AgentMemory, and ToolPermission typescript interfaces in agent\.ts reflecting the specific local multi\-file bundle format\.

##### Implement Scheduled Task Models
Define the ScheduledTask typescript interface in scheduled\-task\.ts to represent background cron jobs attached to agents\.

##### Implement Event Networking Models
Implement NormalizedTaskEvent schema in events\.ts to standardize platform inputs for the routing logic\.

##### Implement Trace Chunk Networking Models
Implement ThinkingTraceChunk schema in trace\.ts for visualizing background orchestrator delegation to the frontend\.

##### Implement Legacy Schema Structs
Define typescript interfaces and legacy struct definitions in legacy\-schema\.ts mapped explicitly from the Align task findings representing raw SQLite rows\.

##### Implement Zod Agent Validator
Create rigid Zod validation schemas in agent\.validator\.ts mapping exactly to the Agent TS interfaces to securely parse local disk files\.

##### Test Zod Agent Validator
Write unit tests for agent\.validator\.ts to ensure it correctly parses valid Agent mock objects and rejects incomplete tool permissions or identity specs\.

##### Implement Zod Event Validator
Create rigid Zod validation schemas in event\.validator\.ts mapping exactly to the NormalizedTaskEvent interfaces to securely parse external network payloads\.

##### Test Zod Event Validator
Write unit tests for event\.validator\.ts asserting strict rejection of malformed JSON inputs simulating external API drift\.

##### Review Phase 1: Core Type Contracts
Present the implemented Zod schemas and TypeScript interfaces to the User\. Ask User to review them for strict adherence to the TRD Data Models and confirm zero usage of 'any' or implicit typings before progressing\.

#### Phase 2: Safe Data Migration Probe
Construct headless data translation mapping to non\-destructively transition Kelivo DB entities into the nested YLAgents environment without running the main app UI\.

##### Align Legacy Database Extraction
Inspect the actual Kelivo legacy SQLite database or raw JSON structures on disk\. Identify exact table/key names for Assistants, Chats, and System Prompts\. Present findings to User to finalize the programmatic migration mapping strategy\.

##### Provide Offline Legacy Database Mock
Ask the User to provide a snapshot copy of a real Kelivo SQLite database\. Instruct User to place it securely into the project's fixtures directory for isolated headless testing\.

##### Implement File Backup Bundler
Create a local file system backup utility in backup\-bundler\.ts to package legacy data directories into compressed or immutable \.bak files prior to any structural OS updates\.

##### Test File Backup Bundler
Write unit tests for backup\-bundler\.ts asserting it successfully zips dummy folder trees and stores them immutably\.

##### Implement Assistant Mapper
Write transformation code in assistant\-mapper\.ts to convert Legacy Assistants into newly initialized AgentGenomes with type STANDALONE\.

##### Test Assistant Mapper
Write unit tests for assistant\-mapper\.ts proving field coverage and proper fallback defaults for STANDALONE types\.

##### Implement Prompt Synthesizer Heuristics
Develop logic in prompt\-synthesizer\.ts to parse monolithic legacy system prompts and heuristically split content into specific Role and Soul text files\.

##### Test Prompt Synthesizer Reliability
Write unit tests in prompt\-synthesizer\.test\.ts simulating complex, messy legacy strings to assert the parser reliably separates instructions without dropping content\.

##### Implement Thread Reparenting Mapper
Implement logic in thread\-reparenting\.ts to inject a generated Personal WorkspaceId into existing legacy chat threads without mutating history\.

##### Test Thread Reparenting Mapper
Write unit tests for thread\-reparenting\.ts ensuring foreign keys are appended to chat trees correctly\.

##### Implement Headless Migration Pipeline
Implement the core controller in pipeline\.ts that orchestrates the execution order of backup bundler, mappers, and synthesizer during first launch upgrade\.

##### Test Headless Migration Pipeline
Write unit tests mocking the pipeline\.ts execution sequence to ensure it stops execution if backup\-bundler fails\.

##### Implement Migration Probe CLI
Assemble the CLI execution script kelivo\-migration\-probe\.ts that reads the offline mock DB and outputs statistical metrics detached from UI\.

##### Implement Reparenting CLI
Assemble the CLI script verify\-reparenting\.ts that explicitly validates thread foreign keys against the mock DB\.

##### Test Headless Migration E2E
Execute the kelivo\-migration\-probe\.ts locally against the legacy\-db\-mock\.sqlite fixture\. Validate metrics to ensure zero data drop and correct Workspace reparenting locally\.

##### Review Phase 2: Migration Determinism Check
Ask User to verify the outputs of the Migration CLI probe\. Confirm that Input Legacy Assistants Count exactly matches the Output AgentGenomes Count and that no errors occurred during prompt synthesis\. Do not proceed until data integrity is confirmed\.

### Milestone 2: Orchestration & UI Decoupling
Build the core loop that aggregates and dispatches multi\-agent logic while successfully decoupling the legacy UI renderers to handle structured trace logs safely\.

#### Phase 3: UI Sandboxing & Stream Rendering
Isolate the legacy text components into a decoupled Vite sandbox to test injecting JSON Traces without causing markdown parsing errors\.

##### Align Audit Legacy UI Components
Examine the existing MarkdownRenderer and MessageBubble React components\. Identify dependencies on global stores \(Redux, singletons\) and formulate a plan to refactor them into purely prop\-driven components\. Present findings to User\.

##### Explore AST Trace Stripping
Prototype a Remark AST traversal script\. Test if a custom remark plugin can safely ignore inline ThinkingTraceChunk JSON blobs embedded within standard raw Markdown\. Report evidence to User\.

##### Setup Sandbox Vite Config
Initialize the ui\-sandbox application and write vite\.config\.ts enforcing strict isolation from monorepo app state\.

##### Setup Sandbox Mount Point
Implement index\.tsx mount point for the ui\-sandbox decoupled application\.

##### Setup Sandbox Mock Context
Implement MockWorkspaceContext\.tsx to simulate application state purely for UI testing\.

##### Refactor MarkdownRenderer Component
Modify or wrap MarkdownRenderer\.tsx so it executes locally on inherited props representing the chat stream rather than querying deprecated global stores\.

##### Test MarkdownRenderer Component
Write unit tests for MarkdownRenderer\.tsx ensuring it cleanly accepts static text props and renders without accessing the window object or global stores\.

##### Refactor MessageBubble Component
Wrap MessageBubble\.tsx to correctly display the output of MarkdownRenderer strictly based on passed component properties\.

##### Test MessageBubble Component
Write unit tests for MessageBubble\.tsx verifying layout alignment logic using mock injected props\.

##### Implement ThinkingTraceAccordion Component
Develop specific visual collapsible component ThinkingTraceAccordion\.tsx to show intermediate agent logic string chunks cleanly\.

##### Test ThinkingTraceAccordion Component
Write rendering tests for ThinkingTraceAccordion\.tsx ensuring it expands and collapses properly on user click\.

##### Implement ThinkingSpinner Component
Develop visual primitive ThinkingSpinner\.tsx as an active agent processes indicator\.

##### Test ThinkingSpinner Component
Write a basic mounting test for ThinkingSpinner\.tsx to assert it renders without breaking\.

##### Implement Markdown Strip Traces Plugin
Build the final custom unified/remark plugin strip\-traces\.ts to parse out internal sub\-agent trace chunks from standard text buffers\.

##### Test Markdown Strip Traces Plugin
Write unit tests for strip\-traces\.ts using complex markdown fixtures to ensure bolding, lists, and code blocks aren't destroyed when traces are extracted\.

##### Implement UI Stream Harness
Develop stream\-injector\-harness\.tsx within the sandbox to simulate provider execution and multiplex standard text loops with intermittent mock trace chunks\.

##### Test Harness Rendering Output
Execute the ui\-sandbox locally\. Observe the automated stream\-injector\-harness firing payloads into the UI to ensure no crashing or text mangling occurs on complex mixed inputs\.

##### Review Phase 3: Presentation Decoupling
Direct User to run and observe the UI Sandbox\. Ask User to visually verify that Thinking Traces look correct alongside normal chat rendering, and confirm that the component relies on absolutely zero global application imports\.

#### Phase 4: Multi\-Agent Orchestration Middleware
Construct the robust multi\-agent execution loop that breaks down tasks, enforces token limits, delegates isolated context windows, and yields multiplexed strings back\.

##### Align Legacy Provider Logic Signatures
Investigate exactly how existing api\-bindings \(openai\.ts, ollama\.ts, anthropic\.ts\) are initialized and called in the old runtime\. Document signatures\. Present findings to User detailing how the orchestrator will intercept them safely\.

##### Explore Token Mathematics
Write a pure isolated test script simulating sub\-agent context merging\. Test token counting mathematics logic \(e\.g\. tiktoken equivalents\) to ensure limits can be reliably enforced\. Report logic behavior\.

##### Implement Token Mathematics Logic
Write token\-math\.ts incorporating truncation heuristics to prevent string aggregation from overflowing strict LLM context window boundaries\.

##### Test Token Mathematics Logic
Write token\-math\.test\.ts to mathematically prove that even highly verbose sub\-agent mock aggregation will be truncated safely without throwing a provider bounds error\.

##### Implement Context Assembler
Write context\-assembler\.ts logic to securely format outputs from Sub\-Agents into structured block injections meant for a Lead Agent's active prompt memory\.

##### Test Context Assembler
Write unit tests for context\-assembler\.ts asserting format boundaries correctly encapsulate raw text returns without prompt leaking\.

##### Implement Infinite Loop Detector
Develop infinite\-loop\-detector\.ts circuit breaking middleware to forcefully track and terminate multi\-agent bounces after N cycles\.

##### Test Infinite Loop Detector
Implement mock unit tests forcing an endless handoff between Agent A and Agent B\. Assert that infinite\-loop\-detector\.ts successfully throws a controlled halt exception\.

##### Implement Delegation Handlers
Develop delegation\-loop\.ts to actively parse Lead Agent tool\-calls or strict structures to identify and spin up requested team members\.

##### Test Delegation Handlers
Write unit tests for delegation\-loop\.ts simulating a lead agent JSON response and asserting the internal router routes correctly to sub\-agent paths\.

##### Implement Sub\-Agent Execution Runner
Develop sub\-agent\-runner\.ts execution container specifically designed for isolating short\-lived threads for designated Sub\-Agents without polluting workspace memory\.

##### Test Sub\-Agent Execution Runner
Write unit tests ensuring sub\-agent\-runner\.ts disposes of context correctly post\-execution\.

##### Implement Stream Multiplexer
Write stream\-multiplexer\.ts logic to actively merge the agent API text streams with generated ThinkingTraceChunk payloads seamlessly\.

##### Test Stream Multiplexer
Write unit tests confirming stream\-multiplexer\.ts correctly yields mixed chunk arrays on combined inputs without data corruption\.

##### Implement Orchestration Router
Assemble router\.ts resolving generic NormalizedTaskEvents into explicit Lead Agent triggers\.

##### Test Orchestration Router
Write unit tests mapping mock events to Lead Agent context generation\.

##### Implement Controller Engine
Assemble the high\-level orchestration engine\.ts that glues the router, token math, loop detectors, and sub\-runners into the primary external API\.

##### Test Controller Engine
Write integration tests mocking providers and asserting the engine orchestrates a full start\-to\-finish execution loop\.

##### Review Phase 4: Execution Boundary Check
Direct User to perform a code review on packages/orchestration\. Ask User to specifically check and confirm that zero React, UI, or HTTP network transport logic has leaked into the core mathematical orchestration domains before concluding Phase 4\.

### Milestone 3: Workspace Cutover & External Integration
Connect the local filesystem to application UI capabilities, provision external network gateways, and assemble the fully functional multi\-pane desktop executable\.

#### Phase 5: Storage Adapters & Agent Factory UI
Build the local\-first file manipulation logics and visually intensive agent creation interfaces that interact with the physical disk directly\.

##### Align Local OS Storage Patterns
Analyze Kelivo's existing local disk access wrappers and folder structure\. Compare against the planned Workspace isolation model\. Recommend precise folder locations to User to ensure seamless upgrade before finalizing IO adapters\.

##### Explore Debounced Watchers
Write a pure standalone script using filesystem APIs to attach a watcher to a file\. Rapidly edit the file externally and log events to ensure robust debounce behavior without OS file\-locking exceptions\.

##### Explore MCP Handshake
Write a dummy node script simulating an MCP tool interaction\. Verify that capability bindings execute properly locally before wrapping it in application scoped permissions\.

##### Implement Base FS Adapter
Implement the core fs\-adapter\.ts cleanly abstracting and wrapping native Node fs or Electron fs path reading/writing operations\.

##### Test Base FS Adapter
Write unit tests for fs\-adapter\.ts ensuring clean IO operations and robust cross\-platform path formatting\.

##### Implement Workspace Manager Adapter
Implement workspace\-manager\.ts leveraging the FS adapter to specifically provision, locate, and isolate directories matching active WorkspaceId roots\.

##### Test Workspace Manager Adapter
Write unit tests for workspace\-manager\.ts asserting it structurally isolates workspace directories reliably and returns exact path strings\.

##### Implement Legacy SQLite Wrapper
Implement legacy\-sqlite\-wrapper\.ts to retain existing DB interactions specifically for the retained components mapped in the Align phase\.

##### Test Legacy SQLite Wrapper
Write unit tests for legacy\-sqlite\-wrapper\.ts connecting to an in\-memory dummy sqlite db\.

##### Implement Agent File Parser
Create agent\-file\-parser\.ts logic to read multi\-file disk bundles \(Markdown and JSON\), validate them via Zod, and combine them into a hydrated reactive AgentGenome\.

##### Test Agent File Parser
Write tests for agent\-file\-parser\.ts demonstrating a completely unhydrated file system layout correctly parsing into the TS interface shape\.

##### Implement File Watcher
Implement file\-watcher\.ts loops \(using chokidar or fs\.watch\) enabling two\-way synchronous application updates on external system edits for \.agent configurations\.

##### Test File Watcher
Write mock tests for file\-watcher\.ts asserting debounce timers prevent infinite loop updates on fast subsequent writes\.

##### Implement MCP Local Executor
Implement local\-executor\.ts performing local system executions of verified MCP tool actions securely\.

##### Test MCP Local Executor
Write unit tests for local\-executor\.ts simulating tool execution success and failure codes\.

##### Implement MCP Client Execution
Implement client\.ts to interface with the standard MCP tooling capabilities, strictly tracking Tool calls\.

##### Test MCP Client Execution
Write unit tests for client\.ts using a mock server\.

##### Implement MCP Permissions Manager
Implement permissions\.ts enforcing MCP execution logic rules tracking which AgentId holds clearance for which respective ToolPermission execution profile\.

##### Test MCP Permissions Manager
Write unit tests for permissions\.ts asserting blocked calls throw correctly when AgentId lacks clearance\.

##### Implement Agent Factory Wizard UI
Build React GUI component Wizard\.tsx providing a visual interface for an agent's role, soul, tools, and identity data syncing\.

##### Test Agent Factory Wizard UI
Write UI unit tests ensuring Wizard\.tsx correctly dispatches state updates on form changes\.

##### Implement Agent Memory Editor UI
Build React GUI component MemoryEditor\.tsx explicitly managing permanent agent facts and context bindings\.

##### Test Agent Memory Editor UI
Write unit tests for MemoryEditor\.tsx\.

##### Implement Agent Tool Selector UI
Build React GUI component ToolSelector\.tsx for granular mapping of agent\-specific MCP tool approvals\.

##### Test Agent Tool Selector UI
Write unit tests for ToolSelector\.tsx rendering toggles correctly\.

##### Implement Agent Raw Editor Pane
Build advanced mode RawEditorPane\.tsx strictly providing a split\-view IDE layout allowing manual inline edits to the underlying markdown files and synchronous UI updates\.

##### Test Agent Raw Editor Pane
Write unit tests for RawEditorPane\.tsx verifying syntax highlighter boundaries\.

##### Implement Agent Playground UI
Build the AgentPlayground\.tsx testing component exposing live LLMs to Wizard settings but suppressing persistent chat history commits or agent permanent memory saves\.

##### Test Agent Playground UI
Write UI interaction tests for AgentPlayground\.tsx ensuring chat input dispatch events omit persistent flags\.

##### Implement Agent Avatar Component
Build UI primitive AgentAvatar\.tsx visualizing identity configuration parameters\.

##### Test Agent Avatar Component
Write mounting test for AgentAvatar\.tsx checking fallback images\.

##### Review Phase 5: Storage Sync Feedback
Ask User to instantiate the Factory UI logic locally, manually create a new \.agent markdown file on disk using a generic text editor, and confirm the application watcher automatically registers it in the UI and parses it successfully without requiring an application restart\.

#### Phase 6: External Platform Gateway
Assemble the local application multiplexer and parser handlers to link offline local execution seamlessly with external Discord and Telegram APIs\.

##### Align Local Network Gateway Patterns
Verify if existing Kelivo infrastructure has any outbound proxy or CORS constraints on network layers before instantiating WebSocket and Long\-Polling transports\. Report architecture notes to User\.

##### Explore Telegram Long Polling Limitations
Create an isolated long\-polling throwaway loop calling Telegram APIs using test tokens to document specific rate\-limit behaviors and error payload structures before attempting application integrations\.

##### Explore Discord WebSocket Resiliency
Create an isolated test script to connect via WebSocket to a Discord Bot instance, observing the keep\-alive mechanics and structure of MESSAGE\_CREATE events to inform schema mapping\.

##### Input Captured Gateway Payload Fixtures
Ask User to manually capture standard JSON response payloads from real Telegram and Discord bot environments and place them in the gateway\-tester fixtures folder for pure offline network test normalization\.

##### Implement Telegram Payload Parser
Implement telegram\-parser\.ts mapping specific polling structures strictly to the internal NormalizedTaskEvent domain, safely discarding raw IDs\.

##### Test Telegram Payload Parser
Write unit tests for telegram\-parser\.ts using the offline fixtures to assert zero Telegram\-specific structure leaks into the final output payload\.

##### Implement Discord Payload Parser
Implement discord\-parser\.ts explicitly stripping WebSocket event shapes and conforming strictly to NormalizedTaskEvent mappings\.

##### Test Discord Payload Parser
Write unit tests for discord\-parser\.ts using the offline fixtures to ensure strict Zod alignment on the parsed task event\.

##### Implement Normalizer Output Harness
Build offline execution tool payload\-normalizer\-loop\.ts that automatically feeds all JSON fixtures through both parsers simultaneously\.

##### Test Normalizer Output Harness
Run the payload\-normalizer\-loop\.ts test asserting strict adherence to the Zod boundaries offline\.

##### Implement Polling Manager Backoff
Implement polling\-manager\.ts configuring exponential network backoff limits to secure local UI processes from getting locked during 429 API rate limits\.

##### Test Polling Manager Backoff
Write unit tests for polling\-manager\.ts simulating successive HTTP 429 errors and proving backoff calculation correctly delays the next execution\.

##### Implement Attachment Handler
Implement attachment\-handler\.ts securely downloading and caching incoming user media from platform networks into the local workspace hierarchy\.

##### Test Attachment Handler
Write unit tests mocking attachment\-handler\.ts fetch routines to ensure local OS file saving logic calls the FS adapter correctly\.

##### Implement Multiplexer Engine Base
Implement multiplexer\.ts controlling the background outbound connection lifecycles across initialized gateways without stalling the main loop\.

##### Test Multiplexer Engine Base
Write unit tests for multiplexer\.ts ensuring it initializes and correctly registers event callbacks\.

##### Implement Deferred Webhook Base
Implement stub webhook\-base\.ts to log deferral rules setting up future phases for minimal server modes\.

##### Test Deferred Webhook Base
Write a dummy test for webhook\-base\.ts ensuring the deferred signature throws a NotImplemented configuration exception safely\.

##### Review Phase 6: Normalization Gate
Present the test suite outputs from the normalizer harness\. Ask User to review output logs confirming that absolutely no network payload metadata \(such as platform\-native chat\_ids\) leak into the NormalizedTaskEvent outputs, ensuring gateway transport code remains fully decoupled\.

#### Phase 7: Application Integration & Layout
Stitch the independent packages into a single deployable desktop application utilizing the Workspace centric layout design and legacy provider wiring\.

##### Align UI Layout Cutover Mechanics
Examine App\.tsx and main routing setup\. Compare plan for nested WorkspaceLayout against existing chat\-centric view\. Determine migration cutover plan \(parallel features vs hard\-cutover\) with User\.

##### Implement Workspace Context Provider
Implement WorkspaceProvider\.tsx context initialization and provider wrapping to globally replace the legacy context injection mechanisms\.

##### Test Workspace Context Provider
Write unit tests for WorkspaceProvider\.tsx asserting child components receive the active workspace context cleanly\.

##### Implement Workspace Layout UI
Develop structural WorkspaceLayout\.tsx generating a multi\-pane, nested productivity environment rather than a single\-view legacy chat screen\.

##### Test Workspace Layout UI
Write rendering tests for WorkspaceLayout\.tsx testing sidebar nesting and main view panes\.

##### Implement Application Router
Implement Router\.tsx mapping specific navigation tree paths representing new core capabilities correctly to the Workspace nested layouts\.

##### Test Application Router
Write unit tests for Router\.tsx asserting specific URL paths load correct lazy components\.

##### Implement Dashboard View
Implement DashboardView\.tsx exposing home activity feeds and general active workspace overviews\.

##### Test Dashboard View
Write unit tests for DashboardView\.tsx\.

##### Implement Agent Hub View
Implement AgentHubView\.tsx rendering the grid structure of all active agents localized to the loaded WorkspaceId context\.

##### Test Agent Hub View
Write unit tests for AgentHubView\.tsx\.

##### Implement Agent Dashboard View
Implement AgentDashboardView\.tsx displaying granular specific details, analytics, and logs for a single active agent\.

##### Test Agent Dashboard View
Write unit tests for AgentDashboardView\.tsx\.

##### Implement Orchestration Studio View
Implement OrchestrationStudioView\.tsx structuring the visual flow designer UI for reviewing multi\-agent delegation chains\.

##### Test Orchestration Studio View
Write unit tests for OrchestrationStudioView\.tsx\.

##### Implement Chat Thread View
Implement ChatThreadView\.tsx bridging the new route paths back into the retained legacy chat components, executing under the new provider layout\.

##### Test Chat Thread View
Write unit tests for ChatThreadView\.tsx verifying injection of WorkspaceId into the child chat components\.

##### Implement Knowledge Base View
Implement KnowledgeBaseView\.tsx presenting active workspace files, uploaded URLs, and asset management controls\.

##### Test Knowledge Base View
Write unit tests for KnowledgeBaseView\.tsx\.

##### Implement Background Scheduler
Implement background\-scheduler\.ts to hook OS\-reliant execution logic scanning for enabled cron expression intervals while app remains alive\.

##### Test Background Scheduler
Write unit tests for background\-scheduler\.ts ensuring intervals fire correctly based on mock cron expressions\.

##### Implement IPC Desktop Bridge
Implement bridge\.ts finalizing desktop OS IPC mappings to natively communicate filesystem paths securely back to the React UI context\.

##### Test IPC Desktop Bridge
Write unit tests mocking the desktop environment bridge ensuring message payloads pass correctly\.

##### Wire Legacy OpenAI API Connector
Modify unmodified legacy api connector openai\.ts initialization binding it directly into the new Multi\-Agent Orchestrator engine context\.

##### Test Legacy OpenAI API Connector
Write tests asserting the modified wrapper successfully binds generic stream outputs\.

##### Wire Legacy Anthropic API Connector
Modify unmodified legacy api connector anthropic\.ts initialization binding it securely to the middleware execution loop\.

##### Test Legacy Anthropic API Connector
Write tests asserting Anthropic wrappers attach cleanly\.

##### Wire Legacy Ollama API Connector
Integrate ollama\.ts local model provider cleanly back into the unified runtime\.

##### Test Legacy Ollama API Connector
Write tests asserting Ollama bindings resolve properly\.

##### Wire Legacy Gemini API Connector
Integrate gemini\.ts remote model connector to complete legacy provider reintegration into the orchestrator\.

##### Test Legacy Gemini API Connector
Write tests asserting Gemini bindings attach to the router cleanly\.

##### Implement Application Main Entry
Initialize main desktop loop main\.ts strictly ensuring the zero\-backend architecture prevents external process booting\.

##### Implement Application React Root
Implement App\.tsx root component wrapping the new router and providers\.

##### Test Desktop System Integration Execution
Run application manually in dev mode to execute E2E sequence\. Test layout navigation, initializing contexts from disk cleanly, and generating live stream outputs into the chat window to confirm full stack operation\.

##### Review Phase 7: UI Routing & Cutover
Ask User to interact with the full integrated application build\. Specifically navigate through Agent Hub and Chat screens\. Validate smooth state transitions and successful Workspace layout hierarchy functionality\.

### Milestone 4: Production Readiness
Finalize global configs, enforce first\-launch migration safety locks, and establish strict pipeline definitions separating testing logic from deployable application binaries\.

#### Phase 8: Production Readiness & Release Mechanics
Finish remaining global configs, insert first\-launch migration safety locks, and strict pipeline definitions separating sandbox testing logic from deployable application binaries\.

##### Align Production Pipeline Configurations
Review Vite and Monorepo build scripts in turbo\.json and package\.json to identify precisely how to block ui\-sandbox and tester fixtures from being compiled into distribution builds\. Discuss pipeline limits with User\.

##### Implement Global Settings Screen
Implement GlobalSettings\.tsx UI routing app configs, root storage providers, and full workspace backup toggles\.

##### Test Global Settings Screen
Write unit tests for GlobalSettings\.tsx\.

##### Implement Bot Channels Screen
Implement BotChannels\.tsx configuring Gateway routing variables per active agent specifically for Telegram/Discord endpoints\.

##### Test Bot Channels Screen
Write unit tests for BotChannels\.tsx\.

##### Implement MCP Marketplace Screen
Implement MCPMarketplace\.tsx rendering external available skills and global workspace MCP profiles securely\.

##### Test MCP Marketplace Screen
Write unit tests for MCPMarketplace\.tsx\.

##### Implement Marketplace API Integration
Implement marketplace\-api\.ts handling network interaction and fetching capability lists securely from MCP directory endpoints\.

##### Test Marketplace API Integration
Write unit tests for marketplace\-api\.ts using mocked API responses\.

##### Implement Fallback Controller
Implement fallback\-controller\.ts tying UI buttons safely to raw underlying legacy DB local filesystem backup extraction routines without crashing\.

##### Test Fallback Controller
Write unit tests asserting fallback\-controller\.ts successfully creates backup archives safely\.

##### Implement Migration Fallback UI
Develop FallbackUI\.tsx displaying specific 'Migration Failed' visual states strictly halting the application launch securely on fatal structural failure\.

##### Test Migration Fallback UI
Write rendering tests for FallbackUI\.tsx checking button bindings\.

##### Implement Production Vite Pipeline Rules
Update monorepo build environments inside package\.json, turbo\.json, and tsconfig\.base\.json isolating dev harnesses strictly to non\-distribution commands, locking off specific migration CLIs from production\.

##### Test Migration Catastrophe Failure Handling
Artificially trigger a forced fatal exception deep inside the migration pipeline mappers\. Launch application and confirm the Fallback UI cleanly halts routing layout rendering and exposes the backup export function properly\.

##### Review Phase 8: Final Production Readiness
Provide compiled production build instruction to the User\. Ask User to install the finalized package on a test system hosting raw legacy Kelivo local data files\. Request User confirm successful end\-to\-end transparent database migration and initial workspace launch UI logic\.