Follow the below to properly create a post/article/page.

### File Preparation
Every post should be a Markdown file. It should be named `YYYY-MM-DD-TITLE-OF-POST.md` in order to have Jekyll see it. Before writing any content, the file should have the following fixture:
```
---
layout: post
title: TITLE OF POST
category: CATEGORY OF POST (either "post" or "project")
excerpt: THE FIRST TWO LINES FROM THE POST BODY
---

This is content. This will render a paragraph.

This is another paragraph separated by whitespace.

![An Image](Image URL) 
<figcaption>Fig##. This is the figcaption for the above image.</figcaption>

This is a final paragraph. 

> This is a blockquote.
```