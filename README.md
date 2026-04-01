# Credentials

All credentials have been removed from this workflow.

To run it, configure your own:
- Google Drive OAuth
- OpenAI / OpenRouter API key
- Qdrant API key
- Gemini key
# Workflow 1 — CV Generator

## Overview

The CV Generator workflow creates a synthetic dataset of realistic fake candidate profiles and transforms them into structured, PDF-ready CVs.

This workflow is responsible for generating the dataset used later in the RAG pipeline and chat interface. It ensures diversity across roles, seniority levels, locations, skills, and education backgrounds, making the dataset useful for testing search and retrieval.

---

## Goal

Generate 25–30 unique, realistic CVs in PDF format.

Each CV includes:

- Full name and contact details  
- Job title and professional summary  
- Skills and languages  
- Work experience  
- Education  
- Certifications  
- Profile image (generated or placeholder)  
- Structured layout for PDF rendering  

---
## Input

The workflow is designed to generate CVs individually based on a provided input index.

- The user provides a number between **1 and 30**
- Each number corresponds to a unique predefined candidate profile (e.g., `candidate_01`, `candidate_02`, etc.)
- The workflow generates the CV for that specific candidate only

This approach was implemented due to free-tier API limitations, which prevented generating all CVs in a single run. By generating CVs one by one, the system remains stable and fully functional within those constraints.
 
## Workflow Steps

### 1. Candidate Profile Setup
Each CV is generated from a predefined candidate profile details that is built using a rotating index.

This means that for every new CV, the workflow automatically varies key attributes to ensure diversity across the dataset, while still keeping profiles realistic and consistent.

For each candidate, the following attributes are defined:

- Role (e.g., Software Engineer, Data Scientist, AI Automation Engineer)  
- Seniority level (Junior, Mid-level, Senior)  
- Location  
- Spoken languages  
- Relevant skills for the selected role  
- Preferred university  
- Estimated years of experience  

This approach guarantees that the dataset contains a balanced mix of profiles, making it more useful for testing search and retrieval in later stages.

### 2. LLM-Based CV Content Generation

An LLM (gemini) is used to generate the full CV content in structured JSON format.

While the initial candidate profile defines key attributes (such as role, skills, and seniority), the LLM enriches this data by generating realistic and detailed content for each section of the CV.

The generated structure includes:

- Personal information  
- Title and professional summary  
- Skills (expanded and contextualized)  
- Languages  
- Work experience (companies, roles, responsibilities)  
- Education  
- Certifications  

The LLM adds value by:

- Creating natural, human-like descriptions instead of templated text  
- Expanding predefined attributes into detailed work experience and summaries  
- Ensuring coherence between different sections (skills matching experience)  
- Making each CV unique and realistic  

Using structured output makes the pipeline more reliable than free-form text generation, while still benefiting from the creativity and contextual understanding of the LLM.
---

### 3. Output Cleaning & Validation

#### Data Processing & Rendering Steps

Validation & Normalization

This step processes the raw response returned by the LLM and ensures it is usable and consistent.

Its responsibilities include:

- Extracting the generated text from the LLM response  
- Removing unwanted formatting (e.g., markdown code blocks)  
- Parsing the output into valid JSON  
- Handling errors if the response is malformed  

It also normalizes the candidate structure by:

- Ensuring all expected fields exist (skills, languages, experience)  
- Converting fields into consistent formats (e.g., arrays instead of strings)  

Additionally, it enriches the candidate with useful metadata:

- Adds simple tags (Python, n8n, AWS, UPC) for easier filtering  
- Generates a clean file name for storing the CV  


---

#### Profile Image Extraction

This step processes the response from the image generation API.

Since image APIs can return data in different formats, this step:

- Extracts the image from the response (if available)  
- Supports multiple response formats (string or structured objects)  
- Converts the image into a base64 format usable in HTML  

If no image is found, it safely returns a null value, allowing the workflow to continue without breaking.

---

#### HTML CV Rendering

This step transforms the structured candidate data into a fully designed HTML CV.

It:

- Injects candidate data into a styled HTML template  
- Organizes content into sections:
  - Header (name, title, contact info, photo)  
  - Professional summary  
  - Skills and languages  
  - Work experience  
  - Education  
  - Certifications  

It also:

- Dynamically builds lists (experience, education)  
- Renders skills and languages as visual tags  
- Includes either a generated profile image or a fallback placeholder  

The output of this step is a complete HTML document, which is then converted into a PDF in the next stage.

---

#### Why These Steps Matter

Together, these steps:

- Make LLM output reliable and production-ready  
- Handle inconsistencies and edge cases  
- Convert raw AI-generated data into a polished, user-friendly CV  

---

### 4. Optional Profile Image Generation

The workflow includes a step to generate AI profile images however it is not connected to the workflow at this point.

Due to free-tier API limitations, this step could not be fully tested.  
If no image is generated, a placeholder image is used instead.

This ensures the workflow remains functional since the image generation was not supported by gemini or penrouter with free tier.

---

### 6. PDF Conversion

The final HTML is sent to a PDF conversion service to generate the final CV files.

These PDFs are used as input for the RAG and chat workflows.

---


## Output

The workflow produces a realistic, structured CV in PDF format for the selected candidate.

Each generated CV is consistent, well-formatted, and ready to be used as part of the AI-powered screening system. While the full dataset consists of multiple candidates, CVs are generated individually to ensure reliability and compatibility with API limits.
---



## Technical Highlight & Challenges

One of the most interesting and challenging aspects of this task was working within the limitations of free-tier AI APIs while still trying to build a reliable and high-quality generation pipeline.

### Working Under Constraints

The biggest constraint was the limited number of requests and experiments allowed by the free tier. This significantly impacted the iteration process, especially when:

- refining prompts for the LLM  
- improving the structure and realism of generated CVs  
- testing consistency across multiple candidates  

Because of these limits, I had to be very deliberate with each change, often designing prompts and logic carefully before running them, rather than relying on rapid trial-and-error.

### Cv generation Trade-off

A specific technical challenge was profile batch cv generation.

Generating 25 CVs together exceeded the free-tier limits. To work around this, I adapted the workflow to generate CVs **one by one**, ensuring the pipeline remains functional even under strict API constraints.


### What I’m Most Proud Of

What I’m particularly proud of is how the pipeline balances **structure and creativity**.

Instead of generating CVs as plain text, I designed the workflow to:

- start from structured candidate profiles  
- use the LLM to enrich and humanize the data  
- validate and normalize outputs to ensure consistency  
- transform the result into a polished, production-like document  

This approach makes the system both **reliable** (through structure and validation) and **realistic** (through LLM-generated content). It also means that you can create 
CVs based on predifcined fields and skills, which indicates that the whole pipeline is controllable and robust for any candidate CV generation.

More importantly, the workflow is designed to be **resilient**:

- it continues working even when certain components (like image generation) fail  
- it produces consistent outputs despite variability in LLM responses  
- it can be easily extended or scaled with better API access  

Overall, this part of the project reflects my focus on building systems that are not only functional, but also adaptable and robust under real-world constraints.


## Workflow 2 — RAG Pipeline & Chat Interface

### Overview

The second workflow builds on the generated CV dataset to create a fully functional retrieval-augmented generation (RAG) system. This allows users to ask natural language questions about the candidates and receive accurate, context-aware answers based solely on the CV content.

This workflow processes all generated PDF CVs, stores their embeddings in a vector database, and connects a chat interface that retrieves relevant information when users ask questions.

---


### Workflow Steps

#### 1. PDF Processing & Text Extraction

The workflow begins by reading all generated CVs from google drive and downlading them. Each PDF is:
- Located by filename 
- Processed to extract raw text content using a PDF extraction node
- Associated with metadata (text) for traceability

This step produces a structured dataset where each CV is represented as a text document with corresponding metadata.

---

#### 2. Embedding Generation & Vector Storage

Once the text content is extracted, the workflow generates embeddings for each CV and stores them in a vector database for semantic search.

##### Embedding Model Selection Challenge

One of the key technical challenges I faced was choosing the right embedding model.

Initially, I attempted to use **Gemini embeddings** through Google AI Studio, as I was already using Gemini for CV generation. However, I encountered a significant issue:

- The vector database required specifying embedding dimensions upfront
- Gemini embeddings had a different dimensionality than what the vector store expected by default
- Adjusting dimensions led to compatibility errors and inconsistent retrieval quality

After testing several alternatives, I switched to **OpenAI embeddings** for the following reasons:

- **Free tier availability**: OpenAI's free tier provided sufficient quota for embedding 25–30 CVs, allowing me to test and validate the pipeline without cost barriers
- **Reliable performance**: The embeddings produced high-quality semantic matches for candidate search queries

This decision allowed me to focus on building the retrieval logic rather than troubleshooting embedding compatibility issues.

##### Vector Database Setup

The workflow:
- Generates embeddings for each CV using OpenAI's embedding model
- Stores each embedding alongside:
  - The original CV text content
  - Metadata (candidate name, filename, role)
  - A unique ID for retrieval
- Creates a searchable vector index that enables semantic similarity queries

---



##  Chat Workflow (n8n)

### Overview

This workflow implements the **chat interface** of the AI-powered CV screener using a **Retrieval-Augmented Generation (RAG)** approach.

It allows users to ask natural language questions about candidates, and returns answers based strictly on the indexed CV data stored in a vector database.

---

### Workflow Components

The workflow consists of four main nodes:

1. **When chat message received** (Trigger)
2. **AI Agent** (LLM reasoning engine)
3. **OpenAI Chat Model**
4. **Qdrant Vector Store + OpenAI Embeddings**

---

### How It Works

#### 1. Chat Trigger

- The workflow starts when a user sends a message
- The query is passed directly to the AI Agent

---

#### 2. AI Agent (Core Logic)

The AI Agent is responsible for:

- Understanding the user query  
- Deciding when to retrieve external data  
- Calling the vector search tool (Qdrant)  
- Generating the final response  

It is connected to:
- A chat model (OpenAI) for reasoning  
- A tool (Qdrant vector store) for retrieval  

---

#### 3. Embedding Generation

- The user query is converted into a vector using OpenAI Embeddings
- This enables semantic search (meaning-based, not keyword-based)

---

#### 4. Vector Search (Qdrant)

- The embedding is sent to the Qdrant Vector Store
- Qdrant retrieves the most relevant CV documents ( That we added in the previous steps to the db)
- Results include:
  - Candidate text data  
 

---

#### 5. Response Generation (RAG)

- Retrieved CV data is passed back to the AI Agent  
- The LLM generates an answer using only this context  

 This ensures:
- Accurate answers  
- No hallucination  
- Grounded responses  


---



## Technical Challenges
### Controlling Hallucinations

One challenge was ensuring the LLM:

- Does not generate unsupported answers  
- Uses only retrieved CV context  

 **Solution:**
- Strict RAG design  
- Controlled  and finetuned prompt structure  
- Reliance on retrieved documents only  


## What I’m Most Proud Of

### 1. Building a Full RAG System Inside n8n

I successfully implemented a complete Retrieval-Augmented Generation pipeline using n8n, combining:

- LLM reasoning  
- Semantic search  
- External knowledge retrieval  

This demonstrates practical AI system design beyond simple prompt usage.

---


### 2. Reliable & Grounded Responses

The system consistently produces:

- Context-aware answers  
- No hallucinations  
- Clear mapping between query and CV data  

This makes the solution trustworthy and production-oriented.

---

### 3. Working Under Real Constraints

Despite free-tier limitations, I designed the system to be:

- Stable  
- Efficient  
- Fully functional  


---
