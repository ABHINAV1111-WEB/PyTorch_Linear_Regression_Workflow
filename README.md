# PyTorch Linear Regression Workflow 

This project demonstrates an **end-to-end Machine Learning pipeline in PyTorch**, covering data preparation, model training, evaluation, and saving/loading model checkpoints for deployment.  
It was developed entirely in **Google Colab** and showcases how PyTorch enables reproducible and scalable ML workflows.

---

##  Project Overview
- Built a simple **linear regression model** using `nn.Linear(in_features=1, out_features=1)`.
- Trained the model on synthetic data (`y = 0.7x + 0.3`) using **Stochastic Gradient Descent (SGD)**.
- Implemented a full training loop:
  - Forward pass
  - Loss calculation
  - Backward pass (`loss.backward()`)
  - Optimizer step (`optimizer.step()`)
- Saved the trained model checkpoint to: models/01_pytorch_workflow_model_01.pth

- - Reloaded the model for inference and evaluation.
##  Tech Stack
- **Language**: Python  
- **Frameworks**: PyTorch  
- **Environment**: Google Colab  
- **Core Concepts**: Linear Regression, Training Loop, Loss Optimization, Model Saving/Loading  

---

## Results
- Model successfully learned the mapping `y = 0.7x + 0.3` with minimal loss.  
- Demonstrated reproducible training and deployment workflow.  
- Visualized predictions vs ground truth using Matplotlib.


