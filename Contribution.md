# How to Contribute

First of all, please star and +1 (on Google+) this project on the homepage, and then check the current set of issues we are working on [here](http://code.google.com/a/apache-extras.org/p/giraffa/issues/list).

If you find an issue that you would like to work on, or if you created your own, then please clone our repository using git. You can find out the commands and such needed to make a clone [here](http://code.google.com/a/apache-extras.org/p/giraffa/wiki/HowTo).

As always, please be careful with commits. It is advised that you use
`git diff --no-prefix`
to create a patch first and then upload it to the issue you were working on for code review and further committing.

Please keep in touch via emails.

# How to Commit

When you commit a patch, please:
  1. Make sure you only submit a commit if your patch has been reviewed and +1'd.
  1. Add an entry in CHANGES.txt, at the end of the appropriate section. This should include the Issue ID, the name of the issue, and the name of the contributor.
  1. Include the Issue ID and the issue name in the commit message, along with a short description of the change and the name of the contributor. Be sure to get the Issue ID right.
  1. Resolve the issue as Fixed, thanking the contributor.
  1. Look over your commit and make sure only the files updated are being committed. Do not commit empty files.

Git commands to commit changes (comitters only):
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