# FTC 로봇 Pedro Pathing 설정

FTC 로봇의 경로 추종 라이브러리 **Pedro Pathing** 설정 파일입니다.
메카넘 드라이브와 goBILDA Pinpoint 오도메트리를 사용하는 로봇에 맞춰 상수를 튜닝했습니다.

- 언어: Java (FTC SDK, Pedro Pathing)
- Claude AI는 github 정리에만 사용, 코드 작성에는 미사용함.

```
pedroPathing/
  Constants.java   # 로봇에 맞춘 Follower·드라이브·로컬라이저 상수
  Tuning.java      # 튜닝용 OpMode 모음 (Pedro Pathing Quickstart 제공 코드)
```

## Constants.java

| 항목 | 내용 |
|---|---|
| Follower | 질량 11.2, 전/측방 Zero Power Acceleration, Translational PIDF 계수 |
| 드라이브 | 메카넘 모터 4개(`mtr_lf`, `mtr_lr`, `mtr_rf`, `mtr_rr`) 이름·방향, x/y 최대 속도 |
| 로컬라이저 | goBILDA Pinpoint (4-bar pod), 포드 위치·엔코더 방향 |
| 경로 제약 | `PathConstraints(0.99, 100, 1, 1)` |

속도·가속도 값은 `Tuning.java`의 자동 튜너(Forward/Lateral Velocity, Zero Power Acceleration)로 측정한 값입니다.

## Tuning.java

Pedro Pathing Quickstart에 포함된 튜닝 코드입니다 (작성자: Baron Henderson, 20077 The Indubitables).
Driver Station에서 `Tuning` OpMode를 선택하면 Localization / Automatic / Manual 튜너와 테스트 경로(Line, Triangle, Circle)를 실행할 수 있습니다.

## 사용 방법

FTC SDK 프로젝트의 `TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/` 에 두 파일을 넣고,
`build.gradle`에 Pedro Pathing 의존성을 추가한 뒤 빌드합니다.
