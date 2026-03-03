# Agentic Governance with Bounded Autonomy

Based on OpenAI's [Agentic Governance Cookbook](https://developers.openai.com/cookbook/examples/partners/agentic_governance_guide/agentic_governance_cookbook).

![Agent Governance Architecture](images/ag1.png)

A governed multi-agent PE firm assistant with a triage agent routing to specialists, pre/post-flight guardrails, and a governance trace showing the full decision pipeline per query.

## Run

```bash
pip install openai gradio python-dotenv
export OPENAI_API_KEY=your-key
python agentic_governance_demo.py
```

Blog post: [agentic_governance_blog.md](agentic_governance_blog.md)
