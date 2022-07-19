> **Importance Sampling**

For the monte carlo method we have to sample from the target distribution, but if we can't do this, so we should use Importance Sampling. For this method we should have a proposal distribution and sample from that. 

>**Pareto smoothed importance sampling (PSIS)**

PSIS is a new approach that provides a more accurate and reliable estimate by fitting a Pareto distribution to the upper tail of the distribution
of the importance weights. PSIS allows us to compute LOO using importance weights that would
otherwise be unstable.
