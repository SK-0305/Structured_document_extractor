# Structured_document_extractor


1. Tech Stack & Libraries

• Core Language: Python 3.11+
• LLM & Vision Engine: google-genai SDK using gemini-3.8-flash (natively processes PDFs, PNGs, JPEGs, and WebP files via byte streams without external OCR tools like Tesseract or Poppler).
• Schema Enforcement & Validation: pydantic v2 (BaseModel, Field, ValidationError) to guarantee strict JSON types and structures.
• Web API & Interactive UI: fastapi + uvicorn + python-multipart (handles file uploads and provides an automatic browser UI at /docs).
• Evaluation & Scoring: Python standard library difflib (SequenceMatcher for fuzzy string similarity) + built-in Python set operations (Jaccard similarity for unordered lists).
• Offline Unit Testing: pytest + httpx + unittest.mock (for zero-cost testing of validation logic, retry loops, and endpoints).
