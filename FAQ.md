## Submissions

### What time-zone should I follow for competition deadlines?
 
The competition organizers are in New York City, so deadlines are pinned to **Eastern Daylight Time (UTC -4)** before November 4, 2018 and **Eastern Standard Time (UTC -5)** thereafter.


### Are we required to use the .txt versions of the publications supplied in the dataset?

No. We also make the PDF files accessible so that you can use your own tools for extracting text from them. We only ask that you document the process and tools you used (e.g., bash script or step by step process instructions) to reprocess the PDF files.


### Can our solutions be different than what we supplied in the Letter of Intent?

Absolutely. We assume that participants approaches will evolve has they have more contact with the data. If your approach or external datasets change, let us know via email ( cusp-richcontext-competition@nyu.edu ). Keep in mind that proprietary datasets cannot be included in your submissions or pipelines.

***

## Dataset

### Will the test dataset contain datasets not present in the datasets metadata file?

Yes, it's possibles. Participants should assume that the provided datasets or the labelled trained data are not an exhaustive representation of all datasets in the provided train and test publications.


### Is the list of research methods and research fields provided to us an exhaustive list? Or are we supposed to infer more possible methods and fields from the articles?

The list is illustrative, not exhaustive.  Participants can use the provided research methods and fields to inform their approach, but we are hoping that you will use innovative approaches to identify possible new methods and fields. The illustrative list was manually generated and is somewhat ad hoc.  We are really interested in seeing how computer scientists can develop and apply automated techniques to identify  scientific methods and fields.


### For the task of identifying datasets within research articles, are we supposed to discover possible dataset names (Information Extraction) or pick out which datasets provided in the file data_sets_metadata.json are present in each article (Classification)?
 
It is a combination of Information Retrieval and Classification, as, on one hand, we ask participants to identify datasets from a given set (classification), but on the other hand, we are also interested in other datasets mentions that participants are able to pull (information discovery). The ask in Phase I is essentially to find the pre-identified datasets, but in Phase II, we want the automated approaches to be used to identify the semantic context that points to a dataset being in any publication, and then apply it (in principle) to the entire scientific literature.


### Are there labels using the research methods and fields for the publications dataset?

There is no labeling of fields or methods. The examples we provide are illustrative of possible classification schema, but they were generated laboriously and manually. We are interested in finding out how you create measures of fields and methods from the raw text. 


### Are the list of mentions supplied in the training dataset exhaustive of all mentions found in the data against which we will run our models?

Your model should not rely too heavily on the specific mentions in the train-test data. The mentions with each data sets are only the set of distinct mentions of each data set within the train-test data, collected there as a convenience. Therefore, you should not consider the mention list exhaustive or representative.

This will be addressed in the evaluation. In the evaluation phase, the separate set of publications used to evaluate your model will contain publications with mentions of data sets cited in the train-test data, but where the precise mentions are not known, as well as publications that mention data sets that were not explicitly cited in the train-test data.

To see how well our model handles data sets whose mentions it has not yet seen explicitly, you can submit your model for preliminary validation against this evaluation corpus up to 2 times prior to formal submission.

In order to develop your model, if you want to train on a subset of mentions and then test on citations where the model has never seen the exact mention text, we'd encourage you to create blind (to you) subsets from the
publications and citations that we have provided.

***






