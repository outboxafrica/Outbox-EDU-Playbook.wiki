Sometimes when you merge or rebase , you get merge conflicts which you must slove there and then

l must say that you will get most of these when you rebase but one way to aviod merge conflicts is to keep your branches closely in sync with each other.
There are also some tools that we can use to handle merge conflicts.

Merge conflicts happen when either you are rebasing or merging so ts important to know what you were doing before the conflict.


#### Tip
While solving a merge conflict three things to keep in mind that you need to know, You need to know which cahnges you want to keep
Are they Current changes, Incoming changes or both incoming and Current changes
After this run \
git add . \
git merge continue if you were merging 


#### Or
git add . \
git rebase continue if you were rebasing.