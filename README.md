# 🚀 SkillLens AI
### Universal AI-Powered Resume & Job Description Matcher

<p align="center">
  An intelligent resume analysis system that evaluates candidate compatibility with job descriptions using NLP, Machine Learning, and OCR.
</p>

---

## 📌 Project Overview

SkillLens AI is an AI-powered resume matching application designed to analyse resumes against job descriptions and generate a compatibility score.

The system identifies matching skills, missing skills, additional skills, and experience relevance while providing actionable skill development suggestions.

It supports multiple document formats and uses OCR technology to process scanned documents.

---

## 🎯 Problem Statement

Traditional resume screening requires recruiters to manually compare candidate resumes with job requirements.

This process can be time-consuming and may overlook relevant skills.

SkillLens AI aims to simplify this process through automated document processing, skill analysis, experience evaluation, and semantic similarity matching.

---

## ✨ Key Features

### 1. Universal Document Processing
- Supports multiple document formats.
- File validation and text extraction.
- Handles PDF, DOCX, DOC, TXT, RTF, ODT, PPTX, XLSX, CSV, JPG, JPEG, and PNG.

### 2. OCR Integration
- Extracts text from scanned PDFs and images.
- Uses Tesseract OCR technology.

### 3. Intelligent Skill Analysis
- Identifies matching skills.
- Detects missing skills.
- Highlights additional skills.
- Normalizes skill names and aliases.

### 4. Experience Matching
- Extracts candidate experience.
- Evaluates experience against job requirements.

### 5. Semantic Similarity
- Uses Sentence Transformers.
- Converts text into numerical embeddings.
- Compares resume and job description similarity using cosine similarity.

### 6. Skill Gap Analysis
- Identifies skill gaps.
- Calculates skill coverage.
- Highlights areas requiring improvement.

### 7. Skill Development Suggestions
- Provides suggestions based on missing skills.
- Helps candidates identify skills to develop.

### 8. Interactive Dashboard
- Built using Gradio.
- Displays match score and detailed analysis.
- Provides an easy-to-use interface.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| Frontend Interface | Gradio |
| NLP Model | all-MiniLM-L6-v2 |
| Machine Learning | Sentence Transformers |
| Similarity Calculation | Scikit-learn |
| OCR | Tesseract, Pytesseract |
| Document Processing | PyMuPDF, python-docx |
| Data Processing | Pandas |
| Image Processing | Pillow |

---

## ⚙️ Project Workflow

1. Resume and Job Description Upload
2. File Validation
3. Universal Text Extraction
4. OCR Processing for Scanned Documents
5. Text Cleaning and Preprocessing
6. Skill and Experience Extraction
7. Skill Normalization
8. Skill Matching and Gap Analysis
9. Experience Evaluation
10. Semantic Similarity Calculation
11. Final Match Score Generation
12. Skill Development Suggestions

---

## 📊 Match Score Methodology

The final compatibility score combines three components:

| Component | Weight |
|---|---:|
| Skill Matching | 50% |
| Experience Fit | 20% |
| Semantic Similarity | 30% |

**Formula:**

Final Score = (Skill Score × 0.50) + (Experience Score × 0.20) + (Semantic Score × 0.30)

When experience information is unavailable, the remaining components are normalized to calculate a provisional score.

---

## 📈 Application Outputs

- Overall Match Score
- Skill Matching Score
- Experience Fit Score
- Semantic Similarity Score
- Matching Skills
- Missing Skills
- Additional Skills
- Skill Coverage
- Skill Development Suggestions

---

## 💡 Additional Enhancements

Beyond the basic resume matching workflow, SkillLens AI integrates:

- OCR-based scanned document processing.
- Detailed skill gap analysis.
- Skill development suggestions.
- Universal multi-format document support.
- Interactive Gradio dashboard.

---

## ⚠️ Disclaimer

The generated match score represents an estimated compatibility between a resume and a job description. It does not indicate the probability of selection or guarantee employment.

---

## 🚀 Project Status

Developed as an AI/ML Hackathon Project.

Source code and documentation are maintained in this repository.

---

## 👩‍💻 Author

**Nithiya Sri**

AI & Data Science Student

---

### ⭐ If you find this project interesting, consider giving this repository a star!
