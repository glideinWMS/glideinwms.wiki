<!-- GlideinWMS Release Process -->

# Release binaries and documentation

GlideinWMS releases are tagged and built off the GitHub hosted source code.
Once a release is tagged, everyone can build the binaries using the included ReleaseManager tool.
This release process is all internal to GlideinWMS.

GlideinWMS is distributed via OSG and those releases follow the internal one, coordinated by the GlideinWMS team.
OSG can provide also additional builds with patches added on the OSG servers.

## Pre-requisites

In the following document we assume the developer is using a `glideinwms` repository with the following remotes:
- upstream: the main GlideinWMS repository
- origin: the owned fork of the main repository
```console
$ git remote -v
origin  https://github.com/<username>/glideinwms.git (fetch)
origin  https://github.com/<username>/glideinwms.git (push)
upstream        https://github.com/glideinWMS/glideinwms.git (fetch)
upstream        no_push (push)
```

We also assume that the developer has access to the GlideinWMS Web area in Fermilab's central web server (`/web/sites/glideinwms.fnal.gov/htdocs/`). This hosts the main and API documentation, bigfiles, and former tarball releases. It is accessible via `fnalu` or mountable by other systems.
Read access should be available to everyone, write access is needed only if you update the documentation (e.g. for main releases).

To complete an OSG release the developer must also have access to:
- the OSG Koji server to issue the release commands: https://osg-htc.org/technology/software/koji-workflow/
- the OSG library server (AFS volume `/p/vdt/public/html/upstream/` accessed via `osg-sw-submit.chtc.wisc.edu`) to upload the source tarballs
- the OSG svn repository to update and download the build files (https://vdt.cs.wisc.edu/svn/native/redhat/branches/)


## Release manager

GlideinWMS releases are managed by the `ReleaseManager` package residing in the source tree under `build/ReleaseManager`. 

`ReleaseManager` automates the following tasks for you:
- Creates the required checksum files in the `glideinwms/etc` directory
- Strips off the non-essential files and creates 3 release tarballs (factory, frontend, and full GlideinWMS release).
- Anything you want to be automated during the release process should go into the release manager

## bigfiles
GlideinWMS uses an extension to handle big binary files that should not be hosted in Git (or on GitHub).
This is similar to Git Large File Storage (LFS).
Be aware of the `bigfiles` commands.


# Making a Glideinwms Release

Releases are products for the GlideinWMS users (Factory and Frontend operators). These are:
- GlideinWMS (internal) releases (full releases via RPM, identified by a unique Major.Minor.Patch version number)
- GlideinWMS patches (drop-in replacements or patch files for existing production releases)
- OSG releases of GlideinWMS (built and hosted on the OSG Koji server)

To release GlideinWMS you have to:
- First, make an internal release
- Then, make the OSG release
- Last, remember to announce the releases

## Making a GlideinWMS (Internal) Release

The steps below can be divided into 4 parts:

1. Change the files, including tags and spec files, and merge the changes in the release branch in Git (mostly by hand, using process_tags)
1. Produce the source tarball (and the now unused tarball release) using the release manager `release.py` and tag the release in the Git repository
1. Update the documentation (Website and API documentation - OPTIONAL for non-official releases)
1. Announce the release (OPTIONAL for non-official releases)

More in detail:
- Set a variable w/ the release name for convenience:
  ```
  export GWMS_REL=v3_10_20_rc1
  ```
- Choose the correct release branch (master, branch_v...) and change to a new release-making branch:
  ```
  export REPO_DIR=/git/repo/directory/with/cloned/source/code
  # If the repo is not there you can clone your fork of glideinwms:
  #   cd $(basename "$REPO_DIR")
  #   git clone https://github.com/<username>/glideinwms.git
  # Then continue
  cd "$REPO_DIR"
  git checkout master  # or branch_v... 
  git pull
  git checkout -b release_$GWMS_REL
  ```
- Make the changes and test them. E.g. make sure that the branches of the resolved tickets in GitHub have been merged into the release branch
- Update the documentation pages `glideinwms/doc/download.html` if needed (there are no more links to the release tarballs)
- Update `CHANGELOG.md` with the release version and date
- Using the GitHub issues and the content of `CHANGELOG.md`, update the tags in `glideinwms/doc/tags.yaml` and use `process_tags` to update `glideinwms/doc/tags.txt` and `glideinwms/doc/history.html`
  ```
  # edit the tags in YAML format. Append the new release at the end, even if the order is not important
  # PyYAML must be installed. It is required by the scripts
  vi doc/tags.yaml
  python3 build/ReleaseManager/process_tags yaml2txt doc/tags.yaml doc/tags.txt
  cat doc/tags_old.txt >> doc/tags.txt
  # Now you can check tags.txt, if desired
  less doc/tags.txt
  # Change the history file
  python3 build/ReleaseManager/process_tags yaml2history doc/tags.yaml
  mv doc/history.html.new.html doc/history.html
  # pre-commit will bring history and other files to compliance 
  pre-commit run -a
  ```
- Synchronize the big binary files:
  ```
  ./build/bigfiles/bigfiles.sh -pr
  ```
- Create the checksum files and release tarballs for your release. Run the command below giving the release version, `--source-dir=<path to glideinwms code>` and `--release-dir=<path to create release related files>`. E.g. for rlease 3.10.8, release tarballs will be created in `<path to create release related files>/v3_10_8/`
  ```
  # For example for release $GWMS_REL, off master, run the command below. 
  # MAKE SURE TO USE ABSOLUTE PATHS for source and release (or relative to the run directory - aka the root dir of the repo)
  /tmp/release/glideinwms/build/ReleaseManager/release.py \
     --release-version=$GWMS_REL \
     --source-dir=/tmp/release/glideinwms \
     --release-dir=/tmp/release/distro
  ```
- Go back to having the big files removed
  ```
  popd
  ./build/bigfiles/bigfiles.sh -R
  ```
- You can check that the changes are in the expected files with `git diff`
  ```
  git diff
  ```
- Edit the spec file to add the release notes `vi build/packaging/rpm/glideinwms.spec`
- Commit and push the changes to git including the changes to checksum files in the `etc` directory:
  ```
  git status
  git commit -m "Ready for release $GWMS_REL" etc/checksum etc/checksum.factory etc/checksum.frontend build/packaging/rpm/glideinwms.spec doc/download.html doc/history.html doc/tags.txt doc/tags.yaml CHANGELOG.md
  # If the changes are only in the checksum and spec:
  #   git commit -m "ready for release $GWMS_REL" etc/checksum etc/checksum.factory etc/checksum.frontend build/packaging/rpm/glideinwms.spec
  export REPO_USER=<username>
  export REPO_NAME=origin
  export REPO_MAIN=upstream
  git push $REPO_NAME release_$GWMS_REL
  ```
- Open the PR to merge the release changes. Remember that a merge (no rebase or squash) is needed to preserve the tag (OPTIONAL for non-official releases)
- Tag (annotated tag) the release in git and push the tag: 
  ```
  git tag -a $GWMS_REL -m "Glideinwms $GWMS_REL"
  # push the release tag to both your repo and the GlidienWMS one
  git push $REPO_NAME $GWMS_REL
  git push $REPO_MAIN $GWMS_REL  # This is important for main releases, optional for RCs (OPTIONAL for non-official releases)
  # If a forced tag change is needed use -f
  ```
- NOTE: make sure that both the branch and the tag are pushed to the GitHub repository you use to build (to build the RPM, the script will clone the GitHub repo - this is `origin`, the repo you own, no need to push the tag or make Pull Requests for non-official releases)
- Make a Pull Request towards the upstream repository (`https://www.github.com/glideinwms`) if you are making an official release or need to preserve history. NOTE that PRs should be committed to the upstream repository using "Create a merge commit", no rebase or squash, to preserve the hash of the release tag. (OPTIONAL for non-official releases)
- Old release tarballs are in the web area (Central Web Server Hosting Project Space, `/web/sites/glideinwms.fnal.gov/htdocs/[rc/]`). Will need to be purged at some point.
- Check out the doc subdirectory in the web area (Optional for RC). Alternatively, you can create a git archive to copy it to the html directory:
  ```
  # Until GitHub fixes its bug w/ git archive the remote archive cannot be used, only local
  # git archive --remote=https://github.com/glideinWMS/glideinwms.git $GWMS_REL doc > "/tmp/glideinwms-doc.$GWMS_REL.tar"
  git archive HEAD doc > $(dirname $PWD)/distro/$GWMS_REL/glideinwms-doc.$GWMS_REL.tar
  # or: git archive $GWMS_REL doc > /tmp/glideinwms-doc.v3_now.tar
  ```
- Make the copy and unpack the files. This requires Kerberos credentials to access fnalu
  ```
  kinit
  export WEB_DIR=/pubhosting/sites/g/glideinwms.fnal.gov/htdocs
  pushd ../distro/$GWMS_REL/
  scp glideinwms-doc.$GWMS_REL.tar fnalu.fnal.gov:
  sleep 5
  ssh fnalu.fnal.gov "rm -r $WEB_DIR/tmp; mkdir -p $WEB_DIR/tmp; ls -al $WEB_DIR/tmp"
  ssh fnalu.fnal.gov "cd $WEB_DIR/tmp && tar xf ~/glideinwms-doc.$GWMS_REL.tar && echo tar_OK && { rm -rf ../doc.${GWMS_REL%_rc*}; mv doc ../doc.${GWMS_REL%_rc*}; }"
  ssh fnalu.fnal.gov "ls -ld $WEB_DIR/doc.${GWMS_REL%_rc*}; ls $WEB_DIR/doc.${GWMS_REL%_rc*}; echo -n "Release in history:"; grep ${GWMS_REL%_rc*} $WEB_DIR/doc.${GWMS_REL%_rc*}/history.html"
  popd
  ```
- Alternatively you can login on fnalu and run locally:
  ```
  scp /tmp/glideinwms-doc.v3_now.tar  fnalu.fnal.gov:
  # And on fnalu (or where the web directory is accessible):
  mkdir /web/sites/glideinwms.fnal.gov/htdocs/tmp
  pushd /web/sites/glideinwms.fnal.gov/htdocs/tmp
  tar xf ~/glideinwms-doc.v3_now.tar
  mv doc ../doc.$GWMS_REL
  cd ..
  rm -rf tmp
  popd
  ```
- Create the required symlinks to the latest docs directory. (Optional for RC)
- Build the API documentation and copy it to the Web area (Optional for RC). 
  This may require EL to find all dependencies, mainly for `m2crypto` (gcc, swig, python3-devel, openssl-devel).
  `tox` can be installed via pip
  ```
  # E.g. From the source directory:
  tox
  pushd doc/api
  tar -czf gwms-api-doc.tgz html
  scp gwms-api-doc.tgz fnalu.fnal.gov:
  # From fnalu.fnal.gov
  cd /web/sites/glideinwms.fnal.gov/htdocs
  tar xzf ~/gwms-api-doc.tgz 
  mv html api.vX_Y_Z
  ```
- Generally, releases are announced when OSG releases are built. Optionally announce the internal release to the following mailing lists saying that the OSG one will follow: glideinwms-stakeholders@fnal.gov, cms-dct-wms@fnal.gov, glideinwms-support@fnal.gov
- If you made any changes to the release manager to accommodate the release, commit those changes as well.
- On GitHub:
  - Verify the issues and close the ones that have been resolved
  - Manage the release in the Projects, close Issues if needed (only for full releases, not release candidates)
  - Make a release for Zenodo (see below)
- To upload the release files to OSG you need an account on the Library host and authentication happens via CILogon
  ```
  pushd ..
  ./glideinwms/build/ReleaseManager/osg-release.sh $GWMS_REL <OSG_user.lastname> https://github.com/$REPO_USER/glideinwms.git
  # Wait to authenticate with the URL and insert PASSWORD (authenticate with the URL again)!
  # copy somewhere the "upstream_src_line" line from the output
  popd
  ```
- The line above will return on stdout the definition of the `upstream_src_line` variable that you'll need below for the OSG release

### Making a GlideinWMS Patch

A patch can solve a problem limited to a ticket or for a specific installation. It allows quicker turnaround than a release.
Anyway, consider making a release whenever possible, it is safer. 
To make a patch follow these steps:
- Solve the problem
- Test the patch starting from a clean release
- Test for compatibility with the std release
- Release the patch (file set or patch file) attaching the files to the ticket or uploading them to the Web site and distributing the link
- The ticket note or a README file should provide clear installation instructions (which files to substitute, how to apply the patch)
- NEVER send files and patches via email (`cr/lf` substitutions or encodings may cause problems)!

## Creating the Glideinwms OSG RPM Release

GlideinWMS RPMs can also be created via the ReleaseManager. These can be used for testing, but the official GlideinWMS RPMs, distributed via Yum, are created and distributed using the OSG tools and the OSG Koji server.
These steps require an internal GlideinWMS release, access to OSG resources, and the installation of the OSG tools.
If you are building a release candidate or a personal release, you 

Make sure all prerequisites are met.

Once you have an internal release, to make an OSG release:
1. Upload to OSG the source tarball using the release manager `osg-release.sh`
1. Build the RPM using OSG tools (this requires a RHEL-based Linux host)

### OSG release pre-requisites
Assure the following before continuing

#### Get Access to the Build System
You can contact the OSG team, osg-software@opensciencegrid.org, to request access to the following systems:
- osg-sw-submit.chtc.wisc.edu (were moria.cs.wisc.edu and library.cs.wisc.edu) and the AFS upstream volume `/p/vdt/public/html/upstream/` mounted via CS.WISC.EDU Kerberos. Or have the OSG software team upload the source tarball for you
- Git access to https://github.com/osg-htc/software-packaging.git
- koji server 

#### Setup the build machine and install osg-build

osg-build can be installed via yum
```
yum --enablerepo=osg-development install osg-build
```
or installing mock, the build tools, and cloning the repo (https://github.com/opensciencegrid/osg-build).

Anyway always verify the OSG instructions for the setup and the release process:
- https://opensciencegrid.github.io/technology/software/development-process/
- https://opensciencegrid.github.io/technology/software/koji-workflow/
- https://opensciencegrid.org/technology/software/rpm-development-guide/
- https://opensciencegrid.github.io/technology/release/release-policy/
- OSG version support policy: https://opensciencegrid.github.io/technology/policy/release-series/ 
- https://opensciencegrid.github.io/technology/release/acceptance-testing/


### Create and upload the GlideinWMS source bundle

```
# TAG=<glideinwms release tag to checkout>
# USERNAME=<username on osg-sw-submit.chtc.wisc.edu to scp files for OSG builds - usually firstname.lastname>
# PRINC=<CS Wisc Kerberos principal - e.g. username@CS.WISC.EDU>
# REPO=<repository to use for the build>  (optional, default: https://github.com/glideinWMS/glideinwms.git - use origin)
# Example: glideinwms/build/ReleaseManager/osg-release.sh $GWMS_REL myfirstname.mylastname myuser 

pushd ..
./glideinwms/build/ReleaseManager/osg-release.sh $GWMS_REL <OSG_user.lastname> https://github.com/$REPO_USER/glideinwms.git

```

### Build Glideinwms RPMS on Koji

NOTE: The previous steps can be executed on any platform with Python and Bash. The following part has to be executed on a RHEL (SL/CentOS/AlmaLinux) machine. You need svn, mock, and osg-build. Mock and the OSG release tools are available only on that platform.

#### Update the spec and upstream files in OSG Git

Checkout the OSG build files from Git:
```
# The checksum was calculated during the OSG upload, see its stdout

export REPO_DIR="$PWD"

pushd ~/prog/repos/git-gwms/vdt/

# Initial setup
git init
git remote add -f origin https://github.com/osg-htc/software-packaging.git
git config core.sparseCheckout true
echo "24-main/glideinwms" >> .git/info/sparse-checkout
echo "25-main/glideinwms" >> .git/info/sparse-checkout
echo "26-main/glideinwms" >> .git/info/sparse-checkout
echo "24-upcoming/glideinwms" >> .git/info/sparse-checkout
echo "25-upcoming/glideinwms" >> .git/info/sparse-checkout
git pull origin main

# For changes
git sparse-checkout add 26-main/glideinwms
# Or edit the .git/info/sparse-checkout and then
git sparse-checkout reapply

git pull origin main

# For production
OSG_BRANCH=main
# For the development releases use:
OSG_BRANCH=upcoming







```

In each of those directories, you will find the build files, in particular: (redhat/branches/25-main/glideinwms) you will find 
- the RPM spec file: `osg/glideinwms.spec`
- other build files and templates in `osg/`
- the source bundle location: `upstream/developer.tarball.source`


Update the spec file (`osg/glideinwms.spec`):
- Compare the current one in OSG Git with the one in the release (glideinwms Git repo, release branch) and merge them, updating the one in OSG Git with the eventual changes from the release
  ```
  # check diff
  opendiff $REPO_DIR/build/packaging/rpm/glideinwms.spec 25-$OSG_BRANCH/glideinwms/osg/glideinwms.spec
  # If convenient, copy
  cp $REPO_DIR/build/packaging/rpm/glideinwms.spec 25-$OSG_BRANCH/glideinwms/osg/glideinwms.spec
  vi 25-$OSG_BRANCH/glideinwms/osg/glideinwms.spec
  # If you need adjustments to the line to add checksum DO:
  vi 25-$OSG_BRANCH/glideinwms/upstream/developer.tarball.source
  ```
- Update the release version and NVRs.
  NVR for final releases start with a non-zero int. Example: v3.10.8-1
  NVR for release candidates (RC) will always start with 0 and use the following format: v3.10.8-0.1.rc1
- Update any patches if needed
- Set the version history `%changelog` at the bottom of the file

Update the sources information, currently `upstream/developer.tarball.source`
- Write the path with the current version (the one used by ReleaseManager for the upload)
- Add the file checksum using the upstream_src_line variable printed by the upload script (the script should print a line like: 
  `upstream_src_line='glideinwms/v3_10_20_rc1/glideinwms.tar.gz sha1sum=d0210519e5ea0dc05af639fbc4f6557ff14191a5'`).
  If you need to retrieve the checksum you can log in to osg-sw-submit.chtc.wisc.edu and run `sha1sum` on the file.
  The file should be also in local: `sha1sum ../../gwms210702/distro/v3_10_20_rc1/glideinWMS_v3_10_20_rc1.tgz`
  ```
  # copy the upstream_src_line variable definition line
  for i in *$OSG_BRANCH; do echo "$upstream_src_line" > "$i"/glideinwms/upstream/developer.tarball.source; done
  ```

# Maybe copy?
cp 25-$OSG_BRANCH/glideinwms/osg/glideinwms.spec 24-$OSG_BRANCH/glideinwms/osg/glideinwms.spec
# only for upcoming
cp 25-$OSG_BRANCH/glideinwms/osg/glideinwms.spec 26-main/glideinwms/osg/glideinwms.spec


Commit the changes to Git
```
git commit -m "GWMS rel $GWMS_REL" -a
git push origin main
```

#### Use osg-build to complete the OSG release

osg-build can be installed via yum (`yum --enablerepo=osg-development install osg-build`) or cloning the repo (https://github.com/opensciencegrid/osg-build), but see the OSG instructions linked above for updated info.

Go to the directory with the build files and update them:
```
cd 24-main_glideinwms
svn update
```
Now you can build locally: 
```
osg-build mock . 
```
Once the above works, you can build in Koji: 
```
osg-build koji --scratch . 
```
This will do a scratch build that will build everything in a test environment but will not consume the tag or push the build into any repository.
You will be able to see the progress and access the build products (RPMs) at https://koji.opensciencegrid.org/koji/

Once this works, you can run a real Koji build:
```
osg-build koji --repo 24-main .
```
This will build for OSG 24, both el9 and el8 architectures. For different build bundles, use the matching repo option, e.g. `--repo=osg-3.6`. The package goes to the osg-minefield (Koji internal) repo and to osg-development and its mirrors.  Someone will eventually need to promote the final releases to osg-testing and finally production.

*Releases promotion must be approved and coordinated by OSG* and is handled by opening a Jira ticket in [OSG-Software](https://opensciencegrid.atlassian.net/jira/software/c/projects/SOFTWARE/issues/?filter=allissues). 
From there the OSG team takes over. 
OSG release procedures are documented [here](https://opensciencegrid.github.io/technology/release/cut-sw-release/).
GlideinWMS developers must follow up and follow instructions until the software is released in the OSG production repository.

