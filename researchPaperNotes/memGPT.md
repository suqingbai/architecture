# MemGPT paper notes

Paper link: https\://arxiv.org/pdf/2310.08560  
**Paper title**: MemGPT: Towards LLMs as Operating Systems   
Paper publisher: UC Berkeley

Transformer based LLM has a limited context window. Scaling the context window is computational expensive, also with diminishing value due to uneven attention distribution in large context models. 

To overcome the constraint of limited context window, MemGPT is inspired by traditional OS hierarchical memory, and divide LLM context window to **main context** and **external context**, similar to RAM and disk storage of traditional OS. LLM context window is the main context and LLM manages the control flow which pages information in and out of main context from external context through function calls. This design allows LLM pages in relevant information to LLM context  when needed, the information can cross a very long timeline or huge amount of documentations, for example, and give the illusion of an unlimited context window. 

The external context includes archival storage and recall storage. Archival storage stores unstructured text; recall storage saves all the user input, LLM output and system events in chronological order. The main context is divided into read-only system prompt, working context which LLM keeps it up to date with important factual data, and FIFO queue recording recent user inputs, LLM outputs and system events in chronicle order with recursive summary at the beginning about the evicted older messages. 

The author measured the performance using multiple session chat(MSC) dataset and document analysis tasks with multiple models, with and without MemGPT and demonstrated significant performance improvement with MemGPT.

A few interesting points besides the context window management:

1. The nested key value lookup experiment which requires multi-hope lookup for correct answer demonstrated that attention-based lookup is significantly less effective with weaker model than tool-oriented search.  
2. Document analysis tasks are challenging for models with or without MemGPT due to the embedding based similarity search is not always effective. Without correct information in context, LLM won’t be able to arrive at a correct answer. Similarly ranking is noisy. 