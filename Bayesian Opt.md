#grado 
Bayesian optimization is a powerful technique for finding the maxima and minima of objective functions that are expensive to evaluate. The function can be taken as a black box, which enables researchers and practitioners to tackle very complicated functions with Bayesian inference as the main method of optimization.
## Hyperparameter tuning as an example of an expensive black box function
The of task of finding the best setting (hyperparameter values) for our model to optimize some performance metric, such as predictive accuracy, is typically called hyperparameter tuning in ML. Since the performance of a model very much depends on its hyperparameters, hyperparameter tuning is a very important part of any ML pipeline.
On a real world dataset this process could take a lot of time and resources. How should we go about choosing which values to use to parameterize our model so we can zero on the best combination as quickly as posible? This is the central question of hyperparameter tuning.  
### The problem of expensive black box optimization
In this problem, we have black box access to a function (input-output mechanism), and our task is to find the input that maximizes the output of the function. The function is often called the *objective function*, as optimizing it is our objective, and we want to find the *optimum* of the objective function - the input that yields the highest function value. Further, trying out a particular setting and observing its result on the objective function is time consuming and/or expensive.

The act of trying out a particular setting is called *making a query*. ![[Pasted image 20260212164946.png]]
## Introducing Bayesian Optimization

