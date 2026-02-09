## Overview
The purpose of the ingestion pipeline is to transform official, verified Orbital documentation into a structured vector knowledge base that can be reliably queried by the Retrieval-Augmented Generation (RAG) pipeline.

## Namespace Design
The Orbital knowledge base is divided into four explicit namespaces, each corresponding to a major category of Orbital information:

### 1. Core Programme
Purpose: Programme structure, eligibility, grading philosophy  
Files:
* `programme-structure.md`
* `levels-of-achievement.md`
* `mentorship.md`
* `programme-overview-25.md`

### 2. Assessment & Milestones
Purpose: Submission requirements and evaluation criteria

### 3. Timeline & Events
Purpose: Temporal information and scheduling
Files:
* `calendar.md`

### 4. Frequently Asked Questions
Purpose: Recurring clarifications and common misconceptions
Files:
* `faq.md`