## Dataset sources:

Provided by ICPSR, Digital Science, and SAGE Publications.

The dataset, publication, and citation metadata from ICPSR was gathered circa August 2018 from their [OAI-PMH endpoints](https://www.icpsr.umich.edu/icpsrweb/content/membership/or/metadata/oai.html)


## File conversion:

The articles were converted from PDF to text using an open source Xpdf text extraction system using the following command after installing pdftotext. 

`pdftotext -raw <path_to_pdf.pdf> <path_to_txt.txt>`

The rationality behind this simplified process for converting pdfs to texts (there are many other approaches and tools available for this task) was 1) to render the most usable txt files from available pdfs without over engineering for any specific types of pdf files (e.g., single column vs. multi-column) and 2) to have a process that is easily reproducible across different machines for free. That is, not all PDFs convert the same way. Some are more error prone than others. More advanced OCR techniques might have been able to compensate where Xpdf might have fallen short, but relying on more sophisticated and perhaps costly text conversion processes would have made the conversion pipeline more expensive to reproduce and less portable across different applications. 

The participants are encouraged to use the converted texts or to try their own conversion process as the original pdfs are supplied with the competition dataset. We only ask that participants supply us with documentation for installing and running their conversion process if they choose to use another means for converting PDF files to plain text.  

## Annotation process:

All texts provided in the training set have been read by a human coder and all strings which make mention to the dataset in a publication were extracted and saved as metadata.

The goal of the annotation process was to capture mentions of a given dataset in a publication text to provide all possible synonyms of a dataset name (e.g. “National Health and Examination Survey”, “NHANES”, “NHANES I”, etc.) as part of the ground truth for training your model. This data is available here.

A list of general synonyms, such as “survey”, “data”, “study”, as well as some examples of word co-locations are available here (link to this information converted to JSON to be consistent?)

## Additional resources:

To assist in the task to identify research fields and research methodologies, we are supplying ontologies with sets of terms for each provided by SAGE Publications.
