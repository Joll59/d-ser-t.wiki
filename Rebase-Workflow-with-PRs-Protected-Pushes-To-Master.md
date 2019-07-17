1. git checkout **master**
2. git fetch
3. git merge **origin/master** --ff-only 
    * Resolve any conflicts.
4. git checkout -b **feature-branch origin/feature-branch**
5. git rebase **master** 
    * Resolve any conflicts - May do this multiple times, up to once per commit you rebase.
    * Commit 
6. git push (-f _may be necessary_)
7. PR