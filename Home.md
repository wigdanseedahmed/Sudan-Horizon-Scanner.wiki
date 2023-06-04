# **Welcome to the Sudan-Horizon-Scanner wiki!**
***

## **Exploration_ Technical Team (software developed by):**

* Wigdan Seedahmed: Team Lead and Software Architect
* Isra Bashir: Software Developer and System Designer
* Islam Mohamed Ali: Data Scientist
* Anjom Yagoup: Statistician
* Nihal Ibrahim: Software Developer

## **Software Design**

### **Data collection **

The first stage is to collect data to be used in the designing, developing, and training phase of the model that will be then used for sentiment analysis, text classification (according to the issues), summary, and gap assessment. Data will be collected from different sources including but not limited to kaggle, GitHub, social media, news articles, and official documents.

### **Data cleaning and labeling**

The second stage the data will be cleaned to determine which data is relevant and which is not. Then labeled for both the sentiment analysis and the text classification. The sentiment analysis will have three labels; negative, neutral, and positive. The text classification will be a predefined list of the issues that is approved by the team. The number of data outputted should not be less than 10,000. Their are two methods of manually labeling data, by using focus groups made of 3 people and using the best 2 out of 3 method, or by using an expert content analysis.

### **Data Augmentation **

The third stage will be increasing the data. This stage will have to phases, the first one will be writing a model using IDF to do the sentiment analysis and text classification for more than 1,000 texts. The second phase will be to manual confirm that the labeling has been done corrected. Once confirmed, the the data augmented in the end should be over 500,000 texts. 

### **Emerging Issue Model: Training and Validation**

The fourth stage will also be divided into two. The first phase will focus on training the BERT model into learning a new language, this will be done by training and validating the data already augmented, by the end of this phase we will have created a BERT model tailored for the language of the country we are targeting. The next phase will be to use the model for sentiment analysis, text classification, and summary.

### **Gap Assessment Model: Training and Validation**

The fifth stage will be to create a gap assessment model that will shed light on the emerging issue, and what has been done and/or is currently being done in terms of projects to aid in solving the issue.

### **Testing and Evaluation **

The final stage will be to test and evaluate the output of the BERT model and to determine whether any modification and adjustments will be made.