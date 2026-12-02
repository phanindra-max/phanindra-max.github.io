---
layout: page
permalink: /projects/laiser/
title: LAiSER
description: Open-source framework that links skills in job postings and syllabi to national taxonomies, with every match traceable to its source
importance: 1
category: research
related_publications: false
---

Job postings, course syllabi, and credential descriptions describe skills in their own words, so the same ability can appear under many names. That makes it hard to count which skills employers ask for, or to check whether a course teaches what jobs require. LAiSER reads such documents and links each skill they mention to its entry in a taxonomy, so that researchers can compare them on common terms.

The accompanying paper is under review at the _Journal of Open Source Software_.

## Design

- **Extraction.** A language model reads the whole document, because the meaning of a skill term often depends on its context. LAiSER supports hosted APIs, vLLM on GPUs, and Transformers or llama.cpp on ordinary machines.
- **Alignment.** Each extracted phrase is embedded and compared with every entry in a FAISS index of about 27,000 skills. A match is kept only if its similarity clears a threshold, so a phrase with no good match is dropped rather than mismatched.
- **Traceability.** Every match records its taxonomy source, link, and similarity score, so users can check it.
- **Reproducibility.** Matching uses exact search, so the same phrase always returns the same entry and score. Extraction defaults to temperature zero and a fixed seed on every backend that accepts one.
- **Taxonomies.** ESCO, O\*NET, the UK Skills Classification, and the Open Skills Network.

## Scale

Running vLLM on high-performance computing clusters raised inference throughput 7x and reduced processing of more than 1M job descriptions from 2 months to 8 days.

## Use and Recognition

- Used to add skill metadata to non-degree credentials through the MIT Digital Credentials Consortium's Credential Co-Writer project, a collaboration between GWU, MIT, Western Governors University, and the Open edX platform.
- Adopted by Northeastern University for internal academic projects involving skills analysis.
- Used by the Texas Workforce Commission in its Skills Development Fund to compare the skills employees already hold with the skills their employers plan to build.
- Applied to a large-scale study of Texas syllabi, and analysis built on it supported recommendations on two local training policies for the Texas Workforce Commission.
- Supported by $1.4 million in grants from the Walmart Foundation and the Gates Foundation.
- Bronze Award, AI in Education (Higher Education Institutions), QS Reimagine Education Awards 2025.
- GW Open-Source Student Award, 2025.

## My Role

I joined LAiSER in 2024 as its first research assistant, and the project grew to a team of more than a dozen faculty members, staff, research assistants, and volunteers. I am the first author of the paper and served as primary maintainer, responsible for architecture decisions, releases, and the response to peer review.

<div class="row justify-content-center mt-4">
    <div class="col-auto">
        <a href="https://github.com/LAiSER-Software/extract-module" class="btn btn-outline-primary" target="_blank">
            <i class="fab fa-github"></i> View on GitHub
        </a>
        <a href="https://github.com/openjournals/joss-reviews/issues/10421" class="btn btn-outline-secondary" target="_blank">
            <i class="fas fa-book"></i> Open Peer Review
        </a>
    </div>
</div>
