# Welcome to my GitHub
I’m an engineering student at **ENSTA Paris** specializing in **Applied Mathematics**, currently pursuing a **Master 2 Data Science** at the **École Polytechnique**. 

### Currently working on
Course projects: a study of **DPO and RLHF** (Rafailov et al.), an original study of **LLM sycophancy and pushback** (how answers change after "Are you sure?"), an implementation of **metaheuristics**.

### Challenges
* [**🏛️ Hi!ckathon Hi! PARIS: AI & Democracy**](https://github.com/tomcuel/hickathon-legislatures-ai): **#1 on the leaderboard, Best Leaderboard Score Award**. Unsupervised emotion (valence, arousal) prediction on 1.2M parliamentary speeches: a sign-constrained latent target is built from 214 unlabelled measures, then three text networks are trained from scratch on it, and their scores are fused with parliamentary-discourse rules + **has generative AI changed parliamentary speech, and how can an AI-written speech be detected?** We built labelled human/AI pairs with open LLMs, trained supervised detectors (TF-IDF or XLM-R/E5 embeddings + logistic regression), and published the findings in a [web report](https://tomcuel.github.io/hickathon-legislatures-ai)
* [**🦠 M2DS Data Camp: Bacterial Gene Expression**](https://github.com/tomcuel/codabench_virtual_bacteria): **(ongoing)**. Codabench challenge with Institut Pasteur and EPFL: predict RNA-seq read counts for 853k bacterial genes across 243 genomes from sequence, annotation and experimental conditions, scored by NLL over three test regions (new gene × run pair, new run, new gene). The model combines ...
* [**🚢 M2DS Data Camp: Port Oracle**](https://github.com/tomcuel/ais-vessel-destination-eta): Codabench challenge designed as a team: from a ship's AIS track, nearby traffic and the sea chart, predict 25 scenarios of its position 1 to 24 hours ahead, including in a sea area hidden from training. Seven models compared: a graph neural network on the sea routes ranks first (energy score 0.79, against 1.23 for the sample submission)

### Selected projects
* [**📝 Tiny Decoder LLM**](https://github.com/tomcuel/tiny-decoder-llm): a from-scratch Llama-style LLM in PyTorch: BPE tokenizer, pre-training on FineWeb-Edu, chat fine-tuning (SFT), knowledge distillation from SmolLM2, HellaSwag evaluation and a look inside the trained model (attention, logit lens, calibration), with the models on Hugging Face and an [online demo](https://huggingface.co/spaces/tomcuel/tiny-decoder-llm) that runs them in the browser
* [**📰 RAG and NLP on Reuters News**](https://github.com/tomcuel/reuters-nlp-rag): RAG on 19,000 Reuters articles with BM25 search and cited answers from Qwen2.5-7B, scored on a 725-question eval set (retrieval, citations, refusals), plus NLP notebooks on classification, sentiment, NER and semantic search
* [**📈 Stock Market Simulator with RL Trading Bots**](https://github.com/tomcuel/Stock_Market_Simulator_RL_Bots): C++ stock exchange built on sockets, multithreading and mutex-protected order books (market, limit, stop orders, expirations, cash and share reservations), with a SQLite version, bash launchers, 8 trading bot strategies including PPO reinforcement learning bots
* [**🎨 Generative Lab**](https://github.com/tomcuel/Generative_Lab): VAEs, GANs and Diffusion Models, unit tests, pretrained models and fine-tuning for image generation and style-transfer tasks
* [**📄 Graph ML on OGBN-Arxiv**](https://github.com/tomcuel/graph_ml_ogbn_arxiv): Benchmark of GCN, GraphSAGE and GAT models against a content-only MLP baseline, exploring message-passing depth and impact of architecture choices on GNN performance
* [**🧠 Deep Neural Network from Scratch**](https://github.com/tomcuel/Deep_Neural_Network_from_Scratch): MLPs from scratch, vectorization to reduce latency, Streamlit, PyTorch/TensorFlow experiments on MNIST, including CNNs
* [**💳 Credit Risk & Fraud Prediction**](https://github.com/tomcuel/Credit_Risk_and_Fraud_Detection): End-to-end ML pipeline with imbalanced-data handling, feature engineering and selection, hyperparameter tuning and SHAP explainability
* [**♟ C Chess Engine**](https://github.com/tomcuel/Upgraded_C_Chess_Engine):
High-performance chess engine in C using bitboards and bitwise operations, alpha-beta pruning, iterative deepening, precomputed moves, transposition tables and an opening book, with an SDL-based graphical interface.
[**Benchmarked**](https://github.com/tomcuel/Benchmark_Chess_Engine) against Stockfish limited in strength through the UCI protocol: perft and sanitizers revealed rule and memory bugs, slowdowns, and after fixing them plus SPRT-validated improvements: it rates **~2050 Elo**, higher in mid game but still struggles to convert endgames.
[**Pushed Further**](https://github.com/tomcuel/Next_Level_Chess_Engine) 
* [**🏃 Boulogne Half Marathon Analysis**](https://github.com/tomcuel/Boulogne_Half_Marathon_Analysis): Clustering of runner pacing strategies, Tkinter and SQL database
* [**🤖 Continual Learning Experiments**](https://github.com/tomcuel/Continual_Learning_Experiments): Replay-based, regularization-based, and architectural approaches (Progressive Networks and Dynamically Expandable Networks)
* [**🎄 Advent Of Code**](https://github.com/tomcuel/Advent_Of_Code): Algorithmic problem-solving and programming challenges

### 📚 Other Study Projects 
[🔗 Repository](https://github.com/tomcuel/Study_Projects) covering applied mathematics, numerical methods, optimization, statistics and scientific computing:
* **Bayesian Filtering**: Kalman and Extended Kalman filters, Monte-Carlo and particle filter for robot localization, Cramér-Rao bounds and angle-measurement optimization
* **Discrete Optimization**: shortest path under constraints, branch&bound, MTZ formulation,Subtour Elimination, Julia and Gurobi
* **Deep Learning I**: MLP, CNN, LSTM and Transformers (scratch and pretrained, classification, deep dream, style transfer, super resolution, autoregressive music generation)
* **Markov Decision Processes**: Airline seat allocation as a finite-horizon MDP: reproduction of Brumelle & McGill (1993), EMSRa/EMSRb heuristics, and Lee & Hersh arrival-order extension
* **Differentiable Optimization**: Newton's method and proximal methods for image deblurring
* **Finite Element Methods & PDEs**: MATLAB (using Gmsh) simulations of Poisson and Navier–Stokes equations, including Dirichlet/Neumann boundary conditions and fluid flow around a backward-facing step, with a C++ implementation of the Neumann problem
* **Optimal Trajectory Planning**: C++ trajectory optimization and vehicle dynamics
* **Statistical Learning**: R-based EDA, PCA and classification on the Raisin dataset
* **Time Series Analysis**: Real-estate market analysis using trend/seasonality decomposition and ARIMA models
* **GPX Data Analysis**: Analysis of GPS measurement errors for the French preparatory-class TIPE project