---
title: "Ollama in Home Assistant: local AI, Assist, and safe control"
seoTitle: "Ollama and Home Assistant: local LLMs for Assist and AI tasks"
integrationName: "Ollama"
description: "Connect a local Ollama server, create a conversation agent or AI task, select a model, limit exposed entities, and tune performance."
cas: "18 minutes read"
obtiznost: "Advanced"
kontrola_zdroju: "2026-12-01"
stav: "Based on documentation"
sourceType: "official-docs"
obrazek: "/assets/images/ollama-home-assistant.png"
obrazek_alt: "A local AI server securely connected to selected Home Assistant devices on the home network"
temata: ["Ollama", "Local AI", "Assist", "Conversation agent", "Privacy"]
related: ["ai/ollama-installation-models-hardware", "ai/home-assistant-ai-options", "ai/local-models-own-ai-server"]
translationKey: "integrations.ollama-home-assistant"
---

The **Ollama** integration connects Home Assistant to locally hosted language models. It can add a conversation agent for Assist and an AI task for structured output or image descriptions with a capable model. After downloading a model, ordinary requests can stay on the home network.

Local does not mean fast or infallible. Performance depends on CPU, GPU, memory, model, and context size. Smaller models make more mistakes, especially when controlling devices.

## Server and integration setup

1. Install Ollama on Linux, macOS, or Windows from the [official download page](https://ollama.com/download).
2. Make it reachable from Home Assistant. Do not expose port `11434` to the internet.
3. Restrict firewall access to trusted LAN clients. Prepare an API key if an authenticated proxy protects the server.
4. Add **Ollama** under **Settings → Devices & services** and enter a URL such as `http://192.168.1.10:11434`.
5. On the integration card, add a conversation agent or AI task and select a model.

Home Assistant downloads a missing model when you save the entry. This can take time and disk space.

## Safe device control

A chat-only agent needs no tools. For control, select **Device control** and a model that supports tools. It can reach only entities exposed to Assist. Expose a minimum set such as ordinary lights, harmless scenes, and information sensors. Avoid locks, alarms, garage doors, and critical heating.

The context window includes instructions, history, and exposed entities. The default is 8192 tokens and the minimum is 2048. Larger contexts use more memory. Keep-alive controls how long the model remains loaded.

## Example 1: process a safe prompt

```yaml
alias: Ollama - evening reminder
triggers:
  - trigger: time
    at: "21:00:00"
conditions: []
actions:
  - action: conversation.process
    data:
      agent_id: conversation.ollama_chat
      text: >-
        Write one short evening reminder. Do not invent device states
        and do not perform any action.
    response_variable: reply
  - action: persistent_notification.create
    data:
      title: "Evening reminder"
      message: "{{ reply.response.speech.plain.speech }}"
mode: single
```

Test the response structure in Developer Tools before relying on the template.

## Example 2: expose a bounded script

Create a script such as `script.evening_scene` containing only approved actions and expose that script to Assist. Asking the agent to run one bounded script is safer than exposing many individual entities. Select the Ollama agent under **Settings → Voice assistants**.

## Performance and troubleshooting

- A connection error usually means the wrong URL, firewall rules, or Ollama listening only on `127.0.0.1`.
- Use a smaller model, shorter history, or smaller context when replies are slow or memory is exhausted.
- Device control requires a tool-capable model, Device control tools, and entities exposed to Assist.
- If control is unreliable, reduce exposed entities, use clearly named scripts, or disable control.

Local privacy still depends on secure server administration. Logs can contain prompts and home states; keep the server patched and private.

## Sources

- [Home Assistant: Ollama integration](https://www.home-assistant.io/integrations/ollama/)
- [Ollama documentation](https://docs.ollama.com/)
- [Ollama models with tools](https://ollama.com/search?c=tools)
- [Home Assistant: Exposing entities to Assist](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/)
- [Home Assistant: AI tasks](https://www.home-assistant.io/integrations/ai_task/)
