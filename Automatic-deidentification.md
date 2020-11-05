[Home](https://github.com/writecrow/ciabatta/wiki) > [Adding Headers](https://github.com/writecrow/ciabatta/wiki/Adding-headers-and-changing-filenames) > [Deidentification](https://github.com/writecrow/ciabatta/wiki/Deidentification) > **Automatic Deidentification**

# Automatic deidentification 

## Contents
- [Before you run this script](#Before-you-run-this-script)
- [Getting started](#getting-started)
- [Downloading the script and the files](#downloading-the-script-and-the-files)
- [Running the script on Mac](#running-the-script-on-Mac)
  * [More help? Video on how to run the script on Mac](#More-help-Video-on-how-to-run-the-script-on-Mac)
- [Running the script on PC](#running-the-script-on-PC)
  * [More help? Video on how to run the script on PC](#More-help-Video-on-how-to-run-the-script-on-PC)
- [Next steps](#Next-steps)


## Before you run this script

Before you run the deidentification script on your files, you need to make sure that you have followed all the previous steps. 

* Punctuation in your files has been standardized, and the files need to be in a .txt format (For these steps you can use our [Corpus Text Processor](https://github.com/writecrow/ciabatta/wiki/1.-Tools:-Corpus-Text-Processor)).

* Filenames have been standardized and headers with metadata information have been added to your files. (For these steps you can use our [Filename and Header Script](https://github.com/writecrow/ciabatta/wiki/Adding-headers-and-changing-filenames)).

The script takes in folders with subfolders and creates a new folder called  “deidentified”, which will replicate the original folder structure. 

## Getting started

The purpose of automatic deidentification is to remove proper names that occur before the body of the text itself because that is where most names are present. To find and remove these names and some other identifying information (e.g. emails, student ids), we use regular expressions that match strings that look like proper names, emails, student ids, etc. as the only content on the line.

Here's [an example of a file](https://github.com/writecrow/ciabatta/blob/master/automatic_deidentification/files_with_headers/Fall%201993/ENGL%20101/LN/1/101_LN_1_IRL_1_M_90009_HSW%26W.txt) before the deidentification script was run. And here's [the same file](https://github.com/writecrow/ciabatta/blob/master/manual_deidentification/manual_deidentification_demo_data/Fall%201993/ENGL%20101/LN/1/101_LN_1_IRL_1_M_90009_HSW%26W.txt) after the script was run. You can see that the name _Malik Parrish A_ before the main body of the text was removed.

## Downloading the script and the files

We have included a folder with some sample files for you to run the script on. Both the folder and the script are inside [ciabatta](https://github.com/writecrow/ciabatta) > automatic_deidentification. The folder is called **files_with_headers** and the Python script is called **ciabatta_deid.py**.

There are **two ways** (a and b below) you can download them.

a) From the git website: Navigate to the [ciabatta directory](https://github.com/writecrow/ciabatta), then in the upper right corner click on the "Code" button and select “Download zip”. This will download the zip file on your computer. Then unzip the file (Windows users: ensure you unzip the file), and you will have the script with the folder on your computer.

b) From the terminal: Navigate to the [ciabatta directory](https://github.com/writecrow/ciabatta), then in the upper right corner click on the "Code" button and copy the link.
Now navigate to your terminal on a Mac (in Windows, use Command Prompt or Powershell) and run this line:

`git clone https://github.com/writecrow/ciabatta.git`

This will download the git directory with the script and the files on your computer. 

## Running the script on Mac

Now, in your terminal, navigate to where your downloaded ciabatta folder is. For example, if you unzipped the files to your Desktop, navigate to your Desktop.

`cd Desktop`
	
Navigate inside the automatic_deidentification folder where the script and files are inside ciabatta:

`cd ciabatta/automatic_deidentification`

Before you run the script, check how many files there are in the folder **files_with_headers** to make sure that it is the same number of files after you run the script. To count the number of files, run the following command:

`ls files_with_headers/**/**/**/**/*.txt | wc -l`

NOTE: There should be 40 files in the **files_with_headers** folder.

Now you can run the script with the following command:
	`python ciabatta_deid.py --directory=files_with_headers`

This is what it looks like in your terminal:
![](https://github.com/writecrow/ciabatta/blob/master/images/screenshot_mac.png)

where ciabatta_deid.py is the name of the script, and files_with_headers is the name of the directory with the text files you want to deidentify. After you run the script, you should now have a new folder inside ciabatta called “deidentified”. Make sure all of your files have been processed correctly with this command:

`ls deidentified/**/**/**/**/**/*.txt | wc -l`

### More help? Video on how to run the script on Mac
Here is [a video demonstration](https://www.youtube.com/watch?v=mSH9NSCpWa4) of how to run the automatic deidentification on Mac. Hope this helps!

## Running the script on PC (PowerShell ISE)

Now, in your terminal, navigate to where your downloaded ciabatta folder is. For example, if you unzipped the files to your Desktop, navigate to your Desktop.

`cd Desktop`
	
Navigate inside the automatic_deidentification folder where the script and files are inside ciabatta:

`cd ciabatta\automatic_deidentification`

Before you run the script, check how many files there are in the folder **files_with_headers** to make sure that it is the same number of files after you run the script. To count the number of files, run the following command:

`ls files_with_headers\**\**\**\**\*.txt | Measure-Object -Line`

NOTE: There should be 40 files in the **files_with_headers** folder.

Now you can run the script with the following command:
	`python ciabatta_deid.py --directory=files_with_headers`

This is what it looks like:
![](https://github.com/writecrow/ciabatta/blob/master/images/Screenshot%20of%20running%20deid%20script%20on%20windows.jpg)

where ciabatta_deid.py is the name of the script, and files_with_headers is the name of the directory with the text files you want to deidentify. After you run the script, you should now have a new folder inside ciabatta called “deidentified”. 
Make sure all of your files have been processed correctly with this command:

`ls deidentified\**\**\**\**\**\*.txt | Measure-Object -Line`

### More help? Video on how to run the script on PC
Here is a video demonstration of how to run the automatic deidentification on PC. Hope this helps!

## Next steps 

The automatic deidentification script that you just used helped with removing proper names that occur before the body of the text itself. However, student and instructor names can appear in the body of the text. To remove names in the body of the text, you can use our [Manual Deidentification Tool](https://github.com/writecrow/ciabatta/wiki/Manual-deidentification).

Return to [Home page](https://github.com/writecrow/ciabatta/wiki)







