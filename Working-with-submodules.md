# Why submodules are used in this project?
This project uses submodules to allow the team working on the VSS Soccer to use and contribute to the [Autobotz-Simulator](https://github.com/UFMG-Autobotz/Autobotz-Simulator) project, a repository which contains the resources we use with [Gazebo Simulator](http://gazebosim.org/).

# Why bother learning how to work with submodules?
Working with submodules can be tricky, they are not downloaded nor pushed by default for example.
Here we will present some of its particularities and how we deal with it.

## Cloning a project with submodules
As stated above, submodules are not downloaded by default when you clone a project.
One way to ensure you download everything is to use the `--recursive` argument:

```Shell Script
git clone --recursive https://github.com/UFMG-Autobotz/AutoGoal-UFMG
```

If you forgot the `--recursive` argument, you can download the submodules with these two commands:

```Shell Script
git submodule init # initialize your local configuration file 
git submodule update # fetch all the data from the submodule
```

The later is included in our `Script/setup` (a script that must be run after cloning [AutoGoal-UFMG](https://github.com/UFMG-Autobotz/AutoGoal-UFMG) in order to prepare the repository to be used) so you don't need to remember to use --`recursive`.

## Before working with the submodules
When you use `git submodule update` git updates the files in the subdirectory but it leaves the sub-repository in a state called “detached HEAD”. To be able to track changes you have go into each submodule and check out a branch to work on. This is also done in our `Script/setup`:

```Shell Script
cd Autobotz-Simulator
git checkout master
```
## Updating the submodules
To avoid the detached HEAD state, you have to tell git what to do when you update the submodules with the modifiers `--merge` or `--rebase`.
 
```Shell Script
git submodule update --remote --merge
```
In this project, this command is included in the `Script/update`, a script that must be run after `git pull`. The script also recompiles every Gazebo plugin on the [Autobotz-Simulator](https://github.com/UFMG-Autobotz/Autobotz-Simulator) submodule (recommended). If you know the plugins you need weren't changed, or want to manually compile the ones you need, you can just run the command above. To make it easer an alias is created on the `Script/setup`:

```Shell Script
git supdate # alias for git submodule update --remote --merge
```

To only update a specific submodule, you can use `git pull` inside of its subdirectory.

## Contributing to the submodules
To stash or commit any changes on a submodule, don't forget to be inside of its subdirectory.

## Publishing Submodule Changes
When you use `git push` inside of the main directory, it doesn't push the submodules by default. In order to do it, you have to add the argument `--recurse-submodules=on-demand` so git pushes the submodules before the main project. Again, an alias was created on the `Script/setup` to make it easier.

```Shell Script
# changes stashed and committed inside of the subdirectory
cd .. # go back to the main directory
git commit -a -m "Changes made on the submodule"
git spush # alias for git push --recurse-submodules=on-demand
```
You can also push  an specific submodule using `git push` inside of its subdirectory.

# Adding submodules

Besides working with the existing submodules, you may want to improve the repository by adding a new submodule. To do so, simply use:

```Shell Script
git submodule add <link-to-the-submodule-remote-repository>
```
# Read more
* https://github.com/blog/2104-working-with-submodules
* https://git-scm.com/book/en/v2/Git-Tools-Submodules