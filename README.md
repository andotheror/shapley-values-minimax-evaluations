# How Many Model Evaluations Do Shapley Values Need? The Exact Worst-Case Price

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/how-many-model-evaluations-do-shapley-values-need.html) | [DOI](https://doi.org/10.5281/zenodo.25743540)

How many model evaluations are needed to estimate Shapley values? This is a lower bound on the query complexity for every algorithm, with a matching estimator.

Shapley values explain a model output by the effect of d features and are estimated from m evaluations on coalitions of features. The paper proves that for functions with values in [−1, 1], the best worst-case mean squared error of all d Shapley values together is (1+o(1)) π²d/m, for every polynomial m that is large compared with d. The lower bound covers adaptive, randomized and biased algorithms. A known estimator that samples a coalition of size s with probability proportional to 1/√(s(d−s)) attains it.

Keywords: Shapley values, Banzhaf values, feature attribution, explainable AI, KernelSHAP, Leverage SHAP, minimax lower bounds, importance sampling, data valuation, Shapley interaction indices
