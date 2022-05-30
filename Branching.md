# We tightly follow the [git-flow](https://nvie.com/posts/a-successful-git-branching-model/) guidelines, with a little bit of our own flavor on top of it. 

Really, this document is just about the naming of your branches. Let's say there is a feature for a future release that adds a banana function to the users library, we categorize into "library-users" and "add-banana-function". We then combine these two descriptions with a lower dash (_). 

The end result will be as follows:
``feature/future/library-users_add-banana-function``

As you can see, we split the branch type with slashes. Try to stick to the following:

* fix/NAME
* release/x.x.x
* feature/major/NAME
* feature/future/NAME