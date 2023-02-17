# Getting started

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


# Searching for available packages

To see if the software you want is available to use with spack, use the `spack list` command. This may take a minute the first time you run it, as spack is caching the repository information. After it thinks about it, spack will print out a list of all the packages available for install/use on spack:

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


# Searching for installed packages

The `spack list` command is just to search for packages that are available on the repo, it doesn't check to see what you currently have installed. To see what packages are installed on the HTCF, use the `spack find` command:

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

This is not a bug; it is expected (although unintuitive) behavior. If you're curious, [you can read about why that is here.](https://github.com/dantaslab/spack/wiki/Misc#why-are-multiple-copies-of-the-same-thing-installed)

# Installing a new package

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

## Specifying versions and variants

You can explicitly declare versions with `@`: 

```
% spack install raxml@8.2.11
```

Sometimes there are non-essential dependencies that can be added to expand functionality of a package. These are called "variants" and can be enabled or disabled using `+` and `~`, respectively. For example, only the single-threaded version of raxml is installed by default, but you can install the multi-threaded version variant by enabling pthreads:

```
% spack install raxml+pthreads
```

# Loading and unloading packages

To load software into your current environment, use the `spack load` command. This will just generate the commands to load all the software and dependencies into your `PATH`, so you need to wrap everything in `eval` to actually execute those commands:

```
eval $( spack load --sh <package-name> )
```
You can load specific versions or variants by specifying in the spec

```
eval $( spack load --sh py-metaphlan@3.1.0 )
```

If you get the error `==> Error: <spec> matches multiple packages.` then you need to be more specific. Sometimes, it appears that multiple copies of the same package are installed. This is not a bug, but you get around this by adding the hash to the spec

```
eval $( spack load --sh samtools/b7i6ude )
```

To unload the package from your current environment, use the `unload` command. You can name the spec specifically, or use the `--all` to unload everything if you've loaded multiple spec

```
eval $( spack unload --sh py-metaphlan )
eval $( spack unload --sh --all )
```