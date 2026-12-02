---
title: "Fine-Tuning LLMs for Fine-Grained Information Extraction in Low-Resource Settings: Coding Nested Career Records of Political Elites"
status: working
order: 1
authors:
  - Anh-Tu Ngo
pdf: "/files/papers/Ngo_FineTuning_Open_LLMs_Elite_Networks.pdf"
---

Recent advances in large language models (LLMs) offer new opportunities for political scientists to transform large text corpora into structured data. Nevertheless, many important questions in political science require fine-grained annotation – such as labeling every actor's identities, attributes, organizational affiliations, actions, events and relationships in a long document and placing each detail in the right entry of a nested record. Such annotations are costly to produce by hand and remain challenging even for powerful LLMs, creating a cycle of data scarcity: the lack of structured data motivates the creation of automated extraction tools, yet training these tools requires the very same scarce data. This paper introduces a codebook-to-JSON pipeline for structured information extraction (IE) in such low-resource settings – converting a codebook into a nested output template, hand-annotating a few hundred documents, augmenting them with synthetic examples, fine-tuning open LLMs, and evaluating their outputs. Applied to biographies of cabinet elites in Vietnam, Russia, and Cambodia, this pipeline produced a fine-tuned Mistral Small 3.2 (24B) that performs on par with Gemini 3.7 Flash and outperforms GPT 5.6 Luna and Sol, reliably extracting nested career records that enable the construction of elite networks. The pipeline offers a generalizable IE strategy for building structured political datasets from complex texts where labeled data is scarce.
