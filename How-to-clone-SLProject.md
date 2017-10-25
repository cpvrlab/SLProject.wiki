The SLProject is hosted at GitHub as a GIT repository.
[GIT](http://git-scm.com/) is a distributed versioning control system.

** Please do NOT download the ZIP-file. **

The SLProject contains some GIT submodules. To clone all at once you need to clone recursively.
You can clone recursively with the following command in the console:

```sh
cd <Path where ever you want the SLProject folder>
git clone --recursive https://github.com/cpvrlab/SLProject.git
cd SLProject
git submodule update --init --recursive
```

**If you download only the zipped project file** you won't be able to build the project because the zip file misses the submodules.

If you hate the console you can install the [GitHub Desktop Client] (https://desktop.github.com/) and do the same with some clicks.

For detailed build instructions on various platforms go to the [SLProject wiki](https://github.com/cpvrlab/SLProject/wiki).

