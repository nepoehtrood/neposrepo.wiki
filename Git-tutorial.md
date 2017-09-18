# **Git Test**
***
local에 Git Desktop 설치 및 GitHub에서 Repository 생성 후

1. Git Bash Shell에서

`git init`

local의 현재 경로의 하위에 ./git이라는 폴더와 git repository?에 필요한 source를 생성하는 듯

`echo "# gittest" >> README.md`

"# gittest" 를 README.md에 추가(file이 없다면 생성해서)

`git add README.md`

local에서 git repository에 README.md 파일을 저장하는 것으로 추정?

`git config --global user.email "you@example.com"` 
or
`git config --global user.name "Your Name"` 

git 환경설정? 으로 계정을 등록하는 것으로 생각됨(하지 않았을 때 commit이 되지 않는 듯)

`git commit -m "first commit"`

수정한 내용에 대한 제목을 달아주는 듯함

`git remote add origin https://github.com/nepoehtrood/neposrepo.git` 

원격으로 존재하는 github repository 주소를 origin이라는 객체?에 저장하는듯

`git push -u origin master`

local에 있는 것을 origin에 등록된 주소로 master branch로 올리는듯?




