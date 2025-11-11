# Vibe Matcher Prototype

A lightweight vibe-based recommendation system for fashion discovery.

## Overview
This project demonstrates how to build a simple recommendation system that matches fashion products to user vibe queries (e.g., *"cozy winter vibe"* or *"urban chic"*) using TF-IDF embeddings and cosine similarity.

## Features
- Converts product descriptions into text embeddings
- Computes cosine similarity between query and products
- Returns top-3 vibe-matched fashion items
- Evaluates latency and accuracy
- Handles edge cases gracefully

## Technical 
- Python  
- pandas  
- scikit-learn  
- matplotlib  

## Example Queries
| Query | Top Match |

| energetic urban chic | Boho Dress |
| cozy winter vibe | Cozy Sweater |
| tropical vacation outfit | Beach Shirt |

## Evaluation
- Average latency: 0.006 s/query  
- Accuracy: 3/3 queries matched correctly  

## Reflection
Future improvements include using OpenAI embeddings (`text-embedding-ada-002`) and integrating Pinecone for scalable vector search.
