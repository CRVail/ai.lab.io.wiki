### Models
Currently, ai.lab.io has three different model types that can be trained and exported. Model types are only partially designed by their Neural Networks. Models are additionally defined by data. Data types and data loaders also impact a models design. This will be discussed, in detail, in an upcoming video we will be posting on YouTube and other social media engines. For the interim, here is a breakdown of each model type and what their intended uses cases are.

### ClassificationByArrayDataset_Long
The ClassificationByArrayDataset_Long Model Type accepts an array of numerical representational values in which each sequential iteration has an assigned label that is explicit to a numerical sequential pattern. It is a basic machine learning type model that is useful for identifying patterns in datasets and assigning numerical representation to those patterns.<br /><br />
_Data Sample_ <br />
`
        {
            "input": [4, 5, 6],
            "label": 0
        },`<br />
        `{
            "input": [0.7, 0.8, 0.9],
            "label": 1
        },
`
<br />
_The example above would indicate that whole number patterns should render a 0 and partial numbers should render a 1_
<br /><br />

### TextClassification_Long
Similar to the ClassificationByArrayDataset_Long Model Type, the TextClassification_Long Model Type uses pattern recognition to label blocks of text. However, the patterns are not necessarily as sequential as they would be when using the ClassificationByArrayDataset_Long Model Type. The TextClassification_Long Model Type can be used to identify and label words, phrases, sentences, etc.



### AIFramework_Bot



