<h1 align="center">Richik Ghosh</h1>

<p align="center">
  <a href="https://www.linkedin.com/in/richik-ghosh-789225189/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:richik.ghosh@gwu.edu">Email</a> &nbsp; · &nbsp;
  <a href="https://drive.google.com/file/d/1YY01DxQvf6bmdi1gtmZT1odw_i5bhreG/view?usp=sharing">Résumé</a>
</p>

I’m a data scientist at **Ballard Spahr**, where I build recommendation systems and tools that summarize legal work. I earned my MS in Data Science at **George Washington University**.

Two songs can share a tempo and feel nothing alike. That’s what draws me to **retrieval and recommendation**. How do you teach a model which similarities matter to the person searching?

## Selected projects

### [Finding images from captions](https://github.com/Richik-main/Image_Captioning_FLickr32k)

We mapped captions and images into a shared 512-dimensional space using BERT and a Vision Transformer. Our baseline encodes each input separately. A second version adds cross-attention in both directions.

[Baseline](https://github.com/Richik-main/Image_Captioning_FLickr32k/blob/main/main.py) · [Cross-attention training loop](https://github.com/Richik-main/Image_Captioning_FLickr32k/blob/main/training/trainerca.py#L105-L130)

### [Answering questions about research papers](https://github.com/Richik-main/RAG_for_llm)

How does trained rank pruning work? To answer questions like this, I split research papers into overlapping passages, embedded them with MiniLM, and used Pinecone to find context for a language model.

[PDF parsing](https://github.com/Richik-main/RAG_for_llm/blob/main/paper_parser.py#L8-L48) · [Retrieval and generation](https://github.com/Richik-main/RAG_for_llm/blob/main/paper_parser.py#L193-L218)

### [Recommending music from a playlist](https://github.com/Richik-main/music-recommendation-system)

Pick a few songs and the app suggests ten more. We used features like energy, danceability, and tempo to represent a playlist, then built a Flask app where listeners can rate the recommendations.

[Playlist features](https://github.com/Richik-main/music-recommendation-system/blob/main/app.py#L35-L57) · [Flask routes](https://github.com/Richik-main/music-recommendation-system/blob/main/app.py#L76-L106)

## What I work with

**Modeling**  ·  Python, PyTorch, scikit-learn, Hugging Face Transformers  
**Data and applications**  ·  SQL, Microsoft Fabric, Azure, Flask, Docker

---

I’m open to collaborating on **multimodal search** and **LLM evaluation**. [Get in touch](mailto:richik.ghosh@gwu.edu) if you’re working on either.
