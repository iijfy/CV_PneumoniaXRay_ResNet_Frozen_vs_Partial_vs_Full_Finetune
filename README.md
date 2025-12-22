# 📣 흉부 X-Ray 기반 폐렴(Pneumonia) 분류 (Transfer Learning & Fine-Tuning 비교)


## 📌 프로젝트 소개
흉부 X-Ray 이미지로 폐렴(PNEUMONIA) 여부를 분류하는 이진 분류 모델을 구축하고,
Transfer Learning에서 Fine-Tuning 범위(분류기만/부분/전체)에 따른 성능 변화를 비교 분석한 프로젝트입니다.

의료 영상 분류는 Accuracy만으로 판단하기 어렵기 때문에,
Accuracy/Precision/Recall/F1-score를 함께 기록하고 해석했습니다.

---

## 데이터
- Chest X-Ray Images (Pneumonia)
- 폴더: train / val / test
- 클래스: NORMAL / PNEUMONIA (2 classes)

---

## 핵심 설계
- 원본 val 샘플이 매우 작아 성능이 낮을것 같고 이에 따른 점수가 낮게 나올것ㅇ로 판단  
  -> train/val/test를 합친 뒤 stratified split(7:1.5:1.5)로 재분할하여 평가 구조 안정화
- 클래스 불균형 가능성  
  -> WeightedRandomSampler 및 train 전용 증강(RandomCrop/Rotation) 적용
- 모델 비교
  - Custom CNN baseline
  - ResNet Transfer Learning
    - Feature Extraction(backbone freeze)
    - Partial Fine-Tuning(일부 레이어 학습)
    - Full Fine-Tuning(전체 학습)

---

## 실험 결과
1) 새로운 Custom CNN
- Test Loss: 0.2286
- Test Accuracy: 0.9134
- Test Precision: 0.9896
- Test Recall: 0.8908
- Test F1-score: 0.9376

2) Transfer Learning (feature extraction)
- Test Loss: 0.2393
- Test Accuracy: 0.9123
- Test Precision: 0.9812
- Test Recall: 0.8970
- Test F1-score: 0.9372

3) Transfer Learning (partial fine-tuning)
- Test Loss: 0.1686
- Test Accuracy: 0.9522
- Test Precision: 0.9934
- Test Recall: 0.9407
- Test F1-score: 0.9663

4) Transfer Learning (full fine-tuning)
- Test Loss: 0.0786
- Test Accuracy: 0.9761
- Test Precision: 0.9874
- Test Recall: 0.9797
- Test F1-score: 0.9836

---

## 🟨 결론
- Feature Extraction은 baseline 대비 큰 차이가 없었고,
- Partial Fine-Tuning부터 전이학습 효과가 뚜렷하게 나타났습니다.
- Full Fine-Tuning이 Accuracy/Recall/F1 모두 가장 균형 잡힌 최고 성능을 보여,
  의료 영상 분류 관점에서 가장 적합한 선택으로 판단했습니다.


