전제조건 : jdk/jre 설치, path 등 완료
https://www.jamf.com/jamf-nation/articles/348/configuring-the-java_home-and-jre_home-environment-variables-on-a-windows-server

0. Reference URL : 
- https://m.blog.naver.com/PostView.nhn?blogId=pooh4880&logNo=220548546139&proxyReferer=&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F
- https://ihong5.wordpress.com/2014/07/07/how-to-install-and-setup-apache-zookeeper-standalone-windows/

0. Zookeeper HOME 환경변수 설정 ZOOKEEPER_HOME = D:\SWTools\zookeeper\zookeeper-3.4.11\data
1. Zookeeper 파일 : http://apache.mirror.cdnetworks.com/zookeeper/
2. Create zookeeper directory (e.g. C:\Dev\zookeeper\zookeeper-3.4.13)
3. Extract contents of Zookeeper downloaded file to above directory
4. Create a 'data' directory for Zookeeper (e.g. dataDir=/Dev/zookeeper/zookeeper-3.4.13/data)
5. Copy <zookeeperDir>\conf\zoo_sample.cfg to <zookeeperDir>\conf\zoo.cfg
6. Edit zoo.cfg and set dataDir to the 'data' directory created above
   For instance (note forward slashes): 
     dataDir=C:\Dev\zookeeper\zookeeper-3.4.13\data
   - 설정 옵션
    tickTime : 주키퍼가 사용되는 세션 아웃 타임을 설정하게 됩니다.
    dataDir : 스냅샷, 로그가 저장되는 로컬디스크 패스
    clientPort : 주키퍼가 사용 할 포트
7. Edit <zookeeperDir>\conf\log4j.properties:
    - Uncomment the following line by removing # in front: 
      zookeeper.root.logger=DEBUG, CONSOLE, ROLLINGFILE 
8. Start Zookeper server by running <zookeeperDir>\bin\zkServer.cmd
9. You should see the server running and a zookeeper.log file in <zookeeperDir>







10. 정상적으로 CMD창이 유지되지 않는다면, /bin폴더에 zookeeper.txt 파일이 생성되는데요.

내용을 확인해보시면 쉽게 해결할수 있습니다.
