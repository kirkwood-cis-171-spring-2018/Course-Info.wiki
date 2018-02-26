on your master branch

`git checkout -b yourname-submission`

end result is that `git branch` looks like

```
chris-submission
*master
```

Make sure you are on master **first**

It should say master in your prompt or

`git branch` will print the branch name with a star

Rollback master to before I made any changes

> You can find the 796ef... by using git log and
> finding the commit you want to rollback to

`git reset --hard  796ef91f8ab5154449a313c68dcf650f82acbfa2`

Push master branch to github, need to override safety

`git push origin +master`

Then can push submission branch if you haven'that

`git push origin yourname-submission`

git@github.com:kirkwood-cis-171-spring-2018/SimpleJavaGDF.git