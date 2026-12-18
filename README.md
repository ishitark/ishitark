# Rajkumar Mall

**AI/ML Engineer** · Python · TypeScript · scikit-learn · Langfuse

I work on AI agents, LLM fine-tuning and model evaluation. My work explores when a system can act on its own, when it should ask for help, and how to measure the difference.

[Portfolio](https://ishitark.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/rajkumar-mall-12b35b254/)

## Featured projects

### [TripPilot](https://github.com/ishitark/tripilot) · Travel planning with human approval

Give TripPilot a destination, dates and a budget. It checks weather and places, builds a daily itinerary with sources, and asks before taking external actions. Hotel and cab bookings run in a sandbox.

I use automated checks to catch missing sources, incorrect trip lengths and skipped budget calculations. The evaluation guide explains what those checks can and cannot verify.

[Try the demo](https://tripilot-demo.vercel.app/) · [Read the evaluation guide](https://github.com/ishitark/tripilot/blob/HEAD/pam/EVALS.md)

### [Signal Lab](https://github.com/ishitark/signal-lab) · Explainable SMS classification

[Try the classifier](https://ishitark.github.io/signal-lab/) to see how individual words affect predictions. At the default threshold it caught 136 of 149 spam messages with three false alarms across 1,274 held-out examples.

## Machine learning experiments

| Question | Experiment | Measured result |
| --- | --- | --- |
| When should a classifier defer to a human? | [Digit Confidence](https://github.com/ishitark/digit-confidence) | 99.31% accuracy on the 96% of clean images accepted. Accuracy fell to 96.17% on accepted noisy images. |
| Can a model beat last week’s rental count? | [Bike Demand](https://github.com/ishitark/bike-demand) | 26.1% lower mean absolute error than the weekly baseline over 180 days. |

Both projects include the experiment code, data sources, tests and instructions to reproduce the results.
