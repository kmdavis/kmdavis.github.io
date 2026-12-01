# Kevan Maxwell Davis
**Software Engineer | AI Code Review, Agentic Developer Tools & Platform Architecture**

Denver, Colorado, USA | [i.am.kevan.davis@gmail.com](mailto:i.am.kevan.davis@gmail.com) | [817-791-3542](tel:+18177913542) | [linkedin.com/in/kevanmdavis](https://www.linkedin.com/in/kevanmdavis) | [github.com/kmdavis](https://github.com/kmdavis)

## Profile
Hands-on technical leader with 20 years of software engineering experience, most recently as a Staff Engineer at Shopify. I build developer platforms and AI-powered workflows that make complex engineering work easier to understand, verify, and act on. My recent work includes multi-agent pull-request review, coding-agent extensions, human-in-the-loop validation, and a production multimodal AI platform shared across web, CLI, and MCP interfaces. I bring deep TypeScript/JavaScript and React expertise, Ruby experience, and a track record of shaping developer-facing APIs, mentoring engineers, and driving technically ambitious prototypes into practical systems.

## Selected Engineering Work

### Agentic pull-request review and developer experience | Shopify
- Designed and prototyped a **multi-agent code-review council**: lightweight classification routed pull-request changes to specialist reviewers, then aggregated findings into a coherent review rather than presenting disconnected model outputs.
- Built developer-facing **guided PR tours, architectural diagrams, and occasional screenshot comparisons** to help engineers inspect the reasoning and act on findings. Piloted the system with a small group of engineers; **not a production-scale rollout**.
- Explored how reviewer specialization, routing, context selection, and presentation affect the usefulness of AI feedback, with human judgment retained for consequential decisions.

### Coding-agent tooling and interactions | Shopify
- Built **Pi coding-agent extensions** for fast multi-model safety judgments with human override, retrieving web content as Markdown, rich editing, attachments, and extensible UI panes.
- Collaborated on **Pi IDE interaction APIs** for prompts, dialogs, and notifications, focusing on how agents request input and communicate progress without losing developer control.
- Worked across model providers and tool interfaces to make agent behavior more inspectable and useful in actual development workflows.

### Shopp-E | Production multimodal AI platform | Shopify
- **Re-architected an existing internal AI product** into an isomorphic TypeScript library built on **Vercel AI SDK**, shared by a React app, CLI, and **MCP tools** for employees and coding agents.
- Designed a registry of model capabilities, limits, and costs; implemented provider fallbacks, asynchronous jobs, and polling for long-running generation. Supported image, video, speech, and music without duplicating integration logic across clients.
- The platform generated **100,000+ images**, frequently exceeding **1,000 daily** and occasionally **2,000**; received recognition from Shopify CEO Tobi Lütke.

<!-- pagebreak -->

### AI evaluation and verification | Shopify
- Independently prototyped an AI-assisted migration workflow for customized **Liquid email templates**, combining structural code edits, parsing, rendered screenshot comparisons, a vision-model judge, and human validation.
- Achieved **approximately 90% success on a small curated prototype benchmark** across representative template types and merchant configurations; led a **six-engineer** effort toward production with Ruby backend orchestration. **Canceled before launch; no merchant templates migrated.**
- Applied the principle that model-generated transformations need independent evidence of correctness, not just a plausible explanation from another model.

### Developer platforms, technical influence and product delivery | Shopify / Handshake
- Co-designed the developer-facing React API for **sandboxed Checkout UI Extensions prototypes** with a Principal Engineer; foundational concepts informed Shopify's later production extension platform.
- Shipped Shopify Bundles product experiences across Admin and checkout, including its first Admin product-detail-page extension card. Built Remix server-side aggregation combining Shopify Admin GraphQL and application data.
- Mentored junior engineers and an intern; earlier helped modernize Handshake's B2B commerce product toward React, including catalog and self-service ordering experiences.

### Portents | Public agent-compatible tooling
- Created **[Portents](https://github.com/kmdavis/portents)**, an early-stage open-source TypeScript project extracted from a working Pi tabletop RPG extension. It supplies deterministic, auditable operations to AI-driven experiences instead of asking a model to invent results.
- Built seeded, traceable outcomes; equivalence checks for ASCII and SVG map representations; and portable Node/browser code with storage conformance tests. Public source illustrates an emphasis on **testability, evidence, and clear boundaries for nondeterministic systems**.

## Experience
**Shopify** | Staff Software Engineer (2021–November 2026); Senior Software Engineer (May 2019–2021)

**Handshake, acquired by Shopify** | Senior Software Developer / Engineer (October 2014–May 2019)

**Gilt Groupe** | Web Developer → Senior Web Developer (April 2009–August 2014). Shared JavaScript libraries, frontend infrastructure, cart and checkout.

**Earlier:** Mindspark Interactive Networks; Tyler Technologies; University of Texas at Arlington AI Lab.

## Technical Breadth
**AI and developer tooling:** Multi-agent code review, Pi, MCP, Vercel AI SDK, OpenAI/Anthropic/Gemini APIs, model routing and fallbacks, AI evaluation, human-in-the-loop review, asynchronous workflows.

**Engineering:** TypeScript, JavaScript, React, Remix, Node.js, Ruby on Rails, REST, GraphQL, PostgreSQL, MySQL, Prisma, Docker, Kubernetes, developer APIs and extensibility.

**Education:** B.S., Computer Science, University of Texas at Arlington.  
**Patent:** Co-inventor, [U.S. 11,403,658](https://patents.google.com/patent/US11403658B1/en) (2022).
