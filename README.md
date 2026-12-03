# 골프 스윙 분석

MediaPipe로 스윙 영상에서 자세를 추출해 분석 영상을 만들어 주는 Flask 서버입니다. [공동주택 통합관리 시스템](https://github.com/GMLRJS/finalProj)의 스크린골프 이용내역 화면과 연동했습니다.

- 스윙 영상을 올리면 MediaPipe Pose로 관절 랜드마크를 그려 분석 영상으로 돌려줌
- 양쪽 귀 좌표로 머리 중심을 잡고, 첫 프레임 기준에서 벗어나면 빨간 원으로 표시해 헤드업을 확인
- 이미 분석한 날짜는 저장된 영상을 바로 보여줌

**기술**: Python · Flask · MediaPipe · OpenCV
