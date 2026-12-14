---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a computational biologist using machine learning to decipher how gene regulation is encoded in our genomes. I have also worked on variant effect and complex disease risk prediction.

Currently, I am a postdoc with [Anshul Kundaje](https://kundajelab.github.io/) at Stanford, where I build model atlases to read and reprogram gene regulation. Previously, I did my PhD with [Charles Danko](https://www.dankolab.org/) at Cornell.

During my PhD, I developed CLIPNET ([paper](https://www.biorxiv.org/content/10.1101/2024.03.13.583868v4) \| [code](https://github.com/Danko-Lab/clipnet)), a deep learning model that predicts transcription initiation from DNA sequence at single-nucleotide resolution. Interpreting CLIPNET revealed a complex regulatory syntax governing how core promoter and transcriptional activator motifs work together to control when and where transcription begins; this work was published in *Nature Genetics*. At Stanford, I have scaled this approach into procap-atlas ([paper](https://www.biorxiv.org/content/10.64898/2026.10.29.762743v1) \| [code](https://github.com/kundajelab/procap-atlas)), a collection of efficient, interpretable deep learning models trained on over 200 PRO-cap experiments spanning all major human organs and many cancer types to map the sequence determinants of transcription initiation across diverse cellular contexts.

Beyond transcription initiation, I have worked on improving variant effect prediction by [training deep learning models on personalized genomic sequences](https://www.biorxiv.org/content/10.1101/2024.10.15.618510) and contributed to functional genomics studies identifying disease-driving variants in juvenile idiopathic arthritis across [monocytes/macrophages](https://www.biorxiv.org/content/10.1101/2024.08.19.608312) and [CD4+ T cells](https://doi.org/10.1016/j.xhgg.2026.100619).

I am passionate about open-source software, especially reviving and optimizing useful tools that have become unmaintained or difficult to run. For example, pydreg ([paper](https://www.biorxiv.org/content/10.64898/2026.09.06.745329v1) \| [code](https://github.com/adamyhe/pydreg)) is a modern Python reimplementation of dREG that runs ~6.1x faster with ~9.6x lower peak memory; this work was supported by a Hidden Science Competition award from the Astera Institute. Other tools include [scprism](https://github.com/adamyhe/scprism), a fast Python port of BayesPrism and InstaPrism for Bayesian cell-type deconvolution and tumor-program embedding; [LDetect-lite](https://github.com/adamyhe/LDetect-lite), a numerically equivalent, 60x faster reimplementation of LDetect; and [gkmsvm-lite](https://github.com/adamyhe/gkmsvm-lite), a GPU-accelerated Python implementation of gapped k-mer SVMs. You can find more of my software on my [portfolio](/portfolio/) page.
