<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Toolchain

[Überblick](../../de/README.md) · [Architektur](../../docs/de/architecture.md) · [Deployment](../../docs/de/deployment.md) · [Sizing](../../docs/de/sizing.md) · [Workflow](../../docs/de/workflow.md) · [Toolchain](../../docs/de/toolchain.md) · [Governance](../../docs/de/governance.md) · [English](../../docs/en/toolchain.md)

## Empfohlener Open-Source-orientierter Stack

| Ebene | Kandidat | Rolle | Einordnung |
|---|---|---|---|
| Code-Aufbereitung | NeMo Curator plus code-spezifische Filter | Provenienz, Deduplizierung, Decontamination | gezielter lokaler Einsatz |
| Post-Training: privates Fine-Tuning | NeMo AutoModel | lokales SFT und LoRA/PEFT | bevorzugte Trainingsschicht |
| Post-Training: Federation | NVIDIA FLARE | Policy-gesteuerte Adapteraggregation | optional nach lokalem Nachweis |
| Evaluation | NeMo Evaluator plus Compiler und Tests | reproduzierbare Qualitätsprüfung | verpflichtende kombinierte Evidenz |
| Post-Training: Preference/RL | NeMo RL | Preference- oder Verifier-gesteuertes Lernen | nur spätere Stufe |
| Skalierung | NeMo Framework / Megatron Core | großes oder verteiltes Training | nur bei gemessenem Bedarf |
| Inferenz | TensorRT-LLM | optionale lokale Optimierung | nach Modellvalidierung |

Vor einer Implementierung sind konkretes Release, Repository-Lizenz, enthaltene Abhängigkeiten, Container-Bedingungen, Basismodell-Lizenz und Parser-Lizenzen zu prüfen. Siehe [Open-Source-Werkzeugbasis](../../de/OPEN_SOURCE_BASELINE.md).

NVIDIA NIM und NeMo Microservices liegen außerhalb der strikten Open-Source-Baseline und benötigen eine getrennte Produktentscheidung.

## Verifikationswerkzeuge bleiben maßgeblich

```mermaid
flowchart TD
    C["Kuratierte lokale Beispiele"] --> A["AutoModel LoRA"]
    A --> F["Optionale FLARE-Aggregation"]
    F --> E["Modellevaluation"]
    E --> V["Compiler, Tests, Security- und Lizenzscan"]
```

Bei Code-Migration genügt kein Modellscore. Kompilierung, Verhaltenstests, Datenvergleich, statische Analyse, Sicherheitsprüfungen, Ähnlichkeitserkennung und Human Review bestimmen die Release-Eignung.
