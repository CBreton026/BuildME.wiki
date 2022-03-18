# Getting Started
Here, you will find information on how to get started with BuildME:
* [Installing as a user](#installing-as-a-user)
* [Installing as a contributor](#installing-as-a-contributor)

## Installing as a user
To simply use BuildMe, you can simply [clone the repo](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).
```
git clone https://github.com/nheeren/BuildME.git
```
Then, follow the [Setup](https://github.com/nheeren/BuildME/blob/master/docs/setup.md) instructions.

## Installing as a contributor
If you plan on contributing to BuildME, then you should first [fork the repo](https://docs.github.com/en/get-started/quickstart/fork-a-repo) on your own GitHub account by clicking on the "Fork" button. This new fork will be created under YOUR_USERNAME/BuildME, e.g.:
* Central repo : https://github.com/nheeren/BuildME
* Forked repo : https://github.com/YOUR_USERNAME/BuildME

You can then clone the forked repo and add the original repo as upstream:
```
git clone https://github.com/YOUR_USERNAME/BuildME
>Cloning into 'BuildME.wiki'...
>remote: Enumerating objects: 1611, done.
>remote: Counting objects: 100% (574/574), done.
>remote: Compressing objects: 100% (403/403), done.
>[...]
>Receiving objects: 100% (1611/1611), done.

cd YOUR-BUILDME-DIRECTORY

git remote -v
>https://github.com/YOUR_USERNAME/BuildME.git (fetch)
>https://github.com/YOUR_USERNAME/BuildME.git (push)

git remote add upstream https://github.com/nheeren/BuildME.git

git remote -v
>origin  https://github.com/YOUR_USERNAME/BuildME.git (fetch)
>origin  https://github.com/YOUR_USERNAME/BuildME.git (push)
>upstream        https://github.com/nheeren/BuildME.git (fetch)
>upstream        https://github.com/nheeren/BuildME.git (push)

````
You are then ready to [Sync your Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork), and start [Contributing](https://docs.github.com/en/get-started/quickstart/contributing-to-projects) to BuildME!