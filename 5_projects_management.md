# 1. 多人合作维护代码仓库注意事项
## 1.1 子分支（个人工作空间）child
个人日常代码位于个人分支中，测试确认代码无误后推送到主分支master分支
* 子分支同步主分支上的代码
`git checkout master` \
`git status` \
`git pull origin master` \
`git checkout child` \
`git merge master` \
`# fix some conflicts \
git add . \
git commit - m "some message" \
git push origin child` \


## 1.2 主分支（团队代码主体）master

