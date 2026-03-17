## Overview
The purpose of the ingestion pipeline is to transform official, verified Orbital documentation into a structured vector knowledge base that can be reliably queried by the Retrieval-Augmented Generation (RAG) pipeline.

The ingestion pipeline proceeds through the following stages:
1. Collect relevant Orbital documentation
1. Group documents into namespaces
1. Parse Markdown into plaintext
1. Normalize formatting
1. Chunk documents into overlapping segments
1. Generate vector embeddings
1. Upsert vectors into the Pinecone database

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
Purpose: Recurring clarifications or answers to questions not covered in other Orbital documents  
Files:
* `faq.md`

## Embeddings
Chunked text are embedded and stored in a vector database.

Each vector includes:
* `file`: Markdown filename
* `namespace`: Orbital domain
* `batch`: batch index
* `text`: original chunked text
* `url`: reference link to official documentation

## Adding New Documents to the Knowledge Base

When official Orbital documentation is updated or new verified documents become available, they should be parsed and indexed so the RAG system can retrieve the updated knowledge base.

### Workflow for adding New Documents:
1. Add the new official document (in PDF format) into an appropriate namespace folder under the /docs directory
2. Verify that it belongs to the correct namespace based on its content domain
3. Parse the document into plaintext using `npm run faq:parse-docs`
4. Review the parsed output and convert into .md file
5. Run `npm run faq:index-docs` to chunk, embed, and upsert the updated and existing documents into the Pinecone vector database
