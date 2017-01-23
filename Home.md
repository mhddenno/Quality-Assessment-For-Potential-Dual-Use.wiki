## Welcome to the Quality-Assessment-For-Potential-Dual-Use wiki!
Question Answering systems are getting smarter day by day and most of them are designed to answer questions that are posed in natural language, in some cases questions might be malicious or dangerous in the sense that they might imply a threat or an offensive act; for example killing someone or bombing a place etc.
Our project come into place to address these issues, it makes use of datasets such as DBpedia and then use their content to evaluate the question and identify the level of dangers according to some specific categories, it also make use of neural networks for text classification which helps overcome some problems related to the semantic of the sentence, in addition, Web scraping techniques were used to validate the functionality of the system against data sets such as Quora.

The work done here is for Developing a plugin system that is able to receive questions from QA system both in natural language and as an RDF and then do processing to decide whether the question is malicious or not and whether it should be answered or not. The system will also provide some statistics between the different results from different data sets and will also provide reports to indicate questions that it considers dangerous. The system operates on different datasets such as DBpedia and Quora.

## System structure
### LOD system structure
Our system consists of two units: the profiling system and the dual use system. We will explain both of their structure in this section.
### Profiling system
### Dual use system
