# 종인

>**꼭 이대로 하라는 것 절대 아님. 다른 좋은 방법이 있으면 다른 방법으로 해도 무관.**

## 할 일

- (선택)블루투스 전송방식에 대해 공부
>이 부분은 필요 없다고 생각할수도 있는데 WiFi방식 소켓통신에서 IP나 Port로 구분하듯이 블루투스도 너네가 `xx:xx:xx:xx:xx:xx`처럼 봤던 맥주소나 `uuid` 프로토콜 등 어떤거 쓸 지 정하고 그 프로토콜이 맞아야 연결이 될거야. (근영이 보는 예제는 uuid방식, 그래서 네 폰에 깔아준 앱으로 라즈베리파이랑 연결이 안 될거야. 아래 참고)
>- [[안드로이드] 블루투스 프로토콜 UUID 리스트](http://dsnight.tistory.com/13)
>- [스마트폰과 임베디드 기기 통신할때 알맞은 UUID 설정하는 법](http://victor8481.tistory.com/287)
- 라즈베리파이에 블루투스 서버 프로그래밍

## 참고

- [Bluetooth using C (BlueZ) on Raspberry pi3 won't write to Android. Read is fine](https://stackoverflow.com/questions/39049912/bluetooth-using-c-bluez-on-raspberry-pi3-wont-write-to-android-read-is-fine) 
>일단 읽기는 된다니까 읽는 부분 참고하면 되겠지?