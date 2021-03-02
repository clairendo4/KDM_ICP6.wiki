**ICP6 PRESENTATION**
* **DESCRIPTION ABOUT THE ICP**
This ICP focuses on LDA which is a process of generating a list of topics from a text corpus where we have to specify the number of topics we are looking for. LDA uses probability to determine if a word belongs to a topic. In this ICP, we will be doing some hands on training of LDA. A source code has been provided alongside an amazon reviews dataset which we will be working with. Using the provided source code and the reviews dataset, we will play around with hyperparameters in the source code and compare our results with the base parameters and other values we chose.

* **OBJECTIVE OF THE ICP**
The objective of this ICP is to learn how to train our model for LDA tasks and how to analyze results based on the parameters provided. Also our goal is to run the source codes many times while changing the values of our hyperparameters to see if there would be an improvement in our model or not. This can help us learn how hyperparameters affect topic modelling and how to wisely chose them during LDA tasks

* **DESIGN AND IMPLEMENTATION(SCREENSHOTS AND EXPLANATIONS)**
_**2)Run the source code multiple times (7 to 10timesminimum) and in each of these runs do the following:**_
_**a.Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters). **_
For this task, I will be working with the following parameters;
1. **Alpha(Document-topic density): **This hyperparameter controls the prior distribution over topic weights in each document. From my understanding, Alpha is responsible for smoothing the document preferences over topics and thus changing its value should have an impact when plotting the distribution of topic weights for the same document under models fit with different alpha values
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
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/Table/table1.4.png}
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/Table/table%201.5.png)

	Num_ of _Topics	Alpha	Eta	Coherence score	LDA visualization observation/reason why I chose hyperparameter values
Baseline parameters	7	auto	0.61	0.3993986621605316	We notice an overlap in topic 7 and 8
Case 1	7	symmetric	0.61	0.4040016372690112	For the first case I decided to maintain the eta and num_of_topics parameters but change the alpha parameter to see if alpha will have a big effect on our results. We notice an overlap with topics 4 and 8 as well as topics 1 and 3. Also the coherence score wasn’t much affected so lets reduce the number of topics and see if we solve the overlap issue or get better coherence score
Case 2	5	auto	0.61	0.4137225588970958	Reducing the number of topics improves on the visualization. We do not have any overlap and the coherence score changes only by a %. Let’s maintain these values but for the eta value. I will reduce it drastically and see how it affects our model
Case 3	5	auto	0.01	0.42416637391739564	Reducing the eta value from 0.61 to 0.01 might not be a good idea as we can notice a slight overlap between topics 4 and 5. So lets increase the eta value and see what happens
Case 4	6	auto	0.91	0.4595378315330532	We can observe an increase in the coherence score but Increasing the eta value causes overlap in topic 1 and 3 as well as topic 5 and 6. 
Case 5	6	asymmetric	0.61	0.4334035307528133	Using alpha as asymmetric, we notice a better spacing in the LDA visualization and no overlap. Topic 1 and 2 as the largest topics with highest percentage of tokens. Let’s maintain alpha as asymmetric and number of topics as 6 and rather reduce eta to see if we get better results for the next case
Case 6	7	asymmetric	0.91	4845389360239792	Highest coherence score I have seen so far which was as a result of increasing the eta value and leaving alpha as asymmetric. Topic 1 carries 54% of the tokens and we notice an overlap with three topics 5,6,7. From here I can now see how asymmetric value for alpha and high values of eta are affecting our model
Case 7	10	asymmetric	0.91	0.41328583095727217	Topic 1 covers most of the tokens, topic 5,6,7,8,9,10 overlaps. Let’s try these same parameters but this time put alpha as auto to see if we get some improvement
Case 8	10	auto	0.91	0.46061487147544977	Topic 1 covering over 60% of the tokens and a lot of overlap with topics 5,6,7,8,9,10. However the coherence score was better. Let’s reduce the number of topics and play around with the eta values while maintaining alpha as auto
Case 9	8	auto	0.71	0.41796292329158197	This is not a good one, there is a lot of overlap in almost all the topics except topic 1 and 4.
Case 10	6	asymmetric	1.0	0.5000019887084983	I decided to bump the eta value to a 1.0 and we notice a great increase in the coherence score but for the lda visualization, we notice there is an overlap with topic 5 and 6. So let’s play around with the alpha value while maintaining the eta value at 1.0 to see if we get any improvement
Case 11	6	auto	1.0	0.42359885655690394	Changing alpha to auto  removes the overlap in topic 5 and 6 but overlaps topic 4 and 3. Let’s change alpha again while maintaining the same values for the other parameters and see if it makes any difference
Case 12	6	symmetric	1.0	0.4107871606381357	Changing the value of alpha to symmetric kind of makes it worse as we seeing the topics closer to each other and an overlap with topics 4,5 and 6. The coherence score is not that different from when we had alpha as symmetric so I can conclude that with this dataset, alpha as asymmetric produces a better visualization
Case 13	7	asymmetric	1.2	0.40146815011602827	Increasing the value of eta makes it worse as we notice topic 1 covering almost all the tokens and 4topics overlapping with very small percentages. Since I got a better coherent score when eta was at 1.0, I will change the value back to 1.0 and rather change the number of topics parameter
Case 14	
5	asymmetric	1.0	0.3635594493196759	Since I noticed from my previous parameter alterations that when I set eta to a higher value but not too high precisely 1.0 and alpha as asymmetric, I see some good results I decided to reduce the number of topics to see if I get improvements on my visualization and we can see here that , changing the number of topics to 5 and using the values stated above, we notice we are getting the lowest coherent score from all my runs but the lda visualization looks good, no overlaps and with topic 1 covering 62% of the tokens 



* **b. Find the coherence score and record it.**
I have recorded the coherence scores on the table above
* **c.show your pyLDAvis visualization.**
First I will start by showing the LDAvis visualization for our base parameters which where (alpha=auto, eta=0.61 and num_topics =7)

* **Screenshots**
Below are the screenshots for each of the cases on the table above, I have explained my observations on the last column. Screenshots of the codes can be found at    for every case

Case1 
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case1/lda%20visualization.png)
Case 2
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case2/lda%20visualization.png)
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case2/LDAvis.png)
Case 3
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case3/lda%20visualization.png)
Case 4
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case4/lda%20vis.png)
Case 5
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case5/lda%20visualization.png)
Case 6
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case6/lda%20visualiztion.png)
Case 7
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case7/lda%20visualization.png)
Case 8
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case%208/LDA%20visualiztion.png)
Case 9
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case9/lda%20visualiztion.png)
Case 10
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case10/lda%20visualization.png)
Case 11
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/CASE11/lda%20visualization.png)

Case 12
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case12/lda%20visualization.png)

Case 13
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case13/LDA%20VIS.png)

Case 14
![](https://github.com/clairendo4/KDM_ICP6/blob/main/SCREENSHOTS/case14/lda%20visualization.png)

* **4)Justify your selection of 3 hyperparameters and their respective values in each of these runs. **
I chose these three parameters because, during my research on LDA topic modelling parameters , , eta and alpha were the top common ones I came across, it was a little  hard to understand their roles theoretically so I decided to use them in the code so I can see how the affect the results of our runs. As for number of topics, I was interested in this parameter because as we know we are currently on topic modelling and our goal is identifying topics from a set of documents so the number of topics parameter should play an important role in this.
 The last column of my table justifies why I chose a particular value 
* **5)In your opinion, for each of these 3 hyperparameters what is the best value and why ?**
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






