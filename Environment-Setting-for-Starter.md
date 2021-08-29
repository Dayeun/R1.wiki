## 1. git 설치
https://git-scm.com/downloads  
에서 설치. OS가 Windows라면 downloads for windows 버튼을 받아 설치한다.
설치 중 모든 옵션은 기본 옵션으로 한다.

+추가로 설치하면 좋은 것
https://tortoisegit.org/  

## 2. SSH 설정
[4.3 Git 서버 - SSH 공개키 만들기](https://git-scm.com/book/ko/v2/Git-%EC%84%9C%EB%B2%84-SSH-%EA%B3%B5%EA%B0%9C%ED%82%A4-%EB%A7%8C%EB%93%A4%EA%B8%B0) 를 참고
1. Windows 에서 `git bash` 를 검색해 실행한다.
2. `ssh-keygen` 를 입력, Enter 키를 눌러 실행하고, passward 를 물어보더라도 Enter 만 눌러 넘어간다.
3. `cat ~/.ssh/id_rsa.pub`를 입력, 실행하여 나온 텍스트를 드래그 하여 우클릭 > `Copy` 한다.
4. gitlab 웹페이지로 돌아온다. 로그인이 되어 있어야 한다.
5. 오른쪽 상단에 있는 자신의 프로필 > Setting > SSH and GPG keys 순으로 찾아간다.
6. 'New SSH key' 를 눌러, 3번 과정에서 복사했던 텍스트를 'Key' 란에 붙여넣기한다. 'Title' 란 은 채워넣지 않아도 좋다.
## 3. 프로젝트 받기
최초로 작업물을 받는 과정이다. 여기서는 clone 이라고 부른다.  
1. 작업자가 본인의 PC에서 파일 탐색기를 열어, 프로젝트를 받고자 하는 폴더 위치로 찾아간다. 마우스 우클릭 > git bash.. 를 실행한다.
2. bash 창이 열리면 `git clone git@github.com:Dayeun/R1.git` 를 실행한다.