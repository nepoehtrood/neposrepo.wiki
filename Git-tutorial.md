# **Git Test**
***
local에 Git Desktop 설치 및 GitHub에서 Repository 생성 후

1. Git Bash Shell에서

`git init`

local의 현재 경로의 하위에 ./git이라는 폴더와 git repository?에 필요한 source를 생성하는 듯

`echo "# gittest" >> README.md`

"# gittest" 를 README.md에 추가(file이 없다면 생성해서)

`git add README.md`

???

`git config --global user.email "you@example.com"` 
or
`git config --global user.name "Your Name"` 

git 환경설정? 으로 계정을 등록하는 것으로 생각됨(하지 않았을 때 commit이 되지 않는 듯)

`git commit -m "first commit"`

수정한 내용에 대한 제목을 달아주는 듯함
`git remote add origin https://github.com/nepoehtrood/neposrepo.git` 

`git push -u origin master`

`git clone "본인의 git hub 주소"`



