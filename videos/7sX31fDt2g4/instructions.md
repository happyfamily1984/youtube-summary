### 부동산 영상에 AI 가상 스테이징 애니메이션을 적용하려면

1. 파이널 컷 프로(Final Cut Pro) 타임라인에 영상 클립을 올리고 사용할 시작·종료 지점을 트리밍.
2. Hue/Saturation 곡선에서 노란색(Yellow) 값을 낮춰 색보정 진행.
3. 120fps 클립 속도를 75% 감속하고, 애니메이션 시작 전 앞부분에 스피드 램프(Speed Ramp) 적용.  
   주의: 카메라 이동 속도가 일정해야 AI 모션 오류가 없으므로, AI 애니메이션 시작 구간에는 이즈(Ease) 핸들이 들어가지 않도록 설정.
4. 애니메이션 시작 지점과 종료 지점에 각각 단축키 `M`으로 마커를 지정하고 스틸 프레임으로 내보내기(Export).
5. higsfield.ai에 접속하여 'Nano Banana' 선택 후, 종료 지점 스틸 프레임을 업로드.
6. 프롬프트에 공간에 맞춘 가구 생성 명령어(예: "Furnish dining room with modern furniture, including a glass round dining table and all matching chairs under the chandelier. Everything should be proportional to the room. The furniture should be modern and elegant with a complimentary rug underneath.")를 입력하고 스테이징 이미지 생성.
7. Higsfield 상단 Video 메뉴에서 'Kling 2.5' 모델 선택.
8. 'Start Frame'에 시작 스틸 프레임을, 'End Frame'에 6단계에서 생성한 가상 스테이징 이미지를 업로드.
9. 프롬프트 입력창에 가구 배치 동작과 카메라 이동 방향(예: "Each piece of furniture pops up and falls into place one by one. The camera has a smooth forward motion.", 후진 영상일 경우 "smooth backward motion")을 입력하고 5초(5-second) 비디오 생성 후 다운로드.
10. 다운로드한 비디오를 파이널 컷 프로 타임라인의 마커 구간에 배치하여 원본 클립과 정렬.
11. 비디오 인스펙터의 Global 노출(Exposure) 값을 `-7`로 낮춰 원본과 밝기 일치.
12. 원본 클립과 AI 생성 클립 접합부에 단축키 `Command + T`를 눌러 교차 디졸브(Cross Dissolve) 적용.
13. 애니메이션 종료 지점 클립을 감속하고 2~3프레임을 잘라낸 뒤, 바운스 전환 효과(Bounce Transition: Vertical Bounce 제거, Horizontal Shake 10, Cycle 1) 적용.
14. 클립 뒷부분에 스피드 램프를 걸어 다음 장면으로 연결.
15. (선택 부메랑 연출 시) `Option`을 누른 채 드래그하여 복사한 후 `Option + G`로 컴파운드 클립 생성 → 단축키 `Shift + W`를 눌러 역재생(Reverse) 설정.
16. 클립 전체에 모션 블러(Motion Blur) 효과 적용.
