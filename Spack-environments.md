See the [official spack documentation](https://spack.readthedocs.io/en/latest/environments.html
) for more information. You can customize environments WAY more than I describe here.

# What is an environment?

An environment is a useful way to bundle together all the software that you might need for a specific project. They offer several advantages over just loading spack packages individually:

1) They are reproducable, so you can deploy the same environment on multiple machines.
2) They are stable, so even if someone upgrades or changes a piece of software that you use it doesn't change what is installed in your environment
3) An environment can be loaded as a whole into the user environment, so you only need a single line of code to load all your different software.

Other package managers like [conda](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) and [pip](https://docs.python.org/3/tutorial/venv.html) offer this feature, but the way spack deploys them is a little environment:

1) A spec installed “in” an environment is no different from the same spec installed anywhere else in Spack. Environments are assembled simply by collecting together a set of specs.
2) Spack Environments may contain more than one spec of the same package.

# Using environments

The base command for all spack environment actions is `spack env COMMAND`. You can use `spack env --help` to see the full list of commands.

## Creating an environment

To create an environment, the command is `spack env create`:

```
% spack env create myproject
```

This creates a directory in the base spack directory: `var/spack/environments/myproject` which will contain all the information about that environment. All managed environments by default are stored in the `var/spack/environments` folder. This location can be changed (to the user `HOME` space for example) by setting the environments_root variable in `config.yaml`.

Note: this directory will only contain information about the packages in this environment, and not the software itself. That is still stored in `opt`.

## Activating/deactivating an environment

To actually use the environment, you need to activate it similar to how you would load a package:

```
% eval $( spack env activate --sh myproject )
```

This will update your `PATH` to use all the exact specs that you define when installing the environment. It will also make most spack commands environment-sensitive. So, when running `spack find`, instead of searching the HTCF for available software, it will ONLY search your currently active environment for installed software. Likewise, the `install` and `uninstall` commands will only affect the current environment and not the base spack install.

When you're done with the environment, you can deactivate it and return to your base environment with the `deactivate` command:

```
% eval $( spack env deactivate --sh )
```

## Adding specs to an environment

## Installing software to an environment