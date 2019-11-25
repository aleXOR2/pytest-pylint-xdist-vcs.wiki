### Error during execution in the logs:
```sh
INTERNALERROR>   File "/var/fpwork/user/repo/test/.tox/py36-test/src/pytest-pylint-xdist-i-vcs-0.1.0/svn.py", line 21, in repository_root
INTERNALERROR>   LOG.error('Svn is not installed, of unsupported version or working copy is damaged.\n \
INTERNALERROR>       Hint: please run `svn info .` inside working copy to trace rootcause')
INTERNALERROR>   File "/var/fpwork/user/repo/test/.tox/py36-test/src/pytest-pylint-xdist-i-vcs-0.1.0/svn.py", line 10, in die
INTERNALERROR>     sys.exit(message)
INTERNALERROR> SystemExit: Svn is not installed, of unsupported version or working copy is damaged.
INTERNALERROR> SystemExit: Hint: please run `svn info .` inside working copy to trace rootcause
```
This usually happens when you run plugin in **vcs-mode** inside a **non-working copy** or using **SVN 1.6** with working copy created in **SVN 1.7+**.
Running `svn info` inside working copy helps to clarify whether:
* svn working copy upgrade is needed
* svn upgrade is needed
* `--vcs-mode` option needs to be removed  / disabled (as no working copy presents)