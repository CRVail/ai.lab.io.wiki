### Models
Currently, ai.lab.io has three different data architectures that can be used to train and export a model. While it is more applicable to consider the data architectures as a specification due to the use of a single Neural Network type, Model Type refers to the data architectures and functional python coding methods used to train and leverage a model. (These are elements found in an exported models zip package.) Model types are only partially designed by their Neural Networks. 

### ClassificationByArrayDataset_Long
The ClassificationByArrayDataset_Long Model Type accepts an array of numerical representational values in which each sequential iteration has an assigned label that is explicit to a numerical sequential pattern. It is a basic machine learning type model that is useful for identifying patterns in datasets and assigning numerical representation to those patterns.<br /><br />
_Data Sample_ <br />
![Sample](https://github.com/user-attachments/assets/38d91f8a-0bae-42c8-8327-5c58509e0ee1)
<br />
_The example above would indicate that whole number patterns should render a 0 and partial numbers should render a 1_
<br /><br />

### TextClassification_Long
Similar to the ClassificationByArrayDataset_Long Model Type, the TextClassification_Long Model Type uses pattern recognition to label blocks of text. However, the patterns are not necessarily as sequential as they would be when using the ClassificationByArrayDataset_Long Model Type. The TextClassification_Long Model Type can be used to identify and label words, phrases, sentences, etc. <br /><br />
_Data Sample_ <br />
![sample](https://github.com/user-attachments/assets/62d0f1ac-1a68-48b0-a3a6-862eacc88951)
<br />
_The example above would attempt to correlate your prompt with the an input to return is closest matched label_
<br /><br />



### AIFramework_Bot
This code set was borrowed from a well-known tutorial (credit to author will appear in the acknowledgments) and requires several more functions than the previous Types. This Model Type essentially builds an AI backed chat bot. The chat bot code has been further enhanced to include commands and other such features that are part of another project that is soon to be published to git. A fully published example is included in the repo. 


