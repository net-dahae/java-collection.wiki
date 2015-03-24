Organizations
- Organihttp://m.blog.naver.com/jbin_k/130137461206ation을 만들고 운영 함으로써 하나의 project를 다른 사람들과 협업 할 수 있다. 


Create a Repository
- 프로젝트를 github에 올리기 위해 github에 repository(저장소)를 만들어야 한다.


Open an Issue
- 대화의 장이다.
  project가 가지는 버그 및 사용법 등 project에 관해 생기는 모든 사항에 관하여 참여 중인 개발자들이 대화를 나누는 공간이다.
  


Create a Branch
- 안전하게 격리된 상태에서 무언가를 만들 때 사용한다. repository를 만들면 기본으로 master branch가 만들어진다.
  다른 branch를 이용해서 개발을 진행하고, 나중에 개발이 완료되면 master branch로 merge한다.


Make a Commit
- 나의 project를 local 저장소로 올린다.


Fork repositories
- repository를 copy하는 것이다. 다른사람의 project의 branch를 fork해 와서 사용할 수 있고, 수정을 하여 수정 요청도 할 수 있다.(Pull Request)
  다른 사람의 branch에서 자신의 독자적이 branch를 복사해 오는 것이다. 기능 개선 및 버그 수정 등의 용도로 독자적인 개발을 진행할 때 사용한다.


Create a Pull Request
- pull request는 fork한 branch의 작업이 완료되고 자신이 fork했던 main branch로 pull 하기 위한 요청이다.
  pull request는 두 branch에 차이가 있을 때만 만들 수 있다.
  pull request는 자신이 어느 부분을 수정했고 어떻게 개선 하였는지에 대해 상대방이 이해하기 쉽게 기술해 주어야 한다.


Merge your Pull Request
- 자신의 repository에 pull request가 만들어지면 수정을 원하면 merge하고, 원하지 않으면 close할 수 있다.


Work together
- github의 특징이다. 다른 사람들의 작업을 볼 수 있고, 같이 일 할 수 있고, 소식을 받아 볼 수 있다.(Follow, Watch, Star, Explore, Organization)





add, commit, push, pull

add
- index에 올려 놓는다.

commit
- index에서 local 저장소로 올려 놓는다.

push
- local 저장소에서 github에 반영 시킨다.

pull
- github에서 local 저장소로 내려 받고 병합한다.





eclipse와 github 연동
- windows -> show view -> Git -> git repository, git staging.
- import -> git -> Projects from Git -> Clone URI -> github repository에서 uri 복사해 와서 붙여넣기
- 프로젝트 우클릭 -> Team -> Share project
- 프로젝트가 공유되면 이클립스에서 github로 add, commit, push, fetch, pull 이 모두 가능하다.


정리가 잘 되어있는 사이트 : https://nolboo.github.io/blog/2013/10/06/github-for-beginner/
                       http://m.blog.naver.com/jbin_k/130137461206
                       