# Oshadha Eshan Marasinghe

### I build AI systems that run outside the notebook: from a camera on the edge to agents in the cloud.

AI/ML Engineer with 3+ years in production. M.Eng. student at LBTU, currently on Erasmus+ at Hochschule Offenburg.<br>
[LinkedIn](https://www.linkedin.com/in/oshadha-marasinghe-296a10157/) · [Email](mailto:oshadhamarasinghe@gmail.com)

---

## What I shipped at promiseQ

```mermaid
flowchart LR
    A[Camera streams] --> B["Edge detection and tracking<br/>YOLOv8s · TensorRT · Hailo-8"]
    B --> C["Multi-agent system<br/>CrewAI · MCP · VLM · Qdrant"]
    C --> D[Alerts, incident analysis,<br/>device operations]
    E["Cloud backend<br/>Kubernetes · Argo CD"] -.-> B
    E -.-> C
```

| **30+ FPS** | **~2x** | **15+** | **Zero** |
|:---:|:---:|:---:|:---:|
| real-time detection on edge hardware | lower latency with INT8 on Jetson Orin | customer devices updated over the air | downtime releases |

## Now researching

> **Staffelwacht:** can we predict that a multi-agent LLM pipeline will fail by reading hidden states at each agent handoff?

Master's thesis, in progress.

## Projects

### OpsPilot AI
Five agents that take a cloud incident from detection to postmortem, with human approval before risky steps.<br>
`Monitor → Diagnose → Remediate → Escalate → Postmortem`<br>
<sub>LangGraph · LangChain · GPT-4o-mini · Llama 3 · Prometheus · Kubernetes API · FastAPI</sub>

### Cognitent
Multi-tenant RAG platform that ingests documents, web pages and feeds asynchronously, then chunks and deduplicates them.<br>
`Sources → Kafka → Semantic chunking → pgvector`<br>
<sub>Python · FastAPI · Kafka · PostgreSQL · Llama 3 · CrewAI · Docker</sub>

## Toolbox

| Area | Tools |
|---|---|
| Agents and LLMs | CrewAI, LangGraph, LangChain, MCP, RAG, fine-tuning |
| Vision and ML | PyTorch, TensorFlow, scikit-learn, OpenCV, YOLO |
| Edge inference | Jetson, Hailo-8, TensorRT, ONNX, CUDA, DeepStream, INT8 |
| Platform | Docker, Kubernetes, Argo CD, GitLab CI/CD, Terraform, Linux, AWS |
| Backend and data | FastAPI, gRPC, PostgreSQL/pgvector, Qdrant, Redis, Kafka, Prometheus, Grafana |
| Languages | Python, C++, TypeScript |
