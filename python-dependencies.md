1. All pip dependency files stored in `.config`
2. All dependency file names must match this `requirements.(txt|in)`. Needed for dependabot compatibility.

### Recommended filenames:

* `.config/runtime-requirements.txt` - runtime deps
* `.config/test-requirements.txt` - test requirements
* `.config/docs-requirements.txt` - docs requirements
* `.config/lock-requirements.txt` - locked (pinned) runtime requirements for projects having `lock` extra.
* `.config/requirements.txt` - unified testing constraint file to use as `PIP_CONSTRAINTS`. Is named like this for dependabot compatibility. It also pins all extras.

### Dependabot quirks

As dependabot has very limited configurability, filenames matter and we cannot make it work well if they do not match.

If you have a pair of `requirements.in` and `requirements.txt` in a folder, dependabot always rewrite the `.txt` file as being the lock for the `.in` file. This means that if we use the txt as a constraint and we also have some extras, the lock file will not be correct. Dependabot will attempt to mess the file.