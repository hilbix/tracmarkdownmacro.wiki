```
sudo apt install python3-markdown
```

```
trac-admin my-trac initenv

git submodule add https://github.com/hilbix/tracmarkdownmacro.git
( cd tracmarkdownmacro && python3 setup.py bdist_egg )

ln -s --relative tracmarkdownmacro/dist/*.egg my-trac/plugins/
```

in `my-trac/conf/trac.ini` add:

```
[components]
tracmarkdown.macro.markdownformatter = enabled
tracmarkdown.macro.markdownmacro = enabled

[markdown]
root_pages = 
tab_length = 4
```

See also <https://trac-hacks.org/wiki/MarkdownMacro>
