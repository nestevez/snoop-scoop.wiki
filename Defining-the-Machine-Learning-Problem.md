# What is the problem?  
### Informal Description  
We need a program which will tell us if the privacy policy defined by a website conforms to our privacy preferences.  

### Formalism  
> A computer program is said to learn from experience E with respect to some class of tasks T and performance measure P, if its performance at tasks in T, as measured by P, improves with experience E.  
>> -- Tom Mitchell  

**Task** (T): Classify a privacy policy as conforming or nonconforming.  
**Experience** (E): A corpus of policies from different companies where some are conforming and some are not.  
**Performance** (P): Classification accuracy, how many policies classified correctly out of all policies considered as a percentage.

**Formalism as rewritten, with our problem:**  
A computer program is said to learn from a corpus of privacy policies from different companies with respect to classifying whether or not they are conforming to the user's privacy preferences and it's classification accuracy, if its performance at classifying policies conformity, as measured by it's classification accuracy percentage, improves with a larger corpus of privacy policies.  

### Assumptions  
* The specific words used in the privacy policy matter
* The locations of specific words in the privacy policy do not matter  
* The user preference wording may not matter
* The source of the policy does not matter  
* The privacy policy will be input to the model as a string
* The classification will be per preference, as a binary classification (yes/no)  


### Similar Problems  
A spam filter which uses the user's "decision" for classification and predicts which other emails will also be considered spam.

***

# Why does the problem need to be solved?  
### Motivation  

### Solution Benefits  

### Solution Use  

***

# How would I solve the problem?  
### Data Collected  
### Preparing the Data  
### How to Solve the Problem

***

_More information about this problem breakdown method can be found at the [Machine Learning Mastery Website](https://machinelearningmastery.com/how-to-define-your-machine-learning-problem/)_