# Who pays when usage doubles?

[Course home](../README.md) · [Week 6 lecture and exercise](../lectures/06.md)

A customer loves your product and starts using it twice as often. Are you making more money? Compare three ways of charging for AI. Use the historical prices below throughout the discussion.

## Tesla · Buy once or subscribe?

In April 2024, Tesla [cut the US price of its supervised driving assistance software](https://www.reuters.com/business/autos-transportation/tesla-cuts-price-full-self-driving-software-by-third-8000-2024-04-21/). The upfront price fell from $12,000 to $8,000. The monthly subscription fell from $199 to $99.

Two drivers each plan to keep a car for eight years. One wants the feature every month. The other wants it only for three months of road trips each year. Assume the price stays fixed, customers can cancel monthly and the upfront purchase adds no resale value. Ignore interest for now.

1. Compare the two options for each driver. How many **paid months** does it take for the subscription to cost more than the upfront purchase?
2. Both prices fell. Which option became relatively more attractive? What would Tesla need to learn about customers who switch plans to judge the effect on revenue?

## OpenAI · What is a subscriber buying?

In February 2023, OpenAI [introduced ChatGPT Plus](https://openai.com/index/chatgpt-plus/) at $20 a month. Subscribers received faster responses and priority access during busy periods. In May 2024, [OpenAI extended GPT-4o to free users](https://openai.com/index/gpt-4o-and-more-tools-to-chatgpt-free/), with a message limit up to five times higher for Plus subscribers.

Imagine you manage Plus. A colleague argues that improving the free product will cost you paying customers. Another expects more people to try it and eventually subscribe. Design a test that could distinguish those effects. Which existing customers and new users would you track separately? How would you account for the cost of serving both groups?

## Scribe Assist · Set a price for meeting notes

Scribe Assist transcribes meetings and summarizes decisions and action items. A consultant who bills $200 an hour expects to save five hours a month. Your team proposes a $40 monthly subscription.

For this exercise, build the cost estimate from [OpenAI's original developer prices](https://openai.com/index/introducing-chatgpt-and-whisper-apis/). Whisper cost $0.006 per minute of audio. GPT-3.5 Turbo cost $0.002 per 1,000 tokens of text. These are separate charges for the developer building Scribe Assist.

Assume each meeting lasts 60 minutes and consumes 10,000 tokens in total to produce the summary. Allow $4 per customer per month for other variable costs. Compare a consultant with 20 meetings a month and a team lead with 100.

**Make a recommendation.** Calculate each customer's monthly contribution at $40. Decide whether to offer unlimited use, include an allowance or charge by the minute. Explain how much of the consultant's saved time can realistically turn into revenue. Which customer would you expect to choose your plan first?

One last question for the product team. Could a higher share of users upgrading to paid accounts leave Scribe Assist worse off? Use the numbers in your proposal to defend your answer.
