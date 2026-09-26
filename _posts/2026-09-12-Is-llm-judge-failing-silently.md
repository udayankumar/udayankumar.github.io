---
layout: post
title: "Is your LLM Judge Silently failing you?"
comments: true
tags: [LLM,  Eval, agents, results]
hero_image: /assets/images/llm-evaluation-flow.svg
hero_alt: LLM evaluation flow from test data through the system and graders to error analysis
---





![](/assets/images/llm-evaluation-flow.svg)
Evaluating the effectiveness of the non-deterministic systems (eventually [LLMs outputs are non-deterministic](https://arxiv.org/html/2408.04667v5)) is the best way to understand their performance in the real world. Great evaluation pipeline helps in surviving model changes, prompt edits, and refactoring.  Setting up good evaluation, however, is hard! 

Traditionally when building ML models, we would collect a large dataset and label the outcomes (expected outputs or references). For e.g. when building the MNIST dataset,  someone had to manually label digits in the each image file. This labeling can quickly become tedious and expensive especially when labels are long pieces of text. With LLMs,  long texts are everywhere  -  summaries of annual reports or customer response emails. Evaluating the correctness of these would require someone to write the reference text against which the generate text can be compared. A good eval data can have 100s of these summaries. The reference generation can quickly get tedious, boring, and expensive.

With LLMs, there is a popular technique of using LLM as a Judge. This was designed in the hopes to cut down the effort & monotony of labelling the data as a LLM can judge the outputs without providing any reference labels. Yay!  This is where I want to remind everyone about the - [No Free Lunch](https://en.wikipedia.org/wiki/No_free_lunch_theorem) theorem. LLM-as-a-Judge works well when the question and the label were part of LLMs training data. If they were not (which most of the enterprise data is not), the simple LLM-as-a-Judge evaluation is BAD! 

Lets see why 

# LLM As a Judge

In LLM-as-a-judge, rather than writing the answers, the judge is given criteria to grade the responses generated from  an AI application. For example - 1. give one point if the response is correct, 2. give one point if the response answers the customer's question, 3. one point if the response is polite, etc. 

Creating these judges is like writing a grading rubric. This works really well when the LLMs have the context about the problem - that is they have been trained on the correct data. For example, an AI application that automatically replies to customer's mail says that customer can do free returns till Feb 30.  The Judge LLMs have already have information on the calendar and can plausibly detect that there is no date like Feb 30 hence the response is factually incorrect hence reduce the total eval score.

Lets take another similar case with a subtle modification.  Now supposed the response was that customer can do free returns by Feb 29 and there is no year mentioned in the response or the customer question. Without the year information, the Judge LLM cannot decide if the response is factually correct (Feb 29 is a valid date for leap year). There is no right or wrong answer. Depending on rest of prompt and other settings, the Judge LLM can hallucinate the year information and non-deterministicly give full score or deduct a point. Changing LLMs can impact the evals results but also multiple runs of the same prompt on the same LLMs may give out different scores.

Simple way to fix it is to inject the year information in the Judge prompt as an input. 



Here is a more realistic example - 

Suppose you want to build an AI application that responds to the customer questions. The customer sends a message asking 'By when can I return this item for a full refund?'.  Lets say that the generated response is 'Hello \<Customer Name\>, you have 60 days for the free returns after the delivery'.  Again if just using a LLM judge, it will probably give full score - addressed the customer, responds to the question and gives a clear response. But is it factually correct?  is 60 days return the policy of the company? or is 60 days the return policy for this type of item?  We cannot eval for these without a  
identifying the correct policy and checking against it. The result would be hallucinated. To eval correctly,  the relevant policy has to be given to the Judge as a reference input. 


Without adding the policy to the Judge, our eval by just using LLM-as-a-judge will incorrectly boost our confidence on the AI application. However, results of deploying the application in production will not match our eval. Return Operation Business Unit will rethink deployment when the customers start returning the items way past the return window.

Don't make the judge guess the facts instead provide those facts!



# How to make LLM Judge work for you?

Identify any knowledge that is not public information and cannot be found with the context you are currently providng to the Judge. Add that information. Finding these piece can take time. Extra information is not a good idea. For e.g instead of providing the return process specific to that Item, dont provide the entire folder with every item's return policy. This will blot the context and increase chances of bad judgement.


 But this may The hard part is to know which information to give as input.  Everything that an human may know or can find out to solve respons

AS it turns out that without the context the judge score 



