# Scrapy Release Procedure

This page outlines the procedure used to release a new (major/minor) version of Scrapy. Micro/patch versions are published automatically.

## Version and git branch

Here is an example, assuming we are releasing 0.18:

```bash
$ git checkout -b 0.18 master
# edit scrapy/__init__.py and modify version to 0.18.0
# edit docs/news.rst and set release date for 0.18
$ git commit -a -m "bumped version to 0.18.0"
$ git tag -a -m "version 0.18.0" 0.18.0
$ git push origin 0.18 --tags

$ git checkout master
# edit scrapy/__init__.py and modify version to 0.19.0
$ git commit -a -m "bumped version to 0.18.0"
$ git tag -a -m "version 0.18.0" 0.18.0
$ git push origin master --tags
```

## Buildbot

 * Update buildbot configuration to point to the new stable release
 * Update buildbot to publish the new version to PyPI, and disable the old one

## Read the Docs

 * Enable the new version to be built in readthedocs
 * Set the new version as default

## Home page

 * Update [download](http://scrapy.org/download/) page
 * Update [documentation](http://scrapy.org/doc/) page 
 * Update [timeline](http://scrapy.org/timeline/) page

## Send announcement

 * announce in:
   * [Scrapy blog](http://blog.scrapy.org) (Posterous autoposts to Twitter)
   * [scrapy-users group](http://groups.google.com/group/scrapy-users)
 * change `#scrapy` IRC channel topic:
   * `/msg ChanServ topic #scrapy Scrapy 0.XX released! http://scrapy.org/download/`

## Micro/bugfix releases

Assuming we are releasing `0.16.1`:

```bash
$ git checkout 0.16
# edit `scrapy/__init__.py` and modify version to `0.16.1`
$ git commit -a -m "bumped version to 0.16.1"
$ git tag -a -m "version 0.16.1" 0.16.1
$ git push origin 0.16 --tags
# scrapy-0.16 buildbot is triggered automatically

# checkout master and add the commit list to docs/news.rst
$ git checkout master
$ git log '--format=- %s (:commit:`%h`)' 0.16.0..0.16.1 # update docs/news.rst
$ git add docs/news.rst
$ git commit -m 'update news file with 0.16.1 release notes'
$ git push origin master
```