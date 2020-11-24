## Contents

- [Before you run this script](#Before-you-run-this-script)
- [Getting started](#Getting-started)
  * [More help?](#more-help)
- [Required installations](#Required-installations)
- [Downloading the script and files](#Downloading-the-script-and-the-files)
- [Running the script on Mac](#Running-the-script-on-Mac)
- [Running the script on Windows](#Running-the-script-on-Windows)

## Before you run this script

Before you run the deidentification script on your files, you need to make sure that your data is converted to .txt, UTF8 encoded, and punctuation in your files has been standardized. For these steps you can use our [Corpus Text Processor](https://github.com/writecrow/ciabatta/wiki/Corpus-Text-Processor).

## Getting started
The purpose of the header script is to create new filenames that include metadata and add headers with metadata to each file. This way, the metadata information is present in the filename and in the file itself.
Before showing you how to run the script, we will provide some definitions of we mean by metadata, headers, filename. 

* Metadata: metadata is all the information you have about the texts in your corpus that you would like to keep, for instance, the college, the type of assignment, the student’s proficiency, etc. Here’s an example of some columns from the demo data metadata spreadsheet: ![](https://github.com/writecrow/ciabatta/blob/master/images/metadata_spreadsheet.png)

* Headers. We use headers to store the metadata information mentioned above in each text in our corpus. For Crow, we add the metadata for a text between <> on the top of the text. Here is an example of a file header: ![](https://github.com/writecrow/ciabatta/blob/master/images/headers_example.png)

<img src="(https://github.com/writecrow/ciabatta/blob/master/images/headers_example.png" width="400" height="300" />

* Filename. The script standardizes the filenames to include codes that reflect information in your metadata. In Crow, our standard filename looks like this: 106_PS_1_SAU_1_M_10304_UA.txt, where:

> * 106 is the course
> * PS is the assignment code (Position Argument)
> * 1 stands for First Draft
> * SAU is the code for student’s country of origin (Saudi Arabia)
> * 1 is year in school (freshman) 
> * M is for gender (male)
> * 10304 is an internal Crow ID
> * UA is for the University of Arizona

### More help?

For a video demonstration, click below.

[![click for video](https://img.youtube.com/vi/HCHNs4JTqvA/mqdefault.jpg)](https://www.youtube.com/watch?v=HCHNs4JTqvA)


## Required installations

Before you try to run this script, make sure you have the following installed:


| _If you have Anaconda installed_ | _If you have installed Python another way_ |
|--------------------------------------|--------------------------------------------------|
| `conda install pandas`               |   `pip install pandas`                           |
| `conda install xlrd`                 |   `pip install xlrd`                             |
| `conda install pyyaml`               |   `pip install pyyaml`                           |


## Downloading the script and the files

We have included a folder with some sample files for you to run the script on. Both the folder and the script are inside [ciabatta](https://github.com/writecrow/ciabatta) > metadata. The folder is called **standardized**, and the Python script is called **ciabatta_headers.py**. Inside the **standardized** folder there are three course subfolders: 101, 102 and 10600. When you run the script, you need to specify a course subfolder. 

Here's what the folder structure inside the **ciabatta** folder looks like:

![](https://github.com/writecrow/ciabatta/blob/master/images/ciabatta_folder_structure.png)

There are **two ways** (a and b below) you can download them.

a) From the git website: Navigate to the [ciabatta directory](https://github.com/writecrow/ciabatta), then in the upper right corner click on the "Code" button and select “Download zip”. This will download the zip file on your computer. Then unzip the file (Windows users: ensure you unzip the file), and you will have the script with the folder on your computer.

b) From the terminal: Navigate to the [ciabatta directory](https://github.com/writecrow/ciabatta), then in the upper right corner click on the "Code" button and copy the link.
Now navigate to your terminal on a Mac (in Windows, use Command Prompt or Powershell) and run this line:

`git clone https://github.com/writecrow/ciabatta.git`

This will download the git directory with the script and the files on your computer. 


## Running the script on Mac

Adding metadata to your files should come after your corpus files have been converted to .txt, encoded into UTF-8, and standardized to ascii characters (only for English). To do this, use the [Corpus text processor](https://github.com/writecrow/ciabatta/wiki/Corpus-Text-Processor). 

Before you run the script, check how many files there are in the folder **standardized/101** to make sure that it is the same number of files after you run the script. To count the number of files, run the following command:

`ls standardized/101/**/**/*.txt | wc -l`

After you’ve downloaded the ciabatta folder (See [Downloading the script and files](#Downloading-the-script-and-the-files)), navigate to metadata subfolder with this command:

`cd metadata`

When you’re inside the metadata subfolder, you’re ready to run the script. 
As a reminder, to run the script, you will need two components: a folder with your corpus in .txt files and a spreadsheet with metadata. Here is the command to run the script:

`python ciabatta_headers.py --directory=standardized/101 --master_file=metadata_folder/master_student_data.xlsx`

Now check how many files are in the new folder **files_with_headers**. To count the number of files, run the following command:

`ls files_with_headers/**/**/**/**/*.txt | wc -l`

## Running the script on Windows

Adding metadata to your files should come after your corpus files have been converted to .txt, encoded into UTF-8, and standardized to ascii characters (only for English). To do this, use the [Corpus text processor](https://github.com/writecrow/ciabatta/wiki/Corpus-Text-Processor). 
 
After you’ve downloaded the ciabatta folder (See Section … on how to do that), navigate to metadata subfolder with this command:

`cd metadata`

When you’re inside the metadata subfolder, you’re ready to run the script. Before you run the script, check how many files there are in the folder **standardized/101** to make sure that it is the same number of files after you run the script. To count the number of files, run the following command:

`ls standardized/101/**/**/*.txt | Measure-Object -Line`

As a reminder, to run the script, you will need two components: a folder with your corpus in .txt files and a spreadsheet with metadata. Here is the command to run the script:

`python ciabatta_headers.py --directory=standardized\101 --master_file=metadata_folder\master_student_data.xlsx`

where directory is the place where you saved your files, and master_file is the path to your metadata spreadsheet.
Now your metadata folder should have a new folder called files_with_headers. Let’s first run the `ls` command to see if it is there and then visually inspect the folder to make sure that the files have new filenames and headers. Also, check how many files are in the new folder **files_with_headers**. To count the number of files, run the following command:

`ls files_with_headers/**/**/**/**/*.txt | Measure-Object -Line`

Return to [Home page](https://github.com/writecrow/ciabatta/wiki)









