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

We assume also that the developer has access to the GlideinWMS Web area in Fermilab's central web server (`/web/sites/glideinwms.fnal.gov/htdocs/`). This is used to host the main and API documentation, bigfiles, and former tarball releases. It is accessible via `fnalu` or mountable by other systems.

To complete an OSG release the developer must also have access to:
- the OSG Koji server to issue the release commands: https://osg-htc.org/technology/software/koji-workflow/
- the OSG library server (`moria.cs.wisc.edu`) to upload the source tarballs
- the OSG svn repository to update and download the build files (https://vdt.cs.wisc.edu/svn/native/redhat/branches/)


## Release manager

GlideinWMS releases are managed by the `ReleaseManager` package that is in the source tree under `build/ReleaseManager`. 

`ReleaseManager` automates the following tasks for you:
- Creates the required checksum files in the `glideinwms/etc` directory
- Strips off the non-essential files and creates 3 release tarballs (factory, frontend, and full GlideinWMS release).
- Anything you want to be automated during the release process should go into the release manager

## bigfiles
GlideinWMS uses an extension to handle big binary files that should not be hosted in Git (or on GitHub).
Be aware of the `bigfiles` commands.


# Making a Glideinwms Release

Releases are products for the GlideinWMS users (Factory and Frontend operators). These are:
- GlideinWMS (internal) releases (full releases via RPM, identified by a unique by a Major.Minor.Patch version number)
- GlideinWMS patches (drop-in replacements or patch files for existing production releases)
- OSG releases of GlideinWMS (built and hosted on the OSG Koji server)

To releare GlideinWMS you have to:
- first make an internal release
- then make the OSG release
- Remember to announce the releases

## Making a GlideinWMS (Internal) Release

The steps below can be divided into 4 parts:

1. Changing the files, including tags and spec files and merging in the release branch Git (mostly by hand, using process_tags)
1. Producing the source tarball and tarball release (unused) using the release manager `release.py` and tagging the release in the Git repository
1. Updating the documentation (Web site and API documentation)
1. Announcing the release

More in detail:
- Set a veriable w/ the release name for convenience:
  ```
  export GWMS_REL=v3_9_6_rc2
  ```
- Choose the correct release branch (master, branch_v...) and change to a new release-making branch:
  ```
  git checkout master  # or branch_v... 
  git checkout -b release_$GWMS_REL
  ```
- Make the changes and test them. E.g. make sure that the branches of the resolved tickets in Redmine have been merged to the release branch
- Update the documentation pages `glideinwms/doc/download.html` if needed (there are no more links to the release tarballs)
- Update `CHANGELOG.md` with the release version and date
- Using the GitHub issues and the content of `CHANGELOG.md`, update the tags in `glideinwms/doc/tags.yaml` and use `process_tags` to update `glideinwms/doc/tags.txt` and `glideinwms/doc/history.html`
  ```
  # edit the tags in YAML format, append at the end even if the order is not important
  # PyYAML must be installed
  vi doc/tags.yaml
  python3 build/ReleaseManager/process_tags yaml2txt doc/tags.yaml doc/tags.txt
  cat doc/tags_old.txt >> doc/tags.txt
  # now you can check tags.txt
  less doc/tags.txt
  # change the history file
  python3 build/ReleaseManager/process_tags yaml2history doc/tags.yaml
  mv doc/history.html.new.html doc/history.html
  ```
- Synchronize the big binary files:
  ```
  ./build/bigfiles/bigfiles.sh -pr
  ```
- Create the checksum files and release tarballs for your release. Run the command below giving the release version, `--source-dir=<path to glideinwms code>` and `--release-dir=<path to create release related files>`. E.g. for rlease 3.9.6, release tarballs will be created in `<path to create release related files>/v3_9_6/`
  ```
  # For example for release $GWMS_REL, off master, run the command below. 
  # MAKE SURE TO USE ABSOLUTE PATHS for source and release (or relative to the run directory - aka the root dir of the repo)
  /tmp/release/glideinwms/build/ReleaseManager/release.py \
     --release-version=$GWMS_REL \
     --source-dir=/tmp/release/glideinwms \
     --release-dir=/tmp/release/distro
  ```
- You can check that the changes are in the expected files with `git diff`
- Edit the spec file to add the release notes `vi build/packaging/rpm/glideinwms.spec`
- Commit and push the changes to git including the changes to checksum files in the `etc` directory:
  ```
  git status
  git commit -m "Ready for release $GWMS_REL" build/packaging/rpm/glideinwms.spec ...
  git push origin release_$GWMS_REL
  ```
- Open the PR to merge the release changes. Remember that a merge (no rebase or squash) is needed to preserve the tag
- Tag (annotated tag) the release in git and push the tag: 
  ```
  git tag -a $GWMS_REL -m "Glideinwms $GWMS_REL"
  # push the release tag to both your repo and the GlidienWMS one
  git push origin $GWMS_REL
  git push upstream $GWMS_REL  # This is important for main releases, optional for RCs
  ```
- NOTE: make sure that both the branch and the tag are pushed to the GitHub repository you use to build (to build the RPM, the script will clone the GitHub repo)
- Old release tarballs are in the web area (Central Web Server Hosting Project Space, `/web/sites/glideinwms.fnal.gov/htdocs/[rc/]`). Will need to be purged at some point.
- Check out the doc subdirectory in the web area (Optional for RC). Alternatively, you can create a git archive and copy it to the html directory:
  ```
  # Until GitHub fixes its bug w/ git archive the remote archive cannot be used, only local
  # git archive --remote=https://github.com/glideinWMS/glideinwms.git v3_9_6_rc1 doc > /tmp/glideinwms-doc.v3_now.tar
  git archive v3_9_6_rc1 doc > /tmp/glideinwms-doc.v3_now.tar
  scp /tmp/glideinwms-doc.v3_now.tar  fnalu.fnal.gov:
  # And on fnalu (or where the web directory is accessible):
  mkdir /web/sites/glideinwms.fnal.gov/htdocs/tmp
  pushd /web/sites/glideinwms.fnal.gov/htdocs/tmp
  tar xf ~/glideinwms-doc.v3_now.tar
  mv doc ../doc.v3_9_6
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
- If you made any changes to the release manager to accommodate the release, commit those changes.
- On GitHub:
  - Verify the issues and close the ones that have been resolved
  - Make a release for Zenodo (see below)
- On the Redmine Project Page (only for full releases, not release candidates): 
  - Close all the issues related to the release. If any issues not resolved/closed assign them to future release.
  - Close the Version and set the appropriate release date. (Settings -> Version -> Edit the version)
  - Create a new version as required
  - Update the Custom queries to use the next release version

### Making a GlideinWMS Patch

A patch can solve a problem limited to a ticket or for a specific installation. It allows quicker turnaround than a release.
Anyway consider making a release whenever possible, it is safer. 
To make a patch follow these steps:
- Solve the problem
- Test the patch starting from a clean release
- Test for compatibility with the std release
- Release the patch (file set or patch file) attaching the files to the ticket or uploading them to the Web site and distributing the link
- The ticket note or a README file should provide clear installation instructions (which files to substitute, how to apply the patch)
- NEVER send files and patches via email (`cr/lf` substitutions or encodings may cause problems)!

## Creating the Glideinwms OSG RPM Release

GlideinWMS RPMs can be created also via the ReleaseManager. These can be used for testing, but the official GlideinWMS RPMs, distributed via Yum, are created and distributed using the OSG tools and the OSG Koji server.
These steps require an internal GlideinWMS release and require access to OSG resources and the installation of the OSG tools.

Make sure all prerequisites are met.

Once you have an internal release, to make an OSG release:
1. Uploading to OSG the source tarball using the release manager `osg-release.sh`
1. Building the RPM using OSG tools (this requires a RHEL-based Linux host)

### OSG release pre-requisites
Assure the following before continuing

#### Get Access to the Build System
You can contact the OSG team, osg-software@opensciencegrid.org, to request access to the following systems:
- moria.cs.wisc.edu (was library.cs.wisc.edu). Or have the OSG software team upload for you
- svn access to vdt.cs.wisc.edu
- koji server 

#### Setup the build machine and install osg-build

osg-build can be installed via yum
```
yum --enablerepo=osg-development install osg-build
```
or installing mock, the build tools, and cloning the repo (https://github.com/opensciencegrid/osg-build).

Anyway always verify the OSG instruction for the setup and the release process:
- https://opensciencegrid.github.io/technology/software/development-process/
- https://opensciencegrid.github.io/technology/software/koji-workflow/
- https://opensciencegrid.org/technology/software/rpm-development-guide/
- https://opensciencegrid.github.io/technology/release/release-policy/
- OSG version support policy: https://opensciencegrid.github.io/technology/policy/release-series/ 
- https://opensciencegrid.github.io/technology/release/acceptance-testing/


### Create and upload the GlideinWMS source bundle

```
# TAG=<glideinwms release tag to checkout>
# USERNAME=<username on moria.cs.wisc.edu to scp files for OSG builds>
# REPO=<repository to use for the build>  (optional, default: https://github.com/glideinWMS/glideinwms.git)
# Example: glideinwms/build/ReleaseManager/osg-release.sh $GWMS_REL myuser 

glideinwms/build/ReleaseManager/osg-release.sh  $TAG $USERNAME
```

### Build Glideinwms RPMS on Koji

NOTE: The previous steps can be executed on any platform with Python and bash. The following part has to be executed on a RHEL (SL/CentOS) machine. Mock and the OSG release tools are available only on that platform.

Checkout the OSG build files from svn:
```
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/osg-3.6/glideinwms/
# Or, if you prefer all the build files (for all OSG 3.6 packages)
mkdir osg36-glideinwms && cd osg36-glideinwms
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/osg-3.6
# In the same tree you can find also previous OSG releases and other repositories like osg upcoming and contrib, e.g.:
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/osg-3.5
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/3.6-upcoming
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/osg-3.6-contrib
# Update if you have already the repo
cd location
svn update
```

In each of those directories you will find the build files, in particular: (redhat/trunk/glideinwms) you will find 
- the RPM spec file: `osg/glideinwms.spec`
- other build files and templates in `osg/`
- the source bundle location: `upstream/developer.tarball.source`


Update the spec file (`osg/glideinwms.spec`):
- Compare the current one in svn with the one in the release and merge them
  ```
  opendiff osg/glideinwms.spec ../../release/glideinwms/build/packaging/rpm/glideinwms.spec
  cp ...
  vi osg/glideinwms.spec
  ```
- Update the release version and NVRs.
  NVR for final releases start with a non-zero int. Example: v3.2.12-1
  NVR for release candidates (RC) will always start with 0 and use the following format: v3.2.12-0.1.rc1
- Update any patches if needed
- Set the version history `%changelog` at the bottom of the file

Update the sources information, currently `upstream/developer.tarball.source`
- Write the path with the current version (the one used by ReleaseManager for the upload)
- Add the file checksum (printed by the upload script)
  If you need to retrieve the checksum you can login to moria and run `sha1sum` on the file
  The file should be also in local: `sha1sum ../../gwms210702/distro/v3_9_6_rc1/glideinWMS_v3_9_6_rc1.tgz`

Commit the changes to svn
```
svn ci -m "GlideinWMS $GWMS_REL OSG 3.6"
```

osg-build can be installed via yum (`yum --enablerepo=osg-development install osg-build`) or cloning the repo (https://github.com/opensciencegrid/osg-build), but see the OSG instructions linked above for updated info.

Go to the directory with the build files and update them:
```
cd osg36-glideinwms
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
This will do a scratch build that will build everything in a test environment but will not consume the tag or push it into any repository.
You will be able to see the progress at https://koji.opensciencegrid.org/koji/

Once this works, you can run a real Koji build:
```
osg-build koji --repo=osg-3.6 . 
```
This will build for OSG 3.6, both el7 and el8 architectures. For different build bundles, use the matching repo option, e.g. `--repo=osg-3.5`. The package goes to the osg-minefield (Koji internal) repo and to osg-development.  Someone will eventually need to promote the final releases to osg-testing and finally production.

*Releases promotion must be approved and coordinated by OSG* and is handled by opening a Jira ticket in [OSG-Software](https://opensciencegrid.atlassian.net/jira/software/c/projects/SOFTWARE/issues/?filter=allissues). 
From there the OSG team takes over. 
OSG release procedures are documented [here](https://opensciencegrid.github.io/technology/release/cut-sw-release/).
GlideinWMS developers must follow up and follow instructions until the software is released.

