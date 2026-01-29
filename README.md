# 🍼 Analysing Parental Needs Regarding Preterm Infant Feeding Difficulties  
**Big Data & Semantic Network Analysis Using Internet and Social Media Keywords**

This repository documents the full analytical pipeline, methodology, and results of a research project exploring **parental needs related to feeding difficulties in preterm infants** through large-scale keyword analysis, semantic network modeling, and topic modeling using mobile Internet and social media data.

---

## 🧠 Research Overview

Feeding difficulties in preterm infants pose both **physiological challenges for infants** and **emotional, informational, and educational burdens for parents**.  
With the rise of mobile Internet and SNS platforms, parents increasingly rely on online sources for feeding-related guidance, often encountering both professional knowledge and misinformation.

This study applies **big data text mining and semantic network analysis** to uncover:
- Parental information-seeking behaviors  
- Emotional and practical caregiving challenges  
- Demand for professional consultation and multidisciplinary support  

---

## 🎯 Research Objectives

1. Identify core keywords related to preterm infant feeding difficulties  
2. Analyze semantic relationships and network structures among keywords  
3. Extract major parental-need topics using LDA topic modeling  
4. Examine emotional and informational discourse trends on SNS and online media  
5. Provide evidence for clinical, educational, and policy-level intervention strategies  

---

## 🗂️ Dataset Summary

**Time Period:**  
January 1, 2020 – December 31, 2024

**Data Sources:**
- Online News Articles (Korea Press Foundation – Big Kinds)
- Naver (Web, Blog, Café, Knowledge IN)
- Daum (Web, Tistory, News, Café, Knowledge IN)
- Google
- Twitter (X)
- Facebook
- YouTube

**Total Documents Analyzed:**

| Source Type | Count |
|-------------|--------|
| News Articles | 505 |
| SNS Posts | 3,288 |
| YouTube Videos | 111 |
| **Total** | **3,904** |

**Core Search Keywords**
- `Preterm infant`
- `Feeding difficulty`
- `Dysphagia`
- `Swallowing`
- `Nutrition`

---

## ⚙️ System Workflow

```text
Web Crawling & API Collection
        ↓
Text Cleaning & Deduplication
        ↓
Morphological Analysis (OKT)
        ↓
Keyword Extraction (TF-IDF)
        ↓
Semantic Network Construction
        ↓
Topic Modeling (LDA)
        ↓
Sentiment Analysis
        ↓
Network Visualization & Interpretation

