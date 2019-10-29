# Scrapy Release Procedure

This page outlines the procedure used to release a new version of Scrapy.

You will need [bumpversion](https://pypi.python.org/pypi/bumpversion) installed.

## Release notes

First the release notes page of the documentation must be udpated to include an
entry for the new version. Do this in the target branch, which will be `master`
if you are releasing a major or minor version, or a version-specific branch in
case of a patch version.

A pull request for this can be created at any point, to allow for discussions,
and updated as new changes are accepted into the target branch. Once the code
is frozen and the release date set, the pull request can be updated accordingly
and merged into the target branch.

## Version and git branch

**Note:** The code below assumes that the Scrapy repository is configured as
the `upstream` remote in your local clone, which you can do with:
`git remote add upstream git@github.com:scrapy/scrapy.git`

If you are releasing major version `1.0.0`:

```bash
git checkout master
git pull --ff-only upstream master
git log -1  # Check that the last commit is the release notes update
bumpversion major
git checkout -b 1.0
git push upstream master 1.0 1.0.0
```

If you are releasing minor version `1.2.0`:

```bash
git checkout master
git pull --ff-only upstream master
git log -1  # Check that the last commit is the release notes update
bumpversion minor
git checkout -b 1.2
git push upstream master 1.2 1.2.0
```

If you are releasing patch version `1.2.3`:

```bash
git checkout 1.2
git pull --ff-only upstream 1.2
git log -1  # Check that the last commit is the release notes update
bumpversion patch
git push upstream 1.2 1.2.3
```

## Python Package Index

New Scrapy versions are automatically deployed on the
[Python PackageIndex](https://pypi.org/project/Scrapy/) through
[Travis CI](https://travis-ci.org/scrapy/scrapy/builds), at the
end of the Python 2.7 job of the tag build.

However, high-level requirements like supported Python versions or
operating system families should be updated in the
[Python Package Index](https://pypi.org/project/Scrapy/) if they
change in the Scrapy version being released.

## Read the Docs

For new major and minor versions:

*   Enable the new version:

    1.  Go to https://readthedocs.org/projects/scrapy/versions/

    2.  Find the entry of the new *branch* (not *tag*) under **Inactive Versions**, at the bottom of the page, and select **Edit**.

    3.  Mark the *Active* checkbox, and select **Save**.

*   Set the new version as default:

    1.  Go to https://readthedocs.org/dashboard/scrapy/advanced/

    3.  Change the **Default branch** to the new *branch* (not *tag*), and select **Save** at the bottom of the page.

## Github release

Create a Github release entry, with a description including the highlights from
the release notes and a link to the release notes of the new version in Read
the Docs.

This step can be skipped in the case of new tags created just to trigger
re-packagings in the Python Package Index.

## scrapy.org website

Update [scrapy versions](https://github.com/scrapy/scrapy.github.io/blob/master/_data/scrapy.yml)

## Send announcements

In the case or major and minor versions, or patch versions that users
should install with urgency (e.g. patch versions fixing security issues):

*   Leave a message in the `#scrapy` IRC channel with a link to the release
    notes

*   [Submit a link entry to the Scrapy subreddit](https://www.reddit.com/r/scrapy/submit)
    that links to the release notes.

*   Tweet from [@ScrapyProject](https://twitter.com/ScrapyProject) with a link
    to the release notes. (only for major and minor versions)

## Update Conda packages

Create a pull request in https://github.com/conda-forge/scrapy-feedstock
against `master` which updates
[recipe/meta.yaml](https://github.com/conda-forge/scrapy-feedstock/blob/master/recipe/meta.yaml)
as follows:

1.  Update the `version` string.

2.  Update the `sha256sum` from the PyPI's [source release
    tarball](https://pypi.org/project/Scrapy/#files).

3.  Reset the `build/number` to `0`. This number is only increased when we
    re-build a package with no version change.

4.  Update the requirements if needed. This can be done by checking the
    requirements declared in `setup.py`.

The pull request will trigger builds in Travis CI, Circle CI and Appveyor. This
may take a while depending on the conda-forge build queue. Once builds are OK,
the pull request is ready to merge and packages will be uploaded to the
`conda-forge` channel automatically.

## Cherry-pick into master

If you’ve released a patch version, you should cherry-pick the required commits into master (exclude version-bumping changes).
