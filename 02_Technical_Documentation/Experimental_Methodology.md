[← Back to archive overview](../README.md)

# Experimental Methodology

## 3.4 Stage Three — Tracking environmental consumption

One of the most challenging parts of the project was determining how to document the environmental resources involved in AI generation.

Initially, I explored whether a local JavaScript workflow could connect to ChatGPT or another AI service and automatically record the computational resources consumed during generation.

I also investigated CodeCarbon as a potential tracking tool.

### CodeCarbon

CodeCarbon is an open-source tool designed to estimate carbon emissions associated with computational activity.

It can monitor aspects of computing activity, including energy consumption, and estimate associated carbon emissions.

However, there is an important technical limitation.

CodeCarbon is most useful when the researcher can monitor the computing environment in which the workload is running. When using a hosted AI service, such as an online video-generation platform, the actual inference workload usually runs on remote infrastructure.

A local monitoring tool cannot directly measure the electricity consumed by Google's remote GPU servers simply because a user submits a generation request through a browser.

This distinction became an important part of the project's methodology.

### Measured versus estimated data

I established two different categories for documenting environmental impact.

| Category | Meaning |
|---|---|
| **Measured** | Directly recorded from an accessible system or instrument |
| **Estimated** | Calculated using external data, assumptions or published averages |

For this project, the distinction is essential. For example:

- Local computer electricity consumption could potentially be measured.
- The remote energy consumed by Google Flow cannot be directly established from the local browser.
- Water consumption associated with remote data-centre cooling cannot be directly measured by the experimenter.
- Carbon emissions require an energy estimate and an appropriate carbon-intensity factor.

Therefore, a resource estimate must not be presented as a direct measurement of Google's infrastructure.

### Why the methodology changed

The initial plan involved building a local JavaScript application that would upload audio, call an AI service and automatically record consumption.

However, this introduced several complications:

1. Different AI services have different APIs and access restrictions.
2. A browser-based request does not expose the remote GPU's actual energy consumption.
3. Video-generation services may not expose per-request energy or water information.
4. A local tracking tool cannot independently verify the full environmental footprint of a hosted AI model.

The project therefore moved towards a simpler experimental documentation method.

Rather than attempting to claim access to unavailable infrastructure data, the work would record the generation process and use clearly labelled estimates where appropriate.



## Technical Limitations and Critical Reflection

The project encountered several important limitations.

### 6.1 Limited access to remote computing data

The most significant technical limitation was the inability to directly measure the energy consumption of Google's remote video-generation infrastructure.

The local computer does not have access to the complete resource consumption of the hosted AI model.

This means that any estimate must be clearly separated from direct measurement.

### 6.2 Lack of transparent provider-level information

AI platforms do not necessarily publish energy and water consumption for each individual generation request.

Without provider-specific information, it is difficult to calculate a precise environmental footprint for a particular video.

### 6.3 Difficulty comparing AI generation processes

Different AI models and platforms use different architectures, hardware configurations and computational processes.

A comparison between platforms would require consistent system boundaries and comparable measurements.

This project does not claim to establish a universal environmental cost for AI-generated video.

### 6.4 The difference between an image and its infrastructure

The final video is visually compact and can be downloaded quickly.

However, the speed and simplicity of the user experience conceal the larger infrastructure behind AI generation.

This gap between the visible output and invisible production process became one of the most important artistic findings of the project.
