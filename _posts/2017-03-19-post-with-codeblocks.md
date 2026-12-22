---
layout: post
title: Post with code blocks
date: 2017-03-19 12:05:50 +0100
author: author
author_bio: false
categories:
  - codeblocks
  - linenos
  - syntax highlighting
---

This is how to add codeblocks to your posts


### Codeblocks

Input:

{% highlight text %}
``` ruby
def show
  @widget = Widget(params[:id])
  respond_to do |format|
    format.html # show.html.erb
    format.json { render json: @widget }
  end
end
```
{% endhighlight %}

Output:

``` ruby
def show
  @widget = Widget(params[:id])
  respond_to do |format|
    format.html # show.html.erb
    format.json { render json: @widget }
  end
end
```


### Codeblocks with line numbers

Input:

{% highlight text %}
``` text
{% highlight ruby linenos %}
def show
  @widget = Widget(params[:id])
  respond_to do |format|
    format.html # show.html.erb
    format.json { render json: @widget }
  end
{% endhighlight %}
```
{% endhighlight %}

Output:

{% highlight ruby linenos %}
def show
  @widget = Widget(params[:id])
  respond_to do |format|
    format.html # show.html.erb
    format.json { render json: @widget }
  end
end
{% endhighlight %}


### Command line prompt

Input:

{% highlight text %}
```text
$ gem install jekyll
{% endhighlight %}
```

Output:

```shell
$ gem install jekyll
```

### Code in a paragraph

Input:

```
{% raw %}This is what `<html>` code looks like in a paragraph of text.{% endraw %}
```

Output:

This is what `<html>` code looks like in a paragraph of text.
