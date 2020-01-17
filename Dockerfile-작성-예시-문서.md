# Dockerfile example
### Dockerfile 예시 문서 입니다.
```
FROM openjdk:8

ADD execution1 /usr01/mesad/smartMS/app/conf/executions
ADD execution /usr01/mesad/smartMS/app/lib/executions
ADD cmd /usr01/mesad/smartM/cmd
ADD Logs /usr01/mesad/smartM/Logs
ADD data /usr01/mesad/smartM/data

ADD tibad /usr01/tibad
ADD .bash_profile_tico /usr01/tibad
ADD .bash_profile     /usr01

ADD startTest.sh /usr01/mesad/smartMS/cmd

ENV PATH=$PATH:$HOME/.local/bin:$HOME/bin

ENV ORACLE_SID=M16MESQ
ENV ORACLE_HOME=/usr01/oracle/product/19.3
ENV ORACLE_LIB=$ORACLE_HOME/lib

ENV TIBCO_HOME=/usr01/tibad/tibc

ENV TIBRV_HOME=$TIBO_HOME/tibr/8.4
ENV PATH=$TIBR_HOME/bin:$PATH
ENV TIBinc=$TIBR_HOME/include/tibr
ENV TIBlib=$TIBR_HOME/lib

ENV LD_LIBRARY_PATH=$TIBR_HOME/lib:$TIBR_HOME/lib/64:$LD_LIBRARY_PATH

WORKDIR /usr01/mesad/smartME/cmd

ENTRYPOINT ["bash", "startTest.sh"]

LABEL version="1.0.0"

```
- - -
### Dockerfile 작성에 사용한 명령어
* FROM : 이미지를 생성할 때 사용할 기반 이미지를 지정한다. 예제에서는 openjdk:8 이미지를 사용.
* ADD : ADD는 파일을 이미지에 추가하는 명령어
>`ADD <복사할 파일 경로> <이미지에서 파일이 위치할 경로> 형식`
* ENV : 이미지에서 사용할 환경 변수 값을 지정
>`ENV <환경 변수> <값> 형식 환경 변수를 사용할 때는 $를 사용`
* WORKDIR : 작업 디렉토리를 지정한다. 해당 디렉토리가 없으면 새로 생성한다. 작업 디렉토리를 지정하면 그 이후 명령어는 해당 디렉토리를 기준으로 동작한다.  
WORKDIR은 RUN, CMD, ENTRYPOINT의 명령이 실행될 디렉터리를 설정 
>`WORKDIR <경로>`
* COPY : 파일이나 폴더를 이미지에 복사 ADD와 달리 COPY는 압축 파일을 추가할때 압축을 해제하지 않고 파일 URL도 사용불가
>`COPY <복사할 파일 경로> <이미지에서 파일이 위치할 경로>`
* ENTRYPOINT : 컨테이너를 구동할 때 실행할 스크립트 또는 명령어를 실행
>`ENTRYPOINT <명령>`

- - -

참고 URL 🥇  [ 가장 빨리 만나는 도커(Docker) ](http://pyrasis.com/private/2014/11/30/publish-docker-for-the-really-impatient-book)
