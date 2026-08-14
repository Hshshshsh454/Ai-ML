# ML Roadmap — 2026

If your target is **production-level ML + MLOps + GenAI**, don't learn ML as isolated algorithms. Build the stack in this order:

```text
Python
  ↓
NumPy + Pandas + Matplotlib
  ↓
Math & Statistics
  ↓
Classical Machine Learning
  ↓
Feature Engineering
  ↓
Model Evaluation & Tuning
  ↓
Deep Learning
  ↓
PyTorch
  ↓
Transformers / LLMs
  ↓
RAG + AI Agents
  ↓
ML Engineering
  ↓
MLOps
  ↓
Production ML Systems
```

## 1. Python for ML

**Must know**

* Python syntax
* Functions, classes, decorators
* List/Dict/Set/Tuple
* Iterators & generators
* Exception handling
* File handling
* Virtual environments
* `pip`, `uv`
* Type hints
* Logging
* Unit testing
* Git

**Libraries**

```text
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
```

---

# 2. Mathematics

Don't spend months doing pure mathematics. Learn the mathematics **as ML requires it**.

### Linear Algebra

* Scalars, vectors, matrices
* Matrix multiplication
* Transpose
* Inverse
* Rank
* Eigenvalues/eigenvectors
* Dot product
* Norms
* Orthogonality
* SVD

### Calculus

* Functions
* Derivatives
* Partial derivatives
* Chain rule
* Gradients
* Jacobian
* Hessian
* Gradient descent

### Probability

* Random variables
* Probability distributions
* Conditional probability
* Bayes theorem
* Expectation
* Variance
* Covariance
* Independence

### Statistics

* Mean/median/mode
* Standard deviation
* Sampling
* Confidence intervals
* Hypothesis testing
* Correlation
* Statistical significance

---

# 3. Data Engineering Basics

Before training models, become comfortable with data.

```text
Raw Data
   ↓
Data Collection
   ↓
Data Cleaning
   ↓
Data Validation
   ↓
Transformation
   ↓
Feature Engineering
   ↓
Training Dataset
```

Learn:

* Missing values
* Outliers
* Duplicate data
* Encoding
* Scaling
* Normalization
* Train/validation/test split
* Data leakage
* Imbalanced datasets
* SQL
* ETL/ELT
* APIs
* JSON/CSV/Parquet

**SQL is mandatory for serious ML engineering.**

---

# 4. Classical Machine Learning

Master these algorithms conceptually **and implement some from scratch**.

### Regression

* Linear Regression
* Polynomial Regression
* Ridge
* Lasso
* Elastic Net

### Classification

* Logistic Regression
* KNN
* Naive Bayes
* Decision Trees
* Random Forest
* Gradient Boosting
* XGBoost
* LightGBM

### Unsupervised Learning

* K-Means
* Hierarchical Clustering
* DBSCAN
* PCA
* t-SNE / UMAP concepts

### Learn the internals

For every algorithm ask:

```text
What problem does it solve?
        ↓
What objective function?
        ↓
How is the objective optimized?
        ↓
What assumptions?
        ↓
Time/space complexity?
        ↓
Failure cases?
        ↓
How does it behave on real data?
```

---

# 5. Model Evaluation

This is where many beginner ML engineers are weak.

### Classification

* Accuracy
* Precision
* Recall
* F1
* ROC-AUC
* PR-AUC
* Confusion Matrix
* Log Loss

### Regression

* MAE
* MSE
* RMSE
* R²
* MAPE

### Important concepts

* Cross-validation
* Stratified K-fold
* Bias vs variance
* Underfitting
* Overfitting
* Regularization
* Data leakage
* Calibration
* Threshold optimization

---

# 6. Feature Engineering

Learn:

* Numerical transformations
* Categorical encoding
* One-hot encoding
* Target encoding
* Feature selection
* Feature extraction
* Polynomial features
* Interaction features
* Scaling
* Dimensionality reduction

Then learn **feature pipelines** using Scikit-learn.

---

# 7. Hyperparameter Optimization

Learn:

```text
Grid Search
Random Search
Bayesian Optimization
Optuna
```

Understand:

* Search space
* Objective function
* Early stopping
* Pruning
* Experiment tracking

---

# 8. Build ML Projects

Don't make only:

> "I trained a model on Kaggle."

Build complete systems.

### Project 1 — Fraud Detection

```text
Transactions
     ↓
Data Pipeline
     ↓
Feature Engineering
     ↓
XGBoost
     ↓
Evaluation
     ↓
FastAPI
     ↓
Docker
```

### Project 2 — Recommendation System

```text
User
 ↓
Interaction History
 ↓
Candidate Generation
 ↓
Ranking
 ↓
Recommendation
```

### Project 3 — Customer Churn

Include:

* Feature pipeline
* Experiment tracking
* Model registry
* API
* Docker
* Monitoring

---

# 9. Deep Learning

Move here after classical ML fundamentals.

### Neural Networks

Understand deeply:

```text
Input
 ↓
Linear Layer
 ↓
Activation
 ↓
Linear Layer
 ↓
Activation
 ↓
Output
```

Learn:

* Perceptron
* Forward propagation
* Backpropagation
* Loss functions
* Activation functions
* Gradient descent
* SGD
* Adam
* Weight initialization
* Batch normalization
* Dropout
* Regularization

### Architectures

* MLP
* CNN
* RNN
* LSTM
* GRU
* Autoencoders
* GAN concepts
* Transformers

---

# 10. PyTorch

For modern ML engineering, become strong in PyTorch.

Learn:

```python
Tensor
Dataset
DataLoader
nn.Module
Loss
Optimizer
Training Loop
Validation Loop
Checkpointing
GPU/CUDA
Mixed Precision
```

You should be able to write a training loop without copying it blindly.

---

# 11. Computer Vision / NLP

Choose according to your target role.

### Computer Vision

```text
CNN
 ↓
Transfer Learning
 ↓
Object Detection
 ↓
YOLO
 ↓
Segmentation
 ↓
Vision Transformers
```

### NLP

```text
Text preprocessing
 ↓
Tokenization
 ↓
Embeddings
 ↓
Attention
 ↓
Transformers
 ↓
BERT
 ↓
LLMs
```

---

# 12. Transformers + LLMs

This is the modern AI layer.

Understand:

* Tokenization
* Embeddings
* Positional encoding
* Self-attention
* Multi-head attention
* Encoder
* Decoder
* Causal attention
* Transformer architecture
* Pretraining
* Fine-tuning
* Instruction tuning
* RLHF/RLAIF concepts
* Quantization
* LoRA
* QLoRA

Then learn:

```text
Hugging Face
Transformers
Datasets
PEFT
Accelerate
vLLM
```

---

# 13. RAG

For your AI-agent direction, this becomes particularly important.

Architecture:

```text
Documents
    ↓
Parsing
    ↓
Chunking
    ↓
Embedding Model
    ↓
Vector Database
    ↓
Retriever
    ↓
Reranker
    ↓
LLM
    ↓
Answer
```

Learn:

* Embeddings
* Chunking
* Vector search
* Metadata filtering
* Hybrid search
* BM25
* Reranking
* Context windows
* Retrieval evaluation
* RAG hallucinations
* Query rewriting

Technologies:

```text
FAISS
Qdrant
Milvus
pgvector
Elasticsearch
```

---

# 14. AI Agents

Then move from RAG → agents.

```text
User
 ↓
Agent
 ↓
Reasoning / Planning
 ↓
Tool Selection
 ↓
Tool Execution
 ↓
Observation
 ↓
Memory
 ↓
Next Action
 ↓
Final Response
```

Learn:

* Tool calling
* Function calling
* Agent loops
* Planning
* Short-term memory
* Long-term memory
* Reflection
* Multi-agent systems
* MCP
* Agent evaluation
* Guardrails

Frameworks:

```text
LangGraph
LlamaIndex
Semantic Kernel
Spring AI
```

---

# 15. ML Engineering

Now differentiate yourself from someone who only knows ML algorithms.

Learn:

### Code

```text
Clean architecture
Type hints
Testing
Logging
Configuration
Packaging
```

### APIs

```text
FastAPI
REST
gRPC
```

### Containers

```text
Docker
Docker Compose
```

### Databases

```text
PostgreSQL
Redis
Vector DB
```

---

# 16. MLOps

This should be a **major focus** if you're targeting ML Engineer/MLOps roles.

```text
Data
 ↓
Training
 ↓
Experiment Tracking
 ↓
Model Registry
 ↓
CI/CD
 ↓
Deployment
 ↓
Monitoring
 ↓
Retraining
```

Learn:

### Experiment Tracking

* MLflow
* Weights & Biases

### Data Versioning

* DVC

### CI/CD

* GitHub Actions
* Jenkins concepts

### Containers

* Docker
* Kubernetes

### Cloud

Choose one deeply:

```text
AWS
```

Then learn:

* S3
* EC2
* IAM
* ECR
* ECS/EKS
* Lambda
* SageMaker concepts
* CloudWatch

---

# 17. Production ML

This is **advanced ML engineering**.

Learn:

### Model Serving

```text
FastAPI
BentoML
KServe
vLLM
TorchServe concepts
```

### Scaling

* Horizontal scaling
* Load balancing
* Batching
* Dynamic batching
* Caching
* GPU utilization
* Model parallelism
* Data parallelism

### Reliability

* Retry
* Timeout
* Circuit breaker
* Idempotency
* Health checks
* Graceful degradation

---

# 18. ML Monitoring

Production model:

```text
Model
 ↓
Predictions
 ↓
Monitoring
 ├── Latency
 ├── Throughput
 ├── Errors
 ├── Data Drift
 ├── Concept Drift
 ├── Prediction Drift
 └── Model Performance
```

Learn:

* Data drift
* Concept drift
* Feature drift
* Model degradation
* Training-serving skew
* Model bias
* Observability

Tools:

```text
Prometheus
Grafana
Evidently
OpenTelemetry
CloudWatch
```

---

# 19. ML System Design

This is where you should eventually reach.

Example:

> Design a real-time fraud detection system.

You should be able to discuss:

```text
Client
 ↓
API Gateway
 ↓
Feature Service
 ↓
Redis
 ↓
ML Model
 ↓
Kafka
 ↓
Prediction Store
 ↓
Monitoring
 ↓
Offline Training Pipeline
 ↓
Model Registry
 ↓
Deployment
```

Learn:

* Batch vs real-time inference
* Online vs offline features
* Feature stores
* Model registry
* Event-driven ML
* Kafka
* Redis
* Distributed systems
* Kubernetes
* GPU infrastructure
* Model versioning
* Canary deployment
* Shadow deployment
* A/B testing

---

# 20. Your Recommended Stack

Given your existing direction toward **Java/Spring Boot + AI + MLOps**, I would use:

```text
                    ML ENGINEER
                        │
        ┌───────────────┼────────────────┐
        ↓               ↓                ↓
     ML/AI           Software          Infra
        │               │                │
 Python              Java/Spring       Linux
 NumPy               REST APIs         Docker
 Pandas              Microservices     Kubernetes
 Scikit-learn        PostgreSQL        AWS
 PyTorch             Kafka             CI/CD
 Transformers        Redis             Prometheus
        │
        ↓
       GenAI
        │
   LLM + RAG + Agents
        │
        ↓
      MLOps
        │
 MLflow + DVC + CI/CD
        │
        ↓
 Production ML Systems
```

## 12-Month Sequence

| Period   | Focus                                         |
| -------- | --------------------------------------------- |
| Month 1  | Python + NumPy + Pandas + SQL                 |
| Month 2  | Mathematics + Statistics                      |
| Month 3  | Classical ML                                  |
| Month 4  | Feature Engineering + Evaluation              |
| Month 5  | Advanced ML + XGBoost                         |
| Month 6  | PyTorch + Deep Learning                       |
| Month 7  | Transformers + NLP                            |
| Month 8  | LLM + RAG                                     |
| Month 9  | AI Agents                                     |
| Month 10 | ML Engineering + FastAPI + Docker             |
| Month 11 | MLOps + MLflow + CI/CD + Kubernetes           |
| Month 12 | Cloud + ML System Design + Production Project |

### Final skill progression

```text
Beginner
   ↓
Python/Data
   ↓
ML Engineer
   ↓
Deep Learning Engineer
   ↓
GenAI Engineer
   ↓
MLOps Engineer
   ↓
AI/ML Systems Engineer
   ↓
AI Agent Engineer
```

**Important:** Don't try to master all of this simultaneously. The strongest sequence is **ML fundamentals → PyTorch → production ML → MLOps → GenAI/Agents**, with software engineering and cloud running alongside it.
