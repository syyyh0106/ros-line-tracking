# ros-line-tracking

ROS 기반 차선 추적 및 정지 제어 자율주행자동차 구현 프로젝트입니다.

## 개요
- 카메라 영상 기반 노란선 차선 인식 및 횡단보도 정지 판단
- PID 제어를 통한 조향·주행 출력 생성 및 모터 제어 연동
- 주요 노드: `/keyboard_node`, `/drive_node`, `/motor_ctrl`

## 저장소 구성
- `src/`: ROS 노드 및 제어 소스 코드
- `docs/`: 설계 메모 및 실험 기록
- `photos/`: 주행 테스트 및 실행 화면 캡처
