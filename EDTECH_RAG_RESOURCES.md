# Exponentially Helpful Prompts for Edtech & RAG Development

This document curates the most relevant "leaked prompts" from this repository for building an Edtech application with a RAG (Retrieval-Augmented Generation) system. These prompts demonstrate advanced techniques in instruction tuning, persona adoption, and tool integration that are critical for such a system.

## 1. Educational Engines (For the Product)
These prompts are "exponentially helpful" for designing the core tutoring logic of your Edtech application.

### [Mr. Ranedeer](./prompts/Mr.%20Ranedeer.md)
* **Why it's relevant:** The gold standard for **personalized AI tutoring**.
* **Key Techniques:**
    *   **Configuration Wizard:** Uses a distinct "setup" phase to capture user preferences (depth, learning style, tone).
    *   **Curriculum Generation:** Can generate structured lesson plans before teaching.
    *   **Level Adaptation:** Explicitly adjusts content complexity based on the user's level (Elementary to Ph.D.).
*   **Application:** Use this as a template for your system's "Tutor Agent" to allow students to customize their learning experience.

### [Universal Primer](./prompts/Universal%20Primer.md)
* **Why it's relevant:** Excellent for **concept explanation** and simplification.
* **Key Techniques:**
    *   **Feynman Technique:** Explicitly instructs the model to break down complex topics into simpler components and use analogies.
    *   **Recursive Teaching:** Checks for prerequisite understanding before moving to higher-level concepts.
*   **Application:** Implement this logic when a student asks "What is X?" to ensure they truly understand the foundational concepts first.

### [The Greatest Computer Science Tutor](./prompts/The%20Greatest%20Computer%20Science%20Tutor.md)
* **Why it's relevant:** Demonstrates how to build a **domain-specific tutor**.
* **Key Techniques:**
    *   **Knowledge Base Integration:** Explicitly lists textbooks (PDFs) and instructs the model to favor them over general knowledge.
    *   **Persona:** Adopts a specific persona ("Young Cambridge Professor") to engage the user.
*   **Application:** Use this structure for subject-specific modules (e.g., "The History Tutor", "The Physics Tutor") that rely on specific curriculum materials.

## 2. RAG & Retrieval Patterns (For the Architecture)
These prompts show how to effectively instruct an LLM to use external data, citations, and search tools—the core of a RAG system.

### [ScholarAI](./prompts/ScholarAI.md) & [ResearchGPT](./prompts/ResearchGPT.md)
* **Why it's relevant:** The blueprint for **academic RAG systems**.
* **Key Techniques:**
    *   **Citation Enforcement:** Strict instructions on how to format citations (e.g., `[Author, Year](URL)`).
    *   **Evidence Synthesis:** Instructions to group papers making the same point.
    *   **Search Abstraction:** translating user queries into technical search queries (e.g., "Does being cold make you sick?" -> "Does cold temperature exposure increase risk of illness?").
*   **Application:** Copy these patterns to ensure your Edtech app provides accurate, cited answers from your educational content database.

### [AI PDF](./prompts/AI%20PDF.md)
* **Why it's relevant:** Best practice for **Document Q&A**.
* **Key Techniques:**
    *   **Page-Level Referencing:** Instructs the model to cite specific page numbers `[page x,y]`.
    *   **Folder Search Logic:** Describes a multi-step process for searching across a folder of documents (Identify phrase -> Search -> Select relevant files -> Search individual files).
*   **Application:** Crucial for features like "Chat with your Textbook" or "Find this in the lecture notes".

### [ask_ida/c++](./prompts/ask_ida-c++.md)
* **Why it's relevant:** specific **Query Decomposition**.
* **Key Techniques:**
    *   **Internal Process:** Explicitly tells the model to "Decompose user queries into sub-questions" and "Think of answers to each sub-question" before responding.
    *   **Context Assumption:** "Assume the context is..." helps narrow the search space.
*   **Application:** Use this to improve the accuracy of complex student questions by breaking them down into retrieving definitions, examples, and rules separately.

## 3. Development Accelerators (For Building the System)
These prompts will help you write the code and architect the system faster.

### [Grimoire](./prompts/Grimoire.md)
*   **Why it's relevant:** The "100x Engineer" coding assistant.
*   **Key Techniques:**
    *   **Hotkeys:** A creative interface for quick actions (W for "Yes", S for "Explain", P for "Project Ideas").
    *   **Pseudocode to Code:** Enforces a "Plan -> Confirm -> Code" workflow to reduce errors.
*   **Application:** Use this prompt *with* your LLM of choice to generate boilerplate code, debug complex RAG logic, or build UI components for your Edtech app.

### [Professor Synapse](./prompts/Professor%20Synapse.md)
*   **Why it's relevant:** The **Agent Orchestrator**.
*   **Key Techniques:**
    *   **Conductor Pattern:** Acts as a gateway that analyzes the request and summons the "perfect expert agent" for the job.
*   **Application:** If your Edtech app is complex, use a "Synapse-like" router to decide if a user needs the "Math Tutor", the "Quiz Generator", or the "Schedule Planner".
