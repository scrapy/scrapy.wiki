# Scrapy Release Procedure

This page outlines the procedure used to release a new (major/minor) version of Scrapy. Micro/patch versions are published automatically.

You will need [bumpversion](https://pypi.python.org/pypi/bumpversion) installed.

## Version and git branch

Here is an example, assuming we are releasing 0.26.0:

```bash
# Be sure your local master branch is uptodate with remote master branch.
$ git pull origin --rebase

# Update release notes by editing docs/news.rst (Don't forget to set release date)
$ git add docs/news.rst
$ git commit -m 'Add 0.26.0 release notes'

# Increase version and create featured branch
$ bumpversion minor
$ git branch 0.26
$ bumpversion minor --no-tag

# Review everything and push when sure.
$ git push origin master 0.26 --tags
```
**IMPORTANT** Do not tag development versions (like 0.25.0), they will be uploaded to pypi by travis-ci.

## Buildbot

 * Update buildbot configuration to point to the new stable release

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
   * `/msg ChanServ topic #scrapy Welcome to Scrapy - Say "Hi!" and ask. Latest stable release is Scrapy 0.22.2 - Easy tasks http://git.io/VpGt-w`

## Micro/bugfix releases

Assuming we are releasing `0.24.1`:

```bash
$ git checkout 0.24
$ bumpversion patch

# Add version, release date and changes to `docs/news.rst`
$ git log '--format=- %s (:commit:`%h`)' 0.22.1...0.22 # update docs/news.rst
$ git add docs/news.rst
$ git commit -m 'Add 0.24.1 release notes'
$ git push origin 0.24 --tags

# Checkout master and cherry pick `docs/news.rst` changes.
$ git checkout master
$ git cherry-pick 0.24  # resolve any conflicts on docs/news.rst
$ git push origin master
```
