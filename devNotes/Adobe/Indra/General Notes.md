2/17/2026

What are Models?
- A **foundation model** is a **large-scale machine learning model** trained on **broad, diverse data**
	- General purpose
		- Requires huge amount of data
		- Multi source ingestion
		- deduplication, fitlering and safter cleaning
		- bias, tocxiicty and IP risk mitigation
	- lots of computing power
	- architecture design
		- **Decoder‑only transformers** (GPT‑style)
		- **Encoder‑only transformers** (BERT‑style)
		- **Encoder‑decoder transformers** (T5‑style)
		- **Diffusion models** (for image/video)
		- **Multimodal hybrids** (text + vision + audio)
- Types of foundational model
	- Large Language Models (LLMs) ← text-only
		- GPT
		- BERT
		- PaLM
		- LLaMa
	- Vision Models ← images
	- Audio/Speech Models ← audio
	- Multimodal Models ← text + image + audio + …
Coding Tools are not necessarily Foundation models
* They wrap a foundation model
	* Github Copilot
	* Claude Code
	* IDE agents
	* 
Inference
* Inference looks like:
	Receive raw text
	Tokenize it
	Convert tokens to embeddings
	Run forward pass through Transformer layers
	Produce probability distribution over next token
	Select one token
	Repeat until stopping condition
That loop is inference.
No gradients.
No backpropagation.
No weight updates.
Just forward passes.

Deployment (Sagemaker)
* Loading trained parameters
* Accepting requests
* Running forward passes
* Returning predictions
	No learning. No gradients. Just computation.
