# Scrapy Release Procedure

This page outlines the procedure used to release a new (major/minor) version of Scrapy. Micro/patch versions are published automatically.

## Version and git branch

Here is an example, assuming we are releasing 0.14:

<pre>
# edit scrapy/__init__.py and modify version to 0.14.0
# grep for `Scrapy/0.13` (user agent) and change to `Scrapy/0.14`
$ git commit -a -m "bumped version to 0.14.0"
$ git tag -a -m "version 0.14.0"
$ git checkout -b 0.14
$ git push origin 0.14

$ git checkout master
# edit scrapy/__init__.py and modify version to 0.15.0
# grep for `Scrapy/0.14` (user agent) and change to `Scrapy/0.15`
$ git commit -a -m "bumped version to 0.15.0"
$ git tag -a -m "version 0.15.0"
$ git push
</pre>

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

Assuming we are releasing `0.14.1`:

<pre>
$ git checkout 0.14
# edit `scrapy/__init__.py` and modify version to `0.14.1`
$ git commit -a -m "bumped version to 0.14.1"
$ git tag -a -m "version 0.14.1" 0.14.1
$ git log '--format=* %s ([%h](https://github.com/scrapy/scrapy/commit/%h))' 0.14.0.. # upload output to new wiki: Scrapy 0.14.1 release notes
$ git push --tags
# run scrapy-0.14 buildbot
# run python setup.py bdist_wininst in a windows box
</pre>