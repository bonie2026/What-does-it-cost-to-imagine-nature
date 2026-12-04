# What does it cost to imagine nature? — Research & Development Archive

**Bonie Li** · Experimental audiovisual film / Critical computational art · 2026

![What does it cost to imagine nature? — installation view](05_Final_Work/What%20does%20it%20cost%20to%20imagine%20nature%20-%20installation%20view.jpg)

| | |
|---|---|
| **Project type** | Experimental audiovisual film / Critical computational art |
| **Core subject** | AI-generated imagery, digital materiality, environmental impact, synthetic nature |
| **Final work** | Three-minute audiovisual film |
| **Main tools** | Google Flow, ChatGPT, digital audio recording and video editing tools |
| **Exhibited** | [HORIZONS — Art, AI & Ecology](https://horizonsartlab.com/exhibition/), Venice, 18–22 November 2026 |

> **So now, what is the real world?**

---

## Exhibition

The film was selected for **HORIZONS**, an exhibition and public programme bringing art, AI and ecology into conversation. It was shown among 51 works from the 2026 open call in Venice, 18–22 November 2026, alongside an AI Incubator and a symposium, in academic collaboration with Universidad Carlos III de Madrid and the Venice Centre for Digital and Public Humanities (VeDPH), Ca’ Foscari University of Venice.

- Exhibition page: <https://horizonsartlab.com/exhibition/>
- Artist statement: [05_Final_Work/Artist_Statement.md](05_Final_Work/Artist_Statement.md)

---

## Project Overview

*What does it cost to imagine nature?* investigates the hidden environmental costs behind the seemingly effortless production of AI-generated natural imagery.

The project begins with a simple experiment: can a real recording of nature be used as the starting point for an artificial visual landscape?

A 60-second outdoor field recording becomes the sonic foundation for a series of AI-generated landscapes. Six 10-second video sequences generated using Google Flow transform the real-world recording into imagined natural environments.

The resulting work brings together two different forms of nature:

- **Recorded nature:** A physical environment experienced and documented through direct observation and sound recording.
- **Generated nature:** A synthetic environment produced through computational systems, prompts and AI video generation.

The film initially allows these two forms of nature to coexist. However, it gradually shifts attention away from the beauty of the generated landscapes and towards the computational resources required to create them.

The central question becomes:

> **What does it cost, materially and environmentally, to create an artificial representation of the natural world?**

The work also introduces a contradiction: while AI can generate convincing images of forests, mountains and other natural environments, the process itself depends on physical infrastructure, electricity, water and computing resources.

---

## Archive Structure

```
What-does-it-cost-to-imagine-nature/
├── 01_Background_Research/
│   ├── Literature_Review.md          digital materiality, artificial nature, AI & resources
│   └── References.md
├── 02_Technical_Documentation/
│   ├── Technical_Explanation.md      production pipeline, Google Flow, resource figures
│   ├── Experimental_Methodology.md   CodeCarbon, measured vs estimated, limitations
│   └── Resource_Calculations.csv
├── 03_Process_Journey/
│   ├── Process_Journey.md            Phases 01–07 and final film structure
│   ├── Experiment_Log.csv
│   └── Screenshots/
├── 04_Original_Materials/
│   ├── Audio/
│   ├── Footage/
│   └── AI_Generated_Clips/
└── 05_Final_Work/
    ├── Final_Film/
    └── Artist_Statement.md
```

| Folder | Contents |
|---|---|
| [01_Background_Research](01_Background_Research/) | [Literature Review](01_Background_Research/Literature_Review.md) · [References](01_Background_Research/References.md) |
| [02_Technical_Documentation](02_Technical_Documentation/) | [Technical Explanation](02_Technical_Documentation/Technical_Explanation.md) · [Experimental Methodology](02_Technical_Documentation/Experimental_Methodology.md) · [Resource Calculations](02_Technical_Documentation/Resource_Calculations.csv) |
| [03_Process_Journey](03_Process_Journey/) | [Process Journey](03_Process_Journey/Process_Journey.md) · [Experiment Log](03_Process_Journey/Experiment_Log.csv) · [Screenshots](03_Process_Journey/Screenshots/) |
| [04_Original_Materials](04_Original_Materials/) | [Audio](04_Original_Materials/Audio/) · [Footage](04_Original_Materials/Footage/) · [AI-Generated Clips](04_Original_Materials/AI_Generated_Clips/) |
| [05_Final_Work](05_Final_Work/) | [Final Film](05_Final_Work/Final_Film/) · [Artist Statement](05_Final_Work/Artist_Statement.md) |

---

## Working Resource Estimate

| Electricity | Carbon | Water |
|:---:|:---:|:---:|
| **1.3** kWh | **0.51** kg CO₂e | **1.2** L |

> ⚠️ **Estimated · Not independently verified.** Working figures from the project's visual development for 60 seconds of generated video — not confirmed Google Flow per-generation measurements. See [Technical Explanation §3.5](02_Technical_Documentation/Technical_Explanation.md) and [Resource_Calculations.csv](02_Technical_Documentation/Resource_Calculations.csv).

---

## Evidence Status

Each item in this archive is labelled by how firmly it is evidenced:

| Item | Current evidence status |
|---|---|
| Three-minute final film | Confirmed in project history |
| 60-second original recording | Confirmed in project history |
| Six Google Flow clips | Confirmed in project history |
| 10.11-second `ad1.mp3` test | Confirmed |
| CodeCarbon investigation | Confirmed as research |
| Automatic remote energy tracking | Explored, not established |
| 1.3 kWh electricity | Working estimate |
| 0.51 kg CO₂e | Working estimate |
| 1.2 L water | Working estimate |

The precise calculation behind the three environmental figures, the complete generation log and the exact dates of the later production stages remain to be verified from original records.

---

## Outstanding Questions and Missing Evidence

These gaps are recorded rather than filled with assumptions.

1. **Resource figures** — the original calculation, data sources, carbon-intensity and water factors, and system boundary behind 1.3 kWh, 0.51 kg CO₂e and 1.2 L have not yet been recovered. (The two figures imply about 0.39 kg CO₂e/kWh and 0.92 L/kWh, but these are back-calculated, not documented sources.)
2. **Scope of the estimate** — whether the figures cover only the six final clips or all generation attempts, including discarded ones.
3. **Audio-to-video workflow** — whether the field recording was uploaded to and processed by Google Flow, or used as the conceptual and sonic source for prompts.
4. **Generation log** — Google Flow model/version, prompts, settings, output resolution, generation time and number of attempts for each clip.
5. **Dates** — exact dates of the 60-second field recording, original footage, each clip generation and the final edit (Phases 06–07).
6. **Editing** — editing software and final export specifications of the three-minute film.
7. **Documentation checklist** — the archival evidence checklist (originally section 09) is still to be written.
8. **Screening and display instructions** — as submitted for the HORIZONS exhibition.
9. **Bibliography** — which listed references were directly consulted during production.

---

## Future Development

Several directions could extend the project into a more rigorous investigation.

1. **Improve resource measurement** — Develop a more systematic methodology for documenting generation requests, including timestamps, generation duration, number of attempts, output resolution and platform information. Where direct measurements are unavailable, use published research and clearly documented estimates.
2. **Compare different generation systems** — Generate comparable visual sequences using different AI video models and investigate whether their resource requirements differ. This would require careful control of output duration, resolution and generation settings.
3. **Investigate the wider lifecycle** — Extend the research beyond inference to include hardware manufacturing, data-centre construction, model training and electronic waste.
4. **Develop a more immersive presentation** — Present the generated landscape alongside visual representations of the infrastructure required to create it. The audience could experience the beauty of the generated environment while simultaneously encountering information about its material costs.
5. **Make uncertainty part of the artwork** — Rather than presenting environmental figures as absolute facts, future versions could also visualise the uncertainty and limitations of the available data. This would make the artwork more transparent and critically honest.

---

## Final Research Summary

The central contribution of *What does it cost to imagine nature?* is its attempt to connect the visual possibilities of generative AI with the material conditions of computational production.

The project began with an interest in AI-generated imagery and developed into an investigation of the relationship between artificial representations of nature and the physical resources required to create them.

By combining an original field recording with AI-generated landscapes, the work establishes a contrast between direct environmental experience and computational imagination.

The environmental information then introduces another dimension: the infrastructure behind the apparently effortless production of digital imagery.

Ultimately, the project asks viewers to reconsider the relationship between technology, nature and representation.

> **If artificial intelligence allows us to imagine nature without physically being there, what resources are required to produce that imagined world, and what does that reveal about our relationship with the real one?**
