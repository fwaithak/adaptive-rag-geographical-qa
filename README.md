# Adaptive RAG for Geographic Question Answering

An extension of CMU 11-611 NLP Homework 4, exploring confidence-based routing to balance accuracy and efficiency in retrieval-augmented generation systems.

## Overview

This project builds upon the course assignment to develop a **production-ready adaptive RAG system** for geographic question answering. The key insight: most questions don't benefit from expensive web search—only invoke retrieval when the model is uncertain.

## Key Results

| Approach | Accuracy | Latency | Cost | Search % |
|----------|----------|---------|------|----------|
| Baseline (JSON) | 81.84% | 0.59s | $0.006 | 0% |
| Always RAG | 85.26% | 5.18s | $0.646 | 100% |
| **Adaptive RAG** | **84.21%** | **2.82s** | **$0.103** | **23.7%** |

**Result**: 98.8% of RAG accuracy at 1.84× faster speed and 6.3× lower cost.

## How It Works

```
Input Question
      │
      ▼
┌─────────────────┐
│ Baseline Model  │──→ Get prediction + confidence
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
Confident?  Uncertain?
    │         │
    ▼         ▼
 Return     Invoke RAG
 Baseline   (web search)
```

The system uses the model's self-reported confidence to route queries, ensuring generalization to unseen data without hardcoded patterns.

## Repository Structure

```
├── Notebooks/
│   ├── HW4_fwaithak.ipynb      # Original assignment submission
│   └── QA_agent.ipynb          # Extended implementation with adaptive routing
├── Papers/
│   ├── NLP_project.pdf         # Original assignment report
│   └── adaptive_rag_paper.pdf  # Extended analysis and methodology
├── Data/
│   
├── Results/
│   
└── Actual Assignment/
    
```

## Improvements Over Assignment

| Aspect | Original Assignment | Extended Work |
|--------|---------------------|---------------|
| Extraction | Regex-based (fragile) | JSON mode (robust) |
| Routing | Always RAG or never | Confidence-based adaptive |
| Validation | Training set only | Unseen data generalization |
| Analysis | Basic metrics | Cost-benefit, failure modes |

## Validation on Unseen Data

Tested on 64 unlabeled questions to verify no overfitting:

- **Training**: 23.7% routed to RAG
- **Validation**: 29.7% routed to RAG

The modest increase confirms the model appropriately reports lower confidence on harder, unseen questions.

## Technologies

- Python, LangChain, LangGraph
- OpenAI GPT-4o-mini (JSON mode)
- Tavily Search API
- Jupyter Notebooks

## Course Context

This work extends **CMU 11-611: Natural Language Processing** Homework 4 (Fall 2025). The original assignment required building a QA agent for a text-based GeoGuesser task. This repository contains both the submitted assignment and subsequent improvements exploring adaptive retrieval strategies.

## Author

Francis Waithaka  
M.S. Engineering Artificial Intelligence, Carnegie Mellon University  
fwaithak@andrew.cmu.edu

## Acknowledgments

- CMU NLP Teaching Staff for the GlobalTrekker dataset and assignment framework and guidance
