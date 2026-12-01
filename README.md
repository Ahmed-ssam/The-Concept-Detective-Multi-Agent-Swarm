<div align="center">

<img src="assets/banner.svg" alt="The Concept Detective. A multi-agent swarm that finds hidden links between unrelated concepts." width="100%">

<br>

![Platform](https://img.shields.io/badge/Platform-Google%20Colab-F5B942?style=flat-square&labelColor=141C33)
![Framework](https://img.shields.io/badge/Framework-LangGraph%20Swarm-4FD1C5?style=flat-square&labelColor=141C33)
![Model](https://img.shields.io/badge/Model-qwen2.5%3A3b-F5B942?style=flat-square&labelColor=141C33)
![Agents](https://img.shields.io/badge/Agents-5-A78BFA?style=flat-square&labelColor=141C33)
![API key](https://img.shields.io/badge/API%20key-None-F472B6?style=flat-square&labelColor=141C33)

<a href="https://colab.research.google.com/github/Ahmed-ssam/Concept_Detective/blob/main/The_Concept_Detective_Swarm.ipynb"><img src="assets/btn-colab.svg" alt="Open in Colab" height="56"></a>
<a href="The_Concept_Detective_Swarm.ipynb"><img src="assets/btn-notebook.svg" alt="View notebook" height="56"></a>

</div>

<br>

**The Concept Detective** is a multi-agent swarm that looks for hidden connections between ideas that seem unrelated. Give it two or three concepts, such as *ant colonies, Internet routing and urban traffic*, and five specialist agents work the case together. They explain how each concept works, find shared patterns, map mechanisms from one field onto another, and turn what they find into practical ideas.

It runs a local model through Ollama inside Google Colab, so you don't need an API key.

<div align="center">
<img src="assets/features.svg" alt="Five-agent swarm, direct handoffs, defensible links, practical ideas, no API key, structured synthesis" width="100%">
</div>

## How an investigation runs

```mermaid
flowchart LR
    U["Your 2–3<br/>concepts"] --> D["Detective<br/>frames the case"]
    D --> C["Concept Agent<br/>core mechanisms"]
    C <--> P["Pattern Agent<br/>shared structure"]
    P <--> X["Connection Agent<br/>cross-domain mapping"]
    X <--> A["Application Agent<br/>use cases"]
    C <--> X
    P <--> A
    A --> S["Synthesis<br/>mechanisms · patterns ·<br/>connections · ideas · limits"]
```

## The swarm

This project uses the **Swarm architecture**. No central supervisor controls each step. Every specialist carries handoff tools and can pass the case directly to another specialist when it needs a different kind of expertise.

<div align="center">
<img src="assets/architecture.svg" alt="Swarm architecture diagram with animated handoffs between agents" width="100%">
</div>

| Agent | Role | Can hand off to |
|---|---|---|
| 🕵️ **Detective** (entry) | Frames the concepts, routes to specialists and writes the final synthesis | Concept, Pattern, Connection, Application |
| 🧩 **Concept Agent** | Explains each concept, its core mechanisms and key parts | Pattern, Connection |
| 🔁 **Pattern Agent** | Finds feedback loops, resource allocation, adaptation, distributed coordination and other shared structures | Concept, Connection, Application |
| 🔗 **Connection Agent** | Maps a specific mechanism from one domain onto another and states where the mapping breaks | Concept, Pattern, Application |
| 🛠️ **Application Agent** | Turns connections into mini projects, product features or experiments | Concept, Pattern, Connection |

## What you get back

The detective closes every investigation with a structured report:

| Section | What it covers |
|---|---|
| Core mechanisms | How each concept actually works |
| Hidden patterns | Structures the concepts genuinely share, not surface similarities |
| Unexpected connections | Mechanism-to-mechanism mappings across domains |
| Practical ideas | Things you could build, test or try |
| Limitations | Where the analogies stop holding. Analogies are never presented as proven scientific relationships |

## Quick start

| Step | What to do |
|---|---|
| 1. Open | Click **Open in Colab** above. A GPU runtime helps (Runtime → Change runtime type → GPU) but isn't required |
| 2. Set up | Run the setup cell. It installs `zstd`, Ollama, LangGraph and LangGraph Swarm |
| 3. Load the model | Run the Ollama cell. It starts the server and pulls `qwen2.5:3b`. The first download takes a few minutes |
| 4. Build the swarm | Run the agent cell to create the five agents and their handoff tools |
| 5. Investigate | Edit `concepts` and run the investigation cell |

## Usage

```python
concepts = "Ant colonies, Internet routing, and urban traffic"

result = swarm.invoke({
    "messages": [{
        "role": "user",
        "content": f"Investigate these concepts and discover useful hidden connections: {concepts}"
    }]
})
print(result["messages"][-1].content)
```

Or use the reusable helper:

```python
print(investigate("Bees, distributed databases, and traffic lights"))
```

### Concept sets to try

| Concepts | Why they're interesting |
|---|---|
| Ant colonies · Internet routing · urban traffic | Decentralized path-finding under congestion |
| Bees · distributed databases · traffic lights | Consensus and timing without a central controller |
| Immune system · spam filters · airport security | Recognizing threats from imperfect signals |
| Jazz improvisation · agile teams · flocking birds | Local rules that produce coordinated behaviour |

## Tech stack

| Layer | Tool |
|---|---|
| Runtime | Google Colab |
| Local LLM | [Ollama](https://ollama.com) with `qwen2.5:3b` (temperature 0.4) |
| Agents | `langgraph.prebuilt.create_react_agent` |
| Multi-agent pattern | [`langgraph-swarm`](https://github.com/langchain-ai/langgraph-swarm-py) with `create_swarm` and `create_handoff_tool` |
| LLM wrapper | `langchain-ollama` `ChatOllama` |

## Limitations

- A 3B-parameter model is fast and free but can be shallow or inconsistent. Swap `qwen2.5:3b` for a larger Ollama model if your runtime allows it.
- Agents reason from what the model already knows. There is no web search, so treat connections as hypotheses to check.
- In a swarm, the model decides when to hand off. Some runs take fewer hops than others.
- If Colab disconnects, rerun the setup and model cells.

## Project structure

```
.
├── The_Concept_Detective_Swarm.ipynb   # the notebook
├── README.md
└── assets/                             # animated SVGs for this README
    ├── banner.svg
    ├── features.svg
    ├── architecture.svg
    ├── btn-colab.svg
    └── btn-notebook.svg
```

## Credits

Built by **Ahmed Elmasry** ([@Ahmed-ssam](https://github.com/Ahmed-ssam)) as a multi-agent systems lab, using LangGraph Swarm and Ollama.
