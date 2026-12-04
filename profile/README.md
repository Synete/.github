# Synete

**Models trained in the work itself.**

Synete post-trains open models in simulated environments of regulated work. The aim is to match much larger models on those jobs, at a fraction of the cost, and to run privately on your infrastructure.

### How we train

1. **Start from an open model.** Pretraining base models of our own is a later step.
2. **Train it inside the work.** The model practises in a simulation of the job, with its tools and its written policy.
3. **Keep what succeeds.** Successful attempts are kept and used to improve the model.

### Early evidence

**Experiment 1:** on tau2-bench retail, Liquid's LFM3 1.7B passed 78% (117 of 150) against 75% for the 284B DeepSeek V4 Flash. A statistical tie, at about a cent per passed task. One domain, on our own evaluation setup; not a leaderboard comparison.
[Read the experiment](https://synete.com/research/exp1-small-models) · [Code and every conversation](https://huggingface.co/datasets/Synete/tau2-retail-small-models-exp1)

Now: generating successful conversations in that environment, to post-train a small open model. No models released yet.

### Work with us

- **Researchers and engineers** in post-training, reinforcement learning or simulated environments.
- **Design partners** who run regulated operations and want to help build a realistic environment of their work.

There is no form. A few lines about what you work on is enough: **hello@synete.com**

[synete.com](https://synete.com) · [Hugging Face](https://huggingface.co/Synete) · [X](https://x.com/SyneteAI)
