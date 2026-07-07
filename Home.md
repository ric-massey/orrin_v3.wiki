# Orrin Wiki

Orrin is an experimental symbolic-first cognitive runtime: a long-running Python agent with persistent goals, memory, control signals, host telemetry, metacognition, and an optional LLM tool layer.

It is designed to make agent behavior inspectable over time: what it attends to, what goals it pursues, how memory changes, how control signals bias action selection, and how the runtime responds to the machine it runs on.

> Orrin is a research prototype, not production software and not a claim of sentience. Cognitive terms in this wiki refer to engineering mechanisms: memory, goals, attention, control signals, runtime state, and action selection.

## Start Here

- [What is Orrin?](What_is_Orrin)
- [The Cognitive Loop](The_Cognitive_Loop)
- [Quick Navigation Guide](Quick_Navigation_Guide)
- [Glossary](Glossary)
- [FAQ](FAQ)

## Core Architecture

- [Workspace and Ignition](Workspace_and_Ignition)
- [Thinking and Action Selection](Thinking_Action_Selection)
- [Action Selection and Bandit](Action_Selection_and_Bandit)
- [Learning and Adaptation](Learning_and_Adaptation)

## Subsystems

- [Memory System](Memory_System)
- [Control Signals](Control_Signals)
- [Symbolic Reasoning](Symbolic_Reasoning)
- [Goals Daemon](Goals_Daemon_Subsystem)
- [Peers](Peers)
- [Host Coupling](Host_Coupling)

## Running and Operating Orrin

- [Configuration Reference](Configuration_Reference)
- [Running with Docker](Running_with_Docker)
- [Remote Access Tunneling](Remote_Access_Tunneling)
- [Backend Telemetry](Backend_Telemetry)
- [Benchmarks and Verification](Benchmarks_and_Verification)
- [Debugging Memory Issues](Debugging_Memory_Issues)

## Development

- [Cognition Module](Cognition_Module)
- [Control Signals Module](Control_Signals_Module)
- [Writing a Custom Cognitive Function](Writing_Custom_Cognitive_Function)
- [Extending Symbolic Operations](Extending_Symbolic_Operations)
- [Adding a Custom Peer](Adding_Custom_Peer)