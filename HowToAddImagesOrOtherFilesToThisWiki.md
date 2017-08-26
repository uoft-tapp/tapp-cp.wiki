First you clone the separate git repo backing this wiki:

```
$ git clone https://github.com/uoft-tapp/tapp.wiki.git

# using ssh

git clone git@github.com:uoft-tapp/tapp.wiki.git
```

Then, you add the image files to the "image" directory, commit, and push.

Suppose you added xx.jpg into the images directory as above. now you refer to in in the wiki like so:

```
![](images/xx.jpg)
```