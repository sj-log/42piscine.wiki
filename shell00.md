# shell00



vs `git ls-files --ignore --exclude-standard --others`




## ex08

### patch? Diff?

- practice : extract 'b' file (as it's required 'file in to'. patch a file with presented 'sw.diff' file. but *how?*
- syntax : `patch -p0 a[original] < xxxx.diff [patchfile]`
- than use `mv a b` to extract a file as a `b` which required to turn in.
- `patch [options] [originalfile [patchfile]]` ( check the original file's position with patchfile(e.g `sw.diff`) )

- patch: patch a file as much as `.diff` file coded into a specific file.
