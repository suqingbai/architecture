# ToolFormer paper notes

- Paper link: https://arxiv.org/pdf/2302.04761
- Paper title: Toolformer: Language Models Can Teach Themselves to Use Tools 
- Paper publisher: Meta AI Research

**Synopsis**: LM learns how to use tools by self-supervised finetuning. LM generate new training data by annotating selected standard training data using itself’s prediction: 
 - step 1: annotating training data with <API> call based on a few shot example prompt and pick top k points during text generation based on logit of next token been <API>, then generate m output at each of the k points. 
 - Step 2: Execute the API calls and filter out the not helpful annotation using perplexity-score. 
 - Step3: Then fine tuning the LM on the pre-filtered annotated dataset.

**Learning**: 
- Both annotation and API execution are not end to end black box LLM generation/inference process, instead external orchestration scripts intercept the generation process and evaluate next token generation math to select where to annotate, which annotation to keep. 
- How can use LLM to generate new training data, filtering training data, then use the training data to train itself
