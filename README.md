Download Link: https://assignmentchef.com/product/SOLVED-Eece5644-assignment-2

<p>Question 1 (20%)<br/>
The probability density function (pdf) for a 2-dimensional real-valued random vector X is as<br/>
follows: p(x) = P(L = 0)p(x|L = 0) + P(L = 1)p(x|L = 1). Here L is the true class label that<br/>
indicates which class-label-conditioned pdf generates the data.<br/>
The class priors are P(L = 0) = 0.6 and P(L = 1) = 0.4. The class class-conditional pdfs<br/>
are p(x|L = 0) = w01g(x|m01,C01) + w02g(x|m02,C02) and p(x|L = 1) = w11g(x|m11,C11) +<br/>
w12g(x|m12,C12), where g(x|m,C) is a multivariate Gaussian probability density function with<br/>
mean vector m and covariance matrix C. The parameters of the class-conditional Gaussian pdfs<br/>
are: wi1 = wi2 = 1/2 for i ∈ {1,2}, and<br/>
m01 = [−0.9<br/>
−1.1<br/>
] m02 = [ 0.8<br/>
0.75 ] m11 = [−1.1<br/>
0.9<br/>
] m12 = [ 0.9<br/>
−0.75 ] Ci j = [ 0.75 0<br/>
0 1.25 ] for all {i j} pairs.<br/>
For numerical results requested below, generate the following independent datasets each consisting of iid samples from the specified data distribution, and in each dataset make sure to include<br/>
the true class label for each sample.<br/>
• D<br/>
20<br/>
train consists of 20 samples and their labels for training;<br/>
• D<br/>
200<br/>
train consists of 200 samples and their labels for training;<br/>
• D<br/>
2000<br/>
train consists of 2000 samples and their labels for training;<br/>
• D<br/>
10K<br/>
validate consists of 10000 samples and their labels for validation;<br/>
Part 1: (6%) Determine the theoretically optimal classifier that achieves minimum probability<br/>
of error using the knowledge of the true pdf. Specify the classifier mathematically and implement<br/>
it; then apply it to all samples in D<br/>
10K<br/>
validate. From the decision results and true labels for this<br/>
validation set, estimate and plot the ROC curve for a corresponding discriminant score for this<br/>
classifier, and on the ROC curve indicate, with a special marker, the location of the min-P(error)<br/>
classifier. Also report an estimate of the min-P(error) achievable, based on counts of decisiontruth label pairs on D<br/>
10K<br/>
validate. Optional: As supplementary visualization, generate a plot of the<br/>
decision boundary of this classification rule overlaid on the validation dataset. This establishes an<br/>
aspirational performance level on this data for the following approximations.<br/>
Part 2: (12%) (a) Using the maximum likelihood parameter estimation technique train three<br/>
separate logistic-linear-function-based approximations of class label posterior functions given a<br/>
sample. For each approximation use one of the three training datasets D<br/>
20<br/>
train, D<br/>
200<br/>
train, D<br/>
2000<br/>
train. When<br/>
optimizing the parameters, specify the optimization problem as minimization of the negative-loglikelihood of the training dataset, and use your favorite numerical optimization approach, such as<br/>
gradient descent or Matlab’s fminsearch. Determine how to use these class-label-posterior approximations to classify a sample in order to approximate the minimum-P(error) classification rule;<br/>
apply these three approximations of the class label posterior function on samples in D<br/>
10K<br/>
validate, and<br/>
estimate the probability of error that these three classification rules will attain (using counts of<br/>
decisions on the validation set). Optional: As supplementary visualization, generate plots of the<br/>
decision boundaries of these trained classifiers superimposed on their respective training datasets<br/>
and the validation dataset. (b) Repeat the process described in Part (2a) using a logistic-quadraticfunction-based approximation of class label posterior functions given a sample.<br/>
Discussion: (2%) How does the performance of your classifiers trained in this part compare to<br/>
each other considering differences in number of training samples and function form? How do they<br/>
compare to the theoretically optimal classifier from Part 1? Briefly discuss results and insights.<br/>
1<br/>
Note 1: With x representing the input sample vector and w denoting the model parameter vector, logistic-linear-function refers to h(x,w) = 1/(1+e<br/>
−w<br/>
T<br/>
z(x)<br/>
), where z(x) = [1,x<br/>
T<br/>
]<br/>
T<br/>
; and logisticquadratic-function refers to h(x,w) = 1/(1+e<br/>
−w<br/>
T<br/>
z(x)<br/>
), where z(x) = [1, x1, x2, x<br/>
2<br/>
1<br/>
, x1x2, x<br/>
2<br/>
2<br/>
]<br/>
T<br/>
.<br/>
Question 2 (20%)<br/>
Assume that scalar-real y and two-dimensional real vector x are related to each other according<br/>
to y = c(x,w) +v, where c(.,w) is a cubic polynomial in x with coefficients w and v is a random<br/>
Gaussian random scalar with mean zero and σ<br/>
2<br/>
-variance.<br/>
Given a dataset D = (x1, y1),…,(xN, yN) with N samples of (x, y) pairs, with the assumption<br/>
that these samples are independent and identically distributed according to the model, derive two<br/>
estimators for w using maximum-likelihood (ML) and maximum-a-posteriori (MAP) parameter<br/>
estimation approaches as a function of these data samples. For the MAP estimator, assume that w<br/>
has a zero-mean Gaussian prior with covariance matrix γI.<br/>
Having derived the estimator expressions, implement them in code and apply to the dataset<br/>
generated by the attached Matlab script. Using the training dataset, obtain the ML estimator and<br/>
the MAP estimator for a variety of γ values ranging from 10−m to 10n<br/>
. Evaluate each trained<br/>
model by calculating the average-squared error between the y values in the validation samples and<br/>
model estimates of these using c(.,wtrained). How does your MAP-trained model perform on the<br/>
validation set as γ is varied? How is the MAP estimate related to the ML estimate? Describe your<br/>
experiments, visualize and quantify your analyses (e.g. average squared error on validation dataset<br/>
as a function of hyperparameter γ) with data from these experiments.<br/>
Note: Point split will be 20% for ML and 20% for MAP estimator results and discussion.<br/>
Question 3 (20%)<br/>
A vehicle at true position [xT , yT ]<br/>
T<br/>
in 2-dimensional space is to be localized using distance<br/>
(range) measurements to K reference (landmark) coordinates {[x1, y1]<br/>
T<br/>
,…,[xi<br/>
, yi<br/>
]<br/>
T<br/>
,…,[xK, yK]<br/>
T}.<br/>
These range measurements are ri = dTi +ni for i ∈ {1,…,K}, where dTi = ∥[xT , yT ]<br/>
T −[xi<br/>
, yi<br/>
]<br/>
T∥<br/>
is the true distance between the vehicle and the i<br/>
th reference point, and ni<br/>
is a zero mean Gaussian distributed measurement noise with known variance σ<br/>
2<br/>
i<br/>
. The noise in each measurement is<br/>
independent from the others.<br/>
Assume that we have the following prior knowledge regarding the position of the vehicle:<br/>
p<br/>
<br/>
x<br/>
y<br/>
!<br/>
= (2πσxσy)<br/>
−1<br/>
e<br/>
−<br/>
1<br/>
2<br/>
h<br/>
x yi<br/>
”<br/>
σ<br/>
2<br/>
x 0<br/>
0 σ<br/>
2<br/>
y<br/>
#−1″<br/>
x<br/>
y<br/>
#<br/>
(1)<br/>
where [x, y]<br/>
T<br/>
indicates a candidate position under consideration.<br/>
Express the optimization problem that needs to be solved to determine the MAP estimate of<br/>
the vehicle position. Simplify the objective function so that the exponentials and additive/multiplicative<br/>
terms that do not impact the determination of the MAP estimate [xMAP, yMAP]<br/>
T<br/>
are removed appropriately from the objective function for computational savings when evaluating the objective.<br/>
Implement the following as computer code: Set the true vehicle location to be inside the<br/>
circle with unit radious centered at the origin. For each K ∈ {1,2,3,4} repeat the following.<br/>
Place evenly spaced K landmarks on a circle with unit radius centered at the origin. Set measurement noise standard deviation to 0.3 for all range measurements. Generate K range measure2<br/>
ments according to the model specified above (if a range measurement turns out to be negative,<br/>
reject it and resample; all range measurements need to be nonnegative).<br/>
Plot the equilevel contours of the MAP estimation objective for the range of horizontal and<br/>
vertical coordinates from −2 to 2; superimpose the true location of the vehicle on these equilevel<br/>
contours (e.g. use a + mark), as well as the landmark locations (e.g. use a o mark for each one).<br/>
Provide plots of the MAP objective function contours for each value of K. When preparing<br/>
your final contour plots for different K values, make sure to plot contours at the same function<br/>
value across each of the different contour plots for easy visual comparison of the MAP objective<br/>
landscapes. Suggestion: For values of σx and σy, you could use values around 0.25 and perhaps<br/>
make them equal to each other. Note that your choice of these indicates how confident the prior is<br/>
about the origin as the location.<br/>
Supplement your plots with a brief description of how your code works. Comment on the<br/>
behavior of the MAP estimate of position (visually assessed from the contour plots; roughly center<br/>
of the innermost contour) relative to the true position. Does the MAP estimate get closer to the<br/>
true position as K increases? Doe is get more certain? Explain how your contours justify your<br/>
conclusions.<br/>
Note: The additive Gaussian distributed noise used in this question is likely not appropriate for a proper distance sensor, since it could lead to negative measurements. However, in this<br/>
question, we will ignore this issue and proceed with this noise model for illustration. In practice,<br/>
a multiplicative log-normal distributed noise may be more appropriate than an additive normal<br/>
distributed noise depending on the measurement mechanism.<br/>
Question 4 (20%)<br/>
Problem 2.13 from Duda-Hart-Stork textbook:<br/>
3<br/>
Question 5 (20%)<br/>
Let Z be drawn from a categorical distribution (takes discrete values) with K possible outcomes/states and parameter θ, represented by Cat(Θ). Describe the value/state using a 1-of-K<br/>
scheme for z = [z1,…,zK]<br/>
T where zk = 1 if variable is in state k and zk = 0 otherwise. Let the<br/>
parameter vector for the pdf be Θ = [θ1,…,θK]<br/>
T<br/>
, where P(zk = 1) = θk<br/>
, for k ∈ {1,…,K}.<br/>
Given D{z1,…, zN} with iid samples zn ∼ Cat(Θ) for n ∈ {1,…,N}:<br/>
• What is the ML estimator for Θ?<br/>
• Assuming that the prior p(Θ) for the parameters is a Dirichlet distribution with hyperparameter α, what is the MAP estimator for Θ?<br/>
Hint: The Dirichlet distribution with parameter α is<br/>
p(Θ|α) = 1<br/>
B(α)<br/>
K<br/>
∏<br/>
k=1<br/>
θ<br/>
αk−1<br/>
k where the normalization constant is B(α) = ∏<br/>
K<br/>
k=1 Γ(αk)<br/>
Γ(∑<br/>
K<br/>
k=1αk)<br/>
4</p>

Contact Email: Contact@assignmentchef.com