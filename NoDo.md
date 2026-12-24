---
layout: "reading"
title: "NoDo"
series: "Earlier notes"
topic: "Software and interfaces"
position: 9
---

## NoDo — Note-Doc

> A fast, personal writing space that evolves with its contributors.

### Philosophy

There are, fundamentally, two classes of software.

- Standalone software, used by one person to create information.
- Networked software, used to distribute information and collaborate.

The primary force driving each of these classes of software forward should differ.

Notes is primarily a standalone product. I should be able to take a note as quickly as possible. The way we’ve built collaboration on top of Notes makes the standalone product suck. I have to put up with the overhead of collaboration even when I am writing a note to myself.

NoDo is an old way of thinking about notes as standalone software and a new way of thinking about how to add collaboration to it. Every additional node, every collaborator, should add value to the document. Why should it slow me down or distract me?

## Can NoDo replace Paper, Confluence, GDocs, Coda?

### Use cases

- A personal writing app for notes and tasks. Clean, minimal, functional.
- A collaboration app that works with the other person’s notes app, task list, etc.
- Remote teams working together, each with their own set of tools.

### Features

- Fast, beautiful, minimal, distraction-free.
- Never come between a user and the note they’re trying to take.
- Deep, two-way integrations. Bring your own tool — BYOT `¯\_(ツ)_/¯`
- Notes, task lists, plugins, spaces and tables.

#### Inspirations

![](https://lh5.googleusercontent.com/kckRAQOjuRq25LTUo8VAc5dgNy0nXKouLfgyiy-utVdcFPZ0TDDfSEXBEMuVUxsmhAwWlHkeRsAZq4BF2jjoce4niBoxGFSr009jEzFKhdgRDDdz3Sl5OucOhBGyhWFYITU3L4Un)

![](https://lh5.googleusercontent.com/O-x6Ru5mwbovN2Ng0xXfeoUcTGeslY5BrecvoA6nCvtE2AUerBbn89mRVqS4g1twhHT4UdpVTbKMrzGbAFBlK_2_cl6zJ-f4nrpJdB16ztzhHmn0MKGvr0_zu8UXTk-21OvRFlVl)

![](https://lh3.googleusercontent.com/pGOqzFlQzCxnPceTOkY8HXQRIESVj2JX1h8saNq6-VSkqwfKa54mielGw3fo3M0TEQcRGSy4Z36f4zv2GJzJCsYfz6Q_Am4BGHj1lR5WlwusfhGBdYTppvv2kYdv2T5uOm9gXUdW)

![](https://lh3.googleusercontent.com/yGNtavYOTCVpL4sNk579TH9Y4ZVFaO43_395693J9lxDhFzMyCHrZinJ5AQ_0K4Q7VSelaelgjyc0OHd40IJi7f9eV6Dt5nvMEdXNNnfXbbApA_9g2D-kOmXSem7jYrX0-E7A92r)

![](https://lh6.googleusercontent.com/CfrQy210KN9Acvt-gVkDs0ejel9KAERIJY9DFMDO83bbS7724L9D_55RFN8RpS5RmmtJCqh2gmO78f8Tj3g4UEF_AtZrIM2lfd1eFsXrUCMeOTzVrEaXBnpbZiEvOp6EP-io0mor)



### Write first, sync later

- Runs on any platform. Old laptop, old browser, etc.
- Slash commands
  - `/image from <url> place <left side> size <30x30>`
  - `/table from <url> with columns <x, y, z>`
  - `/mute`
  - `/section for <collaborator>`
  - `/todo <id> completed`

### Plugins

Like Figma, let users extend NoDo with components they find useful.

- Whiteboard
- Calendar
- Named entity recognition
- Compile to HTML and publish as a webpage
- Images — OCR for handwritten scans, write over images

### Integrations

A continuously evolving web of the user’s information. Tweets, photos, screenshots, posts, Kindle highlights, etc.

Tables with two-way sync to external data sources — databases, Excel, Google Sheets.

### Spaces

Private spaces for collaborators to write their own notes and build their own agendas.

- A space, a section, something along those lines. A hierarchical web of documents.
- Expand or collapse a space within the main document. When collapsed, it shows the highlights.
- A space always has a single owner.
- Sections within a space can be public or private.
- Use the collaboration toolbar to add to a space. Similar to writing in the margins of a book.

### Challenges

Everybody is using their own set of tools. This makes live sync extremely difficult. We’ve decided to prioritize the note-taking experience. Take notes first, sync later.

Load spaces lazily. A NoDo document can be extremely large. Keep only three pages in memory at a time — the visible page, the one above and the one below. Unload the rest.

### Interface

![](https://lh5.googleusercontent.com/UlvfYFcMoqIIL9tYCYFoJw7J42jx2-5Kfg0tHybKe4liODLEX5b4aV5A6z2LOg4KzT84zYPwRt4d86iJ5s2cuJsca3V53ZBe4xc_3VjpLOz_0BNRsmrL9HB6OX4SsHkxc8Dc4X5F)

![](https://lh4.googleusercontent.com/PqQndCIs3nN_NZoNf-DGTjN-auWf0toJnzR_FvAJpf0Y6b__dvnjbokc1qQIOw4dudlEE6KNQn0RauDTqvJf56KKwIpgDwivTDFwgqMTVv3Ng0mwcWa35KpxGfPXS0boR-SeoJ8z)
