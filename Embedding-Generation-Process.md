```mermaid
flowchart TD;
   read_source["Read data from external source"]
   data_incoming[(External Source)]
   Start --> read_source
   data_incoming -- Data Incoming --> read_source
   chunk_text("Chunk text")
   read_source --> chunk_text
   generate_embeddings("Generate embeddings with OpenAI Client")
   chunk_text --> generate_embeddings
   external_destination[(External Destination)]
   generate_embeddings -- write embeddings to external vector db --> external_destination
```