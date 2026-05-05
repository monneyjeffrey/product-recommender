PERSONALISED PRODUCT RECOMMENDER WITH SIMILARITY

PROBLEM:Traditional keyword-based product search returns nothing useful when a customer types 'something cozy to wear in the rain' — because no product is described with those exact words
 
 SOLUTION: Encode products as embeddings. Encode the customer query as an embedding. Find the most semantically similar products using cosine similarity in Pinecone — regardless of vocabulary. 

 STACK: OpenAI text-embedding-3-small, Pinecone, FastAPI, Pydantic V2, Poetry 


 