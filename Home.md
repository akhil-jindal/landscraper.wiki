# landscraper - doing the dirty work for intellectual property (IP) decisions

__Contributer: Akhil Jindal__ | https://github.com/akhil-jindal/

---

## Table of Contents:

1.) [Introduction](#introduction)

2.) [Brief Background](#background)

3.) [Objectives](#objectives)

4.) [Techniques and Tools](#techniques)

5.) [Results and Conclusions](#results)

6.) [Appendix](#appendix)

---

## Introduction <a name="introduction"></a>

It's difficult to make IP decisions for newly developed technologies, especially early on.  Currently, IP decision makers include subject matter experts (SMEs), IP attorneys, and business strategists that work together and try to answer questions such as:

* What intellectual property strategy should we consider for our technology?
  * Patent
  * Trade secret
  * Other technology transfer mechanisms (e.g., publications, defensive public disclosures, etc.)

* How many and what kinds of 'key players' are practicing in this technology area?
  * Licensors?
  * Competitors?
  
* Can we forecast any roadblocks in securing protection and enforceability?

* Which aspects of our technology should we focus on for IP protection, and which require further development?

These questions are difficult to answer and require capital and time intensive resources, an require IP decision makers to deeply understand the technology and the state of the art, and avoid analysis paralysis, emotional bias, and decision fatigue.

---
## Brief Background <a name="background"></a>

__What is a patent?__

* A patent is a form of intellectual property. A patent gives its owner the right to exclude others from making, using, selling, and importing an invention for a limited period of time (e.g., twenty years).
* The patent rights are granted in exchange for an enabling public disclosure of the invention (e.g., a patent application)

__What a patent application looks like:__

In red boxes below are the portions of the patent application that ___landscraper___ relies upon, namely:
* Title
* Assignee - who has the right to the patent
* Publication classification - granular classification of the patented invention
* Abstract - 150 word (or less) description
* Detailed description - an exhaustive description, encompassing all proposed embodiments, variations and applications
* Claims - a legal term that describes the extent (i.e. the scope, of the protection conferred by a patent) or the protection sought in a patent application

![alt text](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/images/patent_app_I.png)

<center> ........ </center> 

![alt text](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/images/patent_app_II.png)

<center> ........ </center> 

![alt text](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/images/patent_app_III.png)


__What does 'patentability' mean?:__

US patent laws usually require that, for an invention to be patentable, it must be:

* Patentable subject matter (i.e., a kind of subject-matter eligible for patent protection)
* Novel (i.e. at least some aspect of it must be new)
* Non-obvious
* Useful

__How many and what kinds of classifications are there for 'patentable subject matter'?:__

Here is a list of [Cooperative Patent Classifications (CPC)](https://www.uspto.gov/web/patents/classification/cpc/html/cpc.html).  I encourage you to navigate through this list to see just how granular the classifications are and to get a sense of the breadth of technologies that have been patented.


---
## Objectives <a name="objectives"></a>

__Goal:__

A user can input a sample patent application (i.e., a target patent application) and ___landscraper___ will provide a starting point for understanding the 'patent landscape' with information such as:
* A patent classification which corresponds to the target patent application
* Identification of 'key players' for your target patent application

__Assumptions:__

* Limited classifications to computer technology subject matter areas.  [In the U.S., it's one of the top technology fields seeking IP protection](https://www.wipo.int/edocs/infogdocs/en/ipfactsandfigures2018/).
  * CPC Class G06 represents a computing, counting and calculating class and coveres:
    * simulators which are concerned with the mathematics of computing the existing or anticipated conditions within the real device or system;
    * simulators which demonstrate, by means involving computing, the function of apparatus or of a system, if no provision exists elsewhere;
    * image data processing or generation.
  * [G06 sub-classifications used for training](https://www.uspto.gov/web/patents/classification/cpc/html/cpc-G.html#G06):
    * G06C - Digital computer in which all the computation is effected mechanically
    * G06D - Digital fluid-pressure computing devices
    * G06E - Optical computing devices
    * G06F - Electric digital data processing
    * G06G - Analogue computers
    * G06J - Hybrid computing arrangements
    * G06K - Recognition of data, presentation of data, record carriers, ahndling record carriers
    * G06M - Counting mechanisms; counting of objects not otherwise provided for
    * G06N - Computer systems based on specific computational models
    * G06Q - Data processing systems or methods, specifically adapted for admininstrative, commercial financial,  managerial superviory or forecasting purposes
    * G06T - Image data processing or generation, in general
* Used U.S. published patent applications available from https://patents.google.com

* Predictions rely on selected portions of a patent publication (see: [Brief Background](#background)), rather than the entire document as well as other related documentation (e.g., prosecution history, litigation outcomes, etc.).

* Down sampled training data to 100 patent applications in each classification
---

## Techniques and Tools <a name="techniques"></a>

### 1.) Prepare corpus:

___landscraper___ __python files and notebooks:__

  * [./notebooks/scraper.ipynb](https://github.com/akhil-jindal/landscraper/blob/master/notebooks/scraper.ipynb): jupyter notebook used to generate corpus

  * [./scraper.py](https://github.com/akhil-jindal/landscraper/blob/master/scraper.py): module containing necessary functions and classes for ./notebooks/scraper.ipynb

__Imported libraries:__

  * [BeautifulSoup4](https://pypi.org/project/beautifulsoup4/) - pulling data of HTML and XML files
  * [requests](https://pypi.org/project/requests/2.7.0/) - send HTTP requests
  * glob - finds all the pathnames matching a specified pattern according to the rules used by the Unix shell
  * re - provides regular expression matching operations
  * csv - used to import and export spreadsheets and databases
  * os - provides a portable way of using operating system dependent functionality
  * [pandas](https://pandas.pydata.org/) - provides high-performance, easy-to-use data structures and data analysis tools 


### 2.) Training a classifier and evaluate performance

___landscraper___ __python files and notebooks:__

* [./notebooks/pipeline.ipynb](https://github.com/akhil-jindal/landscraper/blob/master/notebooks/pipeline.ipynb): jupyter notebook used to:
  * Convert corpus into matrix of token counts
  * Transform a count matrix to a normalized term-frequency times inverse document-frequency (tf-idf) representation
  * Train a model using the transformed representation of the corpus
  * Test and evaluate performance on a test set 

__Imported libraries:__

* [Sklearn](https://scikit-learn.org/stable/) - used to build pipeline
* [numpy](https://www.numpy.org/) - used to handle array objects


### 3.) Parameter tuning using grid search

___landscraper___ __python files and notebooks:__

* [./notebooks/gridsearch.ipynb](https://github.com/akhil-jindal/landscraper/blob/master/notebooks/gridsearch.ipynb) - used to:
  * run an exhaustive search of the best parameters on a grid of possible values
  * export best performing model
  
__Imported libraries:__

* [Sklearn](https://scikit-learn.org/stable/) - used to perform grid search
* [matplotlib](https://matplotlib.org/) and [scikitplot](https://scikit-plot.readthedocs.io/en/stable/) - used visualize parameter tuning results

### Apply best performing model

* [./notebooks/applymodel.ipynb](https://github.com/akhil-jindal/landscraper/blob/master/notebooks/gridsearch.ipynb)

---

## Results and Conclusions <a name="results"></a>

---

## Appendix <a name="results"></a>

---