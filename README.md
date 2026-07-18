# Korean Corporate Financial Risk Prediction

한국 기업의 재무제표와 수시공시 데이터를 활용해 재무위험을 예측하는 미니프로젝트입니다.

## Folder Structure

- `notebooks/`: 데이터 전처리, 라벨링, 변수 생성, 모델 학습 노트북
- `data/org_data/`: 원본 데이터
- `data/preprocess_data/`: 전처리 및 통합 중간 데이터
- `data/train_data/`: 모델 학습용 최종 데이터
- `docs/`: 발표자료와 발표 스크립트
- `references/`: 프로젝트 안내 자료와 예시 자료
- `archive/`: 사용하지 않는 코드 보관

## Notebook Order

1. `01_*.ipynb`: 재무제표 및 손익계산서 샘플링/통합
2. `02_*.ipynb`: 수시공시 데이터 통합 및 1차 라벨링
3. `03_*.ipynb`: 수시공시, 손익계산서, 재무제표 통합
4. `04_*.ipynb`: 독립변수 비율 계산 및 결측치 처리
5. `05_*.ipynb`: 분류 모델 학습 및 비교
