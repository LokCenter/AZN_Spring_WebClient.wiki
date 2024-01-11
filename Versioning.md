# Contents
1. [Versioning releases of AZN](#versioning-releases-of-azn)
    1. [Why versioning is needed](#why-versioning-is-needed)
    2. [Naming a release](#naming-a-release)
    3. [About git tags](#about-git-tags)
    3. [Creating a release](#creating-a-release)

# Versioning releases of AZN
## Why versioning is needed
Versioning is needed to keep track of and assign unique names to releases of a software. Not following a versioning scheme can cause confusion over the extent of changes in a release and disregarding versioning altogether makes it hard to tell when a build is deployed and moved to production.

**Since AZN consists of two separate apps (the resource server and the web client), their versioning is independent of each other and they don't necessarily match up in their versioning numbers.**

## Naming a release
Both AZN_Spring_ResourceServer and AZN_Spring_WebClient use the same semantic versioning scheme of three integer parts:

*_vX.Y.Z_*

where
* X represents a major revision introducing a lot of code changes or feature editions that are likely to break.
* Y represents a medium revision introducing fewer code changes or minor features that may still break. 
* Z represents a patch just improving or fixing existing code.

If a part is incremented, all subsequent parts are set to 0, so a major change might look like this:

> __v1.3.2 -> v2.0.0__

a medium change like this:

> __v1.3.2 -> v1.4.0__

and a patch like this:

> __v1.3.2 -> v1.3.3__

Release tags start at version **v1.0.0**, which is the first release that was deployed to production. Earlier releases were not tagged but would have been some version of *_v0.Y.Z_*.

## About git tags
In order to create a release, a unique git tag has to be assigned to a commit in the main branch's history.

**A tag in git is never allowed to be duplicate, and proper usage of git forbids replacing an existing tag in order to reassign it.**

Git tags are added in the local repository and point to a specific commit regardless of the branch that is currently checked out in the working tree. They can be pushed independently of code changes using the command

`git push --tags`

[Visit this for more information on tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging)

## Creating a release
If the above has been followed a new release can be added in GitHub under **Releases** in the repo's **Code** tab. When creating the release, all that has to be done is selecting the tag from which to create the release, and adding info about the release in the **Notes**. Tarball and zip files containing the source code will be generated automatically.

The current practice is to mention since when the release has been running in production, as well as what package version and docker version are used in the **Notes**. Delete past releases if it's unnecessary to keep them.

![release-example](https://github.com/LokCenter/AZN_Spring_WebClient/assets/122256592/b532675a-a203-405e-97c1-453484f4b1da)
