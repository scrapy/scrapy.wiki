# Scrapy Release Procedure

This page outlines the procedure used to release a new (major/minor) version of Scrapy. Micro/patch versions are published automatically.

You will need [bumpversion](https://pypi.python.org/pypi/bumpversion) installed.

## Version and git branch

Here is an example, assuming we are releasing 1.1.0rc1:

```bash
# Be sure your local master branch is uptodate with remote master branch.
$ git pull origin --rebase

# Update release notes by editing docs/news.rst 
$ git add docs/news.rst
$ git commit -m 'Add 1.1.0 release notes'

# Increase version and create featured branch
# master: 1.1.0dev1 to 1.1.0rc1
$ bumpversion prerel
$ git branch 1.1
# master: 1.1.0rc1 to 1.2.0dev1
$ bumpversion minor --no-tag

# Review everything and push when sure.
$ git push origin master 1.1 --tags
```

To make an official release from a release candidate:
```bash
# Checkout the featured branch.
$ git checkout 1.1

# Set release date in docs/news.rst.
$ git add docs/news.rst
$ git commit -m 'Update 1.1.0 release date'

# Increase version.
# 1.1: 1.1.0rc1 to 1.1.0
$ bumpversion prerel

# Review everything and push when sure.
$ git push origin master 1.1 --tags

# Checkout master and cherry pick `docs/news.rst` changes.
$ git checkout master
$ git cherry-pick 1.1  # resolve any conflicts on docs/news.rst
$ git push origin master
```

## Buildbot

 * Update buildbot configuration to point to the new stable release

## Read the Docs

 * Enable the new version to be built in readthedocs
 * Set the new version as default

## scrapy.org website

 * Update [scrapy versions](https://github.com/scrapy/scrapy.github.io/blob/master/_data/scrapy.yml)
 * Update [timeline](https://github.com/scrapy/scrapy.github.io/blob/master/timeline.html) page

## Send announcement

 * announce in:
   * [Tweet](https://twitter.com/ScrapyProject)
   * [scrapy-users group](https://groups.google.com/group/scrapy-users)
 * change `#scrapy` IRC channel topic:
   * `/msg ChanServ topic #scrapy Welcome to Scrapy - Say "Hi!" and ask. Latest stable release is Scrapy 0.24.4 - Easy tasks http://git.io/VpGt-w`

## Micro/bugfix releases

Assuming we are releasing `1.0.2`:

```bash
$ git checkout 1.0
# 1.0: 1.0.1 to 1.0.2 (Use --serialize to avoid the 1.0.2dev1 version)
$ bumpversion patch --serialize "{major}.{minor}.{patch}"

# Add version, release date and changes to `docs/news.rst`
$ git log '--format=- %s (:commit:`%h`)' 1.0.1...1.0 # update docs/news.rst
$ git add docs/news.rst
$ git commit -m 'Add 1.0.2 release notes'
$ git push origin 1.0 --tags

# Checkout master and cherry pick `docs/news.rst` changes.
$ git checkout master
$ git cherry-pick 1.0  # resolve any conflicts on docs/news.rst
$ git push origin master
```

## Conda packages

The recipe is located here: https://github.com/conda-forge/scrapy-feedstock/tree/master/recipe
The procedure is through PRs from a fork against the master branch.

The PR will trigger builds in Travis CI, Circle CI and Appveyor. This may take a while depending on the conda-forge build queue. Once builds are OK, the PR is ready to merge and packages will be uploaded to the `conda-forge` channel automatically.

Checklist for new releases:

1. Update the ``version`` string.
2. Update the ``sha256sum`` from the PyPI's [source release
   tarball](https://pypi.org/project/Scrapy/#files).
3. Reset the ``build/number`` to ``0``. This number is only increased when we
  re-build a package with no version change.
4. Update requirements if needed. This can be done by checking the requirements declared in ``setup.py``.
5. Do a test build locally to ensure everything is OK.
6. Create a branch in your own fork and submit the PR.