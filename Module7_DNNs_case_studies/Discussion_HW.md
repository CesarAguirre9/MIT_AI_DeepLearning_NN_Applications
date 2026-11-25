I think society will do both: it will embrace neural networks as tools and treat them as competition. Which one wins out depends less on how capable the models get and more on how they are deployed. The case studies in this module show that difference.

The tire inspection model is a good example of a tool. It gives a defect probability, and its activation maps also show where the defect is and why the model flagged it. An inspector can check that reasoning, so the model speeds up the work instead of taking the job. BERT's fine-tuned review analysis works the same way: it summarizes what customers like and dislike, but a person still decides what to do with that information.

GPT-3 and the emergent abilities paper are where competition starts. A model that handles new tasks from a few examples, with no fine-tuning (Brown et al., 2020), and that suddenly gains skills like multi-step arithmetic or multitask understanding once it gets big enough (Wei et al., 2022), is hard to predict. Workers can't easily tell which parts of their job will be automated next, and that uncertainty can cause fear and; thus, rejection to these tools.

Trust will be the deciding factor, and Suresh and Guttag's (2021) framework explains why it can't be taken for granted. Historical, representation, measurement and deployment bias can make a model fail unfairly, especially for groups that were already underrepresented in the training data. If people see AI make biased decisions about hiring or lending, they'll reasonably see it as a threat.

My guess is that adoption will follow transparency. Models that explain themselves, admit uncertainty and keep a human in the loop will be welcomed. Opaque models that replace people outright may be more resisted.

References

- Brown, T. B., et al. (2020). Language models are few-shot learners. NeurIPS.
- Suresh, H., & Guttag, J. (2021). A framework for understanding sources of harm throughout the machine learning life cycle. EAAMO.
- Wei, J., et al. (2022). Emergent abilities of large language models. TMLR.
