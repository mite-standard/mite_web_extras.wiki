# Overview

MITE follows a rolling release cycle, with approximately monthly releases (depending on the number of submission and review speed). Releases are created by one of the maintainers, who first create a new release in the [mite_data]() GitHub repository.

Additionally, a new release also needs to be created in this repository. Why? Because this repository contains additional data artifacts that do not belong into mite_data but are required for the MITE webpage (e.g. protein renderings). This makes the webpage run much smoother.

# How to create a new release

*Nota bene: this tutorial assumes that you have maintainer rights and that you have just created a new mite_data release and come from the Wiki page*

#### 1) Prepare artifacts

Go to the Actions tab and select `Prepare release`

<img width="337" height="139" alt="image" src="https://github.com/user-attachments/assets/868d36cf-3cf3-4281-a5fc-53c34c3e3293" />

Hit `Run workflow`. This will automatically update all artifacts and create a new pull request (PR). This process can take a few minutes and must pass. If if fails, investigate, fix, and repeat.

<img width="366" height="173" alt="image" src="https://github.com/user-attachments/assets/4999d93d-78e7-4b03-9905-922aa55c09a2" />


#### 2) Merge the PR

The PR should have no conflicts with the base branch. Check again (e.g. are the changes done in mite_data also reflected there) and investigate if anything seems off (but usually, all should be fine).

<img width="714" height="263" alt="image" src="https://github.com/user-attachments/assets/f69c220f-a02d-4f04-8ada-6f342947eb4c" />

### 3) Prepare the release

*Nota bene: This section requires an offline installation of `mite_web_extras`*

Only if the workflow has successfully passed, you can start preparing the release. Modify the following files.

- [ ] `pyproject.toml`: update the version (only minor; e.g. 1.x). This mirrors the mite_data version
- [ ] `CHANGELOG.md`: update the changelog and describe the new release
- [ ] Run `uv lock --upgrade && uv sync` to update the lock file


Then, prepare the new release using the GitHub GUI


#### 4) Finishing 

Once the release is prepared, it is automatically grabbed and archived by [Zenodo](https://doi.org/10.5281/zenodo.17453501). Go check if the release has been synced (if not, there is likely an issue with the metadata - investigate). Now, the mite_data release is ready to be put online. For that, notify the current MITE Website administrator, who will create a new build of the MITE Website.





