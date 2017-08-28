Below, you will find a list of know issues which I cannot personally resolve (or ones I can, but am too lazy to resolve).

### Locally Running on Windows
There is currently an issue when running `$ bundle exec jekyll serve --watch --baseurl ""` on Windows. The Nokogiri gem will never be found by the bundler. So, when working locally on a Windows machine, open up the `Gemfile`and comment out the following:
```
gem 'nokogiri'
gem 'github-pages'
gem 'html-proofer'
```