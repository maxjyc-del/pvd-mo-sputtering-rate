# Mo 스퍼터링 증착속도 예측: 공개 데이터 모델의 장비 전이와 실험 검증

Sandia National Laboratories의 Mo 박막 공개 데이터(27개 레시피)로 증착속도 모델을 만들고, 이 모델을 **서강대 나노팹센터 DC 마그네트론 스퍼터**에 옮겨 Mo 2000 Å 증착 시간을 예측한 프로젝트입니다. 실측점 하나로 보정한 뒤, 보정에 쓰지 않은 독립 조건에서 검증했습니다.

- **기간:** 2026.09 ~ 2026.12
- **형태:** PRIME(화공생명공학) × Parrot(서강대 데이터 사이언스 학회) 연합 프로젝트, 6명
- **결과:** 모델을 다른 장비에 그대로 옮기면 예측오차가 −70.1%였지만, 실측점 하나로 보정한 뒤에는 독립 검증 조건에서 −6.7%로 줄었습니다. 목표였던 ±5%에는 미달했습니다.

## 내 역할 (Parrot, 모델링 담당)

- **Model v1 구현:** M1 Power-law와 GP 잔차 보정을 합친 하이브리드 모델을 만들고 검증했습니다. 검증은 LOO, GroupKFold, Leave-One-Power-Out, 누수 점검으로 했습니다.
- **모델 선정:** 10개 후보 모델(물리식, 통계, ML)을 비교하고 물리 타당성 기준을 적용해 M1을 골랐습니다.
- **보정:** 실험 A 실측값으로 보정계수 α를 계산하는 코드를 작성했고, 이를 적용한 것이 Model v2입니다.
- **검증 분석:** 실험 B 데이터로 Model v1과 v2의 예측오차를 비교했습니다.

레시피 탐색 코드, 웨트랩 실험, SIMTRA 계산, AFM 분석은 팀원들이 담당했습니다.

## 파이프라인

```mermaid
flowchart LR
    A[Sandia 데이터<br/>81 wafer → 27 recipe] --> B[EDA]
    B --> C[Model v1<br/>M1 + GP 하이브리드]
    C --> D[서강대 장비 환산<br/>전력밀도 ×3.99, 기하 보정 K]
    D --> E[실험 A 보정<br/>α = 3.118 → Model v2]
    E --> F[레시피 탐색<br/>Top 5]
    E --> G[실험 B 독립 검증<br/>−70.1% → −6.7%]
```

## 1. 데이터와 EDA

- **데이터:** Power 3수준(100, 500, 750 W) × Ar 압력 9수준(2~23 mTorr)으로 웨이퍼가 81장입니다. 같은 레시피의 웨이퍼 3장은 두께와 시간이 같은 값이어서, 학습 단위를 **레시피 27개**로 집계했습니다. 81행을 그대로 쓰면 같은 값이 train과 test에 동시에 들어가는 누수가 생깁니다.
- **증착속도:** Power 영향이 큽니다. 100 → 750 W에서 약 5.5배로 늘어나는 반면, 압력 2 → 23 mTorr에서는 +16~24%에 그칩니다. 실측 전력(V×I) 기준으로 보면 거의 정비례합니다. 설정 100 W일 때 실측은 약 130 W였습니다.
- **막 물성:** 압력의 영향을 크게 받습니다. 비저항은 압력에 따라 10~37배 증가하고, 응력은 압축 → 최대 인장(약 1,300 MPa) → 0 부근으로 변합니다.

![EDA: 설정 Power와 실측 V×I 기준 증착속도](figures/eda_power_vs_rate.png)
![EDA: 비저항, 초기 응력, 응력 변화](figures/eda_film_quality.png)

## 2. Model v1: M1 + GP 하이브리드

$$\text{Rate} = 0.648 \times P^{0.84} \times p^{0.08} \quad (\text{M1, log 선형회귀})$$

$$\text{Model v1} = K \times \text{M1} \times \exp(\text{GP 잔차 보정}), \quad \text{GP는 } p \ge 5\text{ mTorr에서만 적용}$$

**왜 M1인가.** Power가 3수준뿐이라 유연한 모델일수록 학습한 점만 외우고, 처음 보는 Power에서 크게 틀렸습니다. 아래 표의 "새 압력"은 레시피 단위 GroupKFold MAPE, "새 Power"는 Power 하나를 통째로 빼고 학습했을 때의 MAPE입니다.

| 모델 묶음 | 새 압력 | 새 Power | 결과 |
|---|---|---|---|
| 물리식 (M1 외 3개) | 4.4~4.8% | 11~12% | 통과, 가장 단순한 M1이 1위 |
| 2차 다항식 | 3.5% | 19% | 탈락: Power 3수준에 곡선을 억지로 맞춤 |
| ML (GP, SVR, RF, GBM) | 2.8~3.6% | 17~48% | 탈락: 계단형 예측이거나 오차가 큼 |

물리 타당성 기준은 세 가지입니다. 셋을 모두 통과한 모델만 순위를 매겼습니다.
1. Power가 오르면 Rate도 올라야 합니다.
2. 예측이 계단형이면 안 됩니다.
3. Power 하나를 빼고 학습해도 그 Power의 오차가 15% 이하여야 합니다.

![Power sweep: 물리식은 매끄럽고, 트리 모델은 계단형](figures/model_comparison_power_sweep.png)

**GP 보정.** M1의 오차는 무작위가 아니라 규칙적이었습니다. 중간 압력에서 500 W는 낮게, 750 W는 높게 예측했습니다. 그래서 M1의 log 잔차를 GP로 학습해 보정했습니다.

| 지표 (GroupKFold 5-fold × 5회) | M1 | 하이브리드 |
|---|---|---|
| MAPE | 4.38% | 2.70% |
| 최대 오차 | 11.6% | 7.0% |
| ±5% 적중률 | 62% | 88% |
| R² | 0.983 | 0.994 |

![하이브리드 out-of-fold 예측과 레시피별 오차](figures/model_v1_cv_diagnostics.png)

## 3. 장비 환산과 실험 A 보정

| 단계 | 방법 | 값 |
|---|---|---|
| 입력 환산 | 타깃 면적비만큼 Power 확대 (같은 전력밀도) | $(20.3 / 10.16)^2 = 3.99$ |
| 출력 보정 | 웨이퍼 중심 도달 비율 $\eta = R^2/(R^2+L^2)$의 비 | $K = 0.152 / 0.546 = 0.278$ |
| 실측 보정 | 실험 A (150 W, 8 mTorr, 2,290 s, AFM 두께 546 nm) | $\alpha = 143.06 / 45.88 = 3.118$ |

α가 3을 넘었다는 것은 기하 보정만으로는 장비 차이를 설명할 수 없다는 뜻입니다. 그래서 $\text{Model v2} = \alpha \times \text{Model v1}$로 정의했습니다.

## 4. 레시피 탐색 (Model v2)

후보 392개 중 기존 실험과 비슷한 136개를 제외하고, 남은 256개를 평가했습니다. 보정점에서 멀어질수록 예상 오차가 커지도록 반영해, ±5% 달성 확률로 순위를 매겼습니다.

| 순위 | W | mTorr | 2000 Å 시간 | ±5% 확률 |
|---|---|---|---|---|
| 1 | 135 | 5 | 15:31 | 74% |
| 2 | 155 | 5 | 14:16 | 70% |
| 3 | 175 | 8 | 13:06 | 68% |
| 4 | 175 | 6 | 13:19 | 66% |
| 5 | 175 | 13 | 12:25 | 64% |

![레시피 탐색 지도](figures/recipe_search_map.png)

## 5. 실험 B 독립 검증

검증 조건은 130 W, 16 mTorr, 900 s입니다. 이 조건은 보정과 레시피 선정에 쓰지 않았습니다. 실측 증착속도는 154.67 Å/min이었습니다.

| | Model v1 | Model v2 (M1만) | Model v2 (하이브리드) |
|---|---|---|---|
| 예측 (Å/min) | 46.3 | 134.4 | 144.2 |
| 실측 대비 오차 | −70.1% | −13.1% | **−6.7%** |

- −6.7%는 사전에 추정한 1σ(6.7%)와 같은 수준입니다.
- 실험 B 실측으로 역산한 α는 3.344로, 실험 A보다 +7.2% 큽니다. 이 값은 확인용으로만 계산했고 모델에는 반영하지 않았습니다.
- 남은 오차는 압력 의존성으로 설명할 수 있습니다. 실험 B를 맞추려면 압력 지수가 0.083에서 약 0.18로 커져야 합니다.

![실험 B 검증](figures/exp_B_validation.png)

## 6. 추가 분석 (팀 실험)

- **SIMTRA:** 압력을 8 → 16 mTorr로 올리면 기판까지의 충돌 횟수는 231 → 998회로 늘고, 평균 도달 에너지는 1.93 → 0.29 eV로 줄었습니다. 기판 도달 비율은 거의 같았습니다. 이를 근거로 고압에서 저밀도 막이 형성되어, 두께 기준 증착속도가 높게 측정되었을 것으로 추정했습니다.
- **AFM:** Round 1 시료 6개의 표면 거칠기를 측정했습니다. 아래에 따로 정리했습니다.

자세한 내용은 [발표자료](docs/presentation.pdf)에 있습니다.

### AFM 표면 거칠기 (Round 1)

AFM 측정과 분석은 팀원이 담당했습니다.

| 조건 | 3 mTorr | 8 mTorr | 16 mTorr |
|---|---|---|---|
| 낮은 Power | 100 W: 3.68 nm | 125 W: 5.93 nm | 100 W: 2.76 nm |
| 높은 Power | 200 W: 3.91 nm | 150 W: 2.76 nm | 200 W: 4.25 nm |

값은 Sq(표면 높이의 RMS, nm)입니다.

- **결과:**
  - 압력에 따른 일관된 경향은 없었습니다. 100 W에서는 Sq가 감소했고 200 W에서는 증가했습니다.
  - Power를 100 → 200 W로 올렸을 때 Sq 증가율은 3 mTorr에서 +6%, 16 mTorr에서 +54%였습니다.
  - 8 mTorr에서는 반대 경향이 나와 일반화하지 않았습니다.
- **처리:** Gwyddion 2.64로 Plane Level, Align Rows(Median), Fix Zero, 줄무늬 보정을 적용했습니다.
- **값 선택:** Forward 스캔 값을 썼고, Backward 스캔은 측정이 균일한지 확인하는 데만 썼습니다. 대표 스캔 6개 모두 Forward와 Backward의 Sq 차이가 1% 이내입니다.
- **스캔 선별:** 드리프트로 입자가 늘어난 스캔, 스캔이 중단된 스캔, 큰 오염 입자가 있는 스캔은 제외하고 조건당 대표 스캔 1개를 사용했습니다. 전체 스캔과 판정 결과는 [results/afm_roughness.csv](results/afm_roughness.csv)에 있습니다.
- **한계:** 조건당 대표 스캔이 1개뿐이라, 압력과 Power의 효과를 따로 분리할 수 없습니다.

![Round 1 AFM 대표 스캔](figures/afm_round1_scans.png)

## 한계

- 독립 검증은 1회(n = 1)뿐이고, 두께도 단일 지점에서 측정했습니다.
- 처음 보는 Power에 대한 일반화 오차는 8~12%입니다(Sandia 내부, Leave-One-Power-Out 기준).
- 500 W 데이터만 측정 시기가 달라(2021년), 500 W 근처 보정에 측정 시기 효과가 섞였을 수 있습니다.
- 막 밀도는 측정하지 않았습니다. 그래서 저밀도 막 가설은 추정에 머뭅니다.

## 레포 구조

```
├── notebooks/
│   ├── 01_full_pipeline.ipynb      # EDA → Model v1 → α 보정 → 레시피 탐색 → 실험 B 검증
│   └── 02_model_comparison.ipynb   # 10개 후보 모델 비교, 물리 타당성 기준
├── figures/                        # README용 그래프 (노트북 출력)
├── results/                        # 지표, 모델 카드, Top 5 레시피, 실험 B 검증, AFM 거칠기
├── docs/presentation.pdf           # 최종 발표자료
├── data/README.md                  # 데이터 받는 법 (원본 데이터는 미포함)
└── requirements.txt
```

## 실행 방법

1. [data/README.md](data/README.md)를 참고해 `data/Sandia Dataset.zip`을 준비합니다.
2. 패키지를 설치합니다.
   ```bash
   pip install -r requirements.txt
   ```
3. `notebooks/` 폴더에서 `01_full_pipeline.ipynb`, `02_model_comparison.ipynb` 순서로 실행합니다. 결과는 `outputs/`에 저장됩니다.

Colab에서는 `MyDrive/Sandia Dataset.zip`을 두고 실행하면 됩니다. 실행 시간은 01이 약 20초, 02가 약 3분입니다(CPU 기준).

## 데이터 출처

D. P. Adams et al., *Sputter-Deposited Mo Thin Films: Multimodal Characterization of Structure, Surface Morphology, Density, Residual Stress, Electrical Resistivity, and Mechanical Response*, Integrating Materials and Manufacturing Innovation (2023). 데이터는 Materials Data Facility에 공개되어 있습니다.
- 논문 정보: [OSTI 2311620](https://www.osti.gov/biblio/2311620)
- 데이터: [Materials Data Facility](https://acdc.alcf.anl.gov/mdf/detail/adams_sputter_deposited_morphology_v1.2)

원본 데이터는 재배포 조건이 명시되어 있지 않아 이 레포에 포함하지 않았습니다.
