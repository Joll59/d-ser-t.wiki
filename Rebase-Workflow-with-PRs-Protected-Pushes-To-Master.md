* git checkout **master**
* git fetch
* git merge **origin/master** --ff-only
  * // Resolve any conflicts.
* git checkout -b **feature-branch origin/feature-branch**
* git rebase **master**
  * // Resolve any conflicts - May do this multiple times, up to once per commit you rebase.
* git checkout **master**
* git merge **feature-branch**
  * // Resolve any conflicts.
* git checkout **feature-branch**
* git push -f
* git checkout **master**
* git push
 