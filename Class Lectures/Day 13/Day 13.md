Day 13 \u2014 Multiple Regression (Least Squares)
Class Lectures \u2014 Statistics I

=====================================================================
SIMPLE LINEAR REGRESSION (review, one predictor x)
=====================================================================

Model:      yhat = b0 + b1*x

Least squares: choose b0, b1 to minimize SSE = SUM((yi - yhat i)^2)

b1 = SUM((xi - xbar)(yi - ybar)) / SUM((xi - xbar)^2)
b0 = ybar - b1*xbar

where xbar = mean of x, ybar = mean of y.

b0 = y-intercept (expected y when x = 0)
b1 = slope (change in y per 1-unit change in x)

Residual:   ei = yi - yhat i
SSE  = SUM(ei^2)                              (unexplained sum of squares)
SSR  = SUM((yhat i - ybar)^2)                 (explained sum of squares)
SST  = SUM((yi - ybar)^2) = SSR + SSE         (total sum of squares)
R^2  = SSR / SST = 1 - SSE/SST                (fraction of variation in y explained by x)

Example table:
  X | Y
  3 | 7
  5 | 12
  5 | 10
  6 | 13
  8 | 20
 12 | 28
 13 | 25
 15 | 34

Regression line:  y = 0.6191 + 2.15x
Predict Y for X=7:  y = 0.6191 + 2.15(7) = 15.6691


=====================================================================
MULTIPLE LINEAR REGRESSION (two or more predictors)
=====================================================================

Simple linear regression uses ONE predictor (x).
Multiple regression uses TWO OR MORE predictors (x1, x2, ... xk) to explain y.
The fitted line becomes a fitted plane (or hyperplane).

The multiple regression model:
  yhat = b0 + b1*x1 + b2*x2 + ... + bk*xk

What each part means:
  yhat   predicted (fitted) value of y
  b0     y-intercept: expected y when all x's = 0
  b1...bk partial regression coefficients: expected change in y for a
          1-unit increase in xj, holding all other predictors fixed
          (ceteris paribus)
  x1...xk predictor / independent variables
  epsilon (error term): the part of y the model does not explain

Least squares: pick b0...bk to minimize SSE
  SSE = SUM((yi - yhat i)^2)
      = SUM((yi - (b0 + b1*xi1 + ... + bk*xik))^2)

Matrix form (normal equations solution):
  b = (X'X)^-1 X'y

X = n x (k+1) design matrix with a leading column of 1's (intercept)
y = n x 1 response vector
b = (k+1) x 1 coefficient vector

Simple vs. multiple regression:
  Simple:     yhat = b0 + b1*x       (one predictor, a line in 2-D)
  Multiple:   yhat = b0 + b1*x1 + ... + bk*xk  (k predictors, a plane in (k+1)-D)

Interpreting coefficients:
  Each bj is the expected change in y for a one-unit change in xj,
  holding every other predictor constant. Do NOT interpret a coefficient
  in isolation when predictors are correlated.

Fit: R-squared and Adjusted R-squared:
  R^2 = 1 - SSE / SST, where SST = SUM((yi - ybar)^2)
  R^2 = fraction of variation in y explained by the model
  Adjusted R^2 penalizes adding predictors that do not improve the model

Assumptions (LINE):
  L Linearity:   relationship between y and each x is linear
  I Independence: observations are independent
  N Normality:   residuals are approximately normal
  E Equal variance: constant residual spread (homoscedasticity)


=====================================================================
WORKED EXAMPLE: Total cholesterol vs Age and Saturated fat
=====================================================================

Data (n = 12):
  Obs   Age   SatFat  Chol
   1    45     20     218
   2    52     12     208
   3    48     18     217
   4    60     14     225
   5    55     22     238
   6    50     16     215
   7    47     24     230
   8    63     13     227
   9    58     15     225
  10    44     21     218
  11    53     17     222
  12    59     19     236

Least-squares solution:
  b = (X'X)^-1 X'y
  b0 = 99.30,  b1 (Age) = 1.515,  b2 (SatFat) = 2.496

Regression equation:
  Cholesterol = 99.30 + 1.515*Age + 2.496*SatFat

Interpretation:
  Holding saturated fat fixed, each 1-year increase in age raises expected
  cholesterol by about 1.515 mg/dL.
  Holding age fixed, each 1-unit increase in saturated fat raises expected
  cholesterol by about 2.496 mg/dL.


=====================================================================
1) ANOVA TABLE (Analysis of Variance)
=====================================================================

Source      DF     Adj SS     Adj MS      F-Value   P-Value
Regression   2   841.14    420.57      3388.1    < 0.001
Error        9      1.12      0.124        \u2013         \u2013
Total       11    842.25        \u2013         \u2013         \u2013

Hand calculation:

Step 1: Means
  ybar = SUM(y)/n = 2646/12 = 220.50
  x1bar (Age) = 636/12 = 53.00
  x2bar (SatFat) = 201/12 = 16.75

Step 2: Total Sum of Squares (SST)
  SST = SUM((yi - ybar)^2) = 842.25
  (Total variation in cholesterol around its mean)

Step 3: Fit model and get yhat
  yhat i = 99.30 + 1.515*(age i) + 2.496*(satfat i)
  Example Obs 1: yhat = 99.30 + 1.515(45) + 2.496(20) = 217.40

Step 4: Residuals and SSE
  ei = yi - yhat i
  SSE = SUM(ei^2) = SUM((yi - yhat i)^2) = 1.12
  (Unexplained variation)

Step 5: Regression Sum of Squares (SSR)
  SSR = SST - SSE = 842.25 - 1.12 = 841.13
  SSR = SUM((yhat i - ybar)^2)
  Check: SSR + SSE = 841.13 + 1.12 = 842.25 = SST

Step 6: Degrees of freedom
  DF Regression = k = 2
  DF Error = n - k - 1 = 12 - 2 - 1 = 9
  DF Total = n - 1 = 11

Step 7: Mean Squares
  MSR = SSR / 2 = 420.57
  MSE = SSE / 9 = 0.124

Step 8: F-statistic
  F = MSR / MSE = 420.57 / 0.124 = 3388.1
  F on (2, 9) df, p < 0.001


=====================================================================
2) MODEL SUMMARY
=====================================================================

S          R-sq      R-sq(adj)   R-sq(pred)
0.351      0.9987    0.9984      0.9975

Formulas:
  S = sqrt(MSE) = sqrt(SSE/(n-k-1))
  R-squared = 1 - SSE/SST = 0.9987   (explains 99.9% of variation)
  Adjusted R-squared = 1 - (SSE/(n-k-1))/(SST/(n-1)) = 0.9984
  R-sq(pred) uses leave-one-out cross-validation (PRESS)


=====================================================================
3) COEFFICIENTS TABLE
=====================================================================

Term           Coef     SE Coef   T-Value   P-Value   VIF
Constant       99.30    1.52      65.3      < 0.001   \u2013
Age             1.515    0.021     73.5      < 0.001   1.48
SatFat          2.496    0.034     72.7      < 0.001   1.48

Formulas:
  SE Coef(bj) = sqrt(MSE * (X'X)^-1[j+1, j+1])
  T-Value = Coef / SE Coef
  P-Value from t-distribution with (n-k-1) df
  VIF(j) = 1 / (1 - R^2_j)


=====================================================================
4) RESIDUAL PLOTS
=====================================================================

Check the LINE assumptions by examining residuals:

  Residuals vs Fitted values   \u2014 random scatter, no pattern (linearity & equal variance)
  Residuals vs Age             \u2014 no curved pattern (linearity for Age)
  Residuals vs SatFat          \u2014 no curved pattern (linearity for SatFat)
  Histogram of residuals       \u2014 roughly bell-shaped (normality)

Interpretation:
  Holding saturated fat fixed, each additional year of age -> +1.515 mg/dL cholesterol.
  Holding age fixed, each additional gram of saturated fat -> +2.496 mg/dL cholesterol.
  Model explains 99.9% of variation (R-sq = 0.9987); Adj R-sq = 0.9984.
  Both VIFs ~1.48 (well below 5) -> multicollinearity not a concern.
  Overall F = 3387 on (2, 9) df, p < 0.001 -> regression is statistically significant.


=====================================================================
COEFFICIENT OF DETERMINATION: 1 VARIABLE vs 2 VARIABLES
=====================================================================

There is ONE R-squared per model. R-squared = fraction of variation in y explained.

R-squared = 1 - SSE / SST = SSR / SST
Adjusted R-squared = 1 - (SSE/(n-k-1)) / (SST/(n-1))
                  = 1 - (1 - R-squared) * (n-1)/(n-k-1)

n = observations, k = predictors. The penalty factor (n-1)/(n-k-1) gets
LARGER as k grows, so adding a predictor penalizes Adjusted R-squared more.
Adjusted R-squared only rises if the new predictor improves fit enough.

Side-by-side (Total cholesterol, n=12):

  Model                  Predictors(k)  R-squared  Adj R-sq   SSE     S(RMSE)   F (df)
  Cholesterol ~ Age            1       0.2237     0.1460   653.87   8.086     2.9 (1,10)
  Cholesterol ~ Age + SatFat   2       0.9987     0.9984     1.12   0.352   3388.1 (2,9)

Reading:
  ONE predictor (Age only, k=1):  R-sq = 0.2237 (~22% explained). Adj R-sq = 0.1460.
      F = 2.9, not significant.
  TWO predictors (Age + SatFat, k=2):  R-sq = 0.9987 (~99.9%). Adj R-sq = 0.9984.
      F = 3388.1, significant.

Why Adjusted R-squared is the right comparison:
  - Raw R-squared can never decrease when adding a predictor, so bigger models
    always look better by raw R-squared (0.2237 -> 0.9987).
  - Adjusted R-squared accounts for the extra predictor. Here it ALSO rises
    sharply (0.1460 -> 0.9984), proving SatFat adds real power, not noise.
  - Rule: pick the model with the highest Adjusted R-squared (and sensible
    R-sq(pred)), not the model with the most predictors.


=====================================================================
DOES ADDING A NEW VARIABLE MAKE THE MODEL BETTER?
=====================================================================

Three checks, in order:

1) Adjusted R-squared (fit vs. complexity trade-off)
   Adj R-sq = 1 - (SSE/(n-k-1)) / (SST/(n-1))
   - If adding a variable RAISES Adjusted R-squared, keep it.
   - If R-squared goes up but Adjusted R-squared goes DOWN, the variable
     only fits noise \u2014 do NOT keep it.
   Example: Age alone Adj R-sq = 0.1460. Adding SatFat -> 0.9984. SatFat helps.

2) Overall F-test (is the model useful at all?)
   H0: beta1 = ... = betak = 0   (no linear relationship)
   Ha: at least one betaj <> 0
   F = MSR / MSE on (k, n-k-1) df
   Reject H0 if p < 0.05 -> model is useful.
   Example: Age only F = 2.9 (NS). Age + SatFat F = 3388.1, p < 0.001 (useful).

3) Individual t-test for the NEW variable
   t = Coef / SE Coef, p-value from t(df = n-k-1)
   p < 0.05 -> the new variable contributes significantly beyond the others.
   Example: SatFat coef = 2.496, t = 72.7, p < 0.001 -> keeps.

Decision rule: KEEP the new variable ONLY IF:
   - Adjusted R-squared goes UP, AND
   - Overall F is significant (p < 0.05), AND
   - The new variable's own t-test is significant (p < 0.05), AND
   - VIF < 5 (no multicollinearity problem)
   Reject if Adjusted R-squared falls, or p > 0.05, or VIF too high.


=====================================================================
ANOVA TABLE AND F TEST FOR THE WHOLE MODEL
=====================================================================

Purpose: test whether the model as a whole has any linear relationship.

Hypotheses:
  H0: beta1 = beta2 = ... = betak = 0      (no linear relationship)
  Ha: at least one betaj <> 0   (at least one linear relationship)

ANOVA table:
  Source      DF      SS        MS             F-Value       P-Value
  Regression   k      SSR       SSR/k          MSR/MSE       p from F(k, n-k-1)
  Error   n-k-1      SSE       SSE/(n-k-1)      \u2013           \u2013
  Total    n-1      SST         \u2013           \u2013           \u2013

Test statistic:
  F = MSR / MSE
  MSR = SSR / k
  MSE = SSE / (n-k-1)

Degrees of freedom:
  Numerator DF = k   (number of predictors)
  Denominator DF = n - k - 1
  Total DF = n - 1

Note: simple linear regression (k=1) uses numerator DF = 1.

Decision rule:
  Reject H0 if F > F-critical OR p-value < alpha (usually 0.05).
  Reject H0 -> at least one predictor has a linear relationship with y.
  Fail to reject -> no linear relationship; model not useful.

Caution: rejecting H0 does NOT mean every predictor is important. It means
at least one is. Use individual t-tests to see which specific predictors matter.


=====================================================================
STEP-BY-STEP STATISTICAL ANALYSIS (Multiple Regression)
=====================================================================

Dataset: cholesterol (y) vs Age (x1) and Saturated fat (x2), n = 12.

Step 1: Formulate hypotheses
  For each predictor xj:
    H0: beta_j = 0   (no linear relationship with y)
    Ha: beta_j <> 0  (has a linear relationship with y)
  Overall model:
    H0: beta1 = ... = betak = 0
    Ha: at least one betaj <> 0

Step 2: Fit the model (least squares)
  yhat = b0 + b1*Age + b2*SatFat
  b = (X'X)^-1 X'y
  b0 = 99.30, b1 = 1.515, b2 = 2.496

Step 3: Calculate t-statistic for each coefficient
  t = Coef / SE Coef
  Constant: 65.3   Age: 73.5   SatFat: 72.7   (df = 9)

Step 4: Determine p-value
  df = n - k - 1 = 9
  All p-values < 0.001

Step 5: Calculate VIF
  VIF(j) = 1 / (1 - R^2_j)
  VIF Age = 1.48, VIF SatFat = 1.48 (both < 5, no multicollinearity)

Step 6: Final regression equation
  Cholesterol = 99.30 + 1.515*Age + 2.496*Saturated fat

Step 7: Compare p-value to alpha = 0.05
  Reject H0 if p-value < 0.05; otherwise fail to reject.
  All p-values < 0.05 -> REJECT H0 for both Age and SatFat.
  Overall F = 3388.1 on (2, 9) df, p < 0.001 -> reject overall H0.

FINAL CONCLUSION:
  REJECT H0: beta = 0 for both Age and Saturated fat.
  Both predictors are statistically significant.
  Final equation: Cholesterol = 99.30 + 1.515*Age + 2.496*Saturated fat


=====================================================================
CONFIDENCE AND PREDICTION INTERVALS
=====================================================================

Setting: x0 = Age = 50, SatFat = 18
  yhat0 = 99.30 + 1.515(50) + 2.496(18) = 219.997 ~ 220.0
  n = 12, k = 2, error df = 9, S = 0.351, t-crit (95%, df=9) = 2.262

1) Confidence Interval for the MEAN response
   Q: mean cholesterol for ALL people with Age=50, SatFat=18?
   CI = yhat0 ± t-crit * S * sqrt(x0' (X'X)^-1 x0)
   h = x0' (X'X)^-1 x0 = 0.1049
   SE(mean) = 0.351 * sqrt(0.1049) = 0.114
   CI = 219.997 ± 2.262 * 0.114 = 219.997 ± 0.257
   95% CI for mean: (219.74, 220.25)
   Interpretation: 95% confident true MEAN cholesterol is 219.74\u2013220.25 mg/dL.

2) Prediction Interval for a NEW observation
   Q: cholesterol for ONE NEW person with Age=50, SatFat=18?
   PI = yhat0 ± t-crit * S * sqrt(1 + x0' (X'X)^-1 x0)
   SE(pred) = 0.351 * sqrt(1.1049) = 0.369
   PI = 219.997 ± 2.262 * 0.369 = 219.997 ± 0.835
   95% PI for new observation: (219.16, 220.83)
   Interpretation: 95% confident a SINGLE new person's cholesterol is 219.16\u2013220.83 mg/dL.

Comparison:
  PI is WIDER than CI (CI width 0.51 vs PI width 1.67; PI ~3.2x wider).
  CI estimates the mean -> less uncertainty -> narrower.
  PI estimates a single individual -> includes individual variability -> wider.
  SE(pred) = S*sqrt(1+h) > SE(mean) = S*sqrt(h).

General formulas:
  CI for mean y at x0:   yhat0 ± t(alpha/2, n-k-1) * S * sqrt(x0' (X'X)^-1 x0)
  PI for new y at x0:    yhat0 ± t(alpha/2, n-k-1) * S * sqrt(1 + x0' (X'X)^-1 x0)


=====================================================================
REGRESSION MODEL: STEP-BY-STEP PROCEDURE
=====================================================================

Step 1: Define the question and variables
  - Identify response y and predictors x1...xk
Step 2: Collect and examine the data
  - Means, SD, scatterplots y vs each x, outliers, missing values
Step 3: Fit the model (least squares)
  - yhat = b0 + b1*x1 + ... + bk*xk, minimize SSE
Step 4: Write the regression equation
Step 5: Interpret the coefficients (partial slopes, ceteris paribus)
Step 6: Assess fit (R-squared, Adjusted R-squared)
Step 7: Overall F-test (ANOVA)
Step 8: Individual t-tests for each predictor
Step 9: Check multicollinearity (VIF)
Step 10: Check assumptions (LINE) with residual plots
Step 11: Use the model (prediction, intervals, no extrapolation)


=====================================================================
COMPLETE FORMULAS AND DEFINITIONS
=====================================================================

A. SIMPLE LINEAR REGRESSION (one predictor x)
  Model:       yhat = b0 + b1*x
  Least squares: minimize SSE = SUM((yi - yhat i)^2)
  b1 = SUM((xi-xbar)(yi-ybar)) / SUM((xi-xbar)^2)
  b0 = ybar - b1*xbar
  b0 = intercept; b1 = slope
  ei = yi - yhat i
  SSE = SUM(ei^2)
  SSR = SUM((yhat i - ybar)^2)
  SST = SUM((yi - ybar)^2) = SSR + SSE
  R^2 = SSR/SST = 1 - SSE/SST

B. MULTIPLE LINEAR REGRESSION (k predictors)
  Model:       yhat = b0 + b1*x1 + ... + bk*xk
  Least squares: b = (X'X)^-1 X'y
  X = n x (k+1) design matrix (leading 1's); y = n x 1; b = (k+1) x 1
  b0 = intercept; bj = partial slope for xj (ceteris paribus)
  ei = yi - yhat i; SSE = SUM(ei^2); SSR = SUM((yhat i - ybar)^2)
  SST = SUM((yi - ybar)^2) = SSR + SSE
  R^2 = SSR/SST = 1 - SSE/SST
  Adj R^2 = 1 - (SSE/(n-k-1))/(SST/(n-1))
  S = sqrt(MSE) = sqrt(SSE/(n-k-1))

C. ANOVA TABLE
  Regression:  DF=k, SS=SSR, MS=SSR/k, F=MSR/MSE
  Error:       DF=n-k-1, SS=SSE, MS=SSE/(n-k-1)=MSE
  Total:       DF=n-1, SS=SST
  F = MSR/MSE on (k, n-k-1) df

D. COEFFICIENTS TABLE
  SE Coef(bj) = sqrt(MSE * (X'X)^-1[j+1,j+1])
  T = Coef / SE Coef
  P from t(df=n-k-1)
  VIF(j) = 1/(1-R^2_j), VIF<5 OK

E. MODEL SUMMARY
  S = sqrt(MSE)
  R-sq = 1 - SSE/SST
  R-sq(adj) = 1 - (SSE/(n-k-1))/(SST/(n-1))
  PRESS = SUM((ei/(1-hii))^2), hii = leverage
  R-sq(pred) = 1 - PRESS/SST

F. ASSUMPTIONS (LINE)
  L Linearity:   mean of y linear in each x
  I Independence: observations independent
  N Normality:   residuals ~ normal
  E Equal variance: constant residual spread


=====================================================================
MULTICOLLINEARITY
=====================================================================

Definition:
  Multicollinearity occurs when TWO OR MORE predictors are highly
  correlated with each other, so one predictor can be largely predicted
  from the others and they carry overlapping information about y.

Detection:
  VIF(j) = 1 / (1 - R-squared_j), where R-squared_j is from regressing
  predictor xj on ALL other predictors.
  Rule of thumb: VIF < 5 OK; 5\u201310 moderate; > 10 serious.

Problems multicollinearity causes:
  1) Inflated standard errors (SE Coef gets larger)
  2) Smaller t-statistics (t = Coef / SE Coef)
  3) Larger p-values -> important variables can appear NOT significant
  4) Unstable coefficients (small data changes flip sign/size)
  5) Hard to separate each predictor's unique contribution
  6) Counterintuitive coefficient signs

Judging significance and contribution:
  Evidence      | What to check       | Good sign     | Problem sign
  --------------|---------------------|---------------|----------------
  Significance  | p-value (t-test)    | p < 0.05      | p > 0.05
  Multicollinear| VIF                 | VIF < 5       | VIF > 5 or > 10
  Overall model | F-test p-value      | p < 0.05      | p > 0.05

Decision rules:
  - KEEP variable if: p < 0.05 AND VIF < 5
  - Consider DROPPING if: p > 0.05 (not significant), esp. if VIF high

If NEITHER variable is important (both p > 0.05):
  - Neither gives reliable linear explanation of y after accounting for
    the other. Generally DROP both and use a simpler model.

If BOTH are correlated and NEITHER is significant (multicollinearity trap):
  - Overall F may be significant (group matters) but individual t-tests
    are not (shared variation hides effects).
  - What to do: check VIF; drop one correlated predictor; combine into an
    index/score; get more data or wider x range.

Bottom line:
  A variable belongs only if it adds statistically significant, unique
  explanatory power (low p-value, low VIF). If neither meets that bar,
  drop them.


=====================================================================
MULTICOLLINEARITY EXAMPLE: x1, x2, and y
=====================================================================

Scenario: x1 and x2 are highly correlated with EACH OTHER, and both are
highly correlated with y. Yet in the MULTIPLE regression, both individual
t-tests are non-significant (high p-values), even though the overall model
is strong. This is the multicollinearity trap.

Data (n = 12):
  Obs   x1     x2       y      yhat     resid
   1   10    10.4     14.7    18.9     -4.2
   2   12    10.6     19.0    20.1     -1.2
   3   14    13.3     29.1    25.5      3.6
   4   16    15.2     31.7    29.5      2.3
   5   18    18.7     33.4    36.1     -2.8
   6   20    20.5     41.6    40.0      1.6
   7   22    23.2     48.9    45.2      3.7
   8   24    22.8     40.8    45.5     -4.7
   9   26    25.8     55.4    51.3      4.1
  10   28    26.6     57.0    53.6      3.4
  11   30    29.2     57.2    58.7     -1.4
  12   32    32.0     59.9    64.2     -4.4

Correlation matrix:
           x1      x2       y
  x1     1.000   0.993   0.970
  x2     0.993   1.000   0.974
  y      0.970   0.974   1.000

High correlation exists between x1 and x2 (r = 0.993).
Both x1 and x2 are also highly correlated with y (r = 0.970, 0.974).

Multiple regression results:
  Equation: yhat = -2.631 + 0.474*x1 + 1.615*x2

  Term       Coef    SE Coef   t-stat   |t| < 2.262?  p > 0.05?
  Constant  -2.631    3.541    -0.74    Yes           Yes
  x1         0.474    1.306     0.36    Yes           Yes  (NOT significant)
  x2         1.615    1.311     1.23    Yes           Yes  (NOT significant)

ANOVA table (overall model):
  Source      DF      SS        MS        F       P
  Regression   2   2474.60  1237.30   84.4   < 0.05  (significant!)
  Error        9    132.00    14.67
  Total       11   2606.60

Model summary:
  R-squared = 0.9494   Adjusted R-squared = 0.9381   S = 3.83
  VIF(x1) = 66.5,  VIF(x2) = 66.5  (both >> 5, serious multicollinearity)

What ends up happening:
  - x1 and x2 are nearly interchangeable (r = 0.993).
  - The model as a whole is strong: R-sq = 0.949, F = 84.4, significant.
  - But because x1 and x2 share the same variation in y, neither can claim
    unique credit. Their standard errors are inflated, t-statistics are
    tiny (0.36 and 1.23), and p-values are > 0.05.
  - So we end up FAILING TO REJECT H0: beta1 = 0 and H0: beta2 = 0
    individually, even though both correlate strongly with y.

Conclusion:
  Do NOT keep both x1 and x2. Options:
  - Drop one of the correlated predictors (keep the one with stronger theory).
  - Combine them into a single index/score.
  - Get more data or a wider range of x values to separate their effects.
  - The overall model is useful (reject overall H0), but no single
    predictor is individually significant because of multicollinearity.


=====================================================================
END OF DAY 13 NOTES
=====================================================================
