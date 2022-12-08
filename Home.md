Welcome to the Dantas lab spack wiki! Here you will find some basic tips for new spack users, including information about package creation. Adapted from [the official spack website, which you should check out for more info.](https://spack.io/)

# Basic usage

[This](https://www.youtube.com/watch?v=4wUqy0ZW3Fk) is a very good video. You don't need to watch the whole thing because some of it is specific to NMSU, but here are some timestamps:
* 0:00-15:49 Introduction (intro to packages and package managers)
* 15:49-29:36 Spack on Discovery (not as helpful)
* 29:36-45:08 Installing Spack (already done by cluster czars)
* 45:08-1:40:17 Spack Advanced Usage
  * 45:08-50:16: package specs and info
  * 50:16-53:04: (un)installing packages
  * 53:04-55:25: creating a custom package repository
  * 55:25-59:06: creating new or custom packages (for uploading to the Dantas Lab Github)
  * 59:06-1:02:55: spack environments
  * 1:02:55-end: Demo


## Searching for available packages

To see if the software you want is available on spack, use the `spack list` command. This may take a minute the first time you run it, as spack is caching the repository information:

```
 % spack list blast
blast-legacy  blast2go  graphblast         ncbi-magicblast  samblaster
blast-plus    clblast   libblastrampoline  ncbi-rmblastn
==> 9 packages
```

Note that searching for "blast" returned anything with "blast" in the name. This is useful if you don't know the exact name of your package.

Once you find the package you want, you can get more information about it using the `spack info` command.

```
% spack info blast-plus
AutotoolsPackage:   blast-plus

Description:
    Basic Local Alignment Search Tool.

Homepage: https://blast.ncbi.nlm.nih.gov/

Preferred version:  
    2.13.0    https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.13.0/ncbi-blast-2.13.0+-src.tar.gz

Safe versions:  
    2.13.0    https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.13.0/ncbi-blast-2.13.0+-src.tar.gz
    2.12.0    https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.12.0/ncbi-blast-2.12.0+-src.tar.gz
    2.11.0    https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.11.0/ncbi-blast-2.11.0+-src.tar.gz
    2.9.0     https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.9.0/ncbi-blast-2.9.0+-src.tar.gz
    2.8.1     https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.8.1/ncbi-blast-2.8.1+-src.tar.gz
    2.7.1     https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.7.1/ncbi-blast-2.7.1+-src.tar.gz
    2.6.0     https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.6.0/ncbi-blast-2.6.0+-src.tar.gz
    2.2.30    https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.2.30/ncbi-blast-2.2.30+-src.tar.gz

Deprecated versions:  
    None

Variants:
    Name [Default]              When    Allowed values    Description
    ========================    ====    ==============    ======================================

    build_system [autotools]    --      autotools         Build systems supported by the package
    bzip2 [on]                  --      on, off           Build with bzip2 support
    freetype [on]               --      on, off           Build with freetype support
    gnutls [on]                 --      on, off           Build with gnutls support
    jpeg [on]                   --      on, off           Build with jpeg support
    lzo [on]                    --      on, off           Build with lzo support
    openssl [on]                --      on, off           Build with openssl support
    pcre [on]                   --      on, off           Build with pcre support
    perl [on]                   --      on, off           Build with perl support
    png [on]                    --      on, off           Build with png support
    python [on]                 --      on, off           Build with python support
    static [off]                --      on, off           Build with static linkage
    zlib [on]                   --      on, off           Build with zlib support

Build Dependencies:
    bzip2  cpio  freetype  gnuconfig  gnutls  jpeg  libpng  lmdb  lzo  openssl  pcre  perl  python  zlib

Link Dependencies:
    bzip2  freetype  gnutls  jpeg  libpng  lmdb  lzo  openssl  pcre  perl  python  zlib

Run Dependencies:
    None
```

This will list a lot of info including the website, all available versions for install, build variants, dependencies, etc. It's good to confirm that this is the correct software and version that you need before you install. If you just need to know the available versions, you can use the `spack versions` command.


## Searching for installed packages

To see what packages are already installed, use the `spack find` command:

```
% spack find   
-- darwin-monterey-m1 / apple-clang@14.0.0 ----------------------
apple-libunwind@35.3                perl-html-parser@3.72              py-numexpr@2.8.3
...
perl-file-listing@6.04              py-notebook@6.4.12                 zstd@1.5.2
==> 408 installed packages
```

This will print a list of every installed package, ordered by the architecture/compiler used. This will probably be a huge list, since it prints EVERYTHING, including all the minor dependencies, libraries, and compilers used to build other packages. If you just want a list of the packages that were explicitly installed you can use the `-x` option:

```
% spack find -x
-- darwin-monterey-m1 / apple-clang@14.0.0 ----------------------
aragorn@1.2.41     py-fastpath@1.9                py-pandas@0.25.3    py-pytest@7.1.3
llvm@14.0.6        py-jupyterlab@3.2.9            py-parasail@1.3.3   py-seaborn@0.12.0
minced@0.4.2       py-matplotlib@3.2.2            py-phanotate@1.5.0
mmseqs2@14-7e284   py-ncbi-genome-download@0.3.1  py-plotnine@0.6.0
py-biopython@1.79  py-numpy@1.18.5                py-pysam@0.19.1
==> 17 installed packages
```

You can also search for an installed package by name, but note that unlike `spack list`, the `spack find` command requires you to use the EXACT name as it exists in spack to search. On this machine, there are 2 versions of numpy installed:

```
% spack find py-numpy 
-- darwin-monterey-m1 / apple-clang@14.0.0 ----------------------
py-numpy@1.18.5  py-numpy@1.23.4
==> 2 installed packages
```

Sometimes, you'll see that the same package is installed multiple times:

```
% spack find py-biopython
-- darwin-monterey-m1 / apple-clang@14.0.0 ----------------------
py-biopython@1.79  py-biopython@1.79
==> 2 installed packages
```

This is not a bug; it is expected (although unintuitive) behavior. If you're curious, you can read about why that is here.

## Installing a new package

If the package you want isn't already installed, and is available on the spack repository, then you can install it yourself. You should never install packages on the login server, so first make sure to start an interactive session:

```
% srun --mem=1000 --cpus-per-task=1 -J interactive -p interactive --pty /bin/bash -l
```

To install a package, you can use the `spack install` command. Here is the basic usage, and some options that you might find useful:

```
usage: spack install <package_name>
# --log-file install_log.txt # writes install log to a file, useful for debuging
# -j <#> # speed up install by explicitly setting the number of parallel jobs (use the number of CPUs you requested)
```

At first it will look like it's not doing anything, but this is normal. Spack first resolves all the dependencies that it needs to install to build your requested package. Then, you'll see it start to install stuff:

```
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/libsigsegv-2.13-jgfqg6ub4azglozpv2rrc72v22qlpa2k
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/pkgconf-1.8.0-scpjfhqaazdbk7dk2z6tq4sfns7fxlyr
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/util-macros-1.19.3-vypg5tlq6tsjwvllbytydyvgfg6knkuj
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/libiconv-1.16-gt3op62awzogqhmtelixckmnrs75pryn
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/xz-5.2.5-ws6hl5n5sqkzas72ufw3xpff5w3socoz
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/zlib-1.2.12-k7a42vgqevrisqxdk3nw62ypakbwgm74
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/berkeley-db-18.1.40-6z2h7cmuvsemtylljnzj2vedjryd6igi
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/m4-1.4.19-473jfaakulfrbezdq4vvqic2l4y4j5f3
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/ncurses-6.2-upjxwloceqgryetrerh4ldfshxpjqtq5
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/diffutils-3.8-azf4ixi5op6vjziw3qbnb7skw6zi4row
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/libxml2-2.9.13-v6gby4xcbitydai2qd4bdzh7rbssgjdu
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/libtool-2.4.7-xmbyqtpf2dlrgortvxhgl3ninw2nwab5
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/readline-8.1-k5nhz2lnjlllacnaulapv6g5mullue7h
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/libedit-3.1-20210216-fjsy25g6a33wz2vtkv5zfk6gguqzqw2f
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/bzip2-1.0.8-ft3hy4zsnbqlr264ghvej7hbh72wylcn
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/libpciaccess-0.16-57lj72d2gvuvpwtmklbsqmv4544opo6a
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/gdbm-1.19-kjkveqodsc3wuguxjafjipbp2vlioi2p
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/hwloc-2.7.1-ovsidjppiw7vrmtx2lecvv4n2mhqugn4
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/perl-5.34.1-cragfvc2gfyi23y5lvc3fa42rw6vvawn
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/openssl-1.1.1o-dw3vvrvlnhmiydfxt2ohnhxhjf7ri6pd
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/autoconf-2.69-5iuc3w3qhmjo7trzlxklpuunr5ribidt
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/libevent-2.1.12-coq2dlpoptlaul5hdoygc35uzms7gsqi
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/openssh-9.0p1-f3ip5orqx6o66djwvlopxnanihz5mo4x
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/automake-1.16.5-na4erzybyr4b62jtetj5wzapv5j7b7qj
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/pmix-4.1.2-ir2sy72qcocnz6kzujem4y3d57ychrcn
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/numactl-2.0.14-zu46us4tdi2qx5myb3eni5ukfudpxdr3
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/openmpi-4.1.3-yidul2fsaybck3g2s2xdg6yvvqbzdidu
==> Installing raxml-8.2.12-2lrsmusw3qdnhv7hfhwjuplqerhwzob4
==> No binary for raxml-8.2.12-2lrsmusw3qdnhv7hfhwjuplqerhwzob4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/33/338f81b52b54e16090e193daf36c1d4baa9b902705cfdc7f4497e3e09718533b.tar.gz
==> Applied patch /ref/gdlab/software/spack-0.18.0/var/spack/repos/builtin/packages/raxml/nox86.patch
==> raxml: Executing phase: 'install'
==> raxml: Successfully installed raxml-8.2.12-2lrsmusw3qdnhv7hfhwjuplqerhwzob4
  Fetch: 1.56s.  Build: 1m 28.93s.  Total: 1m 30.49s.
[+] /ref/gdlab/software/spack-0.18.0/opt/spack/linux-rocky8-x86_64/gcc-8.5.0/raxml-8.2.12-2lrsmusw3qdnhv7hfhwjuplqerhwzob4
```

### Specifying versions and variants

You can explicitly declare versions with `@`: 

```
% spack install raxml@8.2.11
```

Sometimes there are non-essential dependencies that can be added to expand functionality of a package. These are called "variants" and can be enabled or disabled using `+` and `~`, respectively. For example, only the single-threaded version of raxml is installed by default, but you can install the multi-threaded version variant by enabling pthreads:

```
% spack install raxml+pthreads
```

# Creating a new spack package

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

The spack package is just a python file named `package.py`, which you can directly open with vim/nano or use the `spack edit <package_name>` command to open it in your default text editor. Spack will automatically add most of the necessary parts, but you'll need to manually add any dependencies or variants. It will also mark lines that you may need to edit by marking them with a `# TODO` flag. 



This will fetch the code, create a package file (package.py), and open the package.py file in vim. You'll have to update all the parts of that file that say FIXME. Will likely need to add in software descriptions, required dependencies, the config arguments needed, and variants. You can usually find the software dependencies on the Github website, like [https://github.com/biobakery/phylophlan/wiki#requirements here (Phylophlan dependencies)]. 

To find the spack name for these dependencies (what to load), you can exit the editor and run
```
#to see if it's already installed:
spack find <name>
#to see if it exists on spack
spack list <name>
```
If the package is on spack but not installed yet, you'll need to run 
```
spack install <package_needed>
```
To install it first. If the package is not on spack at all, you'll need to make a custom package for that dependency before you can make the original package you wanted. If the dependencies say something like Python (version >=3.0), you can indicated the >=3.0 using a colon like this:
```
depends_on('python@3:')
```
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
