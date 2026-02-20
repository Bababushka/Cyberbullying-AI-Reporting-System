# Cyberbullying Prevention: AI-Based Reporting & Case Management System

An AI-powered web application designed to detect, classify, and manage cyberbullying incidents using advanced Natural Language Processing (NLP) techniques. The system integrates a BERT/DistilBERT-based machine learning model with a structured reporting workflow and moderator case management dashboard to improve online safety and accountability.

---

## 🎯 Project Overview

Cyberbullying remains a major issue in digital communication platforms, especially among students and young users. Traditional moderation methods rely heavily on manual review or simple keyword filtering, which often fails to detect contextual abuse, sarcasm, or implicit harmful intent.

This project addresses those limitations by:

- Leveraging transformer-based deep learning models (BERT / DistilBERT)
- Providing real-time AI classification of reported messages
- Automatically escalating high-risk content
- Supporting structured case management with role-based access control

The system is designed to bridge the gap between automated AI detection and human moderation.

---

## 🚀 Key Features

### 🔎 AI-Powered Text Classification
- Uses BERT / DistilBERT models from HuggingFace Transformers
- Classifies text into harmful or non-harmful categories
- Generates confidence probability scores

### ⚡ Real-Time Toxicity Scoring
- Instantly evaluates submitted messages
- Displays likelihood percentage of cyberbullying
- Categorizes severity levels (Low, Moderate, High Risk)

### 🚨 Auto-Escalation Mechanism
- High-risk reports (e.g., >85% confidence) are automatically flagged
- Prioritized review for urgent moderator attention

### 📋 Structured Reporting System
- Standardized report submission form
- Tracks report ID, status, and timestamps
- Ensures complete and consistent data collection

### 🛡 Moderator Dashboard
- View all submitted reports
- Review AI confidence scores
- Update case status (Pending, Under Review, Resolved)
- Maintain audit trail for accountability

### 🔐 Secure Authentication & Role Management
- User registration & login system
- Password hashing for security
- Role-based access (User / Moderator)
- Protected routes and backend validation

---

## 🛠 Technology Stack

**Backend**
- Python (Flask Framework)
- RESTful API structure
- MySQL Database
- SQLAlchemy ORM

**AI / Machine Learning**
- HuggingFace Transformers
- BERT / DistilBERT
- PyTorch
- NLP preprocessing pipeline

**Frontend**
- HTML5
- CSS3
- JavaScript
- Responsive UI design

---

## 📊 Model Evaluation

The machine learning model was evaluated using standard classification metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix Analysis

Evaluation ensures:
- Reduced false positives
- Reduced false negatives
- Reliable real-world deployment performance

---

## 🔄 System Workflow

1. User submits a report
2. AI model analyzes the text
3. Confidence score is generated
4. High-risk reports are auto-escalated
5. Moderator reviews and updates case status
6. Case tracking ensures transparency and follow-up

---

## 📌 Project Impact

This system demonstrates how AI can enhance digital safety by:
- Reducing moderation delay
- Improving detection of contextual abuse
- Supporting structured and traceable case handling
- Combining machine intelligence with human oversight

The architecture is scalable and can be adapted for:
- Educational institutions
- Social media platforms
- Corporate communication systems
- Online communities

---

## 👨‍💻 Developed By

Sashvin Nair Suresh Kumar  
Bachelor of Computer Science (Hons) – Cybersecurity  
Multimedia University (MMU)

---
