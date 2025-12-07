# Machine Learning and Data Structures Learning Repository

This repository serves as a comprehensive collection of hands-on machine learning projects, data structures lecture materials, and supporting datasets. It combines practical coding exercises with theoretical foundations, making it an all-in-one resource for anyone building expertise in data science and computer science fundamentals.

## Repository Overview

This collection brings together two important domains of computer science education: applied machine learning with real-world datasets and fundamental data structures with algorithmic problem-solving. The repository contains ready-to-run Jupyter notebooks demonstrating various ML techniques alongside structured lecture materials covering essential data structures and algorithms.

## Machine Learning Notebooks

### Python Libraries and Fundamentals

**3Jul_Pandas_intro_.ipynb**  
Introduction to the Pandas library for data manipulation and analysis. Covers DataFrames, series, indexing, filtering, and basic operations essential for working with structured data in Python.

**20July_Numpy.ipynb**  
Comprehensive tutorial on NumPy arrays, mathematical operations, broadcasting, and vectorized computations. This notebook forms the foundation for numerical computing in Python.

**20July_Pandas.ipynb**  
Advanced Pandas operations including data cleaning, transformation, grouping, merging, and time series analysis. Practical examples demonstrate real-world data wrangling techniques.

**22July_Matplotlib and Stats.ipynb**  
Data visualization using Matplotlib combined with statistical analysis. Covers plotting techniques, customization, and statistical measures for exploratory data analysis.

### Regression Models

**4Jul_Regression.ipynb**  
Linear regression fundamentals including simple and multiple regression, model fitting, evaluation metrics like R-squared and RMSE, and residual analysis.

**10Jul_House_Price_Prediction.ipynb**  
Real-world application of regression techniques to predict house prices. Includes feature engineering, model training, validation, and performance evaluation using actual housing market data.

**11July_Petrol_Consumption_Prediction.ipynb**  
Predicting petrol consumption patterns using regression models. Demonstrates handling continuous target variables and interpreting model coefficients in a practical context.

### Classification Algorithms

**4Jul_Confusion_matrix and Classification Metrics.ipynb**  
Understanding classification model evaluation through confusion matrices, precision, recall, F1-score, ROC curves, and AUC metrics. Essential for assessing classifier performance.

**6July_LogReg.ipynb**  
Logistic regression for binary classification problems. Covers odds ratios, sigmoid functions, decision boundaries, and probability predictions.

**6July_KNN -Ex1.ipynb**  
K-Nearest Neighbors algorithm implementation. Explores distance metrics, choosing optimal k values, and the impact of feature scaling on KNN performance.

**10July_Diabetic_patients_classification.ipynb**  
Medical classification task predicting diabetes in patients. Demonstrates working with healthcare data, handling class imbalance, and model validation techniques.

**11Jul_WineQuailty_Classification.ipynb**  
Multi-class classification of wine quality ratings. Shows techniques for ordinal classification problems and feature importance analysis.

**15July_Titanic_Survivor_Prediction.ipynb**  
Classic Kaggle dataset for predicting Titanic passenger survival. Comprehensive example covering data preprocessing, categorical encoding, missing value imputation, and model comparison.

### Support Vector Machines

**10July_SVM.ipynb**  
Support Vector Machine fundamentals including linear and non-linear kernels, margin optimization, and the kernel trick. Explores how SVMs find optimal decision boundaries.

### Tree-Based Models

**8July_Decision_Trees.ipynb**  
Decision tree classification and regression. Covers information gain, Gini impurity, tree pruning, and visualization of decision rules.

**8July_Random Forest.ipynb**  
Ensemble learning through Random Forests. Demonstrates bootstrap aggregating, feature randomization, out-of-bag error estimation, and handling overfitting.

### Clustering

**17July_KMeans.ipynb**  
Unsupervised learning with K-Means clustering. Covers centroid initialization, elbow method for choosing k, silhouette scores, and cluster interpretation.

### Feature Engineering

**24July_Feature_Engineering_Techniques.ipynb**  
Advanced feature creation and transformation methods. Includes encoding categorical variables, scaling numerical features, polynomial features, and dimensionality reduction techniques.

## Data Structures Lecture Materials

### Core Data Structures (Lectures 1-19)

**DS_Lecture_1.pdf through DS_Lecture_19.pdf**  
Comprehensive coverage of fundamental data structures including:
- Arrays and linked lists
- Stacks and queues
- Hash tables and dictionaries
- Basic tree structures
- Sorting and searching algorithms
- Algorithm complexity analysis (Big O notation)
- Recursion and dynamic programming foundations

### Advanced Data Structures

**Lec 20 (Trees and Binary Trees).pdf**  
Binary tree fundamentals, tree traversals (inorder, preorder, postorder), properties of binary trees, and recursive tree operations.

**Lec 21 (Binary Seach Trees).pdf**  
Binary Search Tree operations including insertion, deletion, searching. Analyzes BST performance and balancing considerations.

**Lec 22_23 (AVL Trees).pdf**  
Self-balancing AVL trees with rotation operations. Covers maintaining balance factors, single and double rotations, and guaranteed O(log n) operations.

**Lec 24_25 (Red Black Trees).pdf**  
Red-Black tree properties and balancing rules. Explores color-based balancing strategies and comparison with AVL trees.

**Lec 26_27 B Trees.pdf**  
Multi-way search trees for database and filesystem applications. Covers B-tree insertion, deletion, and disk-based data structure optimization.

**Lec 28_29 Binomial Heaps.pdf**  
Binomial heap data structure for priority queue operations. Analyzes heap merging, decrease-key operations, and amortized complexity.

**Lec 30_31 Elementary Graph Algorithms.pdf**  
Graph representations (adjacency matrix vs. adjacency list), breadth-first search (BFS), depth-first search (DFS), and topological sorting.

**Lec 33 MST.pdf**  
Minimum Spanning Tree algorithms including Kruskal's and Prim's algorithms. Applications in network design and optimization.

**Lec 34_35 SSSP.pdf**  
Single-Source Shortest Path algorithms covering Dijkstra's algorithm, Bellman-Ford algorithm, and handling negative edge weights.

## Datasets

### Classification Datasets

**diabetes.csv**  
Medical dataset for diabetes prediction containing patient health metrics and diagnostic outcomes.

**iris.csv**  
Classic iris flower dataset with measurements for three species. Perfect for learning classification basics.

**titanic_train.csv**  
Titanic passenger data including demographics, ticket information, and survival outcomes.

**winequality-red.csv**  
Wine quality ratings with chemical composition features for classification or regression tasks.

**customers.csv**  
Customer segmentation data for clustering and pattern analysis.

### Regression Datasets

**Housing.csv**  
Real estate data for house price prediction including property features and neighborhood characteristics.

**house_price2.csv**  
Alternative housing dataset with different feature sets for regression modeling.

**petrol_consumption.csv**  
Petrol consumption data with factors affecting fuel usage patterns.

**insurance_data.xlsx**  
Insurance claim data in Excel format for practice with different file types.

## Supporting Materials

### Visualization Resources

Multiple PNG files (DT_example.png, dt1.png, dt2.png, kmeans1.png, knn1.png, log_reg1.png, log_reg2.png, reg1.png through reg5.png, rf1.png, svm1.png through svm8.png) provide visual aids for understanding algorithms, decision boundaries, and model behavior.

### Presentation Materials

**Introduction_to_ML.pptx**  
PowerPoint presentation introducing machine learning concepts, terminology, and workflow.

## Learning Path Recommendations

### For Machine Learning Beginners
1. Start with Python libraries: NumPy and Pandas notebooks
2. Learn visualization with Matplotlib notebook
3. Begin with simple regression (4Jul_Regression.ipynb)
4. Move to classification metrics and confusion matrices
5. Try supervised learning algorithms: Logistic Regression, KNN, Decision Trees
6. Explore ensemble methods with Random Forest
7. Practice with real datasets: Titanic, House Prices, Diabetes
8. Study advanced techniques in Feature Engineering notebook

### For Data Structures Students
1. Review fundamentals in DS_Lecture_1 through DS_Lecture_19
2. Study tree structures starting with binary trees (Lecture 20)
3. Learn balanced trees: AVL and Red-Black (Lectures 22-25)
4. Understand advanced structures: B-Trees and Binomial Heaps
5. Master graph algorithms in Lectures 30-35
6. Focus on algorithm complexity and optimization throughout

## Technical Stack

All machine learning notebooks use:
- **Python 3.x** for programming
- **NumPy** for numerical computations
- **Pandas** for data manipulation
- **Matplotlib/Seaborn** for visualization  
- **Scikit-learn** for ML algorithms and evaluation metrics
- **Jupyter Notebook** for interactive development

## Skills Demonstrated

This repository showcases proficiency in:

**Machine Learning**
- Supervised learning (regression and classification)
- Unsupervised learning (clustering)
- Model evaluation and validation
- Feature engineering and preprocessing
- Hyperparameter tuning
- Ensemble methods

**Data Science**
- Exploratory data analysis (EDA)
- Data cleaning and transformation
- Statistical analysis
- Data visualization
- Working with real-world messy datasets

**Computer Science Fundamentals**
- Data structure implementation and analysis
- Algorithm design and complexity
- Tree and graph algorithms
- Optimization techniques
- Problem-solving strategies

## Use Cases

This collection is valuable for:
- **Students** learning machine learning and data structures
- **Self-learners** building practical data science skills
- **Interview preparation** for ML and algorithms positions
- **Quick reference** for implementing common ML techniques
- **Teaching materials** for instructors and bootcamps
- **Portfolio projects** demonstrating hands-on experience

## File Organization

Files are organized chronologically by date (July 2024 timeframe) for the ML notebooks, suggesting a structured learning progression. Data structure lectures follow a logical curriculum from basic to advanced topics. All datasets are included in the repository for immediate experimentation.

## Getting Started

To use these materials:

1. Clone or download the repository
2. Ensure Python 3.x and Jupyter Notebook are installed
3. Install required libraries: `pip install numpy pandas matplotlib scikit-learn`
4. Open any notebook in Jupyter: `jupyter notebook filename.ipynb`
5. Run cells sequentially to see code execution and outputs
6. Experiment by modifying parameters and trying different approaches
7. Review PDF lectures for theoretical understanding

## Key Learning Outcomes

After working through this repository, learners will be able to:

- Implement common machine learning algorithms from scratch and using libraries
- Preprocess and prepare datasets for modeling
- Evaluate model performance using appropriate metrics
- Understand when to apply different algorithms
- Visualize data and model results effectively
- Comprehend core data structures and their use cases
- Analyze algorithm complexity and optimize solutions
- Apply theoretical knowledge to practical problems

## Notes for Learners

These materials represent hands-on practice with standard datasets and problems. They emphasize:
- Learning by doing through executable code
- Understanding concepts through visualization
- Comparing different approaches on same problems
- Building intuition for algorithm behavior
- Connecting theory (lecture PDFs) with practice (notebooks)

Each notebook is self-contained, allowing you to jump into topics of interest while still following a logical progression for comprehensive learning.

---

*This repository documents practical machine learning exercises and data structures education, providing a solid foundation in both applied data science and computer science fundamentals.*
