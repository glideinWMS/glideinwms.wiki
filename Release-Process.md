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
1. Updating the documentation
1. Announcing the release

More in detail:
- Choose the correct release branch (master, branch_v...) and change to a new release-making branch:
  ```
  git checkout -b release_v3_9_6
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
  # For example for release v3_9_6, off master, run the command below. 
  # MAKE SURE TO USE ABSOLUTE PATHS for source and release (or relative to where you are when running the script)
  /tmp/release/glideinwms/build/ReleaseManager/release.py \
     --release-version=v3_9_6 \
     --source-dir=/tmp/release/glideinwms \
     --release-dir=/tmp/release/distro
  ```
- You can check that the changes are in the expected files with `git diff`
- Edit the spec file to add the release notes `vi build/packaging/rpm/glideinwms.spec`
- Commit and push the changes to git including the changes to checksum files in the `etc` directory:
  ```
  git commit ...
  git push origin release_v3_9_6
  ```
- Open the PR to merge the release changes. Remember that a merge (no rebase or squash) is needed to preserve the tag
- Tag (annotated tag) the release in git and push the tag: 
  ```
  git tag -a $GWMS_REL -m "Glideinwms $GWMS_REL"
  # push the release tag to both your repo and the GlidienWMS one
  git push origin $GWMS_REL
  git push upstream $GWMS_REL
  ```
- NOTE: make sure that both the branch and the tag are pushed to the GitHub repository (to build the RPM, the script will clone the GitHub repo)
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
- Build the API documentation and copy it to the Web area (Optional for RC)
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
- Upload the source file and create OSG RPMs (step 3 and 4 from the summary - see the next section for instructions)
- Announce the release to the following mailing lists: glideinwms-stakeholders@fnal.gov, cms-dct-wms@fnal.gov, glideinwms-support@fnal.gov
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

#### Setup the osg-build 

Always verify the official OSG release site for the latest information:
- https://opensciencegrid.github.io/technology/software/development-process/
- https://opensciencegrid.github.io/technology/software/koji-workflow/
- https://opensciencegrid.org/technology/software/rpm-development-guide/
- https://opensciencegrid.github.io/technology/release/release-policy/
- OSG version support policy: https://opensciencegrid.github.io/technology/policy/release-series/ 
- https://opensciencegrid.github.io/technology/release/acceptance-testing/

Old documents:
- https://www.opensciencegrid.org/bin/view/SoftwareTeam/RPMDevelopmentGuide
- https://www.opensciencegrid.org/bin/view/SoftwareTeam/OSGBuildTools
- https://www.opensciencegrid.org/bin/view/SoftwareTeam/ReleasePolicy


#### Get Access to the Build System

You can contact the OSG team, osg-software@opensciencegrid.org, to request access to the following systems:
- moria.cs.wisc.edu (was library.cs.wisc.edu). Or have the OSG software team upload for you
- svn access to vdt.cs.wisc.edu
- koji server 

### Create and upload the GlideinWMS source bundle

```
# TAG=<glideinwms release tag to checkout>
# USERNAME=<username on moria.cs.wisc.edu to scp files for OSG builds>
# Example: glideinwms/build/ReleaseManager/osg-release.sh  v3_4_1 myuser

glideinwms/build/ReleaseManager/osg-release.sh  $TAG $USERNAME
```

### Build Glideinwms RPMS on Koji

NOTE: The previous steps can be executed on any platform with Python and bash. The following part has to be executed on a RHEL (SL/CentOS) machine. Mock and the OSG release tools are available only on that platform.

UPDATE

Checkout the OSG build files from svn:
```
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/osg-3.6/glideinwms/
# Or, if you prefer all the build files (for all OSG 3.6 packages)
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/osg-3.6
# In the same tree you can find also previous OSG releases and other repositories like osg upcoming and contrib
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/osg-3.5
```
<pre>
svn co https://vdt.cs.wisc.edu/svn/native/
</pre>
Or if you want just glideinwms: 
<pre>
https://vdt.cs.wisc.edu/svn/native/redhat/trunk/glideinwms/
</pre>

In the above directory (redhat/trunk/glideinwms) you will find osg/glideinwms.spec.
This is an rpm spec file that you will use to build glideinwms
*NOTE*: trunk is used for OSG (and GWMS) production releases. Other OSG versions have separate branches, e.g. *GWMS development* uses OSG *upcoming*: https://vdt.cs.wisc.edu/svn/native/redhat/branches/upcoming/glideinwms/

```
osg/glideinwms.spec
------------------
Update the release version and NVRs.
NVR for final releases start with non zero int. Example: v3.2.12-1
NVR for RC will always start with 0 with following format: v3.2.12-0.1.rc1
 
Update any patches and set the version history changelog at the bottom of the

upstream/developer.tarball.source
-----------------------------

Update the location of tarball in upstream/developer.tarball.source  and commit it.
```
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/osg-3.5/glideinwms/
svn co https://vdt.cs.wisc.edu/svn/native/redhat/branches/osg-3.6/glideinwms/

svn update
 opendiff osg/glideinwms.spec ../../release/glideinwms/build/packaging/rpm/glideinwms.spec
cp ../osg_3_5-glideinwms/osg/glideinwms.spec osg/glideinwms.spec
vi
vi upstream/developer.tarball.source
svn ci -m 'GWMS rel $GWMS_REL osg3.6'

sha1sum ../../gwms210702/distro/v3_9_6_rc1/glideinWMS_v3_9_6_rc1.tgz


Once you have a working build box (see https://opensciencegrid.github.io/technology/software/osg-build-tools/)
you can use osg-build:
```
[root@client ~]# yum --enablerepo=osg-development install osg-build
```
For example, running in the glideinwms directory locally: 
```
osg-build mock . 
```
Once the above works, you can build to koji and to the repositories: 
```
osg-build koji --scratch . 
```

This will do a scratch build that will build everything in a test environment, but will not push it into any repositories.
You will be able to see the progress at https://koji.opensciencegrid.org/koji/

Once this works, you can run a real koji build:
```
osg-build koji . 
```
This will build to osg-development.  You will eventually need to promote to osg-testing (v3.2.X) or osg-contrib(v3.3.X).  

### Promoting and Releasing the Glideinwms RPMS

NOTE: The following steps are only for final releases, not for Release Candidates. 

*Final Releases promotion must be approved and coordinated by OSG*. OSG release procedures are documented at https://opensciencegrid.github.io/technology/release/cut-sw-release/.
Any promotion must be approved and coordinated with OSG, Brain Lin (formerly Tim Cartwright). There are acceptance tests to pass and approvals from release coordinators. Sometime OSG personnel will do the promotion. Sometimes changes are requested. GlideinWMS developers must follow-up and follow instructions until the software is released.

Use the following commands only with OSG permission. Package promotion:
```
osg-promote glideinwms
```

If it is not the main OSG release version, the version number has to be specified:
```
osg-promote -r 3.3-testing glideinwms
```

(or you can run the koji commands manually):
```
koji tag-pkg el6-osg-testing glideinwms-3.2.22-2.osg.el6
koji tag-pkg el6-osg-contrib glideinwms-3.3.3-0pre2.osg.el6
```
