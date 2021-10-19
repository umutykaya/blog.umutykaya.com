---
title: Living in Amsterdam
layout: post
comments: true
categories: jekyll update
date: '2021-10-19'
description: Ready to go template
tags: jekyll tags pagination
---
{% assign tags = site.tags | sort %}
{% for tag in tags %}
 <span class="site-tag">
    <a href="/tag/{{ tag | first | slugify }}/"
        style="font-size: {{ tag | last | size  |  times: 4 | plus: 80  }}%">
            #{{ tag[0] | replace:'-', ' ' }} ({{ tag | last | size }})
    </a>
</span>
{% endfor %}


[![Amsterdam canal view](/assets/img/amsterdam_main.jpg "Amsterdam canal view")](/assets/img/amsterdam_main.jpg)

Likewise each person, I had a dream place to work and live. In aspect, Amsterdam was one of the top 3 place to live before died. Moreover, I've visited the city 3 years ago as an ordinary tourist. Who could claim that will move to Netherlands on those days. I've got a job offer and started to work as a software engineer one of the top notch consulting companies in europe. I would like to appreciate them for the smooth relocation period.

In this post, I would like to give some recommendations to expats that has a job offer and relocating to Netherlands. 

I've divided topics into 3 pillars:   
* How I found my current job ?
* Daily life challenges in Netherlands.
* Paperworks for Turkish citizens. Applying as HSM and %30 tax rulling. 

Hi there

References:
*  *Amsterdam canal view in Unsplash*  [https://unsplash.com/photos/QRtym77B6xk]( https://unsplash.com/photos/QRtym77B6xk)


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
