# Sahayak
**A Hindi and Hinglish voice agent for clinic appointments**

A caller asks for a morning appointment, hears an available time and then changes their mind. What stops the agent from saving the first slot by mistake?

I built Sahayak around that question. The language model handles the conversation and calls tools. The application checks that the slot being saved matches the details the caller confirmed.

## Booking flow

```mermaid
sequenceDiagram
    participant C as Caller
    participant A as Voice agent
    participant B as Booking service
    C->>A: Ask for an appointment
    A->>B: Check availability
    B-->>A: Return available slots
    A-->>C: Read back proposed details
    C->>A: Confirm or change the time
    alt Details changed
        A->>B: Check revised availability
        A-->>C: Ask for fresh confirmation
    else Confirmed details match
        A->>B: Save confirmed appointment
        B-->>A: Return booking result
        A-->>C: Report outcome
    end
```

## Example conversation

Illustrative dialogue with fictional times.

| Speaker | Dialogue | Booking state |
|---|---|---|
| Caller | “Kal subah ka slot milega?” | Check availability |
| Sahayak | “Kal 10 baje available hai. Book kar doon?” | Await confirmation |
| Caller | “Actually, 11 baje ho sakta hai?” | Recheck the new time |
| Sahayak | “Haan, kal 11 baje. Confirm karoon?” | Await new confirmation |
| Caller | “Haan, 11 baje.” | Allow the matching booking request |

## Implementation

- **Voice and tools.** A Python and FastAPI backend connects Sarvam speech processing with a Groq-hosted language model. The agent can call six tools across the conversation.
- **Booking safeguard.** The service checks the requested details against prior confirmation before writing to SQLite. A change in time requires a fresh confirmation.
- **Debugging.** Per-stage latency and tool-call logs help locate a slow turn and trace the sequence of actions behind a booking attempt.

## How I would test it

| Scenario | Expected behavior |
|---|---|
| The caller asks only about availability | Return options without saving a booking |
| The caller changes the slot | Ask for confirmation of the new time |
| The agent tries to save a different time | Reject the mismatched request |
| A booking fails | Avoid announcing success |

**Stack** · Python · FastAPI · SQLite · Groq · Sarvam

*Public project notes by Krishna Bhardwaj. Source code and call data remain private.*
