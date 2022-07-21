1. Enumerate the space of all possible decisions d and outcomes x. In a business context, x might be dollars; in a medical context, lives or life-years. More generally, outcomes can have multiple attributes and would be expressed as vectors. 
The vector of outcomes x can include observables (that is, predicted values ˜y in our usual notation) as well as unknown
parameters !. For example, x could include the total future cost of an intervention (which would ultimately be observed) as well as its effectiveness in the population (which might never be measured).


2. Determine the probability distribution of x for each decision option d. In Bayesian terms, this is the conditional posterior distribution, p(x|d). In the decision-analytic framework, the decision d does not have a probability distribution, and so we cannot speak of p(d) or p(x); all probabilities must be conditional on d.



3. Define a utility function U(x) mapping outcomes onto the real numbers. In simple problems, utility might be identified with a single continuous outcome of interest x, such as years of life, or net profit. If the outcome x has multiple attributes, the utility function must trade off different goods, for example quality-adjusted life-years.



4. Compute the expected utility E(U(x)|d) as a function of the decision d, and choose the decision with highest expected utility. In a decision tree—in which a sequence of two or more decisions might be taken—the expected utility must be calculated at each decision point, conditional on all information available up to that point.



A full decision analysis includes all four of these steps, but in many applications, we
simply perform the first two, leaving it to decision makers to balance the expected gains of
different decision options.