2026-12-09 004 SHAPiq

# SHAPiq
[공식 페이지](https://shapiq.readthedocs.io/en/latest/index.html)

# 캐글 실습

실습 데이터셋 : https://www.kaggle.com/competitions/playground-series-s6e12

[Shapiq](https://www.kaggle.com/code/kimyounghwan24/shapiq)

# Shapley interactions

![image](https://shapiq.readthedocs.io/en/latest/_images/motivation_sv_and_si.png)

기존의 SHAP 값은 단일 변수에만 계산했다면, `shapiq`는 이를 확장하여 여러 특성이 함께 작동할 때 발생하는 공동 효과(상호작용)를 분리해서 보여준다.

[TabPFN](https://github.com/PriorLabs/tabpfn), 트리 앙상블 모델, 그래프 신경망 모델 등의 해석을 지원한다.

트리 앙상블, 최근접 이웃 및 커널 메서드의 경우 정확한 값을 제공한다.

대량의 데이터셋 해석을 위한 근사기(`Approximator`)와, 결측값을 그럴듯이 대체하는 대체기(`imputer`), 시각화 도구(`plot`)을 포함한다.

# 주요코드
설치
```bash
uv add shapiq
```

해석기 생성
```py
from sklearn.ensemble import RandomForestRegressor
model = RandomForestRegressor(random_state=0).fit(X, y)
# 해석에 쓰일 모델도 필요하다
import shapiq

# pairwise Shapley interactions (k-SII up to order 2) of the first house
explainer = shapiq.Explainer(model, data=X, index="k-SII", max_order=2)
interaction_values = explainer.explain(X[0])
print(interaction_values)

# 출력
InteractionValues(
    index=k-SII, max_order=2, min_order=0, estimated=False, estimation_budget=None,
    n_players=8, baseline_value=2.0674158944573646,
    Top 10 interactions:
        (0,): 2.266025054354417 # 1차항
        (): 2.0674158944573646  # 편향
        (7,): 0.2783641039520189
        (0, 1): 0.2572118576963052  # 2차항
        (1,): 0.13368765294448415
        (1, 7): -0.06216726789294137
        (1, 6): -0.06654762058114373
        (6,): -0.0890745350881206
        (0, 6): -0.1877658520839556
        (0, 7): -0.20161040935064278
)
```

![Image](https://shapiq.readthedocs.io/en/latest/_images/sphx_glr_plot_shapiq_scikit_learn_001.png)
네트워크 시각화 예시
```py
shapiq.network_plot(interaction_values=iv, feature_names=feature_names)
```

![Image](https://shapiq.readthedocs.io/en/latest/_images/sphx_glr_plot_shapiq_scikit_learn_003.png)
스택 막대 그래프
```py
shapiq.stacked_bar_plot(interaction_values=iv, feature_names=feature_names)
```

# 주의점
* 특성이 적다면 `ExactComputer`로 정확한 해석이 가능하나, 특성이 많다면 계산량이 커 `Approximator`로 빠르게 계산한다.
* 모델마다, 표현 지수마다 필요로 하는 최적의 파라미터는 다르므로 연구 목적에 따라 고른다.
* 3차항부터 계산량이 커지고 해석이 복잡해지므로 max_orders=2 부터 시작한다.

# 인사이트
Permutation Importance와 마찬가지로 모델의 해석에 도움을 준다.

특히 상호작용 항을 계산함으로써 불필요한 특성은 버리고, 파생변수를 만드는데 전략적 기반이 된다.

단순히 정형데이터셋만이 아닌, 그래프 신경망, 멀티모달 해석도 겸하고 있어 특정 연구에 탁월한 해석이 가능하다.