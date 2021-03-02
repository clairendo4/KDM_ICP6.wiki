**ICP6 PRESENTATION**
* **DESCRIPTION ABOUT THE ICP**
This ICP focuses on LDA which is a process of generating a list of topics from a text corpus where we have to specify the number of topics we are looking for. LDA uses probability to determine if a word belongs to a topic. In this ICP, we will be doing some hands on training of LDA. A source code has been provided alongside an amazon reviews dataset which we will be working with. Using the provided source code and the reviews dataset, we will play around with hyperparameters in the source code and compare our results with the base parameters and other values we chose.

* **OBJECTIVE OF THE ICP**
The objective of this ICP is to learn how to train our model for LDA tasks and how to analyze results based on the parameters provided. Also our goal is to run the source codes many times while changing the values of our hyperparameters to see if there would be an improvement in our model or not. This can help us learn how hyperparameters affect topic modelling and how to wisely chose them during LDA tasks

* **DESIGN AND IMPLEMENTATION(SCREENSHOTS AND EXPLANATIONS)**
_**2)Run the source code multiple times (7 to 10timesminimum) and in each of these runs do the following:**_
_**a.Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters). **_
For this task, I will be working with the following parameters;
 1. **Alpha(Document-topic density):** This hyperparameter controls the prior distribution over topic weights in each document. From my understanding, Alpha is responsible for smoothing the document preferences over topics and thus changing its value should have an impact when plotting the distribution of topic weights for the same document under models fit with different alpha values
Source: http://ethen8181.github.io/machine-learning/clustering/topic_model/LDA.html
1. **Eta(Word topic density):** this parameter is for the prior distribution over word weights in each topic
1. **Number of Topics:** the number of topics parameter represents the value for the number of expected latent topics to be extracted from the training corpus
I will be changing the values of these three parameters and displaying my results
**The table below shows the different values I chose for my hyperparameters and their coherence score as well as a brief observation. I will be changing the values of these three parameters and displaying my results**

Please refer to this link for better visualization of table meanwhile i copied and pasted the table below but it is better if viewed from the link provided
https://github.com/clairendo4/KDM_ICP6/blob/main/TABLE-HYPERPARAMETERS.pdf

**TABLE WITH HYPERPARAMETERS AND JUSTIFICATION OF WHY I CHOSE THE VALUES SEEN**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/Table/table1.1.png)
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/Table/table1.2.png)
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/Table/table1.3.png)
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/Table/table1.4.png)
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/Table/table%201.5.png)



* **b. Find the coherence score and record it.**
I have recorded the coherence scores on the table above
* **c. show your pyLDAvis visualization.**
First I will start by showing the LDAvis visualization for our base parameters which where (alpha=auto, eta=0.61 and num_topics =7)

**SCREENSHOTS**
Below are the screenshots for each of the cases on the table above, I have explained my observations on the last column. Screenshots of the codes can be found at    for every case

**Case1** 
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case1/lda%20visualization.png)
**Case 2**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case2/lda%20visualization.png)
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case2/LDAvis.png)
**Case 3**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case3/lda%20visualization.png)
**Case 4**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case4/lda%20vis.png)
**Case 5**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case5/lda%20visualization.png)
**Case 6**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case6/lda%20visualiztion.png)
**Case 7**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case7/lda%20visualization.png)
**Case 8**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case%208/LDA%20visualiztion.png)
**Case 9**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case9/lda%20visualiztion.png)
**Case 10**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case10/lda%20visualization.png)
**Case 11**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/CASE11/lda%20visualization.png)

**Case 12**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case12/lda%20visualization.png)

**Case 13**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case13/LDA%20VIS.png)

**Case 14**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case14/lda%20visualization.png)

**4) Justify your selection of 3 hyperparameters and their respective values in each of these runs.**
I chose these three parameters because, during my research on LDA topic modelling parameters , , eta and alpha were the top common ones I came across, it was a little  hard to understand their roles theoretically so I decided to use them in the code so I can see how the affect the results of our runs. As for number of topics, I was interested in this parameter because as we know we are currently on topic modelling and our goal is identifying topics from a set of documents so the number of topics parameter should play an important role in this.
** The last column of my table justifies why I chose a particular value.** 


**5) In your opinion, for each of these 3 hyperparameters what is the best value and why ?**
In my opinion, the best value I selected was for case 14 and this is because my LDA visualization was clean and you could see how the topics are spaced out unlike the other cases where we had lots of overlaps. Also the coherent score for this case was 36% and this made me realize that the coherence score could be higher as in case 10 which recorded my highest coherence score of 50% but the lda visualization is not the best.  

* **CONCLUSION**
1. _**i)What I learned from the ICP**_
This ICP was very helpful for me as I understood the concepts surrounding  LDA topic modelling and the various hyperparameters used during model training.  I learned about alpha which is a parameter which handles topic distribution per document and eta handles word distribution per topic. I found these two parameters to be very important. More so, I was able to play around with values of some of the hyperparameters and see how the LDA visualization looks like with each value. 


1. _**ii)Challenges faced in the ICP**_
The only challenge I faced was at the beginning of my ICP, trying to understand what are the best values to use for the hyperparameters I chose but after running the code for 14times with different values each time, I became more comfortable with how the hyperparameters affect the model
 *** SCREENSHOT OF GITHUB REPOSITORY**
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/screenshot%20of%20github%20repository.png)
* **VIDEO LINK**

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=7e30b834-d464-4392-a7b1-acdf0060ca17






