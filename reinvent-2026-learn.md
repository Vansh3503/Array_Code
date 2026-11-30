# re:Invent 2026 — What I Learned (to study later)

Monday 30 Nov 2026 · Las Vegas

---

## Part 1 — Graphs & GraphRAG (IND351 builders' session)

**Session:** *Breathing Life into Game Worlds with Amazon Neptune & GraphRAG*
**Game world used:** Asterian Saga (wiki was in the workshop demo app)
**AWS services:** Amazon Neptune, Amazon Bedrock, Amazon DynamoDB

### 1.1 Graph database basics
- A **graph** stores data as:
  - **Nodes** (also called vertices): things such as characters, places, items and factions
  - **Edges**: relationships such as `ALLY_OF`, `LIVES_IN` and `MEMBER_OF`
  - **Properties**: details on nodes or edges, such as `name`, `level` and `since`
- **Traversal** means walking along edges to find connected things.
- **Multi-hop** means following more than one edge, for example "enemies of my friends".

### 1.2 Amazon Neptune
- AWS's managed **graph database**.
- **Neptune Database** is the main durable database.
- **Neptune Analytics** runs fast in-memory graph analytics and supports **vector search**.
- Query languages: **openCypher** (looks like SQL for graphs) and **Gremlin**.

Example openCypher:
```cypher
MATCH (me:Character {name: "Arthur"})-[:FRIEND_OF]->(f)-[:ENEMY_OF]->(e)
RETURN e.name
```

### 1.3 RAG vs GraphRAG (simple version)
| | What it does |
|---|---|
| **RAG** | Look it up, then answer. The AI searches your data before replying, which means fewer made-up answers (hallucinations). |
| **GraphRAG** | Look it up, follow the connections, then answer. Uses a knowledge graph so it can find **linked** facts. |

Example:
`Arthur —friend→ Lancelot —loves→ Guinevere —married to→ Arthur`
Question: *"Why might Lancelot betray Arthur?"* GraphRAG follows the links and finds the reason. Plain RAG can miss it.

- **Amazon Bedrock Knowledge Bases** has GraphRAG built in, using Neptune Analytics.

### 1.4 "Entity as Agent"
- Each game character (entity) works as **its own AI agent**, with its own personality and memory pulled from the graph.
- ⚠️ I'm not 100% sure of AWS's exact definition. Check the workshop notes or docs.

### 1.5 Workshop labs (to redo or review)
- [ ] Lab A: Relationship graph and GraphRAG
- [ ] Lab B: Entity-as-Agent (in-character AI dialogue)
- [ ] Lab C: Party recommendation with **Text2Cypher** (the AI turns plain English into a Cypher query)
- [ ] Lab D: Model your own world
- Look for this workshop in the **AWS Builder Center workshop catalog** to redo it at home.

---

## Part 2 — Large objects, RDMA & EFA (whiteboard talk)

### 2.1 The flow on the whiteboard
```
GLIDE (client)                   Large object server
   | --- BLOB GET (TCP) ------------> |
   | <-- <rdma info> ---------------- |   "use the express lane, here's where"
   | <== data via EFA / RDMA ======== |   ~220 Gbps
   | <-- [len, crc] (TCP) ----------- |   length + checksum to verify
```
- Small control messages go over **TCP** (the normal road).
- Big data goes over **RDMA on EFA** (the express lane).

### 2.2 Key terms
- **GLIDE**: probably **Valkey GLIDE**, the official client library for Valkey / ElastiCache.
- **BLOB**: a big chunk of binary data.
- **TCP**: the normal reliable network connection.
- **RDMA (Remote Direct Memory Access)**: copies data **straight from another machine's memory**, skipping the CPU and OS, so it's very fast.
- **EFA (Elastic Fabric Adapter)**: AWS's network interface that supports RDMA-style, OS-bypass networking.
- **CRC**: a checksum that confirms the data arrived without errors.
- **220 Gbps**: extremely fast, about a full HD movie in under a second.

### 2.3 Goals written on the board
1. **Latency / throughput** for large objects (faster)
2. **$ / GB** (cheaper per gigabyte moved)

### 2.4 KV terms
- **KV = key-value**: store data under a name (the key) and fetch it by that name.
- **KV trace**: a recording of real requests (keys, GET/SET, sizes, timing) that engineers replay to test performance with realistic traffic.

---

## Part 3 — KV cache for AI agents (slide: "Agentic multi-turn session")

### 3.1 What is the KV cache?
- When an LLM reads your prompt, it builds a **KV cache**, its short-term memory of the conversation.
- Building it is called **prefill** and it's **slow** for long prompts.
- **Reusing** a saved KV cache instead of recomputing it is much faster and cheaper.

### 3.2 Parts on the slide
- **llm-d router**: decides which GPU server handles each request.
- **vLLM A / vLLM B**: GPU servers running the model (vLLM is a popular open-source inference engine).
- **Valkey L2**: a **shared** cache that all servers can read from.
- **Same AZ**: everything sits in one Availability Zone, so the fast network path works.
- **TTFT (Time To First Token)**: how long until the AI starts replying. Lower is better.

### 3.3 Cache levels
| Level | Where | Speed |
|---|---|---|
| **L0** | The server's own **GPU memory** | Fastest |
| L1 | (not shown, probably local CPU memory) | Fast |
| **L2** | **Valkey**, shared across servers | Fast, and **any** server can use it |

### 3.4 The three turns
| Turn | What happened | TTFT |
|---|---|---|
| 1 | Router → vLLM A → **full prefill** (from scratch), then **save KV state to Valkey** | **3.3 s** 🐢 |
| 2 | Router uses **affinity**, so the request goes back to A. **L0 hit**: memory is still on A's GPU | **0.3 s** ⚡ (11× faster) |
| 3 | **A is busy**, so router → vLLM B. B **loads KV state from Valkey L2** | **0.6 s** ⚡ (~5× faster) |

### 3.5 Main takeaway
> Without a shared cache, switching servers means starting from scratch (3.3 s).
> With Valkey L2, **any** server can continue the conversation in ~0.6 s.

This matters most for **AI agents**, which go back and forth many times.

---

## Part 4 — Good questions (for future talks and interviews)

**Graphs / GraphRAG**
- How does the graph update when the player or user changes the story? Do agents write memories back?
- Designer-authored graph, or AI-extracted from text (entity extraction)?
- Neptune Analytics vs Neptune Database: when do you use each?
- How do you stop a character revealing things it shouldn't know?

**RDMA / large objects**
- What stops the server evicting or overwriting the buffer during an RDMA read? Is it pinned or leased?
- `rdma info` exposes a memory address and key. How is access scoped (per request, time-limited)?
- EFA traffic stays within a subnet or AZ. What happens for clients in another AZ? Is there a TCP fallback?

**KV cache**
- How big is a typical KV cache object per request?
- Does the data go straight into GPU memory (GPUDirect), or through CPU memory first?
- How do you key entries? Hash of the token prefix plus model version, for partial prefix hits?
- In Turn 3, how much of the 0.6 s is loading from Valkey vs prefilling the new tokens?
- If Turn 3 arrives before Turn 1's async save to Valkey finishes, does B do a full prefill or wait?
- Is the router cache-aware, or does B just check Valkey when it gets the request?

---

## Part 5 — Study plan (do after re:Invent)

**Week 1: Graphs**
- [ ] Learn graph basics: nodes, edges, traversal
- [ ] Write 5 simple openCypher queries (MATCH, WHERE, RETURN, multi-hop)
- [ ] Read the Neptune and Neptune Analytics user guides
- [ ] Try Bedrock Knowledge Bases with GraphRAG

**Week 2: LLM inference**
- [ ] Understand transformers at a high level: what attention, K and V are
- [ ] Learn prefill vs decode, and TTFT vs tokens/sec
- [ ] Read the vLLM docs: PagedAttention and prefix caching
- [ ] Look at llm-d: KV-cache-aware routing

**Week 3: Networking & caching**
- [ ] Valkey basics: GET/SET, eviction policies (LRU)
- [ ] Try Valkey GLIDE in Python or Node
- [ ] Read what RDMA is and how EFA works on EC2

**Also watch:**
- [ ] CEO keynote recording (Matt Garman, Tue 1 Dec), if I go to the Jam instead

---

## Links
- Amazon Neptune: https://docs.aws.amazon.com/neptune/latest/userguide/intro.html
- Neptune Analytics: https://docs.aws.amazon.com/neptune-analytics/latest/userguide/what-is-neptune-analytics.html
- Bedrock Knowledge Bases (GraphRAG): https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html
- openCypher: https://opencypher.org
- EFA on EC2: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html
- Valkey GLIDE: https://github.com/valkey-io/valkey-glide
- vLLM docs: https://docs.vllm.ai
- llm-d: https://llm-d.ai
- AWS Builder Center workshops: https://builder.aws.com/build/workshops
- re:Invent on-demand: https://aws.amazon.com/events/reinvent/on-demand
