Welcome to the 2016.code4lib.org wiki!

## Quick-start guide 
### Here's how to get started and contribute:
#### Install Jekyll
* [Official Jekyll installation instructions](http://jekyllrb.com/docs/installation/)
* If you have [RubyGems](https://rubygems.org/pages/download), just enter 'gem install jekyll' in your terminal
* Be sure to check that you have the dependencies installed first!

***
#### Once you've got Jekyll installed:
1. cd to repo root and ```git pull```
2. ```bundle install```
3. ```bundle exec jekyll serve```
4. check localhost:4000
5. make sure that your ```_data/path.yml``` file's content is simply ```'/'```
5. git checkout -b issue-3
6. make changes
7. check [http://localhost:4000](http://localhost:4000) to see your changes
8. ```git add {changed-files}```
9. ```git commit -m "fixes issue #3"```
10. add your branch to the remote ```git push --set-upstream origin issue#24```
11. ```git checkout master```
12. go to https://github.com/code4lib/2016.code4lib.org
13. make a pull request base:master and compare:issue-3
14. wait for someone to test your changes and merge
15. do the dance of joy

### To update the public site with any new changes:
1. make a pull request base:gh-pages and compare:master 
2. Master should be up to date; you can merge your own pull request here.

### Making changes to site CSS
Most of the base colors and fonts are set in Bootstrap 3.3.4's ```variables.less``` file located in ```prototype/bootstrap/less/```.  More info on compiling Bootstrap CSS with Grunt can be found on their [Getting Started page](http://getbootstrap.com/getting-started/#grunt).  Other styles can be found in the ```css/main.css``` directory.

### Resources
[Technical Documentation](https://github.com/code4lib/2016.code4lib.org/wiki/Technical-Documentation) from the Website Working Group.
