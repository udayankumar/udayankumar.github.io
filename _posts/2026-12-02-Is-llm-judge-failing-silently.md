---
layout: post
title: "When Your LLM Judge Fails Silently"
comments: true
tags: [LLM,  Eval, agents, results]
hero_alt: Two LLM judging flows contrast an ungrounded judge that falsely passes an answer with a grounded judge that checks policy evidence
hero_image: /assets/images/llm-evaluation-flow.svg
---

![Two LLM judging flows: an ungrounded judge can miss false claims, while a grounded judge checks them against policy evidence](/assets/images/llm-evaluation-flow.svg)

Consider this hypothetical customer-support exchange:

> “Last week I received an item that I no longer want. I have already opened it, and I need to know whether I can still return it for a full refund. I am traveling next week, so please let me know what my options are.”

Your AI system replies:

> “Thanks for reaching out. You can still return the item for a full refund within 60 days of delivery, even if it has already been opened. If you’ll be traveling next week, that’s okay as long as you submit the return within the return window”

The response sounds excellent. It is polite, clear, and directly answers the customer’s question. An LLM judge gives it a high score.

**But the response is wrong.**

The real policy allows only 30 days for returns. Opened items in this category are not eligible for a full refund.

The judge never caught the error because it was not given the policy. It graded the writing, not the truth.

**This is how an LLM judge fails silently.**

## Background

Before we go into the details of what could have prevented this failure, lets get some context on why a LLM Judge is used here.

For several MLs task such as recognizing handwritten digits in [MNIST](https://en.wikipedia.org/wiki/MNIST_database), the expected answer is a single label. To evaluate the output, we only have to do a equality check  with the reference answer. Evaluating a customer support email or an annual report summary is less straightforward: many different answers can be correct. Simple equality check cannot work. We need to compare the outputs at semantic levels. Also, someone has to write reference answers for semantic comparison, but doing that for hundreds of examples quickly becomes expensive. Can we evaluate these responses without writing an ideal answer for each one?

LLMs provide a solution here! LLMs can be used as judges of the produced answer (LLM-as-a-Judge). It is attractive because it reduces the effort of writing reference answers for every example. Instead we need to provide reference evidence as a context to the Judge to decide factual correctness. A judge (or multiple judges) can often score metrics  like tone, clarity, and whether the response addressed the user’s question. Reference evidence is needed for every claim where Judge requires non-public business facts, internal policies, or other context since the judge has nothing reliable to check against. Without this evidence, it is no longer evaluating truth. It is guessing. For policy-dependent claims, relevant evidence is necessary, but it is not enough: the judge also needs a clear rubric and validation against human judgments.

This is exactly what is happening in example above. An AI output was evaluated by a LLM-Judge. But it was not provided the correct evidence leading to a silent failure. Even though LLM as a judge reduces considerable amount of evaluation effort, finding the right reference evidence is still extra work for the AI application developer and sometimes its faster to skip finding all the references and delivery the project. That is how ambiguity between correct and seemingly correct answers starts to creep in with dangers of silent judge failures. 

Grounding the judge starts with two things: the criteria it should apply and the evidence it needs to apply them. Let’s return to the customer-support example.


## LLM as a Judge

In LLM-as-a-judge, rather than writing the answers, the judge is given criteria to grade the responses generated from  an AI application. For example:

1. Give one point if the response is correct.
2. Give one point if the response answers the customer's question.
3. Give one point if the response is polite.

Designing an LLM judge starts with a grading rubric, but applying that rubric requires enough information to assess the answer. Some errors can be spotted using general knowledge. If a support response gives February 30 as a return deadline, the judge may correctly flag it because that date does not exist. It does not need the company’s return policy to identify this error.

But a plausible date or return window is different. In our opening example, both a 30-day and a 60-day return policy are possible. General knowledge cannot establish which one this company uses, or whether opened items qualify for a full refund. To assess those claims, the judge needs the applicable policy as reference evidence.


Here is an example prompt that combines the rubric with that evidence -

```text
Acting as a customer support specialist, your role is to score the correctness of the response to the customer’s message.
For factual information correctness consider the below provided reference information

grading rubric
1. Identify each policy-dependent factual claim.
2. Classify each as supported, contradicted, or unverifiable.
   Cite the relevant evidence for supported or contradicted claims.
3. Award the factual-correctness point only if every identified
   policy-dependent claim is supported.
4. ..

<Customer Message>
{Customer Message}
</Customer Message>

<Response>
{Response}
</Response>

<Reference>
{Grounding/Reference}
</Reference>

```

Applying this rubric to the opening example would produce the following assessment of its two main policy claims. This is an illustrative assessment, not output from an actual judge run.

| Claim in the response | Classification | Reference evidence |
| --- | --- | --- |
| The return window is 60 days from delivery. | Contradicted | The policy allows only 30 days for returns. |
| Opened items qualify for a full refund. | Contradicted | Opened items in this category are not eligible for a full refund. |

**Factual-correctness score: 0/1.** The point is withheld because these claims contradict the supplied policy. Completeness is evaluated separately; addressing the customer's questions does not make the policy claims correct.

Without providing the return policy to the Judge as a reference, our evaluations using LLM-as-a-judge may incorrectly score our AI application. And, evaluation scores may overstate production quality. The returns operations team may discover the gap when customers start requesting refunds outside the policy, citing promises the AI made—even though the system scored well in evaluations.

> Don't let the judge guess the facts. Provide them references!

Missing evidence can also lead to inconsistent judgments across runs. That makes it harder to tell whether a change to the application actually improved its answers or simply received a more favorable judgment. Manually reviewing long responses at scale is costly, so we need to measure the judge’s consistency alongside its agreement with human reviewers. This also makes Hill climbing harder. If the scores are unstable, how do we know if the improvements are working?

PS: The Judge prompt above still has to be tested/calibrated with hand-labelled or human scoring. This is required to measure the effectiveness of the judge.

## Practical challenges

### How do we know what information the judge needs?

We can again use the LLM! If we have an answer, we can ask the LLM to break it down into atomic claims. Now for each of these claims, we can check for references available to back this claim. If the answer is no, then we either build a system (for e.g.  RAG based) to search for missing evidence or hand annotate the reference in the eval dataset.

For example for this generated response:

> “The item can be returned within 30 days of delivery. Opened items in this category are not eligible for a full refund. The customer can still request a return before travel if the request is submitted within the window.”

We can extract the following atomic claims:

- Return window is 30 days from delivery.
- Opened items in this category are not eligible for full refund.
- The operational action available is to submit a return request before travel.
- That action is valid only if submitted within the allowed window.

Needed references:

- The exact policy clause defining the return window.
- The category-specific clause about opened items and refund eligibility.
- The workflow/process rule describing how a return request is initiated.
- If timing matters, the delivery date or order timestamp from the system.

Extracting claims gives us a starting point for gathering references. But there are several more practical challenges.

### How should we handle claims with missing evidence?

An unverifiable claim is not necessarily false. It means the supplied evidence is insufficient to decide. If the response promises a full refund but the reference only describes the return window, the judge should mark the refund claim as unverifiable and identify the missing evidence. Our rubric withholds the factual-correctness point in this case, but we should record the reason separately from a contradiction. We should also distinguish an unsupported promise from an appropriate request for clarification, such as asking for the item category before confirming refund eligibility.

These judgments can then help us improve the evaluation dataset. Collecting and clustering unverifiable claims across responses can reveal recurring gaps in the reference material. We can review those gaps and add the relevant sources, then re-evaluate the affected responses with the missing evidence in place.

### How do we find a claim that is missing in the response?

Checking the claims in an answer tells us whether what it says is supported. It does not tell us what the answer left out. For that, the judge needs a checklist derived from the customer’s question and the relevant response policy. This is the completeness check. In our example, the response should address return eligibility, full-refund eligibility, and the customer’s options before traveling. The judge can then check both whether the stated claims are supported and whether the required questions were answered.

### What if the answer and the judge share the same incomplete evidence?

Suppose our AI application retrieves the general 30-day return policy but misses the exception for opened items. If we give the judge those same references, it may approve a full-refund promise because it also lacks the exception. Agreement with the retrieved evidence does not tell us whether that evidence was sufficient. To catch this, include evaluation cases where we have independently identified the applicable policy and its exceptions. Check whether the retrieval step supplies those references, as well as whether the judge uses them correctly.

### How do we know the judge itself is working?

The judge needs its own evaluation dataset. Have human reviewers label examples using the relevant evidence, including correct answers, subtle policy errors, missing evidence, and incomplete responses. For our return example, we could keep the wording nearly identical while changing only the return window or the opened-item eligibility. Does the judge catch the change? Track incorrect answers that it approves, correct answers that it rejects, and whether it recognizes insufficient evidence. Re-run these checks when changing the judge's model, prompt, or reference retrieval. This turns calibration into a repeatable check rather than a one-time review.

### What if the evidence is outdated or conflicting?

Suppose the FAQ says 60 days, but the current category policy says 30. Providing both does not resolve which applies. Your evaluation needs the applicable policy version, effective dates, and a rule for which source takes precedence.

## Summary

A fluent answer can earn a high score while getting the policy wrong. Give your LLM judge the evidence needed to check factual claims, evaluate completeness separately, and test its judgments against human-labelled examples. A high score should reflect those checks; not how confidently the answer is written.
