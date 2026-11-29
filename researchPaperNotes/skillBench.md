# SkillBench paper notes

Paper link: https\://arxiv.org/pdf/2602.12670  
**Paper title**: SkillBench: Benchmarking How Well Agent Skills Works Across Diverse Tasks   
Paper publisher: BenchFlow 

The paper reported a benchmarking effort on evaluating how well skills work as agent augmentation and when it works well or not.

The 87 curated tasks are production tasks across 8 domains, with different levels of difficulty, and come with experts authored skills documentation of procedural knowledge.

The benchmark was run across 18 model-harness combinations with no-skills vs with skills in isolated containers with deterministic verifier and oracle solution. 

The noticeable results:

1. Skills improved tasks success rate in general, but not the same amount of improvement across all models.   
2. A smaller model augmented with skills can match the performance of a larger model without skills  
3. **Compact and focused documentation close the gap on verifier facing details(steps, constraints, and sanity check) and concrete procedural outperform verbose complicated documentations**  
4. In domains where the model has more training, like software engineering, skills improve the task's success rate less than domains which model is less trained, like natural science  
5. Agent generated skills by using Anthropic /create-skills harmed model performance due to 3 reasons discovered from  trajectory audit: agent failed to discover generated skills; generated skills try to solve the specific task directly, not general procedural guidance; and skills documentation was incorrect.

Besides skill benchmarking, the authors of the paper also discussed the benchflow framework they open sourced, the criteria and process they use to curate the benchmarking tasks, and the chosen metrics for analyzing benchmarking results.

Benchflow can be used to evaluate other pair-controlled agent augmentation artifacts besides skills.  

Also, a helpful analogy from the paper: LLM \-\> CPU, Agent Harness-\> OS, Skill \-\> Application

Quotes:  
*Trajectory audit on the 10 highest-∆ tasks (Appendix F.4) yields five recurring patterns: executable scripts with calibrated defaults, canonical data sources and parsing quirks, verifier-facing file-format constraints, algorithmic invariants, and task-specific description: frontmatter for first-scan matching* 

*Skills are most helpful when success depends on concrete procedures and verifier-facing details (steps, constraints, sanity checks), rather than broad conceptual knowledge. Gains are largest for specialized workflows or brittle formats, and smaller or negative when models already have strong priors or the Skill adds overhead.* 