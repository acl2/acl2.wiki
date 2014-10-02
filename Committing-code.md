#How to commit code to the books repository

## (A) Getting started

* Go to https://github.com/acl2/acl2 and click on the `fork` button on the top-right.  Fork the repository into your github space.

* In your working space on your computer, create a clone of your github repository and `cd` into it:

```
git clone https://<your-github-username>/acl2
cd acl2
```

* Add the Community ACL2 repository as a git remote

```
git remote add upstream https://github.com/acl2/acl2
```

## (B) Updating

  ```
  git fetch --all
  git merge remotes/upstream/master
  ```

## (C) Contributing

###Change and test

* Update as in (B) above:

```
git fetch --all
git merge remotes/upstream/master
```

* Build an exectuable.
```
(time nice make LISP=<your-lisp>) >& make.log
```

* Make book changes.  If you are creating any new books, tell git that you intend to add them (but the repository on the web won't change until the last step below is executed).
```
git add file1 file2 ...
```

* Run a regression.  Note: If your ACL2 is actually ACL2(h), this will also test the hons-only books in the regression.
```
(time nice make -j 8 regression-fresh) >& make-regression.log
```

* Look for failures, as indicated by ** in the log.
```
fgrep -a '**' make-regression.log
```

* If there were failures, then go back to Step 1 above to make appropriate changes and re-test, but you can replace the 'make' step by replacing `regression-fresh` with `regression`, since `'make'` is clever enough to avoid recertifying more than is necessary. For example:

```
(time nice make -j 8 regression) >& make-regression-finish-1.log
```

Note that the `-j 8` option specifies the use of 8 hardware threads; feel free to omit it or use a more suitable number (especially if your computer has other than 8 hardware threads).


###Update, and iterate if necessary

* Update again as in (B) above:
```
git fetch --all
git merge remotes/upstream/master
```

The merge may fail if there have been remote updates, that is updates in the repository on the web. In that case, commit your changes and then try the merge again. You might want to use the `-F` option instead of `-m`; see the next section for more on those options.

```
git commit -a -m '<some message, with descriptive first line>'
git merge remotes/origin/master
```

If the second command (the `git merge...`) prompts you for a message, the empty message should suffice as a reasonable default. (In emacs, if vi tries to come up, just type :q and <RETURN>.

You can now go on to the next step (Contribute Your Changes). But ideally: If the output indicates that anything has changed, then go back to ``Change and Test'' above. Of course, you can skip the build if no ACL2 sources have changed, and you can skip making book changes if you are still happy with your changes.

###Contribute your changes

The following commands will update your github repository on the web. The `-m` ... option is a log message whose first line should be a summary of your changes and other lines may give more details. You are welcome to replace the `-m` ... option by `-F <filename>`, where <filename> is the name of a file that contains your log message.
```
git commit -a -m '<some message, with descriptive first line>'`
git push
```

You now need to create a "pull request", where you request that changes from your github repository be accepted into the Community ACL2 repository.  To achieve this:

* Goto https://github.com/<your-github-username>/acl2
* Click the "Compare & pull request" button (you can search for it with your browser).
* Put some explanation about what's in the changes in the comments section.  It's not that important what you put here, as we tend to reference the commit log messages more than the comments in this step.
* Click "Create pull request"

At this point, the Community ACL2 repository maintainers will be notified, check that things seem to be in order, and then adopt your changes.

#Suggested guidelines for how to commit code.

##Important guidelines

  * Document what you have changed when you commit.
  * Avoid breaking the build, by certifying the books (ideally including the workshop books).
  * Make sure all parens are balanced.  File acl2-sources/emacs/emacs-acl2.el distributed with ACL2 defines a command meta-x find-unbalanced-parentheses for this purpose (you'll probably want to load this file via your ~/.emacs file anyway).
  * Books should target the version of ACL2 corresponding to the branch or trunk to which they are being committed.
  * Either use the standard book building approach (see :doc books-certification) or explain why this would be awkward.  Non-standard builds should still cause the string "**CERTIFICATION FAILED**" to be printed whenever a book's certification fails.
  * Avoid non-local in-theory events except when there is good reason for them (e.g., modifying the theory for events defined in that book).
  * When using include-book for any book that is not part of your submission, use :dir :system (see :doc include-book).  Do not use absolute pathnames, and only use pathnames relative to the book when including books that are part of the library (e.g., it is good for arithmetic-5/top.lisp to include arithmetic/"lib/basic-ops/top.lisp" using a relative path).
  * Include a copyright and license for each book, either directly or by pointing to a license file.
  * Comment all non-trivial changes with your name.
  * Document your submission

##Documenting the Submission

  * We highly recommend that you document your library using the XDOC system.  See XDOC topic "xdoc" at [http://fv.centtech.com/acl2/latest/doc/centaur/frames2.html] for more information.

#Licensing

It is very important that no files are falsely claimed to be in the public domain or released under a particular license when the copyright holder has not granted such release.  If it is too tricky to contribute and coordinate with the appropriate lawyers to obtain an official release, please make sure that you *do not* place a false license on the code.  Companies that use such falsely-licensed code may be liable for patent-infringement and other IP-related claims.  So, please don't mislead the community by placing an unapproved license.  No license is better than a misleading license.

People on the various ACL2 mailing lists may be willing to provide offline advice on how to convince legal departments that contributing to the ACL2 community is a good value proposition.


#Integration of Version Control and Issue-tracking

There are commit-log commands to:

  * Easily set an issue's status to Fixed.
  * Update any aspect of the issue, and add a comment.
  * Enter a new issue.
  * Request a code review.

The issue tracker handles an easy-to-use "short form" syntax to set an issue's status to Fixed. This would be used when the source code change you are committing completely fixes a defect or implements a requested enhancement. The syntax is the following:

`Fixes #9999`

There is also syntax for flagging a commit as part of fixing an issue.

`Update #NNN`

See [ACL2 repo git tips][git tips] for more information.

[git tips]: https://github.com/acl2/acl2/wiki/ACL2-repo-git-tips