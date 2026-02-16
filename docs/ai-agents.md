# AI Agents & Orchestration

Pronghorn uses multi-agent AI systems across several features. Agent behaviors are defined in JSON configuration files (`public/data/*.json`) rather than being hardcoded.

## Agent Types

### 1. Canvas Design Agents (Multi-Agent Orchestration)

**Config**: `public/data/buildAgents.json`
**Edge Function**: `orchestrate-agents`

10 specialized agents collaborate on canvas architecture design using a blackboard pattern:

| Agent | Focus |
|-------|-------|
| Architect | System structure and component hierarchy |
| Developer | Implementation details and code patterns |
| DBA | Database schemas and data modeling |
| Security | Vulnerability assessment and secure patterns |
| QA | Test coverage and validation strategies |
| DevOps | Deployment and infrastructure |
| UX | User experience and interface design |
| API | API design and integration patterns |
| Performance | Optimization and scalability |
| Documentation | Technical documentation |

**How it works**:
1. User configures which agents to include and how many iterations (epochs)
2. Each epoch, agents take turns reading the current canvas state and proposing changes
3. A critic agent reviews proposed changes after each epoch
4. Canvas nodes and edges are created/modified via the canvas RPC functions
5. Results are streamed back via SSE

### 2. Specification Agents

**Config**: `public/data/agents.json`
**Edge Function**: `generate-specification`

13 agents generate comprehensive project documents:

| Agent | Output |
|-------|--------|
| Overview | Executive summary and project scope |
| Technical Specification | Detailed technical documentation |
| Cloud Architecture | AWS/Azure/GCP infrastructure design |
| API Specification | OpenAPI/REST endpoint documentation |
| Security Analysis | Threat modeling and security controls |
| Data Requirements | Data models and storage requirements |
| Accessibility | WCAG compliance and accessibility audit |
| Internationalization | i18n/l10n requirements |
| DevOps | CI/CD and deployment strategies |
| Testing | Test strategy and coverage plans |
| Standards Compliance | Regulatory compliance mapping |
| Executive Summary | Business-focused project overview |
| Project Charter | Governance and stakeholder documentation |

### 3. Audit Agents (Multi-Perspective Analysis)

**Config**: `public/data/auditAgentInstructions.json`
**Edge Functions**: `audit-orchestrator`, `audit-extract-concepts`, `audit-merge-concepts`, `audit-merge-concepts-v2`, `audit-generate-venn`, `audit-build-tesseract`, `audit-enhanced-sort`

5 agents provide multi-perspective cross-comparison:

| Agent | Perspective |
|-------|-------------|
| Security Analyst | Vulnerability and risk assessment |
| Business Analyst | Business value and ROI analysis |
| Developer | Implementation feasibility |
| End User | Usability and user experience |
| Architect | System design and patterns |

**Audit Pipeline** (runs locally until explicit save):

```
1. Extract Concepts (D1) → Extract concepts from dataset 1 elements
2. Extract Concepts (D2) → Extract concepts from dataset 2 elements
3. Merge Concepts      → Find alignments between D1 and D2 concepts
4. Enhanced Sort        → Smart sorting of merged results
5. Build Tesseract     → Construct 3D evidence grid
6. Generate Venn       → Synthesize Venn diagram (Unique to D1 | Aligned | Unique to D2)
```

**Key**: All audit processing runs locally in the browser (`useAuditPipeline` hook, `src/hooks/useAuditPipeline.ts`). No database writes occur until the user explicitly saves results.

### 4. Coding Agent

**Config**: `public/data/codingAgentInstructions.json`, `public/data/codingAgentToolsManifest.json`, `public/data/codingAgentPromptTemplate.json`
**Edge Function**: `coding-agent-orchestrator`

Autonomous file operations with full Git workflow:
- Read, edit, create, delete, rename files
- Stage → Commit → Push workflow
- Real-time progress monitoring via SSE
- Pause/resume and abort operations
- Raw LLM logs viewer for debugging

**Components**: `src/components/build/` (UnifiedAgentInterface, AgentProgressMonitor, StagingPanel, RawLLMLogsViewer)

### 5. Presentation Agent

**Config**: `public/data/presentAgentInstructions.json`, `public/data/presentationLayouts.json`
**Edge Function**: `presentation-agent`

Uses the **Blackboard Memory Pattern**:
1. Agent reads project data sequentially (requirements, canvas, standards, etc.)
2. Accumulates insights on an append-only blackboard
3. Generates slides based on accumulated context
4. Supports 15+ slide layouts and multiple themes

### 6. Collaboration Agent

**Config**: `public/data/collaborationAgentInstructions.json`
**Edge Function**: `collaboration-agent-orchestrator`

AI partner for document editing:
- Line-level `edit_lines` operations for surgical changes
- Respects human edits (never replaces entire documents)
- Change tracking with diff visualization
- Project context attachment (requirements, canvas, artifacts)

### 7. Database Agent

**Config**: `public/data/databaseAgentPromptTemplate.json`, `public/data/databaseAgentToolsManifest.json`
**Edge Function**: `database-agent-orchestrator`

AI-powered database operations:
- Schema inference from imported data
- SQL generation and execution
- Data import wizard with type detection

## LLM Providers

| Provider | Models | Used For |
|----------|--------|----------|
| Google Gemini | gemini-2.5-flash, gemini-2.5-pro | Primary: chat, agents, image generation |
| Anthropic Claude | claude-opus-4-5 | Alternative chat provider |
| xAI Grok | grok-4-1-fast-reasoning, grok-4-1-fast-non-reasoning | Alternative chat provider |

Image generation uses Gemini models: `gemini-2.5-flash-image`, `gemini-3-pro-image-preview`.

## Agent Configuration Files

All agent behaviors are defined in `public/data/`:

| File | Purpose |
|------|---------|
| `agents.json` | 13 specification agent definitions (name, prompt, capabilities) |
| `buildAgents.json` | 10 canvas design agent definitions |
| `auditAgentInstructions.json` | Audit orchestrator and agent specifications |
| `codingAgentInstructions.json` | Coding agent system prompt and tool definitions |
| `codingAgentToolsManifest.json` | Available tools for the coding agent |
| `codingAgentPromptTemplate.json` | Prompt template for coding agent |
| `presentAgentInstructions.json` | Presentation agent blackboard specification |
| `presentationLayouts.json` | 15+ slide layout definitions with themes |
| `collaborationAgentInstructions.json` | Collaboration agent behavior specification |
| `databaseAgentPromptTemplate.json` | Database agent prompt template |
| `databaseAgentToolsManifest.json` | Database agent tool definitions |
| `graphicStyles.json` | 6 image generation style categories |
| `connectionLogic.json` | Canvas edge validation rules and flow hierarchy |
| `deploymentSettings.json` | Multi-runtime deployment configurations |
