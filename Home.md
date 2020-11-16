## DB설정 방법
1. **Hostname**: 192.168.1.22
2. **Port**: 3306
3. **Username**: team2_db
4. **Password**: Store in Vault 클릭 후 abcd1234
5. **Default Schema** : team_db

## 카페24로그인 정보
1. ID : itwillbs6
2. PW: itwillbs8030909

## 파일질라 설정 방법(ftp프로그램이용)
1. 호스트 : itwillbs6.cafe24.com
2. 사용자명 : itwillbs6
3. 비밀번호 : itwillbs8030909

## 업로드 위치
1. WAR파일 ftp 업로드 위치 : /tomcat/webapps 파일올리기
2. DB파일 ftp 업로드 위치 : /  파일올리기 

## 파일생성방법
### WAR
1. context.xml  수정
- url="jdbc:mysql://localhost/itwillbs5"
- username="itwillbs5"
- password="itwillbs8030909"
- => Model2.war 만들기 
- => ftp 위치 /tomcat/webapps 파일올리기

### DB
워크벤치 - Server - Export => ....sql 

### 웹주소 http://itwillbs6.cafe24.com/
### id : itwillbs6
### pass : it8030909
### mysql/ftp pass : itwillbs8030909



