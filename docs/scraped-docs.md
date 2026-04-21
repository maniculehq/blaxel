# Blaxel — Scraped Documentation

**Source:** https://blaxel.ai
**Pages scraped:** 9
**Total characters:** 43403

---

## Blaxel Documentation - Documentation

**URL:** https://docs.blaxel.ai

Blaxel Documentation - Documentation
Skip to main content
Documentation
home page
Search Blaxel docs...
⌘
K
Ask AI
Search...
Navigation
Get Started
Blaxel Documentation
Documentation
Tutorials and Examples
Management API
Sandbox API Reference
SDK Reference
CLI Reference
Deployment Reference
Changelog
Blaxel Skills & MCP
Get Started
Overview
Get started
Blaxel Skills & MCP
Sandboxes
Overview
Example: Connect from OpenAI Agents SDK
Expiration policies
Process execution
File system
MCP server
Code generation tools
Log streaming
Ports, previews & sessions
Proxy
Volumes
Templates
Best practices
Agent Drive
Overview
private preview
Volumes
Overview
Volume templates
Batch Jobs
Overview
Develop a job
Deploy a job
Manage job execution
Variables and secrets
Agents Hosting
Overview
Quickstart: run an agent on Blaxel
Development guide
Deploy an agent
Deploy from GitHub
Query an agent
Variables and secrets
Asynchronous triggers
Integrate in your apps
Volumes
MCP Servers Hosting
Overview
Quickstart: Adapt an existing MCP server for Blaxel
Quickstart: Develop a custom MCP server
Deploy custom MCP servers
Query MCP servers
Code mode
Variables and secrets
OAuth flow for integrations
Model Gateway
Overview
External model APIs
Query a model API
Observability
Logs & traces
Integrations
Overview
Model providers integrations
MCP server integrations
Agent frameworks and tools
Administration & security
Workspaces and permissions
Access tokens
Identity & Access
Usage and quotas
Data collection and privacy
Policies
Infrastructure
Troubleshooting
Troubleshooting
Knowledge base
On this page
Essential concepts
The building blocks
A cloud built for agents
Which component should I use?
The Blaxel powerhouse
Documentation structure
Blaxel is a
perpetual sandbox platform built for AI agents
. Our platform lets you keep infinite, secure sandboxes on automatic standby while co-hosting your agents for near instant latency.
Using Cursor, Claude Code, Codex, Goose, or another AI coding agent?
Install the
Blaxel skill
to give your agent the ability to deploy AI agents, create sandboxes for code execution, host MCP servers, run batch jobs, and more…all using simple prompts, zero code required!
npx
skills
add
blaxel-ai/agent-skills
An
AI agent
is any application that leverages generative AI models to take autonomous actions in the real world. These agents often require computing power to execute their interactions.
Some examples of agents include:
Conversational agents
that are able to take action in the world while keeping a human in the loop for activation or validation: for example code generation agents with real-time previews.
AI-powered data pipelines
: for example a data transformation pipeline that retrieves unstructured video files and uses an AI model to extract structured data then act on it.
RAG agents
: for example, a chatbot assistant that can better answer consumers’ queries by autonomously running scripts to access a relevant databases.
Autonomous system agents
that handle machine-to-machine workflows: like a smart traffic monitoring system that analyzes video feeds, detects accidents in real-time, and automatically dispatches emergency services with AI-generated incident reports.
Blaxel’s infrastructure platform gives production-grade agents their own computing environments including code sandboxes, tool servers, and LLMs. It offers infrastructure to run these agents on a global network that makes them run fast and reliably.
This website provides comprehensive documentation and API, SDK and CLI references to help you work with Blaxel.
​
Essential concepts
Blaxel is a perpetual sandbox platform designed for agentic AI. It
doesn’t force you into any kind of workflow
or shaped box. While we encourage you to exploit architecture designs that we consider are more reliable, our toolkit gives you all the pieces you need to build reliable agentic systems exactly the way you want.
Blaxel consists of modular services that are engineered to work seamlessly together, but you can also just use any one of them independently. Think of it as a purpose-built set of building blocks that you can use to power agents.
​
The building blocks
At the heart of Blaxel is our flagship
perpetual sandbox
service. Sandboxes are secure, instant-launching compute environments that you can use for running AI code. Blaxel lets you keeps sandboxes on automatic standby with optimized agent hosting for near instant latency.
With Blaxel sandboxes, you get:
Automatic scale-to-zero after 5s inactivity, resume from standby under 25ms even after weeks.
microVMs with full access to file system, processes and logs — and native support for Zero Data Retention (ZDR).
Preview URLs with your own custom domain.
You can co-locate agent APIs, MCP servers, and batch tasks directly alongside your sandboxes to eliminate network hops and ensure the lowest possible end-to-end latency. For this, Blaxel also offers:
Agents Hosting
- Deploy your AI agents as serverless auto scalable endpoints. Completely framework agnostic: just bring your code, Blaxel builds it and runs it for you.
Batch Jobs
- Scalable compute engine designed for agents to schedule and execute many AI processing tasks in parallel in the background
MCP Servers Hosting
- Deploy custom tool servers on a fast-starting infrastructure to extend your agents’ capabilities.
Model Gateway
- Intelligent routing layer to LLM providers with built-in telemetry, token cost control, and fallbacks capabilities
Full observability
- out-of-the-box
​
A cloud built for agents
Agents will transform how we work in the coming years. Traditional cloud providers weren’t designed to handle them and their one-size-fits-all architecture holds them back. We built Blaxel to fix that.
Blaxel is a cloud where
AI agents themselves are the primary users
. All products are accessible through
MCP servers
, allowing agents to create and manage resources via tool calls. Blaxel provides agents with all the compute they need to scale and perform optimally: products like Sandboxes give them their own dedicated personal computer(s) / computing environments, while Batch Jobs enable them to schedule background tasks at scale.
The Blaxel method
Unlike traditional sandbox providers, Blaxel Sandboxes automatically scale up and down at near-instant speeds. As such, here are some recommended best practices:
If the end-user or agent is expected to continue a session soon, just leave the sandbox be. It will automatically suspend when the connection closes (= you will stop paying for compute runtime) and resume when reconnected.
The definition of “soon” is at your discretion. It’s a tradeoff between instant resume times from standby mode (~25ms) and paying for the
standby snapshot storage cost
. As a rule of thumb, most customers keep sandboxes in standby for a few hours to a few days.
Blaxel doesn’t limit how long a sandbox can stay in standby mode, but doesn’t guarantee data persistence. For guaranteed long-term data persistence, use
volumes
.
If you persist data in a volume, you can delete the sandbox. To resume a session, you’ll need to re-create the sandbox (~2–4 seconds) and restart processes to restore the same state.
For automatic cleanup, set TTLs when creating your sandbox to delete it after a set idle duration or maximum age.
When you delete a sandbox, all data is immediately erased. If the sandbox was never in standby mode, Blaxel guarantees ZDR (zero data retention).
We also recommend more general best-practices aiming to provide guardrails and framing when you build your agents - from our experience working with top AI teams.
Break down and distribute your agents whenever possible. A single monolithic agent handling all tool calls, LLM calls, and task workflows can be deployed to Blaxel Agents Hosting - but it will be harder to maintain, monitor, and will use resources inefficiently. Blaxel SDK allows builders to split services and connect them from your code.
Similarly, while direct tool calls are possible, deploying separate MCP servers improves reusability, optimizes resources, and simplifies monitoring. Blaxel also optimizes placement globally when your serverless tool server needs to make multiple backend calls.
​
Which component should I use?
When building your agentic system, you’ll need to make architecture design choices. Blaxel offers several high-perf compute options, summarized below in order of latency performance:
Sandboxes
: Perfect for maximum workload flexibility. These microVMs provide full access to filesystem, network, and processes, booting from standby in under 25ms.
Agents Hosting (sync mode)
: Ideal for running HTTP API services that process requests within a few seconds.
Agents Hosting (async mode)
: Best for running HTTP API services handling longer requests without maintaining an open connection.
Batch Jobs
: Designed for asynchronous tasks that may run for extended periods where boot latency is less critical. These jobs are triggered by providing specific input parameters, unlike Agents that are a fully hosted API.
Product
Typical use
Typical workload duration
Boot time
Input type
Sandboxes
Giving an agent its own compute runtime
seconds to hours
~25ms (from standby)
Fully custom
Agents Hosting (sync mode)
Agent API that answers fast
a few seconds (
maximum 100 s
)
~25ms
Custom API endpoints
Agents Hosting (async mode)
Agent API that processes data for a while
a few minutes (
maximum 10 mins
)
~25ms
Custom API endpoints
Batch Jobs
Sub-tasks scheduled in an agentic workflow
minutes to hours (
maximum 24 h
)
~30s
Specific input parameters
MCP Servers Hosting
Running an MCP server API
seconds to minutes (
maximum 10 mins
)
~25ms
API following MCP
​
The Blaxel powerhouse
When you deploy workloads to Blaxel, they run on a technical backbone called the
Global Agentics Network
. Its natively serverless architecture automatically scales computing resources without any server management on your part.
Global Agentics Network serves as the powerhouse for the entire Blaxel platform, from Agents Hosting to Sandboxes. It is natively
distributed
in order to optimize for low-latency or other strategies. It allows for multi-region deployment, enabling AI workloads (such as an AI agent processing inference requests) to run across multiple geographic areas or cloud providers. This is accomplished by decoupling this execution layer from a data layer made of a smart distributed network that federates all those execution locations.
Finally, the platform implements advanced security measures, including fine-grained authentication and authorization through Blaxel IAM, ensuring that your AI infrastructure remains protected. It can be interacted with through various methods, including APIs, CLI, web console, and MCP servers.
​
Documentation structure
You might want to start with any of the following articles:
Get started
: Deploy your first workload on Blaxel in just 3 minutes.
Agent Skill & MCP:
Let your coding agent (Cursor, Claude Code, Windsurf…) create and manage Blaxel resources using natural language.
Product Documentation
Sandboxes
: Equip your agents with fast & secure virtual machines to run AI code.
Agents Hosting
: Host and run AI agents as serverless auto-scalable endpoints.
Batch Jobs
: Background tasks for your AI workflows that run in batches.
MCP Servers Hosting
: Expose capabilities and execute tool calls using MCP.
Model APIs
: Learn about supported model types on our global AI gateway.
Agent Drive
: Share files across sandboxes and agents with a distributed filesystem.
Volumes
: Persist files long-term by attaching volumes to your resources.
Integrations
: Discover how Blaxel works with other tools, frameworks, and platforms.
Observability
: Monitor logs, traces and metrics for your agent runs.
Governance
: Manage your AI deployment strategies with policies and environments.
Security
: Implement robust security measures for your AI infrastructure.
Regions
: Discover where Blaxel is available in the world.
Troubleshooting
: Resolve common issues with Blaxel deployments.
Tutorials & Examples
Sandbox tutorials
: Run web applications in sandboxes with Astro, Expo, and Next.js.
Agent tutorials
: Deploy agents using popular frameworks like Claude Agent SDK, LangChain, CrewAI, and more.
References
API reference
: Comprehensive guide to Blaxel’s APIs.
SDK reference
: Manage Blaxel resources programmatically using TypeScript, Python, or Go SDKs.
CLI reference
: Learn how to use Blaxel’s command-line interface.
Deployment reference
: Complete reference for the blaxel.toml configuration file.
Last modified on
April 7, 2026
Was this page helpful?
Yes
No
Get started
⌘
I
Assistant
Responses are generated using AI and may contain mistakes.
Contact support

---

## Blaxel

**URL:** https://app.blaxel.ai

Blaxel

---

## Blaxel Status

**URL:** https://status.blaxel.ai

Subscribe to updates
We’re fully operational
We’re not aware of any issues affecting our systems.
System status
Jan 2026
-
Apr 2026
Platform
6 components
99.90
% uptime
Platform
6 components
Console
100
% uptime
Console
Website
100
% uptime
Website
Calendar
Apr 2026
Loading...
M
T
W
T
F
S
S
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
Powered by
Privacy policy
·
Terms of service
Blaxel Status

---

## Contact Us | Blaxel

**URL:** https://blaxel.ai/contact

Contact Us | Blaxel
Contact Us
Blaxel, Inc.
945 Market St, E5
San Francisco, CA 94103

---

## Blaxel — Compliance

**URL:** https://compliance.blaxel.ai

Blaxel — Compliance

---

## Pricing | Blaxel

**URL:** https://blaxel.ai/pricing

Pricing | Blaxel
Simple pricing that scales with you.
No base subscription. Fully usage-based.
How it works
Start free, then pay only for what you use. No hidden fees.
Start free
Begin with free credits to test. No credit card required.
Top up credits
When you hit limits, top up your credits to increase your quota tier.
Pay what you use
Only pay for your usage.
No base subscription.
Your journey
Usage-based pricing
Up to $200 free credits to get started. You only pay for usage after that.
Per second
Per hour
Usage rates
Price
Sandboxes runtime
XS (2 GB)
$
0.000023
/
second
S (4 GB)
$
0.000046
/
second
M (8 GB)
$
0.000092
/
second
L (16 GB)
$
0.000184
/
second
XL (32 GB)
$
0.000368
/
second
Volumes storage
$
0.00000004629
/ GB /
second
Custom domains
$0.02688
/ domain / hour
Agents Hosting
Runtime
$
0.0000095
/ GB RAM /
second
For async requests
$
0.20
/ 10k async requests
Batch Jobs
Runtime
$
0.000006
/ GB RAM /
second
Cron jobs
Free
MCP Servers runtime
$
0.000007
/ GB RAM /
second
Model API requests
Free
requests to model providers
Standby snapshots storage
$
0.00000007716
/ GB /
second
Images storage
$
0.00000001736
/ GB /
second
Observability
Free
traces, logs and metrics
No base subscription, just usage-based
Pay-as-you-go
Credit-based pricing with infinite scalability.
$0
+ usage
Up to $200 free credits
Access to all Blaxel products
Tier system for higher limits, up to 100,000+ sandboxes
Full observability suite
Community support on Discord
Get started
For dedicated & custom deployments
Custom
Custom pricing for custom deployments. Contact us for a quote.
Let's talk
All features of Pay-as-you-go, plus:
Dedicated deployment locations
Private network connectivity
Connect servers from your own infra
Custom SLA
Invoice-based pricing
Contact us
Scale up to 50,000+ concurrent sandboxes
Every account starts with free-tier quotas. As you top up credits, your tier automatically increases.
View all tiers in the console
.
Tier
Requirement
Sandboxes
TIER 0
free
█
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
10
TIER 1
add card
██
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
50
TIER 2
$50 / 90d
██████
░░░░░░░░░░░░░░░░░░░░░░░░░
200
···      7 more tiers      ···
TIER 9
███████████████████████████████
100,000+
~>
tiers upgrade automatically with top-ups
Optional Add-ons
Enhance your Pay-as-you-go plan with premium features and support.
Email support
Private email support with 24-hour response time during business hours.
$
800
per month
plus
3
% of usage
Live Slack support
Direct Slack channel with Blaxel engineers for architecture advice & support, so you're never waiting for a response when you need it.
$
1,600
per month
plus
10
% of usage
HIPAA compliance
Get a signed Business Associate Agreement (BAA) to use Blaxel in a HIPAA-compliant manner.
$
250
per month
Estimate your costs
Use the calculator below to estimate your monthly costs based on your expected usage.
Usage Calculator
GB-seconds
GB-hours
RUNTIME
(
GB-s
)
Agents runtime (
GB-s
)
$
0.0000095
per
GB-second
0
MCP Server runtime (
GB-s
)
$
0.0000070
per
GB-second
0
Sandboxes runtime (
GB-s
)
$
0.0000115
per
GB-second
0
Batch Jobs runtime (
GB-s
)
$
0.000006
per
GB-second
0
REQUESTS
(count)
Agents async requests
$
0.20
per 10k requests
0
STORAGE
(GB per month)
Standby snapshots storage
$
0.2000
per GB / month
0
Volumes storage
$
0.1200
per GB / month
0
Images storage
$
0.0450
per GB / month
0
OTHER
Custom Domains
~$
20.00
per domain / month
0
All storage sizes expressed in GB on this page refer to binary gigabytes (GiB), where 1 GB = 2
30
bytes (1,073,741,824 bytes). Similarly, 1 TB = 2
40
bytes, i.e. 1,024 GBs.

---

## Blog | Blaxel

**URL:** https://blaxel.ai/blog

Blog | Blaxel
Subscribe to RSS
Blaxel Blog
A technical blog to share engineering deep-dives, Blaxel updates, and general guides on agentics.
Featured
Blaxel News
Native support for Blaxel sandboxes in the new OpenAI Agents SDK
Blaxel is a first-class sandbox provider in the OpenAI Agents SDK. AI builders can create agents that safely run arbitrary code in fast, isolated sandboxes on Blaxel's high-performance platform.
April 15, 2026
4 min
Read article
Latest
All
(
75
)
Blaxel News
(
12
)
Customer Case Study
(
5
)
Engineering
(
7
)
Blaxel News
Hands-on AI sandbox workshop at Open Source Day 2026
Read a recap of Vikram Vaswani's workshop at Open Source Day 2026.
April 21, 2026
4 min
Engineering
Understand the lifecycle of a Blaxel sandbox
Learn how sandboxes are built, managed, billed, and cleaned up behind the scenes.
March 11, 2026
12 min
Blaxel News
Demoing shared drives for agents at the Beyond Skills SF meetup
I spoke at the Beyond Skills meetup earlier this week about shared context for agents. Here's the recap.
February 27, 2026
3 min
Engineering
Experiment safely with OpenClaw in a Blaxel sandbox
Run OpenClaw (formerly Clawdbot, Moltbot) safely inside a Blaxel Sandbox instead of your own computer.
February 8, 2026
10 min read
Blaxel News
Give your coding agent Blaxel superpowers
The Blaxel Agent Skill lets your coding agent autonomously create sandboxes, deploy agents, run jobs, and launch apps - all from a simple prompt.
February 26, 2026
5 min
Blaxel News
Efficiently connect agents and APIs with “code mode” on Blaxel
"Code mode" is now natively supported on Blaxel for OpenAPI-compatible APIs. With this, you can expose any OpenAPI specification to your agents as an MCP server hosted on Blaxel.
February 24, 2026
6 min
Customer Case Study
Build0 cuts sandbox costs by 80% using Blaxel
Build0 reduced AI infrastructure costs by 80% using Blaxel. Learn how our instant scale-to-zero sandboxes eliminate idle compute for bursty agentic workloads.
February 4, 2026
6 min read
Blaxel News
Run Claude Code safely with Blaxel sandboxes
Connect your Claude Agent SDK agents to remote, secure Blaxel sandboxes, and cohost the agent itself for near instant latency.
February 2, 2026
4 min read
Engineering
What if Lambda and EC2 had a baby?
Building for agentics requires more than just containers. We moved to bare metal to give agents instant-launching persistent sandboxes. An anatomy of our runtime.
January 27, 2026
12 minute read
Customer Case Study
SpawnLabs enables real-time previews for coding agents using Blaxel
SpawnLabs relies on Blaxel's perpetual sandboxes and real-time previews for its coding agents to "see" and iterate on code in real-time before production.
January 27, 2026
7 min read
Customer Case Study
Mendral builds the first 24/7 AI DevOps engineer using Blaxel
Docker founding engineers Sam Alba & Andrea Luzzardi built Mendral, the first 24/7 AI DevOps engineer, using Blaxel. See how our secure sandboxes power autonomous agents.
January 21, 2026
7 min read
Blaxel News
Rippletide and Blaxel partner for secure and trustworthy AI agents
Blaxel and Rippletide partner to offer enterprises a full-stack solution for deploying secure, high-performance, trustworthy AI agents with real-time code execution and reduced hallucinations.
December 11, 2025
3 min read
Load more
Guides
In-depth guides and how-tos on how to run agentics in production.
5 Best Cloud Sandboxes for AI Agents in 2026
Compare top cloud sandbox platforms for AI agents: Blaxel, E2B, Modal, Daytona, and CodeSandbox. Covers isolation, resume speed, state persistence, and pricing.
Apr 20, 2026
12 min
What is an AI agent runtime environment?
Learn what AI agent runtimes do, how they differ from frameworks and model serving, and what components matter when evaluating one for production workloads.
Apr 20, 2026
16 min
How does agentic AI architecture work?
Learn how agentic AI architecture connects context assembly, reasoning, memory, and governance layers into a production-grade system that scales beyond single agents.
Apr 20, 2026
13 min
What is runtime threat detection and why do coding agents need it?
Learn what runtime threat detection is, why static security fails AI coding agents, and how to architect detection across model, workload, and cloud layers.
Apr 20, 2026
13 min
The truth about AI agent development costs: Why traditional sandbox billing breaks for coding agent workloads
Traditional sandbox billing was built for stateless functions, not coding agents. Learn why costs spike and how to align agent behavior and billing.
Apr 20, 2026
16 min
Serverless vs. containers: why micro-VMs fit code-executing AI agent workloads better
Compare serverless, containers, and micro-VMs for AI agents. See how cold starts, isolation, state, and cost differ across all three architectures.
Apr 20, 2026
16 min
Multi-tenant isolation for AI agents: security architecture guide
Learn how to architect multi-tenant isolation for AI agents across compute, data, identity, and orchestration layers to prevent cross-tenant data leakage.
Apr 20, 2026
18 min
TypeScript vs Python for AI agents: a decision framework for production teams
Compare TypeScript and Python for building AI agents in production. A decision framework based on team composition, use case, deployment model, and when to use both together.
Apr 9, 2026
14 min
AWS Lambda GPU support in 2026: the state of serverless AI infrastructure
AWS Lambda has no GPU support in 2026. Learn how enterprise teams build hybrid architectures with Lambda for orchestration, GPU services for inference, and sandbox platforms for agent execution.
Apr 9, 2026
16 min
MCP vs function calling: how to choose the right protocol for your agent platform
Compare MCP and function calling across coupling, governance, reuse, and cost. Learn when to use each, how hybrid architectures work, and a decision framework for multi-team agent platforms.
Apr 9, 2026
14 min
7 Best LLMs for coding in April 2026
Compare the top 7 LLMs for coding in 2026, including Claude Opus 4.6, GPT-5.4, Gemini 3.1 Pro, Kimi K2.5, DeepSeek V3.2, Qwen3.5, and Grok 4.1. Benchmarks, pricing, and production fit analyzed.
Apr 9, 2026
18 min
MCP use cases: real-world applications for AI agents in production
Explore five production MCP use cases, from secure code execution to cross-system automation. Learn how the Model Context Protocol changes agent architecture and how to adopt it incrementally.
Apr 9, 2026
12 min
Load more

---

## Overview - Documentation

**URL:** https://docs.blaxel.ai/api-reference/introduction

Overview - Documentation
Skip to main content
Documentation
home page
Search Blaxel docs...
⌘
K
Ask AI
Search...
Navigation
Overview
Overview
Documentation
Tutorials and Examples
Management API
Sandbox API Reference
SDK Reference
CLI Reference
Deployment Reference
Changelog
Blaxel Skills & MCP
Overview
Overview
Inference API
Inference API
agents
GET
List all agents
POST
Create agent
GET
Get agent
PUT
Update agent
DEL
Delete agent
GET
List all agent revisions
configurations
GET
Get platform configuration
customdomains
GET
List custom domains
POST
Create custom domain
GET
Get custom domain
PUT
Update custom domain
DEL
Delete custom domain
POST
Verify custom domain
drives
GET
List drives
POST
Create a drive
GET
Get a drive
PUT
Update a drive
DEL
Delete a drive
POST
Create drive access token
GET
Get drive token JWKS
vpcs
GET
List all egress gateways across all VPCs in the workspace
GET
List all egress IPs across all VPCs and gateways in the workspace
GET
List all VPCs in the workspace
POST
Create a VPC for the workspace
GET
Get a VPC by name
DEL
Delete a VPC
GET
List egress gateways in a VPC
POST
Create an egress gateway in a VPC
GET
Get an egress gateway by name
DEL
Delete an egress gateway
GET
List egress IPs in a gateway
POST
Allocate a new egress IP from the gateway
GET
Get an egress IP by name
DEL
Delete an egress IP
workspaces
GET
Get enabled features for workspace
GET
List workspace team members
POST
Invite user to workspace
PUT
Update user role in workspace
DEL
Remove user from workspace or revoke invitation
GET
List accessible workspaces
POST
Create workspace tenant
GET
Get workspace details
PUT
Update workspace
DEL
Delete workspace tenant
POST
Decline invitation to workspace
POST
Accept invitation to workspace
DEL
Leave workspace
POST
Check workspace availability
featureFlags
GET
Retrieve feature flag evaluation for workspace
functions
GET
List all MCP servers
POST
Create MCP server
GET
Get MCP server
PUT
Update MCP server
DEL
Delete MCP server
GET
List function revisions
images
GET
List container images
POST
Build a container image
DEL
Cleanup unused container images
GET
Get container image
DEL
Delete container image
GET
List image shares
POST
Share a container image
DEL
Unshare a container image
DEL
Delete container image tag
integrations
GET
Get integration provider info
GET
List integration connections
POST
Create integration connection
GET
Get integration connection
PUT
Update integration connection
DEL
Delete integration connection
GET
Get integration connection model endpoint configurations
GET
List integration connection models
GET
Get integration connection model
jobs
GET
List batch jobs
POST
Create batch job
GET
Get batch job
PUT
Update batch job
DEL
Delete batch job
GET
List job executions
POST
Create job execution
GET
Get job execution
DEL
Cancel job execution
GET
List job revisions
locations
GET
List deployment regions
mcphub
GET
List MCP Hub servers
models
GET
List model endpoints
POST
Create model endpoint
GET
Get model endpoint
PUT
Update model endpoint
DEL
Delete model endpoint
GET
List model revisions
policies
GET
List governance policies
POST
Create governance policy
GET
Get governance policy
PUT
Update governance policy
DEL
Delete governance policy
publicIps:list
GET
List public ips
sandboxhub
GET
List Sandbox Hub templates
compute
GET
List sandboxes
POST
Create sandbox
GET
Get sandbox
PUT
Update sandbox
DEL
Delete sandbox
GET
List Sandboxes
POST
Create Sandbox Preview
GET
Get Sandbox Preview
PUT
Update Sandbox Preview
DEL
Delete Sandbox Preview
GET
Get tokens for Sandbox Preview
POST
Create token for Sandbox Preview
DEL
Delete token for Sandbox Preview
service_accounts
GET
List service accounts
POST
Create service account
PUT
Update service account
DEL
Delete service account
GET
List service account API keys
POST
Create service account API key
DEL
Revoke service account API key
templates
GET
List deployment templates
API Reference
GET
Get template
volumeTemplates
GET
List volume templates
POST
Create volume template
GET
Get volume template
PUT
Create or update volume template
DEL
Delete volume template
DEL
Delete volume template version
volumes
GET
List persistent volumes
POST
Create persistent volume
GET
Get persistent volume
PUT
Update volume
DEL
Delete persistent volume
On this page
Get started
Blaxel APIs
Blaxel APIs allow you to interact with all resources inside of and across your workspace(s).
​
Get started
Authentication to the Blaxel APIs can either be done using
API keys
created from the Blaxel console, or through a
classic OAuth 2.0 flow
.
API keys
allow you to get started quickly. Simply
generate an API key
for your user or service account and use the API key as a bearer token in place of the authorization headers
Authorization
or
X-Blaxel-Authorization
in any call to the Blaxel APIs.
For example, to list models:
curl
'https://api.blaxel.ai/v0/models'
\
-H
'accept: application/json, text/plain, */*'
\
-H
'X-Blaxel-Authorization: Bearer YOUR-API-KEY'
To use
short-lived JWTs
, see
the guide on using an OAuth 2.0 flow
.
​
Blaxel APIs
See the reference for any of the following APIs:
Inference API
Run inference requests on your deployments by API.
Management API
API to manage agents, functions, policies and much more.
Last modified on
March 26, 2026
Was this page helpful?
Yes
No
Inference API
⌘
I
Assistant
Responses are generated using AI and may contain mistakes.
Contact support

---

## Changelog - Documentation

**URL:** https://docs.blaxel.ai/changelog

Changelog - Documentation
Skip to main content
Documentation
home page
Search Blaxel docs...
⌘
K
Ask AI
Search...
Navigation
Changelog
Documentation
Tutorials and Examples
Management API
Sandbox API Reference
SDK Reference
CLI Reference
Deployment Reference
Changelog
Blaxel Skills & MCP
Overview
Overview
Commands
On this page
2026-04-15
2026-04-05
2026-04-04
2026-03-31
2026-03-26
2026-03-26
2026-03-19
2026-03-05
2026-03-11
2026-03-09
2026-03-09
2026-03-06
2026-03-02
2026-02-27
2026-02-24
2026-02-23
2026-02-23
2026-02-20
2026-02-19
2026-02-17
2026-02-11
2026-02-06
2026-02-05
2026-02-02
2026-01-31
2026-01-31
2026-01-31
2026-01-30
2026-01-23
2026-01-23
2026-01-22
2026-01-16
2026-01-15
2026-01-12
2025-12-18
2025-12-17
2025-12-13
2025-12-12
2025-12-05
2025-12-03
2025-12-01
2025-11-28
2025-11-26
2025-11-24
2025-11-18
2025-11-12
2025-11-05
2025-11-04
2025-10-30
2025-10-21
2025-10-13
2025-10-07
2025-09-28
2025-09-25
2025-09-24
2025-09-17
2025-09-10
2025-09-02
2025-08-21
2025-08-18
2025-08-08
2025-08-06
2025-08-01
2025-07-15
2025-06-24
2025-06-06
2025-06-01
2025-05-27
2025-05-26
2025-05-23
2025-05-22
2025-05-19
2025-05-15
2025-05-14
2025-05-09
2025-05-06
2025-05-03
2025-05-01
2025-04-25
2025-04-17
2025-04-12
2025-04-07
2025-04-02
2025-03-20
2025-03-06
2025-02-28
2025-02-24
2025-02-18
2025-02-17
2025-02-14
2025-02-12
2025-02-07
2025-02-04
2025-01-31
2025-01-30
2025-01-28
2025-01-26
2025-01-20
2025-01-12
2025-01-07
2025-01-03
2024-12-20
2024-12-17
2024-12-16
2024-12-11
2024-12-03
2024-12-02
2024-11-28
2024-11-21
​
2026-04-15
​
Cross-workspace image sharing
Added
image sharing between workspaces
in the same account.
​
2026-04-05
​
Blaxel CLI skill
Added Blaxel CLI skill to let coding agents deploy and manage sandboxes, agents, jobs, and MCP servers using the
bl
CLI.
​
2026-04-04
​
Push images without deploying
Added
bl push
command to build and push a container image to the Blaxel registry without creating a deployment.
​
2026-03-31
​
Dynamic port provisoning for sandbox previews
Ports for previews no longer need to be configured at sandbox creation time. They are now opened dynamically on preview creation.
​
2026-03-26
​
New proxy and network features
Added new sandbox networking features in private preview:
proxy routing
(MITM header/body injection with secrets)
domain filtering
(allowlist/denylist firewalls)
​
2026-03-26
​
Adjusted data collection in SDKs to be opt-out by default
Exception data collection in the Python SDK (v0.2.46+), TypeScript SDK (v0.2.76+) and Go SDK (v0.16.1+) is now disabled by default. Users must now explicitly opt-in.
​
2026-03-19
​
Removed OpenClaw agent template
Removed OpenClaw agent template. OpenClaw can still be
manually installed
and configured to run inside a Blaxel sandbox.
​
2026-03-05
​
New Console sidebar
Overhauled the Blaxel Console sidebar for a better navigation experience.
​
2026-03-11
​
Removal of WebSocket support for MCP calls in Python and TypeScript SDKs
TypeScript SDK v0.2.73+ and Python SDK v0.2.45+ no longer support calling MCP servers over WebSocket transport. Use
streamable HTTP
instead.
​
2026-03-09
​
New identity and access management features
Added enterprise identity and access management features:
Domain capture
: Verify your company’s email domain and control which login methods your team can use.
SSO and Directory Sync (SCIM)
: Integrate with your existing identity provider using SAML Single Sign-On (SSO) and automate user provisioning via Directory Sync (SCIM).
​
2026-03-09
​
New Blaxel Migration Skills
Added
Blaxel Migration Skills
to help coding agents migrate sandbox code from other providers, including Daytona, E2B and Modal, to Blaxel.
​
2026-03-06
​
Blaxel Console support for sandbox process execution logs
Sandbox process execution logs can now be viewed directly in the Blaxel Console using your browser. This makes it easier to inspect command output, troubleshoot errors, and monitor running processes.
​
2026-03-02
​
Private preview of dedicated egress gateways
Added the ability to attach
dedicated egress gateways
to your workloads, making it easier to whitelist outbound traffic from Blaxel.
​
2026-02-27
​
New Blaxel Skill
Added
Blaxel Skill
to let coding agents create sandboxes, deploy agents, run jobs, and launch apps, all from natural-language prompts.
​
2026-02-24
​
Added declarative image builder
Added a fluent builder API for creating sandbox images programmatically.
​
2026-02-23
​
Private preview of Agent Drive
Agent Drive is available in private preview. Share files between sandboxes and agents using a high-performance distributed filesystem.
​
2026-02-23
​
Native support for “code mode”
Added
“code mode”
support, enabling more efficient tool calling over MCP.
​
2026-02-20
​
New OpenClaw agent template
Added OpenClaw agent template delivering a sandboxed OpenClaw instance accessible via a public URL. The agent template includes a Blaxel Agent Skill for OpenClaw to work with Blaxel sandboxes.
​
2026-02-19
​
New sandbox template with Docker support
Added a new sandbox template with Docker-in-Docker support, allowing you to run Docker inside a sandbox.
​
2026-02-17
​
New region
Added a new region in the European Union:
eu-fra-1
(Frankfurt)
​
2026-02-11
​
Improved build control for sandbox images
Added ability to opt-out of our automatic slimming process for sandbox images, by
setting
slim = false
.
​
2026-02-06
​
ISO 27001 certification
Received ISO 27001 certification.
​
2026-02-05
​
Public access for agents on Mark 3 infrastructure
Added support to expose agents
publicly without authentication
on Mark 3 infrastructure.
​
2026-02-02
​
Support for in-place upgrade of sandbox API (beta)
Added an SDK method to upgrade a sandbox’s API without needing to restart or recreate it.
Only available for sandboxes created with sandbox API v0.2.0 or later (sandboxes created after 2 Feb 2026)
​
2026-01-31
​
Clearer visibility of sandbox expiry time
Added new read-only parameter,
expiresIn
, to sandbox metadata that computes the number of seconds until a sandbox is terminated due to its TTL or lifecycle policy.
​
2026-01-31
​
Improvements to sandbox process management and logging
Added ability to view logs for specific processes within a sandbox:
bl logs sandbox my-sandbox my-process
Support for real-time log streaming with
-f
/
--follow
flag for sandbox processes (similar to tail -f)
Added new command to list processes in a sandbox:
bl get sandbox my-sandbox process
(or
bl get sbx my-sandbox ps
)
New
.oyaml
and
.ojson
output formats for process listings
​
2026-01-31
​
The Big CLI Upgrade
Added shell completion for CLI commands including workspace, sandbox, job, agent, function, model, volume, policy, and image names
Tab completion now suggests valid resource names as you type, reducing errors and improving efficiency
Simplified syntax for filtering job logs by execution and task:
bl logs job my-job <execution-id> <task-id>
New token refresh functionality for authentication operations:
bl token
Various bug fixes and documentation improvements
​
2026-01-30
​
Additional metrics for batch jobs in Blaxel Console
The Blaxel Dashboard now displays detailed job metrics, including the number of active jobs, failures, and requests (both count and requests per second (RPS)) across all deployments.
​
2026-01-23
​
Support for job resource overrides
Added support for overriding environment variables and memory limits for job executions in Python and TypeScript SDKs.
​
2026-01-23
​
Improved sandbox creation time
Released new platform optimizations that enable faster initial sandbox creation, down to 0.5-1s.
​
2026-01-22
​
Support for volume resizing and sandbox expiry modification
Added an SDK method to increase the size of a volume.
Added SDK methods to update sandbox time-to-live and expiration policies after the sandbox has been created.
​
2026-01-16
​
Go SDK released
Released a new
Go SDK
. This provides access to the Blaxel REST API from applications written in Go.
​
2026-01-15
​
Improved terminal interface for sandboxes
Replaced existing terminal interface with WebSocket-based terminal connection. This is now a full terminal session rather than a pseudo-terminal.
​
2026-01-12
​
New API reference
Updated the
management API reference documentation
.
​
2025-12-18
​
Support for sandbox and volume labels
Added support for labels when creating sandboxes and volumes.
​
2025-12-17
​
New API endpoint for public IP address retrieval
Added a new API endpoint to retrieve the current
list of public IP addresses
used by Blaxel.
​
2025-12-13
​
New
find()
and
grep()
SDK methods
Added new, performance-optimized
find()
and
grep()
methods to the Blaxel SDKs. The
find()
method searches for matching files and directories, while the
grep()
method searches for text content within files.
​
2025-12-12
​
Browser-based terminal for sandboxes
Added
browser-based terminal
for interactive sandbox access and exploration through a web browser.
​
2025-12-05
​
New Jobs API endpoints and SDK methods
Added new Jobs API endpoints and corresponding
TypeScript
and
Python
SDK support to programmatically manage long-running job executions with multiple tasks.
​
2025-12-03
​
Deprecation of
BL_SERVER_HOST
and
BL_SERVER_PORT
variables
Transitioned to conventional
HOST
and
PORT
environment variables to specify the IP address/hostname and port on which agents or MCP servers should listen when deploying on Blaxel. The previous
BL_SERVER_HOST
and
BL_SERVER_PORT
variables will continue to be supported for compatibility.
​
2025-12-01
​
Asynchronous triggers for agents on Mark 3 infrastructure
Added support for asynchronous requests for agents deployed on Mark 3 infrastructure.
​
2025-11-28
​
Manual validation for CLI login
bl login
now enforces a manual authorization step in the console. Note: This works on all versions, but we recommend upgrading to the latest (0.1.61) where the timeout window has been extended from 9s to 60s for a smoother experience.
​
2025-11-26
​
Revision management
Added support for storing the last 5 revisions for agents, MCPs, models and batch jobs deployed on Mark 3 infrastructure. Revisions are deployed using the blue-green deployment strategy. This enables rollbacks and progressive rollout strategies (e.g. canary deployments).
​
2025-11-24
​
New Console sidebar
Reworked sidebar in the Blaxel Console for a better navigation experience.
​
2025-11-18
​
Process restart on failure
Added support for restarting a sandbox process if it fails, up to a maximum number of restart attempts.
​
2025-11-12
​
Relace support
Added
Relace
support for fast apply in the codegen tools of a sandbox MCP
​
2025-11-05
​
Binary support for sandboxes
Added
readBinary()
function for sandbox filesystem to return a file content as a standard Blob object
Added
writeBinary()
function for sandbox filesystem to write a Buffer/Blob
Added
download()
function to downloads a file from the sandbox’s file system to your local machine.
​
2025-11-04
​
HTTP Stream transport for MCP servers
HTTP Stream
is now the default transport for all MCP servers deployed on Blaxel, following Protocol Revision 2025-03-26.
​
2025-10-30
​
Mk 3 is now the default generation
Mk 3 is now the default infrastructure generation for all new agents and MCP servers. Here’s how versioning works:
Creating a new agent or MCP server without specifying a version → defaults to Mk 3
Updating an existing Mk 2 agent or MCP server without specifying a version → remains on Mk 2
Attempting to update a Mk 2 agent or MCP server to Mk 3 → returns an error
Updating an existing Mk 3 agent or MCP server without specifying a version → remains on Mk 3
Attempting to downgrade a Mk 3 agent or MCP server to Mk 2 → returns an error
​
2025-10-21
​
Storage pricing
For all customers on our Pay-as-you-go plan, we will begin charging for storage costs:
starting November 7, 2025 for Sandbox Snapshots and Sandbox Volumes.
starting December 1, 2025 for stored deployment Images.
This is a necessary step to ensure we can continue to invest in and improve our platform while aligning our costs with customer usage. You can see the full pricing on
our public rate card
. To see your current usage and adjust if needed, you can check the Billing Explorer in the Blaxel Console at any time.
​
2025-10-13
​
Sandbox volume templates
Sandbox volume templates are available in private preview. Pre-populate sandbox volumes with files for faster environment setup.
​
2025-10-07
​
Blaxel Blog
Rolled out new version of
Blaxel Blog
: a technical blog to share engineering deep-dives, Blaxel updates, and general guides on agentics.
​
2025-09-28
​
Sandbox network v2
Released v2 of the sandbox networking layer, which decreases latency by up to 90%
​
2025-09-25
​
New sandbox builder
Our new builder has been successfully rolled out with optimized performance for image downloads and adjusted timeouts.
Key improvements:
Larger image support: Images can now exceed 10GB
Optimized file system: Better memory management with in-memory speed
Faster startups: Further reduced cold start times
Cost efficiency: Overall lower costs due to system optimizations
​
2025-09-24
​
New init command
Added
bl new
command to quickly initialize a new or existing project on Blaxel. You can also use any of the sub commands:
bl new agent
bl new mcp
bl new job
bl new sandbox
​
2025-09-17
​
Sandbox lifecycle policies
Set time-to-live & expiration policies on a sandbox to
automatically
delete
it based on specific conditions:
expire at a specific date using the
expires
parameter.
expire after a total maximum lifetime using the
ttl
parameter
expire after a period of inactivity using the
lifecycle.expirationPolicies
/
lifecycle.expiration_policies
parameter
​
2025-09-10
​
Billing Explorer
Added new Billing Explorer: monitor your consumption of Blaxel services in real-time.
​
2025-09-02
​
New MCP server: Linkup
Added new MCP server:
Linkup
​
2025-08-21
​
Custom domains
Added possibility to register a custom domain in your workspace and verify it from Blaxel
Added support for custom domains for sandboxes previews
​
2025-08-18
​
New MCP server: Nia
Added new MCP server:
Nia
​
2025-08-08
​
TTLs on sandboxes
Added option to set a TTL (time-to-live) on sandboxes to automatically delete them after a specific period
​
2025-08-06
​
Improved sandbox creation time
Optimized creation flow of new sandboxes to bring it down to 2-3 seconds (+ network latency).
​
2025-08-01
​
Usage-based pricing model
Launched our new
usage-based pricing model
​
2025-07-15
​
New MCP servers: AgentMail, Context7

[SCRAPER NOTE: This page was truncated by the scraper due to length. Content continues on the live page.]
