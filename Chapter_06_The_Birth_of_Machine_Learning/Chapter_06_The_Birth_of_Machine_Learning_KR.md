**Volume 00.01. AI Foundations**

# 06. The Birth of Machine Learning

## 06.00 Statistical Learning

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

통계적 학습(Statistical Learning)은 현대 기계학습(Machine Learning)의 핵심 기반 중 하나이며, 인공지능(Artificial Intelligence)의 역사적 발전 과정에서 중요한 전환점을 나타낸다. 사전에 정의된 규칙(Predefined Rules)과 기호적 추론(Symbolic Reasoning)에만 의존하는 대신, 통계적 학습은 기계가 관측 데이터(Observed Data)로부터 관계를 발견하고, 규칙성을 식별하며, 예측 모델(Predictive Model)을 구축할 수 있도록 한다. 이에 따라 지능(Intelligence)은 경험으로부터 학습하는 능력과 점차 밀접하게 연관되기 시작하였다.

통계적 학습의 학문적 기원은 확률 이론(Probability Theory), 수리 통계학(Mathematical Statistics), 그리고 귀납적 추론(Inductive Reasoning)에 관한 초기 연구에서 찾아볼 수 있다. 최소제곱 추정(Least Squares Estimation), 회귀 분석(Regression Analysis), 베이지안 추론(Bayesian Inference)의 발전은 불확실한 관측으로부터 정보를 추출하기 위한 수학적 메커니즘(Mathematical Mechanism)을 확립하였다. 이러한 방법들은 환경에 대한 완전한 지식 없이도 예측을 수행할 수 있는 계산 시스템(Computational System)의 이론적 기반을 제공하였다.

20세기에 들어서면서 연구자들은 현실 세계(Real World)의 많은 문제를 수작업으로 구성된 규칙만으로는 효율적으로 해결할 수 없다는 사실을 점차 인식하게 되었다. 인간의 언어(Human Language), 시각적 인식(Visual Perception), 생물학적 과정(Biological Process), 경제적 행동(Economic Behavior)은 명시적으로 기술하기 어려운 복잡한 관계를 포함한다. 통계적 학습은 대표성 있는 관측 자료(Representative Observations)를 분석함으로써 수학적 모델(Mathematical Model)이 이러한 관계를 근사할 수 있도록 하는 대안적 접근법을 제공하였다.

전자 컴퓨터(Electronic Computer)의 등장은 통계적 학습을 주로 수학적인 학문 분야에서 실용적인 계산 방법론(Computational Methodology)으로 변화시켰다. 연구자들은 더욱 방대한 데이터세트(Dataset)를 처리하고, 모델 매개변수(Model Parameter)를 추정하며, 자동화된 계산(Automated Computation)을 통해 다양한 가설(Hypothesis)을 평가할 수 있게 되었다. 적응형 시스템(Adaptive System)에 관한 초기 연구는 계산 기계가 축적된 경험에 대응하여 내부 매개변수(Internal Parameter)를 수정함으로써 성능을 향상시킬 수 있음을 입증하였다.

통계적 학습의 핵심 원리 중 하나는 관측 데이터가 특정한 기저 과정(Underlying Process) 또는 확률 분포(Probability Distribution)에서 생성된 표본(Sample)을 나타낸다는 것이다. 이러한 과정이 알려져 있지 않더라도 학습 알고리즘(Learning Algorithm)은 관련 특성을 근사하려고 시도한다. 그 결과 생성된 모델은 입력 변수(Input Variable)와 예상 결과(Expected Outcome) 사이의 관계를 포착하며, 적절한 가정하에서 이전에 관측하지 못한 데이터에 대한 예측을 생성할 수 있도록 한다.

통계적 학습은 설명적 목표(Explanatory Objective)와 예측적 목표(Predictive Objective)를 구분한다. 설명적 모델링(Explanatory Modeling)은 변수들 사이의 관계를 이해하는 데 목적을 두는 반면, 예측적 모델링(Predictive Modeling)은 미래 또는 아직 관측되지 않은 결과를 정확하게 추정하는 데 중점을 둔다. 이러한 두 가지 목표는 서로 관련되어 있지만 반드시 동일하지는 않다. 모델은 발견한 패턴(Pattern)의 근본적인 인과 메커니즘(Causal Mechanism)을 밝혀내지 못하더라도 우수한 예측 성능(Predictive Performance)을 달성할 수 있다.

학습 과정(Learning Process)은 일반적으로 수학적 모델을 선택하고, 목적 함수(Objective Function)를 정의하며, 이용 가능한 관측 자료를 사용하여 매개변수를 추정하는 과정으로 구성된다. 손실 함수(Loss Function)는 예측 결과와 실제 결과 사이의 차이를 측정하며, 최적화 알고리즘(Optimization Algorithm)은 이러한 차이를 감소시키는 매개변수를 탐색한다. 이러한 체계적인 절차는 관측된 경험(Observed Experience)과 계산적 적응(Computational Adaptation) 사이의 수학적 연결 관계를 확립한다.

경험적 위험 최소화(Empirical Risk Minimization)는 통계적 학습에서 중요한 이론적 원리로 발전하였다. 이는 학습 데이터(Training Data) 전체에서 측정된 평균 손실(Average Loss)을 최소화하는 모델을 선택하는 방법이다. 그러나 학습 오차(Training Error)를 최소화하는 것만으로 신뢰할 수 있는 예측이 보장되는 것은 아니다. 근본적인 과제는 이용 가능한 데이터세트의 범위를 넘어 성능을 유지하고, 새로운 관측 데이터를 접했을 때에도 효과적으로 작동하는 모델을 식별하는 것이다.

따라서 일반화(Generalization)는 통계적 학습에서 가장 중요한 목표 중 하나이다. 성공적인 학습 시스템(Learning System)은 개별 사례를 단순히 암기하는 것이 아니라 의미 있는 관계를 포착해야 한다. 지나치게 복잡한 모델은 관련성이 없는 변동(Irrelevant Fluctuation)과 측정 잡음(Measurement Noise)까지 재현하여 과적합(Overfitting)을 발생시킬 수 있다. 반대로 지나치게 제한적인 모델은 핵심적인 관계를 표현하지 못하여 과소적합(Underfitting)이라고 알려진 상태를 초래할 수 있다.

편향-분산 상충 관계(Bias-Variance Tradeoff)는 이러한 상호 경쟁적인 문제를 이해하기 위한 수학적 프레임워크(Mathematical Framework)를 제공한다. 편향(Bias)은 제한적인 모델링 가정(Modeling Assumption)과 관련된 체계적 오차(Systematic Error)를 나타내며, 분산(Variance)은 학습 데이터의 변화에 대한 민감도를 나타낸다. 표준적인 제곱 오차(Squared Error) 가정하에서 예측 오차(Prediction Error)는 편향의 제곱(Squared Bias), 분산, 그리고 불가약 잡음(Irreducible Noise)으로 분해될 수 있다. 효과적인 학습을 위해서는 이러한 상호 경쟁적인 오차 요인들을 적절하게 관리해야 한다.

정규화(Regularization)는 모델 복잡도(Model Complexity)를 제어하고 일반화 성능(Generalization Performance)을 향상시키기 위한 중요한 메커니즘으로 등장하였다. 학습 목적 함수에 추가적인 제약 조건(Constraint)이나 페널티(Penalty)를 도입함으로써 정규화는 불필요하게 복잡한 해(Solution)가 선택되는 것을 억제한다. L1 정규화(L1 Regularization)와 L2 정규화(L2 Regularization) 등의 기법은 매개변수 추정(Parameter Estimation)에 영향을 미치고, 수치적 안정성(Numerical Stability)을 향상시키며, 잡음에 대한 민감도를 감소시킬 수 있다. 이러한 원리들은 현대 기계학습 전반에서 여전히 필수적인 역할을 수행한다.

통계적 학습 이론(Statistical Learning Theory)은 기계가 유한한 데이터세트(Finite Dataset)로부터 신뢰성 있게 학습할 수 있는 조건에 대한 엄밀한 수학적 설명을 발전시켰다. 블라디미르 바프닉(Vladimir Vapnik)과 알렉세이 체르보넨키스(Alexey Chervonenkis)의 연구는 모델 클래스(Model Class)의 표현 용량(Capacity)을 측정하기 위한 개념을 도입하였다. 이들의 연구는 모델 복잡도, 표본 크기(Sample Size), 경험적 오차(Empirical Error), 일반화 사이의 중요한 관계를 확립하였으며, 서포트 벡터 머신(Support Vector Machine)의 발전에도 영향을 미쳤다.

신뢰성 있는 평가(Reliable Evaluation) 역시 통계적 학습을 정의하는 중요한 특징으로 발전하였다. 학습 데이터세트(Training Dataset), 검증 데이터세트(Validation Dataset), 시험 데이터세트(Test Dataset)는 연구자들이 매개변수 추정, 모델 선택(Model Selection), 독립적인 성능 평가(Independent Performance Assessment)를 구분할 수 있도록 한다. 교차 검증(Cross-Validation)은 예측 신뢰성(Predictive Reliability)을 추정하기 위한 추가적인 메커니즘을 제공한다. 그러나 이러한 절차에서는 데이터 누출(Data Leakage), 표본 추출 편향(Sampling Bias), 시간적 의존성(Temporal Dependency), 분포 변화(Distribution Shift) 등을 반드시 고려해야 한다.

통계적 학습의 관점은 인공지능에서 불확실성(Uncertainty)의 중요성도 확립하였다. 예측은 반드시 절대적인 결론을 의미하는 것이 아니라 불완전한 정보(Incomplete Information)와 모델링 가정으로부터 도출된 추정값(Estimate)을 의미한다. 확률 분포(Probability Distribution), 예측 구간(Prediction Interval), 보정된 신뢰도 추정값(Calibrated Confidence Estimate)은 불확실성을 표현하기 위한 메커니즘을 제공한다. 이러한 관점은 지능형 시스템(Intelligent System)이 지속적으로 변화하는 환경에서 작동할 때 특히 중요하다.

통계적 학습의 영향은 패턴 인식(Pattern Recognition), 선형 모델(Linear Model), 트리 기반 방법(Tree-Based Method), 확률적 추론(Probabilistic Inference), 신경망(Neural Network) 등 다양한 분야에 걸쳐 확장된다. 이러한 접근법들은 서로 다른 수학적 표현(Mathematical Representation)을 사용하지만, 관측 자료로부터 유용한 정보를 추출한다는 근본적인 목표를 공유한다. 현대의 심층 학습(Deep Learning)은 계층적 표현 학습(Hierarchical Representation Learning), 대규모 최적화(Large-Scale Optimization), 그리고 점차 높은 표현력을 갖는 계산 아키텍처(Computational Architecture)를 통해 이러한 원리들을 확장한다.

궁극적으로 통계적 학습은 수작업으로 명시된 지식(Manually Specified Knowledge)에 전적으로 의존하는 대신, 데이터를 통해 지식을 획득하기 위한 체계적인 방법론(Systematic Methodology)을 확립함으로써 인공지능을 변화시켰다. 통계적 학습은 측정 가능한 학습 목표(Measurable Learning Objective), 수학적 최적화(Mathematical Optimization), 일반화 이론(Generalization Theory), 경험적 평가(Empirical Evaluation)를 도입하였다. 이러한 기반은 기계학습이 인공지능의 핵심 학문 분야로 등장할 수 있도록 하였으며, 이후에 이어지는 다양한 학습 혁명(Learning Revolution)을 위한 토대를 마련하였다.

## 06.01 Pattern Recognition

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

패턴 인식(Pattern Recognition)은 기계학습(Machine Learning)의 가장 초기이자 영향력 있는 기반 중 하나이다. 이는 관측 데이터(Observed Data) 내부에서 의미 있는 구조(Structure), 규칙성(Regularity), 관계(Relationship)를 식별하는 계산적 과정(Computational Process)을 의미한다. 가능한 모든 상황에 대해 명시적인 명령을 요구하는 대신, 패턴 인식은 기계가 이전에 획득한 지식(Acquired Knowledge)과 새로운 관측 데이터의 특성을 비교함으로써 익숙하지 않은 관측 결과를 해석할 수 있도록 한다.

패턴 인식의 역사적 발전은 수리 통계학(Mathematical Statistics), 신호 처리(Signal Processing), 사이버네틱스(Cybernetics), 인공지능(Artificial Intelligence)이 교차하는 영역에서 시작되었다. 1950년대와 1960년대에 연구자들은 계산 시스템(Computational System)이 필기 문자(Handwritten Character)를 인식하고, 음향 신호(Acoustic Signal)를 구분하며, 시각적 객체(Visual Object)를 분류할 수 있는지를 연구하였다. 이러한 연구들은 기계 지능(Machine Intelligence)에 대한 데이터 기반 접근법(Data-Driven Approach)의 중요한 토대를 확립하였다.

전통적인 기호적 인공지능(Symbolic AI)은 명시적으로 정의된 규칙(Explicitly Defined Rule)과 논리적 관계(Logical Relationship)를 통해 지식을 표현하고자 하였다. 그러나 많은 지각 작업(Perceptual Task)은 고정된 규칙(Fixed Rule)만으로 충분히 표현하기 어려운 상당한 변동성(Variability), 모호성(Ambiguity), 불확실성(Uncertainty)을 포함한다. 패턴 인식은 계산 시스템이 관측 자료 사이의 통계적 유사성(Statistical Similarity)과 구조적 관계(Structural Relationship)를 식별하는 대안적 방법론(Alternative Methodology)을 도입하였다.

일반적인 패턴 인식 시스템(Pattern Recognition System)은 센서(Sensor), 문서(Document), 이미지(Image), 기타 정보원으로부터 정보를 수집하는 데이터 획득(Data Acquisition) 과정에서 시작된다. 원시 관측 데이터(Raw Observation)는 흔히 잡음(Noise), 관련성이 없는 정보(Irrelevant Information), 비일관성(Inconsistency)을 포함한다. 전처리 기법(Preprocessing Technique)은 정규화(Normalization), 필터링(Filtering), 분할(Segmentation) 및 기타 연산을 통해 이러한 관측 데이터를 더욱 적합한 표현으로 변환하고, 이후 분석 과정의 신뢰성(Reliability)을 향상시킨다.

특징 추출(Feature Extraction)은 고전적 패턴 인식(Classical Pattern Recognition)의 핵심 구성 요소이다. 특징(Feature)은 관측된 객체(Object) 또는 사건(Event)의 관련 속성을 설명하는 측정 가능한 특성(Measurable Characteristic)을 나타낸다. 이미지 인식(Image Recognition)에서 이러한 특성은 경계선(Edge), 질감(Texture), 형태(Shape), 색상 분포(Color Distribution) 등을 포함할 수 있다. 음성 인식(Speech Recognition)에서는 특징이 음향 신호 내부의 주파수 성분(Frequency Component), 스펙트럼 특성(Spectral Characteristic), 시간적 변화(Temporal Variation)를 나타낼 수 있다.

특징 표현(Feature Representation)은 복잡한 관측 데이터를 계산 알고리즘(Computational Algorithm)이 효율적으로 처리할 수 있는 수치적 구조(Numerical Structure)로 변환한다. 특징 벡터(Feature Vector)는 다차원 공간(Multidimensional Space) 내부에서 측정 가능한 속성들의 집합을 통해 하나의 관측 데이터를 표현한다. 유사한 특성을 가진 관측 데이터는 이러한 특징 공간(Feature Space)에서 서로 인접한 영역에 위치할 수 있으며, 이를 통해 수학적 알고리즘(Mathematical Algorithm)은 범주(Category)를 구분하고 서로 다른 패턴 사이의 관계를 식별할 수 있다.

특징 선택(Feature Selection)과 차원 축소(Dimensionality Reduction)는 인식 성능(Recognition Performance)을 향상시키기 위한 중요한 기법으로 등장하였다. 지나치게 많은 특징은 계산 요구사항(Computational Requirement)을 증가시키고, 관련성이 없는 정보를 도입하며, 일반화(Generalization) 성능을 저하시킬 수 있다. 주성분 분석(Principal Component Analysis, PCA)과 같은 방법은 원본 데이터(Original Data)에 포함된 중요한 구조적 정보(Structural Information)를 보존하면서 고차원 관측 데이터(High-Dimensional Observation)를 더욱 압축된 표현(Compact Representation)으로 변환하고자 한다.

분류(Classification)는 패턴 인식의 주요 목표 중 하나이다. 분류 알고리즘(Classification Algorithm)은 측정된 특성을 기반으로 하나의 관측 데이터를 사전에 정의된 여러 범주 중 하나에 할당한다. 학습 과정(Learning Process)은 특징 공간 내부에서 서로 다른 클래스(Class)를 구분하는 결정 경계(Decision Boundary)를 확립한다. 이러한 결정 경계는 기저 관계(Underlying Relationship)의 복잡도와 선택된 수학적 모델(Mathematical Model)에 따라 선형(Linear) 또는 비선형(Nonlinear) 형태를 가질 수 있다.

통계적 패턴 인식(Statistical Pattern Recognition) 접근법은 확률 분포(Probability Distribution)를 통해 관측 데이터와 범주를 설명한다. 분류를 완전히 결정론적인 과정(Deterministic Process)으로 취급하는 대신, 통계적 방법(Statistical Method)은 특정 관측 데이터가 특정 범주에 속할 가능성을 추정한다. 베이지안 결정 이론(Bayesian Decision Theory)은 확률(Probability), 사전 지식(Prior Knowledge), 잘못된 결정에 따른 비용(Cost of Incorrect Decision)을 고려하여 분류 결과를 선택하기 위한 수학적 프레임워크(Mathematical Framework)를 제공한다.

거리 기반 인식 방법(Distance-Based Recognition Method)은 관측 데이터 사이의 유사성(Similarity)을 측정함으로써 패턴을 식별한다. 최근접 이웃 알고리즘(Nearest Neighbor Algorithm)은 새로운 관측 데이터를 인접한 학습 사례(Training Example)와 연관된 범주에 따라 분류한다. 이러한 방법의 효과는 선택된 거리 척도(Distance Metric), 특징 표현(Feature Representation), 이용 가능한 관측 데이터의 분포(Distribution)에 따라 달라진다. 이러한 방법들은 저장된 사례(Stored Example)로부터 인식 능력이 직접적으로 형성될 수 있음을 보여준다.

패턴 인식은 사전에 정의된 범주 레이블(Category Label)을 이용할 수 없는 비지도 접근법(Unsupervised Approach)도 포함한다. 군집화 알고리즘(Clustering Algorithm)은 관측 데이터 사이의 유사점과 차이점을 분석함으로써 자연적인 집단(Natural Grouping)을 발견하고자 한다. 이러한 기법은 계산 시스템이 이전에 알려지지 않았던 구조를 식별하고, 복잡한 데이터세트(Dataset)를 체계적으로 구성하며, 인간 전문가(Human Expert)가 명시적으로 인식하지 못했던 관계를 발견할 수 있도록 한다.

구조적 패턴 인식(Structural Pattern Recognition)은 구성 요소(Constituent Element) 사이의 관계를 분석함으로써 순수한 통계적 표현(Statistical Representation)에 대한 대안적 접근법을 제공한다. 복잡한 패턴은 그래프(Graph), 시퀀스(Sequence), 계층적 구조(Hierarchical Structure), 문법적 기술(Grammatical Description)을 통해 표현될 수 있다. 이러한 접근법은 개별 구성 요소의 조직(Organization)과 배열(Arrangement)이 독립적인 수치적 특징(Numerical Feature)만으로 충분히 포착할 수 없는 정보를 포함하는 경우에 특히 유용하다.

초기 인공신경망(Artificial Neural Network)의 발전은 패턴 인식에 적응형 메커니즘(Adaptive Mechanism)을 도입하였다. 프랭크 로젠블랫(Frank Rosenblatt)의 퍼셉트론(Perceptron)은 조정 가능한 수치적 가중치(Numerical Weight)를 사용하여 학습 사례로부터 선형 분류 경계(Linear Classification Boundary)를 학습할 수 있음을 입증하였다. 초기 퍼셉트론은 상당한 한계(Limitation)를 가지고 있었지만, 그 학습 메커니즘(Learning Mechanism)은 패턴 인식, 연결주의(Connectionism), 계산 지능(Computational Intelligence) 사이의 중요한 연결 관계를 확립하였다.

동일한 범주에 속하는 관측 데이터가 완전히 동일한 특성을 가지는 경우는 드물기 때문에 일반화(Generalization)는 패턴 인식의 핵심 과제로 남아 있다. 조명(Illumination), 방향(Orientation), 크기(Scale), 환경 조건(Environmental Condition), 측정 잡음(Measurement Noise)의 변화는 인식 정확도(Recognition Accuracy)에 상당한 영향을 미칠 수 있다. 효과적인 시스템은 본질적인 특성(Essential Characteristic)과 부수적인 변화(Incidental Variation)를 구분하면서 이전에 관측하지 못한 데이터에 대해서도 신뢰성 있는 성능을 유지해야 한다.

패턴 인식 시스템이 실험적 연구(Experimental Research)에서 실용적 응용(Practical Application)으로 발전함에 따라 성능 평가(Performance Evaluation)의 중요성도 점차 증가하였다. 분류 정확도(Classification Accuracy), 정밀도(Precision), 재현율(Recall), 민감도(Sensitivity), 특이도(Specificity), 혼동 행렬(Confusion Matrix)은 인식 성능에 대한 다양한 평가 관점(Evaluation Perspective)을 제공한다. 시스템이 학습 사례를 단순히 암기한 것이 아니라 의미 있는 패턴을 학습하였는지를 판단하기 위해서는 독립적인 시험(Independent Testing)과 대표성 있는 데이터세트(Representative Dataset)가 필요하다.

패턴 인식의 실용적 응용은 광학 문자 인식(Optical Character Recognition, OCR), 음성 처리(Speech Processing), 생체 식별(Biometric Identification), 의료 영상(Medical Imaging), 산업 검사(Industrial Inspection), 원격 탐사(Remote Sensing) 등 다양한 분야로 확장되었다. 제조 환경(Manufacturing Environment)에서 인식 알고리즘(Recognition Algorithm)은 결함 제품(Defective Product)과 비정상적인 작동 상태(Abnormal Operating Condition)를 식별한다. 자율 시스템(Autonomous System)에서는 객체를 탐지하고, 센서 측정값(Sensor Measurement)을 해석하며, 운용 상황(Operational Situation)을 인식함으로써 환경 인식(Environmental Perception)을 지원한다.

현대의 심층 학습(Deep Learning)은 계산 시스템이 원시 관측 데이터로부터 특징 표현을 직접 학습할 수 있도록 함으로써 패턴 인식을 근본적으로 변화시켰다. 합성곱 신경망(Convolutional Neural Network, CNN)은 계층적 시각 특성(Hierarchical Visual Characteristic)을 발견하며, 트랜스포머 아키텍처(Transformer Architecture)는 시퀀스 및 기타 데이터 구조(Data Structure) 전반에 걸쳐 문맥적 관계(Contextual Relationship)를 포착한다. 이러한 발전은 수작업으로 설계된 특징(Manually Engineered Feature)에 대한 의존성을 감소시키고, 더욱 복잡한 환경으로 인식 능력(Recognition Capability)을 확장한다.

궁극적으로 패턴 인식은 통계적 학습(Statistical Learning)과 기계 지능(Machine Intelligence) 사이의 근본적인 연결 관계를 확립하였다. 이는 계산 시스템이 사전에 정의된 기호적 명령(Symbolic Instruction)에만 의존하는 대신, 데이터 내부에서 반복적으로 나타나는 구조(Recurring Structure)를 식별함으로써 실용적인 능력(Practical Capability)을 획득할 수 있음을 입증하였다. 이러한 원리들은 오늘날에도 선형 모델(Linear Model), 트리 기반 방법(Tree-Based Method), 확률적 학습(Probabilistic Learning), 신경망(Neural Network), 현대 인공지능 아키텍처(Modern AI Architecture)의 발전에 지속적으로 영향을 미치고 있다.

## 06.02 Linear Models

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

선형 모델(Linear Model)은 기계학습(Machine Learning)의 가장 초기이자 근본적인 접근법 중 하나이다. 선형 모델은 관측 가능한 특성(Observable Characteristic)의 가중 결합(Weighted Combination)을 통해 입력 변수(Input Variable)와 예측 결과(Predicted Outcome) 사이의 수학적 관계(Mathematical Relationship)를 확립한다. 이러한 모델의 단순성(Simplicity), 계산 효율성(Computational Efficiency), 수학적 해석 가능성(Mathematical Interpretability)은 통계적 학습(Statistical Learning)과 데이터 기반 인공지능(Data-Driven AI)이 등장하는 과정에서 특히 중요한 역할을 하였다.

선형 모델의 역사적 기원은 고전 통계학(Classical Statistics)과 수학적 추정(Mathematical Estimation)의 발전으로 거슬러 올라간다. 19세기 초 아드리앵마리 르장드르(Adrien-Marie Legendre)와 카를 프리드리히 가우스(Carl Friedrich Gauss)는 최소제곱법(Least Squares Method)의 발전에 기여하였다. 처음에는 천문학적 관측(Astronomical Observation)과 측정 문제(Measurement Problem)에 적용되었던 이 방법은 불완전하고 불확실한 관측 자료로부터 미지의 수량(Unknown Quantity)을 추정하기 위한 체계적인 절차(Systematic Procedure)를 확립하였다.

선형 모델의 기본 가정(Fundamental Assumption)은 출력(Output)이 입력 특징(Input Feature)의 가중 결합과 추가적인 절편 항(Intercept Term)을 통해 표현될 수 있다는 것이다. 각각의 가중치(Weight)는 해당 특징이 예측 결과에 기여하는 정도를 결정한다. 학습(Learning)은 관측 데이터(Observed Data)로부터 이러한 가중치를 추정하는 과정으로 구성되며, 이를 통해 계산 시스템(Computational System)은 인간 전문가(Human Expert)가 모든 수치적 의존 관계(Numerical Dependency)를 명시적으로 정의하지 않고도 다양한 관계를 근사할 수 있다.

선형 회귀(Linear Regression)는 선형 모델링(Linear Modeling)의 가장 널리 알려진 응용 방법 중 하나이다. 선형 회귀는 독립 변수(Independent Variable)와 종속 변수(Dependent Variable) 사이의 관계를 확립함으로써 연속적인 수치 결과(Continuous Numerical Outcome)를 예측하고자 한다. 대표적인 사례로는 제품 수요 예측(Product Demand Prediction), 에너지 소비량 추정(Energy Consumption Estimation), 장비 성능 예측(Equipment Performance Forecasting) 등이 있다. 그 목적은 대표성 있는 관측 자료 전반에서 신뢰할 수 있는 추정값(Estimate)을 생성하는 모델 매개변수(Model Parameter)를 식별하는 것이다.

일반 최소제곱법(Ordinary Least Squares, OLS)은 선형 회귀 모델(Linear Regression Model)의 매개변수를 추정하기 위한 고전적인 방법을 제공한다. 이 방법은 관측 결과(Observed Outcome)와 모델 예측값(Model Prediction) 사이의 차이를 제곱한 값의 합을 최소화한다. 적절한 수학적 조건(Mathematical Condition)하에서 이러한 최적화 문제(Optimization Problem)는 해석적 해(Analytical Solution)를 갖는다. 계산상의 접근 용이성(Computational Accessibility)과 잘 확립된 통계적 특성(Statistical Property)은 회귀 기반 학습 시스템(Regression-Based Learning System)의 초기 도입에 크게 기여하였다.

다중 선형 회귀(Multiple Linear Regression)는 여러 설명 변수(Explanatory Variable)를 하나의 예측 모델(Predictive Model)에 통합함으로써 기본적인 회귀 프레임워크(Regression Framework)를 확장한다. 각각의 회귀 계수(Regression Coefficient)는 다른 변수들이 일정하게 유지되는 조건에서 해당 입력 변수의 변화에 따른 예측 결과의 추정 변화량을 나타낸다. 그러나 설명 변수들 사이의 상관관계(Correlation)는 매개변수 추정(Parameter Estimation)과 해석(Interpretation)을 복잡하게 만들 수 있으며, 이는 다중공선성(Multicollinearity)이라고 알려진 문제를 발생시킨다.

선형 분류(Linear Classification)는 선형 모델링의 원리를 수치 예측(Numerical Prediction)에서 범주형 의사결정(Categorical Decision-Making)으로 확장한다. 연속적인 결과를 직접 예측하는 대신, 선형 분류기(Linear Classifier)는 서로 다른 범주(Category)에 속하는 관측 데이터를 구분하는 결정 경계(Decision Boundary)를 확립한다. 다차원 특징 공간(Multidimensional Feature Space)에서 이러한 결정 경계는 초평면(Hyperplane)의 형태를 갖는다. 분류 결과(Classification Outcome)는 학습된 결정 경계(Learned Decision Boundary)에 대한 관측 데이터의 상대적 위치에 따라 결정된다.

로지스틱 회귀(Logistic Regression)는 분류 문제(Classification Problem)를 해결하기 위한 중요한 통계적 방법(Statistical Method)으로 발전하였다. 그 명칭에도 불구하고 로지스틱 회귀는 일반적으로 특정 관측 데이터가 특정 범주에 속할 확률(Probability)을 추정하는 데 사용된다. 로지스틱 회귀는 입력 특징의 선형 결합(Linear Combination)을 로지스틱 함수(Logistic Function)를 통해 변환하여 0과 1 사이의 값을 생성한다. 모델 매개변수는 일반적으로 가능도 최대화(Likelihood Maximization) 또는 이와 동등한 교차 엔트로피 손실(Cross-Entropy Loss)의 최소화를 통해 추정된다.

퍼셉트론(Perceptron)은 생물학적 뉴런(Biological Neuron)의 단순화된 모델에서 영감을 얻은 선형 분류의 적응형 접근법(Adaptive Approach)을 도입하였다. 1950년대 프랭크 로젠블랫(Frank Rosenblatt)에 의해 개발된 퍼셉트론은 분류 오차(Classification Error)에 대응하여 내부 가중치(Internal Weight)를 조정하였다. 이러한 학습 메커니즘(Learning Mechanism)은 기계가 학습 사례(Training Example)에 반복적으로 노출됨으로써 결정 경계를 획득할 수 있음을 입증하였으며, 인공신경망(Artificial Neural Network)과 연결주의적 지능(Connectionist Intelligence)의 중요한 기반을 확립하였다.

선형 판별 분석(Linear Discriminant Analysis, LDA)은 역사적으로 중요한 또 다른 분류 접근법(Classification Approach)을 제공한다. 이 방법은 각 범주 내부의 변동성(Within-Class Variability)에 비해 범주 간 분리도(Between-Class Separation)를 향상시키는 특징의 선형 결합을 식별한다. 특징이 정규 분포(Normal Distribution)를 따르고 공통 공분산 구조(Shared Covariance Structure)를 갖는다는 가정하에서 선형 결정 경계(Linear Decision Boundary)를 생성한다. 이러한 방법론(Methodology)은 통계적 패턴 인식(Statistical Pattern Recognition)과 차원 축소(Dimensionality Reduction) 분야에서 특히 중요한 영향을 미쳤다.

서포트 벡터 머신(Support Vector Machine, SVM)의 발전은 선형 분류의 수학적 기반(Mathematical Foundation)을 더욱 발전시켰다. 선형 서포트 벡터 머신(Linear Support Vector Machine)은 필요한 경우 통제된 분류 오차(Controlled Classification Error)를 허용하면서 서로 다른 범주 사이에 큰 마진(Margin)을 확보하는 분리 초평면(Separating Hyperplane)을 식별하고자 한다. 이러한 접근법은 분류 성능(Classification Performance)을 모델 복잡도(Model Complexity) 및 일반화(Generalization)와 연결하며, 통계적 학습 이론(Statistical Learning Theory)에 의해 확립된 중요한 원리들을 반영한다.

정규화(Regularization)는 학습 목적 함수(Learning Objective Function)에 페널티(Penalty)를 도입함으로써 제약이 없는 매개변수 추정(Unconstrained Parameter Estimation)의 한계를 해결한다. 릿지 회귀(Ridge Regression)는 지나치게 큰 회귀 계수를 억제하는 L2 페널티(L2 Penalty)를 적용하는 반면, 라쏘 회귀(Lasso Regression)는 희소 해(Sparse Solution)를 생성할 수 있는 L1 페널티(L1 Penalty)를 적용한다. 이러한 기법들은 모델 안정성(Model Stability)을 향상시키고, 상관관계가 있는 특징(Correlated Feature)을 관리하는 데 도움을 주며, 이용 가능한 관측 데이터의 수가 제한적인 경우 과적합(Overfitting)을 감소시킨다.

선형 모델의 주요 한계(Limitation) 중 하나는 복잡한 비선형 관계(Nonlinear Relationship)를 직접적으로 표현하는 능력이 제한적이라는 것이다. 그러나 특징 공학(Feature Engineering)은 원래의 입력 데이터를 다항식 항(Polynomial Term), 상호작용 항(Interaction Term), 기타 수학적 표현(Mathematical Representation)으로 변환함으로써 선형 모델의 표현 능력(Expressive Capability)을 확장할 수 있다. 이렇게 생성된 모델은 매개변수에 대해서는 여전히 선형성(Linearity)을 유지하면서도 원래의 입력 공간(Original Input Space)에 존재하는 비선형 관계를 포착할 수 있다.

해석 가능성(Interpretability)은 선형 모델의 중요한 장점이다. 선형 모델의 회귀 계수는 입력 특징이 예측 결과에 어떠한 영향을 미치는지에 대한 이해하기 쉬운 정보를 제공하기 때문이다. 그러나 회귀 계수의 해석(Coefficient Interpretation)을 위해서는 특징 스케일링(Feature Scaling), 통계적 가정(Statistical Assumption), 상관관계가 있는 변수(Correlated Variable), 데이터 품질(Data Quality)을 신중하게 고려해야 한다. 변수들 사이의 강한 예측 관계(Predictive Relationship)가 반드시 인과관계(Causality)를 확립하는 것은 아니며, 겉보기에 의미 있는 회귀 계수는 기저의 교란 요인(Confounding Factor)을 반영할 수도 있다.

점차 정교한 비선형 아키텍처(Nonlinear Architecture)가 등장하고 있음에도 불구하고 선형 모델은 현대 인공지능(Contemporary AI)에서 여전히 중요한 역할을 수행한다. 선형 모델은 더욱 복잡한 알고리즘을 평가하기 위한 계산 효율적인 기준 모델(Baseline Model)을 제공하며, 신경망(Neural Network), 어텐션 메커니즘(Attention Mechanism), 현대의 기반 모델(Foundation Model) 내부에서도 필수적인 구성 요소(Essential Component)로 활용된다. 선형 모델의 수학적 원리(Mathematical Principle)는 고전적 통계 추정(Classical Statistical Estimation)과 대규모 최적화(Large-Scale Optimization), 표현 학습(Representation Learning)을 지속적으로 연결하고 있다.

## 06.03 Tree Based Methods

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

트리 기반 방법(Tree-Based Method)은 계층적 구조(Hierarchical Structure)를 통해 의사결정 과정(Decision-Making Process)을 구성하는 기계학습 알고리즘(Machine Learning Algorithm)의 근본적인 범주 중 하나이다. 입력 변수(Input Variable)의 가중 결합(Weighted Combination)을 통해 관계를 설명하는 선형 모델(Linear Model)과 달리, 트리 기반 방법은 관측 데이터를 점차 동질적인 집단(Homogeneous Group)으로 재귀적으로 분할한다. 이러한 접근법은 계산 시스템(Computational System)이 변수 사이의 복잡한 비선형 관계(Nonlinear Relationship)와 상호작용(Interaction)을 포착할 수 있도록 한다.

트리 기반 학습(Tree-Based Learning)의 역사적 기원은 수리 통계학(Mathematical Statistics), 결정 이론(Decision Theory), 정보 이론(Information Theory)에 관한 연구에서 찾아볼 수 있다. 1960년대에 연구자들은 관측 가능한 특성(Observable Characteristic)에 따라 데이터세트(Dataset)를 재귀적으로 분할하는 방법을 개발하였다. 이러한 연구는 인간 전문가의 전문 지식(Human Expertise)에만 의존하는 대신, 경험적 관측 자료(Empirical Observation)로부터 분류 규칙(Classification Rule)을 직접 구축할 수 있는 자동화된 의사결정 시스템(Automated Decision-Making System)의 기반을 확립하였다.

의사결정 트리(Decision Tree)는 일련의 조건부 결정(Conditional Decision)을 표현하는 상호 연결된 노드(Node)와 가지(Branch)로 구성된다. 루트 노드(Root Node)는 초기 관측 데이터의 전체 집합을 나타내며, 내부 노드(Internal Node)는 입력 특징(Input Feature)과 관련된 특정 조건을 평가한다. 가지는 이러한 평가에서 발생할 수 있는 결과를 나타내며, 일반적으로 리프 노드(Leaf Node)라고 불리는 말단 노드(Terminal Node)는 누적된 결정 경로(Decision Path)를 기반으로 최종 예측(Prediction) 또는 분류(Classification) 결과를 제공한다.

의사결정 트리의 구축은 일반적으로 데이터세트를 더 작은 부분집합(Subset)으로 반복적으로 분할하는 재귀적 분할(Recursive Partitioning) 과정을 포함한다. 각각의 내부 노드에서 학습 알고리즘(Learning Algorithm)은 예측 성능(Predictive Performance)을 향상시키는 분할을 식별하기 위해 후보 특징(Candidate Feature)과 분할 조건(Splitting Condition)을 평가한다. 이러한 절차는 최대 트리 깊이(Maximum Tree Depth), 최소 표본 크기(Minimum Sample Size), 불충분한 성능 개선(Insufficient Improvement)과 같이 사전에 정의된 정지 기준(Stopping Criteria)이 충족될 때까지 지속된다.

정보 이론(Information Theory)은 효과적인 분할 조건을 선택하기 위한 중요한 수학적 기반(Mathematical Foundation)을 제공한다. 엔트로피(Entropy)는 서로 다른 범주(Category)에 속하는 관측 데이터의 분포와 관련된 불확실성(Uncertainty)을 측정한다. 정보 이득(Information Gain)은 특정 분할을 통해 달성되는 엔트로피 감소량(Entropy Reduction)을 측정한다. 의사결정 트리 알고리즘(Decision Tree Algorithm)은 정보 이득을 최대화하는 분할을 선택함으로써 점차 높은 정보성과 동질성을 갖는 부분집합을 구축하고자 한다.

로스 퀸란(Ross Quinlan)이 개발한 ID3 알고리즘(ID3 Algorithm)은 자동화된 의사결정 트리 구축(Automated Decision Tree Construction)을 위한 영향력 있는 초기 접근법으로 발전하였다. 이 알고리즘은 사전에 정의된 범주들을 효과적으로 구분하는 속성(Attribute)을 선택하기 위해 정보 이득을 활용하였다. 후속 알고리즘인 C4.5는 연속형 변수(Continuous Variable), 결측값(Missing Value), 이득 비율(Gain Ratio), 가지치기 메커니즘(Pruning Mechanism)을 지원함으로써 이러한 기능을 확장하였으며, 의사결정 트리 학습을 더욱 복잡한 현실 세계의 데이터세트(Real-World Dataset)에 적용할 수 있도록 하였다.

일반적으로 CART라고 알려진 분류 및 회귀 트리(Classification and Regression Trees)는 범주형 예측(Categorical Prediction)과 수치적 예측(Numerical Prediction) 작업 모두를 위한 트리 구축의 통합 프레임워크(Unified Framework)를 도입하였다. 분류 트리(Classification Tree)는 일반적으로 후보 분할(Candidate Partition)을 평가하기 위해 지니 불순도 기준(Gini Impurity Criterion)을 사용하며, 회귀 트리(Regression Tree)는 주로 제곱 예측 오차(Squared Prediction Error)를 최소화한다. CART는 일반적으로 각각의 내부 노드가 두 개의 가지를 생성하는 이진 의사결정 트리(Binary Decision Tree)를 구축한다.

회귀 트리(Regression Tree)는 계층적 의사결정(Hierarchical Decision-Making)을 연속적인 수치 결과(Continuous Numerical Outcome)를 포함하는 문제로 확장한다. 관측 데이터를 사전에 정의된 범주에 할당하는 대신, 회귀 트리는 입력 공간(Input Space)을 수치적 예측값(Numerical Prediction)과 연관된 여러 영역(Region)으로 분할한다. 각각의 말단 노드는 일반적으로 해당 노드에 포함된 학습 관측 데이터(Training Observation)의 평균 목표값(Mean Target Value)을 나타내며, 이를 통해 모델은 구간별 상수 예측(Piecewise Constant Prediction)을 사용하여 비선형 관계를 근사할 수 있다.

트리 기반 방법의 주요 장점 중 하나는 입력 변수 사이의 상호작용을 명시적으로 정의하지 않고도 이를 포착할 수 있다는 것이다. 연속적인 분할 결정(Splitting Decision)은 특정 변수의 영향이 다른 변수의 값에 따라 달라지는 조건부 관계(Conditional Relationship)를 확립한다. 이러한 특성은 데이터의 기저 관계(Underlying Data Relationship)가 복잡하거나 수학적으로 설명하기 어려운 경우에 의사결정 트리를 특히 유용하게 만든다.

유연성(Flexibility)에도 불구하고 개별 의사결정 트리(Individual Decision Tree)는 과적합(Overfitting)에 취약하다. 깊게 구축된 트리는 의미 있는 일반적 관계(General Relationship) 대신 측정 잡음(Measurement Noise), 우연한 상관관계(Accidental Correlation), 학습 관측 데이터에 매우 특수한 특성까지 포착할 수 있다. 가지치기 기법(Pruning Technique)은 충분한 예측 가치(Predictive Value)를 제공하지 못하는 가지를 제거함으로써 이러한 한계를 해결하며, 이를 통해 모델 복잡도(Model Complexity)를 감소시키고 일반화 성능(Generalization Performance)을 향상시킬 수 있다.

일반적으로 배깅(Bagging)이라고 알려진 부트스트랩 집계(Bootstrap Aggregating)는 트리 기반 학습의 안정성(Stability)을 향상시키기 위한 중요한 접근법을 도입하였다. 여러 개의 의사결정 트리는 원본 데이터세트(Original Dataset)로부터 생성된 부트스트랩 표본(Bootstrap Sample)을 사용하여 학습된다. 이후 각 트리의 예측 결과는 평균화(Averaging) 또는 투표(Voting)를 통해 결합된다. 이러한 앙상블 방법론(Ensemble Methodology)은 학습 관측 데이터의 변화에 대한 개별 트리의 민감도(Sensitivity)를 감소시키며, 예측 분산(Prediction Variance)을 상당히 줄일 수 있다.

랜덤 포레스트(Random Forest)는 의사결정 트리 구축 과정에 추가적인 무작위성(Randomness)을 도입함으로써 배깅을 확장하였다. 2001년 레오 브레이먼(Leo Breiman)에 의해 널리 알려진 랜덤 포레스트는 일반적으로 각각의 분할 노드(Splitting Node)에서 무작위로 선택된 입력 특징의 부분집합(Randomly Selected Feature Subset)을 평가한다. 이러한 메커니즘은 개별 트리 사이의 상관관계(Correlation)를 감소시키며, 결합된 예측 결과가 다양한 분류 및 회귀 문제(Regression Problem)에서 향상된 강건성(Robustness)과 일반화 성능을 달성할 수 있도록 한다.

부스팅(Boosting)은 여러 모델을 독립적으로 구축하는 대신 순차적으로 구축하는 또 다른 영향력 있는 앙상블 학습 전략(Ensemble Learning Strategy)을 도입하였다. 각각의 후속 모델(Successive Model)은 이전까지 구축된 앙상블(Ensemble)의 취약점을 보완하고자 한다. 그래디언트 부스팅(Gradient Boosting)은 새로운 모델을 지정된 손실 함수(Loss Function)의 음의 기울기(Negative Gradient)에 적합시키는 방식으로 이러한 원리를 구현하며, 상대적으로 단순한 학습기(Simple Learner)의 가법적 결합(Additive Combination)을 통해 예측 성능을 점진적으로 향상시킨다.

XGBoost, LightGBM, CatBoost를 포함하는 현대의 그래디언트 부스팅 의사결정 트리(Gradient-Boosted Decision Tree, GBDT) 구현체는 트리 기반 학습의 실용적 능력(Practical Capability)을 크게 확장하였다. 이러한 프레임워크(Framework)는 계산 최적화(Computational Optimization), 정규화(Regularization), 효율적인 분할 선택(Efficient Split Selection), 특화된 데이터 처리 기법(Specialized Data Processing Technique)을 통합한다. 이러한 방법들은 과학 연구(Scientific Research), 금융(Finance), 제조(Manufacturing), 산업 분석(Industrial Analytics)에서 접하게 되는 구조화된 데이터(Structured Data)와 표 형식 데이터(Tabular Data)를 처리하는 데 특히 높은 경쟁력을 유지하고 있다.

해석 가능성(Interpretability)은 개별 의사결정 트리의 중요한 장점이다. 이는 의사결정 트리의 계층적 구조를 일련의 조건부 규칙(Conditional Rule)으로 분석할 수 있기 때문이다. 그러나 대규모 트리(Large Tree)와 복잡한 앙상블(Complex Ensemble)은 직접적으로 해석하기가 훨씬 어렵다. 특징 중요도 측정(Feature Importance Measure), 순열 중요도(Permutation Importance), SHAP(Shapley Additive Explanations)과 같은 설명 기법(Explanation Technique)은 방법론적 한계(Methodological Limitation)가 존재하지만, 입력 변수가 모델의 예측 결과에 어떻게 기여하는지를 분석하기 위한 메커니즘을 제공한다.

트리 기반 방법은 실제 적용 가능성(Practical Applicability)에 영향을 미치는 본질적인 한계(Inherent Limitation)도 가지고 있다. 학습 데이터(Training Data)의 작은 변화가 상당히 다른 분할 구조(Splitting Structure)를 생성하는 경우 개별 트리는 불안정해질 수 있다. 표준적인 축 정렬 트리(Axis-Aligned Tree)는 특정한 매끄러운 관계(Smooth Relationship)를 근사하기 위해 다수의 분할을 필요로 할 수 있으며, 회귀 트리는 일반적으로 학습 관측 데이터에 포함된 목표값(Target Value)의 범위를 벗어나는 영역에서 제한적인 외삽 능력(Extrapolation Capability)을 나타낸다.

궁극적으로 트리 기반 방법은 통계적 학습(Statistical Learning), 자동화된 규칙 발견(Automated Rule Discovery), 계층적 의사결정(Hierarchical Decision-Making) 사이의 중요한 연결 관계를 확립하였다. 이러한 방법의 발전은 계산 시스템이 관측 데이터(Observed Data)로부터 유연한 의사결정 구조(Flexible Decision Structure)를 직접 구축할 수 있음을 입증하였다. 초기 의사결정 트리(Early Decision Tree)에서 현대의 앙상블 아키텍처(Modern Ensemble Architecture)에 이르기까지, 이러한 방법들은 선형 모델(Linear Model)과 신경망(Neural Network)에 대한 강력한 대안으로 지속적으로 활용되고 있다.

## 06.04 Probabilistic Methods

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

확률적 방법(Probabilistic Method)은 불확실성(Uncertainty)을 계산 모델(Computational Model)에 명시적으로 통합하는 기계학습(Machine Learning)의 근본적인 접근법이다. 관측 데이터(Observed Data)와 예측값(Prediction)을 완전히 결정론적인 수량(Deterministic Quantity)으로 취급하는 대신, 확률적 방법은 확률 분포(Probability Distribution)를 통해 관계를 설명한다. 이러한 관점은 이용 가능한 정보가 불완전하거나 잡음(Noise)을 포함하거나 모호한 경우에도 지능형 시스템(Intelligent System)이 합리적인 예측과 의사결정(Decision-Making)을 수행할 수 있도록 한다.

확률적 학습(Probabilistic Learning)의 역사적 기반은 확률 이론(Probability Theory)과 수리 통계학(Mathematical Statistics)의 발전으로 거슬러 올라간다. 토머스 베이즈(Thomas Bayes), 피에르시몽 라플라스(Pierre-Simon Laplace), 그리고 이후의 통계학자들은 불확실성하에서의 추론(Reasoning under Uncertainty)을 위한 수학적 원리(Mathematical Principle)를 확립하는 데 기여하였다. 연구자들이 순수하게 결정론적이고 규칙 기반인 계산 시스템(Deterministic and Rule-Based Computational System)의 한계를 인식함에 따라 이러한 원리들은 점차 인공지능(Artificial Intelligence)의 중요한 구성 요소가 되었다.

확률적 학습의 핵심 원리 중 하나는 관측 데이터를 기저의 확률 과정(Underlying Stochastic Process)에서 생성된 결과로 해석할 수 있다는 것이다. 동일한 조건이 항상 동일한 결과를 생성한다고 가정하는 대신, 확률적 모델(Probabilistic Model)은 수학적 분포(Mathematical Distribution)를 통해 변동성(Variability)을 고려한다. 학습 과정(Learning Process)은 이러한 분포의 특성을 추정하고, 이전에 관측하지 못한 데이터에 대한 신뢰성 있는 예측을 지원하는 통계적 의존 관계(Statistical Dependency)를 식별하는 과정으로 구성된다.

베이즈 정리(Bayes\' Theorem)는 확률적 기계학습(Probabilistic Machine Learning)의 가장 중요한 수학적 기반 중 하나를 제공한다. 베이즈 정리는 사전 확률(Prior Probability), 가능도(Likelihood), 사후 확률(Posterior Probability) 사이의 관계를 확립함으로써 새로운 증거(New Evidence)를 이용할 수 있게 되었을 때 기존의 믿음(Belief)을 갱신할 수 있도록 한다. 이러한 메커니즘(Mechanism)은 이전에 획득한 지식(Acquired Knowledge)과 관측 정보(Observed Information)를 결합하기 위한 체계적인 프레임워크(Systematic Framework)를 제공하며, 불확실한 환경에서 적응적 추론(Adaptive Reasoning)을 지원한다.

최대 가능도 추정(Maximum Likelihood Estimation, MLE)은 확률적 모델의 매개변수(Model Parameter)를 추정하기 위한 근본적인 방법론(Methodology)으로 등장하였다. 이 방법은 지정된 통계적 모델(Statistical Model)하에서 관측된 데이터세트(Dataset)가 생성될 가능도를 최대화하는 매개변수 값을 식별한다. 이러한 접근법은 경험적 관측 자료(Empirical Observation)와 모델 구축(Model Construction) 사이의 수학적 연결 관계를 확립하며, 수많은 분류(Classification), 회귀(Regression), 생성 학습 알고리즘(Generative Learning Algorithm)의 기반을 형성한다.

최대 사후 확률 추정(Maximum a Posteriori Estimation, MAP)은 모델 매개변수에 대한 사전 확률 분포(Prior Probability Distribution)를 통합함으로써 최대 가능도 추정을 확장한다. 관측 데이터에만 의존하는 대신, 이러한 접근법은 경험적 증거(Empirical Evidence)와 이전에 확립된 가정(Established Assumption)을 결합한다. 적절한 조건하에서 사전 분포(Prior Distribution)는 정규화 효과(Regularization Effect)를 제공하며, 이용 가능한 관측 데이터가 제한적인 경우 과적합(Overfitting)을 감소시키고 매개변수 추정(Parameter Estimation)을 향상시킬 수 있다.

베이지안 학습(Bayesian Learning)은 사후 확률 분포(Posterior Probability Distribution)를 통해 모델 매개변수에 대한 불확실성을 표현함으로써 이러한 원리들을 확장한다. 단일한 최적 매개변수 구성(Optimal Parameter Configuration)만을 선택하는 대신, 베이지안 접근법(Bayesian Approach)은 여러 가지 가능한 매개변수 구성(Plausible Parameter Configuration)에 대한 예측 결과를 통합할 수 있다. 이러한 방법론은 불확실성에 대한 더욱 풍부한 표현(Rich Representation)을 제공하지만, 복잡한 모델의 사후 분포(Posterior Distribution)를 계산하기 위해서는 상당한 계산 자원(Computational Resource)이 필요할 수 있다.

나이브 베이즈 분류기(Naive Bayes Classifier)는 패턴 인식(Pattern Recognition)과 분류 분야에서 확률적 방법을 적용한 영향력 있는 초기 사례로 발전하였다. 이 분류기는 특정 클래스(Class)가 주어졌을 때 입력 특징(Input Feature)들이 조건부 독립(Conditional Independence)이라는 가정을 사용함으로써 확률 계산(Probability Calculation)을 상당히 단순화한다. 이러한 제한적인 가정(Restrictive Assumption)에도 불구하고 나이브 베이즈는 문서 분류(Document Classification), 스팸 탐지(Spam Detection), 정보 검색(Information Retrieval)과 같은 응용 분야에서 유용한 예측 성능(Predictive Performance)을 달성하는 경우가 많다.

확률적 학습은 생성적 모델링(Generative Modeling)과 판별적 모델링(Discriminative Modeling) 접근법을 구분한다. 생성 모델(Generative Model)은 관측 데이터와 관련 범주(Category)가 어떠한 결합 분포(Joint Distribution)를 형성하는지를 설명하는 반면, 판별 모델(Discriminative Model)은 조건부 확률(Conditional Probability) 또는 결정 경계(Decision Boundary)를 직접 추정한다. 생성적 접근법(Generative Approach)은 데이터 생성(Data Generation)과 결측 관측값(Missing Observation)에 대한 추론을 지원할 수 있는 반면, 판별적 접근법(Discriminative Approach)은 주로 입력(Input)과 출력(Output) 사이의 예측 관계(Predictive Relationship)에 중점을 둔다.

가우시안 혼합 모델(Gaussian Mixture Model, GMM)은 데이터세트 내부의 숨겨진 구조(Hidden Structure)를 발견하기 위한 확률적 학습의 중요한 사례를 제공한다. 가우시안 혼합 모델은 복잡한 확률 분포를 여러 가우시안 구성 요소(Gaussian Component)의 가중 결합(Weighted Combination)으로 표현한다. 기댓값 최대화 알고리즘(Expectation-Maximization Algorithm, EM)은 잠재 구성 요소 할당(Latent Component Assignment)을 추정하는 과정과 모델 매개변수를 갱신하는 과정을 교대로 수행함으로써 매개변수 추정을 지원하며, 사전에 정의된 범주 레이블(Category Label) 없이도 확률적 군집화(Probabilistic Clustering)를 수행할 수 있도록 한다.

은닉 마르코프 모델(Hidden Markov Model, HMM)은 확률적 학습을 순차적 관측 데이터(Sequential Observation)와 시간적 의존 관계(Temporal Dependency)로 확장하였다. 이러한 모델은 상태 전이 확률(State Transition Probability)에 따라 변화하는 은닉 상태(Hidden State)와 방출 분포(Emission Distribution)를 통해 관측 가능한 결과를 생성하는 시스템을 표현한다. 이러한 모델들은 심층 신경망 아키텍처(Deep Neural Architecture)가 광범위하게 도입되기 이전에 음성 인식(Speech Recognition), 생물학적 서열 분석(Biological Sequence Analysis), 시간적 패턴 인식(Temporal Pattern Recognition) 분야에서 특히 중요한 영향을 미쳤다.

확률적 그래프 모델(Probabilistic Graphical Model)은 여러 변수 사이의 통계적 의존 관계를 구조적으로 표현하는 방법을 도입하였다. 베이지안 네트워크(Bayesian Network)는 조건부 의존 관계(Conditional Dependency)를 표현하기 위해 방향성 비순환 그래프(Directed Acyclic Graph, DAG)를 사용하는 반면, 마르코프 랜덤 필드(Markov Random Field, MRF)는 확률적 관계(Probabilistic Relationship)를 설명하기 위해 무방향 그래프(Undirected Graph)를 사용한다. 이러한 표현 방식은 복잡한 결합 확률 분포(Joint Probability Distribution)를 단순화할 수 있으며, 불완전한 정보하에서 추론(Inference), 예측(Prediction), 논리적 추론(Reasoning)을 수행하기 위한 수학적 메커니즘을 제공한다.

불확실성 추정(Uncertainty Estimation)은 확률적 방법의 중요한 장점이다. 우연적 불확실성(Aleatoric Uncertainty)은 관측 과정에 내재된 변동성(Inherent Variability)과 잡음으로부터 발생하는 반면, 인식론적 불확실성(Epistemic Uncertainty)은 이용 가능한 지식이나 모델 추정(Model Estimation)의 한계를 반영한다. 이러한 불확실성의 발생 원인(Source of Uncertainty)을 구분하는 것은 지능형 시스템이 예측 신뢰성(Prediction Reliability)을 평가하고, 불충분한 증거(Insufficient Evidence)를 식별하며, 익숙하지 않은 운용 환경(Operational Environment)에서 더욱 합리적인 의사결정을 수행하도록 지원한다.

이론적 장점(Theoretical Advantage)에도 불구하고 확률적 방법은 상당한 계산적 과제(Computational Challenge)와 실용적 과제(Practical Challenge)에 직면한다. 모델이 수많은 상호 연결된 변수(Interconnected Variable) 또는 복잡한 확률 분포를 포함하는 경우 정확 추론(Exact Inference)은 현실적으로 계산하기 어려워질 수 있다. 몬테카를로 표본 추출(Monte Carlo Sampling), 마르코프 연쇄 몬테카를로(Markov Chain Monte Carlo, MCMC), 변분 추론(Variational Inference)을 포함하는 근사 추론 기법(Approximate Inference Technique)은 불확실한 수량에 대해 계산적으로 처리 가능한 근사값(Computationally Manageable Approximation)을 구축함으로써 이러한 한계를 해결한다.

확률적 방법의 영향은 현대 기계학습(Contemporary Machine Learning)과 인공지능 전반에 걸쳐 확장되고 있다. 베이지안 최적화(Bayesian Optimization), 확률적 로봇공학(Probabilistic Robotics), 변분 오토인코더(Variational Autoencoder, VAE), 확산 모델(Diffusion Model), 자기회귀 언어 모델(Autoregressive Language Model)은 다양한 형태로 확률적 원리(Probabilistic Principle)를 통합한다. 자율 시스템(Autonomous System)에서는 확률적 상태 추정(Probabilistic State Estimation)과 센서 융합(Sensor Fusion)이 불확실한 물리적 조건(Physical Condition)하에서 환경 인식(Environmental Perception), 위치 추정(Localization), 의사결정을 지원한다.

궁극적으로 확률적 방법은 불확실성을 제거해야 할 예외적인 조건(Exceptional Condition)이 아니라 기계 지능(Machine Intelligence)에서 반드시 고려해야 할 근본적인 요소(Fundamental Consideration)로 확립하였다. 이러한 방법의 발전은 수리 통계학(Mathematical Statistics), 귀납적 학습(Inductive Learning), 예측 모델링(Predictive Modeling), 합리적 의사결정(Rational Decision-Making)을 통합된 계산적 관점(Unified Computational Perspective)에서 연결하였다. 이러한 기반은 현대 기계학습, 생성형 인공지능(Generative AI), 그리고 신뢰성 있는 자율 시스템(Reliable Autonomous System)의 발전에 지속적으로 영향을 미치고 있다.

## 06.05 The ML Paradigm

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

기계학습 패러다임(Machine Learning Paradigm)은 인공지능(Artificial Intelligence)의 발전 과정에서 근본적인 변화를 나타내며, 명시적으로 프로그래밍된 지식(Explicitly Programmed Knowledge)에서 계산적 학습(Computational Learning)을 통해 획득한 지식으로 중심을 이동시켰다. 인간 전문가(Human Expert)가 지능적 행동(Intelligent Behavior)을 제어하는 모든 규칙을 정의하도록 요구하는 대신, 기계학습은 시스템이 유용한 관계를 발견하고, 예측 모델(Predictive Model)을 구축하며, 경험(Experience)을 통해 성능을 향상시킬 수 있도록 한다.

전통적인 프로그래밍(Traditional Programming)은 인간 개발자(Human Developer)가 입력 데이터(Input Data)를 원하는 출력(Desired Output)으로 변환하는 명령(Instruction)을 명시하는 방식에 의존한다. 이러한 접근법은 명확하게 정의된 계산 문제(Computational Problem)에서는 여전히 효과적이지만, 복잡한 관계(Complex Relationship), 불확실한 관측(Uncertain Observation), 변화하는 환경(Changing Environment)을 포함하는 작업에서는 점차 어려워진다. 기계학습은 계산 시스템(Computational System)이 대표성 있는 데이터(Representative Data)로부터 적절한 결정 함수(Decision Function)를 추정할 수 있도록 함으로써 이러한 한계를 해결한다.

기계학습 패러다임의 등장은 수리 통계학(Mathematical Statistics), 패턴 인식(Pattern Recognition), 최적화 이론(Optimization Theory), 컴퓨터 과학(Computer Science)의 융합(Convergence)에서 비롯되었다. 적응형 시스템(Adaptive System)에 관한 초기 연구는 계산 기계(Computational Machine)가 관측된 결과(Observed Outcome)에 대응하여 내부 매개변수(Internal Parameter)를 수정할 수 있음을 입증하였다. 1950년대 아서 새뮤얼(Arthur Samuel)의 컴퓨터 체커 게임(Computer Checkers)에 관한 연구는 기계학습이 인공지능 내부에서 독립적인 연구 방향(Distinct Research Direction)으로 확립되는 데 기여하였다.

기계학습의 근본적인 특징(Fundamental Characteristic)은 학습 과정(Learning Process)과 실행 과정(Execution Process)이 분리된다는 것이다. 학습(Training) 과정에서 알고리즘(Algorithm)은 이용 가능한 관측 데이터를 분석하고, 지정된 목표(Specified Objective)에 따라 모델 매개변수(Model Parameter)를 조정한다. 추론(Inference) 과정에서는 학습된 모델이 이전에 관측하지 못한 입력을 처리하여 예측(Prediction) 또는 결정(Decision)을 생성한다. 이러한 분리는 전체 학습 과정을 다시 수행하지 않고도 획득된 계산 능력(Acquired Computational Capability)을 반복적으로 적용할 수 있도록 한다.

기계학습 패러다임은 일반적으로 데이터(Data), 모델 표현(Model Representation), 학습 목표(Learning Objective)라는 세 가지 필수 요소(Essential Element)를 포함한다. 데이터는 문제 영역(Problem Domain)에 관한 경험적 정보(Empirical Information)를 제공하며, 모델은 관계를 표현하기 위한 수학적 구조(Mathematical Structure)를 확립한다. 학습 목표는 후보 해(Candidate Solution)를 평가하는 데 사용되는 기준(Criterion)을 정의한다. 이러한 요소들은 함께 시스템이 어떠한 정보를 획득할 수 있는지, 그리고 획득한 정보를 얼마나 효과적으로 적용할 수 있는지를 결정한다.

지도학습(Supervised Learning)은 기계학습 패러다임에서 가장 널리 채택된 접근법 중 하나로 발전하였다. 지도학습은 알려진 목표값(Target Value) 또는 범주 레이블(Category Label)과 연관된 학습 관측 데이터(Training Observation)를 활용하여 입력과 출력 사이의 관계를 추정한다. 분류(Classification)와 회귀(Regression)는 지도학습의 주요 응용 범주(Application Category)를 나타낸다. 그 결과 생성된 모델은 학습 이후에 접하게 되는 새로운 관측 데이터에 대해서도 학습된 관계(Learned Relationship)를 일반화(Generalization)하고자 한다.

비지도학습(Unsupervised Learning)은 명시적인 목표 레이블(Explicit Target Label)을 이용할 수 없는 상황으로 계산적 학습을 확장한다. 사전에 정의된 정답(Predefined Answer)을 재현하는 대신, 비지도학습 알고리즘(Unsupervised Learning Algorithm)은 관측 데이터 내부의 기저 구조(Underlying Structure), 통계적 의존 관계(Statistical Dependency), 의미 있는 표현(Meaningful Representation)을 발견하고자 한다. 군집화(Clustering), 차원 축소(Dimensionality Reduction), 밀도 추정(Density Estimation)은 계산 시스템이 인간의 직접적인 지도(Direct Human Supervision) 없이도 유용한 정보를 추출할 수 있음을 보여준다.

강화학습(Reinforcement Learning)은 에이전트(Agent)와 환경(Environment) 사이의 상호작용(Interaction)을 기반으로 하는 새로운 학습 메커니즘(Learning Mechanism)을 도입한다. 개별 관측 데이터에 대한 정답을 제공받는 대신, 에이전트는 자신의 행동(Action)과 그 결과(Consequence)에 연관된 보상 신호(Reward Signal)를 제공받는다. 학습 과정은 기대 누적 보상(Expected Cumulative Reward)을 최대화하는 정책(Policy)을 개발하는 과정으로 구성되며, 계산적 학습, 순차적 의사결정(Sequential Decision-Making), 적응적 행동(Adaptive Behavior) 사이의 연결 관계를 확립한다.

통계적 학습 이론(Statistical Learning Theory)의 발전은 기계학습 시스템(Machine Learning System)의 신뢰성(Reliability)을 이해하기 위한 수학적 기반(Mathematical Foundation)을 제공하였다. 경험적 위험(Empirical Risk), 모델 용량(Model Capacity), 일반화 오차(Generalization Error), 정규화(Regularization)와 같은 개념은 학습 성능(Training Performance)과 예측 신뢰성(Predictive Reliability) 사이의 체계적인 관계를 확립하였다. 이러한 원리들은 성공적인 학습(Successful Learning)을 위해서는 학습 데이터세트(Training Dataset)에 포함된 관측 데이터를 정확하게 재현하는 것 이상의 능력이 필요하다는 사실을 입증하였다.

모델 표현(Model Representation)은 기계학습 패러다임에서 핵심적으로 고려해야 할 요소이다. 선형 모델(Linear Model)은 특징(Feature)의 가중 결합(Weighted Combination)을 통해 관계를 설명하는 반면, 트리 기반 방법(Tree-Based Method)은 계층적 의사결정 구조(Hierarchical Decision Structure)를 구축한다. 확률적 방법(Probabilistic Method)은 통계적 분포(Statistical Distribution)를 통해 불확실성(Uncertainty)을 통합하며, 신경망(Neural Network)은 상호 연결된 계산 단위(Interconnected Computational Unit)를 활용한다. 각각의 표현 방식은 서로 다른 가정(Assumption), 능력(Capability), 한계(Limitation)를 도입한다.

최적화(Optimization)는 기계학습 모델이 매개변수를 획득하는 데 필요한 계산적 메커니즘(Computational Mechanism)을 제공한다. 학습 알고리즘(Learning Algorithm)은 손실 함수(Loss Function)를 최소화하거나 지정된 목적 함수(Objective Function)를 최대화하는 매개변수 구성(Parameter Configuration)을 식별하고자 한다. 문제의 수학적 구조에 따라 최적화는 해석적 해(Analytical Solution), 반복적 기울기 기반 방법(Iterative Gradient-Based Method), 확률적 추정(Probabilistic Estimation), 기타 수치적 탐색 절차(Numerical Search Procedure)를 포함할 수 있다.

일반화(Generalization)는 의미 있는 기계학습과 단순한 암기(Memorization)를 구분하는 핵심적인 특성이다. 모델은 학습 과정에서 접했던 특정 관측 데이터의 범위를 넘어 지속적으로 유용한 관계를 포착해야 한다. 과적합(Overfitting)은 모델이 학습 사례(Training Example)에 지나치게 적응할 때 발생하는 반면, 과소적합(Underfitting)은 모델의 표현 방식이 본질적인 관계(Essential Relationship)를 포착하지 못할 때 발생한다. 효과적인 학습(Effective Learning)을 위해서는 모델 유연성(Model Flexibility), 이용 가능한 증거(Available Evidence), 예측 신뢰성 사이의 균형을 유지해야 한다.

경험적 평가(Empirical Evaluation)는 기계학습 연구(Machine Learning Research)와 공학(Engineering)을 정의하는 중요한 특징으로 발전하였다. 독립적인 시험(Independent Testing), 검증 절차(Validation Procedure), 교차 검증(Cross-Validation), 표준화된 벤치마크(Standardized Benchmark)는 다양한 대안적 알고리즘(Alternative Algorithm)을 비교하기 위한 메커니즘을 제공한다. 평가 지표(Evaluation Metric)는 단순히 계산하기 편리한 수학적 수량(Mathematical Quantity)이 아니라 실제 응용 분야의 목표(Application Objective)를 반영해야 한다. 신뢰성 있는 평가(Reliable Assessment)를 위해서는 데이터 누출(Data Leakage)과 표본 추출 편향(Sampling Bias)에도 신중한 주의를 기울여야 한다.

기계학습 패러다임은 인공지능 개발(Artificial Intelligence Development)에서 데이터의 역할을 근본적으로 변화시켰다. 데이터는 사전에 정의된 소프트웨어(Predefined Software)에 의해 처리되는 단순한 입력이 아니라 계산 능력(Computational Capability)을 구축하기 위한 핵심 자원(Primary Resource)이 되었다. 결과적으로 데이터 획득(Data Acquisition), 데이터 주석(Data Annotation), 전처리(Preprocessing), 품질 관리(Quality Management), 데이터 대표성(Data Representativeness)은 지능형 시스템(Intelligent System)의 성능과 신뢰성에 직접적인 영향을 미치는 필수적인 공학 활동(Engineering Activity)으로 등장하였다.

기계학습의 실용적 도입(Practical Adoption)은 정보 검색(Information Retrieval), 금융 분석(Financial Analysis), 의료 진단(Medical Diagnosis), 제조(Manufacturing), 컴퓨터 비전(Computer Vision), 자율 시스템(Autonomous System) 등 다양한 분야로 확장되었다. 이러한 발전은 데이터 수집(Data Collection), 모델 학습(Model Training), 성능 평가(Performance Evaluation), 배포(Deployment), 모니터링(Monitoring)을 포함하는 반복적 공학 수명주기(Iterative Engineering Lifecycle)를 확립하였다. 전통적인 정적 소프트웨어(Conventional Static Software)와 달리, 배포된 학습 시스템(Deployed Learning System)은 운용 조건(Operational Condition)이나 기저 데이터 분포(Underlying Data Distribution)가 변화할 때 주기적인 적응(Periodic Adaptation)을 필요로 할 수 있다.

기계학습 패러다임은 이후에 등장한 심층 학습 혁명(Deep Learning Revolution)의 학문적 기반(Intellectual Foundation)도 확립하였다. 고전적 접근법(Classical Approach)은 수작업으로 설계된 특징(Manually Engineered Feature)에 의존하는 경우가 많았던 반면, 심층 신경망(Deep Neural Network)은 계층적 표현(Hierarchical Representation)을 자동으로 학습하기 위한 메커니즘을 도입하였다. 증가하는 계산 자원(Computational Resource), 더욱 방대한 데이터세트(Large-Scale Dataset), 향상된 최적화 기법(Optimization Technique)은 이러한 아키텍처(Architecture)가 기계학습을 점차 복잡한 문제 영역(Complex Domain)으로 확장할 수 있도록 하였다.

궁극적으로 기계학습 패러다임은 인공지능을 수작업으로 구축된 지식(Manually Constructed Knowledge)이 지배하는 학문 분야에서 경험적 학습(Empirical Learning)과 계산적 적응(Computational Adaptation)에 의해 점차 주도되는 학문 분야로 변화시켰다. 이러한 패러다임은 통계적 추론(Statistical Inference), 수학적 최적화(Mathematical Optimization), 패턴 인식(Pattern Recognition), 예측 모델링(Predictive Modeling)을 연결하는 통합된 방법론(Unified Methodology)을 확립하였다. 이러한 원리들은 오늘날에도 심층 학습(Deep Learning), 기반 모델(Foundation Model), 생성형 인공지능(Generative Artificial Intelligence), 자율 지능형 시스템(Autonomous Intelligent System)의 근본적인 기반으로 유지되고 있다.
