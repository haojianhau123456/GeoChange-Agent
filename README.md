# GeoChange-Agent

GeoChange-Agent is an agent-based framework for remote sensing change interpretation. It combines context-aware change detection, expert-routed change captioning, and InternLM-S1-based tool coordination.

## Overview

Given two images of the same area and a user query, the framework detects, describes, and interprets changes with task-specific tools.

![GeoChange-Agent workflow](images/overview.png)

## Change Detection

Temporal difference fusion, Context-MoE, and spatial–structural refinement produce a semantic change map.

![Context-aware change detection network](images/change-detection.png)

## Change Captioning

Object–action routing builds expert-specific representations of visual changes. A gated dual-memory decoder combines change evidence with global scene context to generate captions.

![Expert-routed change captioning network](images/change-captioning.png)

## Agent Tools

The agent coordinates five tools: change detection, grounding, counting, captioning, and cause analysis.

![Examples of the five agent tools](images/agent-tools.png)

## Results

### Change Detection

**LEVIR-MCI.** Class-wise IoU and overall performance (%).

![Change detection benchmark on LEVIR-MCI](images/cd-levir-mci.png)

**WHU-CDC.** Class-wise IoU and overall performance (%).

![Change detection benchmark on WHU-CDC](images/cd-whu-cdc.png)

### Change Captioning

**LEVIR-MCI**

![Change captioning benchmark on LEVIR-MCI](images/cc-levir-mci.png)

**WHU-CDC**

![Change captioning benchmark on WHU-CDC](images/cc-whu-cdc.png)

### Agent Evaluation

Planning and tool selection on 400 queries from 100 LEVIR-MCI image pairs. All scores in this table are percentages.

![Agent planning and tool selection](images/agent-planning.png)

End-to-end evaluation comparing agent-selected and reference tool routing. BLEU-4 and CIDEr-D are captioning scores, area MAE is in percentage points (pp), and the other metrics are percentages.

![End-to-end agent and oracle routing results](images/agent-end-to-end.png)

## Code Availability

The source code will be released here.
