(
**Step 1 & 3 for a clean install in a virtual environment. **

**Steps 2 & 5 are no longer needed.**

**Step 3.1 seems to be required as of release 1.0.1b7. Why?**
)

1. Create a new virtual environment (_for a clean install_)

`mkdir test_env`

`cd test_env`

 `python -m venv .`

2. Copy the relevant stuff (_vestigial step. No longer needed_)

_Ignore for now._

`#cp -r ~/assist.v2/src .`

`#cp -r ~/assist.v2/assist .`

`#cp ~/assist.v2/README.rst .`

`#cp ~/assist.v2/setup.py .`

3. Activate the virtual environment (_for a clean install_)

`source bin/activate`

3.1 (If needed) `pip install wheel` (note: assist-1.0.1b7 fails to install in new virtual environment - wheel is not available. Was not a problem with previous version of assist on Pypi)

4. Install assist and rebound

`pip install assist`

5. Make symbolic link to library (_vestigial step. No longer needed_)

_Ignore for now._

`#ln -s lib/python3.8/site-packages/libassist.cpython-38-darwin.so `

6. Test the installation

python --> yields a python shell

import assist

assist.all_ephem
