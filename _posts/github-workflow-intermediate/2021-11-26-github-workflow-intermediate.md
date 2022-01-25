---
layout: post
comments: True
categories: jekyll update
title: Github Workflow Intermediate
date: "2021-11-26 17:15:00"
description: "Common Github workflow "
tags: git github bash version_control
---

The intent of this post to demonstrate common github workflow and how to use git. Github has a new CLI called `gh` in order to use Github from cli without logging in to website.

## Prerequisites
You will need below client libraries installed on to you development environment. All you need to do is hitting the link. Then, use commands in your own [Terminal](https://support.apple.com/guide/terminal/welcome/mac).
1. [Homebrew](https://brew.sh/)
2. [Github CLI](https://cli.github.com/)
3. [Git CLI](https://git-scm.com/download/mac)


To initialize a git repository in a `local` directory: 
```bash
git init
```
or 
```bash
gh create repo [REPO]
```
Output:
```bash

```
If you are facing difficulties with forced push to a branch.
- Error: Nothing to compare, branches are entirely different commit histories

```bash
git checkout [BRANCH]   
git branch master [BRANCH] -f   
git checkout master   
git push origin master -f
```

### References
- Stackoverflow [entry](https://stackoverflow.com/questions/23344320/there-isnt-anything-to-compare-nothing-to-compare-branches-are-entirely-diffe/58657132#58657132)

{% if page.comments %} 
<div id="disqus_thread"></div>
<script>
    /**
    *  RECOMMENDED CONFIGURATION VARIABLES: EDIT AND UNCOMMENT THE SECTION BELOW TO INSERT DYNAMIC VALUES FROM YOUR PLATFORM OR CMS.
    *  LEARN WHY DEFINING THESE VARIABLES IS IMPORTANT: https://disqus.com/admin/universalcode/#configuration-variables    */
    /*
    var disqus_config = function () {
    this.page.url = PAGE_URL;  // Replace PAGE_URL with your page's canonical URL variable
    this.page.identifier = PAGE_IDENTIFIER; // Replace PAGE_IDENTIFIER with your page's unique identifier variable
    };
    */
    (function() { // DON'T EDIT BELOW THIS LINE
    var d = document, s = d.createElement('script');
    s.src = 'https://blog-umutykaya-com.disqus.com/embed.js';
    s.setAttribute('data-timestamp', +new Date());
    (d.head || d.body).appendChild(s);
    })();
</script>
<noscript>Please enable JavaScript to view the <a href="https://disqus.com/?ref_noscript">comments powered by Disqus.</a></noscript>
{% endif %}