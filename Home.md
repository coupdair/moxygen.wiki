# test Moxygen output in GitHub

## clone

- `git clone git@github.com:/coupdair/moxygen.git`
- `git clone git@github.com:/coupdair/moxygen.wiki.git`

~~~{bash}
ls moxygen/example/doc/
api-bicycle.md  api-mountainbike.md  api-racingbike.md
~~~

## add MarkDown files

- add demo [MD](https://github.com/coupdair/moxygen/tree/master/example) example files:

~~~{bash}
cp -p moxygen/example/doc/* moxygen.wiki/
cd moxygen.wiki/
git add *.md
~~~
