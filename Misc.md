# Why are multiple copies of the same thing installed?

Sometimes, it will looks like the same thing is installed multiple times:

```
% spack find py-biopython
-- darwin-monterey-m1 / apple-clang@14.0.0 ----------------------
py-biopython@1.79  py-biopython@1.79
==> 2 installed packages
```

This is not a bug; it's expected behavior. If you look at the hashes, you can see that these two packages are actually different in some way:

```
% spack find -l py-biopython
-- darwin-monterey-m1 / apple-clang@14.0.0 ----------------------
yp24is6 py-biopython@1.79  khsmwj5 py-biopython@1.79
```

The hash is the way that spack encodes information about the version number, variants, compiler settings, and dependencies. So, two pieces of software can have the same version number, but a different hash if one of those things is different. Asking spack to print the full dependency tree will reveal what's different about these two specs:

```
% spack find -lvd py-biopython
-- darwin-monterey-m1 / apple-clang@14.0.0 ----------------------
yp24is6 py-biopython@1.79 build_system=python_pip
p72q3gc     py-numpy@1.18.5+blas+lapack build_system=python_pip patches=cf407c1
opfylqo         openblas@0.3.21~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared patches=d3d9b15 symbol_suffix=none threads=none
nikistx             perl@5.34.1+cpanm+shared+threads
24geus7                 berkeley-db@18.1.40+cxx~docs+stl patches=26090f4,b231fcc
bv5dlk7         py-cython@0.29.32 build_system=python_pip
5f77fmq     py-pip@22.2.2 build_system=generic
blu3xsd     py-setuptools@59.4.0 build_system=generic
y4m7enn     py-wheel@0.37.1 build_system=generic
q4dosqm     python@3.9.15+bz2+ctypes+dbm~debug~libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tix~tkinter~ucs4+uuid+zlib build_system=generic patches=0d98e93,4c24573,f2fd060
ef46sap         apple-libuuid@1353.100.2
b2pyoaz         bzip2@1.0.8~debug~pic+shared
cykevnq             diffutils@3.8
53gbfco         expat@2.4.8~libbsd
waq44kg             gnuconfig@2021-08-14
lgdwy3d         gdbm@1.19
g5sdr6q         gettext@0.21.1+bzip2+curses+git~libunistring~libxml2+tar+xz build_system=autotools
jsxdcns             libiconv@1.16 libs=shared,static
gj3atko             tar@1.34 zip=pigz
ms35au5                 pigz@2.7
cmdtabs                 zstd@1.5.2+programs compression=none libs=shared,static
6wvhei4         libffi@3.4.2
duhzt5q         ncurses@6.3~symlinks+termlib abi=none
5lsed34         openssl@1.1.1q~docs~shared certs=mozilla patches=3fdcf2d
r2i6hnf             ca-certificates-mozilla@2022-10-11
wrbynmy         pkgconf@1.8.0
lck4i33         readline@8.1.2
ro3nv2d         sqlite@3.39.4+column_metadata+dynamic_extensions+fts~functions+rtree
gkra2lo         xz@5.2.5~pic libs=shared,static
iajm3gw         zlib@1.2.13+optimize+pic+shared

khsmwj5 py-biopython@1.79 build_system=python_pip
pbplbvy     py-numpy@1.23.4+blas+lapack patches=873745d
opfylqo         openblas@0.3.21~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared patches=d3d9b15 symbol_suffix=none threads=none
nikistx             perl@5.34.1+cpanm+shared+threads
24geus7                 berkeley-db@18.1.40+cxx~docs+stl patches=26090f4,b231fcc
s3wld3j         py-cython@0.29.32
opj3fxp     py-pip@22.2.2
cloz4x2     py-setuptools@59.4.0
d7kexoi     py-wheel@0.37.1
y6dwk2b     python@3.9.15+bz2+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tix~tkinter~ucs4+uuid+zlib patches=0d98e93,4c24573,f2fd060
ef46sap         apple-libuuid@1353.100.2
b2pyoaz         bzip2@1.0.8~debug~pic+shared
cykevnq             diffutils@3.8
53gbfco         expat@2.4.8~libbsd
waq44kg             gnuconfig@2021-08-14
lgdwy3d         gdbm@1.19
qvlm37r         gettext@0.21.1+bzip2+curses+git~libunistring+libxml2+tar+xz
jsxdcns             libiconv@1.16 libs=shared,static
gxqpbhn             libxml2@2.10.1~python
gj3atko             tar@1.34 zip=pigz
ms35au5                 pigz@2.7
cmdtabs                 zstd@1.5.2+programs compression=none libs=shared,static
6wvhei4         libffi@3.4.2
duhzt5q         ncurses@6.3~symlinks+termlib abi=none
5lsed34         openssl@1.1.1q~docs~shared certs=mozilla patches=3fdcf2d
r2i6hnf             ca-certificates-mozilla@2022-10-11
wrbynmy         pkgconf@1.8.0
lck4i33         readline@8.1.2
ro3nv2d         sqlite@3.39.4+column_metadata+dynamic_extensions+fts~functions+rtree
gkra2lo         xz@5.2.5~pic libs=shared,static
iajm3gw         zlib@1.2.13+optimize+pic+shared
```

In this case, one version of biopython is using numpy v1.18.5, and the other is using v1.23.4. This is usually the result of multiple packages requiring `py-biopython` but having different version constraints for dependencies. Because biopython is such a common dependency, it's not surprising to see this. If you just need biopython, then either should work (unless you need a specific numpy version, of course).