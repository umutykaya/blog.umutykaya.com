---
layout: post
comments: True
categories: jekyll update
title: Github Workflow Beginner
date: "2022-01-25 17:11:00"
description: "Common Github workflow "
tags: git github bash version_control
---

The intent of this post to demonstrate common github workflow and how to use git. Github has a new CLI called `gh` in order to use Github from cli without logging in to website.

## Prerequisites
You will need below client libraries installed on to you development environment. All you need to do is hitting the link. Then, use commands in your own [Terminal](https://support.apple.com/guide/terminal/welcome/mac).

1. [Git CLI](https://git-scm.com/download/mac)


To initialize a git repository in a `local` directory: 
```bash
git init
```

```bash
git add .
```

```bash
git commit -m 'Input commit message'
```

```bash
git push origin [BRANCH_NAME]
```

`BRANCH_NAME` indicates to a `master` or  newly name as `main`.
If you need to know why new name is main. Check out [here](https://github.blog/changelog/2020-10-01-the-default-branch-for-newly-created-repositories-is-now-main/#:~:text=The%20default%20branch%20name%20for,%2Fsettings%2Frepository%2Ddefaults%20paged)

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