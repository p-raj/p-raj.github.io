# Publishing on p-raj.github.io

Duplicate [ARTICLE-TEMPLATE.md](ARTICLE-TEMPLATE.md) in your notes folder. Keep the original for next time. This folder is for writing. Saving a file here does not publish it.

## Publish an essay

1. Name the copy after the idea, e.g. `the-cost-of-being-right.md`. Use lowercase words and hyphens. Keep the filename stable after publication so existing links continue to work.
2. Edit the settings between the two `---` lines. Keep the first line at the very top. Write in the blank space below the settings. The comments are optional reminders and won’t appear on the page. The theme prints the title and emphasizes the first paragraph. Skip the extra H1.
3. Open [New file in essays](https://github.com/p-raj/p-raj.github.io/new/master/essays). Check the path is `essays/`. Enter the filename and paste the entire Markdown file, including the settings. Alternatively, [upload the finished file](https://github.com/p-raj/p-raj.github.io/upload/master/essays).
4. Review the text, choose **Commit changes** and commit to **master** when ready to publish publicly. If you use a branch, merge it into master to publish. [GitHub’s file creation guide](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files) covers both options.
5. Once [GitHub Pages finishes building](https://github.com/p-raj/p-raj.github.io/deployments), look for your title on the [homepage](https://p-raj.github.io/) and the [essay index](https://p-raj.github.io/essays/). The example above becomes `https://p-raj.github.io/essays/the-cost-of-being-right.html`.

## What to change

- **title** is the headline. Keep the quotes, particularly if it contains a colon.
- **topic** groups the piece on the homepage. Use an existing topic below or write a new one. Match spelling and capitalization to reuse a group.
- **position** controls previous and next across the entire series. Use the largest position in that series plus one, without quotes. At the time of writing, Essays ends at 34, so use 35 next, then 36, etc. To check later, the article with the highest number on the [essay index](https://p-raj.github.io/essays/) shows the end of the current sequence. If you have reordered or removed posts, check the source files for the highest position.
- Keep **layout** and **series** as supplied for regular essays. The theme generates both indexes, article numbers and navigation. No HTML or index edits are needed.

### Existing essay topics

- Learning by building
- What we can see
- Time and attention
- What a company knows
- Building software
- Changing my mind

## Optional settings

For a one-liner, add this above the closing `---` and write just the line below it.

```yaml
thought: true
```

To choose the margin links, add up to three published paths. Omit this field for automatic suggestions. The theme skips the current article and the previous and next articles. A new topic with only one entry may have no automatic suggestions.

```yaml
alongside:
  - /essays/version-control.html
  - /capture-me.html
  - /essays/measure.html
```

## December 2026 questions

Use [New file in questions-2026](https://github.com/p-raj/p-raj.github.io/new/master/questions-2026) and a filename like `what-changed-your-mind-2026.md`. Replace the settings with this example for the next entry. Set day to the actual day of the month. Position counts entries in the series.

```yaml
---
layout: reading
title: "What changed your mind?"
series: Questions 2026
topic: December 2026
position: 12
day: 24
---
```

The current theme treats `day` as a day in December 2026. Leave it out of ordinary essays. A different annual series needs a theme update first.

## If the article is missing

Check the file is on master, ends in `.md`, and starts with the opening `---`. Check the exact series name. The theme recognizes `Essays`, `Earlier notes` and `Questions 2026`. A new topic works automatically, but an unrecognized series will be missing from the homepage.
