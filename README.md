# 🚗 Multimodal Car Manual Parser with RAG (Qdrant + LLaMA)

## Overview

This project builds a layout-aware multimodal parser for automotive service manuals.
The system extracts structured text, diagrams, tables, and layout metadata from PDF manuals
and converts them into a retrieval-ready knowledge base using Qdrant.

The final goal is to enable fault diagnosis and question answering over vehicle manuals
using LLaMA-based large language models.

---

## 🎯 Objectives

- Parse automotive service manuals (PDF)
- Preserve document layout and structure
- Extract:
  - Text
  - Diagrams
  - Tables
  - Section hierarchy
- Convert content into structured JSON
- Generate embeddings
- Store in Qdrant vector database
- Enable LLaMA-powered Retrieval-Augmented Generation (RAG)

---

## 🏗 System Architecture

PDF → Layout Detection → OCR → Chunking → Embeddings → Qdrant → LLaMA → Answer
