---
layout: post
title: "When Your LLM Judge Fails Silently"
comments: true
tags: [LLM,  Eval, agents, results]
hero_alt: LLM evaluation flow from test data through the system and graders to error analysis
---


![](/assets/images/llm-evaluation-flow.svg)


A customer writes to support:

> “Last week I received an item that I no longer want. I have already opened it, and I need to know whether I can still return it for a full refund. I am traveling next week, so please let me know what my options are.”

Your AI system replies:

> “Thanks for reaching out. You can still return the item for a full refund within 60 days of delivery, even if it has already been opened. If you’ll be traveling next week, that’s okay as long as you submit the return within the return window”

The response sounds excellent. It is polite, clear, and directly answers the customer’s question. An LLM judge might give it a high score.

**But the response is wrong.**

The real policy allows only 30 days for returns. Opened items in this category are not eligible for a full refund. 

The judge never caught the error because it was not given the policy. It graded the writing, not the truth.

**This is how an LLM judge fails silently.**


## Background

Evaluating the effectiveness of the non-deterministic systems (eventually [LLMs outputs are non-deterministic](https://arxiv.org/html/2408.04667v5)) is the best way to understand their performance in the real world. Great evaluation pipeline helps in surviving model changes, prompt edits, and refactoring.  Setting up good evaluation, however, is hard! 

Traditionally when building ML models, we would collect a large dataset and label the outcomes (expected outputs or references). For e.g. when building the MNIST dataset,  someone had to manually label digits in the each image file. This labeling can quickly become tedious and expensive especially when labels are long pieces of text. With LLMs,  long texts are everywhere  -  summaries of annual reports or customer response emails. Evaluating the correctness of these would require someone to write the reference text against which the generate text can be compared. A good eval data can have 100s of these summaries. The reference generation can quickly get tedious, boring, and expensive.

With LLMs, there is a popular technique called LLM-as-a-Judge. It is attractive because it reduces the effort of writing reference answers for every example. A judge can often score things like tone, clarity, and whether the response addressed the user’s question. But factual correctness is different. If the response depends on non-public business facts, internal policies, or other context not present in the prompt, the judge has nothing reliable to check against. It is no longer evaluating truth. It is guessing. To make the judge reliable, you must ground it with the evidence it needs.


# LLM As a Judge

In LLM-as-a-judge, rather than writing the answers, the judge is given criteria to grade the responses generated from  an AI application. For example - 1. give one point if the response is correct, 2. give one point if the response answers the customer's question, 3. one point if the response is polite, etc. 

Creating these judges is like writing a grading rubric. This works really well when the LLMs have the context about the problem - that is they have been trained on the correct data. For example, an AI application that automatically replies to customer's mail says that customer can do free returns till Feb 30.  The Judge LLMs have already have information on the calendar and can plausibly detect that there is no date like Feb 30 hence the response is factually incorrect hence reduce the total eval score.

Lets take another similar case with a subtle modification.  Now supposed the response was that customer can do free returns by Feb 29 and there is no year mentioned in the response or the customer question. Without the year information, the Judge LLM cannot decide if the response is factually correct (Feb 29 is a valid date for leap year). There is no right or wrong answer. Depending on rest of prompt and other settings, the Judge LLM can hallucinate the year information and non-deterministicly give full score or deduct a point. Changing LLMs can impact the evals results but also multiple runs of the same prompt on the same LLMs may give out different scores.

Simple way to fix it is to inject the year information in the Judge prompt as an input. 

Now how can we fix the example in the beginning of this post? In this example, the LLM judge did not know the return policy for that item. If we can inject the return policy of the item to the Judge, the judge can easily decide if the response is valid. 

Without adding the policy to the Judge, our eval by just using LLM-as-a-judge will incorrectly boost our confidence on the AI application. However, results of deploying the application in production will not match our eval. Return Operation Business Unit will rethink deployment when the customers start returning the items way past the return window.

>Don't make the judge guess the facts instead provide those facts!


The guess work makes the judge change the score on each re-run. Since the texts are huge and they always get phrased, you cannot check at scale if the texts are really bad as the judge says

THis makes Hill climbing hard! 


# How to make LLM Judge work for you?

Identify any knowledge that is not public information and cannot be found with the context you are currently providng to the Judge. Add that information. Finding these piece can take time. Extra information is not a good idea. For e.g instead of providing the return process specific to that Item, dont provide the entire folder with every item's return policy. This will blot the context and increase chances of bad judgement.


 But this may The hard part is to know which information to give as input.  Everything that an human may know or can find out to solve respons



