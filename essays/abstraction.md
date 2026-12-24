---
layout: "reading"
title: "When does an abstraction get in the way?"
series: "Essays"
topic: "What we can see"
position: 12
---

I have a problem with abstraction. I also have a framework for practically everything.

What do I do when I build a framework? Identify the commonality, abstract it out, build on top of it. When the framework breaks, either revisit the framework or introduce a new concept.

[My problem with abstraction](/abstraction.html) was that it hides the fundamentals and, along with them, the bugs in the underlying system. How much of this am I doing with my own frameworks?

Eg. SQL. I can use a database for years without knowing how a single record is stored on disk. Now, one fine day, a query that used to take a few milliseconds takes 40 seconds.

`EXPLAIN`.

I find this feature of databases very interesting. The database has a language to communicate to me how it intends to solve the problem I have communicated to it in another language.

What would be the equivalent of `EXPLAIN` for a framework? For a business?

If I could go as deep into the underlying system as my understanding of the system permits, would I still have a problem with abstraction?
