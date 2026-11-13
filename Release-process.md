This pages describes how to do a new release of FAST-OAD.

When releasing a new version, the standard process is to create a specific branch that will host the modifications in `CHANGELOG.rst`. Other minor changes may be applied (e.g. fixing typo in comments or in sphinx doc), but significant changes, especially modifications in the code, have to be put in dedicated branches and should not be in the release process.  
An exception can apply for hot fixes: to speed up the process, the hot fix branch may be used for the release (but don't forget to update the `CHANGELOG.rst`).

In any case, the branch has to be reviewed and approved before the release.

For the standard process, once master branch is in a state that needs to be released, following steps should be done:

1. Decide the version number. It should follow the [Semantic Versioning Specification](https://semver.org), e.g. `0.4.1-beta`, `0.5.0-alpha.2`, `1.12.5`, ...  
This version number will be noted `XXX` from now on.

1. Create a branch `release-vXXX` (you may do it from Github interface using the button for switching branches).

1. [Draft](https://github.com/fast-aircraft-design/FAST-OAD/releases/new) a release in GitHub. Provide `vXXX` as the version number (**Tag version**) and **choose your new branch (`release-vXXX`) as the target**. Use `vXXX` as the **Release title**. In Description, you may use the "auto-generate release notes" to get the list of all merged pull requests since last release. The generated text will have to be modified to fit our usual format (see the precedent releases [here](https://github.com/fast-aircraft-design/FAST-OAD/releases)).

   **Very Important**: Click on **Save Draft**, not on *Publish release*.

1. In your release branch, add a commit where `CHANGELOG.rst` is updated (just keep the same formatting as the one of FAST-OAD-core, see [here](https://github.com/fast-aircraft-design/FAST-OAD/blob/master/CHANGELOG.rst)). Please make sure that the order of the commits in `CHANGELOG.rst` and in the draft release is identical. _The format is slightly different compared to the one used in the Github release page!_

1. **In this commit update also the version of your package** in your `pyproject.toml` file to the same version of the release `vXXX`.

1. Create a pull request for your branch:
   - Title: "Release x.x.x"
   - Description: link to the draft release page (no need to add change notes)

1. Once the pull request has been approved (possibly after some amendments), do the release **in this order**:

   1. In the draft release page, click on *Publish release*. It will **immediately** trigger the build process that will send the release to PyPI repository, so please think twice before doing this operation.

   1. Merge the pull request. *Merging will delete the target branch. This is why it should be done after publishing the release.*


**Note**: *Once published, a release is associated to a Git tag (and therefore to a specific commit). But when a release is just a draft, it is associated to the target branch, with no tag created. Therefore, if modifications are applied after the pull request has been reviewed, the draft release is automatically updated because it follows the branch.*


