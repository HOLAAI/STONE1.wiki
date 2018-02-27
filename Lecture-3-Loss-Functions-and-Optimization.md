# Loss Functions and Optimization 

## KEYWORDS
Loss function;
SVM loss(Hinge loss);
Regularization;
Softmax Classifier;

## Loss Function

## Multiclass SVM loss
- What happens to loss if car scores change a bit?
- What is the min/max possible loss?
- At initialization W is small so all s ≈ 0. What is the loss?
- What if the sum was over all classes? (including \begin{equation*} j={ y }_{ i } \end{equation*} )
- What if we used mean instead of sum?
- What if we used L_i = sum_(j!=y_i)(max(0,s_j-s_y_i+1)^2)
- Suppose that we found a W such that L = 0. Is this W unique?

## Regularization

- L1, L2, Elastic regularization
-- Deep learning에는 많이 사용하지 않음
- Max norm regularization
- Dropout
- Batch normalization, stochastic depth

## Softmax
