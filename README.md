# Jo Siheon (조시헌)

**AI Vision Researcher — 3D Perception & Sensor Fusion**

Camera–LiDAR Sensor Fusion · Point Cloud Upsampling · Depth Estimation & 3D Reconstruction
<sub>(배경: Medical Image Analysis, NLP)</sub>

[![Gmail](https://img.shields.io/badge/Gmail-josehan1234%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:josehan1234@gmail.com)
[![GitHub Pages](https://img.shields.io/badge/Blog-joesiheon496.github.io-181717?style=flat&logo=github&logoColor=white)](https://joesiheon496.github.io/)

---

## 🔬 Research Interests

- **Camera–LiDAR Sensor Fusion** — 멀티모달 representation 학습 (박사과정 @ Hanyang CELOS)
- **Point Cloud Upsampling** — 희소 점군의 조밀 복원 (flow matching 등 생성 모델 기반)
- **Depth Estimation & 3D Reconstruction** — monocular / multi-view depth, point cloud
- <sub>(배경) Medical Image Segmentation·Registration, NLP 기반 특허 분류·검색</sub>

## 📝 Notes / Blog

논문·프로그램 정리 노트 → **[joesiheon496.github.io](https://joesiheon496.github.io/)**

- [Depth Anything 3 — 어떤 뷰에서든 3D 공간 복원](https://joesiheon496.github.io/posts/depth-anything-3/) *(paper)*
- [PUFM++ — Flow Matching으로 점군 업샘플링](https://joesiheon496.github.io/posts/pufm-plus-plus/) *(paper)*
- [Depth Anything 3 비디오 프레임 심도 테스터](https://joesiheon496.github.io/posts/depth-anything-3-video-tester/) *(program)*

---

## Career

### 한양대학교 박사과정 — 전자공학부 CELOS
`2026.02.11 ~ 재학중`

- **Sensor Fusion** (Camera + LiDAR) Representation 연구
- Point cloud upsampling

### 지에스아이 (GSI)
`2024.01.15 ~ 재직중`

- **항만 자동화** 연구 — 컨테이너 착지 감지, 자동 라벨링 등
- **Anti-Lift** — 크레인 하역 시 컨테이너와 함께 트럭 섀시가 들려 올라가는 상황 감지·방지

### 팀바이오
`2023.03.10 ~ 2024.10.31`

- **nn-UNet** 기반 병변 이미지 탐색 (Medical Image Segmentation)
- **VoxelMorph**를 이용한 암 병변 크기 비교 (Deformable Registration)

### 한양대학교 석사과정 — 응용 물리학과 연구실
`2021.03.02 ~ 2023.02.15`

- BERT를 이용한 딥러닝 기반 **특허 자동 분류**
- Contrastive Learning을 이용한 **유사 특허 검색**

---

## Projects

### SensorFusion

Ouster OS1 LiDAR와 카메라 데이터를 융합하는 5단계 파이프라인 GUI 애플리케이션.

### Landed Test Program

컨테이너 착지(landed) 여부 판별 GUI 프로그램.

### Anti-Lift (항만 크레인 자동화)

항만 크레인 하역 과정에서 컨테이너와 함께 트럭 섀시가 들려 올라가는 상황(anti-lift)을 감지·방지하는 자동화 (GSI 항만 자동화 연구).

## Tech Stack

| 분야 | 기술 |
|------|------|
| **Language** | Python 3.10+, TypeScript |
| **CV / 3D** | OpenCV, Open3D, PyVista, PyVistaQt, ouster-sdk |
| **Deep Learning** | PyTorch, Depth Anything 3, Ultralytics YOLOv8, BERT, nn-UNet, VoxelMorph |
| **Methods** | Flow Matching, Contrastive Learning, Deformable Registration |
| **GUI** | PyQt5 |
| **NLP** | HuggingFace Transformers |
| **Scientific** | NumPy, SciPy |
| **Frontend** | React |

---

## Contact

- **Email**: [josehan1234@gmail.com](mailto:josehan1234@gmail.com)
- **Blog**: [joesiheon496.github.io](https://joesiheon496.github.io/)

---

## Personal Projects

### [Parking Lot Monitor — Camera + LiDAR](https://github.com/joesiheon496/parking-lot-monitor)

카메라 1대와 LiDAR 1대로 야외 주차장의 주차칸마다 **빈칸 / 찬칸**을 실시간 판정하는 관제 시스템.

<a href="https://github.com/joesiheon496/parking-lot-monitor"><img src="https://raw.githubusercontent.com/joesiheon496/parking-lot-monitor/main/assets/preview_day.jpg" alt="Parking Lot Monitor — camera / LiDAR / fused view" width="100%"></a>

<sub>왼쪽부터 카메라 + 판정 · LiDAR 단독 · LiDAR + 카메라 색 (초록 = 빈칸, 빨강 = 주차, 흰 점 = LiDAR 높이로 판정한 칸)</sub>

- **Camera–LiDAR 캘리브레이션** — LiDAR 점을 영상 픽셀에 정확히 투영해 점마다 카메라 색을 입힘
- **주차칸 자동 생성** — LiDAR 바닥면 추정 → 탑뷰 변환 → 흰 주차선 검출로 칸 폴리곤 생성 (수작업 없음)
- **점유 판정** — YOLO 차량 세그멘테이션 + 칸 바닥 위로 솟은 LiDAR 점 융합, 가려진 칸과 야간의 어두운 차까지 판정
- **사람 검출 · 웹 실시간 뷰** — 카메라, 3D 점군, 주차칸 맵을 브라우저에서 몇 초마다 갱신
