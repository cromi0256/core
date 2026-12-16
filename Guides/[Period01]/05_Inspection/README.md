2026-12-09 005 Inspection

# 방법론
1. 예측 및 오차 점검

2. 문제점 진단

3. 모델 중요도 해석

4. 모델-특성 해석

# 캐글 실습

실습 데이터셋 : https://www.kaggle.com/competitions/playground-series-s6e12

[Inspection](https://www.kaggle.com/code/kimyounghwan24/inspection?scriptVersionId=383740540)

# 점검
[원문](https://scikit-learn.org/stable/inspection.html)

**예측 성능**은 종종 머신러닝 모델 개발의 주된 목표입니다.

하지만 **평가 지표**를 통해 **성능**을 요약하는 것만으로는 충분하지 않은 경우가 많습니다.

이는 평가 지표와 **테스트 데이터셋**이 대상 도메인을 완벽하게 반영한다고 가정하는 것이기 때문인데, 실제로 그런 경우는 거의 없습니다.

특정 분야에서는 모델을 배포하기 전에 일정 수준의 **해석 가능성**이 필요합니다.

성능 문제가 발생하는 모델의 경우, 모델의 근본적인 문제를 파악하기 위해 **디버깅**이 필요합니다.

sklearn.inspection 모듈은 모델의 예측 결과와 이에 **영향을 미치는 요인**을 이해하는 데 도움이 되는 도구를 제공합니다.

이를 통해 **모델의 가정**과 **편향**을 평가하고, 더 나은 모델을 설계하거나, 모델 성능 문제를 진단할 수 있습니다.

# 주요코드

1. 예측 및 오차 점검
```py
# 이진 분류 문제
print(f"Train Acc: {pipe.score(X_train, y_train):.4f}") # 기본: 정확도
print(f"Valid Acc: {pipe.score(X_val, y_val):.4f}")

# >>> 예시
# Train Acc: 0.8484
# Valid Acc: 0.845

# 회귀 문제라면 RMSE나 MAE로 변경

# 오차 분석
disp_cm = ConfusionMatrixDisplay.from_estimator(pipe, X_val, y_val) # 혼동 행렬 시각화
disp_auc = RocCurveDisplay.from_estimator(pipe, X_val, y_val)   # ROC커브 시각화
print(classification_report(y_val, pred))   # 분류기 전용

# 임계점 시각화(사이킷런 1.9 버전 이상)
acc, thres = metric_at_thresholds(y_val_num, proba[:sampling, 1], accuracy_score)
f1, _ = metric_at_thresholds(y_val_num, proba[:sampling, 1], f1_score)
...
plt.show()
```

2. 문제점 진단
[문서](https://scikit-learn.org/stable/common_pitfalls.html)

여기서 지적하는 발생하기 쉬운 실수가 있다:
* 비일관적인 전처리 : 검증 데이터셋에도 일관된 전처리 적용 > Pipeline 사용 권장
* 데이터 누출 : 전처리 적용시 학습 데이터셋만 사용 > Pipeline 사용 권장
```py
# 숫자형 변수
numeric_features = X_train.select_dtypes(include=["number","bool"]).columns
numeric_transformer = "passthrough" # 아무런 적용을 하지 않음(무시됨)

# 카테고리형 변수
categorical_features = X_train.select_dtypes(include="object").columns

categorical_transformer = OrdinalEncoder(
    handle_unknown="use_encoded_value", 
    unknown_value=-1
)

preprocessor = ColumnTransformer(
    transformers=[
        ("num", numeric_transformer, numeric_features),
        ("cat", categorical_transformer, categorical_features),
    ]
)
```
* 무작위 제어 : `random_state`를 추정기, 분할기에 반드시 명시
```py
model = HistGradientBoostingClassifier(random_state=1000)
```

3. 모델 중요도 해석
```py
result = permutation_importance(
    pipe,
    X_val.iloc[:sampling, :],
    y_val.iloc[:sampling],
    scoring="accuracy",
    n_repeats=30,
    random_state=1000,
    n_jobs=-1,
)
...
plt.show()
```
모델이 과적합 되었는지 보려면 학습 데이터셋과 함께 검증한다

4. 모델-특성 해석
```py
# 섀플리 값 시각화(상호작용항 추가)
preprocessor = pipe[:-1]
tree_model = pipe[-1]

explainer = shapiq.TreeExplainer(
    model=tree_model, index="k-SII", min_order=1, max_order=2
)
explanations = explainer.explain_X(X_val_transformed)

shapiq.beeswarm_plot(explanations, X_val_transformed, feature_names=feature_names)
```
이전 가이드(shapiq)를 참조하면 더 좋다

# 주의점
* 분류기로 실습했지만 회귀모델이라면 다른 평가지표가 쓰인다.
* 시간 절약을 위해 홀드-아웃 기법으로 진행하였으나, 정교한 교차검증을 위해 K-Fold를 쓰는 것을 추천한다.
* `Permutation Importance`는 상호작용항을 계산하지 않으니 해석에 주의한다.
* `SHAP`기법은 모델 설명에 풍부하나, 오래 걸리므로 자주 계산하진 않는다.

# 인사이트

예를 들어 성별, 나이대, 지역 같은 그룹으로 묶어 점검하면 모델의 편향이나 공정성을 평가하는데 큰 도움이 될 것이다.

수집된 데이터 자체에도 오류가 있을지 모르므로 탐색적 데이터 분석(EDA)를 미리 실행해본다.

모델을 배포하고 운영할 계획이라면 향후 모니터링과 이상치 탐지에도 점검을 추가한다.

또한, 학습 속도와 추론 속도를 기록해두면 컴퓨팅 자원을 관리하는데 도움이 될 것이다.
