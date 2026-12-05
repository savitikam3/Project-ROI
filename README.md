Project-ROI \
The project focuses on coming up with a strategy to improve ROI of an advertising firm. It includes data cleaning, feature engineering and EDA. Two random forest models were built: One to predict sales and other one to predict revenue. Using these models, two strategies were suggested to increase overall ROI.

Key Features \
i)EDA 

Did univariate and multivariate analysis to learn distribution of variables and how they are related to each other. Did segmentation analysis based on campaigns, banner size and placements.

ii)ML models built \
For sales \
1)Decision Tree- R2 score (train)=1, R2 score(test)=0.96\
              <tab> RMSE(train)=0, RMSE(test)=2977.23    --- Overfitting model\
2)Linear Regression- R2 score (train)=0.71, R2 score(test)=0.74 \
                RMSE(train)=6516.49, RMSE(test)=7563.44 \
3)XGBoost - R2 score (test)=0.58   --- Worse than Linear regression \
4)Random Forest Regressor- R2 score(train)=0.99, R2 score(test)=0.97 \
               RMSE(train)=903.59, RMSE(test)=2346.61          --- Generalizes well, high R2 score and least RMSE. Selected!

For revenue \
Random Forest Regressor- R2 score(train)=0.99, R2 score(test)=0.98 \
                         RMSE(train)=5.24, RMSE(test)= 13.91    ---Generalizes well.Selected! 

Dataset \
You can find dataset here https://github.com/savitikam3/Project-ROI/blob/main/online_advertising_performance_data.csv

Results  

ROI improvement strategies: \
Strategy1: Using banner size 300x250 and placement 'abc' for campaign number 1 would increase ROI by 2.66% and overall post click sales by 5.95%.(As predicted by the Random forest models built)

Strategy2: Using the same banner size as in Strategy1 and placement 'mno' for campaign number 2 would increase ROI by 5.16% and overall post click sales by 3.22%. Moreover, it reduces revenue by 1.84%.
