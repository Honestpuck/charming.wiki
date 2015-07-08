# Charming The Snake

## Python and IPython for Macintosh System Administration

### Before we start

**Install 'Anaconda' from [http://continuum.io/downloads](http://continuum.io/downloads)**

This installs python and IPython onto your Mac without admin access.

**Install 'Text Wrangler` and it's CLI**

Grab it from <http://www.barebones.com/products/textwrangler/> and put it in 
`~/Applications`.

Then :

``` bash
mkdir ~/bin
cp ~/Applications/TextWrangler.app/Contents/Helpers/edit ~/bin
export PATH="/Users/<name>/bin:$PATH"
export EDITOR="edit -w"
```
