# Welcome to the ebouchut.github.io wiki!

The blog is mainly a git repository hosted on Github.com.
It is composed of 2 main branches:
- **`master`** contains the source pages of the blog
- **`gh-pages`** contains the published version of the blog.

The repository is configured to automatically deploy the `gh-pages` branch each time someone pushes something to it.

## Configuration


### Create the public folder

Clone the repository, cd into it.

```shell
git checkout master
# make sure no public folder is present or remove it if so
git worktree add public gh-pages
```

## Use

### Preview the blog

```shell
git checkout master
hugo serve
```

You can then view the blog locally at http://localhost:1313/

### Publish the Blog

```shell
git checkout master
hugo
```

This will publish the blog in the `publish` folder.