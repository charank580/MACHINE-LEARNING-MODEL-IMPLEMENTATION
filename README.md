# MACHINE-LEARNING-MODEL-IMPLEMENTATION

*COMPANY*: CODTECH IT SOLUTIONS

*NAME*: KEMIDI SRI CHARAN

*INTERN ID*: CT04DY1913

*DOMAIN*: PYTHON PROGRAMMING

*DURATION*: 4 WEEKS

*MENTOR*: NEELA SANTHOSH

##In this task, we implemented a predictive machine learning model using Python and scikit-learn to classify survival outcomes of passengers in the Titanic dataset, demonstrating the full workflow of a supervised learning problem from data preprocessing to model evaluation and visualization. We began by loading the dataset using the Seaborn library and selected relevant features such as passenger class, sex, age, number of siblings/spouses, number of parents/children, fare, and the target variable survived. Data preprocessing included handling missing values by dropping incomplete rows and encoding the categorical 'sex' feature into numeric values using LabelEncoder. To improve model performance, numerical features were standardized using StandardScaler. The data was then split into training and testing sets using train_test_split to ensure the model could be evaluated on unseen data. We trained a Random Forest Classifier, an ensemble learning method that combines multiple decision trees to improve predictive accuracy and reduce overfitting, on the training set. After training, the model was used to make predictions on the test set, and its performance was evaluated using accuracy score, a confusion matrix, and a classification report containing precision, recall, and F1-score metrics, providing a detailed view of how well the model performed for each class. For better visualization and interpretability, the confusion matrix was plotted as a heatmap using Seaborn, offering a clear graphical representation of correct and incorrect predictions. The main libraries used for this task included Pandas for data handling, NumPy for numerical operations, scikit-learn for model implementation and evaluation, and Matplotlib and Seaborn for visualization. To execute the task, the code is run in a Jupyter Notebook, where each step—from loading data and preprocessing to model training, prediction, and evaluation—is contained in separate cells, allowing all outputs, including metrics and plots, to appear inline. The final outputs demonstrate the model’s effectiveness: the accuracy score provides an overall measure of prediction correctness, the confusion matrix shows true positives, true negatives, false positives, and false negatives, and the classification report gives a detailed breakdown of performance per class. Together with the heatmap, these outputs confirm that the model successfully predicts Titanic survival based on passenger features. This task showcases a complete machine learning workflow in a practical, easy-to-follow notebook, emphasizing data preprocessing, training, evaluation, and visualization, making it fully submission-ready.

#OUTPUT:

<img width="1536" height="1024" alt="Image" src="https://github.com/user-attachments/assets/17b6d9b4-e2a5-4a73-8fd4-1ba636aef43c" />
