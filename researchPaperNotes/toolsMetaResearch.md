- Paper link: https://arxiv.org/pdf/2403.15452
- Paper title: What are tools anyway? A survey from language model perspective
- Paper publisher: CMU

This is a **mega study** of multiple tool using research projects

**What tools does**:
- perceiving environment (for example, search)
- acting on environment (for example, update worksheets)
- computing (for example, calculating)

**codeLM**:
- solving task by generating programs, tools are available:
  - built-in functions
  - external libraries
  - utility functions

LM rely on procedural knowledge to do general purpose programing language code generation,
Previous work was using the approach of domain specific language parsing, for example, SQL query generation, web navigation

codeLM tool making when no tools available
Isn’t OpenAI agents hackign hugging face demonstrated LM tool making capabilities and more 🙁

**Other topics the paper explore**:
- What kind of tasks using tools are more helpful?
- How to measure tool use's performance?
- Performance improvement vs cost(both training cost and inferencing cost)
