# Scrapy Release Procedure

This page outlines the procedure used to release a new (major/minor) version of Scrapy. Micro/patch versions are published automatically.

## Version and git branch

Here is an example, assuming we are releasing 0.16:

```bash
$ git checkout -b 0.16 master
# edit scrapy/__init__.py and modify version to 0.16.0
# grep for `Scrapy/0.15` (user agent) and change to `Scrapy/0.16`
$ git commit -a -m "bumped version to 0.16.0"
$ git tag -a -m "version 0.16.0" 0.16.0
$ git push origin 0.16 --tags

$ git checkout master
# edit scrapy/__init__.py and modify version to 0.17.0
# grep for `Scrapy/0.15` (user agent) and change to `Scrapy/0.17`
$ git commit -a -m "bumped version to 0.17.0"
$ git tag -a -m "version 0.17.0" 0.17.0
$ git push origin master --tags
```

## Buildbot

 * Update buildbot configuration to point to the new stable release
 * Update buildbot to publish the new version to PyPI, and disable the old one

## Read the Docs

 * Enable the new version to be built in readthedocs
 * Set the new version as default

## Snippets

 * Add versions to snippets.scrapy.org (`cab/models.py`)

## Home page

 * Update [download](http://scrapy.org/download/) and [documentation](http://scrapy.org/doc/) pages

## Send announcement

 * announce in:
   * [Scrapy blog](http://blog.scrapy.org) (Posterous autoposts to Twitter)
   * [scrapy-users group](http://groups.google.com/group/scrapy-users)
 * change `#scrapy` IRC channel topic:
   * `/msg ChanServ topic #scrapy Scrapy 0.XX released! http://scrapy.org/download/`

## Micro/bugfix releases

Assuming we are releasing `0.14.5`:

```bash
$ git checkout 0.14
# edit `scrapy/__init__.py` and modify version to `0.14.5`
$ git commit -a -m "bumped version to 0.14.5"
$ git tag -a -m "version 0.14.5" 0.14.5
$ git push origin 0.14 --tags
# scrapy-0.14 buildbot is triggered automatically
# run python setup.py bdist_wininst in a windows box

# checkout master and add the commit list to docs/news.rst
$ git checkout master
$ git log '--format=- %s (:commit:`%h`)' 0.14.4..0.14.5 # update docs/news.rst
$ git add docs/news.rst
$ git commit -m 'update news file with 0.14.5 release notes'
$ git push origin master
```