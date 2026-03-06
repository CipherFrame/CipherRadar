# CipherRadar

BeaconScope for blue-team-first analysis of Cobalt Strike artifacts, traffic, and beacon evidence.

## Overview

CipherRadar is a unified analysis console for Cobalt Strike artifacts across files, memory-derived material, network traffic, and extracted metadata. The product is designed for defenders who need to turn one suspicious sample or one weird traffic pattern into a coherent understanding of beacon behavior, operator activity, and hunt-ready indicators.

The repo name reflects detection, tracking, and situational awareness while matching the established `Cipher...` convention.

## Problem It Solves

Cobalt Strike analysis frequently turns into a fragmented workflow across small scripts, packet inspection, notes, and manual correlation. CipherRadar consolidates those paths into a single investigation surface so analysts can pivot between config data, traffic, metadata, process dumps, and timeline reconstruction without rebuilding context by hand.

## Target Tooling

- `1768.py`
- `cs-extract-key.py`
- `cs-decrypt-metadata.py`
- `cs-parse-traffic.py`
- `cs-analyze-processdump.py`
- optional PCAP and HTTP log adapters

## Core Workflows

- Ingest a beacon sample, PCAP, process dump, proxy logs, or extracted metadata.
- Decode beacon configuration, metadata, sleep and jitter, URIs, headers, kill dates, and available crypto material.
- Reconstruct operator activity and communications from decrypted traffic.
- Surface hunt-ready outputs including domains, URIs, user agents, cookies, patterns, and detection ideas.
- Provide an extensible plugin path for Sliver, Mythic, Havoc, and Brute Ratel once the Cobalt Strike workflow is mature.

## Key Features

- One workflow for file, memory, and network evidence
- Timeline reconstruction from decrypted or inferred traffic
- Structured export for detections and environment-wide hunting
- Analyst-readable narratives for incident leadership and responders
- Plugin architecture for future C2 frameworks

## Example Use Cases

- Confirm whether a compromised host contains Cobalt Strike artifacts.
- Decode suspicious proxy traffic into beacon metadata or behavior.
- Turn one known beacon into hunt pivots across the environment.
- Give SOC analysts a more guided experience than a loose script pile.
- Produce a defensible narrative of operator behavior for an incident lead.

## Proposed Architecture

```text
Evidence intake
  -> artifact-specific adapters
  -> normalized beacon evidence model
  -> traffic and timeline reconstruction
  -> detection and reporting exports
```

## Initial Deliverables

- Intake adapters for files, dumps, and traffic
- Normalized config and metadata extraction
- Timeline and communication reconstruction
- Hunt export package for proxy or SIEM workflows
- Plugin model for additional C2 frameworks

## Roadmap

1. Build the Cobalt Strike adapter layer and evidence model.
2. Add cross-source pivots between config, metadata, and traffic.
3. Introduce timeline reconstruction and reporting views.
4. Generalize the plugin framework for adjacent C2 ecosystems.

## Status

Scaffold repository for the initial product definition and implementation planning.
