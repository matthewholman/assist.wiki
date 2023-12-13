In the main assist directory
1. Update the version in version.txt
2. Run to update version in code
python update_version.py
3. Run to establish distribution version
python setup.py sdist
4. Run to upload new code to pypi
twine upload dist/*
5. Run to update tags. 
git tag -a -m "Version $(cat version.txt)" v$(cat version.txt) 
6. Run to update tags on github so that conda bot can do its thing.
git push --tags