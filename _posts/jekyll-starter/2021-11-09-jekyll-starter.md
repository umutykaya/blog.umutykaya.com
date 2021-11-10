---
title: Jekyll Starter
layout: post
categories: jekyll update
date: '2021-11-09'
description: Jekyll starter static website.
comments: true
tags: AWS jekyll anplifu ruby blog
---

<!-- Image -->
[![Amsterdam canal view](/assets/img/jekyll_poster.jpeg "Jekyll main poster")](/assets/img/jekyll_poster.jpeg)

> Jekyll does what you tell it to do -- no more, no less. It doesn't try to outsmart users by making bold assumptions, nor does it burden them with needless complexity and configuration. Put simply, Jekyll gets out of your way and allows you to concentrate on what truly matters: your content.
> 
> According to Jekyll's [readme](https://github.com/jekyll/jekyll/blob/master/README.markdown) 


In today’s visual and digital world, there are various developer friendly generators. I picked [Jekyll](https://jekyllrb.com)  as a static site generator. Github has enormous impact on Jekyll. apart from that Jekyll was founded by Github. They use ruby based documentation pages to promote code readiness. Definetely check how [Github Pages](https://pages.github.com)  is an amazing tooling to build static content. 

### Key benefits
* minimum investment time
* open source. It means that you can reach out many samples.
* wide range of usefull plugins. 
* Built-in static site generator that makes it possible to build, test and deploy to any provider. [Jekyll CLI](https://jekyllrb.com/docs/usage/)
* Documentation first approach encourages developer to save time by mark it down. So, productivity increases 
* It does not use a database. It populates content from yaml, json, csv and tsv files. So its a light weight.
* Jekyll is the engine behind github pages.
* No upfront cost to host your website.
* ability to combine with frontend franeworks such as [Bootstrap](https://getbootstrap.com) and [Semantic UI](https://semantic-ui.com)
* It has an integration option to cloud CMS platforms. For instance, CloudCannon, Forestry, Netlify or Siteleaf one of those.

I'm going to tell more about usage and how to make your own Jekyll site. beforehand, made a checklist for you to start from scretch.

### Checklist
Please check that list before you go:
* Linux terminal. you can pick one on [gitpod](http://gitpod.io). 
* validate [Ruby gem](https://rubygems.org) installed. make sure that is in your path.
* Bundle package manager.  [bundler.io](https://bundler.io)


### Getting Started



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
