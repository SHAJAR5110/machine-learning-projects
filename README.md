# Machine Learning

A collection of Machine Learning projects covering the three core paradigms of ML, along with selected Deep Learning topics (a subset of ML).

## What is Machine Learning?

Machine Learning (ML) is a branch of Artificial Intelligence that enables systems to learn patterns from data and make predictions or decisions without being explicitly programmed for every rule. Instead of hard-coding logic, we feed an algorithm data and let it infer the underlying structure.

## The Three Types of Machine Learning

### 1. Supervised Learning
The model learns from **labeled data** — each training example has an input and a known correct output. The goal is to learn a mapping from inputs to outputs that generalizes to new, unseen data.

- **Regression** — predict a continuous value (e.g., house price, temperature).
  - Algorithms: Linear Regression, Polynomial Regression, Ridge/Lasso, Decision Tree Regressor, Random Forest Regressor, SVR.
- **Classification** — predict a discrete category (e.g., spam vs. not spam).
  - Algorithms: Logistic Regression, K-Nearest Neighbors, Naive Bayes, Decision Trees, Random Forest, SVM, Gradient Boosting (XGBoost, LightGBM).

### 2. Unsupervised Learning
The model learns from **unlabeled data** by discovering hidden structure, groupings, or representations.

- **Clustering** — group similar data points (e.g., customer segmentation).
  - Algorithms: K-Means, Hierarchical Clustering, DBSCAN, Gaussian Mixture Models.
- **Dimensionality Reduction** — compress features while preserving information.
  - Algorithms: PCA, t-SNE, UMAP, Autoencoders.
- **Association Rule Learning** — discover relationships between variables (e.g., market-basket analysis).
  - Algorithms: Apriori, Eclat, FP-Growth.

### 3. Reinforcement Learning
An **agent** learns by interacting with an **environment**, receiving rewards or penalties for its actions, and improving its policy over time to maximize cumulative reward.

- Core concepts: states, actions, rewards, policy, value function.
- Algorithms: Q-Learning, SARSA, Deep Q-Networks (DQN), Policy Gradient, Actor-Critic, PPO.
- Applications: game playing, robotics, recommendation systems, autonomous driving.

## Deep Learning (a subset of ML)

Deep Learning uses **multi-layer neural networks** to learn hierarchical representations directly from raw data. It excels with large datasets and unstructured inputs (images, audio, text).

- **Feed-Forward Neural Networks (ANN)** — general-purpose function approximators.
- **Convolutional Neural Networks (CNN)** — computer vision, image classification, object detection.
- **Recurrent Neural Networks (RNN / LSTM / GRU)** — sequence data, time series, language modeling.
- **Transformers** — modern architecture behind state-of-the-art NLP and multimodal models.
- **Generative Models** — GANs, VAEs, Diffusion Models for generating new data.

More projects will be added across all three ML types and Deep Learning over time.

## Tech Stack

- **Language:** Python
- **Core Libraries:** NumPy, Pandas, Matplotlib, Seaborn
- **Classical ML:** scikit-learn
- **Deep Learning:** TensorFlow / Keras, PyTorch
- **Notebooks:** Jupyter

## Getting Started

```bash
# Clone the repository
git clone https://github.com/SHAJAR5110/machine-learning-projects.git
cd machine-learning-projects

# Install core dependencies
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

Then navigate into any project folder and open its notebook or script.

## Author

**SHAJAR5110** — [GitHub](https://github.com/SHAJAR5110)
