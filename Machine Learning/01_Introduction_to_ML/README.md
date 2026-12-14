# Introduction to Machine Learning

Machine learning is building systems that **learn patterns from data**, instead of following rules a programmer wrote by hand.

## Why not just write rules?

Take a spam filter. A rule-based filter needs someone to list every spammy word, and spammers simply change their words. An ML filter learns from labelled examples and can be retrained as spam changes.

ML is the right tool when:
- the rules are too many or too complex to write down
- the patterns change over time
- the data is too large for people to analyse by hand

## Types of machine learning

| Type | Learns from | Example |
|------|-------------|---------|
| **Supervised** | Inputs with known answers (labels) | Predicting salary from CGPA (regression); spam vs not spam (classification) |
| **Unsupervised** | Inputs without labels | Grouping customers into segments (clustering); reducing dimensions |
| **Semi-supervised** | A few labelled and many unlabelled examples | Photo apps that label a person once, then find them everywhere |
| **Reinforcement** | Rewards and penalties from an environment | Game-playing agents, robotics |

Supervised learning splits further:
- **Regression** predicts a number.
- **Classification** predicts a category.

## How a model is trained and served

- **Batch (offline) learning:** train on all the data at once, deploy, and retrain from scratch periodically. Simple, but the model goes stale between retrains.
- **Online learning:** update the model continuously as new data arrives. Good for fast-changing data, but bad data can quietly degrade it.

## How a model generalises

- **Instance-based:** memorises the training examples and compares new points to them, e.g. k-Nearest Neighbours.
- **Model-based:** learns a compact function from the data and discards the examples, e.g. linear regression.

## Common challenges

- **Not enough data**, or data that isn't representative of the real world
- **Poor-quality data:** missing values, noise, outliers
- **Irrelevant features**, which is why feature engineering matters
- **Overfitting:** the model memorises noise and fails on new data
- **Underfitting:** the model is too simple to capture the pattern

## The ML project lifecycle

1. Frame the problem
2. Gather data
3. Preprocess it
4. Run EDA
5. Engineer features
6. Train models and evaluate them
7. Deploy
8. Monitor and retrain

## Interview questions

1. What is the difference between supervised and unsupervised learning? Give an example of each.
2. What is the difference between regression and classification?
3. What is overfitting, and how can you detect it?
4. When would you choose online learning over batch learning?
5. Is k-Nearest Neighbours instance-based or model-based? Why?

## Files

| File | Open |
|------|------|
| Introduction to ML (lecture notes) | [PDF](Introduction_to_ML_Notes.pdf) |
