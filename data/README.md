# 데이터 준비

원본 데이터는 재배포 조건이 명시되어 있지 않아 이 레포에 포함하지 않았습니다.

1. Materials Data Facility에서 Sandia Mo 박막 데이터를 받습니다: <https://acdc.alcf.anl.gov/mdf/detail/adams_sputter_deposited_morphology_v1.2>
   (논문: Adams et al., *Integrating Materials and Manufacturing Innovation*, 2023, [OSTI 2311620](https://www.osti.gov/biblio/2311620))
2. 아래 9개 CSV를 이 구조로 묶어 `data/Sandia Dataset.zip`으로 저장합니다.

```
Sandia Dataset/
├── Deposition/   100W_Deposition_Data.csv, 500W_Deposition_Data.csv, 750W_Deposition_Data.csv
├── Resistivity/  100W_418_Resistivity.csv, 500W_418_Resistivity.csv, 750W_418_Resistivity.csv
└── Stress/       100W_422_Stress.csv, 500W_422_Stress.csv, 750W_422_Stress.csv
```

다른 위치에 둔 경우 환경변수 `PVD_ZIP`에 zip 경로를 지정하세요. Colab에서는 `MyDrive/Sandia Dataset.zip`을 읽습니다.
