---
title: "For coding agents, don't default to LangChain, OGX, or similar"
date: 2026-08-26
draft: true
summary: "Put coding agents inside an infrastructure-level sandbox instead of relying on application-framework policies"
---

If your agentic workload involves the agent being able to run arbitrary code
(like bash or equivalent), then you should not use a "LLM as part of your
app" framework like [LangChain](https://docs.langchain.com/oss/python/langchain/overview),
[BeeAI](https://github.com/i-am-bee/beeai-framework),
[OGX](https://github.com/ogx-ai/ogx) etc. Instead, run [OpenCode](https://opencode.ai/), [goose](https://github.com/aaif-goose/goose), or another general coding agent
inside a sandbox such as [OpenShell](https://github.com/NVIDIA/OpenShell/).

Sandboxing limits what the agent can access directly. For privileged effects,
it is best augmented with a pattern like
[safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/): the
agent emits a structured, unprivileged request that separately trusted code
validates and applies.

## A compact decision tree

```text
Can it run bash or arbitrary code?
├─ Yes → Run a generic agent in a sandbox
└─ No  → Are you *really* sure *all* of your tool calls (MCP or builtin) don't accidentally expose "execute arbitrary code"?
         ├─ Yes → OK, maybe LangChain or equivalent makes sense
         └─ No  → Goto start
```

I also think the builtin sandboxing in most agent tools (like Claude Code
and Gemini CLI) is a bad idea, and it's better to just ensure the entire
thing is sandboxed.

Related to all of this, a key thing anyone making an "agent" needs to ask is "how is this different
from just writing an [agent skill](https://agentskills.io/home)". From my
[previous post](https://blog.verbum.org/2026/08/21/agentic-ai-and-software-forges/)
you'll know that I think GitHub Agentic Workflows is a good reference baseline
for applying agentic AI (background/task oriented) safely and effectively. And there an "agent" is
almost exactly just an agent skill, but with a bit of YAML defining its integration
with the outer system.

Why should it be harder than that? I just don't see it making sense for custom agents written in frameworks like
LangChain to proliferate in most use cases. Sure you can use LLMs to generate
it, but it's even more secure and understandable to not have that code at all.

Even for the use case of an interactive chat bot, do you *really* need a custom
app versus just MCP tools for an already generic frontend? I doubt it.

I don't think it makes sense for most organizations to have proliferation of custom bespoke
agents like these LangChain-style frameworks encourage. Skills and sandboxed
generic agents are just easier to understand and work with.
