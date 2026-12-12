# Solydos

**AI agents that answer a business's WhatsApp 24/7 and keep its CRM up to date.**

Small and mid-sized businesses in Latin America sell through WhatsApp. When a message arrives at 11 p.m. or on a Sunday, nobody answers, and the customer moves on. Solydos gives each business **Soly**, an AI agent that replies on the business's own number with its real information (products, prices, hours and service rules), books appointments, and hands the chat to a person when it should.

We set it up and tune it for each business. The owner doesn't configure anything.

Live in production with 4 businesses in Colombia.

## How it works

```mermaid
flowchart LR
    C["Customer on WhatsApp"]
    O["Business owner"]

    subgraph meta["Meta"]
        API["WhatsApp Cloud API"]
    end

    subgraph solydos["Solydos"]
        WH["Webhook<br/>signature check"]
        AG["Soly agent<br/>LangGraph"]
        DB[("Contacts, leads,<br/>appointments, chats")]
        DASH["Owner dashboard<br/>app.solydos.com"]
    end

    C <--> API
    API -->|"new message"| WH
    WH --> AG
    AG -->|"reply"| API
    AG --> DB
    DB --> DASH
    AG -.->|"a person is needed"| O
    O --> DASH
    DASH -->|"owner reply"| API
```

1. A customer writes to the business on WhatsApp.
2. Meta delivers the message to our webhook through the official WhatsApp Cloud API. Every request is signature-checked.
3. Soly reads the conversation and the business's information, then replies, books an appointment or hands off to a person.
4. Every chat becomes a CRM record: who wrote, what they asked for and where they are.
5. When a person is needed, Soly alerts the owner on WhatsApp, and the owner replies from the dashboard.

## Key decisions

- **Official Meta API, nothing in between.** Soly connects straight to the WhatsApp Cloud API. No unofficial workarounds that get numbers banned, and no extra platform between us and Meta.
- **The owner's WhatsApp is for alerts only.** In this version, Soly never messages a customer because of an instruction typed in the owner's chat. A misread instruction could send the wrong thing to a real customer, so owners reply from the dashboard.
- **Done for you, not self-serve.** We configure each agent, test it with the business's real customer questions before it goes live, and keep adjusting it with the owner's feedback. Quality comes from that loop, not from a settings page.
- **One price, Meta fees included.** Meta's messaging fees are part of the monthly plan, so each business gets one predictable bill.
- **A graph, not a free-running loop.** The agent is a LangGraph graph with saved state. Each step is explicit, a conversation can pause while a person takes over and resume later, and every decision can be traced.

## Stack

| Layer | Technology |
| --- | --- |
| Messaging | Meta WhatsApp Cloud API |
| Agent | Python, LangGraph, Claude |
| Data | PostgreSQL |
| Infrastructure | AWS |
| Website | Next.js 16 (static export), TypeScript, AWS Amplify, GitHub Actions |

## Repositories

- [`Solydos_Web`](https://github.com/solydos-ai/Solydos_Web): the public site at solydos.com.
- The agent and the dashboard live in a private repository.

## Team
- **Stefannia Licko**, co-founder [LinkedIn](https://www.linkedin.com/in/stefannialicko)
- **Andres Villalba**, co-founder 
  

[solydos.com](https://solydos.com) · [Say hi to Soly on WhatsApp](https://wa.me/573246800107?text=Hola%2C%20Soly)
