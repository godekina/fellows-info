This project is a chatbot application deployed using Streamlit, powered by a Large Language Model (LLM). The chatbot is designed to provide context-aware responses by leveraging a predefined knowledge base.

Unlike a fully dynamic Retrieval-Augmented Generation (RAG) system that queries external databases or vector stores, this implementation retrieves information from a structured text document (.txt). The document serves as the primary source of truth, enabling the chatbot to generate accurate and relevant responses within a specific domain.

The system combines the generative capabilities of LLMs with a lightweight retrieval mechanism, ensuring that responses remain grounded in the provided context while maintaining conversational fluency.
