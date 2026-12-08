# digital-image-processing
Digital Image Processing Practice

디지털 영상처리 수업 실습을 장별 코랩(Colab) 노트북으로 정리한 저장소입니다.
연습 번호는 강의 슬라이드의 번호를 그대로 따릅니다.

## 장별 실습

| 노트북 | 내용 | 연습 |
|---|---|---|
| [ch01](ch01.ipynb) | 디지털 영상처리의 개요: 영상 불러오기·저장 | – |
| [ch02](ch02.ipynb) | 영상의 표현: RGB, HSV 채널 분리 | – |
| [ch03](ch03.ipynb) | 영상의 산술 및 논리 연산: 더하기·빼기·곱하기·나누기, 결합, AND·OR, 반전, 마스크 응용, 비트 평면 | 3-1 ~ 3-12 |
| [ch04](ch04.ipynb) | 영상의 화질 향상: 히스토그램, 임계값(단일·전역·적응적), 스트레칭, 평활화 | 4-1 ~ 4-6 |
| [ch05](ch05.ipynb) | 공간적 필터링 (2): 가우시안 필터, 보존 스무딩, 언샤프 필터 | 5-4 ~ 5-6 |
| [ch06](ch06.ipynb) | 특징 검출 (에지): 로버트 크로스, 소벨, 프르윗, 캐니, 라플라시안, LoG | 6-1 ~ 6-6 |
| [ch07](ch07.ipynb) | 기하학적 변환: 크기(최근접·양선형), 회전, 대칭, 이동, 어파인 | 7-1 ~ 7-6 |
| [ch08](ch08.ipynb) | 모폴로지: 팽창, 침식, 열림, 닫힘, 구조 요소 | 8-1 ~ 8-6 |
| [ch09](ch09.ipynb) | 영상 분석: K-means 군집화, 영역 레이블링, 외곽선 추적 | 9-1 ~ 9-4 |
| [ch11](ch11.ipynb) | 모양 기술자: 크기·둘레·원형율, 신장율, Hu 불변 모멘트 | 10-1 ~ 10-3 |

- 5장은 슬라이드 2부(5-4 ~ 5-6)만 정리했습니다.
- 11장 슬라이드의 연습 번호는 10-1 ~ 10-3으로 표기되어 있어 그대로 두었습니다.
- 8장의 열림 연산 연습은 슬라이드에 "연습 9-5"로 표기되어 있어 노트북에서는 8-5로 정리했습니다.

## 실행 방법

1. 수업 실습 영상(`Images` 폴더의 파일들)을 구글 드라이브 `MyDrive` 바로 아래에 올립니다.
2. 노트북을 코랩에서 열고 셀을 실행합니다. 각 셀은 `drive.mount('/content/gdrive')` 후 `PATH = '/content/gdrive/MyDrive/'`에서 영상을 읽습니다.

ch01, ch02, ch04의 4-1 셀은 `MyDrive/Image_processing/lena.jpg` 경로를 씁니다.

## 사용 영상

| 장 | 영상 |
|---|---|
| ch03 | aero2.bmp, milkdrop.bmp, girl.jpg, camera.bmp, background.bmp, pentagon.bmp, abcdef.bmp, a.bmp, flower.bmp, lena.jpg, lena-mask.bmp |
| ch04 | lena.jpg, cell.bmp, milkdrop.bmp, cell-bright.bmp, aero2.bmp, girl.jpg |
| ch05 | Lena-Gaussian-noise1.jpg, lena.jpg |
| ch06 | lena.jpg, Lena-Gaussian-noise1.jpg |
| ch07 | flower.bmp, airplane.bmp, small-a.bmp |
| ch08 | char.bmp, rice.bmp, milkdrop.bmp, Picture4.png, aero2.bmp |
| ch09 | home3.jpg, abcdef.bmp, milkdrop.bmp |
| ch11 | circle.bmp, airplane.bmp, milkdrop.bmp, Picture1~4.png |
