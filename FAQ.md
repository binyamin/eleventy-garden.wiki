**Q**: Can I have subfolders in my notes?\
**A**: Of course! Remember to link to the subfolder, like `[[ subfolder/note ]]`.

<div id="q1">

**Q**: How do I update the template to the newest version?\
**A**: Just use a couple of git commands.
```shell
# Set up reference to original template (first time only)
$ git remote add upstream git@github.com:binyamin/eleventy-garden.git
$ git fetch upstream

# Save any uncommited changes
$ git stash

# Update repository
$ git merge upstream/master -m "Update from template"

# Recreate any uncommited changes
$ git stash apply
```
You may see merge conflicts (ie. lines of code which both your version and the original changed). VS code can help you resolve them.

</div>