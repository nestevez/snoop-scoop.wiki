Welcome to the snoop-scoop wiki!

## Tools:
[MS Azure NLP](https://azure.microsoft.com/en-us/services/cognitive-services/text-analytics/)  
* [related documentation](https://docs.microsoft.com/en-us/azure/cognitive-services/linguisticanalysisapi/home)  

[TensorFlow API](https://www.tensorflow.org/api_docs/)  
~~[Stanford NLP for .NET](https://sergey-tihon.github.io/Stanford.NLP.NET/StanfordCoreNLP.html)~~  
~~[Google NLP service](https://cloud.google.com/natural-language/)~~  
~~[MS developer article on machine learning](https://msdn.microsoft.com/en-us/library/azure/dn905870.aspx)~~  
[Accord.NET Machine Learning framework](http://accord-framework.net/intro.html)  
[Implementing a CNN for Text Classification in TensorFlow](http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/)

## Reference:
[Part of speech notation reference](http://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html)  
[EU GDPR privacy regulations](https://www.eugdpr.org/)  
[Naive Bayes for Machine Learning](https://machinelearningmastery.com/naive-bayes-for-machine-learning/)  

## Planned App Structure
* User defines preferred privacy options.
* Extension scrapes & cleans text of privacy policy
* Analysis module parses privacy policy using Natural Language Processing
* Analysis module takes parsed privacy policy and categorizes it for each of the user's privacy options based on a trained machine learning algorithm (TBD).
* Policy is scored based on how well it meets the users preferences.
* Extension displays policy rating, both aggregate and by topic.

## MVP Defined:
* Chrome Extension
* Hard Coded User preferences
* Generates aggregate score based on # of matched preferences
* Analysis based on GDPR compliance.