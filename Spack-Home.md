Welcome to the spack wiki! Here you will find some basic usage tips for new spack users, all adapted from [the Spack website.](https://spack.io/)

=Spack=
[https://www.youtube.com/watch?v=4wUqy0ZW3Fk Intro to Spack] is a very good video. You don't need to watch the whole thing because some of it is specific to NMSU, but here are some timestamps:
*0:00-15:49 Introduction (intro to packages and package managers)
*15:49-29:36 Spack on Discovery (not as helpful)
*29:36-45:08 Installing Spack (already done by Brian and Eric)
*45:08-1:40:17 Spack Advanced Usage 
**45:08-50:16: package specs and info
**50:16-53:04: (un)installing packages
**53:04-55:25: creating a custom package repository
**55:25-59:06: creating new or custom packages (for uploading to the Dantas Lab Github)
**59:06-1:02:55: spack environments
**1:02:55-end: Demo

==Installing a new Spack package==
First, make sure the package hasn't already been installed.
<pre>
spack find # Lists all packages already installed
spack find -x # Lists all packages explicitly installed, so won't show all the dependencies
</pre>
Then, make sure the package you want exists on spack already using:
<pre>
spack list
</pre>
This might take a minute to run the first time you run it. Finally, to install your package, run:
<pre>
spack install <package_name>
#--log-file # LOG_FILE
#-j <#>	# spread across # CPUs to speed up install (use the number of CPUs you requested)
</pre>
If you need a specific version, you can use
<pre>
spack versions <package_name>
</pre>

==Creating a new Spack package==
To do any spack work, you should always be in an interactive session within a screen:
<pre>
#Opens a screen called spackworking:
screen -S spackworking
#Requests an interactive session:
srun --mem=8000 --cpus-per-task=4 -J interactive -p interactive --pty /bin/bash -l
</pre>

Then, navigate to the Dantas Lab Github Repo on the cluster
<pre>
cd /ref/gdlab/software/spack-gdlab-repo/packages/
</pre>

To create a new spack package, you'll need to run the following command with the url that you would use to download the source code for the software. The url will look like this: https://github.com/biobakery/phylophlan/archive/refs/tags/3.0.2.tar.gz
<pre>
spack create <url>
</pre>
This will fetch the code, create a package file (package.py), and open the package.py file in vim. You'll have to update all the parts of that file that say FIXME. Will likely need to add in software descriptions, required dependencies, the config arguments needed, and variants. You can usually find the software dependencies on the Github website, like [https://github.com/biobakery/phylophlan/wiki#requirements here (Phylophlan dependencies)]. 

To find the spack name for these dependencies (what to load), you can exit the editor and run
<pre>
#to see if it's already installed:
spack find <name>
#to see if it exists on spack
spack list <name>
</pre>
If the package is on spack but not installed yet, you'll need to run 
<pre>
spack install <package_needed>
</pre>
To install it first. If the package is not on spack at all, you'll need to make a custom package for that dependency before you can make the original package you wanted. If the dependencies say something like Python (version >=3.0), you can indicated the >=3.0 using a colon like this:
<pre>
depends_on('python@3:')
</pre>
Once you think you've updated everything properly, save your changes and then run:
<pre>
spack install <newpackage>
</pre>
This could take 30 seconds to a few minutes. See below for common errors/debugging. If everything runs well, then it's time to test if it works!

To load the package into your interactive session, we first want to make sure the commands exists. Spack writes all of it's commands out in a string, and then runs that string. So first we'll check that the string exists:
<pre>
spack load --sh <package_name>
</pre>
This should produce a lot of text that includes file paths to the dependencies. If this looks right, you can run
<pre>
eval $(spack load --sh <package_name>) 
</pre>
To load the package. Then, find whatever the package command is and see if you can run the help command. This should be on the software Github, and will be something like the following:
<pre>
metaphlan --help
phylophlan.py -h
</pre>
If you see all the options for the software, it's (theoretically) working! If not, try some of the debugging options below. 

Make sure to unload the package when you're done:
<pre>
eval $(spack unload --sh <package_name>) 
</pre>

==Debugging/Common Errors==
Errors during installation:

use_2to3
<pre>
# Error:
error in pysam setup command: use_2to3 is invalid

# Fix: add the following dependency to your package:
depends_on('py-setuptools@:57', type=('build'))
</pre>
Explanation: There is an incompatibility in versions of setuptools 58+. Add the following dependency to your package and it should fix the issue:


AttributeError: 'PyCmseq' object has no attribute 'install'
<pre>
#Error:
==> Error: AttributeError: 'PyCmseq' object has no attribute 'install'

# Fix: update the class in the package to be a Python Package
class PyCmseq(PythonPackage):
</pre>
Explanation: Either you didn't create the spack package with a URL or spack messed up somehow, but likely the package hasn't been recognized as a python package like it needs to be. Go to the package, and update the 'class' line to specify python package like this:


Clingo error, core dump, cores full
<pre>
#Error:
==> Error: py-eggnog-mapper is unsatisfiable, errors are:
  no version satisfies the given constraints

    To see full clingo unsat cores, re-run with `spack --show-cores=full`
    For full, subset-minimal unsat cores, re-run with `spack --show-cores=minimized
    Warning: This may take (up to) hours for some specs


#Fix: un-comment out this line in the package
version('1.0.4', sha256='9d9412b0c58dfaef0d9e3621a0c4b7cd5330dbc1399370d3e69ba03959a26d68')
</pre>
Explanation: When you create a new spack package, this line is often initially commented out. Uncomment it and it should fix the problem.

==Submitting a pull request==
Ideally, eventually all of our custom Spack packages will be pulled in by spack/spack so they maintain them and we no longer have to. This process will submit our custom packages to them so they can be included in the next spack release. <strong> Don't do this with a package until you know it builds. </strong>

The way this works is we have to submit a request that they pull in new files from us to keep. We have to copy their directory, add our files, and then send the whole directory back to them and ask them to accept the changes (the new packages). It's best to do this one package at a time, although if packages are dependent on each other they may make exceptions. Luke forked the Dantaslab/spack/ branch from spack/spack, which basically means he made a perfect copy to store on our Github that we can regularly update to match spack/spack. 

<strong>1. Fetch and merge</strong>

On the Dantas Lab Github, go to Dantaslab/spack and make sure you're on the development branch (this is the default), and click fetch and merge. This will update the branch to match spack/spack. If both us and spack changed something there will be an error, because it will say we are 1 update ahead. 

<strong>2. Updated the cluster branch</strong>

Now that we've updated Dantaslab/spack on github, we need to update it on the cluster to. On the cluster, make a screen and then start an interactive session.
<pre>
cd /ref/gdlab/software/spack-gdlab-dev/ #Navigate to /ref/gdlab/software/spack-gdlab-dev/
git status #tells you what branch you’re one, and if you’re up to date with the cluster
git pull # pulls down the changes from the remote repository (the Dantas Lab github)

# Always do these before making a new branch!
</pre>

<strong>3. Make a new branch on the cluster.</strong>
<pre>
git branch package/<package_name> #Nothing should visibly happen, you made the branch but you’re not on it yet
git checkout package/<package_name> #moves yourself into the new branch 
</pre>

<strong>4. Create the new package.</strong>

Once you're on the new branch, you can create the new package in ./var/spack/repos/builtin/packages using <pre>spack create</pre> or just by copying the package from the spack-gdlab-repo, whatever works for you. 

<strong>5. Make sure package has appropriate style requirements. </strong>

Spack has very specific style requirements because it automatically checks these. You can check previously pushed packages for style help, but here is a list as well. 
*Lines can’t be longer than 80 characters, need to make new lines
*lines can’t end in black spaces
*urls and hashes can be longer than 80 characters
*remove all fixmes
*remove boilerplate lingo
*make sure package was created with most recent version of spack
*from spack.package import * #at the top
*make sure copyright year is 2022 (or current year)
*exactly 1 blank newline between sections, except 2 blank lines after spack.package import line
*if you don't make changes to the build arguments, remove that entirely

<strong>6. Commit the package</strong>

This will push your new package from the git on the cluster to the Dantaslab github and submit a pull request to spack/spack to look at your package.  <strong>Don't do this with a package until you know it builds.</strong>
<pre>
cd /spack-gdlab-dev #Make sure you're in the right directory
git add --all  #any file I change I want to save, this is called 'staging' it. Now you need to commit that save
git commit -m “<package_name>: new package” #will tell you what you changed. You should recognize everything you made, make sure you’re on the right branch and pulled down the most recent version. Name this whatever the new package should be called with the :new package.
git push origin package/<package_name> --set-upstream # this pushes the branch we have to our Github, and --set-upstream creates a pull request to send to spack/spack, but you still have to go actually submit it. Follow the link provided on a browser. Can leave a comment if you want. Will run a bunch of auto checks.
git checkout develop #Leave the new branch and go back to the development branch
</pre>

<strong>7. Submitting new commits to address spack/spack concerns</strong>

Once the spack/spack people get a change to look at your pull request, they may want some changes made. Now, you can easily step back into the branch from an interactive screen:
<pre>
git checkout package/<package_name> #Get back into the branch you made before
./bin/spack edit <package_name>/package.py #if you want to edit using vim, can also use nano

git commit -m “<package_name>: bug fix” #name this something short but descriptive
git push origin package/<package_name> --set-upstream # don’t need to follow a link and confirm, it’ll automatically go to the same pull request
</pre>

==Misc Spack things==
===Files in /ref/gdlab/software/===
*spack: points to the current installation of spack
**.gitignore: a file listing all of the files we don't want to regularly update when we sync with Github. This is a boilerplate doc that will ignore all caches and unimportant/temporary files.
**/var/spack/repos/builtin/packages: stores all of the packages installed directly from spack 
*spack-0.17.2: spack v 0.17.2
*spack-0.18.0: spack v 0.18.0
*spack-gdlab-dev: spack development branch for the Dantas Lab
**.gitignore: a file listing all of the files we don't want to regularly update when we sync with Github. This is a boilerplate doc that will ignore all caches and unimportant/temporary files.
*spack-gdlab-repo: spack repository for the Dantas Lab, where custom/new packages go for lab use
*spack-repo: a copy of Brian and Eric's spack repository

===Setting up the Dantas Lab Spack Github Repo===
<strong>Only needed to be done once by cluster czar! This is just information for the future.</strong>

First, set up the new repo on Github. You'll need to have Dantas Lab user permissions.

Then, set up an SSH key so you can access Github from the cluster. In the terminal, run: 
<pre>
ssh-keygen -t ed25519 -C 
</pre>
And follow the directions to set up your key. I set my password to mdrbugs1, choose something easy to remember. The take your key and register it on your Github in Profile->Settings->SSH and GPG Keys->New SSH Key.

Then, navigate to the new software storage area and clone in the repo.
<pre>
cd /ref/gdlab/software/
git clone git@github.com:dantaslab/spack-gdlab-repo.git
</pre>
In the future, to pull updates you will run:
<pre>
git pull git@github.com:dantaslab/spack-gdlab-repo.git
</pre>
Now we can add anything new we've made (new spack packages) to the repo (even if they're in the directory, they're not 'added' yet) and commit those new packages to a future push.
<pre>
# Go into the directory
cd spack-gdlab-repo/
# Adds everything in the directory to the repo
git add .
# Commits everything that's been added to a future push
git commit -m "<push_name>"
# Push the new files to the Github. Here, origin is the remote name and master is the branch name. If we add more branches these could change, but they're probably going to stay the same.
git push -u origin master
</pre>

Finally, we'll need to add this repo as a spack repo. This has not been done yet as of 5/18/22 because we are waiting for Spack v18 to be released.
<pre>
spack repo add --scope site /ref/gdlab/software/spack-gdlab-repo/
</pre>

===Creating a new spack repo===
If you haven't already made a repo on Github and pulled it to the cluster, this will create a repository (basically a directory) and add some basic files to it (a .yaml and a packages directory).
<pre>
spack repo create <repo_name>
</pre>
If the repo already exists on Github and you need to pull it to the cluster, you can clone the repo using:
<pre>
git clone <git@github.com:<user>/<repo_name>.git>
</pre>
Then, you'll need to add that repository to spack, so when you run spack commands it knows to look in that repository too. If your directory was already created, this is the only command you'll need to run.
<pre>
spack repo add <repo_name>
</pre>
Once added, this will add this repository to 
<pre>
$SPACK_ROOT/var/repos.yaml
</pre>
When spack searches for a package, it will search these repos in order until it finds the package. The default repository for packages is
<pre>
$SPACK_ROOT/var/spack/repos/builtin
</pre>
