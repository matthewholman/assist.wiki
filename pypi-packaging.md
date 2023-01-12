In the main assist directory
1. Update the version in version.txt
2. Run 
python update_version.py
3. Run
python setup.py sdist
4. Run
twine upload dist/*