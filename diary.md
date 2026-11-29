# Diary

## Week 1 | Oct 6rd - Oct 10th
started to create my proposal for my portfolio and research some datasets that I wanted to use for my portfolio. Also, after deciding to focus my attention of my project about 
phishing website detection and how to identify potentially harmful websites I then looked on kaggle for my dataset that will assist me to train my model to complete the task of 
detecting harmful websites. Within the dataset I found that it had features and a result indicating weather a website is harmful or not and I also explored how I can learn more 
about Jupyter notebook. 
  
## Week 2 | Oct 13th - Oct 17th
on week 2 I focused learning how to do Jupyter notebook and I started out by preparing the data for machine learning by loading the csv using Pandas and looked at the rows, 
columns and data types. I then found issues with some of the columns names having blank white spaces which caused my code not to work the way I wanted it to which I learned to 
clean that up. Finally, I took the features that the dataset had and split those up into something called the 80/20 split which was for the model so that 80% went to training the  model and the other went to testing the model.

### for reference of where I learned the 80/20 split
* https://www.geeksforgeeks.org/machine-learning/splitting-data-for-machine-learning-models/

## Week 3 | Oct 20th - Oct 24th
During week three I started by developing and also training my models and the first model that I looked at was in the supervised classification type of machine learning which was  taught to us in class which was logistic regression to see what it can be used for and I mainly looked at it as my baseline for my project. I then moved onto looking at decision  tree machine learning and then Random Forest model which is where I ended up and choose for my final model. I started to train my model by using scikit-learn to train my model and generate predictions by using the dataset. I looked at all three models and tried to find their accuracies and their classification reports which had the precision. Overall I found that Random Forest model was the most accurate model for my project.

  
## Week 4 | Oct 27th - Oct 31th
Another thing I worked on was the five fold cross validation this was used when I was checking how consistently my models performed across different splits of the dataset. It works by splitting the data into training and testing data into five fold and the training the model on four folds and testing the rest on the last fold. Also this process repeats five times so that each of those folds is used of testing only once. Finally I looked at the average accuracy and phishing recall to get a better understanding of each of my models performed in the end.

## Week 5-8 | Nov 1st - Nov 30th
Over these weeks I focused on finishing my portfolio and then I finished my five fold cross validation which completed my code. 

Another thing I did was looking at the feature importance in my Random Forest model to find out that which of those features had the biggest impact on its predictions. Some of the most important features that I found were SSLFinal_State and URL_of_Anchor. 

Furthermore, I then saved my Random Forest model and used joblib to do that which this was done because I can then load it again and also produce the same accuracy as I did before. After Completing most of my work towards this project I submitted my draft. 

Finally I moved to finishing up my diary, GitHub readme, results of the models and created my slide show to explain this project Infront on the class.




