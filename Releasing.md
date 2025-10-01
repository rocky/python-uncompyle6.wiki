<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Look at the PyPI page for errors in documentation](#look-at-the-pypi-page-for-errors-in-documentation)
- [Get latest sources:](#get-latest-sources)
- [Change version in uncompyle6/version.py:](#change-version-in-uncompyle6versionpy)
- [Update ChangeLog:](#update-changelog)
- [Update NEWS.md from ChangeLog.](#update-newsmd-from-changelog)
- [Make sure pyenv is running and check newer versions](#make-sure-pyenv-is-running-and-check-newer-versions)
- [Python 3.6 to 3.10](#python-36-to-310)
- [Python 3.3 to 3.5](#python-33-to-35)
- [Python 3.0 to 3.2](#python-30-to-32)
- [Python 2.4 to 2.7](#python-24-to-27)
- [Make packages and check](#make-packages-and-check)
- [Check package on github](#check-package-on-github)
- [Release on Github](#release-on-github)
- [Pull tags:](#pull-tags)
- [Upload to PyPI](#upload-to-pypi)
- [Move dist files to uploaded](#move-dist-files-to-uploaded)
- [Bump version to dev](#bump-version-to-dev)

<!-- markdown-toc end -->
# Look at the PyPI page for errors in documentation

Look at https://pypi.org/project/uncompyle6/ and check over documentation.

# Get latest sources:

    git pull

# Change version in uncompyle6/version.py:

    $ emacs uncompyle6/version.py
    $ source uncompyle6/version.py
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .

# Update ChangeLog:

	$ make ChangeLog
	$ codespell ChangeLog

#  Update NEWS.md from ChangeLog.

    $ emacs NEWS.md
    $ make check
    $ git commit --amend .
    $ git push origin HEAD   # get CI testing going early

# Make sure pyenv is running and check newer versions

    $ admin-tools/check-newest-versions.sh

# Python 3.6 to 3.10

    $ ./admin-tools/merge-for-3.6.sh
	$ git commit .
    $ make check
    $ ./admin-tools/check-3.6-3.10-versions.sh
    $ git push origin HEAD

# Python 3.3 to 3.5

    $ ./admin-tools/merge-for-3.3.sh
	$ git commit .
    $ make check
    $ ./admin-tools/check-3.3-3.5-versions.sh
    $ git push origin HEAD

# Python 3.0 to 3.2

    $ ./admin-tools/merge-for-3.0.sh
	$ git commit .
    $ make check
    $ ./admin-tools/check-3.3-3.5-versions.sh

# Python 2.4 to 2.7

    $ ./admin-tools/merge-for-2.4.sh
    $ make check
    $ . ./admin-tools/check-2.4-2.7-versions.sh
    $ git push

# Make packages and check

    $ ./admin-tools/make-dist-2.4-2.7.sh
    $ pyenv local 3.9
    $ twine check dist/uncompyle6-$__version__*
    $ git tag release-python-2.4-$__version__
    $ ./admin-tools/make-dist-3.0-3.2.sh
    $ git tag release-python-3.0-$__version__
    $ ./admin-tools/make-dist-3.3-3.5.sh
    $ git tag release-python-3.3-$__version__
    $ ./admin-tools/make-3.6-3.10.sh
    $ git tag release-python-3.6-$__version__
    $ ./admin-tools/make-dist-newest.sh
    $ twine check dist/uncompyle6-$__version__*

# Check package on github

    $ pushd /tmp/gittest
    $ pip install -e git+https://github.com/rocky/python-uncompyle6.git#egg=uncompyle6
    $ uncompyle6 --version
    $ uncompyle6 src/uncompyle6/__pkginfo.py
    $ pip uninstall uncompyle6
    $ popd

# Release on Github

Goto https://github.com/rocky/python-uncompyle6/releases/new

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

    $ pushd /tmp/gittest
    $ pip install -e git+https://github.com/rocky/python-uncompyle6.git@$__version__#egg=uncompyle6
    $ uncompyle6 --version
    $ uncompyle6 src/uncompyle6/__pycache__/__pkginfo__.cpython-38.pyc
    $ pip uninstall uncompyle6
    $ popd

# Pull tags:

    $ git pull --tags

# Upload to PyPI

    $ twine upload dist/uncompyle6-${__version__}*

Check on https://pypi.org/project/uncompyle6/

# Move dist files to uploaded

    $ mv -v dist/uncompyle6-${__version__}* dist/uploaded

# Bump version to dev

In `uncompyle6/version.py` bump number and add `.dev0`.
