# Loss Functions and Optimization 

## KEYWORDS
Loss function;
SVM loss(Hinge loss);
Regularization;
Softmax Classifier;

## Loss Function

## Multiclass SVM loss
- What happens to loss if car scores change a bit?<br/>변화 없음
- What is the min/max possible loss?<br/>0, 무한대
- At initialization W is small so all s ≈ 0. What is the loss?<br/>class의 수 - 1
- What if the sum was over all classes? (including j=y_i )<br/>기존 loss + 1
- What if we used mean instead of sum?<br/>변화 없음
- What if we used L_i = sum_(j!=y_i)(max(0,s_j-s_y_i+1)^2)<br/>기존과 다름.
- Suppose that we found a W such that L = 0. Is this W unique?<br/>아니다. 2W 또한 만족한다.

## Regularization

- L1, L2, Elastic regularization
-- Deep learning에는 많이 사용하지 않음
- Max norm regularization
- Dropout
- Batch normalization, stochastic depth

## Softmax
score s = WX<br/>
L = -log(exp(s)/sum(exp(s_all))<br/>
- SVM vs Softmax : SVM은 경계를 넘어가면 학습을 중단, softmax는 좋은 score를 받아도, 확률이 1이 되게 하기 위해 계속 학습할 수 있음

## Optimization
Numerical Gradient : 시간이 많이 걸리나 debug 용으로 사용
SGD : 모든 dataset을 학습하면 매우 오래 걸리고 메모리 제한이 있어 mini batch로 나누어 학습.

