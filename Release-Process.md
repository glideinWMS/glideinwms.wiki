<!-- GlideinWMS Release Process -->

# Making a Glideinwms Release

Releases are products for the GlideinWMS users (Factory and Frontend operators). These are:
- GlideinWMS releases (full releases via RPM and tarball, identified by a unique by a Major.Minor.Patch version number)
- GlideinWMS patches (drop-in replacements or patch files for existing production releases)

## Current WEB Area

Contains documentation releases. It is hosted in Fermilab's central web server, accessible via `fnalu` or mountable by other systems: `/web/sites/glideinwms.fnal.gov/htdocs/`

## Instructions for Releasing

GlideinWMS releases are managed by the `gwms_release_manager` package that is in the source tree under `build/ReleaseManager`. 

`gwms_release_manager` automates the following tasks for you:
- Creates the required checksum files in the `glideinwms/etc` directory
- Strips off the non-essential files and creates 3 release tarballs (factory, frontend, and full GlideinWMS release).
- Anything you want to be automated during the release process should go into the release manager


### Making a GlideinWMS Release

The steps below can be divided in 6 parts:
- Changing the files, including tags a spec files and merging in the release branch Git (mostly by hand, using process_tags)
- Producing the tar ball release using the release manager release.py and tagging the release in the Git repository
- Updating the documentation
- Uploading to OSG the source tarball using the release manager osg-release.sh
- Building the RPM using OSG tools (requires a RHEL based Linux host)
- Communicating the release

More in detail:
- Choose the correct release branch (master, branch_v...)
- Make the changes and test them. E.g. make sure that the branches of the resolved tickets in Redmine have been merged to the release branch
- Update the tags file with the release notes and release version (@glideinwms/doc/tags.txt@)
- Update the documentation pages @glideinwms/doc/download.html@ (including possible links to the release tarballs)
- Update CHANGELOG.md with the release version and date
- Using the GitHub issues and the content of CHANGELOG.md, update the tags in `glideinwms/doc/tags.yaml` and use `process_tags` to update `glideinwms/doc/tags.txt` and `glideinwms/doc/history.html`
  ```
  # edit the tags in YAML format, append at the end even if the order is not important
  vi doc/tags.yaml
  python3 build/py3tools/process_tags yaml2txt doc/tags.yaml doc/tags.txt
  cat doc/tags_old.txt >> doc/tags.txt
  # now you can check tags.txt
  less doc/tags.txt
  # change the history file
  python3 build/py3tools/process_tags yaml2history doc/tags.yaml
  mv doc/history.html.new.html doc/history.html
  ```
- Create the checksum files and release tarballs for your release. Run the command below giving the release version, `--source-dir=<path to glideinwms code>` and `--release-dir=<path to create release related files>`. Release tarballs will be created in &lt;path to create release related files&gt;/v3_6_2/ 
<pre>
# For example for release v3_6_2, off master, run the command below. MAKE SURE TO USE ABSOLUTE PATHS for source and release (or relative to where you are when running the script)
/tmp/release/glideinwms/build/ReleaseManager/release.py \
     --release-version=v3_6_2 \
     --source-dir=/tmp/release/glideinwms \
     --release-dir=/tmp/release/distro
</pre>
* You can check that the changes are in the expected files with @git diff@
* Edit the spec file to add the release notes @vi build/packaging/rpm/glideinwms.spec@
* Commit and push the changes to git including the changes to checksum files in etc directory: <pre>git commit ...
git push ...</pre>
* Tag (annotated) the release in git and push the tag: <pre>git tag ...
git push --tags ...</pre>
* NOTE that both the branch and the tag are pushed to the FNAL repository (to build the RPM the script will clone the FNAL repo)
* Copy the release tarballs to the web area (Central Web Server Hosting Project Space)
<pre>
Final Releases:
# Check https://cd-docdb.fnal.gov:440/cgi-bin/ShowDocument?docid=5374 for Central Web Server Hosting
# There are different ways to access the folder (fnalu, NFS, mounts, ...)
scp files into fnalu.fnal.gov:/web/sites/glideinwms.fnal.gov/htdocs/

Release Candidates:
In 'rc' sub-directory under the above directory (e.g. fnalu.fnal.gov:/web/sites/glideinwms.fnal.gov/htdocs/rc/ )
</pre>
* Check out the doc subdirectory in the web area (Optional for RC). Alternatively, you can create a git archive and copy it to the html directory:
<pre>
git archive --remote=ssh://p-glideinwms@cdcvs.fnal.gov/cvs/projects/glideinwms v3_9_0 doc > /tmp/glideinwms-doc.v3_now.tar
scp /tmp/glideinwms-doc.v3_now.tar  fnalu.fnal.gov:
# And on fnalu (or where the web directory is accessible):
mkdir /web/sites/glideinwms.fnal.gov/htdocs/tmp
pushd /web/sites/glideinwms.fnal.gov/htdocs/tmp
tar xf ~/glideinwms-doc.v3_now.tar
mv doc ../doc.v3_9_0
</pre>
* Create the required symlinks to the latest docs directory. (Optional for RC)
* Build the API documentation and copy it to the Web area (Optional for RC)
<pre># E.g. From the source directory:
tox
pushd doc/api
tar -czf gwms-api-doc.tgz html
scp gwms-api-doc.tgz fnalu.fnal.gov:
# From fnalu.fnal.gov
cd /web/sites/glideinwms.fnal.gov/htdocs
tar xzf ~/gwms-api-doc.tgz 
mv html api.vX_Y_Z
</pre> 
* Upload the source file and create OSG RPMs (step 3 and 4 from the summary - see the next section for instructions)
* Announce the release to following mailing lists: glideinwms-stakeholders, cms-dct-wms@fnal.gov, glideinwms-support@fnal.gov
* If you made any changes to the release manager to accommodate the release, commit those changes.
* On the Redmine Project Page (only for full releases, not release candidates): 
** Close all the issues related to the release. If any issues not resolved/closed assign them to future release.
** Close the Version and set the appropriate release date. (Settings -> Version -> Edit the version)
** Create a new version as required
** Update the Custom queries to use next release version

h3. Making a GlideinWMS Patch

Consider making a release instead. If a patch is made (solve a problem limited ticket or for a specific installation), follow these step:
* Solve the problem
* Test the patch starting from a clean release
* Test for compatibility with the std release
* Release the patch (file set or patch file) attaching them to the ticket or adding them in the Files section of this wiki 
* The ticket note or a README file should provide clear installation instructions (which files to substitute, how to apply the patch)
* NEVER send files and patches via email!

h1. Creating the Glideinwms RPMs

GlideinWMS RPMs are created and distributed using the OSG tools.
These steps are in this separate section because they require access to OSG resources and the installation of the OSG tools.
(it is actually possible to build RPMs w/o OSG tools but OSG is required to distribute them and it is easier to use directly the OSG build system) 

h2. Official OSG Release Site

Always verify official OSG release site for latest information

* https://opensciencegrid.github.io/technology/software/development-process/
* https://opensciencegrid.github.io/technology/software/koji-workflow/
* https://opensciencegrid.org/technology/software/rpm-development-guide/
* https://opensciencegrid.github.io/technology/release/release-policy/
* OSG version support policy: https://opensciencegrid.github.io/technology/policy/release-series/ 
* https://opensciencegrid.github.io/technology/release/acceptance-testing/

Old documents:
* https://www.opensciencegrid.org/bin/view/SoftwareTeam/RPMDevelopmentGuide
* https://www.opensciencegrid.org/bin/view/SoftwareTeam/OSGBuildTools
* https://www.opensciencegrid.org/bin/view/SoftwareTeam/ReleasePolicy


h2. Getting Access to the Build System

Access needed (contact: cat@cs.wisc.edu or osg-software@opensciencegrid.org): 
* moria.cs.wisc.edu (was library.cs.wisc.edu): Or have a OSG software team upload for you
* svn access to vdt.cs.wisc.edu
* koji access (email osg-software)

h2. Creating glideinwms RPM

h3. Create a Tar glideinwms source and upload it to OSG area

<pre>
# TAG=<glideinwms release tag to checkout>
#  USERNAME=<username on moria.cs.wisc.edu to scp files for OSG builds>
# Example: glideinwms/build/ReleaseManager/osg-release.sh  v3_4_1 parag

glideinwms/build/ReleaseManager/osg-release.sh  $TAG $USERNAME
</pre>

h3. Build Glideinwms RPMS

NOTE: The previous steps can be executed on any platform with python and bash. The following part has to be executed on a RHEL (SL/CentOS) machine. Mock and the OSG release tools are available only that platform.

UPDATE

Then checkout OSG svn:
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
