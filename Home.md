# **Welcome to the Sudan-Horizon-Scanner wiki!**
***

## **Exploration_ Technical Team (software developed by):**

* Wigdan Seedahmed: Team Lead and Software Architect
* Isra Bashir: Software Developer and System Designer
* Islam Mohamed Ali: Data Scientist
* Anjom Yagoup: Statistician
* Nihal Ibrahim: Software Developer

## **Software Design**
The system consists of two components: an AI component and an application/website component responsible for showcasing the AI.

### **The AI Component**

#### **Data collection**

In the initial phase, data will be gathered from various sources, such as Kaggle, GitHub, social media, news articles, and official documents. This data will serve as the foundation for designing, developing, and training the model for tasks like sentiment analysis, text classification based on specific issues, summarization, and gap assessment.

#### **Data cleaning and labelling**

In the second phase, the collected data will undergo a cleaning process to identify relevant information and eliminate irrelevant data. It will then be labeled for both sentiment analysis and text classification. Sentiment analysis will involve categorizing the data into three labels: negative, neutral, and positive. For text classification, a predefined list of approved issues will be used. The goal is to have a minimum of 10,000 labeled data outputs. There are two methods for manual labeling: using focus groups consisting of three individuals and applying the "best 2 out of 3" method, or employing expert content analysis.

#### **Data Augmentation**

The fourth stage will consist of two phases as well. 

In the first phase, the focus will be on training the BERT (Bidirectional Encoder Representations from Transformers) model to learn a new language. This will involve training and validating the augmented data, with the goal of creating a BERT model specifically tailored for the language of the target country. 

Once the language-specific BERT model is created, the second phase will involve utilizing the model for tasks such as sentiment analysis, text classification, and summarization. The trained model will be applied to analyze and categorize texts based on sentiment, classify them according to predefined categories, and generate concise summaries.

#### **Emerging Issue Model: Training and Validation**

The fourth stage will consist of two phases as well. 

In the first phase, the focus will be on training the BERT (Bidirectional Encoder Representations from Transformers) model to learn a new language. This will involve training and validating the augmented data, with the goal of creating a BERT model specifically tailored for the language of the target country. 

Once the language-specific BERT model is created, the second phase will involve utilizing the model for tasks such as sentiment analysis, text classification, and summarization. The trained model will be applied to analyze and categorize texts based on sentiment, classify them according to predefined categories, and generate concise summaries.

#### **Gap Assessment Model: Training and Validation**

In the fifth stage, the focus will be on creating a gap assessment model. This model will analyze the data and provide insights into emerging issues, as well as identify and evaluate the existing projects that aim to address these issues. The gap assessment model will help identify areas where there is a need for further intervention or improvement, highlighting the gaps between current efforts and the desired outcomes. This analysis will provide valuable information for decision-making and prioritizing future projects to effectively tackle the identified issues.

#### **Testing and Evaluation**

In the final stage, the focus will be on testing and evaluating the output of the BERT model. The model's performance will be assessed to determine its effectiveness in sentiment analysis, text classification, and summary tasks. This evaluation will involve comparing the model's predictions with known ground truth labels and assessing metrics such as accuracy, precision, recall, and F1 score. Based on the evaluation results, modifications and adjustments may be made to further improve the model's performance and address any identified limitations or issues. This iterative process of testing, evaluating, and refining the model will help ensure its reliability and effectiveness in real-world applications.