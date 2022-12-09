**Note:** this guide is mostly for cluster czars or others who are interested in wading into the nitty-gritty of how spack works. It assumes that you have some working knowledge of python and linux, and are generally familiar with what a compiler is. For more detailed notes, check the [official spack docs](https://spack-tutorial.readthedocs.io/en/latest/tutorial_packaging.html#) and [advanced packaging guide](https://spack-tutorial.readthedocs.io/en/latest/tutorial_advanced_packaging.html).

# General structure of a spack package

Spack packages are installation scripts, which are essentially recipes for building software. They define properties and behavior of the build, such as:

* where to download the software
* its dependencies
* build options
* compiler settings

Because spack supports a multitude of build systems, every package is going to look a little different and may be simple or very complicated. Most of the stuff that we use is pretty simple, and doesn't need much modification beyond adding dependencies.

## Example package

Let's look at a very simple package:

```
# Copyright 2013-2022 Lawrence Livermore National Security, LLC and other
# Spack Project Developers. See the top-level COPYRIGHT file for details.
#
# SPDX-License-Identifier: (Apache-2.0 OR MIT)


from spack.package import *


class PyNcbiGenomeDownload(PythonPackage):
    """Scripts to download genomes from the NCBI FTP servers"""

    homepage = "https://github.com/kblin/ncbi-genome-download/"
    pypi = "ncbi-genome-download/ncbi-genome-download-0.3.1.tar.gz"

    version("0.3.1", sha256="74675e94f184b8d80429641b27ed6d46ed81028d95156337de6d09f8dd739c6e")

    depends_on("py-setuptools", type="build")
    depends_on("py-appdirs", type=("build", "run"))
    depends_on("py-requests@2.4.3:", type=("build", "run"))
    depends_on("py-tqdm", type=("build", "run"))
```

The `package.py` includes a short description, a link to the website, and since it's a python package the location at PyPI where the source code is hosted. For each available version, there will be a sha256 hash for the downloaded archive (spack will automatically check this before install). Below is listed all the dependencies for `py-ncbi-genome-download`, but you'll notice that python is not one of them. This is because spack assumes that any `PythonPackage` needs a python/pip/wheel dependency. Spack is smart and will make certain assumptions about the software based on its build system.

## Dependencies and conflicts

Spack uses the `depends_on` directive to specify dependencies, which tells Spack that it must ensure these packages are installed before it can build this package. The dependency must be the same name as what spack knows it as (eg. metaphlan is called "py-metaphlan"):

```
depends_on("py-tqdm")
```

You can also specify version restrictions. The following tells spack that this package requires hmmer verion >=3.3.2

```
depends_on("hmmer@3.3.2:")
```

You can also specify conditional dependencies by passing any part of the spec to `when`. The following 2 lines tell spack that pilon is only a dependency when installing version <= 0.4.9, and mpi is a dependency when installing the mpi variant. You can also pass things like platform, OS, and compiler. 

```
depends_on("pilon", when="@:0.4.9")
depends_on("mpi", when="+mpi")
```

Spack uses the `conflicts` directive to specify conflicts, which tells spack that this package is incompatible with certain specs. For example, this tells spack that this package will not work at all on ARM CPUs (like Apple Silicon)

```
conflicts("target=aarch64:", msg="infernal is only available for x86_64 and PowerPC")
```

Like `depends_on`, you can also specify any part of the spec (e.g. version, compiler, OS) using the `when` argument

```
conflicts("cuda@:.6", when="@:1.0 +cuda")
```

## Other parts

There is a LOT you can modify in the `package.py`. You can patch files, set environmental variables, override the install process, add compiler arguments, and much more. For information on this, check out the official spack docs.

# Updating an existing package

If a spack package already exists, but it out-of-date, the simplest addition is adding a new version. To do this, all you need to do is add the new version number (newer versions go at the top of the list) and sha256sum for the archive

```
...
16 +   version("1.2.1", sha256="33907aa7bbf029f8345e33df80d5c89b7a719041f55ece4f7470cd061c8eff76")
17     version("1.0.13", sha256="ffb7e4966c0fac07c7e6e7db6f6eb5b48587fa83987f8a68efbaff2afb7da82e")
18     version("1.0.11", sha256="e475d9817d12fa771dbccc80f47758b742fc67c25261dc8ca0c0dc898c2a5190")
...
```

You might need to also update the dependencies, which should be listed on the software's website

# Creating a new package

If the software you want is not available on the spack repo, you can create a spack package if the source code or binaries exist somewhere online (usually github or PyPI).

## Basics

First, start an interactive session, since you shouldn't do spack work on the login server. You'll also need the URL for the source code. One github, this is usually under "Releases" and on PyPI it's under "Download files". Once you have the URL for the `.tar.gz` archive, the command to make a new spack package is `spack create`. Spack will automatically fetch the software, calculate the hashsum, and make a best guess as to the type of build system (python, autotools, cmake, etc.). Based on this information, spack will create a package template with a lot of boilerplate code filled in for you.

```
% spack create https://github.com/biobakery/MetaPhlAn/archive/refs/tags/4.0.3.tar.gz           
==> This looks like a URL for MetaPhlAn
==> Found 1 version of metaphlan:
  
  4.0.3  https://github.com/biobakery/MetaPhlAn/archive/refs/tags/4.0.3.tar.gz

==> Fetching https://github.com/biobakery/MetaPhlAn/archive/refs/tags/4.0.3.tar.gz
==> This package looks like it uses the python build system
==> Changing package name from metaphlan to py-metaphlan
==> Created template for py-metaphlan package
```

This will create and open the `package.py` in your default text editor. Spack will automatically add most of the necessary parts, but you'll need to manually add any dependencies or variants. It will also mark lines that you may need to edit by marking them with a `FIXME` flag. Once you're done, you can save and exit. If you need to edit the `package.py` again, you can directly open it in vim/nano or use the `spack edit <package_name>` command.

UPDATED ABOVE

Once you think you've updated everything properly, save your changes and then run:
```
spack install <newpackage>
```
This could take 30 seconds to a few minutes. See below for common errors/debugging. If everything runs well, then it's time to test if it works!

To load the package into your interactive session, we first want to make sure the commands exists. Spack writes all of it's commands out in a string, and then runs that string. So first we'll check that the string exists:
```
spack load --sh <package_name>
```
This should produce a lot of text that includes file paths to the dependencies. If this looks right, you can run
```
eval $(spack load --sh <package_name>) 
```
To load the package. Then, find whatever the package command is and see if you can run the help command. This should be on the software Github, and will be something like the following:
```
metaphlan --help
phylophlan.py -h
```
If you see all the options for the software, it's (theoretically) working! If not, try some of the debugging options below. 

Make sure to unload the package when you're done:
```
eval $(spack unload --sh <package_name>) 
```

## Debugging/Common Errors
Errors during installation:

use_2to3
```
# Error:
error in pysam setup command: use_2to3 is invalid

# Fix: add the following dependency to your package:
depends_on('py-setuptools@:57', type=('build'))
```
Explanation: There is an incompatibility in versions of setuptools 58+. Add the following dependency to your package and it should fix the issue:


AttributeError: 'PyCmseq' object has no attribute 'install'
```
#Error:
==> Error: AttributeError: 'PyCmseq' object has no attribute 'install'

# Fix: update the class in the package to be a Python Package
class PyCmseq(PythonPackage):
```
Explanation: Either you didn't create the spack package with a URL or spack messed up somehow, but likely the package hasn't been recognized as a python package like it needs to be. Go to the package, and update the 'class' line to specify python package like this:


Clingo error, core dump, cores full
```
#Error:
==> Error: py-eggnog-mapper is unsatisfiable, errors are:
  no version satisfies the given constraints

    To see full clingo unsat cores, re-run with `spack --show-cores=full`
    For full, subset-minimal unsat cores, re-run with `spack --show-cores=minimized
    Warning: This may take (up to) hours for some specs


#Fix: un-comment out this line in the package
version('1.0.4', sha256='9d9412b0c58dfaef0d9e3621a0c4b7cd5330dbc1399370d3e69ba03959a26d68')
```
Explanation: When you create a new spack package, this line is often initially commented out. Uncomment it and it should fix the problem.

==Submitting a pull request==
Ideally, eventually all of our custom Spack packages will be pulled in by spack/spack so they maintain them and we no longer have to. This process will submit our custom packages to them so they can be included in the next spack release. <strong> Don't do this with a package until you know it builds. </strong>

The way this works is we have to submit a request that they pull in new files from us to keep. We have to copy their directory, add our files, and then send the whole directory back to them and ask them to accept the changes (the new packages). It's best to do this one package at a time, although if packages are dependent on each other they may make exceptions. Luke forked the Dantaslab/spack/ branch from spack/spack, which basically means he made a perfect copy to store on our Github that we can regularly update to match spack/spack. 

<strong>1. Fetch and merge</strong>

On the Dantas Lab Github, go to Dantaslab/spack and make sure you're on the development branch (this is the default), and click fetch and merge. This will update the branch to match spack/spack. If both us and spack changed something there will be an error, because it will say we are 1 update ahead. 

<strong>2. Updated the cluster branch</strong>

Now that we've updated Dantaslab/spack on github, we need to update it on the cluster to. On the cluster, make a screen and then start an interactive session.
```
cd /ref/gdlab/software/spack-gdlab-dev/ #Navigate to /ref/gdlab/software/spack-gdlab-dev/
git status #tells you what branch you’re one, and if you’re up to date with the cluster
git pull # pulls down the changes from the remote repository (the Dantas Lab github)

# Always do these before making a new branch!
```

<strong>3. Make a new branch on the cluster.</strong>
```
git branch package/<package_name> #Nothing should visibly happen, you made the branch but you’re not on it yet
git checkout package/<package_name> #moves yourself into the new branch 
```

<strong>4. Create the new package.</strong>

Once you're on the new branch, you can create the new package in ./var/spack/repos/builtin/packages using ```spack create``` or just by copying the package from the spack-gdlab-repo, whatever works for you. 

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
```
cd /spack-gdlab-dev #Make sure you're in the right directory
git add --all  #any file I change I want to save, this is called 'staging' it. Now you need to commit that save
git commit -m “<package_name>: new package” #will tell you what you changed. You should recognize everything you made, make sure you’re on the right branch and pulled down the most recent version. Name this whatever the new package should be called with the :new package.
git push origin package/<package_name> --set-upstream # this pushes the branch we have to our Github, and --set-upstream creates a pull request to send to spack/spack, but you still have to go actually submit it. Follow the link provided on a browser. Can leave a comment if you want. Will run a bunch of auto checks.
git checkout develop #Leave the new branch and go back to the development branch
```

<strong>7. Submitting new commits to address spack/spack concerns</strong>

Once the spack/spack people get a change to look at your pull request, they may want some changes made. Now, you can easily step back into the branch from an interactive screen:
```
git checkout package/<package_name> #Get back into the branch you made before
./bin/spack edit <package_name>/package.py #if you want to edit using vim, can also use nano

git commit -m “<package_name>: bug fix” #name this something short but descriptive
git push origin package/<package_name> --set-upstream # don’t need to follow a link and confirm, it’ll automatically go to the same pull request
```

## Misc Spack things
### Files in /ref/gdlab/software/
*spack: points to the current installation of spack
**.gitignore: a file listing all of the files we don't want to regularly update when we sync with Github. This is a boilerplate doc that will ignore all caches and unimportant/temporary files.
**/var/spack/repos/builtin/packages: stores all of the packages installed directly from spack 
*spack-0.17.2: spack v 0.17.2
*spack-0.18.0: spack v 0.18.0
*spack-gdlab-dev: spack development branch for the Dantas Lab
**.gitignore: a file listing all of the files we don't want to regularly update when we sync with Github. This is a boilerplate doc that will ignore all caches and unimportant/temporary files.
*spack-gdlab-repo: spack repository for the Dantas Lab, where custom/new packages go for lab use
*spack-repo: a copy of Brian and Eric's spack repository

### Setting up the Dantas Lab Spack Github Repo
<strong>Only needed to be done once by cluster czar! This is just information for the future.</strong>

First, set up the new repo on Github. You'll need to have Dantas Lab user permissions.

Then, set up an SSH key so you can access Github from the cluster. In the terminal, run: 
```
ssh-keygen -t ed25519 -C 
```
And follow the directions to set up your key. Choose something easy to remember. The take your key and register it on your Github in Profile->Settings->SSH and GPG Keys->New SSH Key.

Then, navigate to the new software storage area and clone in the repo.
```
cd /ref/gdlab/software/
git clone git@github.com:dantaslab/spack-gdlab-repo.git
```
In the future, to pull updates you will run:
```
git pull git@github.com:dantaslab/spack-gdlab-repo.git
```
Now we can add anything new we've made (new spack packages) to the repo (even if they're in the directory, they're not 'added' yet) and commit those new packages to a future push.
```
# Go into the directory
cd spack-gdlab-repo/
# Adds everything in the directory to the repo
git add .
# Commits everything that's been added to a future push
git commit -m "<push_name>"
# Push the new files to the Github. Here, origin is the remote name and master is the branch name. If we add more branches these could change, but they're probably going to stay the same.
git push -u origin master
```

Finally, we'll need to add this repo as a spack repo. This has not been done yet as of 5/18/22 because we are waiting for Spack v18 to be released.
```
spack repo add --scope site /ref/gdlab/software/spack-gdlab-repo/
```

### Creating a new spack repo
If you haven't already made a repo on Github and pulled it to the cluster, this will create a repository (basically a directory) and add some basic files to it (a .yaml and a packages directory).
```
spack repo create <repo_name>
```
If the repo already exists on Github and you need to pull it to the cluster, you can clone the repo using:
```
git clone <git@github.com:<user>/<repo_name>.git>
```
Then, you'll need to add that repository to spack, so when you run spack commands it knows to look in that repository too. If your directory was already created, this is the only command you'll need to run.
```
spack repo add <repo_name>
```
Once added, this will add this repository to 
```
$SPACK_ROOT/var/repos.yaml
```
When spack searches for a package, it will search these repos in order until it finds the package. The default repository for packages is
```
$SPACK_ROOT/var/spack/repos/builtin
```
