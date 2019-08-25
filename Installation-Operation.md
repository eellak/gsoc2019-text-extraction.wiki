## Prerequisites
In order to run the application, the user must have installed the following:

 * [R language](https://www.r-project.org/)

 * [MongoDB](https://www.mongodb.com/) (the service should be up and running on port 27017, the installation’s default)

## Installation
Just double click the .exe file. The program will be installed in "C:\Users\user\AppData\Local\Programs" folder and a shortcut will appear on desktop.

## Operation
After the installation is complete, double-clicking the exe will start the application.

On the first execution of the program, a mini configuration takes place right, as shown below. Here, the user has to enter, through a system dialog, the R bin folder and the R library folder.

The first one is the folder which includes the executables "R.exe" and "Rscript.exe" and which is located in the R installation folder.

The second one is the folder where all the necessary packages will be downloaded and stored. It can be any valid folder of the system. Though, we suggest the specific path (C:\Users\user\Documents\R\win-library\3.6.x\), because this is the default library folder of R.

The user can access these settings at any time, by clicking "Settings" which is located in "File" window menu.

![demo image 1](https://github.com/eellak/gsoc2019-text-extraction/blob/master/doc_images/demo1.png)

After selecting valid paths and clicking “Save”, the application checks if all necessary packages are properly downloaded and downloads them otherwise. Normally, the first time is the only time that the application will need to download something (and the only time that an internet connection will be needed)

The first time download can take a while (the total size of the files is ~500MB). When the application has finished checking/downloading, a relative message will appear at the console. From this point onward, the user can freely use the application.

![demo image 2](https://github.com/eellak/gsoc2019-text-extraction/blob/master/doc_images/demo2.png)

The application has three main screens/tabs, accessible from the side drawer; Input, Scripts and Results:

![demo image 3](https://github.com/eellak/gsoc2019-text-extraction/blob/master/doc_images/demo3.png)

At the "Input" tab, the user can input files by clicking the "+" button and select the ones to be processed.

![demo image 4](https://github.com/eellak/gsoc2019-text-extraction/blob/master/doc_images/demo4.png)

Then, at the “Scripts” tab, the user shall select the index category (readability, lexical diversity, miscellaneous) and index type that he wants to calculate upon the selected files.

![demo image 5](https://github.com/eellak/gsoc2019-text-extraction/blob/master/doc_images/demo5.png)

In the "Custom Script" tab, the user can create new scripts to be executed. The script should contain a name, a running environment and a path. Script arguments are optional. However, this last field offers a way to access the selected file paths, separated by space, by writing "{filepaths}". For instance, if the user has selected the files at the paths "C:\files\book1.txt" and "C:\files\book2.txt" and creates a new script with ```-calculate=all -files {filepaths}``` as script arguments, the application will interpret them as ```-calculate=all -files C:\files\book1.txt C:\files\book2.txt```.

![demo image 6](https://github.com/eellak/gsoc2019-text-extraction/blob/master/doc_images/demo6.png)

Lastly, at the results tab, the user can execute the selected built-in and custom scripts and export the results in text, csv and json format.

![demo image 7](https://github.com/eellak/gsoc2019-text-extraction/blob/master/doc_images/demo7.png)

Also, by clicking the underlined number in "tokensNum" and "vocabularyNum" columns, the user can see the tokens and the vocabulary lists, respectively.

![demo image 8](https://github.com/eellak/gsoc2019-text-extraction/blob/master/doc_images/demo8.png)


