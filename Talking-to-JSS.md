## Set up python-jss

``` bash
pip install python-jss
export PYTHONPATH="/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/PyObjC"
defaults write ~/Library/Preferences/com.github.sheagcraig.python-jss.plist jss_user “tony.williams” 
defaults write ~/Library/Preferences/com.github.sheagcraig.python-jss.plist jss_pass 
defaults write ~/Library/Preferences/com.github.sheagcraig.python-jss.plist jss_url “https://mdm.compnow.com.au:8443/demo”
```


