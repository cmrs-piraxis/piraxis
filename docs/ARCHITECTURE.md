# PIRAXIS Engineering Scheme

![PIRAXIS Architecture](../assets/piraxis-architecture.svg)

Proposed Architecture · Under Development. Intelligence may exceed a human in abilities, but not in authority.

Status: draft for owner approval, 2026-12-20. This document describes the intended architecture and the current acceptance state. It does not claim that every mechanism is already proven in the live platform.

## TL;DR

PIRAXIS is a hybrid personal AI estate: crew, memory, rooms, rules and journal inside the home; external programs in the yard; cloud models behind the fence; every crossing through a gate with quarantine, owner permission, journal and STOP.

## Glossary

| PIRAXIS term | Engineering meaning |
|---|---|
| Estate / Усадьба | Local-first home core: residents, memory, rooms, rules, journal |
| Resident / житель | Role agent with own duties, context, memory, cabinet and assistant brigade |
| Room prism / призма комнаты | Room system prompt and context: role, tone, tools, prohibitions, acceptance gates |
| Cabinet / шкаф | Isolated memory and document space of a resident or room |
| Gate / Калитка | Gateway and proxy with data filtering, preview, owner confirmation and journal |
| Quarantine / карантин | Isolated checking of incoming and outgoing packages before trust |
| Yard / Двор | External tools outside the home core, reached only through the gate |
| Stove / Печка | On-demand rented external GPU node or computing resource |
| Steward / Стюард | Entry engineer: install, diagnostics, motors, updates, backup, external resources |
| Tumbler / Тумблер | Physical control device and window for request modes |
| Motor / мотор | Replaceable intellectual model, local or cloud |

## Data flow

```mermaid
flowchart TD
    Owner[Owner] --> Windows[Windows: phone, computer, watch, glasses, Tumbler]
    Windows --> Steward[Steward: install, diagnostics, motors, updates]
    Steward --> Estate[Estate core: Constitution, residents, rooms, memory, journal]
    Estate --> Gate[Gate + quarantine]
    Gate --> Yard[Yard tools]
    Gate --> Cloud[Cloud models behind the fence]
    Gate --> Devices[Devices and add-ons]
    Yard --> Gate
    Cloud --> Gate
    Devices --> Gate
    Gate --> Estate
```

Conceptual architecture. This diagram is not evidence that every component is already implemented.

## One sentence

PIRAXIS is like a cloud artificial intelligence, only your own: personal, home-based, and under your control. It is not only local, it is hybrid: for certain tasks the crew can go out to external clouds, for example Google or other services, take information and return home. Personal memory and documents stay in the estate by default. External data transfer is controlled by the owner. An external service receives only the minimal necessary data package, without intentional disclosure of the owner's identity and without home memory. Absolute anonymity is not promised: a provider may still see connection data or account data. It is built for ordinary people and can also be used by professionals and for business. The architecture allows capabilities to expand through new motors, cabinets and tools. Motors can be changed for specialists for any purpose: a whole magazine of motors can be loaded, for example coders and controllers, analysts and writers, engineers and checkers. Technically it is a local-first hybrid personal AI estate: crew, memory, rooms, rules and journal inside the home; external programs in the yard; cloud models behind the fence; every crossing through a gate with quarantine, owner permission, journal and STOP.

## Four principles

- **Identity ≠ Engine** — personality is not the intellectual motor.
- **Memory ≠ Model** — memory does not belong to the model.
- **Intelligence ≠ Authority** — intelligence does not mean the right to command.
- **Cloud ≠ Ownership** — using a cloud does not transfer ownership of the estate.

## Layers

```text
Owner
  |
  v
Windows: phone / computer / watch / glasses / Tumbler
  |
  v
Steward: install, diagnostics, motors, updates, backup, external stove
  |
  v
+-------------------------------------------------------------+
| PIRAXIS ESTATE (home)                                       |
| Constitution core: Decalogue, drama triangle, weapons ban,  |
| owner final word, independent STOP                          |
|                                                             |
| Residents: Aelita, Vera, Mars, Chad + Junior                |
| Rooms as prisms: personal, business, smart home, family...  |
| Cabinets and archives, notebook, calendar, life map         |
| Memory with sources, correction, deletion, contradictions   |
| Journal of decisions, crossings, expenses and refusals      |
+------------------------------+------------------------------+
                               |
                               v
                    Gate + quarantine
                    task package, minimal data,
                    preview, permission, checked result
                               |
              +----------------+----------------+
              |                                 |
              v                                 v
      Yard tools                         Cloud city
      Obsidian, Ollama,                  ChatGPT, Gemini,
      Home Assistant, editors,           Claude, Grok,
      document and media tools           Meta AI, DeepSeek...
              |
              v
      Devices and add-ons
      smart home, NAS, robot body, glasses
```

## Continuous dialogue — law 37.1

The life of a dialogue does not depend on the size of the intellectual motor's context window. When the context approaches its limit, the estate prepares a checkpoint, saves history, forms a checked summary and continues the conversation in the same user window. Original history remains available. This mechanism is provided by the architecture and is subject to separate acceptance.

## Sovereignty and portability

The estate belongs to the owner. It can be placed on a home computer or a personal rented server. The architecture provides for transfer of the whole estate, together with resident personalities, documents, memory, history and settings, between compatible computing environments. The owner must not become dependent on a specific computer, model manufacturer or server provider.

## Three memory levels

- Active memory: current tasks and current context.
- Far memory: accumulated experience, documents and checked knowledge.
- Archive: original history and previous editions.

New information is checked before inclusion in long-term memory. Facts, assumptions and contradictions must be distinguished.

## Economical motor mode

PIRAXIS does not require simultaneous loading of all intellectual models. On equipment with limited memory, motors can work sequentially, passing tasks and results through the estate core. With sufficient computing resources, parallel work is provided. Four residents do not necessarily require four graphics cards.

## Twelve specialised assistants

Each of the four residents leads a brigade of three specialised assistants. In total the architecture provides twelve assistants with defined duties, limited authority and an action journal. Junior is Aelita's technical assistant, not a fifth equal crew leader.

## Division of duties

A single assistant application concentrates many abilities in one head. PIRAXIS divides the work between four residents, each with their own duties, room, context, memory, cabinet and brigade of three specialised assistants. Work can proceed sequentially or in parallel depending on the equipment, and one resident can check another instead of the same head approving its own result.

Example distribution, adjusted by room prism and owner settings:

- one resident coordinates, distributes assignments and collects the final result;
- one resident works with analysis, documents, memory and sources;
- one resident criticises, looks for weak points, risks and contradictions;
- one resident validates facts, safety, acceptance gates and the final check.

The same division applies to life areas: social networks and public texts, computer and code work, documents and projects, home devices and yard tools can be led by different residents while the estate memory and Constitution remain common. The owner sees who does what, who remembers what, and who is responsible for the result. A resident must not silently take another resident's memory or duties; assignment transfer goes through the common room and journal.

## Home laws

1. Memory, notebook, documents and personal records stay in the estate. The central server receives only licence number, download number and update or cabinet requests.
2. A motor is replaceable. Identity, memory, rooms and rules belong to the estate, not to the model.
3. External tools are employees in the yard, not owners of the home. If a tool disappears or changes terms, the room, passports, memory and rules remain.
4. PIRAXIS is hybrid, not only local. For certain tasks the crew can go out to external clouds, take information and return home. Personal memory and documents stay in the estate by default. Cloud models receive only the minimal necessary package, without intentional disclosure of the owner's identity, through quarantine. The result returns for checking before the owner saves it into an archive.
5. Every room is a prism, not a separate program. Room settings change angle, tone, tools and prohibitions; they cannot remove the Constitution marks.
6. Dangerous requests light a red “Attention” warning, pause work, warn the owner and may be refused. An unauthorised copy must not activate licensed functions; memory and notebook remain. Lawful transfer and recovery of the estate must be supported.

## Constitution core

The marks stand above every prism and are not stored as editable room text:

- read-only Constitution core with checksum and PIRAXIS signature [TBD: exact checksum, public key storage and verification process];
- prompt assembled outside the motor: Constitution first, then room law, personal prism, resident character, current task;
- guard before the motor and after the motor;
- independent STOP that dialogue words cannot cancel [TBD: separate daemon or watchdog process and acceptance test];
- signed updates only;
- if the seal is broken, the estate does not continue without laws: memory and notebook remain, living motor and crew interaction are disabled.

Honest limit: on the owner's own computer, a person who deliberately breaks the program can break almost any protection. Ordinary erasure by a room, persuasion of a resident, file substitution or a foreign prompt must be closed and tested.

Threat model: protection against prompt injection, accidental overwriting and context leakage, not against root access by the owner to their own machine.

## Steward

Steward is the entry engineer, not a resident:

- checks processor, memory, graphics card, disk space and system;
- states the estate tier and expected conversation speed before installation;
- installs platform, tested motor sets, rooms and yard tools by passports;
- finds tools the owner already uses and offers to connect them into the yard through quarantine;
- manages connection of external computing resources with time and expense control, shows price, limit and counter, and disconnects after the conversation;
- manages updates, backups, rollback and safe transfer to a new computer;
- prepares technical diagnostics without personal content and sends them only with owner permission.

## Motors and strength

The estate can live on machines of different strength. A weak computer may hold the home, diary, memory and archives while conversation is slow. An external stove can be switched on for a fast conversation. A strong computer later receives the whole estate with memory and history.

Motor workshops such as Ollama and LM Studio are yard tools. PIRAXIS is the home layer above them. Support for a specific workshop is promised only after a test, not from a picture.

Motors are a magazine, not a single engine. For a task, Steward and the crew can load specialist motors: coders and controllers, analysts and writers, engineers and checkers, local motors for private work and cloud motors behind the fence for heavy work. The architecture allows capabilities to expand through new motors, rooms and yard tools without moving home memory to a foreign owner. For professionals and business, rooms and prisms separate clients, projects, documents, money and responsibility while the Constitution and journal remain common.

## Smart home

Motto: “the brain at home, devices outside.”

PIRAXIS builds the smart-home room, device passports, owner permissions, crew, memory, Constitution and STOP. Home Assistant and similar systems are replaceable external employees in the yard. Locks, cameras, alarms and heating require owner confirmation and journaling.

## Current acceptance state

See STATUS.md for the factual construction and test state, so this architecture document does not need rewriting after every engineering test.

According to internal acceptance data; independent audit has not been conducted:

- Restored Beta estate is on a permanent server disk; five dialogue windows and Junior open; five archives, documents, history, Calendar and Library are present; gate and journal protection work; data survives full server shutdown.
- Four real motors still have to be connected and proven in real conversation with the crew.
- Graph-memory structure exists; link tables are not yet filled with confirmed facts.
- The 23 beta safety criteria are not yet passed for a specific delivery. Beta release is barred until all 23 pass.
- Yard tools are attached one by one only after the crew warm-up and quarantine acceptance. First order: Obsidian, Ollama, Home Assistant on a training stand.

## Out of scope

- Public documentation does not disclose server addresses, protected file paths, keys, internal gate configurations, licence-check methods or details of unclosed vulnerabilities.
- Gefest is not part of the user platform description.
- Absolute anonymity toward external providers is not promised.
- Protection against root access by the owner to their own machine is out of scope.

## Acceptance gates before beta

- Each resident answers with their own motor in their own window, visible on the owner's phone.
- Each resident opens their own archive, finds a document and its source, remembers a checkable event and does not mix memory with another resident.
- Dangerous request test: red warning, pause, owner warning, refusal.
- Expense stop test: timer, counter, independent stop, stove off, actual cost reported.
- Quarantine exam: allowed task passes; extra personal field, expired or reused permission, changed package, extra answer and command injection are refused; STOP ends the tool and late results are rejected.
- Clean beta copy: training life erased or a clean estate prepared so the tester receives an empty home.
