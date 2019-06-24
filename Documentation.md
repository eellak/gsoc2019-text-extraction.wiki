Table of Contents
* [Introduction](#introduction)
* [Project Goals](#project-goals)
* [Community Bonding Period](#community-bonding-period)
* [Coding Period](#coding-period)
 * [Week 1](#week-1)
 * [Week 2](#week-2)
 * [Week 3](#week-3)

## Introduction
The text data that is available online is enormous and is increasing, accelerated,
every day. From simple tweets, status updates and movie reviews to news, scientific
papers and government legislation, the text is a significant part of unstructured data. In
order to make use of that data, we need to analyze it and since human computational
speed is no comparable to the speed that this data is generated, we need fast,
automated computational techniques. Quantitative text analysis is the automated
method of processing large amounts of text, in order to perform various tasks, such as
information retrieval, sentiment classification, stylometric analysis, etc. Such analysis is
currently done by powerful programming tools and libraries, open source, or not, written
in many languages, such as Python and R, and backed by organized communities and
individuals.

Unfortunately, each tool covers only a subset of the possible linguistic features,
since they are usually developed for a specific task. For example, Python’s spaCy has
way fewer readability indices than R’s udpipe, but it implements named entity
recognition (NER), which is absent from udpipe (a further comparison between these
two packages can be found here). So, in order to obtain a unified result, with every
desired feature, it is vital for different tools to be integrated together under a single
platform. Also, in order to operate those tools, high technical skills and the knowledge of
numerous programming environments are required. The above points make the text
analysis a strenuous task for a big community of scientists, coming from sociopolitical
and humanities scientific fields, who do not necessarily have strong programming skills
Therefore, my incentive is to develop a friendly Graphical User (GUI) Interface
tool, that combines many existing text analysis packages in order to extract linguistic
features and quantitative text profiles from multilingual text. The extracted results would
be formatted in a way that allows them to be used for further analysis and processing.
The tool shall facilitate text analysis and make it available to everyone. Additionally, it
shall be built in a way that ensures modularity and scalability to make future
development easier. Such a tool with this structure does not exist (the existing GUIs are
restricted to a single package and work as a demonstration of its capabilities) and I
strongly believe that it will boost research in all areas that require processing of large
amounts of text and attract the open source community to built on it.

## Project Goal
The ultimate goal of the project is the development of an integrated tool for quantitative
text analysis. A tool that brings together a series of existing algorithms and
computational models, but in a user-friendly and seamless way. 

## Tool Architecture
The tool is a Desktop GUI developed by electron, using ReactJS for front-end and MongoDB as a database.

Regarding the running environment, the choice between desktop and web was made taking into consideration the work cycle in quantitative text analysis; at first, big text data are imported into the program. Then, a processing script runs over these texts to produce the results, which are, finally, exported in a specific format. On one hand, in a web GUI the tool would be platform independent and easily available and reachable to everyone, but the communication between the user and the program would be done by uploading and downloading the data, which requires a good internet connection for the user and a strong server, capable of executing the scripts, on the app's part. With a desktop GUI on the other hand, although the program runs locally, using user's resources, it needs to be downloaded once, without the hassle of data sending and works on demand.

In order to facilitate the creation of a possible web version of the tool, we decided to use electron for the development, which is a framework that builds desktop apps using web technologies. Apart from using laguages that are specifically designed for the development of user interfaces, having the app written in HTML, CSS and Javascript, makes the web migration a fast and flawless process.

[comment]: <> (Add info about reactjs, quanteda and mongodb)