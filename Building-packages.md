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
There are also different dependency types that [you can read about here](https://spack.readthedocs.io/en/latest/packaging_guide.html#dependency-types), but the tl;dr is

* "build" = this is required to build the pacakge
* "link" = usually a library that needs to be linked during compilation
* "run" = this is not required to build, but required to run

If the dependency type is not specified, Spack uses a default of `("build", "link")`. Non-compiled packages like Python modules commonly use `("build", "run")` because the package needs to be in `PATH` and `PYTHONPATH` during the build process and later when a user wants to run the package.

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

If a spack package already exists, but is out-of-date, adding a new version should be very simple. Asuming there are no changes to dependencies, all you need to do is add the new version number (newer versions go at the top of the list) and sha256sum for the archive

```
...
16 +   version("1.2.1", sha256="33907aa7bbf029f8345e33df80d5c89b7a719041f55ece4f7470cd061c8eff76")
17     version("1.0.13", sha256="ffb7e4966c0fac07c7e6e7db6f6eb5b48587fa83987f8a68efbaff2afb7da82e")
18     version("1.0.11", sha256="e475d9817d12fa771dbccc80f47758b742fc67c25261dc8ca0c0dc898c2a5190")
...
```

You might need to also update the dependencies, which should be listed on the software's website. For example, a newer versions might require newer depedencies

```
depends_on("py-numpy@1.21.3:", when="@1.2.0:", type=("build", "run"))
depends_on("py-numpy@1.8.0:",  when="@0.9.5:1.0.18", type=("build", "run"))
```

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

## Testing your package

Before you try to install anything, you can see if it's possible to build your package using the `spec` command. Spack will take the spec you give it (your package name) and return everything else that it needs to install. This may take a minute because behind the scenes spack is figuring out what dependencies needs to be installed, what versions are compatible, and what dependencies THOSE packages have.

```
% spack spec hmmer   
Input spec
--------------------------------
hmmer

Concretized
--------------------------------
hmmer@3.3.2%apple-clang@14.0.0~gsl+mpi build_system=generic arch=darwin-monterey-m1
    ^openmpi@4.1.4%apple-clang@14.0.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~java~legacylaunchers~lustre~memchecker+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=darwin-monterey-m1
        ^gnuconfig@2021-08-14%apple-clang@14.0.0 arch=darwin-monterey-m1
        ^hwloc@2.8.0%apple-clang@14.0.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl~pci~rocm libs=shared,static arch=darwin-monterey-m1
            ^libxml2@2.10.1%apple-clang@14.0.0~python arch=darwin-monterey-m1
                ^libiconv@1.16%apple-clang@14.0.0 libs=shared,static arch=darwin-monterey-m1
                ^xz@5.2.5%apple-clang@14.0.0~pic libs=shared,static arch=darwin-monterey-m1
            ^ncurses@6.3%apple-clang@14.0.0~symlinks+termlib abi=none arch=darwin-monterey-m1
        ^openssh@9.1p1%apple-clang@14.0.0+gssapi build_system=autotools arch=darwin-monterey-m1
            ^krb5@1.19.3%apple-clang@14.0.0+shared build_system=autotools arch=darwin-monterey-m1
                ^bison@3.8.2%apple-clang@14.0.0 build_system=autotools arch=darwin-monterey-m1
                    ^m4@1.4.19%apple-clang@14.0.0+sigsegv patches=9dc5fbd,bfdffa7 arch=darwin-monterey-m1
                        ^libsigsegv@2.13%apple-clang@14.0.0 arch=darwin-monterey-m1
                ^diffutils@3.8%apple-clang@14.0.0 arch=darwin-monterey-m1
                ^gettext@0.21.1%apple-clang@14.0.0+bzip2+curses+git~libunistring~libxml2+tar+xz build_system=autotools arch=darwin-monterey-m1
                    ^tar@1.34%apple-clang@14.0.0 zip=pigz arch=darwin-monterey-m1
                        ^pigz@2.7%apple-clang@14.0.0 arch=darwin-monterey-m1
                        ^zstd@1.5.2%apple-clang@14.0.0+programs compression=none libs=shared,static arch=darwin-monterey-m1
            ^libedit@3.1-20210216%apple-clang@14.0.0 arch=darwin-monterey-m1
            ^libxcrypt@4.4.31%apple-clang@14.0.0~obsolete_api build_system=autotools arch=darwin-monterey-m1
            ^openssl@1.1.1q%apple-clang@14.0.0~docs~shared certs=mozilla patches=3fdcf2d arch=darwin-monterey-m1
                ^ca-certificates-mozilla@2022-10-11%apple-clang@14.0.0 arch=darwin-monterey-m1
        ^perl@5.34.1%apple-clang@14.0.0+cpanm+shared+threads arch=darwin-monterey-m1
            ^berkeley-db@18.1.40%apple-clang@14.0.0+cxx~docs+stl patches=26090f4,b231fcc arch=darwin-monterey-m1
            ^bzip2@1.0.8%apple-clang@14.0.0~debug~pic+shared arch=darwin-monterey-m1
            ^gdbm@1.19%apple-clang@14.0.0 arch=darwin-monterey-m1
                ^readline@8.1.2%apple-clang@14.0.0 arch=darwin-monterey-m1
        ^pkgconf@1.8.0%apple-clang@14.0.0 arch=darwin-monterey-m1
        ^pmix@4.1.2%apple-clang@14.0.0~docs+pmi_backwards_compatibility~restful build_system=autotools arch=darwin-monterey-m1
            ^libevent@2.1.12%apple-clang@14.0.0+openssl build_system=autotools arch=darwin-monterey-m1
        ^zlib@1.2.13%apple-clang@14.0.0+optimize+pic+shared arch=darwin-monterey-m1
```

If you get something like that returned, you're good! Some common errors you may see are:

* `==> Error: Package 'DOES-NOT-EXIST' not found.` 
  * Problem: some dependency does not currently exist in spack's repo
  * Solution: you need to make a new package
* `==> Error: No valid version for 'OUT-OF-DATE-PACKAGE' satisfies '@0.20:'`
  * Problem: some dependency requires a version that is not currently on spack
  * Solution: you need to update that package and add the required version(s)

If you are still getting errors after updating the packages, you may be dealing with conflicting or circular dependencies. [Welcome to dependency hell; this is not an easy problem to solve.](https://en.wikipedia.org/wiki/Dependency_hell).

## Installing your package

Once you have a working spec, you can install your package. I *HIGHLY* recommend keeping track of the `STDOUT` and `STDERR` to fix any errors that pop up. You can use spack's built-in log file option or just use `tee` to save to a file

```
spack install <package_name> 2>&1 | tee <package_name>.log
```

When first testing out a package, it is likely that something will break or refuse to install. I can't give a lot of specific advice since it's very situation-dependent. Spack does have useful error messages, though, and the log files kept in the staging area are full of useful information. I'll list some common installation issues and how to solve them below

## Testing your installation

If everything appears to have installed correctly, then you should always test the software to make sure it's behaving as expected. It's not uncommon for something not raise errors during installation, but then fail to run because it's missing some dependency or failed to build correctly. At the very minimum, you should load the package and try to print the help message. If it runs without errors, then try to run the software with a small amount of test data to make sure it will run as expected. You'll need to check the software's docs to see what commands to run and if they provide any test data.

## Debugging/Fixing common errors


UPDATED ABOVE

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
