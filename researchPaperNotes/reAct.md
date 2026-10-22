# ReAct Paper Noter

- Paper link: https://arxiv.org/pdf/2210.03629
- Paper title: ReAct: Synergize Reasoning and Acting in Language Models
- Paper publisher: Princeton and Google Brain

**Synopsis**: Feed LM with a ReAct type of prompt(a few shots in context learning) which contains multiple turns of reasoning -> action -> observing loops helps LM reasoning, plan, and update reasoning and plan based on action results to achieve the goal, perform better than CoT or Act only type of prompt. Finetuning models with ReAct trajectories show stable and obvious improvement for reasoning and interactive decision type of tasks, and baked the capabilities into model directly. 

**Learning**: academic framing: expanding action space to include free-form text based reasoning. 
