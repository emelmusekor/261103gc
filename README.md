# 머신러닝 알고리즘 수업 사이트

2026년 11월 머신러닝 수업에서 쓴 실습 사이트입니다. 로지스틱 회귀, 결정트리, 랜덤포레스트, K-NN, SVM이 자료를 나누는 과정을 그림으로 돌려 보고, 같은 자료를 구글 코랩에서 학습시켜 결과를 비교합니다.

- 실험 모음: https://emelmusekor.github.io/261103gc/web/
- 11월 17일 수업: https://emelmusekor.github.io/261103gc/web/class/20261117/

## 폴더

| 폴더 | 내용 |
|---|---|
| `web/labs/` | 진로 추천, 드론 센서, 의복 도감, 1894 사료, 수학, 자세 인식, 평균과 가능성 실험실 |
| `web/class/20261117/` | 알고리즘 다섯 개의 설명과 움직임, 공통 데이터, 결과 비교 |
| `web/class/20261117/downloads/` | 코랩에 붙여 넣는 파이썬 코드, CSV, 참고 결과 |
| `scripts/` | 코랩 자료와 페이지를 만들고 검사하는 스크립트 |
| `test/` | 계산과 화면 시험 |

## 고치기

알고리즘별 실험 설정은 `scripts/algorithm_experiments.py`에 있습니다. 설정이나 CSV를 바꾸면 아래 순서로 다시 만들고 검사합니다. 파이썬에 numpy, pandas, scikit-learn이 있어야 합니다.

```text
python scripts/build-colab-materials.py
python scripts/build-colab-pages.py
python scripts/check-colab-variants.py
python scripts/check-colab-experiments.py
node scripts/check.cjs
node --test test/*.test.mjs
```

첫 명령이 CSV의 목록 파일(manifest)과 SHA256, 참고 결과를 함께 새로 만듭니다. 줄 끝 글자는 `.gitattributes`에서 정합니다. main 브랜치에 올리면 위 주소에 반영됩니다.

## 자료

공통 데이터는 UCI Student Performance의 `student-por.csv`에서 입력 다섯 개와 정답을 뽑아 만들었습니다. 학습 389, 검증 130, 최종 보관 130으로 나누었고, 기본 실행에서는 최종 보관 자료를 평가하지 않습니다. 원자료는 Cortez(2008), https://doi.org/10.24432/C5TG7T, CC BY 4.0입니다.

화면의 움직임에는 원리를 보여 주려고 만든 2차원 가상 자료를 씁니다. SVM은 화면에서 gamma=2, 코랩에서 gamma=scale이고, 랜덤포레스트의 나무는 화면에서 5개, 코랩에서 100개입니다.

학생의 기록과 결과 파일은 브라우저 안에서만 처리합니다. 이름, 학번, API 키는 모으지 않습니다.
