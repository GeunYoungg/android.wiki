# Android
**졸업작품을 위한 안드로이드 앱 만들기 프로젝트**

><del>아래 진도 1.2랑 2.1 정독 ([참고](#참고)에 블루투스 예제 있음.)</del>

>2017.05.21(일) 예정 이였으나 밀림. 진도 3.

>2017.05.23(화) - 앞으로 할 일 정리함. **(꼭 이대로 하라는 것 절대 아님. 다른 좋은 방법이 있으면 다른 방법으로 해도 무관.)**
> - [근영 - [Client]블루투스 앱 연결시켜보기](./geunyongg.md)
> - [종인 - [Server]라즈베리파이 서버 코드 작성](./jongin.md)

## 진도

1. 안드로이드 폰에 Hello World 찍기
    1) [Android 프로젝트 생성](https://developer.android.com/training/basics/firstapp/creating-project.html?hl=ko)
    2) [실제 기기에서 실행](https://developer.android.com/training/basics/firstapp/running-app.html?hl=ko#RealDevice) - 여기까지만 해봐도 됨.
    3) [간단한 사용자 인터페이스 구축](https://developer.android.com/training/basics/firstapp/building-ui.html?hl=ko)
    4) [안드로이드 공식 블루투스 문서][안드로이드 공식 블루투스 문서]
2. 블루투스 원리 이해
    1. [네이버 블로그 - 블루투스(Bluetooth)의 원리와 이해](http://m.blog.naver.com/k_dynamic/220433232743)
- <del>변수의 scope와 static ~ 오버라이딩 실습까지</del> 클래스까지 다 했다. 자바 끝(2017-04-28-금)
- 5월 1주 안드로이드 시작
    - 메소드 몇개 추가해보고
    - layout 스타일링 연습시켜보자.
3. 블루투스 앱 만들기
    1. [안드로이드 공식 블루투스 API가이드](https://developer.android.com/guide/topics/connectivity/bluetooth.html?hl=ko)
    2. [안드로이드 공식 블루투스 채팅 예제](https://github.com/googlesamples/android-BluetoothChat)
        - [안드로이드 공식 예제 사이트](https://developer.android.com/samples/index.html?hl=ko) - 여기서 bluetooth 검색하면 관련된 예제 나옴.

[자바 개발환경 구축](http://tryhelloworld.co.kr/courses/자바-입문/lessons/자바-개발환경-구축) <- 이거 미리 설치해보기
* [스터디계획](./study/study-plan.md) **2017.03.27 업데이트**
* [스터디기록](./study/study-record.md) **2017.03.27 업데이트**
## 목표

이 프로젝트 저장소에 블루투스 연동 안드로이드 앱이 올라오는 것

## 생각해볼 것

1. 피드백
    1. 필요한 이유
        * 우리가 제대로 진행하고 있나 확인하기 위해
    2. 방법
        1. 깃헙
        2. 카톡
    3. 주기
        * 주 1회?
2. 공부방법
    1. 인터넷강의
    2. 책
    3. 스터디방식
        1. 코드리뷰
            * 서로 같은 강의를 듣거나 같은 주제를 공부하고 서로의 코드를 확인함.
        2. 과외
            * 내가 주도적으로 계획을 세워서 과외하듯이 간단한 예제와 숙제 병행
            * [참고(친구 프로그래밍 과외 해줬던거)](https://github.com/qvil/Python)
3. 정보의 기록
    1. 필요한 이유
        * 블루투스 통신 방식이라던가 꼭 코딩에 관련된 것이 아니여도 캡스톤 발표에 필요할 것임
    2. 방법
        * 자신에게 편한 방법으로 공부한거 잘 정리하길

## 할 일

1. 빌드환경설정
2. 자바 안드로이드 공부
3. 안드로이드 앱 만들기

### 1. 빌드환경설정
* [Android Studio 설치](https://developer.android.com/studio/install.html?hl=ko)
* [첫 앱 빌드](https://developer.android.com/training/basics/firstapp/index.html?hl=ko)
  * [에뮬레이터에서 실행](https://developer.android.com/training/basics/firstapp/running-app.html?hl=ko#Emulator) 까지 해볼 것
  
### 2. 자바 안드로이드 공부

* [안드로이드 개발자 공식포럼](https://developer.android.com/training/index.html)
  * 개인적으로 가장 중요하다고 생각해 한글 번역이 일부 되어있지만 공식사이트에 나온대로 하는게 최신 업데이트도 반영되고(인터넷 강의는 시간이 오래되면 안 맞는게 많아) 좋아! 이건 꼭 훑어라도 보길 바래
* [초보부터 개발자 취업까지!! 실전 자바 강좌](https://www.inflearn.com/course/%EC%8B%A4%EC%A0%84-%EC%9E%90%EB%B0%94-%EA%B0%95%EC%A2%8C/)
  * 인프런이라는 곳에서 사람들이 제일 많이 들은 자바 강좌야 이거 들을거면 섹션2 자바 기본까지만 들으면 될 것 같아.
* [예제로 배우는 안드로이드 ANDROID](https://kairo96.gitbooks.io/android/content/ch0.html)

* [Do it! 안드로이드](https://www.youtube.com/watch?v=xO1TlHzZHFU)
  * 교재 동영상 강의 지인이 봤는데 도움 많이 된대! 나는 이거 보려고 ㅋㅋ

### 3. 안드로이드 앱 만들기

추후에 올림.

## 피드백

### 깃헙댓글 다는법

![](img/image1.png)
![](img/image2.png)
![](img/image3.png)

### 깃헙 사용방법
[git 사용방법](./git.md)

## 참고

- [블루투스 기초](http://www.hardcopyworld.com/ngine/aduino/index.php/archives/2101)
- <del>[[아두이노] 블루투스로 컨트롤하는 무선조종 자동차](http://deneb21.tistory.com/311)</del>
- [Raspberry pi 3와 Android간에 bluetooth 태스트 ( 문자열 주고 받기 )](http://webnautes.tistory.com/995)

<!-- 링크 -->
[안드로이드 공식 블루투스 문서]: https://developer.android.com/guide/topics/connectivity/bluetooth.html