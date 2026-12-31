# ros-line-tracking

ROS 2 Humble 기반 노란선 주행 자율주행 로봇 프로젝트입니다. (Jetson + LEGO Build HAT)

## 기능
- 카메라 영상에서 노란선을 인식해 두 선 사이를 주행 (PD 제어)
- 목적지 선택 (1: 학교, 2: 집) 후 갈림길에서 좌/우회전
- Haar cascade로 정지 표지판을 인식해 정지
- 트랙 지도에 현재 위치를 실시간 표시

## ROS 2 노드
`camera`, `sign`, `lane`, `drive`, `map`

## 저장소 구성
- `src/`: ROS 2 패키지 소스 코드
- `photos/`: 작품 사진

![완성 사진](photos/main.jpg)
## 주행 영상
- [로봇 주행 영상](videos/driving.mp4)
- [로봇 카메라 화면 (차선 인식 · 정지)](videos/camera.mp4)
