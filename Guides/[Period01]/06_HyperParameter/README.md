2026-12-23 006 HyperParameter

# HistGradientBoosting
[유저 가이드](https://scikit-learn.org/stable/modules/ensemble.html#histogram-based-gradient-boosting)

# 캐글 실습

실습 데이터셋 : https://www.kaggle.com/competitions/playground-series-s6e12

[HGB](https://www.kaggle.com/code/kimyounghwan24/hyperparameter-hgb?scriptVersionId=386768668)

# 하이퍼파라미터
[참고 논문](https://arxiv.org/abs/2606.02384)

실제로 모델의 하이퍼파라미터 수치를 튜닝하는 경우는 별로 없다.

이유는 아래와 같다:
1. 특성 엔지니어링에 비해 컴퓨팅 자원을 크게 소모한다
2. 실제 경진대회 입상에도 모델 파라미터가 아닌 특성 엔지니어링과 전처리가 성능을 좌우했었다
3. 하이퍼파라미터 튜닝은 과적합되기 쉬우며, 결과를 해석하는데 아무런 인사이트를 주지않는다
4. 성능을 향상시킬 목적이라면 앙상블이나 스태킹 쪽이 안정적이다.

이러한 이유로 ML개발자는 모델 해석 및 운영에 시간을 할애하는 편이 낫다.

그렇지만 몇가지 보편적인 하이퍼파라미터는 알아두는 것이 좋다.

[HGB 예시](https://scikit-learn.org/stable/auto_examples/ensemble/plot_hgbt_regression.html#sphx-glr-auto-examples-ensemble-plot-hgbt-regression-py)

* `max_iter`(100) : 부스팅 과정의 최대 반복 횟수
* `learning_rate`(0.1) : 리프 노드 값에 곱해지는 계수(shrinkage)
* `min_samples_leaf`(20) : 리프당 최소 샘플 수; 작은 데이터셋이라면 과소적합되므로 줄일 것
* `monotonic_cst` : 특정 도메인 지식에 따라 특성과 타겟 간의 관계가 단조 증가하거나 단조 감소해야 하는 경우, 예측 결과에 강제 적용
* `scoring`('loss') : 조기 종료에 쓰일 `metric`
* `validation_fraction`(0.1) : 훈련데이터에서 검증데이터로 쓰일 비율; 조기종료가 `false`거나 `X_val`, `y_val`이 설정되어있다면 무시됨
* `class_weight`(None) : 분류기 전용으로 `balanced`로 설정하면 샘플 가중치를 적용

# 주요코드

1. 전처리
```py
X, y = train.drop(columns=["id", "attrition"]), train["attrition"]
cat_cols = X.select_dtypes(include="object").columns
X[cat_cols] = X[cat_cols].astype('category')

y = y.map({"Yes": True, "No": False})

X_train, X_val, y_train, y_val = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=1000
)
```
사이킷런 1.6 부터 `from_dtypes` 기본값으로 변경되어, 카테고리형 변수를 쉽게 처리할 수 있다

2. 파라미터 정의
```py
params={
    "max_iter": 200,
    "learning_rate": 0.125,
    "scoring": "roc_auc",
    "random_state": 1000,
    "class_weight": "balanced",
    "verbose": 2,   # 디버깅모드
}

clf = HistGradientBoostingClassifier(
    **params,
)
```
`verbose`로 설정하여 학습과정을 `iteration`마다 출력한다

3. 모델평가
```py
clf.fit(X_train, y_train, X_val=X_val, y_val=y_val)
y_pred = clf.predict_proba(X_val)[:, 1]
score = roc_auc_score(y_val, y_pred)
print(score)
```
경진대회의 점수 기준인 `auc`에 맞춰 평가한다

검증 점수는 0.8332로 아무런 전처리나 특성 엔지니어링 없이도 높은 성능이다

# 주의점
* 교차검증을 하지 않았기에 실제 성능은 불안정하고 낮게 나올 수 있다.
* 아무거나 건드리기보다 먼저 이해하고 적용해야 더 나은 ML개발이 된다.
* 단지 성능만 보고 채택하는 모델은 과적합의 위험을 항상 지켜본다.

# 인사이트

`HistGradientBoosting`은 가볍고 강한 모델로 Baseline으로 깔기 좋은 모델이다.

단지 모델뿐만이 아닌 전처리 과정에서도 하이퍼파라미터를 변경함으로써 최적화 할 수 있다.