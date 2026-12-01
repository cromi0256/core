2026-12-02 003 판다스&폴라스 벤치마크

코드는 Gemini 4 Hydrogen Low의 도움을 받아 진행하였습니다

# 판다스 & 폴라스 & cuDF
[Pandas](https://pandas.pydata.org/)

[Polars](https://pola.rs)

[CuDF](https://docs.nvidia.com/cudf/latest/#)

# 캐글 실습

실습 데이터셋 : https://www.kaggle.com/competitions/playground-series-s6e12

[CPU 벤치마크](https://www.kaggle.com/code/kimyounghwan24/benchmark-cpu?scriptVersionId=376792490)

[GPU 벤치마크](https://www.kaggle.com/code/kimyounghwan24/benchmark-gpu)

# Pandas 3.0과 Polars 2.0
[판다스 3.0](https://pandas.pydata.org/community/blog/pandas-3.0.html) : 출시 2026.01

판다스 2.x 시리즈에서 성능, 메모리 효율성, 코드 일관성을 크게 개선되어 cpu환경에서 연산 속도가 상당히 빨라졌다.

[폴라스 2.0](https://pola.rs/posts/release-polars-2/) : 출시 2026.10

폴라스 1.x 인메모리(In-memory) 방식에서 스트리밍 및 디스크 스필(Spill-to-disk) 방식으로 실행 기본값이 전환되었다.

훨씬 적은 메모리로도 수억 행 이상의 대용량 데이터를 빠르게 처리할 수 있도록 설계되었다.

미리 요약하자면 cpu환경에서 폴라스는 복잡한 연산에 있어 효율적이다.

# GPU Accelating
둘 다 gpu연산을 지원하기에 매우 큰 데이터에서 병렬연산의 이점이 커진다.

그렇지만 작은 데이터엔 오버헤드가 커져 cpu를 채택하는 편이 좋다.

네이티브 cuDF와 Polars GPU 엔진(cudf-polars)은 둘 다 NVIDIA RAPIDS의 libcudf C++ 백엔드를 기반으로 한다.

# 주요 코드
CPU 설치
```bash
uv add pandas polars
```
GPU 설치
```bash
uv add --extra-index-url=https://pypi.nvidia.com cudf-cu13
uv add cudf-polars-cu13
```

CPU 데이터 로드
```python
import pandas as pd
import polars as pl

train_pd = pd.read_csv(csv_path)
train_pl = pl.read_csv(csv_path)
```

GPU 데이터 로드
```python
import cudf
import polars as pl

train_cudf = cudf.read_csv(csv_path)
train_pl = pl.read_csv(csv_path)
```

CPU 데이터 처리
```python
def pandas_simple():
    return train_pd["monthly_income"] * (1.0 + train_pd["salary_hike_pct"])

def polars_simple():
    return train_pl.select(
        (pl.col("monthly_income") * (1.0 + pl.col("salary_hike_pct"))).alias("adjusted_income")
    )
```

GPU 데이터 처리
```python
def run_cudf_simple_ops(df):
    res = df["monthly_income"] * (1.0 + df["salary_hike_pct"])
    return res.to_pandas()

def run_polars_simple_ops(lf):
    return (
        lf.select(
            (pl.col("monthly_income") * (1.0 + pl.col("salary_hike_pct"))).alias("adjusted_income")
        )
        .collect(engine=gpu_engine)
    )
```

# 주의점
CPU와 GPU는 코드 작성에 있어 몇가지 다른 점이 있다:

* GPU는 CUDA를 지원해야 한다
* 판다스는 코드 변경이 거의 필요 없다(pandas > cudf)
* 폴라스는 `collect(engine="gpu")`로 묶는 작업이 필요하다

# 인사이트
작은 데이터를 사용한 환경(100 MB, 60만 행)에선 GPU의 커널 런치 오버헤드가 커 비효율적이다.

CPU Polars는 Lazy (지연 실행) 및 쿼리 최적화가 되어 있어, 잘 다룬다면 여전히 Pandas보다 좋다.

GPU 파이프라인을 구축한다면 쿼리 최적화와 CPU 폴백(Fallback)이 지원되는 Polars GPU 엔진을 선택하는 것이 유리하다.

만약 `Pandas`에서 떠난다면 `Polars`의 [MCP](https://docs.pola.rs/user-guide/misc/polars_llms/)를 고려해보는 것도 좋다.