> Generated from Conlatus project chat — Interview Orchestrator Architecture

# docs/interview-orchestrator.md

## Purpose

The **Interview Orchestrator** is the central intelligence layer of Conlatus.

Its responsibility is **not to perform AI tasks itself**, but to coordinate every component involved in an interview session.

Instead of allowing API routes to directly call Whisper, Llama, TTS, or the database, all interview-related operations must flow through the Interview Orchestrator.

This creates a single source of truth for interview execution, making the platform easier to maintain, extend, debug, and test.

---

# Core Philosophy

The Interview Orchestrator follows the **Conductor Pattern**.

Just as an orchestra conductor does not play every instrument but coordinates them, the Interview Orchestrator coordinates every subsystem involved in an interview.

```
                Candidate

                    │
                    ▼

         Interview Orchestrator
                    │
        ┌───────────┼────────────┐
        │           │            │
        ▼           ▼            ▼
   Speech-to-Text  Memory    Integrity Engine
        │           │            │
        ▼           ▼            ▼
     Transcript   Context     Cheat Signals
        │           │            │
        └───────────┼────────────┘
                    ▼
             Prompt Builder
                    │
                    ▼
             LLM (Groq/Llama)
                    │
                    ▼
             AI Response
                    │
                    ▼
          Text-to-Speech Engine
                    │
                    ▼
               Candidate
```

No service communicates directly with another service.

Every interaction flows through the Interview Orchestrator.

---

# Responsibilities

The Interview Orchestrator is responsible for:

- Managing interview lifecycle
- Receiving candidate responses
- Coordinating transcription
- Maintaining interview context
- Managing conversation history
- Injecting rubric information
- Calling the LLM
- Handling follow-up generation
- Coordinating TTS
- Persisting transcripts
- Recording interview metadata
- Triggering report generation
- Triggering integrity analysis
- Managing interview state

---

# Non Responsibilities

The Interview Orchestrator should **NOT**

- Perform transcription itself
- Generate prompts itself
- Score candidates directly
- Store data directly
- Perform face detection
- Perform report generation logic

Those belong to dedicated services.

The orchestrator only coordinates them.

---

# Internal Components

## Session Manager

Responsible for

- Session creation
- Session recovery
- Session expiration
- Candidate identity
- Interview state

---

## Context Manager

Maintains interview memory.

Stores

- Previous answers
- Current topic
- Follow-up history
- Conversation summary
- Question progression

This prevents the LLM from receiving the entire transcript every request.

Instead, it receives a compressed contextual memory.

---

## Prompt Builder

Constructs the final prompt sent to the LLM.

Combines

- System prompt
- HR rubric
- Current question
- Candidate answer
- Previous context
- Company instructions
- Interview rules

The LLM should never receive raw database objects.

Everything passes through the Prompt Builder.

---

## AI Gateway

Responsible for communicating with AI providers.

Examples

- Groq
- OpenAI
- Anthropic

The Interview Orchestrator never calls providers directly.

Instead

```
Interview Orchestrator
        │
        ▼
    AI Gateway
        │
        ▼
     Provider
```

This allows providers to be swapped without affecting business logic.

---

## Audio Manager

Coordinates

- Incoming microphone audio
- Speech-to-Text
- Text-to-Speech

Future responsibilities

- Streaming audio
- Voice interruption
- Silence detection

---

## Persistence Manager

Responsible for saving

- Transcript
- AI responses
- Timing metadata
- Session events
- Final report trigger

---

## Integrity Manager

Collects integrity signals.

Examples

- Tab switches
- Window blur
- Face detection
- Multiple faces
- Device information
- Companion app status
- Copy/paste attempts

These signals are attached to the interview timeline.

The orchestrator never decides whether cheating occurred.

It only records and forwards signals.

---

# Interview State Machine

Every interview exists in exactly one state.

```
CREATED

↓

WAITING_FOR_CANDIDATE

↓

INTRODUCTION

↓

QUESTION_PRESENTED

↓

LISTENING

↓

TRANSCRIBING

↓

UNDERSTANDING

↓

GENERATING_RESPONSE

↓

RESPONDING

↓

NEXT_QUESTION

↓

FINALIZING

↓

REPORT_GENERATION

↓

COMPLETED
```

Only the Interview Orchestrator may transition between states.

No API endpoint should mutate interview state directly.

---

# Typical Interview Flow

```
Candidate joins interview

↓

Create Session

↓

Load Role

↓

Load Rubric

↓

Generate Opening

↓

Speak Opening

↓

Present Question

↓

Receive Audio

↓

Speech-to-Text

↓

Update Context

↓

Build Prompt

↓

LLM Response

↓

Generate Follow-up

↓

Save Transcript

↓

Speak Response

↓

Repeat

↓

Generate Report

↓

Store Results

↓

End Session
```

---

# Event Flow

Every major action emits an event.

Example

```
InterviewStarted

QuestionPresented

CandidateAnswered

TranscriptionCompleted

ContextUpdated

PromptGenerated

LLMResponseGenerated

ResponseSpoken

IntegrityFlagRaised

InterviewCompleted

ReportGenerated
```

Future analytics can subscribe to these events without modifying interview logic.

---

# Future Plug-in Architecture

The orchestrator should allow modules to be attached without modifying existing logic.

Example

```
Interview Orchestrator

├── STT Module

├── TTS Module

├── Emotion Analysis Module

├── Eye Tracking Module

├── Integrity Engine

├── Translation Module

├── Sentiment Analysis

├── Adaptive Difficulty

├── Custom AI Interviewer

└── Analytics Module
```

Each module exposes a defined interface.

The orchestrator coordinates them.

---

# Design Principles

## Single Responsibility

Each service performs one job.

The Interview Orchestrator coordinates.

---

## Provider Agnostic

The system must support replacing

- Groq
- OpenAI
- Anthropic

without rewriting orchestration logic.

---

## Stateless Services

Individual services should remain stateless whenever possible.

Interview state lives inside the Session Manager.

---

## Event Driven

Business actions emit events.

Services react to events.

Avoid tightly coupled service-to-service communication.

---

## Extensible

New AI capabilities should be introduced by registering new modules rather than rewriting the orchestrator.

---

# Why This Architecture?

Without an Interview Orchestrator:

```
Frontend

├── Whisper

├── Llama

├── Database

├── Report Engine

├── Integrity

├── TTS

├── Rubric

└── Memory
```

Every component depends on every other component.

This quickly becomes difficult to maintain.

---

With an Interview Orchestrator:

```
Frontend

        │

        ▼

Interview Orchestrator

        │

 ┌──────┼──────┐

 ▼      ▼      ▼

 AI   Database Integrity

 ▼      ▼      ▼

  Independent Services
```

Every subsystem becomes independently testable, replaceable, and scalable.

The Interview Orchestrator becomes the backbone of the Conlatus interview pipeline.
