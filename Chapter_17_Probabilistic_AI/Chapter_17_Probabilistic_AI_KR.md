**Volume 00.01. AI Foundations**

# 17. Probabilistic AI

## 17.00 Probability Theory

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

확률 이론(Probability Theory)은 인공지능(Artificial Intelligence)에서 불확실성(Uncertainty)을 표현하고, 불완전한 정보(Incomplete Information)를 해석하며, 합리적인 의사결정(Rational Decision-Making)을 수행하기 위한 수학적 기반(Mathematical Foundation)을 제공한다. 정확한 입력과 예측 가능한 결과를 가정하는 결정론적 접근법(Deterministic Approach)과 달리, 확률적 접근법(Probabilistic Approach)은 실제 환경에 무작위성(Randomness), 모호성(Ambiguity), 불완전한 관측(Imper­fect Observation)이 존재한다는 사실을 인정한다. 따라서 지능(Intelligence)은 절대적인 결론에만 의존하기보다 다양한 가능성을 추론할 수 있는 능력을 필요로 한다.

확률(Probability)의 기본 개념은 특정 사건(Event)이 발생할 가능성을 수치적으로 표현하는 것이다. 확률값(Probability Value)은 0에서 1 사이의 범위를 가지며, 0은 불가능한 사건(Impossible Event)을, 1은 확실한 사건(Certain Event)을 나타낸다. 다만 연속 확률 모델(Continuous Probability Model)에서는 이러한 경계값에 대한 더욱 신중한 해석이 필요하다. 중간값은 서로 다른 가능성의 정도를 표현하며, 지능형 시스템(Intelligent System)이 불확실성을 정량화하고 대안적 가설(Alternative Hypothesis)을 체계적으로 비교할 수 있도록 한다.

표본 공간(Sample Space)은 무작위 실험(Random Experiment)이나 확률적 과정(Stochastic Process)에서 발생할 수 있는 모든 결과의 집합을 의미한다. 사건(Event)은 특정 조건을 충족하는 결과를 포함하는 표본 공간의 부분집합(Subset)이다. 인공지능에서 표본 공간은 가능한 환경 상태(Environmental State), 객체 범주(Object Category), 언어적 해석(Linguistic Interpretation), 미래 관측(Future Observation) 등을 표현할 수 있다. 적절한 표본 공간을 정의하는 것은 확률적 추론(Probabilistic Reasoning)이 수행될 수 있는 수학적 경계(Mathematical Boundary)를 설정하는 과정이다.

확률 이론은 확률 계산(Probability Calculation)의 일관성(Consistency)을 보장하는 수학적 공리(Mathematical Axiom)를 통해 형식적으로 확립된다. 이러한 공리는 확률값이 음수가 아니어야 하며, 전체 표본 공간의 확률은 1이어야 하고, 상호 배타적 사건(Mutually Exclusive Event)에 대해서는 가법성(Additivity)이 성립해야 한다고 규정한다. 이러한 원리는 모순된 확률 할당(Probability Assignment)을 방지하고 복잡한 확률 모델(Probabilistic Model)을 구축하기 위한 신뢰성 있는 수학적 체계(Mathematical Framework)를 제공한다.

확률 변수(Random Variable)는 불확실한 결과를 수학적으로 분석할 수 있는 수치적 값(Numerical Value)으로 변환한다. 이산 확률 변수(Discrete Random Variable)는 객체 범주나 장비 고장 상태(Equipment Failure State)와 같이 셀 수 있는 결과를 표현하며, 연속 확률 변수(Continuous Random Variable)는 온도(Temperature), 속도(Velocity), 센서 측정값(Sensor Measurement)과 같은 연속적인 물리량을 표현한다. 인공지능 시스템은 확률 변수를 통해 불확실한 관측값을 계산 처리(Computational Processing)에 적합한 구조화된 수학적 표현(Structured Mathematical Representation)으로 변환한다.

확률 분포(Probability Distribution)는 확률 변수의 가능한 값들에 확률이 어떻게 할당되는지를 설명한다. 이산 확률 분포(Discrete Probability Distribution)는 확률 질량 함수(Probability Mass Function)를 사용하며, 연속 확률 분포(Continuous Probability Distribution)는 일반적으로 확률 밀도 함수(Probability Density Function)를 사용한다. 대표적인 확률 분포에는 베르누이 분포(Bernoulli Distribution), 이항 분포(Binomial Distribution), 가우시안 분포(Gaussian Distribution), 푸아송 분포(Poisson Distribution), 범주형 분포(Categorical Distribution)가 포함된다. 각각의 분포는 특정 통계적 특성(Statistical Characteristic)을 반영하며, 개별 문제 영역의 불확실성을 수학적으로 표현한다.

기댓값(Expected Value)은 가능한 결과에 각각의 확률을 가중치로 적용한 평균값을 의미하며, 불확실한 수량을 평가하기 위한 기본적인 메커니즘(Mechanism)을 제공한다. 분산(Variance)은 결과가 기댓값을 중심으로 얼마나 분산되어 있는지를 측정하며, 표준편차(Standard Deviation)는 이러한 산포도(Dispersion)를 원래의 측정 단위로 표현한다. 이러한 통계적 특성은 인공지능 시스템이 예측 안정성(Prediction Stability), 측정 신뢰성(Measurement Reliability), 환경 조건의 변동성(Environmental Variability)을 정량적으로 분석할 수 있도록 한다.

결합 확률(Joint Probability)은 여러 사건이 동시에 발생할 가능성을 설명하며, 주변 확률(Marginal Probability)은 다른 변수의 특정 값에 관계없이 개별 사건이 발생할 가능성을 나타낸다. 주변화(Marginalization)는 합산(Summation)이나 적분(Integration)을 통해 불필요한 변수를 제거하는 과정이다. 이러한 연산은 지능형 시스템이 다수의 상호작용 변수(Interacting Variable)와 부분 관측 가능 상태(Partially Observable State)를 포함하는 복잡한 확률적 표현(Probabilistic Representation)으로부터 필요한 정보를 추출할 수 있도록 한다.

조건부 확률(Conditional Probability)은 다른 사건이 발생했거나 특정 증거(Evidence)가 관측되었다는 조건에서 어떤 사건이 발생할 가능성을 설명한다. 새로운 정보는 대안적 결과의 추정 가능성을 변화시키는 경우가 많으므로, 이러한 개념은 지능적 추론(Intelligent Reasoning)에 필수적이다. 조건부 확률은 인공지능 시스템이 문맥 정보(Contextual Information)를 통합하고, 관측값을 해석하며, 예측을 개선하고, 불확실한 상황에 대한 이해를 동적으로 조정(Dynamic Adjustment)할 수 있도록 한다.

통계적 독립성(Statistical Independence)은 하나의 사건에 대한 정보가 다른 사건의 발생 확률을 변화시키지 않는 경우에 성립한다. 조건부 독립성(Conditional Independence)은 특정 조건에서의 관계를 고려함으로써 이러한 개념을 확장한다. 독립성 관계(Independence Relationship)를 식별하면 대규모 결합 확률 분포(Joint Probability Distribution)를 더 작은 구성 요소로 분해할 수 있으므로 계산 복잡도(Computational Complexity)를 감소시킬 수 있다. 이러한 원리는 확률적 그래프 모델(Probabilistic Graphical Model)과 확장 가능한 추론 아키텍처(Scalable Inference Architecture)의 중요한 기반을 형성한다.

베이즈 정리(Bayes\' Theorem)는 사전 믿음(Prior Belief), 관측된 증거(Observed Evidence), 갱신된 확률 추정값(Updated Probability Estimate) 사이의 수학적 관계를 확립한다. 이를 통해 지능형 시스템은 추가적인 정보가 확보되었을 때 기존의 이해를 수정할 수 있다. 사전 확률(Prior Probability)은 기존 지식을 표현하고, 가능도(Likelihood)는 관측값과 가설 사이의 부합 정도를 설명하며, 사후 확률(Posterior Probability)은 새로운 정보를 반영하여 갱신된 믿음을 나타낸다. 이러한 개념은 베이지안 추론(Bayesian Inference)의 핵심적인 기반을 형성한다.

전확률 법칙(Law of Total Probability)은 표본 공간 전체를 포괄하는 대안적 조건들을 고려하여 특정 사건의 발생 확률을 계산할 수 있도록 한다. 이러한 원리는 관측된 현상의 근본적인 원인(Underlying Cause)이 알려지지 않은 상황에서 추론을 지원한다. 인공지능 시스템은 여러 가설(Hypothesis)에 대한 조건부 확률을 결합함으로써 단일한 결정론적 해석(Deterministic Interpretation)을 가정하는 대신, 서로 경쟁하는 설명(Competing Explanation)을 종합적으로 고려한 예측(Prediction)을 생성할 수 있다.

대수의 법칙(Law of Large Numbers)과 중심극한정리(Central Limit Theorem)는 확률 이론과 통계적 학습(Statistical Learning) 사이의 중요한 연결 관계를 확립한다. 대수의 법칙은 적절한 조건에서 표본 평균(Sample Mean)이 기댓값으로 수렴하는 과정을 설명한다. 중심극한정리는 확률 변수의 정규화된 합(Normalized Sum)이 많은 경우 가우시안 분포에 접근하는 이유를 설명한다. 이러한 원리는 통계적 추정(Statistical Estimation), 실험적 검증(Experimental Validation), 데이터 기반 모델 개발(Data-Driven Model Development)을 지원한다.

현대 기계학습(Modern Machine Learning)은 예측 목적함수(Prediction Objective)를 정의하고, 모델 매개변수(Model Parameter)를 추정하며, 불확실한 출력(Uncertain Output)을 표현하기 위해 확률 이론을 광범위하게 활용한다. 분류 모델(Classification Model)은 일반적으로 조건부 클래스 확률(Conditional Class Probability)을 추정하며, 확률적 회귀 모델(Probabilistic Regression Model)은 연속적인 목표값(Continuous Target Value)에 대한 확률 분포를 설명한다. 최대 가능도 추정(Maximum Likelihood Estimation)은 가정된 모델에서 관측 데이터가 나타날 가능도를 최대화하는 매개변수를 식별함으로써 확률적 추론과 최적화(Optimization)를 직접적으로 연결한다.

확률 이론은 엔트로피(Entropy), 교차 엔트로피(Cross-Entropy), 쿨백--라이블러 발산(Kullback--Leibler Divergence)과 같은 개념을 통해 정보 이론(Information Theory)의 수학적 기반도 확립한다. 엔트로피는 확률 분포 내부의 불확실성을 측정하며, 교차 엔트로피와 발산(Divergence)은 서로 다른 확률 분포 사이의 관계를 정량적으로 표현한다. 이러한 수학적 지표는 신경망 학습(Neural Network Training), 표현 학습(Representation Learning), 확률 모델 평가(Probabilistic Model Evaluation), 현대 생성형 인공지능(Generative AI) 시스템의 최적화를 지원한다.

실제 인공지능 응용 분야에서 확률 이론은 인지(Perception), 센서 융합(Sensor Fusion), 자율 주행(Autonomous Navigation), 언어 모델링(Language Modeling), 불확실성하의 의사결정(Decision-Making under Uncertainty)을 지원한다. 그러나 지능형 시스템은 확률 추정값이 모델링 가정(Modeling Assumption), 데이터 품질(Data Quality), 환경 조건(Environmental Condition)에 의존한다는 사실을 인식해야 한다. 확률 이론은 불확실성을 완전히 제거하는 것이 아니라 이를 관리하기 위한 수학적으로 일관된 체계를 제공하며, 고도화된 확률적 인공지능(Probabilistic AI)을 구현하기 위한 핵심적인 기반을 확립한다.

## 17.01 Bayesian Inference

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

베이지안 추론(Bayesian Inference)은 새로운 증거(Evidence)가 확보되었을 때 인공지능 시스템(Artificial Intelligence System)이 자신의 지식(Knowledge)과 믿음(Belief)을 갱신할 수 있도록 하는 수학적 체계(Mathematical Framework)이다. 고정된 가정(Fixed Assumption)이나 점 추정(Point Estimation)에만 의존하는 접근법과 달리, 베이지안 추론은 불확실한 지식을 확률 분포(Probability Distribution)를 통해 표현한다. 이러한 체계는 지능형 시스템(Intelligent System)이 기존 정보와 새로운 관측값(Observation)을 결합하고 복잡한 환경에 대한 이해를 지속적으로 개선할 수 있도록 한다.

베이지안 추론의 기본 원리는 사전 확률(Prior Probability), 가능도(Likelihood), 사후 확률(Posterior Probability), 주변 가능도(Marginal Likelihood) 사이의 수학적 관계를 확립하는 베이즈 정리(Bayes\' Theorem)에서 비롯된다. 사후 확률은 사전 확률과 가능도의 곱에 비례하며, 주변 가능도는 정규화 계수(Normalization Factor)의 역할을 수행한다. 이러한 관계는 관측된 증거를 갱신된 확률적 지식(Probabilistic Knowledge)으로 변환하기 위한 체계적인 메커니즘(Mechanism)을 제공한다.

사전 확률(Prior Probability)은 새로운 관측값이 추론 과정(Inference Process)에 통합되기 이전에 확보된 지식이나 가정을 나타낸다. 사전 분포(Prior Distribution)는 과거 데이터(Historical Data), 과학적 지식(Scientific Knowledge), 전문가 판단(Expert Judgment), 수학적 가정(Mathematical Assumption) 등으로부터 도출될 수 있다. 정보적 사전 분포(Informative Prior)는 상당한 수준의 기존 지식을 반영하는 반면, 약정보적 사전 분포(Weakly Informative Prior)는 상대적으로 제한적인 제약조건(Constraint)을 부과한다. 관측 데이터가 제한적인 경우 사전 분포가 추론 결과에 상당한 영향을 미칠 수 있으므로 적절한 사전 분포를 선택하는 것이 중요하다.

가능도 함수(Likelihood Function)는 서로 다른 가설(Hypothesis)이나 모델 매개변수(Model Parameter)의 값에 따라 관측 데이터(Observed Data)가 나타날 가능성을 설명한다. 매개변수에 대한 확률 분포와 달리, 가능도는 고정된 관측값과 대안적인 매개변수 구성(Parameter Configuration) 사이의 부합 정도를 평가한다. 베이지안 추론은 가능도 정보와 사전 지식(Prior Knowledge)을 결합함으로써 경험적 증거(Empirical Evidence)와 기존 가정 사이의 수학적 연결 관계를 확립하고, 체계적인 매개변수 추정(Parameter Estimation)과 가설 평가(Hypothesis Evaluation)를 가능하게 한다.

사후 확률(Posterior Probability)은 관측된 증거가 통합된 이후 불확실한 수량(Uncertain Quantity)에 대해 갱신된 확률 분포를 나타낸다. 베이지안 추론은 단일한 매개변수 추정값만을 생성하는 대신, 가능한 매개변수 값의 범위와 이에 대응하는 확률을 표현한다. 이러한 분포는 추정 불확실성(Estimation Uncertainty), 대안적 설명(Alternative Explanation), 확보된 증거의 강도(Strength of Evidence)에 관한 정보를 제공함으로써 학습된 지식(Learned Knowledge)을 더욱 종합적으로 해석할 수 있도록 지원한다.

모델 증거(Model Evidence)라고도 불리는 주변 가능도(Marginal Likelihood)는 특정 모델에서 불확실한 매개변수에 대해 적분(Integration)하거나 합산(Summation)한 이후 관측 데이터가 나타날 확률 또는 확률 밀도를 의미한다. 주변 가능도는 베이즈 정리에서 정규화 계수의 역할을 수행하는 동시에 대안적 모델(Alternative Model)을 비교하기 위한 메커니즘으로 활용된다. 베이지안 모델 비교(Bayesian Model Comparison)는 주변 가능도를 이용하여 매개변수 불확실성(Parameter Uncertainty)과 사전 가정(Prior Assumption)을 고려하면서 경쟁 모델(Competing Model)이 관측값을 얼마나 효과적으로 설명하는지 평가한다.

순차적 베이지안 갱신(Sequential Bayesian Updating)은 새로운 정보가 확보될 때마다 지능형 시스템이 관측값을 점진적으로 통합할 수 있도록 한다. 하나의 추론 단계(Inference Stage)에서 획득한 사후 분포(Posterior Distribution)는 다음 단계의 사전 분포로 활용된다. 관측값 사이의 관련 의존 관계(Dependency Relationship)가 올바르게 모델링되면, 이러한 과정은 이전의 모든 관측값을 명시적으로 다시 처리하지 않고도 지식을 지속적으로 개선할 수 있도록 하며, 적응형 지능(Adaptive Intelligence)과 실시간 지능(Real-Time Intelligence)을 지원한다.

켤레 사전 분포(Conjugate Prior)는 사후 분포가 대응하는 사전 분포와 동일한 수학적 분포 계열(Mathematical Distribution Family)에 속하도록 함으로써 계산상의 이점(Computational Advantage)을 제공한다. 예를 들어 베타 사전 분포(Beta Prior)와 베르누이 가능도(Bernoulli Likelihood)를 결합하면 베타 사후 분포(Beta Posterior)가 생성되며, 감마 사전 분포(Gamma Prior)는 푸아송 가능도(Poisson Likelihood)와 결합될 수 있다. 이러한 관계는 해석적 베이지안 갱신(Analytical Bayesian Updating)을 가능하게 하고 계산 요구사항(Computational Requirement)을 감소시키며, 적절하게 구조화된 확률 모델(Probabilistic Model)에서 효율적인 추론을 지원한다.

복잡한 베이지안 모델(Bayesian Model)은 해석적으로 계산하기 어려운 고차원 매개변수 공간(High-Dimensional Parameter Space)과 사후 분포를 포함하는 경우가 많다. 마르코프 연쇄 몬테카를로(Markov Chain Monte Carlo, MCMC) 방법은 목표 사후 분포(Target Posterior Distribution)로 수렴하도록 설계된 마르코프 연쇄(Markov Chain)에서 표본(Sample)을 생성함으로써 이러한 문제를 해결한다. 메트로폴리스--헤이스팅스(Metropolis--Hastings), 깁스 표본추출(Gibbs Sampling), 해밀토니안 몬테카를로(Hamiltonian Monte Carlo)와 같은 알고리즘은 복잡한 통계 모델(Statistical Model)과 과학적 응용 분야에서 근사 추론(Approximate Inference)을 지원한다.

변분 추론(Variational Inference)은 사후 분포 근사(Posterior Approximation)를 최적화 문제(Optimization Problem)로 변환함으로써 대안적인 계산 접근법(Computational Approach)을 제공한다. 변분 방법(Variational Method)은 목표 분포로부터 직접 표본을 생성하는 대신, 사후 분포를 근사할 수 있는 계산 가능한 확률 분포(Tractable Probability Distribution)를 식별한다. 이러한 접근법은 일반적으로 증거 하한(Evidence Lower Bound, ELBO)을 최적화하여 데이터 부합성(Data Compatibility)과 분포 제약조건(Distributional Constraint) 사이의 균형을 유지하면서 현대 기계학습 아키텍처(Machine Learning Architecture)에서 확장 가능한 추론(Scalable Inference)을 지원한다.

베이지안 매개변수 추정(Bayesian Parameter Estimation)은 사전 지식을 명시적으로 통합하고 매개변수 불확실성을 표현한다는 점에서 최대 가능도 추정(Maximum Likelihood Estimation, MLE)과 차이가 있다. 최대 사후 확률 추정(Maximum a Posteriori Estimation, MAP)은 사후 확률 밀도(Posterior Probability Density) 또는 확률 질량(Probability Mass)을 최대화하는 매개변수 구성을 식별하여 단일한 대표 추정값(Representative Estimate)을 생성한다. 반면 완전 베이지안 추론(Full Bayesian Inference)은 사후 분포 전체를 유지함으로써 여러 가지 가능한 매개변수 구성에 대한 불확실성을 예측과 의사결정에 반영할 수 있도록 한다.

베이지안 예측 분포(Bayesian Predictive Distribution)는 모델 매개변수의 사후 분포에 대해 예측값을 적분함으로써 미래 관측값(Future Observation)의 확률 분포를 설명한다. 이러한 과정은 모델 매개변수에 대한 불확실성과 미래 결과의 변동성(Variability)을 모두 고려한다. 베이지안 예측(Bayesian Prediction)은 단일한 매개변수 추정값이 정확하다고 가정하는 대신 다양한 가능성을 종합적으로 결합함으로써 미래 예측(Forecasting), 불확실성 정량화(Uncertainty Quantification), 위험 민감형 의사결정(Risk-Sensitive Decision-Making)을 위한 체계적인 수학적 기반을 제공한다.

계층적 베이지안 모델(Hierarchical Bayesian Model)은 불확실한 매개변수를 여러 수준의 확률적 관계(Probabilistic Relationship)로 구성한다. 상위 수준 분포(Higher-Level Distribution)는 공유된 통계적 특성(Shared Statistical Property)을 설명하는 반면, 하위 수준 분포(Lower-Level Distribution)는 개별 관측값, 집단(Group), 시스템 구성 요소(System Component)를 표현한다. 부분 통합(Partial Pooling)을 통해 이러한 모델은 개별적인 특성을 유지하면서 관련 집단 사이의 지식 공유(Knowledge Sharing)를 가능하게 하며, 확보된 관측값이 제한적이거나 불균등하게 분포된 상황에서 통계적 추정(Statistical Estimation)의 성능을 개선한다.

베이지안 추론은 자율 로봇공학(Autonomous Robotics), 의료 진단(Medical Diagnosis), 예측 유지보수(Predictive Maintenance), 컴퓨터 비전(Computer Vision), 지능형 의사결정 지원 시스템(Intelligent Decision-Support System)에서 중요한 역할을 수행한다. 예를 들어 이동 로봇(Mobile Robot)은 운동 예측(Motion Prediction)과 불확실한 센서 측정값(Sensor Measurement)을 결합함으로써 자신의 추정 위치(Estimated Position)를 갱신할 수 있다. 그 결과로 생성된 확률 분포는 가능한 대안적 환경 상태(Alternative Environmental State)를 표현하며, 로봇이 확보된 관측값의 신뢰성(Reliability)에 따라 자신의 행동(Behavior)을 적응적으로 조정할 수 있도록 한다.

수학적 장점에도 불구하고 베이지안 추론은 사전 분포 선택(Prior Selection), 가능도 가정(Likelihood Assumption), 모델 설정 오류(Model Misspecification), 계산적 한계(Computational Limitation)에 민감하다. 근사 추론은 추가적인 오차를 발생시킬 수 있으며, 부정확한 확률 모델은 잘못된 사후 확신도(Posterior Confidence)를 생성할 수 있다. 따라서 사전 분포 민감도 분석(Prior Sensitivity Analysis), 사후 예측 검증(Posterior Predictive Check), 수렴 진단(Convergence Diagnostics), 경험적 검증(Empirical Validation)이 필수적이다. 베이지안 추론은 적응형 지능(Adaptive Intelligence), 베이지안 네트워크(Bayesian Network), 불확실성하의 추론(Reasoning under Uncertainty)을 구현하기 위한 핵심적인 기반을 제공한다.

## 17.02 Bayesian Networks

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

베이지안 네트워크(Bayesian Network)는 구조화된 수학적 의존 관계(Mathematical Dependency)를 통해 변수 사이의 불확실한 관계를 표현하는 확률적 그래프 모델(Probabilistic Graphical Model)이다. 확률 이론(Probability Theory)과 그래프 이론(Graph Theory)을 결합함으로써 베이지안 네트워크는 지식 표현(Knowledge Representation), 증거 해석(Evidence Interpretation), 불확실성하의 추론(Inference under Uncertainty)을 수행하기 위한 체계적인 기반을 제공한다. 이를 통해 인공지능 시스템(Artificial Intelligence System)은 여러 상호작용 요인(Interacting Factor)과 불완전한 관측값(Incomplete Observation)이 포함된 복잡한 상황을 추론할 수 있다.

베이지안 네트워크의 기본 구조는 일반적으로 DAG로 약칭되는 방향성 비순환 그래프(Directed Acyclic Graph)이다. 각각의 노드(Node)는 확률 변수(Random Variable)를 나타내며, 방향성 간선(Directed Edge)은 변수 사이의 직접적인 확률적 의존 관계(Probabilistic Dependency)를 표현한다. 비순환 특성(Acyclic Property)은 방향성 경로(Directed Path)가 자신의 시작 노드로 되돌아가는 것을 방지한다. 이러한 구조적 구성(Structural Organization)은 복잡한 확률 분포(Probability Distribution)를 더욱 작고 관리하기 쉬운 조건부 확률 관계(Conditional Probability Relationship)를 통해 표현할 수 있도록 한다.

베이지안 네트워크 내부의 각 변수는 부모 변수(Parent Variable)의 값이 주어졌을 때 해당 변수의 특성을 설명하는 조건부 확률 분포(Conditional Probability Distribution)와 연결된다. 부모 노드(Parent Node)가 없는 노드는 주변 확률 분포(Marginal Probability Distribution)와 연결된다. 이산 변수(Discrete Variable)의 경우 이러한 관계는 일반적으로 조건부 확률표(Conditional Probability Table, CPT)를 사용하여 표현되며, 연속 변수(Continuous Variable)의 경우에는 매개변수화된 확률 분포(Parameterized Probability Distribution)나 더욱 정교한 수학적 표현(Mathematical Representation)이 필요할 수 있다.

베이지안 네트워크의 주요 장점은 결합 확률 분포(Joint Probability Distribution)를 지역적 조건부 확률 분포(Local Conditional Probability Distribution)의 곱으로 인수분해(Factorization)할 수 있다는 것이다. 가능한 모든 변수 상태(Variable State)의 조합을 명시적으로 표현하는 대신, 네트워크는 조건부 독립성 관계(Conditional Independence Relationship)를 활용하여 저장 공간(Storage Space)과 계산 요구사항(Computational Requirement)을 감소시킨다. 이러한 인수분해는 다수의 상호 연결된 변수(Interconnected Variable)와 불확실한 관측값(Uncertain Observation)을 포함하는 복잡한 시스템(Complex System)을 모델링할 때 특히 중요한 가치를 제공한다.

조건부 독립성(Conditional Independence)은 베이지안 네트워크의 기반을 구성하는 핵심적인 수학적 원리(Mathematical Principle)이다. 그래프 구조(Graphical Structure)는 특정 조건이 성립했을 때 어떤 변수들이 서로 독립적인 관계를 형성하는지를 규정한다. 방향성 분리(d-Separation)라고 알려진 수학적 기준(Mathematical Criterion)은 조건부 독립성 관계가 네트워크 구조(Network Structure)로부터 도출될 수 있는지를 판단한다. 이러한 관계는 추론 알고리즘(Inference Algorithm)이 관련성이 없는 의존 관계를 제거하고 네트워크의 관련 영역에 계산 자원(Computational Resource)을 집중할 수 있도록 한다.

베이지안 네트워크에서 확률적 추론(Probabilistic Inference)은 관측된 증거(Observed Evidence)가 주어졌을 때 알려지지 않은 변수(Unknown Variable)의 확률 분포를 계산하는 과정이다. 새로운 관측값이 확보되면 네트워크는 확립된 의존 관계(Dependency Relationship)에 따라 관련 확률 추정값(Probability Estimate)을 갱신한다. 이러한 과정은 가능한 원인에서 결과를 추론하는 예측적 추론(Predictive Reasoning), 관측된 결과에서 가능한 원인을 추론하는 진단적 추론(Diagnostic Reasoning), 대안적 설명 사이의 관계를 분석하는 원인 간 추론(Intercausal Reasoning)을 지원한다.

정확 추론 알고리즘(Exact Inference Algorithm)은 모델과 수치 계산(Numerical Computation)이 정확하다는 가정하에서 근사 오차(Approximation Error)를 발생시키지 않고 사후 확률 분포(Posterior Probability Distribution)를 계산한다. 대표적인 접근법에는 변수 제거(Variable Elimination), 트리 구조 네트워크(Tree-Structured Network)에서의 믿음 전파(Belief Propagation), 접합 트리 알고리즘(Junction Tree Algorithm)이 포함된다. 그러나 네트워크 연결성(Network Connectivity)과 트리폭(Treewidth)이 증가함에 따라 계산 복잡도(Computational Complexity)가 크게 증가할 수 있으므로 일부 대규모 확률 시스템(Large-Scale Probabilistic System)에서는 정확 추론의 적용이 어려워진다.

근사 추론 기법(Approximate Inference Technique)은 확률 분포를 정확하게 계산하는 대신 추정함으로써 계산적 한계(Computational Limitation)를 해결한다. 대표적인 접근법에는 몬테카를로 표본추출(Monte Carlo Sampling), 가능도 가중치 부여(Likelihood Weighting), 깁스 표본추출(Gibbs Sampling), 변분 추론(Variational Inference)이 포함된다. 이러한 방법들은 계산 효율성(Computational Efficiency), 추정 정확도(Estimation Accuracy), 수렴 특성(Convergence Behavior) 사이에서 서로 다른 절충 관계(Trade-off)를 제공하며, 정확한 확률 계산에 지나치게 많은 비용이 요구되는 환경에서도 베이지안 네트워크가 동작할 수 있도록 한다.

베이지안 네트워크를 구축하는 과정에는 구조 학습(Structure Learning)과 매개변수 학습(Parameter Learning)이 모두 포함된다. 구조 학습은 변수 사이의 의존 관계를 식별하는 과정이며, 매개변수 학습은 이러한 관계에 대응하는 확률 분포를 추정하는 과정이다. 네트워크 구조는 전문가 지식(Expert Knowledge), 경험적 관측(Empirical Observation), 자동화된 학습 알고리즘(Automated Learning Algorithm) 등으로부터 도출될 수 있다. 도메인 전문 지식(Domain Expertise)과 데이터 기반 추정(Data-Driven Estimation)을 결합하면 해석 가능성(Interpretability)과 통계적 신뢰성(Statistical Reliability)을 향상시킬 수 있다.

베이지안 네트워크의 구조 학습에는 제약 기반 접근법(Constraint-Based Approach), 점수 기반 접근법(Score-Based Approach), 하이브리드 접근법(Hybrid Approach)이 활용될 수 있다. 제약 기반 방법은 통계적 검정(Statistical Test)을 통해 조건부 독립성 관계를 식별하는 반면, 점수 기반 방법은 통계적 점수 함수(Statistical Scoring Function)를 사용하여 대안적인 그래프 구조를 평가한다. 하이브리드 접근법은 이러한 전략을 결합하여 탐색 효율성(Search Efficiency)을 향상시킨다. 그러나 관측 데이터(Observational Data)만으로는 근본적인 인과 구조(Underlying Causal Structure)를 유일하게 식별하지 못할 수 있다.

인과적 베이지안 네트워크(Causal Bayesian Network)는 적절한 가정하에서 방향성 관계(Directed Relationship)에 인과적 해석(Causal Interpretation)을 부여함으로써 기존의 확률적 표현(Probabilistic Representation)을 확장한다. 이러한 네트워크는 개입(Intervention)과 시스템 변수를 의도적으로 변경했을 때 발생할 수 있는 잠재적 결과(Potential Consequence)에 대한 추론을 지원한다. 그러나 일반적인 베이지안 네트워크의 방향성 간선이 자동으로 인과성(Causality)을 확립하는 것은 아니다. 타당한 인과 추론(Causal Inference)을 수행하려면 추가적인 가정(Additional Assumption), 도메인 지식(Domain Knowledge), 적절한 실험적 또는 관측적 증거(Experimental or Observational Evidence)가 필요하다.

동적 베이지안 네트워크(Dynamic Bayesian Network, DBN)는 시간에 따라 상태가 변화하는 시스템으로 확률적 그래프 모델링(Probabilistic Graphical Modeling)을 확장한다. 변수들은 연속적인 시간적 표현(Temporal Representation)으로 구성되며, 의존 관계는 동일한 시간 단계(Time Step) 내부와 서로 다른 시간 단계 사이의 변수들을 연결한다. 이러한 네트워크는 순차적 예측(Sequential Prediction), 상태 추정(State Estimation), 시간적 추론(Temporal Reasoning)을 지원한다. 은닉 마르코프 모델(Hidden Markov Model, HMM)은 상대적으로 단순한 시간적 의존 구조(Temporal Dependency Structure)를 가지는 동적 베이지안 네트워크의 특수한 형태이다.

베이지안 네트워크는 지능형 로봇공학(Intelligent Robotics), 산업 진단(Industrial Diagnostics), 의료 의사결정 지원 시스템(Medical Decision-Support System), 예측 유지보수(Predictive Maintenance)에서 특히 중요한 가치를 제공한다. 예를 들어 산업 모니터링 시스템(Industrial Monitoring System)은 온도 측정값(Temperature Measurement), 진동 신호(Vibration Signal), 운전 조건(Operating Condition), 장비 이력(Equipment History)을 결합하여 잠재적 고장 상태(Potential Failure State)를 추정할 수 있다. 네트워크는 직접 관측할 수 없는 근본적인 상태(Underlying Condition)에 대한 불확실성을 유지하면서 이질적인 증거(Heterogeneous Evidence)를 통합한다.

다양한 장점에도 불구하고 베이지안 네트워크는 구조적 복잡성(Structural Complexity), 불충분한 학습 데이터(Insufficient Training Data), 부정확한 독립성 가정(Independence Assumption), 계산 확장성(Computational Scalability)과 관련된 한계에 직면한다. 잘못된 네트워크 구조나 부정확하게 추정된 확률 분포는 오해를 유발하는 결론(Misleading Conclusion)을 생성할 수 있다. 따라서 실제 운영 환경(Operational Environment)에서 신뢰할 수 있는 확률적 추론을 확립하기 위해서는 민감도 분석(Sensitivity Analysis), 확률 보정(Probability Calibration), 구조적 검증(Structural Validation), 지속적인 성능 모니터링(Continuous Performance Monitoring)이 필수적이다.

현대 인공지능(Modern Artificial Intelligence)은 베이지안 네트워크를 기계학습(Machine Learning), 신경망(Neural Network), 지식 그래프(Knowledge Graph), 확률적 프로그래밍(Probabilistic Programming)과 점차 결합하고 있다. 이러한 하이브리드 접근법(Hybrid Approach)은 통계적 패턴 인식(Statistical Pattern Recognition)을 명시적 의존 관계 모델링(Explicit Dependency Modeling) 및 불확실성 인식 추론(Uncertainty-Aware Inference)과 통합한다. 따라서 베이지안 네트워크는 해석 가능한 지능(Interpretable Intelligence), 적응형 의사결정(Adaptive Decision-Making), 시간적 추론(Temporal Reasoning), 고도화된 확률적 인공지능 아키텍처(Probabilistic AI Architecture)의 개발을 위한 중요한 기반을 제공한다.

## 17.03 Hidden Markov Models

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

은닉 마르코프 모델(Hidden Markov Model, HMM)은 시스템의 근본적인 상태(Underlying State)를 직접 관측할 수 없는 순차적 과정(Sequential Process)을 표현하기 위해 설계된 확률 모델(Probabilistic Model)이다. 이러한 은닉 상태(Hidden State)는 관측 가능한 사건(Observable Event), 측정값(Measurement), 신호(Signal)로부터 추론되어야 한다. 확률 이론(Probability Theory)과 시간적 의존 관계 모델링(Temporal Dependency Modeling)을 결합함으로써 은닉 마르코프 모델은 인공지능 시스템(Artificial Intelligence System)이 순차적 정보(Sequential Information)를 해석하고, 불확실한 상태(Uncertain State)를 추정하며, 미래 시스템 동작(Future System Behavior)을 예측할 수 있도록 한다.

은닉 마르코프 모델의 수학적 기반(Mathematical Foundation)은 다음 상태의 확률 분포(Probability Distribution)가 이전 상태의 전체 시퀀스(Sequence)가 아닌 현재 상태(Current State)에만 의존한다고 가정하는 마르코프 성질(Markov Property)에서 비롯된다. 이러한 가정은 시간적 의존 관계(Temporal Dependency)의 표현을 단순화하고 계산 복잡도(Computational Complexity)를 감소시킨다. 실제 환경의 과정에서는 더욱 장기적인 의존 관계(Long-Term Dependency)가 나타날 수 있지만, 마르코프 성질은 다양한 순차적 시스템(Sequential System)을 모델링하기 위한 실용적인 근사법(Practical Approximation)을 제공한다.

은닉 마르코프 모델은 은닉 상태(Hidden State), 관측 가능 변수(Observable Variable), 초기 상태 확률(Initial State Probability), 상태 전이 확률(State Transition Probability), 방출 확률 분포(Emission Probability Distribution)로 구성된다. 은닉 상태는 직접 측정할 수 없는 근본적인 조건(Underlying Condition)을 표현하는 반면, 관측 가능 변수는 이러한 조건에 대한 간접적인 증거(Indirect Evidence)를 제공한다. 은닉 상태와 관측값 사이의 확률적 관계(Probabilistic Relationship)는 불확실한 시간적 과정(Temporal Process)을 해석하기 위한 구조화된 체계(Structured Framework)를 확립한다.

상태 전이 확률(State Transition Probability)은 연속적인 시간 단계(Time Step)에서 하나의 은닉 상태로부터 다른 은닉 상태로 이동할 가능성을 설명한다. 이러한 확률은 일반적으로 전이 행렬(Transition Matrix)로 구성되며, 각 행(Row)은 현재 상태가 주어졌을 때 가능한 다음 상태들의 확률 분포를 나타낸다. 전이 행렬은 모델링된 시스템의 시간적 동역학(Temporal Dynamics)을 특징짓고, 관측 시퀀스(Observation Sequence) 전체에서 근본적인 상태가 어떻게 변화하는지를 결정한다.

방출 확률 분포(Emission Probability Distribution)는 은닉 상태와 관측 가능한 정보(Observable Information) 사이의 관계를 설명한다. 각각의 은닉 상태는 연관된 확률 분포에 따라 관측값을 생성하며, 서로 다른 근본적인 상태에서도 중첩되거나 모호한 측정값(Overlapping or Ambiguous Measurement)이 생성될 수 있다. 방출 모델(Emission Model)은 이산 관측값(Discrete Observation)에 대해 범주형 분포(Categorical Distribution)를 사용할 수 있으며, 수치적 측정값(Numerical Measurement)에 대해서는 가우시안 분포(Gaussian Distribution) 또는 기타 연속 확률 모델(Continuous Probability Model)을 활용할 수 있다.

초기 상태 확률(Initial State Probability)은 관측 시퀀스가 시작되는 시점의 은닉 상태와 관련된 불확실성(Uncertainty)을 표현한다. 이러한 확률은 이후 수행되는 확률 계산(Probabilistic Calculation)의 초기 조건(Initial Condition)을 설정한다. 초기 상태 분포(Initial State Distribution)는 상태 전이 확률 및 방출 확률 분포와 함께 전통적인 은닉 마르코프 모델의 전체 생성 과정(Generative Process)을 정의하며, 이를 통해 시퀀스 생성(Sequence Generation)과 확률적 추론(Probabilistic Inference)을 모두 수행할 수 있도록 한다.

평가 문제(Evaluation Problem)는 특정 은닉 마르코프 모델이 주어졌을 때 관측 시퀀스가 발생할 확률을 계산하는 과정이다. 순방향 알고리즘(Forward Algorithm)은 동적 계획법(Dynamic Programming)을 활용하여 가능한 은닉 상태에 대한 확률을 재귀적으로 누적함으로써 이러한 문제를 해결한다. 가능한 모든 상태 시퀀스(State Sequence)를 열거하는 대신, 알고리즘은 중간 확률 계산(Intermediate Probability Calculation)을 효율적으로 결합하여 순차적 평가(Sequential Evaluation)에 필요한 계산 요구사항(Computational Requirement)을 크게 감소시킨다.

복호화 문제(Decoding Problem)는 주어진 관측 시퀀스를 생성했을 가능성이 가장 높은 은닉 상태 시퀀스(Hidden State Sequence)를 식별하는 과정이다. 비터비 알고리즘(Viterbi Algorithm)은 은닉 상태 공간(Hidden State Space)에서 가장 높은 확률을 가지는 경로(Highest-Probability Path)를 재귀적으로 결정함으로써 이러한 문제를 해결한다. 이러한 접근법은 추정된 상태의 시간적 일관성(Temporal Consistency)을 유지하며, 지능형 시스템(Intelligent System)이 불완전하거나 잡음이 포함된 순차적 측정값(Noisy Sequential Measurement)으로부터 근본적인 과정을 재구성(Reconstruction)해야 하는 상황에서 특히 유용하다.

학습 문제(Learning Problem)는 대응하는 은닉 상태를 알 수 없는 상황에서 관측 시퀀스로부터 모델 매개변수(Model Parameter)를 추정하는 과정이다. 기댓값 최대화 알고리즘(Expectation-Maximization Algorithm, EM)의 특수한 응용 형태인 바움--웰치 알고리즘(Baum--Welch Algorithm)은 은닉 상태의 사후 책임도(Posterior Responsibility)를 반복적으로 추정하고 모델 매개변수를 갱신한다. 이러한 과정은 학습 가능도(Training Likelihood)를 향상시키거나 유지하지만, 지역 최적해(Local Optimum)로 수렴할 수 있으며 매개변수 초기화(Parameter Initialization)에 민감하다는 특성을 가진다.

순방향--역방향 알고리즘(Forward-Backward Algorithm)은 이전 관측값과 이후 관측값으로부터 획득한 정보를 결합하여 은닉 상태의 사후 확률(Posterior Probability)을 계산한다. 순방향 계산(Forward Calculation)은 특정 시간 단계까지 확보된 증거(Evidence)를 통합하는 반면, 역방향 계산(Backward Calculation)은 이후의 관측값에서 확보된 증거를 통합한다. 이러한 양방향 추론 메커니즘(Bidirectional Inference Mechanism)은 확률적 평활화(Probabilistic Smoothing)를 지원하며, 전체 관측 시퀀스가 확보된 상황에서 더욱 정확한 소급적 상태 추정(Retrospective State Estimation)을 가능하게 한다.

필터링(Filtering), 평활화(Smoothing), 예측(Prediction)은 은닉 마르코프 모델과 관련된 세 가지 중요한 시간적 추론 연산(Temporal Inference Operation)이다. 필터링은 현재 시점까지 확보된 관측값을 이용하여 현재 은닉 상태를 추정한다. 평활화는 이후에 추가로 확보된 증거를 활용하여 과거 상태(Previous State)를 추정하며, 예측은 기존 정보를 바탕으로 미래 상태(Future State)를 추정한다. 이러한 연산은 실시간 모니터링(Real-Time Monitoring), 과거 데이터 분석(Historical Analysis), 선제적 의사결정(Anticipatory Decision-Making)을 지원한다.

은닉 마르코프 모델은 역사적으로 자동 음성 인식(Automatic Speech Recognition), 자연어 처리(Natural Language Processing), 필기 인식(Handwriting Recognition), 생물학적 서열 분석(Biological Sequence Analysis)에서 중요한 역할을 수행해 왔다. 음성 인식에서 은닉 상태는 음성학적 단위(Phonetic Unit)를 표현할 수 있으며, 음향 측정값(Acoustic Measurement)은 관측 가능한 증거를 제공한다. 모델은 언어적 구조(Linguistic Structure)와 순차적 신호(Sequential Signal) 사이의 확률적 관계를 포착함으로써 발음의 변동성(Pronunciation Variability)과 환경 잡음(Environmental Noise)이 존재하는 상황에서도 인식(Recognition)을 지원한다.

로봇공학(Robotics)과 산업 인공지능(Industrial Artificial Intelligence)에서 은닉 마르코프 모델은 운전 상태 인식(Operational State Recognition), 고장 진단(Fault Diagnosis), 활동 인식(Activity Recognition), 예측 유지보수(Predictive Maintenance)를 지원한다. 산업 모니터링 시스템(Industrial Monitoring System)은 순차적 센서 측정값(Sequential Sensor Measurement)을 분석하여 장비가 정상적으로 작동하고 있는지, 성능 저하(Degradation)가 발생하고 있는지, 또는 고장(Failure)에 근접하고 있는지를 추론할 수 있다. 시간적 의존 관계 모델링은 지속적인 운전 상태 변화(Persistent Operational Change)와 일시적인 측정 교란(Temporary Measurement Disturbance)을 구별하는 데 도움을 준다.

전통적인 은닉 마르코프 모델은 1차 마르코프 가정(First-Order Markov Assumption), 은닉 상태가 주어졌을 때 관측값의 조건부 독립성(Conditional Independence), 제한적인 상태 지속 시간 분포(State-Duration Distribution)에서 비롯되는 한계에 직면한다. 은닉 준마르코프 모델(Hidden Semi-Markov Model), 계층적 은닉 마르코프 모델(Hierarchical Hidden Markov Model), 입출력 은닉 마르코프 모델(Input-Output Hidden Markov Model)과 같은 확장 모델(Extended Model)은 이러한 한계 중 일부를 해결한다. 이러한 확장 모델은 모델링 유연성(Modeling Flexibility)을 향상시키는 동시에 추가적인 계산 요구사항과 매개변수 추정 요구사항(Parameter Estimation Requirement)을 발생시킨다.

현대 인공지능(Modern Artificial Intelligence)은 은닉 마르코프 모델을 신경망(Neural Network) 및 기타 표현 학습 아키텍처(Representation Learning Architecture)와 점차 통합하고 있다. 신경망 구성 요소(Neural Component)는 복잡한 관측 표현(Observation Representation)을 학습하거나 방출 매개변수(Emission Parameter)와 전이 매개변수(Transition Parameter)를 추정할 수 있으며, 확률적 구조(Probabilistic Structure)는 명시적인 시간적 관계(Explicit Temporal Relationship)를 유지한다. 이러한 하이브리드 아키텍처(Hybrid Architecture)는 심층학습(Deep Learning)의 표현 능력(Expressive Capability)을 구조화된 순차적 추론(Structured Sequential Inference), 해석 가능성(Interpretability), 불확실성 인식 추론(Uncertainty-Aware Reasoning)과 결합한다.

은닉 마르코프 모델의 신뢰성(Reliability)은 적절한 상태 정의(State Definition), 대표성 있는 학습 데이터(Representative Training Data), 현실적인 확률적 가정(Realistic Probability Assumption), 효과적인 매개변수 추정(Parameter Estimation)에 의존한다. 따라서 모델 검증(Model Validation)은 예측 가능도(Predictive Likelihood), 상태 추정 정확도(State Estimation Accuracy), 시간적 일관성(Temporal Consistency), 변화하는 조건에 대한 민감도(Sensitivity)를 평가해야 한다. 은닉 마르코프 모델은 확률적 추론(Probabilistic Reasoning), 시간적 지능(Temporal Intelligence), 동적 베이지안 네트워크(Dynamic Bayesian Network), 현대 순차적 학습 시스템(Modern Sequential Learning System)을 연결하는 중요한 개념적 가교(Conceptual Bridge)를 확립한다.

## 17.04 Uncertainty Modeling

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

불확실성 모델링(Uncertainty Modeling)은 지능형 시스템(Intelligent System)이 불완전한 지식(Incomplete Knowledge)과 예측할 수 없는 결과(Unpredictable Outcome)를 표현하고, 정량화하며, 관리할 수 있도록 하는 확률적 인공지능(Probabilistic Artificial Intelligence)의 핵심 구성 요소이다. 실제 환경(Real-World Environment)은 완벽하게 정확한 관측값이나 완전히 예측 가능한 조건을 제공하는 경우가 드물다. 따라서 불확실성 모델링은 인공지능 시스템(Artificial Intelligence System)이 대안적 가능성(Alternative Possibility)을 평가하고 충분한 정보에 기반한 의사결정(Informed Decision-Making)을 수행할 수 있도록 하는 수학적 체계(Mathematical Framework)를 확립한다.

인공지능에서 불확실성(Uncertainty)은 측정 잡음(Measurement Noise), 불완전한 관측(Incomplete Observation), 환경 변동성(Environmental Variability), 불충분한 학습 데이터(Insufficient Training Data), 부정확한 모델 가정(Inaccurate Model Assumption) 등 다양한 원인으로부터 발생한다. 이러한 원인들은 예측 신뢰성(Prediction Reliability)과 의사결정 과정(Decision-Making Process)의 효과성에 영향을 미친다. 서로 다른 유형의 불확실성은 서로 다른 수학적 표현(Mathematical Representation)과 계산 전략(Computational Strategy)을 필요로 하므로 불확실성의 발생 원인(Source of Uncertainty)을 식별하는 것이 필수적이다.

우연적 불확실성(Aleatoric Uncertainty)은 관측된 현상(Observed Phenomenon)에 내재하는 무작위성(Randomness)이나 변동성(Variability)을 나타낸다. 이는 추가적인 학습 데이터만으로는 완전히 제거할 수 없는 확률적 과정(Stochastic Process), 측정 잡음(Measurement Noise), 환경적 변동(Environmental Fluctuation)에서 비롯된다. 예를 들어 동일한 운전 조건(Operating Condition)에서 수집된 센서 측정값(Sensor Measurement)도 서로 다른 값을 나타낼 수 있다. 확률 모델(Probabilistic Model)은 적절한 확률 분포(Probability Distribution)를 통해 이러한 변동성을 표현한다.

인식론적 불확실성(Epistemic Uncertainty)은 시스템, 시스템 매개변수(System Parameter), 근본적인 동작 특성(Underlying Behavior)에 대한 불완전한 지식으로부터 발생하는 불확실성을 나타낸다. 우연적 불확실성과 달리 인식론적 불확실성은 추가적인 관측값(Additional Observation), 개선된 모델(Improved Model), 더욱 대표성 있는 학습 데이터(Representative Training Data)를 통해 잠재적으로 감소시킬 수 있다. 인공지능 시스템은 익숙하지 않은 환경(Unfamiliar Environment)에서 동작하거나 이전에 경험하지 못한 조건(Unseen Condition)에 직면할 때 상당한 수준의 인식론적 불확실성을 경험하는 경우가 많다.

확률 분포(Probability Distribution)는 대안적 결과(Alternative Outcome)에 확률을 할당함으로써 불확실성에 대한 기본적인 수학적 표현을 제공한다. 확률 모델은 단일한 결정론적 예측(Deterministic Prediction)을 생성하는 대신, 가능한 결과의 범위와 이에 대응하는 발생 가능성(Likelihood)을 표현한다. 가우시안 분포(Gaussian Distribution), 범주형 분포(Categorical Distribution), 혼합 분포(Mixture Distribution) 및 기타 통계적 표현(Statistical Representation)은 지능형 시스템이 서로 다른 형태의 불확실성을 설명할 수 있도록 한다.

베이지안 접근법(Bayesian Approach)은 알려지지 않은 매개변수(Unknown Parameter)와 가설(Hypothesis)을 확률 분포를 통해 표현함으로써 불확실성 모델링을 위한 체계적인 기반을 제공한다. 사전 분포(Prior Distribution)는 기존 지식(Existing Knowledge)을 표현하는 반면, 사후 분포(Posterior Distribution)는 관측된 증거(Observed Evidence)로부터 획득한 정보를 통합한다. 베이지안 예측 분포(Bayesian Predictive Distribution)는 매개변수 불확실성(Parameter Uncertainty)과 관측 변동성(Observation Variability)을 모두 고려함으로써 여러 가지 타당한 설명(Plausible Explanation)을 반영하는 예측을 가능하게 한다.

베이지안 신경망(Bayesian Neural Network, BNN)은 신경망 매개변수(Neural Network Parameter)를 고정된 수치적 값(Fixed Numerical Value)으로만 표현하는 대신 확률 분포를 통해 표현함으로써 불확실성 모델링을 심층학습(Deep Learning) 영역으로 확장한다. 예측값은 가능한 여러 매개변수 구성(Parameter Configuration)에 대한 출력을 적분(Integration)하거나 근사(Approximation)함으로써 획득된다. 상당한 계산 자원(Computational Resource)이 요구되지만, 베이지안 신경망은 학습된 표현(Learned Representation)과 예측에 관련된 불확실성을 추정하기 위한 체계적인 메커니즘(Mechanism)을 제공한다.

심층 앙상블(Deep Ensemble)과 몬테카를로 드롭아웃(Monte Carlo Dropout)은 신경망(Neural Network)의 예측 불확실성(Predictive Uncertainty)을 추정하기 위한 실용적인 대안(Practical Alternative)을 제공한다. 심층 앙상블은 독립적으로 학습된 모델(Independently Trained Model)의 예측값을 결합하는 반면, 몬테카를로 드롭아웃은 추론(Inference) 과정에서 서로 다른 드롭아웃 구성(Dropout Configuration)을 사용하여 여러 예측값을 생성한다. 예측값 사이의 변동성은 모델 불확실성(Model Uncertainty)에 대한 근사적인 지표(Approximate Indicator)를 제공하지만, 이러한 방법들이 모든 조건에서 신뢰할 수 있는 추정값을 보장하는 것은 아니다.

확률 보정(Probability Calibration)은 예측된 확률(Predicted Probability)이 경험적으로 관측된 결과의 발생 빈도(Empirically Observed Outcome Frequency)와 일치하는지를 평가한다. 적절하게 보정된 분류 모델(Well-Calibrated Classification Model)이 특정 예측 집단에 80%의 확률을 할당한다면, 해당 집단 내에서 실제로 약 80%의 예측이 정확해야 한다. 온도 스케일링(Temperature Scaling)과 등장 회귀(Isotonic Regression)와 같은 보정 기법(Calibration Technique)은 확률 신뢰성(Probability Reliability)을 향상시킬 수 있지만, 그 효과는 대표성 있는 검증 데이터(Representative Validation Data)에 의존한다.

정보 이론적 측정 지표(Information-Theoretic Measure)는 확률적 인공지능 시스템 내부의 불확실성을 정량화하기 위한 추가적인 메커니즘을 제공한다. 예측 엔트로피(Predictive Entropy)는 가능한 결과 전체에 대한 불확실성을 측정하는 반면, 상호 정보량(Mutual Information)은 베이지안 정식화(Bayesian Formulation)에서 모델 매개변수와 관련된 불확실성을 특성화하는 데 도움을 줄 수 있다. 이러한 측정 지표는 능동 학습(Active Learning), 불확실성 인식 분류(Uncertainty-Aware Classification), 이상 탐지(Anomaly Detection), 잠재적으로 신뢰하기 어려운 예측(Unreliable Prediction)의 식별을 지원한다.

신뢰 구간(Confidence Interval), 신용 구간(Credible Interval), 예측 구간(Prediction Interval)은 불확실성에 대한 서로 다른 통계적 해석(Statistical Interpretation)을 제공한다. 신뢰 구간은 추정 절차(Estimation Procedure)의 장기적인 포함 확률 특성(Long-Run Coverage Property)을 설명하는 반면, 베이지안 신용 구간(Bayesian Credible Interval)은 불확실한 수량에 대한 사후 확률(Posterior Probability)을 표현한다. 예측 구간은 가능한 미래 관측값(Future Observation)의 범위를 나타낸다. 이러한 개념들을 명확하게 구분하는 것은 통계적 결과(Statistical Result)를 올바르게 해석하기 위해 필수적이다.

분포 변화(Distribution Shift)는 실제 운영 데이터(Operational Data)의 통계적 특성(Statistical Characteristic)이 모델 학습(Model Training) 과정에서 경험한 데이터의 특성과 달라질 때 발생한다. 이러한 변화는 예측 오차(Prediction Error)를 크게 증가시키고 기존에 확립된 불확실성 추정값(Uncertainty Estimate)의 신뢰성을 저하시킬 수 있다. 분포 외 탐지(Out-of-Distribution Detection, OOD Detection)는 익숙하지 않은 관측값(Unfamiliar Observation)을 식별하는 것을 목표로 하며, 불확실성 인식 시스템(Uncertainty-Aware System)은 추가적인 정보를 요청하거나, 신뢰하기 어려운 예측을 거부하거나, 대안적 절차(Alternative Procedure)를 개시하는 방식으로 대응할 수 있다.

불확실성 전파(Uncertainty Propagation)는 입력 변수(Input Variable), 모델 매개변수(Model Parameter), 중간 계산(Intermediate Computation)과 관련된 불확실성이 최종 시스템 출력(Final System Output)에 어떠한 영향을 미치는지를 설명한다. 해석적 근사법(Analytical Approximation), 몬테카를로 시뮬레이션(Monte Carlo Simulation), 수치적 표본추출 방법(Numerical Sampling Method)은 복잡한 계산 파이프라인(Computational Pipeline)을 통해 불확실성이 전파되는 과정을 분석할 수 있도록 한다. 이러한 능력은 여러 처리 단계(Processing Stage)에 걸쳐 오차가 누적될 수 있는 상호 연결된 인공지능 아키텍처(Interconnected AI Architecture)에서 특히 중요하다.

불확실성하의 의사결정(Decision-Making under Uncertainty)은 대안적 행동(Alternative Action)의 잠재적 결과(Potential Consequence)를 통합함으로써 확률적 모델링(Probabilistic Modeling)을 확장한다. 기대 효용 이론(Expected Utility Theory)은 결과의 발생 확률(Outcome Probability)과 이에 대응하는 효용(Utility) 또는 비용(Cost)을 결합하여 의사결정을 평가한다. 위험 민감형 접근법(Risk-Sensitive Approach)은 불리한 결과(Unfavorable Outcome), 극단적 사건(Extreme Event), 운영 제약조건(Operational Constraint)을 추가적으로 고려한다. 결과적으로 지능형 시스템은 예측된 성능(Predicted Performance)과 잠재적 결과를 모두 고려하여 적절한 행동을 선택할 수 있다.

자율 로봇공학(Autonomous Robotics)과 산업 인공지능(Industrial Artificial Intelligence)에서 불확실성 모델링은 센서 융합(Sensor Fusion), 위치 추정(Localization), 환경 인지(Environmental Perception), 동작 계획(Motion Planning), 고장 진단(Fault Diagnosis)을 지원한다. 이동 로봇(Mobile Robot)은 자신의 추정 위치(Estimated Position)를 확률 분포로 표현하고 위치 추정 불확실성(Localization Uncertainty)에 따라 이동 동작을 조정할 수 있다. 산업 모니터링 시스템(Industrial Monitoring System)도 마찬가지로 불확실한 측정값과 장비 성능 저하(Equipment Degradation) 또는 비정상 운전 조건(Abnormal Operating Condition)을 나타내는 지속적인 징후를 구별할 수 있다.

효과적인 불확실성 모델링은 수학적 일관성(Mathematical Consistency)만으로 신뢰할 수 있는 예측을 보장할 수 없으므로 경험적 검증(Empirical Validation)을 필요로 한다. 보정 오차(Calibration Error), 음의 로그 가능도(Negative Log-Likelihood, NLL), 구간 포함률(Interval Coverage), 분포 변화 환경에서의 성능(Performance under Distribution Shift)은 상호 보완적인 평가 메커니즘(Evaluation Mechanism)을 제공한다. 궁극적으로 불확실성 모델링은 인공지능을 결정론적 예측 중심의 시스템에서 증거 인식 추론(Evidence-Aware Reasoning), 적응적 행동(Adaptive Behavior), 복잡한 환경에서의 책임 있는 의사결정(Responsible Decision-Making)을 수행하는 지능형 시스템으로 발전시킨다.

## 17.05 Probabilistic Generative Models

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

확률적 생성 모델(Probabilistic Generative Model)은 관측 데이터(Observed Data)의 기반이 되는 확률 분포(Probability Distribution)를 학습하고, 이러한 분포를 활용하여 새로운 표본(Sample)을 생성하고, 관측값을 설명하며, 은닉 구조(Hidden Structure)를 추론하는 인공지능 모델(Artificial Intelligence Model)이다. 입력과 목표 출력(Target Output) 사이의 관계를 주로 학습하는 판별 모델(Discriminative Model)과 달리, 생성 모델(Generative Model)은 데이터가 생성되었을 가능성이 있는 통계적 메커니즘(Statistical Mechanism)을 특성화하는 것을 목표로 한다.

확률적 생성 모델링(Probabilistic Generative Modeling)의 수학적 기반(Mathematical Foundation)은 관측 변수(Observed Variable)와 필요한 경우 잠재 변수(Latent Variable)의 결합 확률 분포(Joint Probability Distribution)를 표현하는 데 있다. 이러한 분포를 학습함으로써 생성 모델은 관측값의 가능도(Likelihood)를 추정하고, 대안적 결과(Alternative Outcome)를 생성하며, 누락된 정보(Missing Information)를 복원할 수 있다. 이러한 체계는 확률 이론(Probability Theory), 베이지안 추론(Bayesian Inference), 통계적 학습(Statistical Learning), 생성형 인공지능(Generative Artificial Intelligence)을 연결한다.

잠재 변수(Latent Variable)는 관측 데이터에 영향을 미치지만 반드시 직접적으로 측정할 수 있는 것은 아닌 근본적인 요인(Underlying Factor)을 나타낸다. 예를 들어 이미지(Image)는 객체의 정체성(Object Identity), 방향(Orientation), 조명(Illumination), 환경 조건(Environmental Condition)과 같은 은닉 요인(Hidden Factor)의 영향을 받는 관측 가능한 픽셀값(Pixel Value)을 포함할 수 있다. 확률적 생성 모델은 잠재 변수를 활용하여 근본적인 통계적 구조(Statistical Structure)를 포착함으로써 압축된 표현(Compact Representation)과 복잡한 데이터의 더욱 유연한 생성(Flexible Generation)을 가능하게 한다.

최대 가능도 추정(Maximum Likelihood Estimation, MLE)은 확률적 생성 모델을 학습하기 위한 기본적인 접근법을 제공한다. 모델 매개변수(Model Parameter)는 관측된 학습 데이터(Observed Training Data)에 할당되는 확률 또는 확률 밀도(Probability Density)를 최대화하도록 최적화된다. 실제 구현에서는 일반적으로 음의 로그 가능도(Negative Log-Likelihood, NLL)를 최소화하는 방식으로 최적화(Optimization)가 수행된다. 이러한 방식은 확률의 곱을 로그 항(Logarithmic Term)의 합으로 변환하여 통계적 학습에 계산상 편리한 목적함수(Objective Function)를 제공한다.

가우시안 혼합 모델(Gaussian Mixture Model, GMM)은 여러 가우시안 구성 요소(Gaussian Component)의 가중 결합(Weighted Combination)을 통해 확률 분포를 표현한다. 각각의 구성 요소는 관측 데이터 분포(Observed Data Distribution) 내부의 서로 다른 통계적 영역(Statistical Region)을 특성화하며, 혼합 가중치(Mixture Weight)는 각 구성 요소의 상대적인 기여도(Relative Contribution)를 결정한다. 이러한 모델은 특히 관측값이 여러 근본적인 모집단(Underlying Population)에서 비롯되는 경우 군집화(Clustering), 밀도 추정(Density Estimation), 이상 탐지(Anomaly Detection), 확률적 분류(Probabilistic Classification)를 지원한다.

기댓값 최대화 알고리즘(Expectation-Maximization Algorithm, EM)은 관측되지 않은 변수(Unobserved Variable)를 포함하는 생성 모델의 매개변수를 추정하기 위한 반복적 체계(Iterative Framework)를 제공한다. 기댓값 단계(Expectation Step)는 현재 모델 매개변수를 사용하여 잠재 변수의 조건부 분포(Conditional Distribution)를 추정하는 반면, 최대화 단계(Maximization Step)는 완전 데이터 로그 가능도의 기댓값(Expected Complete-Data Log-Likelihood)을 활용하여 매개변수를 갱신한다. 이러한 절차는 직접적인 가능도 최적화(Direct Likelihood Optimization)가 계산적으로 어려운 상황에서 통계적 학습을 지원한다.

확률적 그래프 모델(Probabilistic Graphical Model)은 관측 변수와 잠재 변수 사이의 의존 관계(Dependency Relationship)를 표현함으로써 생성 과정(Generative Process)에 대한 구조화된 표현(Structured Representation)을 제공한다. 베이지안 네트워크(Bayesian Network)와 은닉 마르코프 모델(Hidden Markov Model, HMM)은 복잡한 결합 확률 분포가 관리 가능한 확률적 구성 요소(Probabilistic Component)로 분해될 수 있는 방식을 보여준다. 이러한 표현은 해석 가능한 생성(Interpretable Generation), 조건부 추론(Conditional Inference), 누락 데이터 복원(Missing-Data Reconstruction), 불확실한 관계에 대한 추론(Reasoning about Uncertain Relationship)을 지원한다.

변분 오토인코더(Variational Autoencoder, VAE)는 잠재 변수 모델(Latent Variable Model)과 변분 추론(Variational Inference)을 결합함으로써 확률적 생성 모델링을 심층 신경망 아키텍처(Deep Neural Network Architecture)로 확장한다. 인코더(Encoder)는 잠재 변수의 사후 분포(Posterior Distribution)를 근사하는 반면, 디코더(Decoder)는 관측값에 대한 조건부 분포를 정의한다. 학습 과정에서는 증거 하한(Evidence Lower Bound, ELBO)을 최대화함으로써 복원 품질(Reconstruction Quality)과 학습된 잠재 표현(Learned Latent Representation)의 정규화(Regularization) 사이의 균형을 유지한다.

자기회귀 생성 모델(Autoregressive Generative Model)은 결합 확률 분포를 일련의 조건부 확률 분포(Conditional Probability Distribution)로 분해하여 표현한다. 각각의 생성 요소(Generated Element)는 이전에 생성된 요소에 의존하므로 복잡한 데이터 구조(Complex Data Structure)를 점진적으로 구성할 수 있다. 현대 대규모 언어 모델(Large Language Model, LLM)은 조건부 토큰 확률(Conditional Token Probability)을 추정하고 연속적인 표본추출(Sampling) 또는 복호화 연산(Decoding Operation)을 통해 시퀀스(Sequence)를 생성함으로써 이러한 원리를 활용한다.

정규화 흐름(Normalizing Flow)은 단순한 기준 분포(Reference Distribution)에 일련의 가역 변환(Invertible Transformation)을 적용하여 복잡한 확률 분포를 구성한다. 변수 변환 공식(Change-of-Variables Formula)은 필요한 변환과 야코비안 행렬식(Jacobian Determinant)을 계산적으로 처리할 수 있는 경우 정확한 확률 밀도 평가(Exact Probability Density Evaluation)를 가능하게 한다. 이러한 모델은 밀도 추정(Density Estimation), 확률적 추론(Probabilistic Inference), 고차원 데이터 생성(High-Dimensional Data Generation)을 위한 유연한 수학적 체계를 제공한다.

확산 모델(Diffusion Model)은 구조화된 관측값(Structured Observation)을 점진적으로 잡음(Noise)으로 변환하는 확률적 과정(Stochastic Process)을 역전시키는 방법을 학습함으로써 데이터를 생성한다. 학습 과정에서 신경망(Neural Network)은 이러한 데이터 손상 과정(Corruption Process)을 역전시키는 데 필요한 관계를 학습한다. 생성 과정에서는 연속적인 잡음 제거 연산(Denoising Operation)을 통해 무작위 표본(Random Sample)을 구조화된 출력(Structured Output)으로 변환하며, 고품질 이미지 합성(High-Quality Image Synthesis), 오디오 생성(Audio Generation), 분자 모델링(Molecular Modeling) 및 기타 생성형 응용 분야(Generative Application)를 지원한다.

생성적 적대 신경망(Generative Adversarial Network, GAN)은 생성기(Generator)와 판별기(Discriminator) 사이의 경쟁(Competition)을 통해 생성 분포(Generative Distribution)를 학습하는 또 다른 접근법이다. 생성기는 무작위 잠재 입력(Random Latent Input)을 합성 표본(Synthetic Sample)으로 변환하는 반면, 판별기는 생성된 관측값과 실제 관측값 사이의 차이를 평가한다. 명시적 가능도 기반 모델(Explicit Likelihood-Based Model)과 달리, 전통적인 적대적 신경망(Adversarial Network)은 정규화된 확률 밀도(Normalized Probability Density)를 직접 평가하지 않고 암묵적 확률 분포(Implicit Probability Distribution)를 학습한다.

조건부 생성 모델(Conditional Generative Model)은 클래스 레이블(Class Label), 텍스트 설명(Textual Description), 센서 측정값(Sensor Measurement), 환경 상태(Environmental State)와 같은 추가적인 정보를 통합함으로써 확률적 생성(Probabilistic Generation)을 확장한다. 이러한 모델은 무조건부 데이터 분포(Unconditional Data Distribution)만을 학습하는 대신, 지정된 입력(Specified Input)을 조건으로 하는 확률 분포를 특성화한다. 이러한 능력은 제어 가능한 콘텐츠 생성(Controlled Content Generation), 시나리오 시뮬레이션(Scenario Simulation), 누락 데이터 복원(Missing-Data Reconstruction), 다중 모달 인공지능(Multimodal Artificial Intelligence)을 지원한다.

확률적 생성 모델의 평가(Evaluation)는 통계적 정확도(Statistical Accuracy), 표본 품질(Sample Quality), 다양성(Diversity), 불확실성 표현(Uncertainty Representation)을 종합적으로 고려해야 한다. 가능도 기반 평가 지표(Likelihood-Based Metric)는 모델이 관측 데이터를 얼마나 효과적으로 특성화하는지를 평가하는 반면, 표본 기반 평가 지표(Sample-Based Metric)는 생성된 출력의 사실성(Realism)과 다양성을 평가한다. 모델 검증(Model Validation)은 분포 편향(Distributional Bias), 모드 붕괴(Mode Collapse), 암기 현상(Memorization), 발생 빈도는 낮지만 중요한 사건(Rare but Important Event)을 표현하지 못하는 문제도 식별해야 한다.

확률적 생성 모델은 자율 로봇공학(Autonomous Robotics), 산업 시뮬레이션(Industrial Simulation), 과학적 발견(Scientific Discovery), 합성 데이터 생성(Synthetic Data Generation), 지능형 세계 모델링(Intelligent World Modeling)을 지원한다. 가능한 환경 상태와 미래 관측값(Future Observation)에 대한 확률 분포를 표현함으로써 이러한 모델은 지능형 시스템(Intelligent System)이 대안적 시나리오(Alternative Scenario)를 탐색하고 불확실한 결과(Uncertain Consequence)를 평가할 수 있도록 한다. 그러나 이러한 모델의 효과성(Effectiveness)은 대표성 있는 학습 데이터(Representative Training Data), 현실적인 모델링 가정(Realistic Modeling Assumption), 엄격한 경험적 검증(Rigorous Empirical Validation)에 의존한다.

궁극적으로 확률적 생성 모델은 전통적인 확률적 인공지능(Classical Probabilistic Artificial Intelligence)과 현대 생성형 지능(Modern Generative Intelligence)을 연결하는 개념적 가교(Conceptual Bridge)를 확립한다. 불확실성을 표현하고, 잠재 구조(Latent Structure)를 발견하며, 대안적 결과를 생성하고, 확률적 예측(Probabilistic Prediction)을 지원하는 능력은 고도화된 학습 아키텍처(Advanced Learning Architecture)의 기반을 제공한다. 이러한 능력을 추론(Reasoning), 계획(Planning), 환경 상호작용(Environmental Interaction)과 결합함으로써 더욱 높은 적응성을 갖춘 지능형 시스템(Adaptive Intelligent System)의 개발을 지원할 수 있다.
