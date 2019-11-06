## Steps

**1. Comment on an existing issue or open a new issue referencing your addition.**

This allows other members of the ``fMRIPrep`` development team to confirm that you aren't
overlapping with work that's currently underway and that everyone is on the same page
with the goal of the work you're going to carry out.

A pool of proposed documentation improvements is found here https://github.com/orgs/poldracklab/projects/2,
please feel free to annotate your willingness to address any particular issue adding a comment
with your name.

[This blog](https://www.igvita.com/2011/12/19/dont-push-your-pull-requests/) is a nice explanation of why putting this work in upfront
is so useful to everyone involved.

**2. [Fork](https://help.github.com/articles/fork-a-repo/) the [fMRIPrep repository](https://github.com/poldracklab/fmriprep) to your profile.**

This is now your own unique copy of ``fMRIPrep``.
Changes here won't effect anyone else's work, so it's a safe space to explore edits to the code!

**3. [Clone][link_clone] your forked fMRIPrep repository to your machine/computer**

While you can edit files [directly on github][link_githubedit], sometimes the changes
you want to make will be complex and you will want to use a [text editor][link_texteditor]
that you have installed on your local machine/computer.
(One great text editor is [vscode][link_vscode]).

In order to work on the code locally, you must clone your forked repository.

To keep up with changes in the fmriprep repository,
add the ["upstream" fmriprep repository as a remote][link_addremote]
to your locally cloned repository.

```Shell
git remote add upstream https://github.com/poldracklab/fmriprep.git
```

Make sure to [keep your fork up to date][link_updateupstreamwiki] with the upstream repository.

**4. Create a branch where you will be working on.**

It is very important that you create a new branch so you keep your local copy of the
repository clean at all times.
To create a new branch, issue the following command:

```
git checkout -b docs/a-new-contribution upstream/master
```

Please MAKE SURE THE NEW BRANCH NAME's STARTS WITH `docs/`.
The new branch names is the argument given right after the `-b` flag.
Please replace the `a-new-contribution` section of the branch name with
a more descriptive (and preferably shorter) name.


**5. Make the changes you've signed-up for in step 1.**

Try to keep the changes focused.
It can also be helpful to test your changes locally,
using an [fMRIPrep development environment][link_devel].

You can build the docs locally executing in your local fMRIPrep folder

```
make SPHINXOPTS="-W" -C docs html
```

(eg. [Code-Server Development Environment][link_devel_code_server] has a terminal option to execute commands). 

This command will go into the `/docs` folder and build standalone docs in your local  `../fmriprep/docs/_build/html/` folder. 

Once you are satisfied with your local changes, [add/commit/push them][link_add_commit_push]
to the branch on your forked repository.



**6. Submit a [pull request][link_pullrequest].**

A member of the development team will review your changes to confirm
that they can be merged into the main code base.

The title of Pull-Requests to improve documentation should begin with a
``DOC: `` prefix ([example][doc_ex])

For example: `DOC: Add one more Q&A to the FAQ`

[link_github]: https://github.com/
[link_fMRIPrep]: https://github.com/poldracklab/fmriprep
[link_signupinstructions]: https://help.github.com/articles/signing-up-for-a-new-github-account

[link_stars]: https://neurostars.org/

[link_git]: https://git-scm.com/
[link_handbook]: https://guides.github.com/introduction/git-handbook/
[link_swc_intro]: http://swcarpentry.github.io/git-novice/

[writing_formatting_github]: https://help.github.com/articles/getting-started-with-writing-and-formatting-on-github
[markdown]: https://daringfireball.net/projects/markdown
[rick_roll]: https://www.youtube.com/watch?v=dQw4w9WgXcQ

[link_issues]: https://github.com/poldracklab/fmriprep/issues
[link_labels]: https://github.com/poldracklab/fmriprep/labels
[link_discussingissues]: https://help.github.com/articles/discussing-projects-in-issues-and-pull-requests

[link_bugs]: https://github.com/poldracklab/fmriprep/labels/bug
[link_helpwanted]: https://github.com/poldracklab/fmriprep/labels/help%20wanted
[link_feature]: https://github.com/poldracklab/fmriprep/labels/feature

[link_pullrequest]: https://help.github.com/articles/creating-a-pull-request-from-a-fork
[link_fork]: https://help.github.com/articles/fork-a-repo/
[link_clone]: https://help.github.com/articles/cloning-a-repository
[link_githubedit]: https://help.github.com/articles/editing-files-in-your-repository
[link_texteditor]: https://en.wikipedia.org/wiki/Text_editor
[link_vscode]: https://code.visualstudio.com/
[link_addremote]: https://help.github.com/articles/configuring-a-remote-for-a-fork
[link_pushpullblog]: https://www.igvita.com/2011/12/19/dont-push-your-pull-requests/
[link_branches]: https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/
[link_add_commit_push]: https://help.github.com/articles/adding-a-file-to-a-repository-using-the-command-line
[link_updateupstreamwiki]: https://help.github.com/articles/syncing-a-fork/
[link_stemmrolemodels]: https://github.com/KirstieJane/STEMMRoleModels
[link_zenodo]: https://github.com/poldracklab/fmriprep/blob/master/.zenodo.json
[link_devel]: https://fmriprep.readthedocs.io/en/latest/contributors.html
[link_devel_code_server]: https://fmriprep.readthedocs.io/en/latest/contributors.html#code-server-development-environment-experimental

[enh_ex]: https://github.com/poldracklab/fmriprep/pull/1508
[fix_ex]: https://github.com/poldracklab/fmriprep/pull/1378
[tst_ex]: https://github.com/poldracklab/fmriprep/pull/1098
[doc_ex]: https://github.com/poldracklab/fmriprep/pull/1515
[sty_ex]: https://github.com/poldracklab/fmriprep/pull/675
[ref_ex]: https://github.com/poldracklab/fmriprep/pull/816
[ci_ex]: https://github.com/poldracklab/fmriprep/pull/1048
[maint_ex]: https://github.com/poldracklab/fmriprep/pull/1239