# financial-distress-regression
Comparing LR, RF, XGBoost and SVR with and without PCA on the Financial Distress dataset

**Project background**

Financial distress occurs when a company struggles to meet its financial obligations, and it can end in bankruptcy. Detecting it early helps managers, investors and lenders act before losses grow. This project uses machine learning regression to predict a company's financial distress score from its financial and non-financial characteristics.

**Research goal**

To develop and compare regression models that predict corporate financial distress from historical financial data, and to evaluate the effect of PCA on their performance.

Research questions
- Which of the four models (Multiple Linear Regression, Random Forest, XGBoost, SVR) predicts financial distress most accurately?

- Does PCA retaining 95% of the variance improve or reduce performance?

- Which features are most influential in the predictions?

- How does a chronological split affect performance compared with a random split?
Why is regression appropriate?

The target is a continuous **numerical score**, so regression predicts how strong or weak a company's position is, not only whether it is distressed. This keeps information that would be lost by converting the score into two classes.

**Main challenges**
- Repeated companies: random splits can place the same company in both training and test sets.
- Extreme values: the target has a very large maximum that can strongly affect errors.
- Multicollinearity: 20 feature pairs have corr > 0.9 in periods 1 - 11.
- MAPE: target values at or near zero can make this metric very large.
