# Automatic deidentification 

The purpose of automatic deidentification is to remove proper names that occur before the body of the text itself because that is where most names are present. To find and remove these names and some other deidentifying information (e.g. emails, student ids), we use regular expressions that match strings that look like proper names, emails, student ids, etc. as the only content on the line.

Here's [an example of a file](https://github.com/writecrow/ciabatta/blob/master/automatic_deidentification/files_with_headers/Fall%201993/ENGL%20101/LN/1/101_LN_1_IRL_1_M_90009_HSW%26W.txt) before the deidentification script was run. And here's [the same file](https://github.com/writecrow/ciabatta/blob/master/manual_deidentification/final_version/Fall%201993/ENGL%20101/LN/1/101_LN_1_IRL_1_M_90009_HSW%26W.txt) after the script was run. You can see that the name _Malik Parrish A_ before the main body of the text was removed.
## Preparing files to be processed

Before you run the deidentification script on your files, you need to make sure that you have followed all the previous steps. The most important thing is that punctuation in your files has been standardized, and the files need to be in a .txt format. The script takes in folders with subfolders and creates a new folder called  “deidentified”, which will replicate the original folder structure. We have included a folder with some sample files for you to run the script on. Both the folder and the script are inside [ciabatta](https://github.com/writecrow/ciabatta) > [automatic_deidentification](https://github.com/writecrow/ciabatta/tree/master/automatic_deidentification). The folder is called “[files_with_headers](https://github.com/writecrow/ciabatta/tree/master/automatic_deidentification/files_with_headers)” and the Python script is called “[ciabatta_deid.py](https://github.com/writecrow/ciabatta/blob/master/automatic_deidentification/ciabatta_deid.py)”.

## Running the script

Download the script and the folder with the sample files. There are **two ways** (a and b below) you can download them.

a) From the git website: Navigate to the ciabatta directory, then in the upper right corner click on button and select “Download zip”. This will download the zip file on your computer. Then unzip the file (Windows users: ensure you unzip the file), and you will have the script with the folder on your computer.

b) From the terminal: Navigate to the ciabatta directory, then in the upper right corner click on button and copy the link
Now navigate to your computer terminal (Windows: Prompt) and run this line:

* `git clone https://github.com/writecrow/ciabatta.git`

* This will download the git directory with the script and the files on your computer. 

Now in your terminal, navigate to where your downloaded ciabatta folder is. For example, if you unzipped the files to your Desktop, navigate to your Desktop.

`cd Desktop`
	
Navigate inside the automatic_deidentification folder where the script and files are inside ciabatta

On Mac: `cd ciabatta/automatic_deidentification`
On Windows: `cd ciabatta\automatic_deidentification`


Run this command in your terminal to run the script:
	`python ciabatta_deid.py --directory=files_with_headers`
	
where ciabatta_deid.py is the name of the script, and files_with_headers is the name of the directory with the text files you want to deidentify. After you run the script, you should now have a new folder inside ciabatta called “deidentified”. 

## Check and count your files	

Make sure all of your files have been processed correctly.

On Mac: `ls deidentified/**/**/**/**/**/*.txt | wc -l`

On Windows (PowerShell ISE): `ls deidentified\**\**\**\**\**\*.txt | Measure-Object -Line`

[Return to Home page](https://github.com/writecrow/ciabatta/wiki)







