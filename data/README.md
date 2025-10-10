# Data

This folder contains all datasets and source documents used to train and evaluate the Fidelidade AI Chatbot.

## 📂 Contents
| File / Folder | Description |
|----------------|--------------|
| **FAQS_FIDELIDADE_ACADEMIA.pdf** | Official FAQ document from *Fidelidade Academia*, used for financial literacy and educational responses. |
| **training_docs/** | Collection of textual materials used to build the knowledge base of the chatbot. Contains four main categories: |
| ├─ `Product_Info/` — details about *My Savings* and *PPR Evoluir* products. |
| ├─ `Competitor_Info/` — information about competitor savings and investment products. |
| ├─ `Financial_Literacy_FAQs/` — frequently asked questions and answers about general financial concepts. |
| └─ `Tax_Regulation_Guides/` — documents from ASF, BdP, CMVM, and TodosContam with official regulatory and tax rules. |

## 💡 Usage
All these documents were processed via:
- Text extraction (PDF, DOCX, and HTML)
- Chunking into ~500 tokens
- Embedding generation and similarity search for contextual retrieval

> ⚠️ These materials are proprietary or publicly available from Fidelidade and official Portuguese institutions. Redistribution outside the academic scope is not allowed.
