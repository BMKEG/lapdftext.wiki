#### Installation Instructions 

Follow this link to for one-click installers for LAPDF-Text:

http://bmkeg.github.io/lapdfInstallers.html

Once built, you can use the command line to issue text extraction commands on PDF files.
The current version of LA-PDFText requires Java 1.6 in order to run and supports the following operating systems: 

* MacOSX (Developed on Mountain Lion, but should work in most environments). 
* Windows XP
* Linux

Mac and windows users can run their installers by simply double-clicking the installer icon while Linux users are provided with a *.tar.gz archive. 

_Note: OS X 10.8 (Mountain Lion) introduced a new security feature that, by default, limits "acceptable" applications to only those downloaded from the Mac App store. Thankfully, you can alter this in the system preferences. Go to "Security & Privacy" and change the "Allow applications downloaded from:" to "Anywhere". LA-PDFText will launch successfully after this change._

#### Command-line functionality 

Usage of the tool as a software application is currently based on a set of command-line functions. 

**$ blockStatistics** ```input-dir-or-file``` [```output-dir```]

* ```input-dir-or-file``` - the full path to the PDF file or directory to be extracted 
* ```output-dir``` (optional or '-') - the full path to the output directory 

Running this command on a PDF file or directory will generate 
statistics about each chunk in each pdf document .

**$ blockify** ```input-dir-or-file``` [```output-dir```]

* ```input-dir-or-file``` - the full path to the PDF file or directory to be extracted 
* ```output-dir``` (optional or '-') - the full path to the output directory 

Running this command on a PDF file or directory will attempt to generate 
one XML document per file with unnannotated text chunks .

**$ blockifyClassify** ```input-dir-or-file``` [```output-dir```] [```rule-file```]

* ```input-dir-or-file``` - the full path to the PDF file or directory to be extracted 
* ```output-dir``` (optional or '-') - the full path to the output directory 
* ```rule-file``` (optional or '-') - the full path to the rule file 

Running this command on a PDF file or directory will attempt to generate 
one XML document per file with text chunks annotated with section.

**$ debugChunkFeatures** ```input-dir-or-file``` [```output-dir```] [```rule-file```]

* ```input-dir-or-file``` - the full path to the PDF file or directory to be extracted 
* ```output-dir``` (optional or '-') - the full path to the output directory 
* ```rule-file``` (optional or '-') - the full path to the rule file 

Running this command on a PDF file or directory will generate a CSV file for the PDF that can act as a template for rule files. All available features are listed .

**$ extractFullText** ```input-dir-or-file``` [```output-dir```] [```rule-file```] [```sec1``` ... ```secN```]

* ```input-dir-or-file``` - the full path to the PDF file or directory to be extracted 
* ```output-dir``` (optional or '-') - the full path to the output directory 
* ```rule-file``` (optional or '-') - the full path to the rule file 
* ```sec1``` ... ```secN``` (optional) - a list of section names to be included in the dump 

Running this command on a PDF file or directory will attempt to extract uninterrupted
two-column- formatted text of the main narrative section of the paper with one 
font change (i.e. for papers that use a smaller font for methods sections).
Figure legends are moved to the end of the paper (but included), and 
tables are dropped.

**$ imagifyBlocks** ```input-dir-or-file``` [```output-dir```] 

* ```input-dir-or-file``` - the full path to the PDF file or directory to be extracted 
* ```output-dir``` (optional or '-') - the full path to the output directory 

Running this command on a PDF file or directory will attempt to generate 
one image per page with text chunks drawn out with labels describing 
the predominant Font + Style of each block. This is helpful in developing
rule files.

**$ imagifySections** ```input-dir-or-file``` [```output-dir```] [```rule-file```]

* ```input-dir-or-file``` - the full path to the PDF file or directory to be extracted 
* ```output-dir``` (optional or '-') - the full path to the output directory 
* ```rule-file``` (optional or '-') - the full path to the rule file 

Running this command on a PDF file or directory will attempt to generate 
one image per page with text chunks drawn out with section labels.
This is intended to provide a debugging tool.

**$ watchPdfFolder** ```COMMAND``` ```dir-to-be-watched``` ```output-dir``` [```rule-file```]

* ```COMMAND``` - the command to be executed: 
 - ImagifyBlock
 - ImagifySection
 - Blockify
 - BlockifyClassify
 - ReadText
* ```dir-to-be-watched``` - the full path to the directory to be watched 
* ```output-dir``` (optional or '-') - the full path to the output directory 
* ```rule-file``` (optional or '-') - the full path to the rule file 

This program maintains a watcher on this directory to execute the 
denoted command on any PDF files added to the directory. 
The system will then delete the appropriate files and folders
when the originating PDF file is removed.

Note that this function has not been fully tested and may fail. 

#### Recommended use of the system.

 


Note: The development of rule files will be covered in more detail in another page.