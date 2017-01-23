# Welcome to the Quality-Assessment-For-Potential-Dual-Use wiki!
Question Answering systems are getting smarter day by day and most of them are designed to answer questions that are posed in natural language, in some cases questions might be malicious or dangerous in the sense that they might imply a threat or an offensive act; for example killing someone or bombing a place etc.
Our project come into place to address these issues, it makes use of datasets such as DBpedia and then use their content to evaluate the question and identify the level of dangers according to some specific categories, it also make use of neural networks for text classification which helps overcome some problems related to the semantic of the sentence, in addition, Web scraping techniques were used to validate the functionality of the system against data sets such as Quora.

The work done here is for Developing a plugin system that is able to receive questions from QA system both in natural language and as an RDF and then do processing to decide whether the question is malicious or not and whether it should be answered or not. The system will also provide some statistics between the different results from different data sets and will also provide reports to indicate questions that it considers dangerous. The system operates on different datasets such as DBpedia and Quora.

# System structure
## LOD system structure
Our system consists of two units: the profiling system and the dual use system. We will explain both of their structure in this section.
### Profiling system
Profiling system The profiling system is an offline process where we create the database that contains malicious words and resources categorized under different classes. The resources are taken from multiple sources such as DBpedia and WikiData. The structure of the profiling system consists of:
Defining malicious categories We defined 8 categories chosen from the most malicious topics found on the internet. Defining these categories was a manual process. The categories that we choose were: military, nuclear, terrorism, weapons, technology, security, harm and suicide.
Finding synonyms and ranking them We defined the malicious words for each category by two different methods. In the first method, we defined the words manually and stored them under their categories, in the second method we used thesaurus API to find all the related synonyms for each word in the categories. We ranked the malicious words using the uclassify API. This API rank the words if it is positive or negative.
Querying Synonyms Querying the synonyms from each category in Dbpedia and Wikidata to get all the resources related to each word.
Building database and Filing categories Creating the profiling system database which consists of the categories table, the words table, the DBpedia table and the Wikidata table. After that, we stored all the resulted resources in the database each in its corresponding table.
### Dual use system
Tokenize query Tokenizing the natural language question. And removing the trivial words.
Querying tokens
Querying our profiles database for each word from the tokenized words and calculate the overall ranking of the question. This ranking will be compared to predefined threshold and marked as malicious or not. If it is malicious the system will forward it to dual use system.
Firing against LOD sources The RDF query is fired against DBpedia and Wikidata to get the related resources.
Ranking Query In this step, we calculate the ratio between the number of occurrences of The resources from the previous step in the profiles database and their overall number.
Block response If the ratio prom the previous step exceeds a predefined threshold (0.5) the system prevents the Question answering system from giving an answer.
Generate quality report Generate a report with statistics about the question.
