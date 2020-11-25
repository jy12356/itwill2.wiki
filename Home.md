## DB설정 방법
1. **Hostname**: 192.168.1.22
2. **Port**: 3306
3. **Username**: team2_db
4. **Password**: Store in Vault 클릭 후 abcd1234
5. **Default Schema** : team_db

## 카페24로그인 정보
1. ID : itwillbs6
2. PW: itwillbs8030909

## 쁘띠 접속 정보(putty.exe 프로그램,DB백업/복구, 웹서버 시작/종료)
1. 호스트네임 : itwillbs6.cafe24.com - open
2. login : itwillbs6
3. password : itwillbs8030909
4. POST번호 : 22
 
### 사용방법(명령어)
1. 현위치 : pwd
2. 파일목록 : ls
3. 폴더이동 : cd tomcat
4. 폴더이동 : cd bin
5. ./shutdown.sh
6. ./startup.sh
7. 상위폴더이동 : cd ..
8. 뒤로가기 : cd



## 파일질라 설정 방법(ftp프로그램이용)
1. 호스트 : itwillbs6.cafe24.com
2. 사용자명 : itwillbs6
3. 비밀번호 : itwillbs8030909
4. PORT번호 : 21

## 업로드 위치
1. WAR파일 ftp 업로드 위치 : /tomcat/webapps 파일올리기
2. DB파일 ftp 업로드 위치 : /  파일올리기 

## 파일생성방법
### WAR
1. context.xml  수정
- url="jdbc:mysql://localhost/itwillbs6"
- username="itwillbs6"
- password="itwillbs8030909"
- => Model2.war 만들기 
- => ftp 위치 /tomcat/webapps 파일올리기

### DB
워크벤치 - Server - Export => ....sql 

### 웹주소 http://itwillbs6.cafe24.com/MODEL2/Main.book
### id : itwillbs6
### pass : it8030909
### mysql/ftp pass : itwillbs8030909

CAFE24에서 계정관리에서 DB백업파일



