## Metadata Files

- **`publications.json`** contains metadata for the publications in the training data. It is a JSON list of JSON objects, each of which contains:

    - `pub_date` - Publication date of the article, in "YYYY-MM-DD" format.
    - `unique_identifier` - Unique identifier provided by the publication's source. Could be a URL or other URI, etc.
    - `text_file_name` - file name of the publication's text file, "`<publication_id>.txt`". Does not include path information. All text files are stored in `/input/files/text`.
    - `pdf_file_name` - file name of the publication's PDF file, "`<publication_id>.pdf`". Does not include path information. All PDF files are stored in `/input/files/pdf`.
    - `publication_id` - Integer ID of the publication, unique within the set of publications stored in a given "`publications.json`" file. This is the ID that should be referred to in output JSON files when you tie your results to a given publication.

Example:

    [
    	 {
            "text_file_name": "166.txt",
            "unique_identifier": "10.1093/geront/36.4.464",
            "pub_date": "1996-01-01",
            "title": "Nativity, declining health, and preferences in living arrangements among elderly Mexican Americans: Implications for long-term care",
            "publication_id": 166,
            "pdf_file_name": "166.pdf"
        },
        {
            "text_file_name": "167.txt",
            "unique_identifier": "10.1093/geronb/56.5.S275",
            "pub_date": "2001-01-01",
            "title": "Duration or disadvantage? Exploring nativity, ethnicity, and health in midlife",
            "publication_id": 167,
            "pdf_file_name": "167.pdf"
        },
    	...
    ]

## Dataset sources

Provided by ICPSR, Digital Science, and SAGE Journals.

The dataset, publication, and citation metadata from ICPSR was gathered circa August 2018 from their [OAI-PMH endpoints](https://www.icpsr.umich.edu/icpsrweb/content/membership/or/metadata/oai.html)


## File conversion

The articles were converted from PDF to text using an open source Xpdf text extraction system using the following command after installing pdftotext. 

`pdftotext -raw <path_to_pdf.pdf> <path_to_txt.txt>`

The rationality behind this simplified process for converting pdfs to texts (there are many other approaches and tools available for this task) was:
1. To render the most usable txt files from available pdfs without over engineering for any specific types of pdf files (e.g., single column vs. multi-column) and 
2. To have a process that is easily reproducible across different machines for free. That is, not all PDFs convert the same way. Some are more error prone than others. More advanced OCR techniques might have been able to compensate where Xpdf might have fallen short, but relying on more sophisticated and perhaps costly text conversion processes would have made the conversion pipeline more expensive to reproduce and less portable across different applications. 

Participants are encouraged to use the converted texts or to try their own conversion process as the original pdfs are supplied with the competition dataset. We only ask that participants supply us with documentation for installing and running their conversion process if they choose to use another means for converting PDF files to plain text.  

## Annotation process:

All texts provided in the training set have been read by a human coder and all strings which make mention to the dataset in a publication were extracted and saved as metadata.

The goal of the annotation process was to capture mentions of a given dataset in a publication text to provide all possible synonyms of a dataset name (e.g. “National Health and Examination Survey”, “NHANES”, “NHANES I”, etc.) as part of the ground truth for training your model. This data is available here.

A list of general synonyms, such as “survey”, “data”, “study”, as well as some examples of word co-locations are available here (link to this information converted to JSON to be consistent?)

## Additional resources:

To assist in the task to identify research fields and research methodologies, we are supplying ontologies with sets of terms for each provided by SAGE Publications.
