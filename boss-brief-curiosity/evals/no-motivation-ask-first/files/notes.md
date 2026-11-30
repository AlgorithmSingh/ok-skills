# Notes for the reply

This is a fictional evaluation scenario.

## Who is asking

Nothing is known about the person asking. This is their first message in the conversation. They have not said what they are building, what they are deciding, or why they want to know.

## Facts

- RAG (retrieval-augmented generation). When a question comes in, the system searches a collection of documents, takes the passages that match best and puts them into the prompt. The model answers from those passages. The model itself is not changed. Changing what it can answer from means changing the documents.
- Fine-tuning. The model is trained further on your own examples. This changes the model's weights and produces a new version of the model. What it learned is fixed at the time of training. Adding new knowledge means training again.
- Prompt caching. The provider keeps the processed form of the start of a prompt. Later calls that begin with the same text are cheaper and faster. It does not change what the model answers.
