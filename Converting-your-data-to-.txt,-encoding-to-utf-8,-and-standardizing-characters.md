## Contents

- [Overview](#Overview)
- [Converting files from their original format to txt](#Converting-files-from-their-original-format-to-txt)
  * [Rich text formats](#Rich-text-formats)
  * [Plain text format](#Plain-text-format)
- [Encoding to UTF8](#Encoding-to-UTF8)
- [Standardizing non-ASCII characters and remove non-English characters](#Standardizing-non-ASCII-characters-and-remove-non-English-characters)
- [Advantages of our Corpus Text Processor](#Advantages-of-our-Corpus-Text-Processor)

## Overview

If you want to use your offline corpus with any of the following:

* concordancing software (e.g., AntConc, Sketch Engine, WordSmith, LancsBox)
* programming languages (e.g., R, Python)
* PoS taggers and dependency parsers 

you typically need to complete the following steps:

* Convert files: from formatted text (e.g., MS Word documents) to plain text
* Encode: from different types of encoding (e.g., Windows-1251 or Cyrillic encoding) to the broadly used UTF-8 encoding
* Standardize: transforming all variations of the same character (e.g., quotation marks can be “, ", `` or «) to just one character (for the quotation marks example, everything is converted to "). 


## Converting files from their original format to txt

* Rich text formats

If you collect data from participants (e.g., student texts), they typically come in MS Word or PDF formats. MS Word and PDFs are rich text formats, meaning that they contain information about fonts, color, etc. They could also contain images and hypertext links. 

* Plain text format

In contrast to the rich format files, there are files that are in plain text format (e.g., .txt, .csv, HTML, XML, etc.). The plain text formats are independent from programs that require special encoding, which makes them more machine readable. Thus, files in rich text formats (i.e., which contains formatting) need to be converted to plain text format. 

## Encoding to UTF8 

The characters in text files can be encoded in a variety of ways. To ensure that the right characters are displayed on all computers, all your files need to be encoded in Unicode UTF-8, which is a universal character set. UTF8 is the most broadly used character encoding.

You can run a command to check the encoding of your files:

On a Mac: `file -i folder_name/*.txt`

## Standardizing non-ASCII characters and remove non-English characters

This step in the Corpus Text Processor standardizes the characters even further to ASCII by removing all non-English characters. ASCII (pronounced as ASS-kee) is an abbreviation from American Standard Code for Information Interchange, is a character encoding standard for the English language.

If your corpus is in a language other than English, you should not use this step of the Corpus Text Processor. Even if the language of your corpus uses the Roman alphabet but, let’s say, it has additional characters such as diacritics (e.g., áàãäâåāăąǎȃȧ), this step in the Corpus Text Processor will flatten/remove all the diacritics (e.g., a).

In addition to removing non-English characters, this step of the Corpus Text Processor also standardizes non-ASCII characters. For example, word processors often insert their only special versions for a few of the standard characters such as ' and ". These characters referred to as smart quotes (e.g., \u2018 and \u2019) should be replaced with ASCII versions of these characters. 

## Advantages of our Corpus Text Processor

* All three steps are in one package. Other programs are available that do one of these steps but the Corpus Text Processor allows you to do all three steps with one program. 
* Like some (but not all) other programs, the Corpus Text Processor attempts to alleviate some of the problems with converting PDFs by first converting the PDFs to Word. 
* We have also added logic to remove extra line breaks in cases where we are able to reliably remove them.
* The corpus text processor recreates the folder structure (and copies into a new location).
* Our team is actively using our tool, meaning that we are updating it as we encounter issues with our own corpus building.






