[← Portfolio](https://github.com/Krishna09Bhardwaj) · [Sentinel →](https://github.com/Krishna09Bhardwaj/Krishna09Bhardwaj/blob/main/projects/sentinel/README.md)

# Sahayak
**A Hindi and Hinglish voice agent for clinic appointments**

`Python` `FastAPI` `Groq` `Sarvam` `SQLite`

A caller asks for a morning appointment. The agent offers 10 AM. Then the caller asks for 11 AM. **What keeps the agent from booking the wrong time?**

![Simulated Hindi and Hinglish booking trace showing a switch from 10 AM to 11 AM](./demo.svg)

*12-second simulated walkthrough · Fictional dialogue · No patient data*

### Try it · You’re the caller

**Sahayak** &nbsp; “Kal 10 baje available hai. Book kar doon?”

<details>
<summary>🟢 &nbsp; “Haan, 10 baje.”</summary>

✅ **10 AM confirmed** · One simulated booking

</details>

<details>
<summary>🕚 &nbsp; “Actually, 11 baje ho sakta hai?”</summary>

~~10 AM~~ → **11 AM offered** · No booking yet

**Sahayak** &nbsp; “Kal 11 baje available hai. Confirm karoon?”

<details>
<summary>✅ &nbsp; “Haan, 11 baje.”</summary>

**11 AM confirmed** · One simulated booking · 10 AM remains free

</details>

<details>
<summary>🛡️ &nbsp; Test an outdated request for 10 AM</summary>

**Blocked** · The requested time no longer matches the current offer. No booking was saved.

</details>
</details>

<details>
<summary>↩️ &nbsp; “Abhi nahi, thank you.”</summary>

**No booking** · Both slots remain available.

</details>

<details>
<summary><strong>Read the conversation and inspect the booking state</strong></summary>

Illustrative dialogue with fictional times.

| Speaker | Dialogue | Booking state |
|---|---|---|
| Caller | “Kal subah ka slot milega?” | Check availability |
| Sahayak | “Kal 10 baje available hai. Book kar doon?” | Await confirmation |
| Caller | “Actually, 11 baje ho sakta hai?” | Recheck the new time |
| Sahayak | “Haan, kal 11 baje. Confirm karoon?” | Await new confirmation |
| Caller | “Haan, 11 baje.” | Allow the matching booking request |

</details>

## How it works

I separated the conversation from the booking decision. The language model can request a booking. The service checks that the requested details match what the caller confirmed before writing to SQLite.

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

---

*Voice agent prototype. Source code and call data remain private.*
