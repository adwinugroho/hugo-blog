---
title: "My Journey Into Omnichannel as a Backend Engineer"
date: 2026-10-10T11:48:17+07:00
draft: false

categories: ["TIL", "WIL", "Research"]
tags: ["architecture", "system design", "engineering", "microservices", "distributed system"]
toc: false
author: "adwin"
---

Feels like I wanna dance in the middle of an orchestration. Do you know an orchestra? So many instruments playing together. But it's not about music, nor is it about `Kubernetes`, hehe.

Omnichannel commerce is a strategy that aims to deliver a consistent experience for customers across multiple channels. It's a term commonly used in e-commerce and retail to describe a business strategy that aims to provide a seamless shopping experience across all channels, including in-store, mobile, and online. This could mean providing customers with the same inventory, pricing, and promotions across all channels, or offering a unique experience depending on how customers choose to interact with your brand [^1].

For example, imagine you have an online store and want to sell your products on as many e-commerce platforms as possible (Shopee, TikTok Shop, Blibli, Lazada, etc.), including your own online store website. You have to list all your products on those platforms, maintain stock, inventory, orders, and so on. You even have to manage your offline store. Can you imagine how painful that would be? I'm already dizzy just writing that sentence. I wish it were as simple as signing up and putting everything into one single app.

Don't get me wrong. I'm just telling you about omnichannel in e-commerce. That doesn't mean omnichannel doesn't exist in other fields. Of course, implementing omnichannel in other industries is possible because the main purpose of omnichannel is to integrate online and offline channels to provide a seamless customer experience. In this case, channels are the different touchpoints of your business, whether it's retail, F&B, banking, or even tech companies [^2].

![Multichannel concept](/image/content/article/what-i-learned-about-omnichannel-as-a-backend-engineer/image-1-multichannel.jpeg)

The key is `integration`. Why? Because there's another concept called multichannel.

In multichannel commerce, businesses have multiple channels to sell their products, but those channels don't necessarily communicate or share information with one another. The stock in each channel might be different. Imagine customer A buys a product through social media, and then customer B buys the same product through your website.

Your customer service team might not even know that customer A and customer B bought the same product because the channels (yes, we call those platforms channels) aren't integrated with one another. The history across all channels is independent. Stock, orders, and other information are managed separately.

Maybe, as a business owner, you have one bank account where all the payments eventually go, but you still have no idea which channel brings you the most benefits. You still have no idea how to synchronize your stock or shipping information across all those channels. Oh, you got it right! You'll probably find out at the end of the month from the marketing team, right? But you're still not leveraging your business effectively because you have to manage all of that manually.

![Omnichannel concept](/image/content/article/what-i-learned-about-omnichannel-as-a-backend-engineer/image-1-omnichannel.jpeg)

Unlike multichannel, omnichannel takes the concept I mentioned in the first paragraph a step further. The channels are integrated into a connected ecosystem. For example, at my previous workplace, I worked at **Jubelio**, a SaaS omnichannel platform that integrated various e-commerce platforms with several integrated products to support its core omnichannel system.

My experience as a backend engineer involved developing supporting products for the core omnichannel platform, such as a chat system and an online store builder (similar to Shopify). I did a lot of research on other platforms like Shopee, Lazada, and TikTok Shop. I had to figure out how to integrate with them and how to maintain the right patterns for retrieving data such as buyers, messages, products, and so on.

One of the experiences I'm most proud of was developing a feature to handle millions of requests from various e-commerce webhooks. I helped my lead build an efficient architecture using a `consumer-based` approach to synchronize the latest buyer messages. We handled many challenges, such as idempotent message processing, request rate limiting, and concurrent processing with goroutines while keeping the system reliable and responsive.

Even better, when we had to handle events like 12.12 sales across Southeast Asian e-commerce platforms, we couldn't just buy a bigger server and scale that node with hundreds of pods. As backend engineers, we had to know how to leverage Redis, rotate and refresh access tokens, and implement tricky real-time messaging because the messages didn't originate from us; they came from marketplace webhooks.

We initially thought about periodically hitting an endpoint to check for new messages. But that approach would introduce unnecessary network requests and additional latency. A better approach was to use `Supabase` with self-hosting. However, after several iterations and as the number of tenants increased to thousands, the server started becoming bloated.

Many thanks to my mentor, my teacher, and my lead, *Mas Apsya Dira*, who gave me the idea to implement `Redis-based Server-Sent Events` to handle real-time messages. He led us in changing the tech stack, and of course, we got good results. He also taught me about the `Debounce Pattern`, which we used to group incoming buyer messages and preserve the conversation context before sending them to our own AI service.

As far as I know, to this day, `Jubelio Chat` and `Jubelio Store` are still reliable and continue to deliver good performance to their users.

Want to make managing your business easier? Check out [Jubelio Omnichannel](https://jubelio.com/)

### References

[^1]: https://www.oracle.com/asean/retail/omnichannel/what-is-omnichannel/

[^2]: https://ocean.bca.co.id/en/artikel/definisi-omnichannel
