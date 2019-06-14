# landscraper - doing the dirty work for intellectual property (IP) decisions

__Contributor: Akhil Jindal__ | https://github.com/akhil-jindal/

---

## Table of Contents:

1.) [Introduction](#introduction)

2.) [Brief Background](#background)

3.) [Objectives](#objectives)

4.) [Techniques and Tools](#techniques)

5.) [Results](#results)

6.) [Discussion of Outcomes](#discussion)

7.) [Appendix](#appendix)

---

## Introduction <a name="introduction"></a>

### The Problem:

It's difficult to make intellectual property (IP) decisions for newly developed technologies, especially early on.  Currently, IP decision makers include subject matter experts (SMEs), IP attorneys, and business strategists
that work together and try to answer questions such as:

* What intellectual property strategy should we consider for our technology?
  * Patent
  * Trade secret
  * Other technology transfer mechanisms (e.g., publications, defensive public disclosures, etc.)

* How many and what kinds of 'key players' are practicing in this technology area?
  * Licensing opportunities?
  * Competitors?
  
* Can we forecast any roadblocks in securing protection and enforceability?

* Which aspects of our technology should we focus on for IP protection, and which require further development?

These questions are difficult to answer and typically require capital and time-intensive resources. In addition, it is required that IP decision makers have a strong understanding of the technology and the current state of the art. Finally, in order to make effective strategic and business decisions, one must avoid analysis paralysis, emotional bias, and decision fatigue.

### The Goal:

___landscraper___ provides a starting point for understanding the 'patent landscape' for a given patent application, by providing information such as:

* Identification of a published patent classification corresponding to the patent application
* Identification of 'key players' (e.g., potential competitors and/or licensees) for the patent application

---
## Brief Background <a name="background"></a>

__What is a patent?__

* A patent is a form of intellectual property. A patent gives its owner the right to exclude others from making, using, selling, and importing an invention for a limited period of time (e.g., twenty years).
* The patent rights are granted in exchange for an enabling public disclosure of the invention (e.g., a patent application)

__What does 'patent landscape' mean?:__

A patent landscape is a snapshot of a patent situation of a specific technology, which can be used by IP decision makers to inform policy decisions, strategic research planning or technology transfer.

__What is a patent publication classification?:__

It is a system for examiners of patent offices or other people to categorize (code) documents, such as published patent applications, according to the technical features of their content.

For this project, I will be focusing on a particular [Cooperative Patent Classifications (CPC)](https://www.uspto.gov/web/patents/classification/cpc/html/cpc.html) class (G06, as discussed below).  Spending a couple minutes navigating through this link can give you a sense of the magnitude and granularity of patent classifications across a broad range of technical domains.

__What a patent application looks like:__

The red boxes below represent portions of the patent application that ___landscraper___ relies upon to predict the CPC parent publication classification (depicted in the top-right green box) and 'key players'.  In this context, 'key players' refers to businesses/organizations with the most "assigned" patents (depicted in bottom-left green box) within the identified CPC parent publication classification.

![alt text](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/patent_app_I.png)

<center> ........ </center> 

![alt text](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/patent_app_II.png)

<center> ........ </center> 

![alt text](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/patent_app_III.png)

---

## Objectives <a name="objectives"></a>

A total of three objectives were outlined in order to realize the goals of ___landscraper___. Several simplifications and assumptions (bulleted below) were made for each objective in order to overcome some of the challenges that each objective poses.

1.) [Prepare a corpus for training](#prep)
- Prepared a corpus using U.S. published patent applications available from Google.
- Selected a ‘small’ number of classifications involving computer technology.   [In the U.S., it's one of the top technology fields seeking IP protection](https://www.wipo.int/edocs/infogdocs/en/ipfactsandfigures2018/).
- CPC Class G06 represents a broad class covering: computing, counting and calculating class.  [Sub-classes](https://www.uspto.gov/web/patents/classification/cpc/html/cpc-G.html#G06) include:

| CPC Class |                                      Definition                                      |
|:---------:|:------------------------------------------------------------------------------------:|
|    G06C   |        Digital computer in which all the computation is effected mechanically        |
|    G06D   |                       Digital fluid-pressure computing devices                       |
|    G06E   |                               Optical computing devices                              |
|    G06F   |                           Electric digital data processing                           |
|    G06G   |                                  Analogue computers                                  |
|    G06J   |                             Hybrid computing arrangements                            |
|    G06K   | Recognition of data, presentation of data, record carriers, handling record carriers |
|    G06M   |                Counting mechanisms, counting of objects                              |
|    G06N   |                Computer systems based on specific computational models               |
|    G06Q   |               Data processing systems or methods, specifically adapted               |
|    G06T   |                              Image processing                                        |


2.) [Train classifiers and evaluate their performance](#train)

- Parameter tuning via a grid search was limited to several features/parameters

- Training data was down sampled to 100 patent applications per classification to create a balanced dataset

- Training and testing relied on selected portions of a patent publication (see: [Brief Background](#background)), and does not consider other related documentation (e.g., prosecution history, litigation outcomes, etc.).

3.) [Apply trained classifiers](#apply)

- Randomly sampled a patent publications to perform ‘key player’ prediction

---

## Techniques and Tools <a name="techniques"></a>

__1.) Preparing a corpus:__<a name="prep"></a>

[./notebooks/scraper.ipynb](https://github.com/akhil-jindal/landscraper/blob/master/notebooks/scraper.ipynb)

Google provides downloadable csv’s of patent applications that were filed by entities around the world. However, it was necessary to remove any non-U.S patents, using pandas and csv, from the list of potential patent applications to select for a corpus.

Imported libraries, requests and BeautifulSoup4, were utilized by _scraper.ipynb_ in order to fetch and extract text content for training, respectively. BeautifulSoup4 relies on an HTML source to provide a user with the ability to extract pertinent content (e.g., text, images, videos, etc.). In this case, the text content extracted by BeautifulSoup4 was converted into ‘utf-8’ format to ensure proper character encoding. 

File management, file navigation, and handling of regular expressions were performed by utilizing os, glob and re, respectively.

Finally, the text content for each patent application was saved to its corresponding classification folder.

__2.) Training classifiers and evaluating performance:__<a name="train"></a>

[./notebooks/pipeline.ipynb](https://github.com/akhil-jindal/landscraper/blob/master/notebooks/pipeline.ipynb)

The corpus was split into a training group and testing group, and then a pipeline was created, using sklearn, to
accomplish an assortment of tasks:

* Extraction of features 
* Conversion of corpus into sparse matrices of token counts
* Transformation of the count matrices to a normalized term-frequency times inverse document-frequency (tf-idf) representation
* Training of the model via a classifier (i.e., Naïve Bayes or SGDClassifier)

Stop words are provided by nltk, but are limited to common English words. There are many other words
frequently used in patent applications that do not add ‘value’, ‘meaning’ or ‘context’ to the semantics of the
document. For this reason, several patent-specific stop words and their corresponding word-stems and
lemmatizations were added to the ‘out-of-the-box’ stop word list provided by nltk.

SGDClassifier, as provided by sklearn, offers the ability to fine tune parameters and other features of the
classifier in order to yield predictions that meet the user’s standard. A cross validation grid-search was
performed to tune a selected number of parameters and then matplotlib and scikitplot were used to visualize
the results across the three trained models (i.e., ‘an out-of-box’ SGDClassifier, SGDClassifier with stop words,
SGDClassifier with tuned parameters).

Finally, pickle was used to export the three types of SGDClassifiers for later testing on a broader set of data

__3.) Application of classifiers:__<a name="apply"></a>

[./notebooks/predict_G06.ipynb](https://github.com/akhil-jindal/landscraper/blob/master/notebooks/predict_G06.ipynb)

In order to accomplish the second goal of ___landscraper___, a ‘key player’ prediction was also necessary. Prior to this step, only classifications were offered as predictions. A function was created to identify the assignee (i.e., business, organization, etc.) with the largest number of assigned patents (i.e., mode) for a predicted
classification. This was implemented by querying the same .csv’s that were used to prepare the corpus.

After loading the three trained classifiers with pickle, a large sample set of patent applications that were not
included in the training or testing of the classifiers were used as input for predictions. Subsequently, their
prediction metrics were evaluated and are presented in the results section. Finally, a list of the top 'key player' for (3) randomly selected patent applications as well as their predicted CPC classifications was also performed.

---

## Results <a name="results"></a>

More detailed metrics can be found in the [Appendix](#appendix)

The following data set was used in the 'expanded test'.   

It should be noted, that this 'expanded test' uses data that has not been trained nor tested prior to model generation.

| CPC Class | Number of Patent Applications |
|:---------:|:-----------------------------:|
|    G06C   |              367              |
|    G06D   |               0               |
|    G06E   |               61              |
|    G06F   |              1717             |
|    G06G   |              100              |
|    G06J   |               88              |
|    G06K   |              880              |
|    G06M   |               14              |
|    G06N   |              182              |
|    G06T   |              895              |
|    G06Q   |              963              |


### Results for Classification Prediction:
    
| SGDClassifier (Model 1) | SGDClassifier w/ Stop Words (Model 2) | SGDClassifier w/ Parameter Tuning (Model 3) |
|:-----------:|:-------------:|:-------------:|
|![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model1_final.png) | ![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model2_final.png) | ![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model3_final.png)|

### An Example of 'Key Player' Prediction:

A random sample of 3 applications from the expanded testing set were selected.  Model 1 performs the worst in this sample test, where only 1 out of 3 classifications/'key players' were identified correctly.

However, we see the results improve for Model 2 and Model 3, where 2 out of 3 classifications and 'key players' were identified correctly.


__SGDClassifier (Model 1)__

![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/kp_1.png)


__SGDClassifier w/ Stop Words (Model 2)__

![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/kp_2.png) 

__SGDClassifier w/ Parameter Tuning (Model 3)__

![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/kp_2.png)

---

## Discussion of Outcomes <a name="discussion"></a>

Although the initial results of ___landscaper___ look promising.  It is important to establish a metric to compare the quality of predictions across the current and future models.  __Precision__ and __recall__ are two important evaluation metrics for comparing classification models (see graphic below).  Where tp → true positive, fp → false positive, fn → false negative.  In this classification context, a false positive (fp) results in a Type I error and a false negative (fn) results in a Type II error.

![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/p_vs_r.png)

To improve the results of ___landscraper___, I believe it would be beneficial to perform another grid-search that prioritizes __recall__ rather than precision.  The rationale being that: if the number of false negatives it predicts are minimized, then recall performance for a particular model can improve.  Stated differently, if the number of times the model fails to reject a false null hypothesis decreases, then recall performance can increase.  Accordingly, I believe that performing another grid-search involving a larger number of parameters and features to maximize recall performance will yield more sensitive results and serve as a more useful tool for IP decision makers.

Another aspect that I believe ___landscraper___ can improve upon is the quality of training data used.  Each patent application is organized slightly differently, as does the web-page representations (HTML) of each patent application.  This inconsistency made it difficult to cleanly extract the text content for only pertinent information (via BeautifulSoup).  If a better extraction protocol were developed then I believe the corpus quality would improve.  Accordingly, re-training ___landscraper___ with a higher quality corpus (and with larger number of documents per classification), would provide better predictive power.

Finally, the selection of classifications can be expanded in future training.  I think it would be interesting (and useful) to test whether a trained classifier could discriminate between two disparate classifications, rather than in the same field (as is the case with the sub-classes of G06).  

---

## Appendix <a name="appendix"></a>


__Model 1 - A starting point with SGDClassifier:__


Cross Validation Confusion Matrix |  Prediction Confusion Matrix
:--------------------------------:|:------------------------------------:
![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model1_cv_visual.png) | ![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model1_predict_visual.png)

Cross Validation Report |  Prediction Report
:--------------------------------:|:------------------------------------:
![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model1_cv_report.png) | ![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model1_predict_report.png)

__Model 2 - SGDClassifier w/ stop-words (both 'english' and patent-specific):__

Cross Validation Confusion Matrix |  Prediction Confusion Matrix
:--------------------------------:|:------------------------------------:
![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model2_cv_visual.png) | ![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model2_predict_visual.png)

Cross Validation Report |  Prediction Report
:--------------------------------:|:------------------------------------:
![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model2_cv_report.png) | ![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model2_predict_report.png)

__Model 3 - SGDClassifier w/ best performing parameters from grid-search:__

Cross Validation Confusion Matrix |  Prediction Confusion Matrix
:--------------------------------:|:------------------------------------:
![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model3_cv_visual.png) | ![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model3_predict_visual.png)

Cross Validation Report |  Prediction Report
:--------------------------------:|:------------------------------------:
![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model3_cv_report.png) | ![](https://raw.githubusercontent.com/akhil-jindal/landscraper/master/data/images/model3_predict_report.png)

---