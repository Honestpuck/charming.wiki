## Set up python-jss

Enter these at the Terminal prompt

``` bash
pip install python-jss
export PYTHONPATH="/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/PyObjC"
defaults write ~/Library/Preferences/com.github.sheagcraig.python-jss.plist jss_user “tony.williams” 
defaults write ~/Library/Preferences/com.github.sheagcraig.python-jss.plist jss_pass "ASK ME"
defaults write ~/Library/Preferences/com.github.sheagcraig.python-jss.plist jss_url “https://mdm.compnow.com.au:8443/demo”
```

You might want to add the PYTHONPATH line to your `.bash_profile` file :)
