# Notice
> * Spring-Boot는 인터넷이 연결된 환경이어야 함. > Spring-Boot 구축과 빌드 프로젝트가 인터넷환경에서 이뤄짐

## 1ST JDK Install
* JDK 8 이상(11이상 권장) / [link](https://jdk.java.net/18/)
> ![image](https://user-images.githubusercontent.com/26846464/159664872-2393e0da-634b-4209-b559-a5728356740e.png)  
>- 압축 풀고 환경변수 설정  
![image](https://user-images.githubusercontent.com/26846464/159665584-dc221b66-5fab-41f7-9a56-508429b0788c.png)

## 2ND VSCode Extension install
1. Use VSCode Extension
> * Extension Pack for Java
> ![image](https://user-images.githubusercontent.com/26846464/159666341-6756eed3-9272-4738-936f-1ec82f3b1ba4.png)
> * Spring Boot Extension Pack
> ![image](https://user-images.githubusercontent.com/26846464/159666555-db1be579-f448-423c-88cc-3fc1f982c100.png)  
> Install Click!

2. [WEB] Use MS Marketplace : [link](https://marketplace.visualstudio.com/)
> ![image](https://user-images.githubusercontent.com/26846464/159667006-d39e3f56-df30-477e-9ba3-67c0bfc5d0c7.png)

> * Extension Pack for Java : [link](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
> ![image](https://user-images.githubusercontent.com/26846464/159667284-f2ef4527-8df3-4264-be03-8621517ff69e.png)
> ![image](https://user-images.githubusercontent.com/26846464/159667649-06efbfb2-c949-4eaa-91b8-63125e6222a4.png)  
> Download Extension Click

> * Spring Boot Extension Pack : [link](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-boot-dev-pack)
> ![image](https://user-images.githubusercontent.com/26846464/159668486-1921e91f-1ec0-4ca0-bdc8-9873c27841d6.png)
> ![image](https://user-images.githubusercontent.com/26846464/159668530-533db9f4-07c1-4971-9b03-286eebe1942a.png)  
> Download Extension Click

> * Visx Install
> Ctrl + Shift + P > install visx.... 
> ![image](https://user-images.githubusercontent.com/26846464/159668085-56a074ac-0c4b-42d6-9168-89fe1499454e.png)
> ![image](https://user-images.githubusercontent.com/26846464/159668651-6797f31f-f523-4a6f-b5eb-0908eebaa130.png)  
> Install Complete! > VSCode ReBoot

## 3TH Create Spring-Boot Project
> 1. VSCode 
> * Ctrl + Shift + P > spring....
> ![image](https://user-images.githubusercontent.com/26846464/159670601-3ae70e7c-16e5-4b29-abab-b00965448c4a.png)  
> Project Select / 여기서는 maven
> ![image](https://user-images.githubusercontent.com/26846464/159670778-b97f1e01-5e3e-4932-a795-b9cf5f7d6934.png)  
> Spring-Boot Version Select / 여기서는 2.6.4
> ![image](https://user-images.githubusercontent.com/26846464/159670949-8b71175d-c78d-4f54-b0d1-1ace0193ff1a.png)  
> Language Select / 여기서는 JAVA
> ![image](https://user-images.githubusercontent.com/26846464/159671073-f1b6ea6e-e596-44e5-9684-d86aee838f9f.png)  
> Group Id / 여기서는 demo
> ![image](https://user-images.githubusercontent.com/26846464/159671254-c7681ddd-22ca-4346-8a66-693bdf71f457.png)  
> Artifact Id = Project Name / 여기서는 demo
> ![image](https://user-images.githubusercontent.com/26846464/159671414-4a4c3e01-0ed3-4ca9-8dd8-54b2d1a13f4e.png)  
> Pakaging Type / 여기서는 jar
> ![image](https://user-images.githubusercontent.com/26846464/159671546-1c57d858-c51e-422b-bfc4-ac134fcb2b17.png)  
> Java version Select / 여기서는 11
> ![image](https://user-images.githubusercontent.com/26846464/159671719-6fe614f4-7816-4e9d-bcfb-6d2a5a4bac52.png)  
> Chosse dependencies / 여기서는 Spring Web 만 선택
> ![image](https://user-images.githubusercontent.com/26846464/159671899-bb12f9f3-7ae4-4f4e-95ba-02df19cba392.png)  
> Generate into this folder / 프로젝트 생성 경로 지정

> 2. Spring Initializr 
> * Connect to Website(start.spring.io) : [link](https://start.spring.io/)
> ![image](https://user-images.githubusercontent.com/26846464/159812171-8a74db0d-786a-48b6-ab59-a4da944936e1.png)  
> 원하는 구성 설정 후 
> ![image](https://user-images.githubusercontent.com/26846464/159812512-8840db24-328c-45a1-be25-58ba3fe26b0f.png)  
> ![image](https://user-images.githubusercontent.com/26846464/159812562-a6a30371-4ebc-4435-b057-9e490e415872.png)  
> Generate : Zip Download
> Explore And Download 
> ![image](https://user-images.githubusercontent.com/26846464/159812788-1291fb63-acbc-4d52-9240-be52707a4179.png)  
> 압축 풀고 VSCode로 폴더 지정
> ![image](https://user-images.githubusercontent.com/26846464/159813059-6d0b22a8-1476-4e0e-a0cd-0cfdc4b33371.png)  
> ![image](https://user-images.githubusercontent.com/26846464/159813088-7b4e6416-3e3b-4108-965d-053436148fcb.png)  
> ![image](https://user-images.githubusercontent.com/26846464/159813306-1a3507d4-4180-4d17-9116-a0db91a3745b.png)  
> 연동 완료


> * Workspace open  
> ![image](https://user-images.githubusercontent.com/26846464/159672567-73df2735-a264-4d31-8992-7ccc90b44601.png)  
> ![image](https://user-images.githubusercontent.com/26846464/159672964-c25ef322-8a26-4a15-a262-ad91d532f15c.png)  
> 좀 기다리면 환경구축이 완료 됨.(좌측 탐색기에 'target' 디렉토리가 생성되면 구축 완료)  
> ![image](https://user-images.githubusercontent.com/26846464/159673257-8f949416-f59c-44ad-b956-c95060c4d9dc.png)  
> test 로 옮겨서 소스라인에 녹색 화살표를 눌러 테스트 진행  
> ![image](https://user-images.githubusercontent.com/26846464/159673441-2b17226e-67e0-4815-b030-f88fdcdc3f1e.png)  
> 서버 테스트 완료된 모습  