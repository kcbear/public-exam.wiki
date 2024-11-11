ML
- regression/classification/deep learning
- Azure Automated ML
- Azure Solution Designer

### Data preparation
1. Normalization, scale data, cleaning data
2. ML algorithm cheat sheet, aka.ms/micheatsheet
![image](https://github.com/user-attachments/assets/52f22d50-6ee3-4f6d-b3e0-1813b766a5d8)
3. label: to be predicted, feature: input



### Regression pipeline
![image](https://github.com/user-attachments/assets/17bc8576-65c7-4b15-9c9e-6e76ea9f7be2)

- compute type
1. Compute instances, Compute clusters, Kubernetes clusters, and Attached computes

- evaluate_model
1. R2 score (coefficient of determination)/ higher/ better
2. Root_Mean_Squared_Error/ larger/ worse

- deploying/endpoint/Test
1. Model > Deploy > web service > computer type: Azure container instance 
2. enter data and real time endpoint to test model

### Classification pipeline
1. confusion matrix/truth table over labels, (2)^2. complexity
2. ![image](https://github.com/user-attachments/assets/568d8029-971c-48d5-94d2-cdfaf2b61453)
3. training pipelines: using a dataset to train a model.
4. inference pipelines, make predictions. A web service output, MD pipeline, TD pipeline, NO evaluation model as it's not useful in making predictions, A web service input with the same features and label

![image](https://github.com/user-attachments/assets/f1c7c326-d7b6-491b-8e5b-791f5ab874cd)

5. deploy in AKS/Azure container instance
6. real time and batch pipeline options
7. workspace > Designer > Component > drag and drop below:
- Sample Data
- select columns in Dataset/include/exclude
- clean missing data, exclude the column you are going to predict
- normalize data, 
- split data, faction of rows. 0.7 means 70% used for training
- Two class logistic regression
- train Model, include the column to tell the model try to predict such column
- Score model, link with Train Model and Split data (usage portion)
- drop evaluate model
![image](https://github.com/user-attachments/assets/42aa71dc-05b2-4960-8dc9-a73ed784a950)

- evaluation results: ROC curve, Precision-recall curve, Lift Curve, **confusion matrix**


8. create real-time inference pipeline,
- 'Web service input', move linkage to from 'Select columns in dataset' to 'Apply Transformation' 
- exclude the prediction column under 'Select columns in dataset'
- delete evaluate modudle
- Run new experiment 
- > Deploy!, compute type to Azure container instance
- > Endpoints, > Test, result as "Scored Labels"
![image](https://github.com/user-attachments/assets/07c8b9a0-2586-4805-8c4c-a9ff7e739000)


### Clustering model
- the test only requires you to know evaluation metrics for classification and regression
- K-Means clustering
![image](https://github.com/user-attachments/assets/84e9162b-db06-479c-9bcc-f6894414bbbc)
- Algorithm options: number of centroids to change the number of cluster


### Exam Tips
- terminology: data set, label, 
- Azure automated ML & Azure ML designer: 
For Azure AI-900, it’s enough to recognize that Automated ML is for quick, automated solutions, while ML Designer allows for custom workflows through a visual interface.

- Types of ML
1. regression: predict a numerical value
2. classification: predict a category or class
3. clustering: group similar 
4. deep learning: identifying patterns in unstructured data 

- Data preparation
1. clean/normalize/split: training and validation set

- Model deployment
1. inference pipelines for others to use and make predictions/access REST API and key
2. Azure Container Instance: for testing or a small deployment
3. Azure Kubernetes in any sort of non‑testing scenario


