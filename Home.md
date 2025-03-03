Welcome to the More_gnl wiki!
```mermaid
---
config:
  look: handDrawn
  theme:
---

flowchart TD
    
    %% 1. The function checks for elasticBuffer content,
    %%    If data present it is copied to lineBuffer.
    %%    1.1 The elasticBuffer is cleared.
    %% 2. When no data in elasticBuffer,
    %%    2.1 lineBuffer allocation,
    %%    2.2 copyDirector copies from readBuffer to elasticBuffer.
    %%    2.3 When '\n' encountered, copyDirector copies elasticBuffer
    %%        data to lineBuffer.
    %%    2.4 elasticBuffer is cleared, lineBuffer returned.
    %%    Q: How does lineBuffer get freed?
    A[static-elasticBuffer] <-->C
    B[readBuffer] -->C

    D[lineBuffer]
    C([copyDirector]) --> D
```