The Corpus Text Processor is a downloadable application for Windows and Mac that provides batched (multiple-file) operations for common corpus processing tasks. The screenshot of the application below shows the 4 tasks that are currently available.

![Screenshot of application UI](https://user-images.githubusercontent.com/4305692/75635296-83c5d500-5bda-11ea-9253-13d789613dda.png)

After executing the operations on a set of files in a given folder, the Corpus Text Processor provides debugging output, indicating how many files were processed, and which files, if any, had issues.

**Contents**
- [Download](#download)
  * [Trouble installing?](#trouble-installing-)
- [Create a top level folder](#create-a-top-level-folder)
- [Process folder](#process-folder)
- [Document inspection](#document-inspection)
- [Known limitations](#known-limitations)

***


## Download
- [Windows](https://github.com/writecrow/corpus_text_processor/releases/download/v1.0-beta2/CorpusTextProcessor.exe) (v1.0-beta2; released February 22, 2020)
- [Mac](https://github.com/writecrow/corpus_text_processor/releases/download/v1.0-beta3/MAC_CorpusTextProcessor.pkg) (v1.0-beta3; released Feburary 29, 2020)

### Trouble installing?
- See [Mac Installation](https://github.com/writecrow/corpus_text_processor/wiki/Mac-Installation)
- See [Windows Installation](https://github.com/writecrow/corpus_text_processor/wiki/Windows-Installation)

## Create a top level folder
Before running the tool, it is recommended that you create a new top level folder to save your processed files to. You can create that folder at the same level of the top level parent directory for the files you wish to process. You don’t need to recreate the subdirectory structure because the Crow corpus processing tool will do this for you. 

## Process folder
To run the tool, choose the folder that you want to process (below, “Original”) and your output folder to save the processed data to (below, “Converted”). You can only process a folder, not individual files. If you have multiple subdirectories to convert, just choose the parent directory. The Crow corpus processing tool will process all the subdirectories and recreate the directory structure in the output folder. DO NOT select the same folder to read and write the files. 
File types that are supported include .pdf, .doc, .docx., .html, and .pptx.

INSERT IMAGE HERE

## Document inspection
Once the files have been processed (after each processing step), inspect documents to ensure proper conversion:
1. Check for errors in the program’s debug window

2. Determine whether you have the same number of input and output files: 
   a. If you open a folder in Windows File Explorer you can see the number of files in the bottom left corner (see 
      screenshot below).
      INSERT IMAGE HERE
   b. For Macs, right click and choose “Get Info” to get the number of files

3. Check if there are any files that haven’t been processed correctly. Look for files of size 0 bytes or 1 byte. Change your view to list view in order to see the file sizes of all the files in a folder.

4. For any files that have failed to process, troubleshoot a couple of items:
   a. Is it read only? If so, try opening and saving the input file in Word before running the program again. 
   b. Is the file name too long? Try renaming the file, retaining important information in the filename (e.g., 
      name or group number)
   c. Are there special characters in the file name? If a file doesn’t convert, check for special characters in 
      the file name: colons and other symbols, other language characters, etc. Remove these from the file name and 
      try again. 

## Known limitations
Text-as-image PDFs, potentially some character encoding types, potentially files that consist primarily of non-Romanized characters.






