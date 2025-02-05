# 예약

## 문제
사용자는 예약 신청 및 취소를 할 수 있고, 업체는 예약 승인 및 거절을 할 수 있습니다. <br>
예약 관련 기능을 실행할 때 속도가 느리고, 예약 신청 시에는 약 10초 정도 걸립니다. <br>

|9.29초|
|---|
| <img src="https://github.com/user-attachments/assets/7aef418b-0ae8-4c40-9775-c008685c97cb" weight="700px" height="600px"> |

|7.54초|
|---|
| <img src="https://github.com/user-attachments/assets/0fe65eab-69ed-4ae5-8a7f-287585d78d82" weight="700px" height="600px"> |

|9.57초|
|---|
| <img src="https://github.com/user-attachments/assets/371c0dc9-f712-44fa-b5ef-9c48a42207b7" weight="700px" height="600px"> |

|10.63초|
|---|
| <img src="https://github.com/user-attachments/assets/a1cab815-ebfb-4208-b206-11c4bc80d34c" weight="700px" height="600px"> |

|9.25초|
|---|
| <img src="https://github.com/user-attachments/assets/2003f158-039c-46d1-811a-686697f2020c" weight="700px" height="600px"> |

## 추측
예약 기능 성능이 왜 떨어졌는지 고민해봤습니다. <br>
예약 관련 기능에서 공통적으로 메일 기능을 사용하고 있기 때문에 메일로 인해 예약 성능이 떨어졌다고 추측해봤습니다.

## 해결
쓰레드 풀은 동시에 실행되는 작업을 관리하고, 일정 수의 쓰레드를 재사용하여 자원을 효율적으로 사용합니다. 

쓰레드 풀을 도입해 메일 전송 기능을 비동기 처리하였습니다.
이로 인해, 메일 전송 및 알림 기능이 예약 작업과 별도로 처리 되었기 때문에 응답 시간이 10초에서 1초로 줄었고, 예약 성능이 크게 개선되었습니다.