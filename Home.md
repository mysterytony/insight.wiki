# git workflow

## create feature branch

```bash
$ git checkout master
$ git pull origin master
$ git checkout -b <feature branch>
```

## index files

```bash
$ git add <files>
or
$ git add *
```

## commit

```bash
$ git commit -m "commit message here"
```

## push

```bash
$ git push -u origin <feature branch>
```

## create pull request to `master` branch

## get code reviewed and approved

## complete PR from github ui

## delete feature branch

```bash
$ git checkout master
$ git branch -d <feature branch>
```

## update local `master`

```bash
$ git checkout master
$ git pull
```