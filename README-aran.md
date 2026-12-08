# 开发自己的功能
```
git switch custom

# 修改代码

git add .
git commit -m "feat: add my custom feature"
git push
```

# 同步官方最新代码

```
# 获取官方更新
git fetch upstream

# 更新官方基线
git switch dev
git merge --ff-only upstream/dev
git push origin dev

# 把官方更新合并到自己的开发分支
git switch custom
git rebase dev

# 推送更新后的开发分支
git push --force-with-lease
```