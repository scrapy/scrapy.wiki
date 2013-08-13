# Scrapy Release Procedure

This page outlines the procedure used to release a new (major/minor) version of Scrapy. Micro/patch versions are published automatically.

## Version and git branch

Here is an example, assuming we are releasing 0.20.0:

```bash
$ git checkout -b 0.20 master
# edit scrapy/VERSION and modify version to 0.20.0
# edit docs/news.rst and set release date for 0.20
$ git commit -a -m "bumped version to 0.20.0"
$ git tag -a -m "version 0.20.0" 0.20.0
$ git push origin 0.20 --tags

$ git checkout master
# edit scrapy/VERSION and modify version to 0.21.0
$ git commit -a -m "bumped version to 0.21.0"
$ git tag -a -m "version 0.18.0" 0.21.0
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

Assuming we are releasing `0.18.1`:

```bash
$ git checkout 0.18

# Edit `scrapy/__init__.py` and modify version to `0.18.1`
$ git add scrapy/__init__.py
$ git commit -a -m "bumped version to 0.18.1"

# Add version, release date and changes to `docs/news.rst`
$ git log '--format=- %s (:commit:`%h`)' 0.18.0...0.18.1 # update docs/news.rst
$ git add docs/news.rst
$ git commit -m 'Add 0.18.1 release notes'

# Tag 0.20.1 and push
$ git tag -a -m "version 0.18.1" 0.18.1
$ git push origin 0.20 --tags
# It triggers scrapy-0.20 builder and publish pypi sources and debian packages automatically

# Checkout master and cherry pick `docs/news.rst` changes.
$ git checkout master
$ git cherry-pick 0.18  # resolve any conflicts on docs/news.rst
$ git push origin master
```