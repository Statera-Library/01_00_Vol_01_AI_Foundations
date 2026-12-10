**Volume 00.01. AI Foundations**

# 18. Neural Networks

## 18.00 Artificial Neurons

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

인공 뉴런(Artificial Neuron)은 인공 신경망(Artificial Neural Network)의 기본적인 계산 단위(Computational Unit)이며, 현대 인공지능(Artificial Intelligence)을 구성하는 가장 중요한 핵심 요소(Building Block) 중 하나이다. 생물학적 뉴런(Biological Neuron)의 정보 처리 메커니즘(Information Processing Mechanism)에서 영감을 얻은 인공 뉴런은 입력 신호(Input Signal)를 수신하고, 수학적 연산(Mathematical Operation)을 통해 이를 변환하여 출력 신호(Output Signal)를 생성한다. 이러한 뉴런들의 집단적 상호작용(Collective Interaction)은 기계가 패턴(Pattern)을 학습하고, 표현(Representation)을 구성하며, 복잡한 계산 작업(Computational Task)을 수행할 수 있도록 한다.

인공 뉴런의 생물학적 영감(Biological Inspiration)은 인간 신경계(Human Nervous System)에 존재하는 뉴런의 구조(Structure)와 기능(Functionality)에서 비롯된다. 생물학적 뉴런은 수상돌기(Dendrite)를 통해 신호를 수신하고, 세포체(Cell Body) 내부에서 입력 정보를 통합하며, 축삭(Axon)을 통해 전기적 충격(Electrical Impulse)을 전달한다. 인공 뉴런은 이러한 생물학적 과정을 수학적 추상화(Mathematical Abstraction)로 단순화함으로써 생물학적 신경 시스템(Biological Neural System)의 전체적인 복잡성을 재현하지 않고도 디지털 컴퓨터(Digital Computer)에서 효율적으로 구현할 수 있도록 한다.

인공 뉴런의 수학적 기반(Mathematical Foundation)은 1943년 워런 맥컬러(Warren McCulloch)와 월터 피츠(Walter Pitts)의 연구를 통해 등장하였다. 이들의 계산 뉴런 모델(Computational Neuron Model)은 단순화된 신경 단위(Neural Unit)가 이진 입력(Binary Input)과 임계값 기반 출력(Threshold-based Output)을 통해 논리 연산(Logical Operation)을 수행할 수 있음을 입증하였다. 이러한 발전은 신경과학(Neuroscience), 수학적 논리(Mathematical Logic), 계산(Computation) 사이의 중요한 연결 관계를 확립하였으며, 이후 연결주의(Connectionism)와 인공 신경망 연구를 위한 이론적 기반(Theoretical Foundation)을 제공하였다.

인공 뉴런은 일반적으로 입력값(Input Value), 연결 가중치(Connection Weight), 편향 매개변수(Bias Parameter), 집계 연산(Aggregation Operation), 활성화 함수(Activation Function)로 구성된다. 입력값은 외부 데이터(External Data) 또는 다른 뉴런으로부터 전달받은 정보를 나타낸다. 각각의 입력값은 대응하는 가중치와 곱해지며, 그 결과는 편향과 함께 합산된다. 활성화 함수는 이렇게 집계된 값(Aggregated Value)을 후속 계산 단위(Subsequent Computational Unit)로 전달할 수 있는 출력값(Output Value)으로 변환한다.

연결 가중치(Connection Weight)는 개별 입력값이 인공 뉴런의 동작(Behavior)에 얼마나 강하게 영향을 미치는지를 결정한다. 양의 가중치(Positive Weight)는 일반적으로 해당 입력값이 증가할 때 집계 신호(Aggregated Signal)를 증가시키는 반면, 음의 가중치(Negative Weight)는 반대의 효과를 발생시킨다. 학습(Learning)을 통해 이러한 가중치는 훈련 데이터(Training Data)에 존재하는 통계적 관계(Statistical Relationship)를 포착하도록 조정된다. 연결 가중치의 전체적인 구성(Configuration)은 신경망 내부에 인코딩된 지식(Encoded Knowledge)의 주요 구성 요소를 형성한다.

편향 매개변수(Bias Parameter)는 인공 뉴런이 입력값과 독립적으로 활성화(Activation)를 이동시킬 수 있도록 함으로써 추가적인 유연성(Flexibility)을 제공한다. 편향이 없으면 일반적인 선형 임계값 뉴런(Linear Threshold Neuron)의 결정 경계(Decision Boundary)는 반드시 입력 공간(Input Space)의 원점(Origin)을 통과해야 한다. 편향을 도입하면 뉴런은 더욱 광범위한 관계를 표현하고, 활성화 임계값(Activation Threshold)을 조정하며, 입력 정보의 분포(Distribution)와 특성(Characteristics) 변화에 대응할 수 있다.

활성화 함수(Activation Function)는 인공 뉴런이 집계된 입력 신호(Aggregated Input Signal)에 어떻게 반응하는지를 결정한다. 초기 계산 뉴런(Computational Neuron)은 이산 출력(Discrete Output)을 생성하는 이진 임계값 함수(Binary Threshold Function)를 사용하였다. 현대 신경망은 시그모이드(Sigmoid), 쌍곡탄젠트(Hyperbolic Tangent), 정류 선형 유닛(Rectified Linear Unit, ReLU), 가우시안 오차 선형 유닛(Gaussian Error Linear Unit, GELU)과 같은 비선형 함수(Nonlinear Function)를 빈번하게 활용한다. 이러한 함수는 상호 연결된 뉴런들이 아핀 연산(Affine Operation)만으로는 구현할 수 없는 비선형 변환(Nonlinear Transformation)을 구성할 수 있도록 한다.

1950년대 후반 프랭크 로젠블랫(Frank Rosenblatt)이 제안한 퍼셉트론(Perceptron)은 인공 뉴런 발전 과정에서 중요한 기술적 진보(Technological Advancement)를 나타낸다. 이전의 고정된 계산 모델(Fixed Computational Model)과 달리 퍼셉트론은 분류 오류(Classification Error)에 따라 연결 가중치를 조정하는 학습 메커니즘(Learning Mechanism)을 포함하였다. 이러한 능력은 계산 시스템(Computational System)이 명시적으로 프로그래밍된 규칙(Explicitly Programmed Rule)에만 의존하지 않고 경험(Experience)을 통해 기초적인 의사결정 능력(Decision-making Capability)을 획득할 수 있음을 입증하였다.

단일 인공 뉴런(Single Artificial Neuron)은 제한적인 표현 능력(Representational Capacity)을 가진다. 일반적인 임계값 뉴런(Threshold Neuron)은 입력 공간 내부에 결정 경계를 구성함으로써 선형 분리 가능한 패턴(Linearly Separable Pattern)을 구별할 수 있다. 그러나 배타적 논리합(Exclusive OR, XOR) 연산과 같은 특정 비선형 분류 문제(Nonlinear Classification Problem)는 독립적으로 해결할 수 없다. 이러한 한계를 극복하기 위해서는 여러 뉴런을 상호 연결된 아키텍처(Interconnected Architecture)로 구성하여 더욱 정교한 결정 경계를 형성할 수 있도록 해야 한다.

인공 뉴런이 여러 계층(Layer)으로 구성되면 집단적인 계산 능력(Collective Computational Capability)이 크게 증가한다. 초기 계층(Early Layer)의 뉴런들은 입력 정보를 중간 표현(Intermediate Representation)으로 변환하며, 후속 계층(Subsequent Layer)의 뉴런들은 이러한 표현을 결합하여 점차 복잡한 특징(Feature)을 구성한다. 이러한 계층적 구조(Hierarchical Organization)는 신경망이 고차원 정보(High-dimensional Information)를 처리하고, 입력 변수(Input Variable)와 목표 출력(Desired Output) 사이에 존재하는 복잡한 관계를 근사(Approximation)할 수 있도록 한다.

인공 뉴런의 학습 과정(Learning Process)은 정의된 목표(Objective)에 따라 신경망의 성능(Network Performance)을 향상시키기 위해 학습 가능한 매개변수(Trainable Parameter)를 수정하는 과정이다. 훈련(Training) 과정에서 예측 출력(Predicted Output)은 손실 함수(Loss Function)를 통해 평가되며, 최적화 알고리즘(Optimization Algorithm)은 측정된 오류(Measured Error)를 감소시키도록 가중치와 편향을 조정한다. 역전파(Backpropagation)는 미분 가능한 신경망(Differentiable Neural Network) 전체에서 개별 매개변수가 전체 손실(Overall Loss)에 어떻게 기여하는지를 효율적으로 계산하는 메커니즘을 제공한다.

인공 뉴런은 아키텍처의 맥락(Architectural Context)에 따라 서로 다른 기능적 동작(Functional Behavior)을 나타내기도 한다. 합성곱 뉴런(Convolutional Neuron)은 공유 가중치(Shared Weight)를 통해 국소적인 정보(Localized Information)를 처리하는 반면, 순환 신경 유닛(Recurrent Neural Unit)은 이전 계산 상태(Previous Computational State)의 정보를 통합한다. 현대 트랜스포머 아키텍처(Transformer Architecture)는 순방향 변환(Feedforward Transformation) 내부에서 인공 뉴런을 활용하고, 이를 어텐션 메커니즘(Attention Mechanism)과 결합하여 복잡한 정보 시퀀스(Information Sequence)에 존재하는 문맥적 관계(Contextual Relationship)를 포착한다.

인공 뉴런의 계산적 구현(Computational Implementation)은 벡터 연산(Vector Operation)과 행렬 연산(Matrix Operation)에 크게 의존한다. 현대 컴퓨팅 시스템(Computing System)은 개별 뉴런을 순차적으로 평가하는 대신 병렬 하드웨어(Parallel Hardware)를 활용하여 대규모 신경 연산(Neural Operation)을 동시에 처리한다. 그래픽 처리 장치(Graphics Processing Unit, GPU), 텐서 처리 장치(Tensor Processing Unit, TPU), 특수 신경 처리 가속기(Specialized Neural Processing Accelerator)는 수십억 개의 학습 가능한 매개변수를 포함하는 신경망을 실행하는 데 필요한 계산 처리량(Computational Throughput)을 제공한다.

생물학적 영감에도 불구하고 일반적인 인공 뉴런(Conventional Artificial Neuron)은 작동 원리(Operational Principle) 측면에서 생물학적 뉴런과 상당한 차이를 보인다. 생물학적 뉴런은 복잡한 전기화학적 동역학(Electrochemical Dynamics), 시간적 신호 전달(Temporal Signaling), 적응형 시냅스 동작(Adaptive Synaptic Behavior), 다양한 구조적 특성(Structural Characteristic)을 나타낸다. 반면 일반적인 인공 뉴런은 주로 단순화된 수학적 함수를 이용하여 수치적 변환(Numerical Transformation)을 수행한다. 스파이킹 신경망(Spiking Neural Network, SNN)과 뉴로모픽 컴퓨팅(Neuromorphic Computing)은 생물학적 특성을 더욱 충실하게 반영한 신호 전달 메커니즘(Signaling Mechanism)을 포함하는 대안적 계산 모델(Alternative Computational Model)을 탐구한다.

인공 신경망에서 나타나는 지능(Intelligence)은 개별 뉴런이 독립적인 추론(Reasoning)이나 이해(Understanding) 능력을 보유하는 데서 비롯되는 것이 아니다. 오히려 복잡한 능력(Complex Capability)은 수많은 계산 단위의 협력적 상호작용(Coordinated Interaction), 학습된 매개변수(Learned Parameter), 아키텍처 구성(Architectural Organization), 훈련 과정(Training Process)을 통해 나타난다. 따라서 인공 뉴런은 순방향 신경망(Feedforward Neural Network), 딥러닝 아키텍처(Deep Learning Architecture), 표현 학습 시스템(Representation Learning System), 현대 기반 모델(Foundation Model)이 구축되는 기초적인 계산 기반(Elementary Computational Foundation)을 확립한다.

## 18.01 Feedforward Networks

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

순방향 신경망(Feedforward Neural Network)은 인공지능(Artificial Intelligence)의 가장 기본적인 아키텍처(Architecture) 중 하나로, 정보가 순환 연결(Recurrent Connection)이나 피드백 순환(Feedback Cycle)을 형성하지 않고 입력 유닛(Input Unit)에서 출력 유닛(Output Unit)으로 전달되는 계산 프레임워크(Computational Framework)를 제공한다. 인공 뉴런(Artificial Neuron)을 상호 연결된 계층(Layer)으로 구성함으로써 이러한 신경망은 연속적인 수학적 연산(Mathematical Operation)을 통해 원시 입력 데이터(Raw Input Data)를 의미 있는 예측(Prediction), 분류(Classification), 수치적 표현(Numerical Representation)으로 변환한다.

순방향 신경망의 기본 아키텍처(Fundamental Architecture)는 입력 계층(Input Layer), 하나 이상의 은닉 계층(Hidden Layer), 출력 계층(Output Layer)으로 구성된다. 입력 계층은 외부 정보(External Information)를 수신하며, 은닉 계층은 중간 계산 변환(Intermediate Computational Transformation)을 수행한다. 출력 계층은 대상 응용 분야(Target Application)의 요구사항에 따라 최종 결과(Final Result)를 생성한다. 각각의 계층은 정보를 원래의 표현(Original Representation)에서 작업 특화 출력(Task-specific Output)으로 점진적으로 변환하는 데 기여한다.

순방향 신경망 내부의 정보 처리(Information Processing)는 수치적 입력값(Numerical Input Value)이 입력 계층에 제공되면서 시작된다. 후속 계층(Subsequent Layer)의 각 뉴런은 연결된 뉴런으로부터 신호를 수신하고, 이러한 신호에 학습 가능한 가중치(Trainable Weight)를 곱하며, 편향 매개변수(Bias Parameter)를 추가하고, 활성화 함수(Activation Function)를 적용한다. 이러한 일련의 연산은 신경망이 출력값(Output Value)을 생성할 때까지 연속적인 계층을 통해 진행되며, 이를 순전파(Forward Propagation)라고 하는 계산 과정(Computational Process)으로 정의한다.

순방향 신경망의 수학적 동작(Mathematical Behavior)은 매개변수화된 함수(Parameterized Function)의 합성(Composition)으로 이해할 수 있다. 각각의 계층은 아핀 변환(Affine Transformation)을 수행한 후 활성화 함수를 적용하며, 한 계층의 출력은 다음 계층의 입력이 된다. 여러 변환을 결합함으로써 신경망은 입력 공간(Input Space)과 출력 공간(Output Space) 사이의 복잡한 수학적 매핑(Mathematical Mapping)을 구성하며, 이를 통해 기존의 선형 모델(Linear Model)로는 충분히 표현할 수 없는 관계를 근사(Approximation)할 수 있다.

다층 퍼셉트론(Multilayer Perceptron, MLP)은 널리 알려진 순방향 신경망 아키텍처의 대표적인 형태이다. 일반적인 완전 연결 다층 퍼셉트론(Fully Connected Multilayer Perceptron)에서는 한 계층에 존재하는 모든 뉴런이 다음 계층의 모든 뉴런과 연결된다. 이러한 연결은 정보가 어떻게 결합되고 변환되는지를 결정하는 학습 가능한 매개변수(Trainable Parameter)를 도입한다. 뉴런 또는 은닉 계층의 수를 증가시키면 일반적으로 신경망의 잠재적인 표현 능력(Representational Capacity)이 확장된다.

비선형 활성화 함수(Nonlinear Activation Function)는 순방향 신경망의 계산 능력(Computational Capability)을 구현하는 데 필수적이다. 비선형 변환(Nonlinear Transformation)이 없다면 여러 아핀 계층(Affine Layer)은 수학적으로 단일 아핀 변환과 동일하게 유지된다. 시그모이드(Sigmoid), 쌍곡탄젠트(Hyperbolic Tangent), 정류 선형 유닛(Rectified Linear Unit, ReLU)과 같은 활성화 함수는 비선형 동작(Nonlinear Behavior)을 도입함으로써 이러한 한계를 극복하고, 신경망이 고차원 데이터(High-dimensional Data) 내부의 복잡한 결정 경계(Decision Boundary)와 관계(Relationship)를 표현할 수 있도록 한다.

보편 근사 정리(Universal Approximation Theorem)는 순방향 신경망을 위한 중요한 이론적 기반(Theoretical Foundation)을 제공한다. 적절한 수학적 조건(Mathematical Condition)에서 충분히 넓은 은닉 계층과 적절한 비선형 활성화 함수를 포함하는 신경망은 콤팩트 정의역(Compact Domain)에서 연속 함수(Continuous Function)를 임의의 정확도(Arbitrary Accuracy)로 근사할 수 있다. 그러나 이러한 이론적 능력(Theoretical Capability)이 효율적인 학습(Efficient Learning), 실용적인 계산 요구사항(Computational Requirement), 또는 이전에 관찰하지 못한 데이터에 대한 신뢰성 있는 일반화(Generalization)를 보장하는 것은 아니다.

신경망의 깊이(Network Depth)와 너비(Network Width)는 순방향 아키텍처(Feedforward Architecture)의 중요한 구조적 특성(Structural Characteristic)을 결정한다. 깊이는 계산 계층(Computational Layer)의 수를 의미하며, 너비는 개별 계층 내부에 존재하는 뉴런의 수를 나타낸다. 더 넓은 신경망은 표현 능력을 증가시킬 수 있지만, 더 깊은 신경망은 특정한 복잡한 함수(Complex Function)를 더욱 효율적으로 표현할 수 있는 계층적 표현(Hierarchical Representation)을 구성할 수 있다. 적절한 아키텍처 구성(Architectural Configuration)은 대상 문제(Target Problem)의 특성과 복잡성(Complexity)에 따라 결정된다.

은닉 계층(Hidden Layer)은 순방향 신경망이 수동으로 설계된 특징(Manually Designed Feature)에만 의존하지 않고 중간 표현(Intermediate Representation)을 자동으로 구성할 수 있도록 한다. 초기 계층(Early Layer)은 상대적으로 단순한 통계적 관계(Statistical Relationship)를 식별할 수 있으며, 후속 계층은 이러한 관계를 결합하여 점차 추상적인 표현(Abstract Representation)을 구성한다. 이러한 계층적 변환(Hierarchical Transformation)은 순방향 신경망, 표현 학습(Representation Learning), 그리고 딥러닝(Deep Learning)의 전반적인 발전 사이에 중요한 연결 관계를 확립한다.

순방향 신경망의 훈련(Training)은 정의된 학습 목표(Learning Objective)에 부합하는 출력을 생성할 수 있는 가중치(Weight)와 편향(Bias)을 식별하는 과정이다. 지도 학습(Supervised Learning)에서는 예측 출력(Predicted Output)을 손실 함수(Loss Function)를 통해 대응하는 목표값(Target Value)과 비교한다. 역전파(Backpropagation)는 학습 가능한 매개변수가 손실에 어떠한 영향을 미치는지를 나타내는 기울기(Gradient)를 계산하며, 최적화 알고리즘(Optimization Algorithm)은 이러한 기울기를 활용하여 매개변수를 갱신하고 예측 성능(Predictive Performance)을 점진적으로 향상시킨다.

순방향 신경망의 출력 구성(Output Configuration)은 의도된 계산 작업(Computational Task)에 따라 달라진다. 회귀 응용 분야(Regression Application)는 연속적인 수치값(Continuous Numerical Value)을 추정하기 위해 선형 출력 유닛(Linear Output Unit)을 빈번하게 사용한다. 이진 분류(Binary Classification)는 일반적으로 추정된 클래스 확률(Class Probability)을 표현하기 위해 시그모이드 출력(Sigmoid Output)을 활용하며, 다중 클래스 분류(Multiclass Classification)는 상호 배타적인 출력 범주(Mutually Exclusive Output Category)에 대한 정규화된 확률 분포(Normalized Probability Distribution)를 생성하기 위해 소프트맥스 함수(Softmax Function)를 사용하는 경우가 많다.

순방향 신경망은 훈련 데이터(Training Data)를 학습하는 능력과 관찰된 사례를 넘어 일반화하는 능력(Generalization Capability) 사이에서 균형을 유지해야 한다. 과도한 모델 복잡성(Model Complexity)은 과적합(Overfitting)을 유발할 수 있으며, 불충분한 표현 능력은 과소적합(Underfitting)을 초래할 수 있다. 가중치 감쇠(Weight Decay), 드롭아웃(Dropout), 조기 종료(Early Stopping)를 포함하는 정규화 기법(Regularization Technique)은 이전에 관찰하지 못한 입력 조건(Input Condition)에서도 유용성을 유지하는 표현의 개발을 촉진함으로써 이러한 문제를 제어하는 데 도움을 준다.

순방향 신경망의 계산적 구현(Computational Implementation)은 행렬 곱셈(Matrix Multiplication), 벡터 연산(Vector Operation), 원소별 변환(Elementwise Transformation)에 광범위하게 의존한다. 이러한 연산은 그래픽 처리 장치(Graphics Processing Unit, GPU)와 특수 인공지능 가속기(Specialized Artificial Intelligence Accelerator) 같은 병렬 컴퓨팅 아키텍처(Parallel Computing Architecture)를 활용하여 효율적으로 실행될 수 있다. 배치 처리(Batch Processing)는 훈련과 추론(Inference) 과정에서 여러 입력 샘플(Input Sample)을 동시에 평가할 수 있도록 함으로써 계산 처리량(Computational Throughput)을 더욱 향상시킨다.

다양한 활용 가능성(Versatility)에도 불구하고 일반적인 순방향 신경망은 독립적인 입력 샘플 사이에서 지속적인 내부 상태(Persistent Internal State)를 본질적으로 유지하지 않는다. 따라서 시간적 의존성(Temporal Dependency)과 순차적 관계(Sequential Relationship)는 입력 내부에 명시적으로 표현되거나 특수한 아키텍처 메커니즘(Architectural Mechanism)을 통해 처리되어야 한다. 순환 신경망(Recurrent Neural Network, RNN), 시간적 합성곱 아키텍처(Temporal Convolutional Architecture), 어텐션 기반 모델(Attention-based Model)은 복잡한 순차적 의존성(Sequential Dependency)을 가진 정보를 처리하기 위한 대안적 접근 방식(Alternative Approach)을 제공한다.

순방향 계산(Feedforward Computation)은 현대 인공지능 아키텍처의 핵심 구성 요소(Core Component)로 자리 잡고 있다. 합성곱 신경망(Convolutional Neural Network, CNN)은 공간적 특징(Spatial Feature)을 추출하기 위해 순방향 변환(Feedforward Transformation)을 활용하며, 트랜스포머 아키텍처(Transformer Architecture)는 어텐션 메커니즘(Attention Mechanism)과 함께 위치별 순방향 신경망(Position-wise Feedforward Network)을 통합한다. 기초적인 분류 시스템(Classification System)부터 대규모 기반 모델(Large-scale Foundation Model)에 이르기까지 순방향 아키텍처는 비선형 정보 변환(Nonlinear Information Transformation), 계층적 특징 추출(Hierarchical Feature Extraction), 데이터 기반 학습(Data-driven Learning)의 근간이 되는 계산 원리(Computational Principle)를 확립한다.

## 18.02 Backpropagation

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

역전파(Backpropagation)는 인공 신경망(Artificial Neural Network)의 내부 매개변수(Internal Parameter)가 예측 오류(Prediction Error)에 어떠한 영향을 미치는지를 결정함으로써 신경망의 학습을 가능하게 하는 기본적인 계산 알고리즘(Computational Algorithm)이다. 역전파는 상호 연결된 계산 계층(Computational Layer) 전체에서 기울기(Gradient)를 효율적으로 계산하는 메커니즘을 제공하며, 학습 알고리즘(Learning Algorithm)이 가중치(Weight)와 편향(Bias)을 체계적으로 조정할 수 있도록 한다. 역전파는 현대 심층 신경망(Deep Neural Network)을 훈련하기 위한 수학적 기반(Mathematical Foundation)을 확립한다.

역전파의 역사적 발전(Historical Development)은 수학적 최적화(Mathematical Optimization), 자동 미분(Automatic Differentiation), 계산 학습(Computational Learning)에 관한 연구에서 비롯되었다. 역전파의 근본적인 수학적 원리(Mathematical Principle)는 이전부터 존재하였지만, 1986년 데이비드 루멜하트(David Rumelhart), 제프리 힌턴(Geoffrey Hinton), 로널드 윌리엄스(Ronald Williams)의 영향력 있는 연구를 통해 다층 신경망(Multilayer Neural Network)에 대한 적용이 널리 확산되었다. 이러한 연구는 은닉 계층(Hidden Layer)이 학습을 통해 유용한 내부 표현(Internal Representation)을 획득할 수 있음을 입증하였다.

역전파의 기본적인 목표(Fundamental Objective)는 신경망의 학습 가능한 매개변수(Trainable Parameter)에 대한 손실 함수(Loss Function)의 편미분(Partial Derivative)을 계산하는 것이다. 이러한 미분값(Derivative)은 개별 가중치와 편향의 미세한 변화가 전체 손실(Overall Loss)에 어떠한 영향을 미치는지를 나타낸다. 이러한 관계를 효율적으로 계산함으로써 역전파는 수백만 개 또는 수십억 개의 매개변수를 포함하는 신경망에서도 기울기 기반 학습(Gradient-based Learning)을 수행할 수 있도록 한다.

학습 과정(Learning Process)은 입력 정보(Input Information)가 연속적인 계산 계층을 통과하는 순전파(Forward Propagation)에서 시작된다. 각각의 계층은 현재의 가중치, 편향, 활성화 함수(Activation Function)를 사용하여 수학적 변환(Mathematical Transformation)을 수행한다. 그 결과로 생성되는 출력값(Output Value)은 제공된 입력에 대한 신경망의 예측(Prediction)을 나타낸다. 중간 계산값(Intermediate Computational Value)은 후속 기울기 계산 과정(Gradient Calculation Process)에서 필요하기 때문에 일반적으로 저장된다.

순전파 이후 손실 함수(Loss Function)는 예측 출력(Predicted Output)과 목표 학습 목적(Desired Learning Objective) 사이의 불일치(Discrepancy)를 평가한다. 일반적인 손실 함수에는 회귀(Regression)를 위한 평균 제곱 오차(Mean Squared Error, MSE)와 분류(Classification)를 위한 교차 엔트로피(Cross-Entropy)가 포함된다. 그 결과로 생성되는 스칼라 손실값(Scalar Loss)은 현재 훈련 사례(Training Example)에 대한 신경망 성능(Network Performance)의 정량적 측정값(Quantitative Measure)을 제공하며, 역방향 기울기 계산(Backward Gradient Calculation)이 시작되는 지점을 확립한다.

역전파의 수학적 기반(Mathematical Foundation)은 미분학(Differential Calculus)의 연쇄 법칙(Chain Rule)이다. 신경망은 상호 연결된 수학적 함수(Mathematical Function)의 합성(Composition)을 나타내므로, 손실 함수의 미분값은 계산 경로(Computational Path)를 따라 존재하는 미분값들을 결합하여 계산할 수 있다. 연쇄 법칙은 각각의 학습 가능한 매개변수에 대한 전체 미분값을 독립적으로 다시 계산하지 않고도 기울기가 연속적인 계층을 통해 역방향으로 전달될 수 있도록 한다.

역방향 전파(Backward Propagation) 과정에서 기울기 계산은 손실 함수에서 시작하여 이전 계산 계층(Earlier Computational Layer)으로 진행된다. 각각의 계층은 후속 연산(Subsequent Operation)으로부터 기울기 정보(Gradient Information)를 수신하고 이를 국소 미분값(Local Derivative)과 결합한다. 이러한 과정은 해당 계층의 입력값과 매개변수가 최종 손실(Final Loss)에 어떠한 영향을 미치는지를 결정하며, 신경망의 근본적인 계산 의존성(Computational Dependency)에 따라 기울기 정보가 신경망 전체에 분배될 수 있도록 한다.

역전파는 기여도 할당 문제(Credit Assignment Problem)라고 알려진 중요한 계산적 과제(Computational Challenge)를 해결한다. 신경망이 잘못된 예측(Incorrect Prediction)을 생성할 때 수많은 변환이 동시에 상호작용하기 때문에 어떠한 내부 매개변수가 해당 오류에 기여했는지를 결정하는 것은 어렵다. 역전파는 개별 매개변수의 기울기를 통해 국소적 기여도(Local Contribution)를 추정하는 체계적인 방법(Systematic Method)을 제공함으로써 여러 계층에 걸친 협력적 학습(Coordinated Learning)을 지원한다.

역전파와 최적화(Optimization) 사이의 관계는 신경망 훈련(Neural Network Training)을 이해하는 데 필수적이다. 역전파는 기울기를 계산하지만 매개변수를 어떻게 갱신해야 하는지를 독립적으로 결정하지는 않는다. 확률적 경사 하강법(Stochastic Gradient Descent, SGD), 모멘텀 기반 방법(Momentum-based Method), 아담(Adam)과 같은 최적화 알고리즘(Optimization Algorithm)은 이러한 기울기를 활용하여 매개변수 조정값(Parameter Adjustment)을 계산한다. 학습률(Learning Rate)은 훈련 과정에서 이러한 조정의 크기(Scale)를 제어한다.

신경망 훈련은 일반적으로 순전파(Forward Propagation), 손실 평가(Loss Evaluation), 역전파(Backward Propagation), 매개변수 갱신(Parameter Update)의 반복적인 순환 과정(Iterative Cycle)을 포함한다. 이러한 연산은 여러 훈련 에포크(Training Epoch)에 걸쳐 수많은 훈련 샘플(Training Sample) 또는 미니배치(Mini-batch)를 대상으로 수행된다. 반복적인 최적화(Iterative Optimization)를 통해 신경망은 학습 목적 함수(Learning Objective Function)의 값을 감소시키도록 내부 표현을 점진적으로 수정하지만, 성공적인 수렴(Convergence)과 일반화(Generalization)가 보장되는 것은 아니다.

심층 신경망에서 역전파와 관련된 중요한 과제 중 하나는 기울기 소실 문제(Vanishing Gradient Problem)이다. 기울기가 연속적인 계층을 통해 전달되면서 점진적으로 작아지면 초기 계층(Early Layer)은 충분한 학습 신호(Learning Signal)를 전달받지 못할 수 있다. 포화형 활성화 함수(Saturating Activation Function)와 작은 미분값의 반복적인 곱셈(Repeated Multiplication)은 이러한 현상을 유발할 수 있으며, 충분히 깊은 아키텍처(Deep Architecture)에서 효과적인 훈련을 어렵게 만든다.

기울기 폭발 문제(Exploding Gradient Problem)는 이와 반대되는 계산적 어려움(Computational Difficulty)을 나타낸다. 역전파 과정에서 기울기가 과도하게 증가하면 매개변수 갱신이 불안정해지고 학습 과정이 방해받을 수 있다. 기울기 클리핑(Gradient Clipping), 적절한 매개변수 초기화(Parameter Initialization), 정규화 기법(Normalization Technique), 신중하게 설계된 신경망 아키텍처(Neural Network Architecture)는 이러한 문제를 완화하고 신경망 훈련 과정에서 수치적 안정성(Numerical Stability)을 향상시키는 데 도움을 준다.

현대 신경망 아키텍처(Modern Neural Network Architecture)는 기울기 전파(Gradient Propagation)를 개선하기 위한 다양한 메커니즘(Mechanism)을 통합한다. 잔차 연결(Residual Connection)은 기울기 정보가 전달될 수 있는 더 짧은 계산 경로(Computational Path)를 제공하며, 정규화 기법(Normalization Technique)은 활성화 분포(Activation Distribution)를 안정화하는 데 도움을 준다. 적절한 가중치 초기화(Weight Initialization)와 활성화 함수 역시 유용한 기울기 크기(Gradient Magnitude)를 유지하는 데 기여함으로써 훨씬 더 깊은 신경망을 효과적으로 훈련할 수 있도록 한다.

자동 미분(Automatic Differentiation)은 현대 딥러닝 프레임워크(Deep Learning Framework)에서 역전파를 구현하기 위한 표준 메커니즘(Standard Mechanism)으로 자리 잡았다. 파이토치(PyTorch), 텐서플로(TensorFlow), 잭스(JAX)와 같은 시스템은 계산 구조(Computational Structure)를 통해 수학적 연산을 표현하고 미분 규칙(Differentiation Rule)을 자동으로 적용한다. 역방향 모드 자동 미분(Reverse-mode Automatic Differentiation)은 수동으로 유도된 수학적 표현식(Manually Derived Expression) 없이도 대규모 매개변수 집합에 대한 스칼라 목적 함수(Scalar Objective Function)의 기울기를 효율적으로 계산한다.

역전파의 계산 비용(Computational Cost)은 신경망 아키텍처, 매개변수 수(Parameter Count), 활성화 차원(Activation Dimension), 훈련 배치 크기(Training Batch Size)에 따라 달라진다. 중간 활성화값(Intermediate Activation)은 기울기 계산에 사용할 수 있도록 유지되어야 하므로 상당한 메모리(Memory)를 소비하는 경우가 많다. 활성화 체크포인팅(Activation Checkpointing), 혼합 정밀도 훈련(Mixed-precision Training), 분산 컴퓨팅(Distributed Computing)과 같은 기법은 메모리 소비량(Memory Consumption), 수치적 정확도(Numerical Accuracy), 계산 오버헤드(Computational Overhead) 사이의 균형을 유지함으로써 자원 활용 효율성(Resource Utilization Efficiency)을 향상시킨다.

역전파는 일반적인 순방향 신경망(Feedforward Neural Network)을 넘어 다양한 아키텍처에도 적용된다. 시간 역전파(Backpropagation Through Time, BPTT)는 시간축을 따라 펼쳐진 순환 신경망(Recurrent Neural Network, RNN)의 연산에 대한 기울기를 계산하며, 합성곱 아키텍처(Convolutional Architecture)와 트랜스포머 아키텍처(Transformer Architecture)는 각각의 계산 구조에 걸쳐 미분(Differentiation)을 적용한다. 이러한 아키텍처의 차이에도 불구하고 근본적인 원리(Underlying Principle)는 동일하다. 즉, 학습을 지원하기 위해 미분 가능한 연산(Differentiable Operation)을 통해 기울기를 역방향으로 전달하는 것이다.

역전파의 효과성(Effectiveness)에도 불구하고 역전파가 전역 최적화(Global Optimization), 인과적 이해(Causal Understanding), 또는 훈련 분포(Training Distribution) 외부에서의 신뢰성 있는 동작(Reliable Behavior)을 보장하는 것은 아니다. 역전파의 성공 여부는 훈련 데이터의 품질(Training Data Quality), 학습 목표(Learning Objective), 아키텍처 설계(Architectural Design), 최적화 전략(Optimization Strategy)에 따라 달라진다. 그럼에도 불구하고 역전파는 인공 뉴런(Artificial Neuron), 다층 아키텍처(Multilayer Architecture), 표현 학습(Representation Learning), 현대 대규모 인공지능 시스템(Large-scale Artificial Intelligence System)의 발전을 연결하는 핵심적인 계산 메커니즘(Core Computational Mechanism)으로 자리 잡고 있다.

## 18.03 Activation Functions

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

활성화 함수(Activation Function)는 개별 뉴런(Neuron)이 입력 신호(Input Signal)를 출력값(Output Value)으로 어떻게 변환하는지를 결정하는 인공 신경망(Artificial Neural Network)의 기본적인 수학적 구성 요소(Mathematical Component)이다. 계산 계층(Computational Layer)에 비선형 동작(Nonlinear Behavior)을 도입함으로써 활성화 함수는 신경망이 입력과 출력 사이의 복잡한 관계(Complex Relationship)를 표현할 수 있도록 한다. 활성화 함수의 선택은 표현 능력(Representational Capacity), 학습 효율성(Learning Efficiency), 수치적 안정성(Numerical Stability), 예측 성능(Predictive Performance)에 상당한 영향을 미친다.

인공 뉴런(Artificial Neuron)은 일반적으로 활성화 함수를 적용하기 전에 입력값(Input Value)의 가중합(Weighted Sum)을 계산하고 편향 매개변수(Bias Parameter)를 추가한다. 그 결과로 생성되는 값은 활성화 이전 신호(Pre-activation Signal)라고 하며, 후속 계산 계층(Subsequent Computational Layer)에서 사용할 수 있는 활성화 출력(Activation Output)으로 변환된다. 이러한 변환(Transformation)은 뉴런이 입력 정보(Incoming Information)에 얼마나 강하게 반응하는지와 해당 반응이 신경망의 전체적인 동작(Overall Behavior)에 어떻게 기여하는지를 결정한다.

비선형성(Nonlinearity)은 활성화 함수가 신경망 아키텍처(Neural Network Architecture)에 제공하는 가장 중요한 기여 요소이다. 비선형 활성화 함수(Nonlinear Activation Function)가 없다면 신경망의 깊이(Network Depth)와 관계없이 연속적인 아핀 변환(Affine Transformation)은 수학적으로 단일 아핀 변환과 동일하게 유지된다. 비선형 연산(Nonlinear Operation)을 도입하면 신경망은 복잡한 결정 경계(Decision Boundary)를 구성하고, 비선형 함수(Nonlinear Function)를 근사하며, 고차원 데이터(High-dimensional Data) 내부의 계층적 관계(Hierarchical Relationship)를 발견할 수 있다.

이진 계단 함수(Binary Step Function)는 인공 뉴런 모델(Artificial Neuron Model)에 사용된 최초의 활성화 함수 중 하나이다. 이 함수는 집계된 입력값(Aggregated Input)이 사전에 정의된 임계값(Predefined Threshold)을 초과하는지에 따라 이산 출력(Discrete Output)을 생성한다. 이러한 동작은 기초적인 논리 연산(Logical Operation)과 퍼셉트론 기반 분류(Perceptron-based Classification)에 적합하지만, 미분값(Derivative)이 거의 모든 지점에서 0이고 임계값에서는 정의되지 않기 때문에 심층 신경망(Deep Neural Network)의 일반적인 기울기 기반 훈련(Gradient-based Training)에는 적합하지 않다.

시그모이드 활성화 함수(Sigmoid Activation Function)는 실수 입력값(Real-valued Input)을 0과 1 사이의 연속적인 출력값(Continuous Output)으로 변환한다. 부드럽고 미분 가능한 특성(Smooth and Differentiable Characteristic)으로 인해 역사적으로 다층 신경망(Multilayer Neural Network)의 중요한 구성 요소로 활용되었다. 그러나 입력값의 절댓값이 충분히 커지면 시그모이드 함수는 포화(Saturation) 상태에 도달하여 작은 미분값을 생성하며, 이는 기울기 소실 문제(Vanishing Gradient Problem)를 유발할 수 있다. 시그모이드 함수는 여전히 이진 분류(Binary Classification)와 신경 게이팅 메커니즘(Neural Gating Mechanism)에서 널리 활용되고 있다.

일반적으로 tanh라고 불리는 쌍곡탄젠트 활성화 함수(Hyperbolic Tangent Activation Function)는 입력값을 -1과 +1 사이의 출력값으로 변환한다. 시그모이드 함수와 달리 출력값이 0을 중심으로 분포하는 영점 중심 특성(Zero-centered Characteristic)을 가지므로 최적화(Optimization)의 특정 측면을 개선할 수 있다. 그럼에도 불구하고 쌍곡탄젠트 함수 역시 극단적인 입력값(Extreme Input Value)에서 포화 현상(Saturation Phenomenon)을 나타내며, 이는 기울기 크기(Gradient Magnitude)를 감소시키고 여러 계산 계층에 걸친 효과적인 학습(Effective Learning)을 제한할 수 있다.

일반적으로 ReLU로 약칭되는 정류 선형 유닛(Rectified Linear Unit)은 현대 딥러닝(Deep Learning)에서 가장 영향력 있는 활성화 함수 중 하나이다. 입력값이 양수(Positive Value)인 경우 해당 입력값을 그대로 반환하며, 그렇지 않은 경우에는 0을 반환한다. 계산적 단순성(Computational Simplicity)과 양수 영역에서의 일정한 미분값(Constant Positive-region Derivative)은 효율적인 기울기 전파(Gradient Propagation)를 촉진한다. 또한 비선형 동작을 통해 심층 신경망이 계산 비용이 높은 변환(Computationally Expensive Transformation)을 요구하지 않고도 정교한 표현(Sophisticated Representation)을 구성할 수 있도록 한다.

이러한 장점에도 불구하고 ReLU는 죽은 ReLU 문제(Dying ReLU Problem)라고 알려진 현상을 경험할 수 있다. 뉴런의 활성화 이전 값(Pre-activation Value)이 여러 훈련 사례(Training Example)에 걸쳐 지속적으로 음수(Negative Value)를 유지하면 해당 뉴런의 출력값과 활성화 함수의 미분값은 모두 0이 된다. 결과적으로 해당 뉴런은 활성화 함수를 통해 유용한 기울기 신호(Gradient Signal)를 전달받지 못할 수 있다. 부적절한 가중치 초기화(Weight Initialization), 지나치게 높은 학습률(Learning Rate), 불리한 활성화 분포(Activation Distribution)는 이러한 상태를 유발하는 요인이 될 수 있다.

기존 ReLU와 관련된 한계(Limitation)를 해결하기 위해 다양한 활성화 함수가 개발되었다. 리키 ReLU(Leaky ReLU)는 음수 입력값에 작은 양의 기울기(Positive Slope)를 도입함으로써 비활성 영역(Inactive Region)에서도 기울기가 전파될 수 있도록 한다. 매개변수화 ReLU(Parametric ReLU, PReLU)는 이러한 기울기를 학습 가능한 매개변수(Trainable Parameter)로 설정하며, 지수 선형 유닛(Exponential Linear Unit, ELU)은 음수 입력값에 지수 변환(Exponential Transformation)을 적용한다. 이러한 대안적 활성화 함수(Alternative Activation Function)는 계산 효율성(Computational Efficiency)과 기울기 동작(Gradient Behavior) 사이에서 서로 다른 균형을 제공한다.

일반적으로 GELU라고 알려진 가우시안 오차 선형 유닛(Gaussian Error Linear Unit)은 표준 정규분포(Standard Normal Distribution)의 누적 분포 함수(Cumulative Distribution Function)에 따라 입력값에 가중치를 부여하는 부드러운 비선형 변환(Smooth Nonlinear Transformation)을 제공한다. GELU는 음수 입력값을 완전히 억제하는 대신 신호 감쇠(Signal Attenuation)와 전달(Transmission) 사이에서 점진적인 전환(Gradual Transition)이 이루어지도록 한다. 이러한 활성화 함수는 트랜스포머 아키텍처(Transformer Architecture), 대규모 언어 모델(Large Language Model, LLM), 기타 고도화된 딥러닝 시스템(Advanced Deep Learning System)에서 특히 중요한 역할을 수행한다.

스위시 활성화 함수(Swish Activation Function)는 스케일링 매개변수(Scaling Parameter)가 1일 때 시그모이드 선형 유닛(Sigmoid Linear Unit, SiLU)이라고도 불리며, 입력값과 해당 입력값의 시그모이드 변환(Sigmoid Transformation)을 곱하는 방식으로 동작한다. 부드럽고 비단조적인 특성(Smooth and Nonmonotonic Characteristic)은 작은 음수 출력값(Negative Output)을 허용하는 동시에 충분히 큰 양수 입력값에 대해서는 근사적인 선형 동작(Approximately Linear Behavior)을 유지한다. 스위시와 관련 활성화 함수는 컴퓨터 비전(Computer Vision) 및 언어 처리 시스템(Language Processing System)을 포함한 다양한 신경망 아키텍처에서 경쟁력 있는 성능(Competitive Performance)을 입증하였다.

활성화 함수는 신경망 출력 계층(Output Layer)의 동작을 결정하는 데에도 중요한 역할을 수행한다. 선형 활성화 함수(Linear Activation Function)는 출력값에 제약이 없는 회귀 작업(Unconstrained Regression Task)에 일반적으로 사용되며, 시그모이드 활성화 함수는 이진 분류(Binary Classification)와 다중 레이블 분류(Multilabel Classification)를 지원한다. 소프트맥스 함수(Softmax Function)는 출력 점수 벡터(Output Score Vector)를 상호 배타적인 범주(Mutually Exclusive Category)에 대한 정규화된 확률 분포(Normalized Probability Distribution)로 변환한다. 적절한 출력 변환(Output Transformation)은 선택된 학습 목표(Learning Objective) 및 손실 함수(Loss Function)와 일관성을 유지해야 한다.

활성화 함수와 역전파(Backpropagation) 사이의 관계는 활성화 함수의 미분값(Activation Derivative)이 기울기 계산(Gradient Calculation)에 직접적인 영향을 미치기 때문에 특히 중요하다. 역방향 전파(Backward Propagation) 과정에서 국소 미분값(Local Derivative)은 기울기 정보(Gradient Information)가 개별 계산 연산(Computational Operation)을 통해 어떻게 전달되는지를 결정한다. 포화형 함수(Saturating Function)는 학습 신호(Learning Signal)를 약화시킬 수 있는 반면, 적절한 활성화 함수는 기울기 크기를 유지하는 데 도움을 줄 수 있다. 이러한 활성화 함수의 효과성(Effectiveness)은 매개변수 초기화(Parameter Initialization), 정규화(Normalization), 신경망 아키텍처에도 의존한다.

현대 신경망 아키텍처(Modern Neural Architecture)는 비선형 변환과 곱셈적 상호작용(Multiplicative Interaction)을 결합하는 게이트 기반 활성화 메커니즘(Gated Activation Mechanism)을 점차 확대하여 적용하고 있다. 게이트 선형 유닛(Gated Linear Unit, GLU)과 SwiGLU 및 GEGLU를 포함한 다양한 변형 모델(Variant)은 하나의 학습된 변환(Learned Transformation)에 다른 활성화된 변환(Activated Transformation)을 곱함으로써 정보 전달(Information Transmission)을 조절한다. 이러한 메커니즘은 순방향 구성 요소(Feedforward Component)의 표현 능력(Expressive Capability)을 확장하며, 많은 대규모 트랜스포머 모델(Large-scale Transformer Model)에서 중요한 아키텍처 구성 요소(Architectural Element)로 자리 잡고 있다.

활성화 함수의 선택(Activation Function Selection)은 수학적 특성(Mathematical Property), 계산 요구사항(Computational Requirement), 아키텍처 호환성(Architectural Compatibility), 실험적 성능(Empirical Performance) 사이의 균형을 유지하는 과정이다. 모든 학습 작업(Learning Task)에 대해 보편적으로 최적인 단일 활성화 함수는 존재하지 않는다. 적절한 선택은 신경망 깊이(Network Depth), 입력 분포(Input Distribution), 최적화 전략(Optimization Strategy), 하드웨어 제약조건(Hardware Constraint), 응용 분야의 요구사항(Application Requirement)에 따라 달라진다. 따라서 활성화 함수는 인공 뉴런, 비선형 표현 학습(Nonlinear Representation Learning), 기울기 기반 최적화(Gradient-based Optimization), 효과적인 심층 신경망 훈련(Deep Neural Network Training)을 연결하는 필수적인 기반을 확립한다.

## 18.04 Optimization

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

최적화(Optimization)는 정의된 학습 목표(Learning Objective)에 따라 성능을 향상시키기 위해 학습 가능한 매개변수(Trainable Parameter)를 어떻게 조정할 것인지를 결정하는 인공 신경망 훈련(Artificial Neural Network Training)의 기본적인 과정이다. 가중치(Weight)와 편향(Bias)을 체계적으로 수정함으로써 최적화는 신경망이 훈련 데이터(Training Data) 내부의 유용한 통계적 관계(Statistical Relationship)를 발견할 수 있도록 한다. 최적화의 효과성(Effectiveness)은 학습 효율성(Learning Efficiency), 수렴 동작(Convergence Behavior), 수치적 안정성(Numerical Stability), 일반화 성능(Generalization Performance)에 직접적인 영향을 미친다.

신경망 최적화(Neural Network Optimization)의 수학적 목표(Mathematical Objective)는 일반적으로 학습 가능한 매개변수에 대한 손실 함수(Loss Function)의 최소화(Minimization)로 표현된다. 손실 함수는 신경망의 예측(Network Prediction)과 목표 결과(Desired Outcome) 또는 기타 학습 목표 사이의 불일치(Discrepancy)를 정량화한다. 최적화 알고리즘(Optimization Algorithm)은 이러한 불일치를 감소시키는 매개변수 구성(Parameter Configuration)을 매개변수 공간(Parameter Space)에서 탐색함으로써 신경망 훈련을 고차원 수학적 최적화 문제(High-dimensional Mathematical Optimization Problem)로 변환한다.

손실 지형(Loss Landscape)은 가능한 매개변수 구성과 이에 대응하는 손실값(Loss Value) 사이의 관계를 나타낸다. 심층 신경망(Deep Neural Network)에서 이러한 손실 지형은 일반적으로 비볼록(Nonconvex) 특성을 가지며, 국소 최솟값(Local Minimum), 안장점(Saddle Point), 평탄 영역(Flat Region), 가파른 골짜기(Steep Valley)를 포함하는 복잡한 기하학적 구조(Geometric Structure)를 형성한다. 이러한 손실 지형을 효율적으로 탐색하기 위해서는 기울기 크기(Gradient Magnitude), 곡률(Curvature), 매개변수 민감도(Parameter Sensitivity)의 변화에 적응할 수 있는 최적화 전략(Optimization Strategy)이 필요하다.

경사 하강법(Gradient Descent)은 미분 가능한 신경망(Differentiable Neural Network)을 훈련하기 위한 기초적인 최적화 알고리즘이다. 경사 하강법은 손실 함수의 기울기(Gradient)와 반대되는 방향으로 학습 가능한 매개변수를 조정한다. 기울기는 국소적으로 가장 가파르게 증가하는 방향(Direction of Steepest Local Increase)을 나타내므로, 충분히 작은 갱신 단계(Update Step)를 사용하여 기울기와 반대 방향으로 이동하면 일반적으로 목적 함수(Objective Function)의 값이 감소한다. 반복적인 기울기 기반 조정(Gradient-based Adjustment)을 통해 신경망은 성능을 점진적으로 향상시킬 수 있다.

학습률(Learning Rate)은 매개변수 갱신(Parameter Update)의 크기를 결정하기 때문에 신경망 최적화에서 가장 영향력 있는 하이퍼파라미터(Hyperparameter) 중 하나이다. 지나치게 높은 학습률은 불안정한 진동(Unstable Oscillation)이나 발산(Divergence)을 유발할 수 있는 반면, 지나치게 낮은 학습률은 수렴(Convergence)을 상당히 지연시킬 수 있다. 적절한 학습률을 선택하기 위해서는 신경망 아키텍처(Neural Network Architecture), 기울기 특성(Gradient Characteristic), 훈련 데이터, 계산 제약조건(Computational Constraint)을 고려해야 한다.

배치 경사 하강법(Batch Gradient Descent)은 각각의 매개변수 갱신을 수행하기 전에 전체 훈련 데이터세트(Training Dataset)를 사용하여 기울기를 계산한다. 이러한 접근 방식은 경험적 훈련 목적 함수(Empirical Training Objective)에 대한 정확한 기울기를 제공하지만, 대규모 데이터세트(Large-scale Dataset)에서는 상당한 계산 비용(Computational Cost)을 발생시킨다. 반면 확률적 경사 하강법(Stochastic Gradient Descent, SGD)은 개별 훈련 샘플(Training Sample)을 사용하여 기울기를 추정함으로써 매개변수 갱신에 무작위성(Randomness)을 도입하는 동시에 각 최적화 단계(Optimization Step)의 계산 비용을 크게 감소시킨다.

미니배치 경사 하강법(Mini-batch Gradient Descent)은 상대적으로 작은 훈련 데이터 부분집합(Training Data Subset)에서 기울기를 계산함으로써 전체 배치 최적화(Full-batch Optimization)와 확률적 최적화(Stochastic Optimization) 사이의 실용적인 균형을 확립한다. 이러한 접근 방식은 수렴과 일반화(Generalization)에 영향을 미칠 수 있는 일정 수준의 확률적 특성(Stochasticity)을 유지하면서 효율적인 병렬 계산(Parallel Computation)을 가능하게 한다. 미니배치 최적화(Mini-batch Optimization)는 그래픽 처리 장치(Graphics Processing Unit, GPU)와 특수 가속기(Specialized Accelerator)에서 실행되는 현대 신경망의 표준적인 훈련 전략(Training Strategy)으로 자리 잡았다.

모멘텀 기반 최적화(Momentum-based Optimization)는 이전 매개변수 갱신에서 얻은 정보를 통합함으로써 기존 경사 하강법의 성능을 개선한다. 모멘텀(Momentum)은 현재 기울기에만 반응하는 대신 기울기 방향(Gradient Direction)에 대한 누적 추정값(Running Estimate)을 유지한다. 이러한 메커니즘은 손실 지형에서 일관되게 하강하는 영역(Consistently Descending Region)을 통과하는 이동을 가속화하는 동시에 가파른 방향(Steep Direction)에서 발생하는 진동을 감소시킴으로써 다양한 최적화 문제에서 수렴 효율성(Convergence Efficiency)을 향상시킬 수 있다.

적응형 학습률 알고리즘(Adaptive Learning Rate Algorithm)은 개별 매개변수의 과거 기울기 특성(Historical Gradient Characteristic)에 따라 갱신 크기(Update Magnitude)를 조정한다. 아다그라드(AdaGrad)는 기울기의 제곱값(Squared Gradient)을 누적하여 빈번하게 갱신되는 매개변수의 학습률을 감소시키는 반면, RMSProp은 기울기 제곱값에 대한 지수 가중 이동 평균(Exponentially Weighted Moving Average)을 활용한다. 이러한 접근 방식은 매개변수 민감도의 차이에 대응하며, 균일한 학습률(Uniform Learning Rate)을 사용하는 최적화 방법보다 높은 유연성(Flexibility)을 제공한다.

적응형 모멘트 추정(Adaptive Moment Estimation)의 약칭인 아담(Adam)은 모멘텀 기반 기울기 추정(Momentum-based Gradient Estimation)과 적응형 학습률 메커니즘(Adaptive Learning Rate Mechanism)을 결합한다. 아담은 기울기와 기울기 제곱값의 이동 평균(Moving Average)을 유지하며, 초기 훈련 동작(Early Training Behavior)을 개선하기 위해 편향 보정(Bias Correction)을 적용한다. 아담은 계산 효율성(Computational Efficiency)과 실용적인 강건성(Practical Robustness)으로 인해 널리 채택되었으며, 특히 복잡하고 이질적인 매개변수 분포(Heterogeneous Parameter Distribution)를 가진 대규모 신경망(Large-scale Neural Network)을 최적화하는 데 효과적으로 활용된다.

아담W(AdamW)는 기울기 기반 매개변수 갱신(Gradient-based Parameter Update)으로부터 가중치 감쇠(Weight Decay)를 분리함으로써 아담 최적화 알고리즘(Adam Optimization Algorithm)을 확장한다. 이러한 분리(Decoupling)는 적응형 최적화(Adaptive Optimization)에서 동등한 페널티(Penalty)를 손실 함수에 포함하는 방식보다 정규화(Regularization)를 더욱 직접적으로 제어할 수 있도록 한다. 아담W는 효과적인 매개변수 최적화와 정규화가 안정적인 훈련(Stable Training) 및 신뢰성 있는 일반화를 달성하는 데 중요한 트랜스포머 아키텍처(Transformer Architecture)와 대규모 언어 모델(Large Language Model, LLM)에서 널리 활용된다.

학습률 스케줄링(Learning Rate Scheduling)은 전체 훈련 과정에서 학습률을 조정함으로써 최적화 성능을 더욱 향상시킨다. 일반적인 전략에는 단계적 감쇠(Step Decay), 지수적 감쇠(Exponential Decay), 코사인 어닐링(Cosine Annealing), 학습률 웜업(Learning Rate Warmup)이 포함된다. 웜업(Warmup)은 초기 훈련 과정에서 학습률을 점진적으로 증가시키며, 이후의 감쇠(Decay)는 매개변수를 점차 정밀하게 조정할 수 있도록 한다. 적절한 학습률 스케줄링은 대규모 신경망의 훈련 안정성(Training Stability)과 계산 효율성을 향상시킬 수 있다.

매개변수 초기화(Parameter Initialization), 정규화(Normalization), 기울기 클리핑(Gradient Clipping) 역시 최적화 동작(Optimization Behavior)에 영향을 미친다. 적절한 초기화(Initialization)는 여러 계산 계층(Computational Layer)에 걸쳐 활성화값(Activation Value)과 기울기의 크기를 유지하는 데 도움을 주며, 정규화 기법(Normalization Technique)은 중간 표현(Intermediate Representation)의 수치적 조건(Conditioning)을 개선한다. 기울기 클리핑은 매개변수를 갱신하기 전에 지나치게 큰 기울기를 제한함으로써 기울기 폭발(Exploding Gradient)과 훈련 목적 함수의 급격한 변화(Abrupt Change)로 인해 발생하는 수치적 불안정성(Numerical Instability)의 위험을 감소시킨다.

성공적인 최적화(Successful Optimization)는 성공적인 일반화(Successful Generalization)와 구별되어야 한다. 훈련 손실(Training Loss)을 최소화한다고 해서 이전에 관찰하지 못한 데이터(Unseen Data)에 대해 반드시 신뢰성 있는 예측(Reliable Prediction)이 생성되는 것은 아니기 때문이다. 정규화(Regularization), 가중치 감쇠, 조기 종료(Early Stopping), 검증 기반 모델 선택(Validation-based Model Selection)은 목적 함수 최소화(Objective Minimization)와 예측 신뢰성(Predictive Reliability) 사이의 균형을 확립하는 데 도움을 준다. 최적화 동역학(Optimization Dynamics)과 모델 복잡성(Model Complexity) 사이의 상호작용은 현대 딥러닝(Deep Learning)의 중요한 연구 주제(Research Topic)로 남아 있다.

대규모 신경망 최적화(Large-scale Neural Network Optimization)는 메모리 소비량(Memory Consumption), 통신 오버헤드(Communication Overhead), 수치 정밀도(Numerical Precision), 계산 처리량(Computational Throughput)과 관련된 추가적인 과제를 발생시킨다. 분산 훈련(Distributed Training), 기울기 누적(Gradient Accumulation), 혼합 정밀도 계산(Mixed-precision Computation), 최적화 알고리즘 상태 분할(Optimizer State Partitioning)은 이러한 제약조건을 해결하는 데 도움을 준다. 따라서 최적화는 단순한 수학적 매개변수 조정(Mathematical Parameter Adjustment)을 넘어 학습 알고리즘(Learning Algorithm), 컴퓨팅 인프라(Computational Infrastructure), 효과적인 심층 신경망 훈련(Deep Neural Network Training)을 연결하는 더욱 광범위한 공학적 학문 분야(Engineering Discipline)로 확장된다.

## 18.05 Deep Network Training

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

심층 신경망 훈련(Deep Network Training)은 데이터로부터 복잡한 표현(Complex Representation)을 학습할 수 있는 여러 계산 계층(Computational Layer)을 포함하는 인공 신경망(Artificial Neural Network)을 개발하는 체계적인 과정(Systematic Process)이다. 심층 신경망 훈련은 순전파(Forward Propagation), 손실 평가(Loss Evaluation), 역전파(Backpropagation), 매개변수 최적화(Parameter Optimization)를 반복적 학습 프레임워크(Iterative Learning Framework) 내에서 통합한다. 성공적인 훈련을 위해서는 수학적 알고리즘(Mathematical Algorithm), 아키텍처 설계(Architectural Design), 데이터 준비(Data Preparation), 컴퓨팅 자원(Computational Resource) 사이의 유기적인 조정(Coordination)이 필요하다.

심층 신경망 훈련의 기본적인 목표(Fundamental Objective)는 신경망이 의도된 계산 작업(Computational Task)을 효과적으로 수행할 수 있도록 하는 매개변수 구성(Parameter Configuration)을 식별하는 것이다. 훈련 과정에서 신경망은 정의된 목적 함수(Objective Function)에 따라 가중치(Weight)와 편향(Bias)을 점진적으로 조정한다. 이러한 조정(Adjustment)은 연속적인 계산 계층이 가용한 훈련 데이터(Training Data) 내부에 존재하는 점차 복잡해지는 관계(Complex Relationship)를 포착할 수 있는 내부 표현(Internal Representation)을 개발하도록 한다.

데이터 준비(Data Preparation)는 효과적인 심층 신경망 훈련을 위한 필수적인 기반(Essential Foundation)을 확립한다. 원시 데이터(Raw Data)는 수집(Collection), 정제(Cleaning), 변환(Transformation) 과정을 거쳐 선택된 신경망 아키텍처(Neural Architecture)와 호환되는 표현(Representation)으로 구성되어야 한다. 정규화(Normalization), 데이터 증강(Data Augmentation), 토큰화(Tokenization), 특징 인코딩(Feature Encoding)은 학습 효율성(Learning Efficiency)과 강건성(Robustness)을 향상시킬 수 있다. 훈련 데이터의 품질(Quality), 다양성(Diversity), 대표성(Representativeness)은 최종적으로 생성되는 모델의 능력(Capability)과 한계(Limitation)에 상당한 영향을 미친다.

매개변수 초기화(Parameter Initialization)는 학습이 시작되기 전에 심층 신경망의 초기 구성(Initial Configuration)을 결정한다. 부적절한 초기화는 불안정한 활성화 분포(Unstable Activation Distribution), 불충분한 기울기 전파(Insufficient Gradient Propagation), 또는 뉴런 사이의 중복된 동작(Redundant Behavior)을 발생시킬 수 있다. 자비에 초기화(Xavier Initialization)와 허 초기화(He Initialization) 같은 초기화 전략(Initialization Strategy)은 여러 계산 계층에 걸쳐 적절한 신호 크기(Signal Magnitude)를 유지하도록 지원함으로써 기울기 기반 최적화(Gradient-based Optimization)를 위한 유리한 조건을 확립한다.

훈련 순환 과정(Training Cycle)은 입력 데이터(Input Data)가 연속적인 계산 계층을 통과하여 예측값(Prediction) 또는 중간 표현(Intermediate Representation)을 생성하는 순전파(Forward Propagation)에서 시작된다. 손실 함수(Loss Function)는 학습 목표(Learning Objective)에 따라 이러한 출력값(Output Value)을 평가하며, 역전파(Backpropagation)는 학습 가능한 매개변수(Trainable Parameter)에 대한 기울기(Gradient)를 계산한다. 이후 최적화 알고리즘(Optimization Algorithm)은 매개변수 갱신(Parameter Update)을 적용함으로써 학습 과정(Learning Process)의 한 번의 반복 단계(Iteration)를 완료한다.

훈련 데이터는 일반적으로 계산 효율성(Computational Efficiency), 메모리 소비량(Memory Consumption), 기울기 추정 정확도(Gradient Estimation Accuracy) 사이의 균형을 유지하기 위해 미니배치(Mini-batch)로 구성된다. 각각의 미니배치는 매개변수 갱신의 방향을 결정하는 기울기 추정값(Gradient Estimate)을 생성하며, 에포크(Epoch)는 일반적으로 전체 훈련 데이터세트(Training Dataset)를 한 번 완전히 처리하는 과정을 의미한다. 반복적인 훈련 단계(Training Iteration)는 신경망이 내부 표현을 정교하게 개선할 수 있도록 하지만, 추가적인 에포크가 반드시 향상된 일반화(Generalization)를 보장하는 것은 아니다.

심층 신경망(Deep Neural Network)은 수많은 계산 계층에 걸친 기울기 전파(Gradient Propagation)와 관련하여 중요한 과제에 직면한다. 기울기 소실(Vanishing Gradient)은 초기 계층(Earlier Layer)이 충분한 학습 신호(Learning Signal)를 전달받지 못하게 할 수 있으며, 기울기 폭발(Exploding Gradient)은 매개변수 갱신을 불안정하게 만들 수 있다. 잔차 연결(Residual Connection), 적절한 활성화 함수(Activation Function), 정규화 기법(Normalization Technique), 기울기 클리핑(Gradient Clipping)은 전체 훈련 과정에서 안정적인 정보 흐름(Stable Information Flow)을 유지하는 데 도움을 준다.

정규화 기법(Normalization Technique)은 심층 신경망 훈련의 수치적 동작(Numerical Behavior)을 개선하는 데 중요한 역할을 수행한다. 배치 정규화(Batch Normalization)는 미니배치에서 계산된 통계량(Statistics)을 사용하여 중간 활성화값(Intermediate Activation)을 정규화하는 반면, 계층 정규화(Layer Normalization)는 개별 샘플 내부에서 선택된 특징 차원(Feature Dimension)에 걸쳐 정규화를 수행한다. 이러한 메커니즘은 최적화 안정성(Optimization Stability)을 향상시킬 수 있으며, 합성곱 신경망(Convolutional Neural Network, CNN), 트랜스포머(Transformer), 기타 딥러닝 아키텍처(Deep Learning Architecture)에 널리 통합되고 있다.

규제 메커니즘(Regularization Mechanism)은 심층 신경망이 훈련 사례(Training Example)를 넘어 일반화할 수 있는 표현을 개발하도록 지원한다. 가중치 감쇠(Weight Decay)는 매개변수 값(Parameter Value)이 지나치게 커지는 것을 억제하는 반면, 드롭아웃(Dropout)은 훈련 과정에서 신경 활성화값(Neural Activation)에 확률적 변경(Stochastic Modification)을 도입한다. 데이터 증강(Data Augmentation)은 관찰되는 사례의 다양성(Diversity)을 증가시키며, 조기 종료(Early Stopping)는 검증 성능(Validation Performance)이 더 이상 개선되지 않을 때 불필요한 최적화(Optimization)를 제한한다.

하이퍼파라미터 구성(Hyperparameter Configuration)은 심층 신경망 훈련의 효과성(Effectiveness)에 상당한 영향을 미친다. 학습률(Learning Rate), 배치 크기(Batch Size), 신경망 깊이(Network Depth), 최적화 알고리즘 선택(Optimizer Selection), 규제 강도(Regularization Strength), 훈련 기간(Training Duration)은 학습 동작(Learning Behavior)의 중요한 측면을 결정한다. 무작위 탐색(Random Search)과 베이지안 최적화(Bayesian Optimization)를 포함하는 하이퍼파라미터 최적화 방법(Hyperparameter Optimization Method)은 예측 성능(Predictive Performance)과 계산 비용(Computational Cost) 사이에서 균형을 이루는 구성에 대한 체계적인 탐색(Systematic Exploration)을 지원한다.

훈련 모니터링(Training Monitoring)은 심층 신경망의 동작과 진행 상황에 관한 정량적 정보(Quantitative Information)를 제공한다. 훈련 손실(Training Loss), 검증 손실(Validation Loss), 작업 특화 평가 지표(Task-specific Evaluation Metric), 기울기 크기(Gradient Magnitude), 활성화 분포(Activation Distribution)는 최적화의 어려움(Optimization Difficulty)과 일반화 문제(Generalization Problem)를 식별하는 데 도움을 준다. 훈련 데이터세트(Training Dataset), 검증 데이터세트(Validation Dataset), 테스트 데이터세트(Test Dataset)를 분리하면 평가 편향(Evaluation Bias)을 감소시키고 이전에 관찰하지 못한 데이터(Unseen Data)에 대한 더욱 신뢰성 있는 성능 평가(Performance Assessment)를 지원할 수 있다.

대규모 심층 신경망 훈련(Large-scale Deep Network Training)은 순전파와 역전파가 광범위한 텐서 연산(Tensor Operation)을 포함하기 때문에 상당한 컴퓨팅 자원(Computational Resource)을 요구한다. 그래픽 처리 장치(Graphics Processing Unit, GPU)와 특수 인공지능 가속기(Specialized Artificial Intelligence Accelerator)는 고도로 병렬화된 계산 아키텍처(Highly Parallel Computational Architecture)를 통해 이러한 연산을 실행한다. 혼합 정밀도 훈련(Mixed-precision Training)은 충분한 수치적 정확도(Numerical Accuracy)를 유지하면서 메모리 소비량을 감소시키고 계산 처리량(Computational Throughput)을 증가시킬 수 있다.

분산 훈련(Distributed Training)은 개별 하드웨어 자원(Hardware Resource)이 불충분해질 때 심층 신경망이 여러 계산 장치(Computational Device)를 활용할 수 있도록 한다. 데이터 병렬화(Data Parallelism)는 훈련 샘플(Training Sample)을 여러 장치에 분산하는 반면, 텐서 병렬화(Tensor Parallelism)와 파이프라인 병렬화(Pipeline Parallelism)는 모델의 계산 연산(Model Computation)을 분산한다. 기울기 동기화(Gradient Synchronization), 활성화 체크포인팅(Activation Checkpointing), 최적화 알고리즘 상태 분할(Optimizer State Partitioning)은 통신 오버헤드(Communication Overhead)와 메모리 요구사항(Memory Requirement)을 관리하는 데 도움을 준다.

현대 심층 신경망 훈련(Modern Deep Network Training)은 자기지도 사전학습(Self-supervised Pretraining), 전이 학습(Transfer Learning), 작업 특화 미세조정(Task-specific Fine-tuning)을 통해 기존의 지도 학습(Supervised Learning)을 넘어 확장되고 있다. 대규모 신경망(Large-scale Neural Network)은 특수 응용 분야(Specialized Application)에 적응하기 전에 방대한 데이터세트(Extensive Dataset)로부터 범용 표현(General-purpose Representation)을 획득할 수 있다. 이러한 훈련 패러다임(Training Paradigm)은 수동으로 레이블이 지정된 데이터(Manually Labeled Data)에 대한 의존성을 감소시키며, 현대 대규모 언어 모델(Large Language Model, LLM)과 멀티모달 기반 모델(Multimodal Foundation Model)을 위한 계산적 기반(Computational Foundation)을 확립한다.

효과적인 심층 신경망 훈련(Effective Deep Network Training)은 궁극적으로 최적화 성능(Optimization Performance), 일반화 능력(Generalization Capability), 계산 효율성(Computational Efficiency), 재현성(Reproducibility), 운영 신뢰성(Operational Reliability) 사이의 균형을 유지해야 한다. 낮은 훈련 손실만으로는 강건한 지능(Robust Intelligence)이나 신뢰할 수 있는 실제 환경 동작(Dependable Real-world Behavior)이 보장되지 않는다. 체계적인 평가(Systematic Evaluation)와 신중하게 설계된 학습 목표(Carefully Designed Learning Objective)는 상호 연결된 인공 뉴런(Interconnected Artificial Neuron)을 신뢰할 수 있고 실질적으로 유용한 인공지능 시스템(Artificial Intelligence System)으로 발전시키는 데 필수적인 요소로 남아 있다.
