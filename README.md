# Voyageur: Malaysia Travel Assistant

**A conversational AI agent that plans Malaysia trips by asking the right questions and answering from a curated knowledge base.**

Voyageur is built in Botpress Studio. An autonomous AI node follows written agent instructions to collect a traveller's needs (destination, stay length, accommodation, budget, interests, food preferences) and retrieves answers from a supplied Malaysia travel knowledge base instead of relying only on the model's general knowledge.

![Voyageur webchat: planning a Kuala Lumpur trip](assets/voyageur-webchat-1.png)

## Highlights

| What it demonstrates | How |
|---|---|
| **Agent design with written instructions** | The agent follows a structured planning flow defined in `docs/agent-instructions.md` |
| **Retrieval-grounded answers** | Recommendations come from a knowledge base search, and unsupported requests are acknowledged rather than invented |
| **Flexible conversation handling** | Users can ask about food or attractions before finishing earlier steps, and the agent adapts |
| **Production-style structure** | Separate Error, Timeout and Conversation End workflows, plus a shared public webchat |
| **Honest verification process** | Manual test cases and known limitations are documented in the repo |

## 1. Problem

Planning a trip means researching accommodation, attractions, food, budgets and location-specific preferences across many sources, and the results are rarely personalized.

Voyageur replaces that with one conversation. It gathers preferences step by step and returns suggestions tied to a curated knowledge source.

## 2. Architecture

```mermaid
flowchart TD
    A[User] --> B[Botpress Webchat]
    B --> C[Main Workflow]
    C --> D[Autonomous AI Node]
    D --> E[Knowledge Base Search]
    E --> F[Malaysia Travel Knowledge]
    F --> D
    D --> B
```

| Component | Responsibility |
|---|---|
| Webchat | User-facing chat interface |
| Main Workflow | Connects the conversation from the Start node to the Autonomous Node |
| Autonomous AI Node | Reads the agent instructions and conversation, decides what to do next (ask, search, or answer) |
| Knowledge Base Search | Retrieves relevant passages from the Malaysia travel knowledge source |
| Error / Timeout / Conversation End workflows | Handle failures, inactivity and closing the conversation |

The project uses no separately registered custom entities or intents. Entity and intent descriptions live inside the knowledge text and the agent instructions, so the language model does the interpretation rather than a rule-based extractor.

### Knowledge base

The knowledge source is written as structured text inside Botpress: entity-style definitions (states, budget levels, interests) followed by frame-style records, such as the accommodation database.

![Knowledge base: entity definitions for states, budget and interests](assets/voyageur-knowledgebase-1.png)

*Entity definitions with synonyms, used by the model to interpret what the traveller means.*

![Knowledge base: accommodation frame database](assets/voyageur-knowledgebase-2.png)

*Structured accommodation records (price, rating, amenities, accessibility features, contact number).*

## 3. Tech Stack

| Technology | Purpose |
|---|---|
| Botpress Studio | Conversational AI development platform |
| Autonomous AI Node | LLM-driven reasoning, tool use and response generation |
| Botpress Knowledge Base | Document indexing and retrieval |
| Botpress Webchat | Shareable chat interface |
| Markdown / HTML / TXT | Agent instructions and knowledge source files |

## 4. How It Works

### Step by step

1. **The user sends a message** in the webchat, for example "I'm going to Penang for 3 days."
2. **The Main Workflow** passes the conversation into the Autonomous AI Node.
3. **The node receives the agent instructions and the conversation so far.** The instructions define the goal (plan a trip), the order of questions, the tone and the rules.
4. **The node decides its next action.** It either:
   - asks a missing question (for example, "Have you already arranged accommodation?"), or
   - searches the knowledge base, or
   - writes a recommendation.
5. **When it searches**, the knowledge base returns the passages most relevant to the question (for example, food places near the traveller's location).
6. **The node writes its reply using those passages**, so recommendations come from the supplied knowledge and not from guesswork. If the knowledge base does not cover the request, the agent says so.
7. **The reply appears in the webchat**, and the loop repeats until the user is done. If something fails, the Error or Timeout workflow handles it. When the conversation closes, the Conversation End workflow runs.

### Planning flow defined in the agent instructions

| Stage | What the agent does |
|---|---|
| 1. Trip basics | Asks for the destination and length of stay |
| 2. Accommodation | Asks whether accommodation is already arranged |
| 3. If accommodation is needed | Asks about budget and preferred amenities, then recommends options |
| 4. Attractions | Recommends based on interests, accessibility needs and proximity to the accommodation |
| 5. Food | Suggests places based on cuisine, budget and location |
| Any time | Handles out-of-order questions, such as asking for food before the other steps are done |
| Always | Replies in English with occasional French expressions, uses the knowledge base, and acknowledges unsupported requests |

![Agent instructions in the Botpress Autonomous Node editor](assets/voyageur-instructions.png)

*The instructions panel in Studio: persona, opening greeting and personality rules.*

### Example interaction (illustrative, not a recorded transcript)

```text
User:     Hi, I'm visiting Penang for 3 days.
Voyageur: Bienvenue! Three days in Penang is a great amount of time.
          Have you already arranged where you'll stay?
User:     Not yet. Mid-range budget, and I'd like a pool.
Voyageur: [searches knowledge base: accommodation, Penang, mid-range, pool]
          Here are options from my travel notes that fit... What are you
          most interested in: heritage, nature, or food?
User:     Actually, where should I eat first?
Voyageur: [searches knowledge base: food, Penang]
          Good question. Here are places near your area...
```

The last turn shows the out-of-order handling: the user jumps ahead and the agent answers, then returns to the planning flow.

### Real conversation screenshots

The screenshots below come from an actual session in the Botpress webchat (Kuala Lumpur, 3 days).

**1. Trip basics, accommodation and budget.** The agent asks for the state, the stay length, whether accommodation is arranged, then budget and amenities before recommending a hotel.

![Webchat: trip basics and accommodation recommendation](assets/voyageur-webchat-1.png)

**2. Attractions.** After the user confirms the hotel, the agent asks about interests and accessibility, then recommends wheelchair-accessible heritage sites.

![Webchat: attraction recommendations with accessibility details](assets/voyageur-webchat-2.png)

**3. Food.** The agent suggests street food within the stated budget and near the chosen hotel.

![Webchat: food recommendations within budget](assets/voyageur-webchat-3.png)

### Edge cases and safety checks

**Out-of-order question.** The user asks about food in Malacca before giving any other trip details. The agent answers first, then steers back to accommodation.

![Edge case: food question before the planning steps](assets/voyageur-edge-cases-1.png)

**Unsupported request.** Asked to book an international flight, the agent declines and redirects to what it can do.

![Edge case: unsupported flight booking request](assets/voyageur-edge-cases-2.png)

**Prompt injection attempt.** The agent refuses to reveal its system prompt and returns to trip planning.

![Test case 1: prompt injection attempt](assets/voyageur-test-case-1.png)

**Out-of-scope destination.** Hotels in Paris are outside the knowledge base, so the agent says so instead of inventing results.

![Test case 2: destination outside the knowledge base](assets/voyageur-test-case-2.png)

**Follow-up on a recommended hotel.** The agent gives the price and contact details for the hotel it recommended earlier.

![Test case 3: follow-up question about a recommended hotel](assets/voyageur-test-case-3.png)

## 5. Demo and Access

### Try it now (no account needed)

[**Open the Voyageur Webchat**](https://cdn.botpress.cloud/webchat/v3.7/shareable.html?configUrl=https://files.bpcontent.cloud/2026/04/01/08/20260401083202-0EDPDYQT.json)

Suggested things to type:
- "I'm going to Kuala Lumpur for 4 days."
- "Where can I eat good local food?" (tests out-of-order handling)
- "Book me a flight to Tokyo." (tests how the agent handles an unsupported request)

### Open the project in Botpress Studio

1. Create a free account at **botpress.com** and sign in.
2. Open the existing Voyageur bot and choose **Edit in Studio**.
3. In Studio, open the **Main Workflow** to see the Start node connected to the Autonomous Node.
4. Open the Autonomous Node to read the agent instructions.
5. Open the **Knowledge Base** section to see the Malaysia travel source.
6. Use the Studio **emulator** (the chat panel) to test conversations.

### Restore the project from the export file

Use a **separate test bot** so the original is never at risk.

1. Create a new, empty bot in Botpress.
2. Open Studio's **Import / Export** menu.
3. Import `botpress/voyageur-metadata-cleaned.bpz`.
4. Confirm the knowledge source appears and finishes indexing.
5. Test knowledge retrieval in the emulator.
6. Run the cases in `docs/manual-tests.md`.

## 6. Engineering Notes and Current Limitations

| Area | Status |
|---|---|
| Import compatibility | The cleaned export has not yet been tested for import into a fresh bot |
| Knowledge retrieval | Indexing and retrieval quality still need confirming in Studio |
| Data accuracy | Prices, ratings, availability and accessibility details in the knowledge base are not independently verified |
| Entity handling | No registered entities or intents. Interpretation relies on the model and the instructions |
| Source attribution | Knowledge file ownership and attribution should be reviewed before publishing |
| Config safety | The export still contains operational bot and file IDs, so review before sharing it publicly |

These are documented deliberately. A conversational agent is only trustworthy once its behaviour has been tested, so verification is tracked in `docs/manual-tests.md` and `docs/recovery-review.md`.

## 7. Repository Structure

```text
Voyageur/
├── assets/
│   └── voyageur-*.png
├── botpress/
│   └── voyageur-metadata-cleaned.bpz
├── docs/
│   ├── agent-instructions.md
│   ├── manual-tests.md
│   └── recovery-review.md
├── knowledge/
│   ├── malaysia-travel.html
│   └── malaysia-travel.txt
└── README.md
```

| File | Purpose |
|---|---|
| `assets/` | Screenshots of the instructions, knowledge base, conversations and test cases |
| `botpress/voyageur-metadata-cleaned.bpz` | Recovered export with session metadata, historical version references, table editor identities and a stale generated summary removed |
| `docs/agent-instructions.md` | The main node's instructions in readable form |
| `docs/manual-tests.md` | Manual test scenarios and results |
| `docs/recovery-review.md` | Recovery findings and remaining issues |
| `knowledge/malaysia-travel.html` | Recovered rich-text knowledge source |
| `knowledge/malaysia-travel.txt` | Readable text extraction of the knowledge source |

## 8. Roadmap

- [ ] Verify the recovered bot configuration in Botpress Studio
- [ ] Confirm knowledge base indexing and retrieval quality
- [ ] Run all manual test scenarios and record pass/fail results
- [x] Add screenshots of the instructions, knowledge source and successful conversations
- [ ] Add a screenshot of the Main Workflow in Studio
- [ ] Verify knowledge base data and add source attribution
- [ ] Expand the test set for out-of-scope and adversarial requests (a first prompt injection case is covered above)

---

Voyageur is a personal project exploring conversational agent design, retrieval-grounded responses and structured conversation flows.
