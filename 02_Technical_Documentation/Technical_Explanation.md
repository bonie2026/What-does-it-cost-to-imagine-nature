[← Back to archive overview](../README.md)

# Technical Explanation


## 3.1 Overall production structure

The technical process can be divided into four stages.

```
 INPUT                      PROCESSING                 INVESTIGATION                   OUTPUT
 01 — Real-world audio  →   02 — AI video          →   03 — Environmental        →    04 — Audiovisual film
      recording                  generation                 resource tracking
 60-second outdoor          Google Flow ·              Energy · Carbon               Three-minute edited
 field recording            Six 10-second sequences    emissions · Water             audiovisual work
```

## 3.2 Stage One — Field recording

The experiment begins with an original 60-second recording of an outdoor natural environment.

Rather than starting with a written description of a landscape, the project uses sound as its initial source material.

This decision is important because the recording is not simply background music. It is the real-world material from which the artificial visual experience develops.

The audio provides continuity between the physical environment and the generated landscapes.

**Recorded material:**

- Original outdoor field recording.
- Approximate duration: 60 seconds.
- Used as the audio foundation of the final film.

### Initial audio experiment

On 10 November 2026, a shorter recording was uploaded for the first experiment.

**Experiment 01 — Audio input**

| Field | Value |
|---|---|
| File | `ad1.mp3` |
| Duration | 10.11 seconds |
| Channels | Stereo |
| Sample rate | 44.1 kHz |
| Audio uploads recorded | 1 |
| AI video generations recorded | 0 |
| Resource measurement | No reliable resource measurement |

This was an initial input test, not a completed video-generation measurement.

The short recording was intended to establish a repeatable experimental procedure before moving on to the complete 60-second recording.

## 3.3 Stage Two — AI video generation using Google Flow

The next stage involved using Google Flow to generate visual interpretations of the recorded natural environment.

The final film uses six generated video sequences, each approximately 10 seconds long.

Together, these sequences create approximately 60 seconds of AI-generated visual material.

The decision to use multiple short sequences rather than one continuous generation was a practical production choice. It also allowed different visual interpretations of nature to coexist within the same soundtrack.

**Production structure:**

| Parameter | Description |
|---|---|
| AI platform | Google Flow |
| Source material | Outdoor field recording |
| Number of clips | 6 |
| Duration per clip | Approximately 10 seconds |
| Total generated duration | Approximately 60 seconds |

The generated sequences were subsequently edited alongside the original audio and other footage.

> **Technical note:** the field recording was used as the conceptual and sonic source for the visual experiment. It should not be described as a verified direct audio-to-video input unless the actual Flow workflow confirms that the audio was uploaded and processed by the video model.



## 3.5 Resource data and visual presentation

The project explored presenting environmental impact through three indicators:

- Electricity consumption (kWh).
- Carbon emissions (kg CO₂e).
- Water consumption (litres).

A working visual estimate appearing in the project's development material was:

**Working resource estimate · 60-second video generation**

| Electricity | Carbon | Water |
|:---:|:---:|:---:|
| **1.3** kWh | **0.51** kg CO₂e | **1.2** L |

> ⚠️ **Estimated · Not independently verified.**
> These are working figures from the project's visual development, not confirmed Google Flow per-generation measurements. The underlying calculation, system boundary and source need to be documented before presenting them as final research findings.

These figures were intended to help translate abstract environmental costs into understandable visual information.

The final presentation should explain what the numbers represent and how they were derived.

For example, the electricity estimate and carbon estimate should be mathematically consistent:

```
CO₂e = Energy × Carbon Intensity
```

Where:

- Energy is measured or estimated in kWh.
- Carbon intensity is expressed in kg CO₂e per kWh.

Water consumption requires a separate methodology, such as a documented water-use-per-energy factor or a provider-specific water-footprint estimate.

It should not automatically be calculated from electricity consumption without explaining the assumptions.

See [Resource_Calculations.csv](Resource_Calculations.csv) for the figures and their status.
