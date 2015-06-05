# How to Contribute

First of all, please star this project on the homepage, and then check the current [set of issues we are working on](https://github.com/giraffafs/giraffa/issues).

If you find an issue that you would like to work on, or if you created your own, then please clone our repository using git. You can find out the commands and such needed to make a clone [here](https://github.com/GiraffaFS/giraffa/wiki/How-to-Setup,-Build,-and-Use-Giraffa).

As always, please be careful with commits. It is advised that you use
`git diff --no-prefix`
to create a patch first and then upload it to the issue you were working on for code review and further committing.

Please keep in touch via emails.

# Sharing Code Changes

GitHub issues does not support attaching patches. Share your code changes via use pull requests. The general workflow is as follows.

1. Create a branch in your local git repo for the issue you are working on.<br/>`git checkout -b issue-123`<br/> and work on it on your changes.
1. When done push your branch `issue-123` to the remote repo. If you are not a committer push the branch to a cloned repo.
1. Submit a pull request:
    <br/>Go to ["Pull requests"](https://github.com/GiraffaFS/giraffa/pulls) and click on
        ["New pull request"](https://github.com/GiraffaFS/giraffa/compare)
    <br/>Choose the branch you have been working on on the right and "Create pull request".
    <br/>In the comment field enter "Link to #123". This will link your pull request to Issue 123. Check that it did.
1. When reviewing the pull request post your comments on the underlying issue rather than at the pull request itself.
1. If more changes needed update your branch `issue-123` and push changes to the remote repo again.
1. When ready to commit, **DO NOT use automated merge button**.
    This will create duplicate commits.
    <br/>Instead use: `git merge --no-commit --squash issue-123`
    <br/>If there were multiple commits on the branch make sure to `squash` them into one.
    <br/>Add an entry in CHANGES.txt, at the end of the appropriate section.
    <br/>Make sure to format the final commit message correctly:
    <br/>`Issue ###: <Description>. (<Authors>)`
1. Then push trunk to the remote.
1. You should clean up (remove) the remote branch `issue-123` after committing:
    <br/>`git push origin :issue-123`

# How to Commit

### To commit a patch:
  1. Make sure you only submit a commit if your patch has been reviewed and +1'd.
  1. Add an entry in CHANGES.txt, at the end of the appropriate section. This should include the Issue ID, the name of the issue, and the name of the contributor.
  1. Include the Issue ID and the issue name in the commit message, along with a short description of the change and the name of the contributor(s). Be sure to set up the [[pre-commit hook|Contribution#configuring-pre-commit-hook]].
  1. Resolve the issue as Fixed, thanking the contributor.
  1. Look over your commit and make sure only the files updated are being committed. Do not commit empty files.

### Configuring pre-commit hook
We encourage contributors to set up the following pre-commit hook. GitHub does not support hooks on the server side. The hook will ensure uniform commit messages from everybody.
In your clone of giraffa repository create file `.git/hooks/commit-msg` and add the following contents into it:
```
#!/bin/sh

msg=$(<$1)
pattern="^Issue\ [0-9]+\:\ .+\.\ \(.+\)"
if [[ ! "$msg" =~ $pattern ]]
then
  echo "The commit message format should be 'Issue <NUMBER>: <DESCRIPTION>. (<AUTHORS>)'
Example: 'Issue 50: Move row key cache into RowKeyFactory. (Plamen, shv)'"
  exit 1
fi
```

### Git commands to commit changes (comitters only):
  1. Make sure you are in the working directory.
  1. In Git, make a local commit first, and look it over using the command: `git commit -a`. If any proposed changes look odd or not what you intended, leave your commit header empty to abort the commit and try again when you've fixed your issues.
  1. If the commit goes through, you can push to the repository here by doing the command: `git push origin trunk`. It will ask for your password. After, it will push your changes from your local Git repository to here and you will be done!

# Nightly Builds

We have continous integration hosting via Jenkins, courtesy of FOSS@CloudBees, [here](https://giraffa.ci.cloudbees.com/job/Giraffa-TRUNK/).<br>Currently we build, test, and document, every noon and midnight.<br>
<br>
If you are curious about the API, you can check out our Javadoc <a href='https://giraffa.ci.cloudbees.com/job/Giraffa-TRUNK/javadoc/'>here</a>.<br>
<br>
<img src='http://www.cloudbees.com/sites/default/files/Button-Built-on-CB-1.png' width='165' height='57' />

We also have a free Clover license, courtesy of Atlassian, <a href='http://www.atlassian.com/'>here</a>.