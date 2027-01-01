2027-01-01 007 EDA

주요코드는 Gemini Hydrogen의 도움을 받았습니다.

# 방법론
1. 기초 분석
2. 단변량 분석
3. 2+변량 분석
4. 결측치 분석

# 캐글실습

실습 데이터셋 : https://www.kaggle.com/competitions/spaceship-titanic

[EDA](https://www.kaggle.com/code/kimyounghwan24/eda-titanic?scriptVersionId=391291960)

# EDA
[matplotlib](https://matplotlib.org/)
[seaborn](https://seaborn.pydata.org/index.html)

1. 기초분석

데이터 자체를 들여다 보는 단계:
* 데이터 크기(행과 열의 크기)
* 스키마(컬럼명과 타입)
* 기초통계량(숫자형/카테고리형)
* 샘플 데이터

2. 단변량 분석

각 변수를 하나씩 살펴보는 단계:
* 숫자형 변수 > 히스토그램
* 카테고리형 변수 > 막대그래프
* 시계열 변수 > 선그래프 

3. 2변량 분석
* 숫자형-숫자형 > 산점도(분포), 히트맵(상관도)
* 숫자형-카테고리형 > 바이올린플롯
* 카테고리형-카테고리형 > 막대그래프, 포인트플롯
* +타깃 > 색상추가

4. 그외...
![image](https://seaborn.pydata.org/_images/error_bars_2_0.svg)
* 오차막대
* 동적그래프(plotly)
* 결측치 분석

# 주요코드

1. 기초분석
```py
import polars as pl

print(df.shape)

print(df.schema)

display(df.select(num_cols).describe())

for col in cat_cols + [target_col]:
    print(f"\n[{col}] 고유값 수: {df[col].n_unique()}")
    display(df[col].value_counts(sort=True).head(5))
```

2. 단변량 분석

```py
import matplotlib.pyplot as plt
import seaborn as sns

# 숫자형 변수
for col in num_cols:
    fig, axes = plt.subplots(1, 2, figsize=(12, 4))
    data = df[col].drop_nulls()

    sns.histplot(data.to_list(), bins=50, kde=True, ax=axes[0])
    axes[0].set_title(f"{col} - Raw Distribution")

    plt.show()

# 카테고리형 변수
for col in cat_cols + [target_col]:
    counts = df[col].drop_nulls().value_counts(sort=True)
    plt.figure(figsize=(6, 4))
    sns.barplot(x=counts[col].cast(pl.String).to_list(), y=counts["count"].to_list())
    plt.title(f"{col} - Value Counts")
    plt.xlabel(col)
    plt.ylabel("Count")
    plt.show()
```

3. 다변량 분석
```py
# 숫자+숫자
from itertools import combinations

for col1, col2 in combinations(num_cols, 2):
    sub_df = (
        df.select([col1, col2, target_col])
        .drop_nulls()
        .with_columns([
            pl.col(col1),
            pl.col(col2),
        ])
    )

    plt.figure(figsize=(7, 5))
    sns.scatterplot(
        data=sub_df.to_pandas(),
        x=col1,
        y=col2,
        hue=target_col,
        alpha=0.4,
        s=25,
    )
    plt.title(f"{col1} vs {col2} by {target_col}")
    plt.tight_layout()
    plt.show()

# 숫자+카테고리
for n_col in num_cols:
    for c_col in cat_cols:
        sub_df = (
            df.select([n_col, c_col, target_col])
            .drop_nulls()
            .with_columns(pl.col(n_col))
        )

        plt.figure(figsize=(8, 5))
        sns.violinplot(
            data=sub_df.to_pandas(),
            x=c_col,
            y=n_col,
            hue=target_col,
            split=True,
            inner="quart",
        )
        plt.title(f"{n_col} by {c_col} & {target_col}")
        plt.tight_layout()
        plt.show()

# 카테고리+카테고리
for col1, col2 in combinations(cat_cols, 2):
    sub_df = (
        df.select([col1, col2, target_col])
        .drop_nulls()
        .with_columns([
            pl.col(col1).cast(pl.String),
            pl.col(col2).cast(pl.String),
        ])
    )

    g = sns.catplot(
        data=sub_df.to_pandas(),
        x=col1,
        hue=target_col,
        col=col2,
        kind="count",
        height=4,
        aspect=0.9,
    )
    g.fig.suptitle(f"{col1} vs {col2} by {target_col}", y=1.03)
    plt.show()
```

# 주의점
* 분포가 크게 왜곡되었다면 전처리 후 시각화를 해야한다.
* 카테고리형의 고유값이 10개가 넘는다면 하위값을 묶어 그래프의 복잡도를 줄일 수 있다.
* 데이터가 크다면 샘플링을 하여 계산량을 줄이고 가시성을 높여야한다.
* 요약하는 과정에서 데이터의 정보가 손실되므로 유의한다.

# 인사이트

정적 이미지는 가볍지만 많은 그래프를 담기엔 불편하다.

그렇기에 인터랙티브한 `plotly`가 쓰이며, 대시보드로는 `streamlit`이나 `dash`를 사용할수도 있다.

그래프마다 맹점은 존재하며 이상치나 결측치 처리를 위한 전처리 또한 중요하다.