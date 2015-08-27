## About Jekyll

[Jekyll](http://jekyllrb.com) is a Rails gem that generates static websites from markdown, HTML, and other formats. See the [official Jekyll documentation](http://jekyllrb.com/docs/home/) for details. 

We also recommend checking out the [Jekyll cheat sheet's Tags and Filters page](http://jekyll.pygmeeweb.com/tests/).

***

## Using Jekyll

After following the instructions on the [Home Page](https://github.com/code4lib/2016.code4lib.org/wiki) of the wiki, there are a few things you'll need to know to make updates:

### Relative vs. absolute paths

When you clone the master branch for local development:

* When editing on your local machine, you'll have to change the entry in "_data/path.yml" from '/2016.code4lib.org/' to '/'. Make sure your _data/path.yml file is in the .gitignore file and the only content in the path.yml file is: '/'. 
* When using absolute paths in your html, use "{{ site.data.path }}absolute/path/to/whatever"

### Updating less variables for Bootstrap

### Recompiling

### Data for Speakers page
-Data is in the [_data/speakers.yml](https://github.com/code4lib/2016.code4lib.org/blob/master/_data/speakers.yml) file

### Data for Schedule page 
-Data is [here](url)

## Additional Resources
* [Official Jekyll Documentation](http://jekyllrb.com/docs/home/)
* [Jekyll cheat sheet's Tags and Filters page](http://jekyll.pygmeeweb.com/tests/)
* [Liquid Documentation](https://github.com/Shopify/liquid/wiki)