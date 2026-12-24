---
layout: "reading"
title: "I understand every part. Why don’t I understand the system?"
series: "Essays"
topic: "Learning by building"
position: 2
---

I’ve gone through the database lectures, read the relevant chapters, implemented parts of a database and I have a strange problem.

I understand the individual pieces. I don’t understand the system as a whole.

Eg. ask me how to find a key in a B+ tree. Now ask me a slightly different question.

I have a store. There’s one item left in the inventory. Two people, sitting in two different cities, just bought it. Who gets it?

Where do I start reading?

The index can help both of them find the very same item. As a matter of fact, the faster I make the index, the faster both of them can find it.

Somewhere I have to figure out what each transaction saw, what it was allowed to change, whether the change went through and what we told each customer. And, for the fun of it, let’s switch off the machine halfway through.

There’s no chapter in the book called “Who gets the last item?”

This is what I like about using a store to explain databases. Open the store on page 1 and keep running the business till the end of the book.

Every once in a while, do something really stupid to the store.
