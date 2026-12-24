---
layout: "reading"
title: "A common interface for cloud services"
series: "Earlier notes"
topic: "Software and interfaces"
position: 7
---

## An ORM-like interface for every component of the tech stack

A uniform layer across clouds, allowing one to pick the best service for each job.

Eg. if you need a queue, use Kafka the way you’d use SQS.

[Aiven pricing](https://aiven.io/pricing)

I don’t remember what I was thinking at the time.

The idea was to provide a common interface for open-source services so they could act as drop-in replacements for cloud services.

Eg. if you’re using SQS and want to move to managed or self-hosted Kafka, all you’d need to do is change the adapter.

## De-cloud

The cloud had its moment. It’s time to go back to bare-metal providers. Cheap access to hardware that can run software clusters.
