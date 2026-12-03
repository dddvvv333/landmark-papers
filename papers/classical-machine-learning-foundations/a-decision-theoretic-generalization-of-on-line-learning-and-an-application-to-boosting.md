# Metadata
* Title: A Decision-Theoretic Generalization of On-Line Learning and an Application to Boosting
* Authors: Yoav Freund and Robert E. Schapire
* December 19, 1996.
* AT&T Labs.
# Content
## Introduction
* The paper introduces a simple algorithm for solving dynamic allocation problems.
* But also, for a lot of learning problems.
* It also derives in a new algorithm for "boosting".
	* Converting a "weak" PAC learning algorithm that performs just sligthly better than random guessing into one with arbitrarily high accuracy.
* Formalization of the *on-line allocation model*:
	* The allocation agent A has N options or *strategies* to choose from.
	* Those are numbered using the integers from $1$ to $N$.
	* At each time step $t$ the allocator $A$ decides on a distribution $p'$ over the strategies.
	* Each strategy $i$ then suffer some *loss*, which is determined by the (possibly adversarial) "enviroment".
	* The loss suffered by $A$ is then the average loss of the strategies with respect to $A$'s chosen allocation rule.
	* This function is called *mixture loss*.
* In this paper, the authors assume that the loss is bounded by any strategy, so without loss of generality, the loss value is between $0$ and $1$.
* The goal of the algorithm $A$ is to minimize its cumulative loss relative to the loss suffered by the best strategy.
### Boosting
* "rule-of-thumb", very rough and inaccurate, but canb provide predictions that are at least a little bit better than random guessing.
* In different scenarios, different rules-of-thumb.
* To use those in maximumg advantage, is neccesary to curate the scenarios and combine them efficiently (the rof).
* *Boosting* refers to this, a accurate prediction rule combined rough and moderatly innacurate rules-of-thumb.
* The formalizations is the following:
	* The booster is provided with a set of labelled training examples.
	* On each round, the booster devises a distribution over the set of examples, and requests a *weak hypothesis* with low error with respect to the distribution.
	* The distribution specifies the relative importance of each example for the current round.
	* After some rounds, the booster must combine the weak hypotheses into a single prediction rule.
	* Unlike previous boosting algorithms, this new one needs o prior knowledge of the accuracies of the weak hypotheses.
	* It adapts to these accuracies and generates a weighted majority hypothesis in which the weight of each weak hypothesis is a function of its accuracy.
* The bound on the accuracy of the final hypothesis impreoves when any of the weak hypotheses is improved when any of the weak hypotheses is improved.
* If all the weak hypotheses all have the same accuracy, the performance of the nwe algorithm is very close to that achieved by the best of the known boosting algorithms.
## The on-line allocation algorithm and its analyisis
* The algorithm is called **Hedge**.
* Pseudo code:
```code
Algorithm Hedge(Beta)
Parameters Beta in [0, 1]
	initial weight vector w in [0, 1] with the sum (W) of them equal to 1 
	number of trials T
Do for t = 1, ..., T
	1. Choose allocation
	   p_t = w_t / W
	2. Receive loss vector l_t in [0, 1] from enviroment
	3. Suffer loss p_t * l_t
	4. Set the new weights vector to be w_t * Beta ** l_t
```
### Analysis
* The main idea is to derive upper and lower bounds.
* The simpler bound states that Hedge does not perfom "too much worse" than the best strategy i for the sequence.
* Since it dependes log on N, this bound is reasonable even for a very large number of strategies.
* The more complicated bound proposed is a generaliation of the simpler bound that is specially applicable when the number of strategies is infinite.
### How to choose Beta
* Often we will want to choose Beta so as to maximally exploit any prior knowledge we may have about the specific problem at hand.
## Boosting
+ The Hedge algorithm can be modified to boost the performance of weak learning algorithms.
+ Previously, Schapire showed that any weak learning algorithm could be effieciently transformed or "boosted" into a strong learning algorithm.
+ Later, Freund presented the "boost-by-majority" algorithm.
	+ This algorithm has better perfomance than the one proposed by Schapire.
	+ Both algorithms work by calling a given weak learning algorithm multiple times.
	+ Each time presenting it with a different distribution over the domain X, and finally combining all of the generated hypotheses into a single hypothesis.
	+ The idea is to alter the distribution over the domain X in a way that increases the probability of the "harder" parts of the space, making the wear learner generate new hypotheses that make less mistakes on these parts.
+ This algorithms have a practical deficiency, the requeriment that the bias of the weak learning algorithm should be known ahead of time.
	+ The worst one not known commonly in practice.
	+ The biases commonly varies depending on the distribution.
+ The new algorithm presented is derived from the on-line allocation algorithm.
+ Is ver nearly as efficient as boost-by-majority.
+ Unlike it, the accuracy of the final hypothesis depends on the accuracy of *all* the hypothesis returned by the weak learner.
### The new boosting algorithm
+ The algorithm is introduced in binary problems.
+ Boosting by sampling framework.
+ In general, a hypothesis which is accurate on the training set might not be accurate on examples otuside the training set.
+ This problem is sometimes referred to as "over-fitting".
+ This could can be avoided, often, by restricting the hypothesis to be simple.
+ The goal of the algorithm is to find a final hypothesis with low error relative to a given distribution over the training examples.
+ The algorithm maintains a set of weights over the training examples.
+ On iteration t, a distribution p is computed b normalizing these weights.
+ This distribution is feed to a weak learner, which generates a hypothesis that (we hope) has a small error with respect to the distribution.
+ Using it, the algorithm generates the next weigth vector and the process repeats.
+ After T such iterations, the final hypothesis is output.
+ The hypothesis combines the outputs of the T weak hypothesis using a weighted majority vote.
+ We call the algorithm AdaBoost.
	+ Unlike previous algorithms, it adjust adaptively to the errors of the weak hypotheses returned by the weak learner.
	+ Combines the weak hypotheses by summing their probabilistc predictions.
	+ The new boosting algorithms final hypothesis uses the same combination rule that was observed to be better in practie, but which previously lacked theoretical justification.
### Analysis
+ Both algorithms (Hedge and AdaBoost) are pretty similar.
+ There exists a mapping relationship between the on-line allocation and the boosting.
+ They are not formaly the same though.
+ The main technical difference between them is that in AdaBoost the parameter Beta is no longer fixed ahead of time, but rather changes at each iteration by the error.
+ AdaBoost has an upper bound.
### Generalization Error
+ The error over the whole instance space.
+ In order to make that error close to the empirical error on the training set, we hae to restrict the choice of the hypothesis.
+ A natural way of doing is to restrict the weak learner to choose its hypotheses from some simple class of functions and restrict the number of weak hypotheses that are combined to make the final one.
+ The selection of the class depend on us.
+ There are various methods for choicing the number of weak hypotheses.
### A Bayesian Interpretation
+  The final hypothesis generated by AdaBoost is closely related to one suggested by a Bayesian analysis.
+ If the errors are independent the bayes decision rule is more simpler.
+ If not, it becomes much more complicated.
+ In practice, one uses the simplier decision rule even when there is no justification for assumming independence ("naive Bayes").
### Improving the Error Bound
+ Using the weighted average of the weak hypothesis, one can improve the bound of the error by a factor of 2.
## Boosting for multi-class and regression problems
### First Multi-class Extension
+ The error is replaced respect to the original AdaBoost.
+ The final hypothesis outputs the label that maximizes the sum of the weights of the weak hypotheses predicting that label.
### Second Multi-class Extension
* Label space Y is finite.
* The weak learner generates hypotheses which *measures the degree to which it is believed that y is the correct label associated with instace x*.
### Boosting Regression Algorithms
+ The weaklearner goal is to find a hypothesis which given some x value, predicts approximately the value y that is likely to be seen.
+ More precisely, it attemps to find an h with small mean squared error.
+ The regression problem is reduced to a binary classification problem and then AdaBoost is aplied.
