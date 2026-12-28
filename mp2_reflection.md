# MP2 Reflection

## What worked

Splitting on blank lines and packing paragraphs up to the 500-character target gives retrieval smaller, readable passages instead of whole stories. The chunk payload also keeps the source filename, story title, and detected section together, so the answer step can provide citations with useful context. The system prompt reinforces this by telling the model to answer only from the retrieved excerpts.

## What didn't work

The section-header heuristic is broad: it treats any single-line paragraph of at most 80 characters without terminal punctuation as a heading. The chunker then stores that line only as section metadata and omits it from the chunk text. If a short narrative line happens to match that pattern, its content could be lost during ingestion. I haven't seen a measured retrieval failure from this, but the rule is ambiguous enough to warrant targeted tests.

## What I'd change

With another five hours, I'd add tests for chunk boundaries and heading classification, including a short prose paragraph that should remain searchable content. I'd also add checks for embedding/chunk count alignment, vector dimensions, and point payload shape, then batch embedding requests for larger corpora. Finally, I'd pin the Qdrant client version and remove the debug prints that output embedding values.

## One surprise

The heading heuristic affects more than labels: classifying a line as a heading also removes it from the text sent for embedding. That coupling between section detection and content selection is easy to overlook. Separating those responsibilities would make the chunker easier to test and less likely to discard useful text.

