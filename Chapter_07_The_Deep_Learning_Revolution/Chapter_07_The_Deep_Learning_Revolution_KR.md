**Volume 00.01. AI Foundations**

# 07. The Deep Learning Revolution

## 07.00 Why Deep Learning Worked

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

딥러닝(Deep Learning)이 성공한 이유는 기계가 정보를 획득하고 표현하며 처리하는 방식을 근본적으로 변화시켰기 때문이다. 명시적으로 프로그래밍된 규칙(Explicitly Programmed Rules)이나 수작업으로 설계된 특징(Manually Engineered Features)에 의존하는 대신, 딥러닝은 계산 시스템(Computational System)이 데이터로부터 의미 있는 표현(Meaningful Representation)을 직접 발견할 수 있도록 한다. 이러한 변화는 인공지능(Artificial Intelligence)에 더욱 유연하고 확장 가능한 접근 방식(Scalable Approach)을 확립하였으며, 기존 계산 방법으로 해결하기 어려웠던 문제를 기계가 처리할 수 있도록 하였다.

전통적인 기계학습(Traditional Machine Learning)은 특징 공학(Feature Engineering)에 크게 의존하였으며, 이는 인간 전문가가 원시 데이터(Raw Data)에서 관련 특성을 선택하고 추출하는 방식이다. 이러한 접근 방식은 구조화된 환경(Structured Environment)에서 성공적인 결과를 제공하였지만, 그 효과는 인간의 지식과 가정에 의존하였다. 복잡한 시각적 패턴(Visual Pattern), 자연어(Natural Language), 음향 신호(Acoustic Signal)는 수작업으로 설명하기 어려운 관계를 포함하고 있으므로 기존 학습 시스템의 적응성(Adaptability)을 제한하였다.

심층 신경망(Deep Neural Network)은 계층적 표현 학습(Hierarchical Representation Learning)을 통해 이러한 한계를 해결하였다. 여러 계산 계층(Computational Layer)은 원시 입력(Raw Input)을 점진적으로 더욱 추상적인 표현(Abstract Representation)으로 변환한다. 이미지 인식(Image Recognition)에서 초기 계층은 경계선(Edge)과 질감(Texture)을 식별하고, 중간 계층은 형태(Shape)와 구조적 구성 요소(Structural Component)를 인식하며, 심층 계층은 완전한 객체(Object)를 표현할 수 있다. 이러한 계층적 구조(Hierarchical Organization)는 단순한 특징들의 조합으로부터 복잡한 개념이 형성될 수 있도록 한다.

딥러닝의 효과는 비선형 변환(Nonlinear Transformation)과 밀접하게 관련되어 있다. 신경망(Neural Network)의 각 계층은 조정 가능한 가중치(Adjustable Weight)와 비선형 활성화 함수(Nonlinear Activation Function)를 통해 수치 입력(Numerical Input)을 결합한다. 이러한 변환을 여러 계층으로 쌓으면 신경망은 입력과 출력 사이의 매우 복잡한 관계를 근사(Approximation)할 수 있다. 비선형 활성화 함수가 없다면 여러 선형 계층(Linear Layer)은 단일 선형 변환(Linear Transformation)과 동일하게 유지되므로 표현 능력(Expressive Capability)이 크게 제한된다.

역전파(Backpropagation)는 다층 신경망(Multilayer Neural Network)을 학습시키기 위한 기본적인 메커니즘(Fundamental Mechanism)을 제공하였다. 역전파는 개별 매개변수(Parameter)가 예측 오차(Prediction Error)에 어떻게 기여하는지를 계산함으로써 학습 알고리즘(Learning Algorithm)이 신경망의 가중치를 체계적으로 조정할 수 있도록 한다. 기울기 기반 최적화(Gradient-Based Optimization)와 결합된 이러한 메커니즘은 수백만 개 또는 수십억 개의 매개변수를 효율적으로 갱신할 수 있도록 하며, 반복적인 계산 학습(Computational Learning)을 통해 유용한 내부 표현(Internal Representation)을 발견할 수 있게 한다.

그러나 역전파만으로는 딥러닝 혁명(Deep Learning Revolution)을 시작하기에 충분하지 않았다. 초기 신경망은 기울기 소실(Vanishing Gradient), 불안정한 최적화(Unstable Optimization), 제한된 계산 자원(Computational Resource), 불충분한 학습 데이터(Training Data)와 관련된 상당한 어려움에 직면하였다. 활성화 함수(Activation Function), 매개변수 초기화(Parameter Initialization), 정규화(Normalization), 최적화 알고리즘(Optimization Algorithm)의 개선은 이러한 장애 요소를 점진적으로 감소시켰으며, 연구자들이 더욱 정교한 신경망 아키텍처(Neural Architecture)를 학습시킬 수 있도록 하였다.

디지털 데이터(Digital Data)의 급속한 증가는 딥러닝을 위한 또 다른 필수 조건을 형성하였다. 인터넷 서비스(Internet Service), 디지털 카메라(Digital Camera), 모바일 장치(Mobile Device), 산업용 센서(Industrial Sensor), 통신 네트워크(Communication Network)는 방대한 양의 정보를 생성하였다. 대규모 데이터세트(Large-Scale Dataset)는 신경망을 다양한 패턴과 변형(Variation)에 노출시켜 통계적 관계(Statistical Relationship)를 학습하는 능력을 향상시켰다. 데이터 다양성(Data Diversity)은 개별 학습 사례를 넘어 일반화(Generalization)할 수 있는 모델을 개발하는 데 특히 중요한 요소가 되었다.

그래픽 처리 장치(Graphics Processing Unit, GPU)는 신경망 학습의 계산 경제성(Computational Economics)을 근본적으로 변화시켰다. 대규모 병렬 아키텍처(Massively Parallel Architecture)는 딥러닝에 필요한 행렬 곱셈(Matrix Multiplication), 합성곱(Convolution), 기타 수치 연산(Numerical Operation)을 효율적으로 수행할 수 있도록 하였다. 이전에는 비현실적으로 많은 처리 시간(Processing Time)이 필요했던 작업들이 점차 실현 가능해졌으며, 연구자들은 더욱 큰 신경망과 데이터세트, 다양한 아키텍처 구성(Architectural Configuration)을 실험할 수 있게 되었다.

계산 능력(Computational Power), 대규모 데이터세트, 개선된 학습 알고리즘의 융합(Convergence)은 2012년 이미지넷 경진대회(ImageNet Competition)에서 특히 뚜렷하게 나타났다. 알렉스넷(AlexNet)은 심층 합성곱 신경망(Deep Convolutional Neural Network)이 경쟁 관계에 있던 이미지 분류(Image Classification) 접근 방식보다 상당히 우수한 성능을 달성할 수 있음을 입증하였다. 이러한 성과는 충분한 계산 자원이 제공될 경우 자동으로 학습된 표현(Automatically Learned Representation)이 수작업으로 설계된 시각적 특징(Manually Engineered Visual Feature)을 능가할 수 있다는 강력한 실증적 증거(Empirical Evidence)를 제공하였다.

아키텍처 특화(Architectural Specialization) 역시 딥러닝의 성공에 기여하였다. 합성곱 신경망(Convolutional Neural Network, CNN)은 이미지 내부의 공간적 관계(Spatial Relationship)를 활용하였으며, 순환 신경망(Recurrent Neural Network, RNN)은 음성과 언어의 순차적 의존성(Sequential Dependency)을 모델링하였다. 이러한 아키텍처는 정보 구조(Information Structure)에 대한 가정을 내부에 반영함으로써 학습 효율성(Learning Efficiency)을 향상시켰다. 이러한 성공은 효과적인 지능이 계산 규모(Computational Scale)뿐만 아니라 적절한 아키텍처 설계(Architectural Design)에도 의존한다는 사실을 입증하였다.

딥러닝은 여러 처리 단계를 공통의 목표를 향해 공동으로 학습시킬 수 있는 종단 간 최적화(End-to-End Optimization)의 이점도 활용하였다. 특징 추출(Feature Extraction), 중간 처리(Intermediate Processing), 의사결정 구성 요소(Decision-Making Component)를 독립적으로 설계하는 대신, 신경망은 이러한 연산을 통합적으로 최적화할 수 있다. 이러한 통합(Integration)은 수작업으로 구성된 인터페이스(Manually Constructed Interface)로 인해 발생하는 한계를 감소시키며, 내부 표현이 특정 작업의 요구사항에 직접적으로 적응할 수 있도록 한다.

또 다른 중요한 장점은 전이 학습(Transfer Learning)을 통해 나타났다. 대규모 데이터세트에서 학습된 신경망은 관련 작업에서도 유용하게 활용될 수 있는 표현을 형성하는 경우가 많다. 모든 모델을 처음부터 학습시키는 대신, 연구자들은 상대적으로 작은 특화 데이터세트(Specialized Dataset)를 사용하여 사전 학습된 신경망(Pretrained Neural Network)을 적응시킬 수 있다. 이러한 능력은 계산 요구사항(Computational Requirement)과 개발 비용(Development Cost)을 감소시키는 동시에, 대규모 레이블 학습 데이터(Labeled Training Data)를 수집하기 어려운 분야로 딥러닝의 적용 범위를 확장한다.

심층 신경망의 확장성(Scalability)은 지속적인 성능 향상(Performance Improvement)을 위한 기반을 확립하였다. 모델 용량(Model Capacity), 학습 데이터, 계산 자원을 증가시키고 이러한 요소들이 적절한 균형을 이루도록 하면 측정 가능한 성능 향상이 나타나는 경우가 많다. 규모 확장(Scaling)이 무한한 발전을 보장하지는 않지만, 자원과 성능 사이에서 관찰되는 예측 가능한 경험적 관계(Empirical Relationship)는 더욱 큰 모델, 분산 학습(Distributed Training), 특화된 인공지능 인프라(Specialized AI Infrastructure)에 대한 체계적인 투자를 촉진하였다.

이러한 놀라운 성과에도 불구하고 딥러닝이 인과적 이해(Causal Understanding), 신뢰할 수 있는 추론(Reliable Reasoning), 강건한 일반화(Robust Generalization)를 자동으로 보장하는 것은 아니다. 신경망은 잘못된 상관관계(Misleading Correlation)를 학습하거나 편향(Bias)을 재현할 수 있으며, 학습 데이터 분포(Training Data Distribution)를 벗어난 환경에서 실패할 수 있다. 성공적인 패턴 인식(Pattern Recognition)을 포괄적인 지능(Comprehensive Intelligence)과 혼동해서는 안 되므로 이러한 한계를 인식하는 것이 중요하다. 신뢰할 수 있는 배포(Reliable Deployment)를 위해서는 체계적인 평가(Systematic Evaluation), 불확실성 추정(Uncertainty Estimation), 적절한 안전장치(Safeguard)가 필요하다.

궁극적으로 딥러닝 혁명은 표현 학습(Representation Learning), 비선형 아키텍처(Nonlinear Architecture), 효과적인 최적화(Effective Optimization), 풍부한 데이터(Abundant Data), 가속 컴퓨팅(Accelerated Computing)의 융합에서 비롯되었다. 이러한 상호 보완적인 발전(Complementary Development)은 신경망을 실험적인 계산 모델(Experimental Computational Model)에서 현대 인공지능(Modern Artificial Intelligence)의 실용적인 기반으로 변화시켰다. 이러한 기술들의 통합은 대규모 기반 모델(Large-Scale Foundation Model), 생성형 지능(Generative Intelligence), 다중 모달 시스템(Multimodal System), 그리고 점차 높은 능력을 갖추는 자율 기계(Autonomous Machine)로 발전하기 위한 기술적 경로(Technological Pathway)를 확립하였다.

## 07.01 Backpropagation

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

역전파(Backpropagation)는 심층 신경망(Deep Neural Network)이 내부 매개변수(Internal Parameter)를 체계적으로 조정함으로써 데이터로부터 학습할 수 있도록 하는 기본적인 계산 메커니즘(Computational Mechanism)이다. 이 용어는 오차 관련 정보(Error-Related Information)가 연속적인 신경망 계층(Network Layer)을 통해 역방향으로 전파되는 과정을 의미한다. 개별 가중치(Weight)와 편향(Bias)이 전체 예측 오차(Prediction Error)에 어떠한 영향을 미치는지 결정함으로써, 역전파는 복잡한 다층 아키텍처(Multilayer Architecture)를 학습시키기 위한 수학적 기반(Mathematical Foundation)을 제공한다.

역전파가 널리 채택되기 이전에는 다층 신경망을 학습시키는 것이 상당한 계산적 과제(Computational Challenge)였다. 연구자들은 상호 연결된 인공 뉴런(Artificial Neuron)이 복잡한 비선형 관계(Nonlinear Relationship)를 표현할 수 있다는 사실을 이해하고 있었지만, 내부 매개변수의 적절한 값을 결정하는 것은 여전히 어려웠다. 초기 학습 알고리즘(Learning Algorithm)은 일반적으로 비교적 단순한 아키텍처에 제한되어 있었으며, 이는 인공 신경망(Artificial Neural Network)의 실용적인 발전을 제약하였다.

역전파의 수학적 기반은 미분학(Differential Calculus)의 연쇄 법칙(Chain Rule)과 자동 미분(Automatic Differentiation)의 초기 발전에서 비롯되었다. 1960년대와 1970년대에 수행된 연구들은 중요한 이론적 원리(Theoretical Principle)를 확립하였으며, 1986년 데이비드 루멜하트(David Rumelhart), 제프리 힌턴(Geoffrey Hinton), 로널드 윌리엄스(Ronald Williams)가 발표한 영향력 있는 논문은 역전파가 다층 신경망을 위한 효과적인 학습 메커니즘(Learning Mechanism)으로 널리 보급되는 데 기여하였다.

학습 과정(Learning Process)은 입력 데이터(Input Data)가 연속적인 계산 계층(Computational Layer)을 통과하는 순전파(Forward Propagation)에서 시작된다. 각 인공 뉴런은 입력값의 가중 결합(Weighted Combination)을 계산하고 편향을 추가한 후 활성화 함수(Activation Function)를 적용한다. 이러한 연산은 원래의 입력을 점진적으로 출력 예측값(Output Prediction)으로 변환한다. 이후 생성된 예측값은 적절한 손실 함수(Loss Function)를 사용하여 목표값(Target Value)과 비교 및 평가된다.

손실 함수는 예측 출력값(Predicted Output)과 기대 출력값(Expected Output) 사이의 차이를 정량적으로 측정(Quantitative Measurement)한다. 평균 제곱 오차(Mean Squared Error, MSE)는 일반적으로 회귀 문제(Regression Problem)에 사용되며, 교차 엔트로피 손실(Cross-Entropy Loss)은 분류 작업(Classification Task)에 널리 사용된다. 적절한 손실 함수의 선택은 학습 목표(Learning Objective)를 결정하며, 학습 과정에서 신경망이 예측 오차에 대응하는 방식에 영향을 미친다.

역방향 전파(Backward Propagation) 과정에서 알고리즘은 각각의 학습 가능한 매개변수(Trainable Parameter)에 대한 손실 함수의 기울기(Gradient)를 계산한다. 연쇄 법칙은 연속적인 계산 계층에 걸쳐 국소 미분값(Local Derivative)을 결합함으로써 이러한 기울기를 효율적으로 계산할 수 있도록 한다. 가능한 모든 매개변수 조정을 개별적으로 평가하는 대신, 역전파는 중간 계산 결과(Intermediate Calculation)를 체계적으로 재사용하여 계산 복잡도(Computational Complexity)를 상당히 감소시킨다.

기울기 정보(Gradient Information)는 개별 매개변수의 작은 변화가 전체 손실(Overall Loss)에 어떠한 영향을 미치는지를 나타낸다. 양의 기울기(Positive Gradient)는 매개변수를 증가시키면 국소적으로 손실이 증가한다는 것을 의미하며, 음의 기울기(Negative Gradient)는 그 반대의 관계를 나타낸다. 최적화 알고리즘(Optimization Algorithm)은 이러한 정보를 활용하여 적절한 매개변수 조정(Parameter Adjustment)을 결정한다. 따라서 역전파는 최적화(Optimization) 자체를 직접 수행하는 것이 아니라 학습에 필요한 기울기를 계산하는 역할을 담당한다.

경사 하강법(Gradient Descent)은 역전파와 관련된 가장 기본적인 최적화 방법(Optimization Method) 중 하나이다. 경사 하강법은 계산된 기울기의 반대 방향으로 신경망의 매개변수를 갱신하며, 각 조정의 크기는 학습률(Learning Rate)에 의해 제어된다. 모멘텀을 적용한 확률적 경사 하강법(Stochastic Gradient Descent with Momentum), RMSprop, Adam과 같은 더욱 발전된 최적화 알고리즘은 수렴 속도(Convergence Speed)와 학습 안정성(Training Stability)을 향상시키기 위한 추가적인 메커니즘을 도입한다.

학습률은 매개변수 갱신(Parameter Update)의 효과를 결정하는 데 특히 중요한 역할을 수행한다. 지나치게 높은 학습률은 불안정한 진동(Unstable Oscillation)을 발생시키거나 수렴(Convergence)을 방해할 수 있으며, 지나치게 낮은 학습률은 학습 속도를 불필요하게 저하시킬 수 있다. 학습률 스케줄링(Learning Rate Scheduling), 적응형 최적화(Adaptive Optimization), 웜업 전략(Warmup Strategy)은 학습 과정의 다양한 단계에서 매개변수 조정을 적절하게 제어하는 데 도움을 준다.

역전파와 관련된 주요 과제 중 하나는 기울기 소실 문제(Vanishing Gradient Problem)이다. 기울기가 수많은 계층을 통해 역방향으로 전파되는 과정에서 점진적으로 작아지면, 초기 계층(Early Layer)의 매개변수는 충분한 학습 신호(Learning Signal)를 전달받지 못하게 된다. 이러한 현상은 시그모이드(Sigmoid) 또는 쌍곡 탄젠트(Hyperbolic Tangent, Tanh) 활성화 함수를 사용하던 초기 심층 신경망에서 특히 심각한 문제였으며, 더욱 깊은 아키텍처의 효과적인 학습을 제한하였다.

기울기 폭발 문제(Exploding Gradient Problem)는 역전파 과정에서 기울기가 지나치게 증가하는 반대의 상황을 의미한다. 과도하게 큰 기울기는 불안정한 매개변수 갱신(Unstable Parameter Update), 수치적 오버플로(Numerical Overflow), 학습 발산(Training Divergence)을 발생시킬 수 있다. 기울기 클리핑(Gradient Clipping), 적절한 가중치 초기화(Weight Initialization), 정규화 기법(Normalization Technique), 아키텍처 개선(Architectural Improvement)은 이러한 문제를 완화하고 복잡한 계산 신경망 전반에서 안정적인 학습을 유지하는 데 도움을 준다.

정류 선형 유닛(Rectified Linear Unit, ReLU), 개선된 초기화 방법(Initialization Method), 정규화 계층(Normalization Layer), 잔차 연결(Residual Connection)의 도입은 역전파의 효과를 크게 향상시켰다. 잔차 아키텍처(Residual Architecture)는 기울기 정보가 전파될 수 있는 대체 경로(Alternative Pathway)를 제공함으로써 매우 깊은 신경망에서 발생하는 최적화의 어려움을 감소시킨다. 이러한 기술적 발전은 수백 개의 계층을 포함하는 신경망을 더욱 안정적으로 학습시킬 수 있도록 하였다.

현대 딥러닝 프레임워크(Modern Deep Learning Framework)는 계산 연산(Computational Operation)을 기록하고 해당 연산의 미분값(Derivative)을 체계적으로 계산하는 자동 미분을 통해 역전파를 구현한다. 파이토치(PyTorch), 텐서플로(TensorFlow), 잭스(JAX)와 같은 프레임워크는 연구자들이 모든 기울기를 수작업으로 유도하지 않고도 정교한 신경망 아키텍처(Neural Network Architecture)를 구성할 수 있도록 한다. 이러한 추상화(Abstraction)는 개발 생산성(Development Productivity)을 향상시키는 동시에 하드웨어 가속(Hardware Acceleration)과 분산 컴퓨팅 환경(Distributed Computing Environment)을 지원한다.

역전파는 기울기 계산을 위해 중간 활성화 값(Intermediate Activation)을 일반적으로 유지해야 하므로 상당한 계산 및 메모리 요구사항(Computational and Memory Requirement)을 발생시킨다. 활성화 체크포인팅(Activation Checkpointing), 혼합 정밀도 학습(Mixed-Precision Training), 분산 기울기 계산(Distributed Gradient Computation)과 같은 기술은 이러한 요구사항을 효율적으로 관리하는 데 도움을 준다. 그럼에도 불구하고 대규모 신경망(Large-Scale Neural Network)을 학습시키는 과정은 일반적인 순방향 추론(Forward Inference)을 수행하는 것보다 훨씬 많은 자원을 필요로 한다.

역전파는 높은 효과에도 불구하고 전역 최적해(Globally Optimal Solution), 신뢰할 수 있는 일반화(Reliable Generalization), 의미 있는 인과적 이해(Causal Understanding)를 보장하지 않는다. 역전파의 동작 특성은 아키텍처, 학습 데이터(Training Data), 최적화 전략(Optimization Strategy), 선택된 목적 함수(Objective Function)에 의존한다. 신경망은 학습 손실(Training Loss)을 최소화하면서도 바람직하지 않은 상관관계(Undesirable Correlation)를 학습하거나 과적합(Overfitting)을 발생시킬 수 있으므로, 독립적인 검증(Independent Validation), 규제화(Regularization), 체계적인 성능 평가(Systematic Performance Evaluation)가 필수적이다.

궁극적으로 역전파는 신경망을 이론적으로 높은 표현 능력을 갖춘 계산 구조(Theoretically Expressive Computational Structure)에서 실질적으로 학습 가능한 시스템(Practically Trainable Learning System)으로 변화시켰다. 역전파와 기울기 기반 최적화(Gradient-Based Optimization), 가속 컴퓨팅(Accelerated Computing), 점차 정교해지는 아키텍처의 통합은 딥러닝 혁명(Deep Learning Revolution)의 기반을 확립하였다. 합성곱 신경망(Convolutional Neural Network, CNN)에서 트랜스포머(Transformer)와 기반 모델(Foundation Model)에 이르기까지, 역전파는 현대 인공지능(Modern Artificial Intelligence)을 뒷받침하는 핵심 메커니즘으로 자리 잡고 있다.

## 07.02 The ImageNet Moment

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

이미지넷의 순간(ImageNet Moment)은 인공지능(Artificial Intelligence)의 역사에서 가장 중요한 전환점(Turning Point) 중 하나를 의미한다. 2012년 알렉스넷(AlexNet)이라는 심층 합성곱 신경망(Deep Convolutional Neural Network)은 대규모 이미지 분류(Large-Scale Image Classification)에서 놀라운 성능 향상을 달성함으로써 기존의 여러 컴퓨터 비전 기술(Computer Vision Technique)에 대한 딥러닝(Deep Learning)의 실질적인 우수성을 입증하였다. 이러한 성과는 인공지능 연구(AI Research)와 산업 발전(Industrial Development)의 방향을 근본적으로 변화시켰다.

이미지넷(ImageNet)이 등장하기 이전에는 컴퓨터 비전 시스템(Computer Vision System)이 수작업으로 설계된 특징(Manually Engineered Feature)과 특화된 수학적 알고리즘(Specialized Mathematical Algorithm)에 크게 의존하였다. 크기 불변 특징 변환(Scale-Invariant Feature Transform, SIFT), 방향성 기울기 히스토그램(Histogram of Oriented Gradients, HOG), 서포트 벡터 머신(Support Vector Machine, SVM)과 같은 기술은 유용한 인식 능력(Recognition Capability)을 제공하였다. 그러나 이러한 접근 방식은 복잡한 실제 환경(Real-World Environment)에서 발생하는 방대한 시각 정보(Visual Information)의 다양성을 수용하는 데 어려움을 겪었다.

이미지넷은 페이페이 리(Fei-Fei Li)와 공동 연구자들이 주도한 야심 찬 연구 프로젝트(Research Initiative)로 시작되었으며, 워드넷(WordNet)에서 파생된 의미론적 범주(Semantic Category)를 중심으로 구성된 대규모 시각 데이터베이스(Large-Scale Visual Database)를 구축하는 것을 목표로 하였다. 수백만 장의 이미지를 수집하고 주석을 부여함으로써 기계학습 알고리즘(Machine Learning Algorithm)을 개발하고 평가하기 위한 전례 없는 자원(Resource)을 제공하였다. 이를 통해 시각 인식(Visual Recognition)은 대규모 환경에서 체계적으로 연구할 수 있는 문제로 변화하였다.

이미지넷 대규모 시각 인식 경진대회(ImageNet Large Scale Visual Recognition Challenge, ILSVRC)는 표준화된 조건(Standardized Condition)에서 경쟁하는 컴퓨터 비전 시스템을 평가하기 위해 2010년에 도입되었다. 이미지 분류 작업(Image Classification Task)은 1,000개의 객체 범주(Object Category)에 분포된 약 120만 장의 학습 이미지(Training Image)를 포함하였다. 이러한 표준화된 벤치마크(Standardized Benchmark)는 연구자들이 일관된 데이터세트(Dataset), 평가 절차(Evaluation Procedure), 성능 지표(Performance Metric)를 사용하여 다양한 알고리즘을 비교할 수 있도록 하였다.

2012년 알렉스 크리제프스키(Alex Krizhevsky), 일리야 수츠케버(Ilya Sutskever), 제프리 힌턴(Geoffrey Hinton)은 대규모 학습 데이터(Large-Scale Training Data)와 GPU 가속(GPU Acceleration)을 활용하도록 설계된 심층 합성곱 신경망인 알렉스넷을 발표하였다. 이 아키텍처(Architecture)는 5개의 합성곱 계층(Convolutional Layer)과 3개의 완전 연결 계층(Fully Connected Layer)으로 구성되었으며, 약 6,000만 개의 학습 가능한 매개변수(Trainable Parameter)를 포함하였다. 이러한 계산 용량(Computational Capacity)은 시각 인식에 사용되었던 이전의 많은 신경망(Neural Network)을 크게 능가하였다.

알렉스넷은 2012년 이미지넷 경진대회(ImageNet Competition)에서 약 15.3%의 상위 5개 분류 오류율(Top-5 Classification Error Rate)을 달성하였으며, 이는 2위를 기록한 참가 모델의 약 26.2%와 비교되는 성과였다. 상위 5개 오류 지표(Top-5 Error Metric)는 올바른 객체 범주가 가장 높은 순위를 차지한 5개의 예측 결과(Prediction Result)에 포함되지 않는지를 측정한다. 이러한 10.9%포인트(Percentage Point)의 성능 향상은 딥러닝이 기존의 인식 방법(Recognition Method)을 능가할 수 있다는 강력한 실증적 증거(Empirical Evidence)를 제공하였다.

알렉스넷의 핵심 혁신(Fundamental Innovation) 중 하나는 원시 이미지 데이터(Raw Image Data)로부터 계층적 시각 표현(Hierarchical Visual Representation)을 직접 학습할 수 있는 능력이었다. 초기 합성곱 계층(Early Convolutional Layer)은 경계선(Edge), 색상(Color), 질감(Texture)과 같은 비교적 단순한 특성을 검출하였으며, 후속 계층(Subsequent Layer)은 이러한 특성을 결합하여 점차 복잡한 패턴(Complex Pattern)을 형성하였다. 이러한 자동 표현 학습(Automatic Representation Learning)은 수작업으로 설계된 특징 추출 알고리즘(Feature Extraction Algorithm)에 대한 의존성을 감소시켰다.

그래픽 처리 장치(Graphics Processing Unit, GPU)의 활용은 알렉스넷의 성공을 이끈 또 다른 결정적인 요소였다. 이러한 규모의 신경망을 학습시키기 위해서는 기존 프로세서(Conventional Processor)가 상대적으로 비효율적으로 처리하던 방대한 행렬 연산(Matrix Operation)과 합성곱 연산(Convolutional Calculation)이 필요하였다. 알렉스넷은 각각 3GB의 메모리(Memory)를 탑재한 두 개의 엔비디아 지포스 GTX 580(NVIDIA GeForce GTX 580) GPU를 활용함으로써 병렬 컴퓨팅 하드웨어(Parallel Computing Hardware)가 대규모 신경망 학습(Large-Scale Neural Network Training)을 실질적으로 구현할 수 있음을 입증하였다.

알렉스넷은 일반적으로 ReLU라고 알려진 정류 선형 유닛 활성화 함수(Rectified Linear Unit Activation Function)도 도입하였으며, 이는 기존의 포화형 활성화 함수(Saturating Activation Function)와 비교하여 학습 효율성(Training Efficiency)을 향상시켰다. ReLU는 양의 입력값(Positive Input Value)이 포화(Saturation)되지 않고 통과할 수 있도록 함으로써 역전파(Backpropagation) 과정에서 유용한 기울기 정보(Gradient Information)를 유지하는 데 도움을 주었다. 이러한 개선은 더욱 빠른 최적화(Optimization)를 가능하게 하였으며, 더욱 깊은 신경망 아키텍처(Deep Neural Network Architecture)의 실질적인 학습에 기여하였다.

규제화 기법(Regularization Technique)은 알렉스넷 내부의 과적합(Overfitting)을 제어하는 데 중요한 역할을 수행하였다. 드롭아웃(Dropout)은 학습 과정에서 선택된 뉴런(Neuron)을 무작위로 비활성화함으로써 특정 내부 표현(Internal Representation)에 대한 과도한 의존성을 감소시켰다. 데이터 증강(Data Augmentation)은 이미지 변환(Image Transformation)과 색상 조정(Color Adjustment)을 통해 추가적인 학습 데이터의 변형(Training Variation)을 생성하였다. 이러한 기술들은 신경망이 이전에 관찰하지 못했던 시각적 사례(Unseen Visual Example)를 인식하는 능력을 향상시켰다.

이미지넷의 순간이 지닌 중요성은 단일 경진대회의 결과를 넘어서는 것이었다. 이는 계산 규모(Computational Scale), 풍부한 학습 데이터(Abundant Training Data), 효과적인 최적화(Effective Optimization), 적절한 신경망 아키텍처(Neural Architecture)가 결합되어 상당한 성능 향상(Performance Improvement)을 만들어낼 수 있음을 입증하였다. 연구자들은 점차 복잡해지는 인식 규칙(Recognition Rule)을 수작업으로 구성하는 대신, 계산 학습(Computational Learning)을 통해 유용한 특징(Useful Feature)을 스스로 발견할 수 있는 시스템을 개발할 수 있게 되었다.

알렉스넷의 성공 이후 연구자들은 ZFNet, VGGNet, 구글넷(GoogLeNet), 레스넷(ResNet)을 포함하여 점차 정교해지는 합성곱 신경망 아키텍처(Convolutional Neural Network Architecture)를 발표하였다. 이러한 아키텍처는 개선된 특징 추출(Improved Feature Extraction), 더욱 깊은 신경망 깊이(Network Depth), 계산 효율성(Computational Efficiency), 더욱 안정적인 최적화(Stable Optimization)를 연구하였다. 이러한 연속적인 성과는 심층 신경망(Deep Neural Network)의 중요성을 강화하였으며, 컴퓨터 비전 연구(Computer Vision Research) 전반에 걸쳐 새로운 성능 기대 수준(Performance Expectation)을 확립하였다.

이미지넷의 영향은 대규모 시각 데이터세트(Large-Scale Visual Dataset)에서 사전 학습된 신경망(Pretrained Neural Network)을 특화된 응용 분야에 적응시킬 수 있는 전이 학습(Transfer Learning)으로도 확장되었다. 학습된 표현(Learned Representation)은 의료 영상(Medical Imaging), 산업 검사(Industrial Inspection), 자율주행(Autonomous Driving), 농업 모니터링(Agricultural Monitoring), 로봇 인지(Robotic Perception)를 위한 중요한 자원이 되었다. 이러한 접근 방식은 개별 응용 분야(Application)에 필요한 특화 학습 데이터(Specialized Training Data)와 계산 자원(Computational Resource)의 양을 감소시켰다.

그럼에도 불구하고 이미지넷은 벤치마크 중심 인공지능(Benchmark-Driven Artificial Intelligence)의 중요한 한계도 드러냈다. 높은 분류 정확도(Classification Accuracy)가 반드시 인과적 이해(Causal Understanding), 환경 변화에 대한 강건성(Robustness), 익숙하지 않은 객체에 대한 신뢰할 수 있는 인식(Reliable Recognition)을 입증하는 것은 아니다. 데이터세트 편향(Dataset Bias), 주석 오류(Annotation Error), 분포 변화(Distribution Shift), 적대적 취약성(Adversarial Vulnerability)은 여전히 중요한 문제로 남아 있으며, 이는 벤치마크 성능(Benchmark Performance)과 신뢰할 수 있는 실제 환경 지능(Dependable Real-World Intelligence) 사이의 차이를 강조한다.

궁극적으로 이미지넷의 순간은 데이터(Data), 계산(Computation), 신경망 아키텍처의 조화로운 확장(Coordinated Expansion)을 통해 인공지능의 능력(AI Capability)을 향상시킬 수 있는 새로운 기술적 패러다임(Technological Paradigm)을 확립하였다. 이러한 영향은 컴퓨터 비전을 넘어 음성 인식(Speech Recognition), 자연어 처리(Natural Language Processing, NLP), 생성형 지능(Generative Intelligence), 로보틱스(Robotics)로 확장되었으며, 이후 대규모 기반 모델(Large-Scale Foundation Model)이 등장할 수 있는 중요한 기술적 기반(Technological Foundation)을 확립하였다.

## 07.03 GPU Computing

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

그래픽 처리 장치 컴퓨팅(Graphics Processing Unit Computing, GPU Computing)은 대규모 신경망 학습(Large-Scale Neural Network Training)을 계산적으로 실현 가능하게 함으로써 딥러닝 혁명(Deep Learning Revolution)의 결정적인 기술적 기반(Technological Foundation)이 되었다. 원래 컴퓨터 그래픽(Computer Graphics)과 이미지 렌더링(Image Rendering)을 가속하기 위해 개발된 GPU는 강력한 범용 병렬 컴퓨팅 플랫폼(General-Purpose Parallel Computing Platform)으로 발전하였다. 이러한 아키텍처 특성(Architectural Characteristic)은 인공 신경망(Artificial Neural Network)의 기반이 되는 수학적 연산(Mathematical Operation)에 특히 적합한 것으로 입증되었다.

전통적인 중앙 처리 장치(Central Processing Unit, CPU)는 정교한 제어 메커니즘(Control Mechanism), 광범위한 캐싱(Caching), 상대적으로 강력한 개별 처리 코어(Processing Core)를 활용하여 다양한 계산 작업(Computational Task)을 수행하도록 설계되었다. CPU는 순차적 연산(Sequential Operation)과 범용 응용 프로그램(General-Purpose Application)에서 뛰어난 성능을 제공하지만, 딥러닝(Deep Learning)은 방대한 양의 반복적인 수치 계산(Numerical Calculation)을 필요로 한다. GPU 아키텍처(GPU Architecture)는 광범위한 병렬 처리 능력(Parallel Processing Capability)을 통해 이러한 요구사항을 충족한다.

GPU 컴퓨팅의 근본적인 장점은 대량의 유사한 연산을 동시에 수행할 수 있는 능력에 있다. 신경망(Neural Network)은 행렬 곱셈(Matrix Multiplication), 벡터 연산(Vector Operation), 텐서 변환(Tensor Transformation), 합성곱 연산(Convolutional Calculation)에 크게 의존한다. 이러한 연산은 다수의 독립적 또는 부분적으로 독립적인 계산 작업으로 분해될 수 있으며, 이를 통해 GPU는 적합한 작업 부하(Workload)에서 기존 프로세서(Conventional Processor)보다 훨씬 높은 처리량(Throughput)을 달성할 수 있다.

신경망 학습(Neural Network Training) 과정에서 순전파(Forward Propagation)는 예측값(Prediction)을 생성하며, 역전파(Backpropagation)는 학습 가능한 매개변수(Trainable Parameter)와 관련된 기울기(Gradient)를 계산한다. 두 과정 모두 여러 신경망 계층(Network Layer)에 걸쳐 광범위한 수치 계산을 필요로 한다. GPU는 다수의 처리 유닛(Processing Unit)에 계산을 분산함으로써 이러한 연산을 가속하고, 학습 시간(Training Time)을 단축하며, 연구자들이 이전에는 계산적으로 실현하기 어려웠던 아키텍처를 연구할 수 있도록 한다.

일반적으로 GPGPU라고 알려진 그래픽 처리 장치 기반 범용 컴퓨팅(General-Purpose Computing on Graphics Processing Units)의 등장은 GPU의 활용 범위를 기존 그래픽 처리(Graphics Processing) 영역 이상으로 확장하였다. 엔비디아(NVIDIA)는 2006년 CUDA를 발표하여 개발자들이 GPU의 계산 자원(Computational Resource)에 직접 접근할 수 있는 프로그래밍 플랫폼(Programming Platform)을 제공하였다. 이러한 발전은 연구자들이 프로그래밍 가능한 병렬 하드웨어(Programmable Parallel Hardware)를 활용하여 과학적 시뮬레이션(Scientific Simulation), 수치 알고리즘(Numerical Algorithm), 기계학습 작업 부하(Machine Learning Workload)를 구현할 수 있도록 하였다.

GPU 컴퓨팅의 중요성은 2012년 이미지넷 경진대회(ImageNet Competition)에서 특히 뚜렷하게 나타났다. 알렉스넷(AlexNet)은 두 개의 엔비디아 지포스 GTX 580(NVIDIA GeForce GTX 580) GPU를 활용하여 심층 합성곱 신경망(Deep Convolutional Neural Network)이 전례 없는 이미지 분류 성능(Image Classification Performance)을 달성할 수 있음을 입증하였다. 이러한 성과는 가속 컴퓨팅(Accelerated Computing)을 딥러닝의 실용적인 기반으로 확립하였으며, 인공지능 연구 공동체(Artificial Intelligence Research Community) 전반에 걸쳐 GPU의 광범위한 채택을 촉진하였다.

현대 GPU(Modern GPU)는 행렬 및 텐서 연산(Matrix and Tensor Operation)을 위해 특별히 설계된 특화 계산 유닛(Specialized Computational Unit)을 포함한다. 엔비디아는 2017년 볼타 아키텍처(Volta Architecture)를 통해 텐서 코어(Tensor Core)를 도입하였으며, 전용 하드웨어(Dedicated Hardware)를 활용하여 행렬 곱셈을 크게 가속하였다. 이후 반도체 산업(Semiconductor Industry) 전반에서 유사한 가속기 아키텍처(Accelerator Architecture)가 등장하였으며, 이는 현대 컴퓨팅 인프라(Modern Computing Infrastructure)에서 인공지능 작업 부하(AI Workload)의 중요성이 증가하고 있음을 반영한다.

수치 정밀도(Numerical Precision)는 GPU 컴퓨팅의 또 다른 중요한 측면을 나타낸다. 전통적인 과학적 응용 분야(Scientific Application)는 높은 정밀도의 부동소수점 계산(High-Precision Floating-Point Calculation)을 요구하는 경우가 많지만, 많은 신경망 연산은 낮은 수치 정밀도(Reduced Numerical Precision)에서도 수행될 수 있다. 혼합 정밀도 학습(Mixed-Precision Training)은 FP32, FP16, BF16과 같은 수치 형식(Numerical Format)을 결합하여 효과적인 학습에 필요한 충분한 수치적 안정성(Numerical Stability)을 유지하면서 계산 처리량(Computational Throughput)을 향상시키고 메모리 사용량(Memory Consumption)을 감소시킨다.

GPU 메모리 용량(GPU Memory Capacity)과 대역폭(Bandwidth)은 딥러닝 성능(Deep Learning Performance)에 상당한 영향을 미친다. 신경망 학습은 모델 매개변수(Model Parameter), 중간 활성화 값(Intermediate Activation), 기울기, 최적화 알고리즘 상태(Optimizer State)를 저장하기 위한 공간을 필요로 한다. 고대역폭 메모리(High Bandwidth Memory, HBM)는 대량의 수치 정보(Numerical Information)에 대한 빠른 접근을 제공하여 데이터 이동 병목현상(Data Movement Bottleneck)을 감소시킨다. 따라서 계산 처리량만으로는 인공지능 가속기(AI Accelerator)의 실질적인 성능(Practical Performance)을 충분히 설명할 수 없다.

신경망의 규모가 증가함에 따라 단일 GPU는 많은 고급 학습 작업 부하(Advanced Training Workload)를 처리하기에 충분하지 않게 되었다. 다중 GPU 컴퓨팅(Multi-GPU Computing)은 데이터 병렬화(Data Parallelism), 텐서 병렬화(Tensor Parallelism), 파이프라인 병렬화(Pipeline Parallelism)와 같은 분산 학습 전략(Distributed Training Strategy)을 도입하였다. NVLink와 인피니밴드(InfiniBand)를 포함한 고속 상호 연결 기술(High-Speed Interconnect Technology)은 계산 장치(Computational Device) 사이의 통신을 원활하게 하여 대규모 모델(Large-Scale Model)과 데이터세트(Dataset)가 상호 연결된 컴퓨팅 시스템(Interconnected Computing System) 전반에서 처리될 수 있도록 한다.

딥러닝 프레임워크(Deep Learning Framework)는 병렬 프로그래밍(Parallel Programming)과 관련된 많은 복잡성을 추상화(Abstraction)함으로써 GPU의 채택을 더욱 가속하였다. 파이토치(PyTorch), 텐서플로(TensorFlow), 잭스(JAX)는 가속 하드웨어(Accelerated Hardware)에서 텐서 연산, 자동 미분(Automatic Differentiation), 최적화 알고리즘(Optimization Algorithm)을 실행하기 위한 메커니즘을 제공한다. cuBLAS와 cuDNN과 같은 특화 계산 라이브러리(Specialized Computational Library)는 행렬 곱셈과 신경망 기본 연산(Neural Network Primitive)의 최적화된 구현(Optimized Implementation)을 통해 연산 효율성(Operational Efficiency)을 향상시킨다.

GPU 컴퓨팅은 인공지능 추론(Artificial Intelligence Inference) 또한 근본적으로 변화시켰지만, 추론 요구사항(Inference Requirement)은 학습 요구사항(Training Requirement)과 다르다. 학습은 기울기 계산(Gradient Computation)과 매개변수 갱신(Parameter Update)을 중심으로 수행되는 반면, 추론은 이미 확립된 모델 매개변수를 사용하여 예측값을 생성하는 데 중점을 둔다. 배치 처리(Batch Processing), 양자화(Quantization), 최적화된 실행 엔진(Optimized Execution Engine), 효율적인 메모리 관리(Efficient Memory Management)는 GPU가 클라우드 인프라(Cloud Infrastructure)와 엣지 컴퓨팅 환경(Edge Computing Environment) 전반에서 높은 처리 성능을 요구하는 추론 작업 부하(Inference Workload)를 지원할 수 있도록 한다.

GPU 컴퓨팅의 경제적 영향(Economic Consequence)은 계산 속도(Computational Speed)의 향상을 넘어선다. 가속 학습(Accelerated Training)은 실험 소요 시간(Experimental Turnaround Time)을 단축함으로써 연구자들이 더욱 다양한 아키텍처 구성(Architectural Configuration)과 최적화 전략(Optimization Strategy)을 평가할 수 있도록 한다. 그러나 대규모 GPU 인프라(Large-Scale GPU Infrastructure)는 상당한 자본 지출(Capital Expenditure, CAPEX), 전력 소비(Electricity Consumption), 냉각 요구사항(Cooling Requirement), 운영 복잡성(Operational Complexity)을 수반한다. 따라서 효과적인 자원 활용(Resource Utilization)은 인공지능 시스템 공학(AI System Engineering)에서 필수적인 고려사항이 된다.

이러한 장점에도 불구하고 GPU가 모든 인공지능 작업 부하에 대해 보편적으로 최적의 선택인 것은 아니다. 순차적 의존성(Sequential Dependency), 불규칙한 메모리 접근(Irregular Memory Access), 통신 오버헤드(Communication Overhead), 제한된 병렬성(Limited Parallelism)은 계산 효율성(Computational Efficiency)을 감소시킬 수 있다. 텐서 처리 장치(Tensor Processing Unit, TPU), 신경망 처리 장치(Neural Processing Unit, NPU), 주문형 집적 회로(Application-Specific Integrated Circuit, ASIC)를 포함한 대안적 아키텍처(Alternative Architecture)는 특화된 설계(Specialized Design)와 서로 다른 성능(Performance), 전력(Power), 비용(Cost) 사이의 절충 관계(Trade-Off)를 통해 특정 계산 요구사항(Computational Requirement)을 충족한다.

궁극적으로 GPU 컴퓨팅은 딥러닝을 계산 자원에 의해 제한된 연구 분야(Computationally Constrained Research Discipline)에서 확장 가능한 기술 생태계(Scalable Technological Ecosystem)로 변화시켰다. GPU 컴퓨팅과 대규모 데이터세트, 역전파, 분산 최적화(Distributed Optimization), 고도화된 신경망 아키텍처(Advanced Neural Architecture)의 통합은 점차 높은 능력을 갖추는 인공지능에 필요한 인프라(Infrastructure)를 확립하였다. 이러한 기술적 융합(Technological Convergence)은 이후 심층 신경망의 규모 확장(Deep Network Scaling), 트랜스포머 아키텍처(Transformer Architecture), 기반 모델(Foundation Model), 현대 생성형 지능(Modern Generative Intelligence)의 발전을 가능하게 하였다.

## 07.04 Deep Network Scaling

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

심층 신경망 규모 확장(Deep Network Scaling)은 인공지능 능력(Artificial Intelligence Capability)을 향상시키기 위해 신경망 용량(Neural Network Capacity), 학습 데이터(Training Data), 계산 자원(Computational Resource)을 체계적으로 확장하는 것을 의미한다. 기능이 주로 명시적으로 프로그래밍된 명령어(Explicitly Programmed Instruction)에 의존하는 기존 소프트웨어 시스템(Conventional Software System)과 달리, 심층 신경망(Deep Neural Network)은 더욱 큰 계산 아키텍처(Computational Architecture)와 광범위한 학습 과정(Learning Process)을 통해 점차 정교한 표현(Sophisticated Representation)을 획득할 수 있다.

심층 신경망 규모 확장의 근본적인 측면 중 하나는 신경망 깊이(Network Depth)이며, 이는 신경망 아키텍처(Neural Architecture) 내부에 존재하는 연속적인 계산 계층(Computational Layer)의 수를 의미한다. 더욱 깊은 신경망은 단순한 특징(Feature)을 결합하여 점차 추상적인 개념(Abstract Concept)으로 발전시키는 계층적 표현(Hierarchical Representation)을 구성할 수 있다. 이러한 합성적 구조(Compositional Structure)는 유사한 매개변수 수(Parameter Count)를 가진 많은 얕은 아키텍처(Shallow Architecture)보다 복잡한 관계(Complex Relationship)를 더욱 효율적으로 모델링할 수 있도록 한다.

신경망 너비(Network Width)는 규모 확장의 또 다른 중요한 측면으로, 개별 계층(Individual Layer) 내부에 존재하는 계산 유닛(Computational Unit) 또는 특징 채널(Feature Channel)의 수를 의미한다. 신경망 너비를 증가시키면 모델은 더욱 다양한 패턴(Pattern)과 관계(Relationship)를 동시에 포착할 수 있다. 그러나 지나치게 넓은 신경망은 매개변수 수, 메모리 요구사항(Memory Requirement), 계산 비용(Computational Cost)을 증가시키므로, 효율적인 신경망 개발(Neural Network Development)을 위해서는 아키텍처 균형(Architectural Balance)이 필수적이다.

초기 심층 신경망은 깊이가 증가함에 따라 상당한 최적화 문제(Optimization Difficulty)에 직면하였다. 기울기 소실(Vanishing Gradient), 기울기 폭발(Exploding Gradient), 학습 성능 저하(Degradation of Training Performance)는 매우 깊은 아키텍처의 실질적인 구축을 제한하였다. 활성화 함수(Activation Function), 가중치 초기화(Weight Initialization), 정규화 기법(Normalization Technique), 최적화 알고리즘(Optimization Algorithm)의 개선은 이러한 한계를 점진적으로 감소시켰으며, 연구자들이 훨씬 더 큰 신경망을 탐구할 수 있도록 하였다.

2015년 잔차 신경망(Residual Network, ResNet)의 도입은 심층 신경망 규모 확장에서 중요한 기술적 돌파구(Technological Breakthrough)를 의미하였다. 잔차 연결(Residual Connection)은 정보와 기울기(Gradient)가 특정 계산 계층을 우회하는 지름길 경로(Shortcut Pathway)를 통해 전파될 수 있도록 한다. 이러한 아키텍처 혁신(Architectural Innovation)은 최적화의 어려움을 감소시키고 수백 개의 계층을 포함하는 신경망의 성공적인 학습을 가능하게 함으로써, 신경망 깊이의 증가가 의미 있는 성능 향상(Performance Improvement)을 가져올 수 있음을 입증하였다.

신경망의 규모 확장은 그에 상응하는 학습 데이터의 증가도 필요로 한다. 더욱 큰 모델은 높은 표현 용량(Representational Capacity)을 갖지만, 불충분하거나 반복적인 학습 데이터는 암기(Memorization)와 과적합(Overfitting)을 초래할 수 있다. 다양하고 대표성이 있으며 높은 품질을 갖춘 데이터세트(Dataset)는 효과적인 일반화(Effective Generalization)에 필요한 통계적 정보(Statistical Information)를 제공한다. 따라서 데이터 품질(Data Quality)과 데이터 포괄 범위(Data Coverage)는 학습 사례(Training Example)의 절대적인 수량만큼 중요하다.

신경망 아키텍처가 수백만 개에서 수십억 개의 학습 가능한 매개변수(Trainable Parameter)로 확장됨에 따라 계산 규모 확장(Computational Scaling)의 중요성도 점차 증가하였다. 그래픽 처리 장치(Graphics Processing Unit, GPU), 특화 인공지능 가속기(Specialized AI Accelerator), 고대역폭 메모리(High-Bandwidth Memory, HBM), 분산 컴퓨팅 인프라(Distributed Computing Infrastructure)는 연구자들이 개별 하드웨어의 한계(Hardware Limitation)를 극복할 수 있도록 하였다. 이러한 발전은 신경망 학습(Neural Network Training)을 여러 계산 자원의 조화로운 활용이 필요한 대규모 공학적 문제(Large-Scale Engineering Problem)로 변화시켰다.

경험적 규모 확장 법칙(Empirical Scaling Law)은 모델 크기(Model Size), 데이터세트 크기(Dataset Size), 학습 계산량(Training Computation)이 증가함에 따라 신경망 성능(Neural Network Performance)이 예측 가능한 방식으로 향상되는 경우가 많다는 관찰에서 등장하였다. 특정 실험 조건(Experimental Condition)에서 이러한 변수들과 예측 손실(Prediction Loss) 사이의 관계는 근사적인 멱법칙(Power Law)을 따르는 경우가 많다. 이러한 관찰은 연구자들이 잠재적인 성능 향상을 추정하고 계산 자원 투자(Computational Investment)를 더욱 체계적으로 계획할 수 있도록 한다.

그러나 학습 데이터나 계산량을 적절하게 확장하지 않고 모델 크기만 증가시키는 것이 반드시 최적의 결과(Optimal Result)를 만들어내는 것은 아니다. 계산 최적 규모 확장(Compute-Optimal Scaling)은 사용 가능한 계산 자원을 모델 매개변수(Model Parameter)와 학습 토큰(Training Token) 또는 학습 사례 사이에 어떻게 배분해야 하는지를 연구한다. 이러한 접근 방식은 무분별하게 더 큰 모델을 구축하는 대신 균형 잡힌 자원 배분(Balanced Resource Allocation)을 강조함으로써 학습 효율성(Training Efficiency)과 경제적 실현 가능성(Economic Feasibility)을 모두 향상시킨다.

분산 학습(Distributed Training)은 개별 컴퓨팅 장치(Computing Device)의 용량을 초과하는 신경망 규모 확장을 위한 운영적 기반(Operational Foundation)을 제공한다. 데이터 병렬화(Data Parallelism)는 학습 사례를 여러 프로세서에 분산하며, 텐서 병렬화(Tensor Parallelism)는 수학적 연산(Mathematical Operation)을 분할하고, 파이프라인 병렬화(Pipeline Parallelism)는 연속적인 신경망 계층을 여러 장치에 분산한다. 이러한 전략들을 결합하면 대규모 학습(Large-Scale Training)이 가능해지지만, 동시에 통신(Communication)과 동기화(Synchronization) 관련 문제도 발생한다.

신경망의 규모가 확장됨에 따라 메모리 최적화(Memory Optimization)는 점차 중요한 요소가 된다. 모델 매개변수, 기울기, 중간 활성화 값(Intermediate Activation), 최적화 알고리즘 상태(Optimizer State)는 학습 과정에서 상당한 메모리를 소비한다. 혼합 정밀도 연산(Mixed-Precision Computation), 활성화 체크포인팅(Activation Checkpointing), 매개변수 샤딩(Parameter Sharding), 효율적인 최적화 기법(Efficient Optimization Technique)은 이러한 메모리 요구사항을 감소시켜 더욱 큰 아키텍처가 실질적인 하드웨어 및 인프라 제약조건(Hardware and Infrastructure Constraint) 내에서 동작할 수 있도록 한다.

트랜스포머 아키텍처(Transformer Architecture)의 발전은 심층 신경망 규모 확장의 가능성을 크게 확대하였다. 어텐션 메커니즘(Attention Mechanism)은 입력 시퀀스(Input Sequence) 전반에 걸친 관계를 유연하게 모델링할 수 있도록 하였으며, 병렬 처리(Parallel Processing)는 기존의 많은 순환 신경망 아키텍처(Recurrent Neural Network Architecture)와 비교하여 학습 효율성을 향상시켰다. 그럼에도 불구하고 기존 어텐션(Conventional Attention)은 시퀀스 길이(Sequence Length)가 증가함에 따라 상당한 계산 비용과 메모리 비용(Memory Cost)을 발생시키므로 지속적인 아키텍처 혁신을 촉진한다.

대규모 신경망(Large-Scale Neural Network)은 모델 용량(Model Capacity)과 학습 자원(Training Resource)이 증가함에 따라 더욱 뚜렷하게 나타나는 능력을 보여주기도 한다. 이러한 능력에는 향상된 문맥 이해(Contextual Understanding), 소수 예제 학습(Few-Shot Learning), 교차 도메인 적응(Cross-Domain Adaptation), 복잡한 패턴 인식(Complex Pattern Recognition) 등이 포함될 수 있다. 그러나 관찰되는 창발적 능력(Emergent Ability)은 평가 방법(Evaluation Method)과 성능 임계값(Performance Threshold)에 의존할 수 있으며, 규모의 증가가 신뢰할 수 있는 추론(Reliable Reasoning)이나 진정한 이해(Genuine Understanding)를 자동으로 보장하는 것은 아니다.

심층 신경망 규모 확장은 상당한 경제적, 환경적, 운영적 과제(Economic, Environmental, and Operational Challenge)도 수반한다. 더욱 큰 모델은 상당한 전력(Electricity), 냉각 용량(Cooling Capacity), 반도체 자원(Semiconductor Resource), 재정적 투자(Financial Investment)를 필요로 한다. 성능 향상의 한계효용 감소(Diminishing Performance Return)는 추가적인 규모 확장의 이점을 감소시킬 수 있다. 따라서 효율적인 아키텍처(Efficient Architecture), 희소 연산(Sparse Computation), 지식 증류(Knowledge Distillation), 모델 압축(Model Compression)은 모델의 능력과 자원 소비(Resource Consumption) 사이의 관계를 개선함으로써 기존 규모 확장 방식을 보완한다.

규모가 확장된 신경망(Scaled Neural Network)의 효과는 궁극적으로 기존 벤치마크 정확도(Benchmark Accuracy)를 넘어서는 기준을 통해 평가되어야 한다. 강건성(Robustness), 사실적 신뢰성(Factual Reliability), 불확실성 추정(Uncertainty Estimation), 데이터 분포에 대한 일반화(Distributional Generalization), 운영 안전성(Operational Safety)은 여전히 필수적인 요구사항이다. 더욱 큰 모델은 학습 데이터의 편향(Training Bias)을 재현하거나 잘못된 출력(Incorrect Output)을 생성하고 의도하지 않은 통계적 상관관계(Unintended Statistical Correlation)를 활용할 수 있다. 따라서 규모 확장은 엄격한 검증(Rigorous Validation)과 책임 있는 시스템 공학(Responsible System Engineering)을 수반해야 한다.

궁극적으로 심층 신경망 규모 확장은 특화 신경망(Specialized Neural Network)에서 범용 기반 모델(General-Purpose Foundation Model)로 발전하기 위한 기술적 경로(Technological Pathway)를 확립하였다. 이러한 성공은 아키텍처 용량(Architectural Capacity), 학습 데이터, 계산 인프라(Computational Infrastructure), 최적화 효율성(Optimization Efficiency)의 조화로운 확장(Coordinated Expansion)에서 비롯되었다. 이러한 패러다임(Paradigm)은 인공지능 개발(Artificial Intelligence Development) 방식을 근본적으로 변화시켰으며, 대규모 언어 모델(Large Language Model, LLM), 다중 모달 지능(Multimodal Intelligence), 고도화된 자율 시스템(Advanced Autonomous System)의 발전을 위한 기반을 확립하였다.

## 07.05 Foundation Models

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

기반 모델(Foundation Model)은 딥러닝(Deep Learning), 대규모 데이터세트(Large-Scale Dataset), 가속 컴퓨팅(Accelerated Computing), 점차 정교해지는 신경망 아키텍처(Neural Architecture)의 융합에서 등장한 인공지능 개발(Artificial Intelligence Development)의 근본적인 변화를 나타낸다. 개별 작업(Individual Task)을 수행하도록 설계된 기존 기계학습 모델(Conventional Machine Learning Model)과 달리, 기반 모델은 다양한 후속 응용 분야(Downstream Application)에 적응할 수 있는 범용적인 표현(General-Purpose Representation)을 획득한다.

기반 모델의 개념은 2021년 스탠퍼드대학교(Stanford University)의 연구자들에 의해 공식적으로 정립되었지만, 그 기술적 기원(Technological Origin)은 이전의 표현 학습(Representation Learning)과 전이 학습(Transfer Learning)의 발전까지 거슬러 올라간다. 이 용어는 광범위하게 사전 학습된 모델(Broadly Pretrained Model)이 재사용 가능한 기술적 기반(Reusable Technological Foundation)으로서의 역할을 수행하며, 이를 바탕으로 특화 인공지능 시스템(Specialized AI System)을 구축하고 적응시키며 지속적으로 개선할 수 있다는 점을 강조한다.

전통적인 딥러닝 시스템(Traditional Deep Learning System)은 일반적으로 서로 다른 응용 분야를 위해 개별적인 학습 과정(Separate Training Process)을 필요로 하였다. 이미지 분류 모델(Image Classification Model), 음성 인식 시스템(Speech Recognition System), 언어 번역 모델(Language Translation Model)은 일반적으로 서로 다른 데이터세트(Dataset)와 학습 목표(Learning Objective)를 사용하여 개발되었다. 기반 모델은 학습 과정의 상당 부분을 여러 응용 분야에서 공유할 수 있는 새로운 패러다임(Paradigm)을 도입함으로써 중복적인 개발 노력(Redundant Development Effort)을 감소시켰다.

대규모 사전 학습(Large-Scale Pretraining)은 기반 모델을 구성하는 핵심 메커니즘(Core Mechanism)이다. 사전 학습 과정에서 신경망(Neural Network)은 방대한 양의 텍스트(Text), 이미지(Image), 오디오(Audio), 비디오(Video), 기타 정보를 처리하여 통계적 관계(Statistical Relationship)와 재사용 가능한 내부 표현(Reusable Internal Representation)을 발견한다. 좁게 정의된 특정 작업에만 집중하는 대신, 사전 학습은 후속 특화 과정(Subsequent Specialization)을 지원하는 광범위한 계산적 기반(Computational Foundation)을 확립한다.

자기 지도 학습(Self-Supervised Learning)은 수작업으로 주석이 부여된 데이터세트(Manually Annotated Dataset)에 대한 의존성을 감소시키므로 기반 모델 개발(Foundation Model Development)에서 특히 중요한 역할을 수행한다. 학습 목표는 사용 가능한 데이터로부터 직접 구성되며, 이를 통해 모델은 누락된 정보(Missing Information)를 예측하거나 손상된 입력(Corrupted Input)을 복원하고 후속 시퀀스 요소(Subsequent Sequence Element)를 추정할 수 있다. 이러한 접근 방식은 별도의 레이블이 부여되지 않은 방대한 디지털 정보(Unlabeled Digital Information)를 효과적으로 활용할 수 있도록 한다.

트랜스포머 아키텍처(Transformer Architecture)는 복잡한 시퀀스(Complex Sequence) 내부의 관계를 처리하기 위한 확장 가능한 메커니즘(Scalable Mechanism)을 제공함으로써 기반 모델의 발전을 크게 가속하였다. 어텐션 메커니즘(Attention Mechanism)은 모델이 입력 요소(Input Element) 전반에서 관련 문맥 정보(Contextual Information)를 식별할 수 있도록 하며, 병렬 연산(Parallel Computation)은 학습 효율성(Training Efficiency)을 향상시킨다. 이러한 아키텍처 특성(Architectural Characteristic)은 점차 대규모화되는 언어 모델(Language Model)과 다중 모달 모델(Multimodal Model)의 등장을 지원하였다.

대규모 언어 모델(Large Language Model, LLM)은 기반 모델의 가장 영향력 있는 유형 중 하나이다. 광범위한 언어 사전 학습(Language Pretraining)을 통해 이러한 시스템은 언어 구조(Linguistic Structure), 의미론적 관계(Semantic Relationship), 문맥적 의존성(Contextual Dependency), 학습 문서(Training Document)에 포함된 정보에 대한 통계적 표현(Statistical Representation)을 획득한다. 이러한 표현은 번역(Translation), 요약(Summarization), 질의응답(Question Answering), 프로그래밍 지원(Programming Assistance), 콘텐츠 생성(Content Generation)을 포함한 다양한 응용 분야를 지원한다.

기반 모델의 적용 범위는 자연어 처리(Natural Language Processing, NLP)를 넘어 컴퓨터 비전(Computer Vision), 음성 인식(Speech Recognition), 과학 컴퓨팅(Scientific Computing), 로보틱스(Robotics)로 확장된다. 시각 기반 모델(Vision Foundation Model)은 재사용 가능한 시각적 표현(Reusable Visual Representation)을 학습하며, 다중 모달 기반 모델(Multimodal Foundation Model)은 서로 다른 감각적 및 정보적 모달리티(Sensory and Informational Modality)의 정보를 통합한다. 이러한 통합(Integration)은 시스템이 언어(Language), 이미지, 오디오, 비디오, 기타 구조화된 정보(Structured Information) 또는 비구조화된 정보(Unstructured Information) 사이의 관계를 확립할 수 있도록 한다.

적응 메커니즘(Adaptation Mechanism)은 기반 모델을 기존의 작업 특화 신경망(Task-Specific Neural Network)과 구별하는 중요한 요소이다. 미세 조정(Fine-Tuning)은 특화 데이터세트(Specialized Dataset)를 사용하여 사전 학습된 매개변수(Pretrained Parameter)를 수정하는 반면, 매개변수 효율적 방법(Parameter-Efficient Method)은 선택된 매개변수만 갱신하거나 소규모 학습 가능 구성 요소(Trainable Component)를 도입한다. 프롬프팅(Prompting)과 문맥 내 학습(In-Context Learning)은 모델 매개변수를 직접 수정하지 않고도 작업 적응(Task Adaptation)을 가능하게 하여 응용 프로그램 개발(Application Development)에 추가적인 유연성(Flexibility)을 제공한다.

기반 모델의 효과는 경험적 규모 확장 법칙(Empirical Scaling Law)과 밀접하게 관련되어 있다. 모델 용량(Model Capacity), 학습 데이터(Training Data), 계산 자원(Computational Resource)을 증가시키고 이러한 요소들이 적절한 균형을 이루도록 하면 예측 성능(Predictive Performance)이 향상되는 경우가 많다. 그러나 성공적인 규모 확장(Successful Scaling)은 단순히 매개변수 수(Parameter Count)나 계산 자원 지출(Computational Expenditure)에만 의존하는 것이 아니라 아키텍처 효율성(Architectural Efficiency), 데이터 품질(Data Quality), 최적화 안정성(Optimization Stability), 적절한 학습 목표에도 의존한다.

기반 모델은 대규모 사전 학습과 배포(Deployment)를 지원하기 위해 정교한 컴퓨팅 인프라(Computational Infrastructure)를 필요로 한다. 분산 컴퓨팅(Distributed Computing), 고성능 그래픽 처리 장치(High-Performance Graphics Processing Unit, GPU), 특화 가속기(Specialized Accelerator), 고대역폭 메모리(High-Bandwidth Memory, HBM), 효율적인 통신 네트워크(Efficient Communication Network)는 필수적인 자원을 제공한다. 데이터 공학(Data Engineering), 체크포인트 관리(Checkpoint Management), 장애 허용성(Fault Tolerance), 추론 최적화(Inference Optimization)는 대규모 기반 모델 생태계(Large-Scale Foundation Model Ecosystem)의 실질적인 운영에 추가적으로 기여한다.

기반 모델의 경제적 중요성(Economic Significance)은 사전 학습 비용(Pretraining Cost)을 다양한 후속 응용 분야에 분산할 수 있는 능력에서 비롯된다. 조직은 각각의 인공지능 능력(Artificial Intelligence Capability)을 독립적으로 개발하는 대신 기존 모델을 적응시켜 활용할 수 있다. 그럼에도 불구하고 상당한 인프라 비용(Infrastructure Cost), 라이선스 제한(Licensing Restriction), 계산 요구사항(Computational Requirement), 모델 제공업체(Model Provider)에 대한 의존성(Dependency)은 새로운 경제적 및 운영적 과제(Economic and Operational Challenge)를 발생시킨다.

기반 모델은 체화 인공지능(Embodied Artificial Intelligence)으로 발전하기 위한 중요한 기술적 경로(Technological Pathway)도 제공한다. 시각적 관측(Visual Observation), 언어 명령(Language Instruction), 센서 측정값(Sensor Measurement), 로봇 행동 시퀀스(Robotic Action Sequence)를 기반으로 학습된 모델은 인지(Perception), 작업 해석(Task Interpretation), 행동 생성(Action Generation)을 지원할 수 있다. 그러나 물리적 환경에서의 배포(Physical Deployment)를 위해서는 환경 상호작용(Environmental Interaction), 실시간 제어(Real-Time Control), 안전 보증(Safety Assurance), 물리적 제약조건(Physical Constraint)에 대한 신뢰할 수 있는 적응(Reliable Adaptation)을 위한 추가적인 메커니즘이 필요하다.

기반 모델은 높은 범용성(Versatility)에도 불구하고 여전히 상당한 한계(Limitation)를 갖는다. 광범위한 사전 학습이 인과적 이해(Causal Understanding), 사실적 정확성(Factual Accuracy), 신뢰할 수 있는 추론(Reliable Reasoning), 익숙하지 않은 환경(Unfamiliar Environment) 전반에서의 일관된 일반화(Consistent Generalization)를 자동으로 만들어내는 것은 아니다. 모델은 학습 데이터의 편향(Training Bias)을 재현하거나 근거가 부족한 정보(Unsupported Information)를 생성하고 예측하기 어려운 행동(Unpredictable Behavior)을 나타낼 수 있다. 따라서 독립적인 평가(Independent Evaluation), 정렬(Alignment), 불확실성 관리(Uncertainty Management), 적절한 안전장치(Safeguard)는 여전히 필수적이다.

기반 모델은 범용 학습(General-Purpose Learning)과 응용 분야별 적응(Application-Specific Adaptation)을 분리함으로써 인공지능 개발 생애주기(AI Development Lifecycle)를 근본적으로 재구성하였다. 기반 모델의 등장은 계산적으로 획득된 지식(Computational Knowledge)과 학습된 표현(Learned Representation)이 다양한 기술 영역(Technological Domain)을 지원할 수 있는 재사용 가능한 지능 인프라(Reusable Intelligence Infrastructure)를 확립하였다. 이러한 패러다임은 공유 모델 저장소(Shared Model Repository), 표준화된 인터페이스(Standardized Interface), 특화 배포 프레임워크(Specialized Deployment Framework), 협력적 연구 생태계(Collaborative Research Ecosystem)의 발전도 촉진하였다.

궁극적으로 기반 모델은 역전파(Backpropagation), 계층적 표현 학습(Hierarchical Representation Learning), 대규모 데이터세트, GPU 컴퓨팅(GPU Computing), 심층 신경망 규모 확장(Deep Network Scaling)을 포함하여 딥러닝 혁명(Deep Learning Revolution) 내부에서 이루어진 여러 상호 연결된 기술적 발전(Interconnected Technological Development)의 집약체를 나타낸다. 기반 모델의 등장은 트랜스포머 시대(Transformer Era), 대규모 언어 모델, 생성형 인공지능(Generative Artificial Intelligence), 다중 모달 시스템(Multimodal System), 그리고 점차 정교해지는 형태의 자율 지능(Autonomous Intelligence)으로 발전하기 위한 기술적 가교(Technological Bridge)를 확립하였다.
