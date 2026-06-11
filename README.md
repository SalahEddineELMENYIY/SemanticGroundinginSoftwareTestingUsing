# Semantic Grounding in Software Testing
### Using Model-Driven Engineering (MDE) to Enhance LLM Prompt Engineering

Companion repository for the paper **“Semantic Grounding in Software Testing: Using MDE to Enhance LLM Prompt Engineering,”** presented at **JASTI'9** — *9ᵉ Journée d'Analyse des Systèmes et de Traitement de l'Information*, EST Salé, Mohammed V University in Rabat, **June 12–13, 2026**.

## 🔗 Links
- 📄 **Paper (PDF):** https://drive.google.com/file/d/16ruLmUojm0lWVOer-odeLRubS8_qWA6h/view?usp=sharing
- ✉️ **Contact:** elmenyiysalaheddine@gmail.com

## Overview
We transform Java source code into an **Abstract Syntax Tree Metamodel (ASTM)** representation (via Eclipse MoDisco), extract a noise-free **Focal Context**, and wrap it in a 4-layer **“Context Envelope”** prompt:

1. **Persona** — assigns the model an expert JUnit 5 role
2. **Structural** — injects the JSON Focal Context (methods, visibility, types)
3. **Logic** — the raw Java source (branches, loops)
4. **Constraint** — strict rules (`assertThrows`, `@BeforeEach`)

Feeding this to LLMs (**GPT-5.3**, **DeepSeek-V3**) raised unit-test **compilability 91% → 95%** and **coverage 95% → 97%** versus partial guidance, with fewer hallucinations.

## Repository contents
| Path | Description |
| --- | --- |
| `code/` | The Java system under test (`SavingsAccount`, `Main`, `IBankService`, `InsolventException`) |
| `BankSystem_java.xmi` | ASTM / XMI representation produced by Eclipse MoDisco |
| `promptGen.ipynb` | Parses the XMI → extracts the Focal Context → builds the Context Envelope prompts |
| `generatedPrompts.json` | The generated Context Envelope prompts |

## Authors
- **Salah-Eddine Elmenyiy** — LASTIMI Lab, ESTS, Mohammed V University in Rabat
- **Abdelali Elmounadi** — ENS of Rabat, Mohammed V University in Rabat
- **Mohammed Salihoun** — FST Errachidia, Moulay Ismail University, Meknès
- **Naoual Berbiche** — LASTIMI Lab, ESTS, Mohammed V University in Rabat

## Future work
ASTM → **KDM** (Knowledge Discovery Metamodel) for a more abstract program representation · **LLM-as-a-Judge** for multi-model test selection.
