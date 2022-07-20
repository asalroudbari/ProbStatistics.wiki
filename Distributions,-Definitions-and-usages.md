so in this repository I will write about distrubtions and explain some facts which were interesting for me.

>**Uniform**



>**Exponential**


> **Normal**
* Definition:

* Usage: This distribution is usually used when we are picking one thing out of many things. All kinds of variables are somehow normally distributed. 
Here is some examples: 
Height of people, Blood pressure,...
We usually use it because it's simple to explain according to it's mean and mode and standard deviation. 
While sampeling, when the number of our samples grow, the distribiution gets close to normal distribution(Centeral Limit Theorem).

> **Cauchy**
* Definition:
The Cauchy distribution(the Lorentz distribution), is a family of continuous probably distributions which resemble the normal distribution family of curves and it's symmetric.
it has a taller peak than a normal and unlike the normal distribution, it’s fat tails fall much more slowly.
The Cauchy distribution is well known for the fact that it’s expected value and other moments do not exist.The median and mode do exist and they are equal. 
However, the Central Limit theorem doesn’t work for the limiting distribution of the mean.

> **Gamma**
* Definition:
Gamma distribution is a wide continuous probability distribution which is related to normal and exponential distributions. It is used to model continuous variables that are always positive and have skewed distributions. It is mostly used for waiting times between events are relevant like it predicts the wait time until the k-th (Shape parameter) event occurs. 

This distribution has 2 parameters while defining:
1. alpha: Shape       or      k: shape(equal to alpha)

2. beta: rate parameter      or       theta: scale parameter ( 1/beta) 



![image](https://user-images.githubusercontent.com/73219545/179937708-83204aaf-0a05-4c6f-8eb4-a7fccf3e6c3e.png)
![image](https://user-images.githubusercontent.com/73219545/179940398-ab2c0bb4-d633-4def-8566-8d99d20a2987.png)



In the pic below, With the same shape, when the rate lambda gets higher, the tail gets shorter(so the time will dicrease)


![image](https://user-images.githubusercontent.com/73219545/179942129-c9947432-afe3-4760-8dbb-ddc007d1024b.png)


On the other hand, while we have a fixed rate or scale, as alpha or K increases the tail gets longer so the time that we're waiting increases. 

![image](https://user-images.githubusercontent.com/73219545/179943765-68eeef04-a6b2-4b7d-b882-e291e8efbb9e.png)



> **Student t-distribution**





>** Pareto Distribution**

The Pareto distribution is a skewed distribution with heavy, or “slowly decaying” tails (i.e. much of the data is in the tails) and is defined by a shape parameter, k (also called a slope parameter or Pareto Index and it should be positive) and a scale parameter. It has a bulk in the beginning and a long tail. The shape parameter k is telling how many finite moments the distribution has. 
![image](https://user-images.githubusercontent.com/73219545/179948081-8046bef5-1d88-48b3-a866-c77310932e45.png)



>** Horse shoe prior**

It aims to make the idea is that the irrelevant would get also in posterior shrunk towards near zero and relevant variables because the prior has thick tails and also has large values. 



>**Spike and Slab prior**

