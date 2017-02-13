* update doc
    * create a new blog post
    * remember to create an entry in doc/source/news.rst
    * make doc
    * upload doc ( `rsync -av build/html/ lostpackets.de:lostpackets.de/khal/` )
* update CHANGELOG.rst
* tag release
    * GPG_TTY=`tty` git tag -s -a vx.y.z -m 'release x.y.z'
* build wheel and tgz
    * make sure git repo is clean
    * pip install --upgrade wheel setuptools pip
    * python setup.py bdist_wheel sdist
    * python setup.py sdist
* upload packages
    * scp dist/khal-x.y.z* lostpackets.de:lostpackets.de/khal/downloads/
    * twine upload dist/*
* push tags
    * git push --tags
* copy release notes to github ( https://github.com/pimutils/khal/releases )