Welcome to the code-is-science wiki!



# How the site is built

## prerequisites

- [hugo](https://gohugo.io/) to generate the site
- [less](http://lesscss.org/) - only needed if you wish to build the less into css.

## Building the site

[codeisscience.com](http://codeisscience.com) is a static-generated site built on [hugo](https://gohugo.io/). To build the site locally, clone [the repo](git@github.com:yochannah/code-is-science.git), and on the command line run `hugo` from the root of the repository. 

## Building CSS

Assuming you have a less compiler installed, in the command line, run `lessc style.less style.css` from the `themes/codeisscience/static/css` directory. 