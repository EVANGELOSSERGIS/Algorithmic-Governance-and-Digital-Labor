# Algorithmic Governance and Digital Labor

A research-prototype repository by **Evangelos Sergis (Ευάγγελος Σέργης)**, PhD Candidate in Sociology at the Department of Sociology, University of the Aegean, and Associate Researcher at PHEPOC, National and Kapodistrian University of Athens (NKUA), in the “Science, Technology, Society” (STS) project.

The repository connects cultural and digital criminology and critical sociology with a strong STS approach. It asks how platforms regulate what is displayed and what remains hidden, and how that regulation reorganizes cultural production, authenticity, transgression, visibility labour, and artist–audience relations. It is not a software-engineering project and it contains no doctoral fieldwork or interview material.

Doctoral thesis: «Από το Αστικό Πεδίο στην Ψηφιακή Επιτέλεση: Μία Κριτική Προσέγγιση της Ραπ Κουλτούρας στην Εποχή των Πλατφόρμων» (*From the Urban Field to Digital Performance: A Critical Approach to Rap Culture in the Age of Platforms*).

## Research focus

### Algorithmic curation and visibility
Recommendation and moderation systems do not simply distribute finished cultural work. They shape which performances become visible, which metrics count as value, and which forms of expression creators learn to repeat. This repository examines that process through Bourdieu’s cultural field, capital, and algorithmic habitus, together with work on visibility labour and aspirational labour by Abidin and Duffy.

### Digital labour and prosumers
Artists, producers, and audiences co-produce visibility, engagement, and value while platforms control distribution and monetization chokepoints. The relevant frame includes specified Marxian accounts of real subsumption and digital rent, Srnicek on lean platforms, and Giblin and Doctorow on chokepoint control.

### Technical code and algorithmic control
Following Winner, Feenberg, Tympas (Τύμπας), and Gillespie, platform rules and ranking systems are treated as technical and institutional choices rather than neutral infrastructure. Foucault’s account of governmentality, Deleuze’s societies of control, and a critical use of Brusseau’s algorithmic positivism help distinguish moderation, prediction, and commercially rewarded visibility.

### Cultural criminology and performed transgression
Ferrell and Ilan inform the distinction between lived street codes, theatrical transgression, and platform-rewarded self-presentation. **Digital Gangsterism** names the transfer of street credibility and territorial performance into digital settings. **Digital Gangsumerism** names its further commodification, in which danger, illegality, and marginality become marketable signs consumed by audiences-prosumers. Goffman is used only as an observational tool for front-stage and back-stage performance, not as a general theory of platforms.

## Contents

| Path | Purpose |
| :--- | :--- |
| `AI-Bias-Evaluation-Checklist.md` | Sociological checklist for reviewing AI outputs on algorithmic bias, digital labour, and subcultural representation |
| `rlhf-dataset-sample.json` | Three synthetic illustrative examples, manually scored for discussion; not a benchmark and not fieldwork data |
| `evaluate_alignment.py` | Prototype scorer that summarizes the manual scores and keyword-based thematic flags in the illustrative JSON file |
| `LICENSE` | MIT License |

## Prototype scorer

`evaluate_alignment.py` does not call a model, train a system, or automate alignment evaluation. It reads three synthetic, manually scored examples and reports their mean normalized score, factual-accuracy and ethical-alignment pass rates, and simple thematic keyword counts. Those outputs describe only the illustrative file; they are not model metrics and must not be generalized.

```bash
python3 evaluate_alignment.py
```

## Data and confidentiality

All examples are synthetic and illustrative. No interview material, field notes, participant information, private handles, client material, or NDA-covered QA content is included.

## AI-assisted vibe coding disclosure

AI-assisted vibe coding disclosure: The code in this repository was produced through AI-assisted vibe coding under my scientific direction. I am a sociologist and AI evaluation practitioner, not a professional software engineer. I designed the research questions, taxonomy, rubric, dataset logic and evaluation criteria, and I reviewed and tested the outputs. The implementation was generated with AI assistance and should be read as a research prototype, not production software.

## Author

**Evangelos Sergis (Ευάγγελος Σέργης)**  
PhD Candidate in Sociology, University of the Aegean (officially accepted December 2025; doctoral work began January 2026; supervisor: Efstratios Georgoulas)  
Associate Researcher, PHEPOC, NKUA  
Subject Matter Expert (SME), Sociologist, AI Data Trainer, and IT/SaaS Ops Generalist  
Athens, Greece · Greek (native) · English (C2)
