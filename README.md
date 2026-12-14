<p align="center">
  <img src="./neighbors.png" width="100%" alt="Richik Ghosh, Data Scientist">
</p>

<p align="center">
  <strong>I turn messy data and scattered information into systems people can use.</strong><br>
  I build and evaluate LLM agents and multimodal retrieval systems.<br>
  I’ve co-authored three peer-reviewed papers on deep learning for medical imaging.
</p>

<p align="center">
  MS in Data Science · George Washington University
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/richik-ghosh-789225189/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://www.researchgate.net/profile/Richik-Ghosh-2/research">ResearchGate</a> &nbsp; · &nbsp;
  <a href="mailto:richik.ghosh@gwu.edu">Email</a> &nbsp; · &nbsp;
  <a href="https://drive.google.com/file/d/14Qqa-NlBpIJIMyBggfE6Fj2B9EE8p7jk/view?usp=drive_link">Résumé</a>
</p>

## Selected projects

<p align="center">
  <a href="https://github.com/abhradeepd/NLP-Final-Project-Group-5/tree/main/Richik-Ghosh-Individual-Project"><img src="./quora.png" width="250" alt="Quora Question Pairs | Detect duplicate questions | BERT  ·  93.28% macro F1"></a>
  <a href="https://github.com/Richik-main/Image_Captioning_FLickr32k"><img src="./vision.png" width="250" alt="Image retrieval | Find photos from a caption | BERT  +  ViT"></a>
  <a href="https://github.com/Richik-main/RAG_for_llm"><img src="./papers.png" width="250" alt="Paper search | Ask questions about PDFs | MiniLM  +  Pinecone"></a>
</p>

<details>
<summary>Project results and code</summary>

- **[Quora Question Pairs](https://github.com/abhradeepd/NLP-Final-Project-Group-5/tree/main/Richik-Ghosh-Individual-Project)** · On a [team project](https://github.com/abhradeepd/NLP-Final-Project-Group-5) with 404,290 question pairs, I compared a BERT cross-encoder with a Siamese SBERT model. The cross-encoder scored 93.28% macro F1 versus 89.68% for SBERT with dynamic masking, at a higher computational cost.
- **Image retrieval** · On Flickr30k, our [baseline](https://github.com/Richik-main/Image_Captioning_FLickr32k/blob/main/main.py) retrieved images more reliably than the model with [bidirectional cross-attention](https://github.com/Richik-main/Image_Captioning_FLickr32k/blob/main/training/trainerca.py#L105-L130). We reached 78% Recall@5. Abstract concepts and small visual differences were particularly challenging.
- **Paper search** · I built a retrieval-augmented generation (RAG) pipeline that [splits PDFs into passages](https://github.com/Richik-main/RAG_for_llm/blob/main/paper_parser.py#L8-L75), embeds them with MiniLM, and [retrieves relevant passages](https://github.com/Richik-main/RAG_for_llm/blob/main/paper_parser.py#L193-L218) with Pinecone to help a language model answer questions.
- **[Music discovery](https://github.com/Richik-main/music-recommendation-system)** · [Playlist features](https://github.com/Richik-main/music-recommendation-system/blob/main/app.py#L35-L57) · [Flask routes](https://github.com/Richik-main/music-recommendation-system/blob/main/app.py#L76-L106)

</details>

## Research and industry

- **Medical imaging** · I co-authored three papers on detecting tumors in tissue images and estimating skeletal maturity from X-rays. [Publications](https://www.researchgate.net/profile/Richik-Ghosh-2/research)
- **Financial NLP** · At George Washington University, I used transformers to track how companies changed their risk disclosures from year to year across roughly 1 TB of SEC filings.
- **Applied AI** · At Ballard Spahr, I build and evaluate LLM agents that summarize attorneys’ experience. Previously, I used LLaMA to tag articles at AARP and deployed a demand forecasting model at KPMG.

**Tools** &nbsp; `Python` `SQL` `PyTorch` `PySpark` `MLflow` `Azure` `AWS` `Docker`

I’m interested in how to test whether an LLM’s answer is supported by the evidence it retrieves. If you’re working on **LLM evaluation** or **multimodal search**, [let’s talk](mailto:richik.ghosh@gwu.edu).
