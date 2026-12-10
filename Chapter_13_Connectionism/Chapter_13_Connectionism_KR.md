**Volume 00.01. AI Foundations**

# 13. Connectionism

## 13.00 Biological Inspiration

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

연결주의(Connectionism)는 생물학적 신경계(Biological Nervous System)의 구조와 작동 방식에서 영감을 얻은 인공지능(Artificial Intelligence)의 근본적인 접근 방식이다. 연결주의는 지능을 명시적인 기호(Explicit Symbols), 논리적 규칙(Logical Rules), 사전에 정의된 명령(Predefined Instructions)만으로 표현하는 대신, 상호 연결된 처리 단위(Processing Units) 간의 상호작용을 통해 지능적 행동(Intelligent Behavior)이 어떻게 출현할 수 있는지를 연구한다. 핵심 원리는 학습(Learning)이 경험을 통해 이러한 처리 단위 사이의 관계를 변화시키는 과정이라는 것이다.

연결주의의 생물학적 기반(Biological Foundation)은 약 860억 개의 뉴런(Neuron)이 막대한 수의 시냅스(Synapse)를 통해 상호 연결되어 있는 인간의 뇌(Human Brain) 구조에서 비롯된다. 각각의 뉴런은 복잡한 신경 회로(Neural Circuit) 내에서 정보를 수신하고, 처리하며, 전달하는 역할을 수행한다. 개별 뉴런은 상대적으로 국소적인 연산(Localized Operation)을 수행하지만, 이들의 집단적인 상호작용(Collective Interaction)은 인지(Perception), 기억(Memory), 학습(Learning), 추론(Reasoning), 의사결정(Decision-Making)을 포함하는 정교한 인지 기능(Cognitive Function)을 지원한다.

생물학적 뉴런(Biological Neuron)은 수상돌기(Dendrite), 세포체(Cell Body), 축삭(Axon), 시냅스 말단(Synaptic Terminal)으로 구성된다. 수상돌기는 다른 뉴런으로부터 신호를 수신하며, 세포체는 유입되는 전기적 및 화학적 영향을 통합한다. 세포막의 활동(Membrane Activity)이 적절한 임계값(Threshold)에 도달하면 뉴런은 활동전위(Action Potential)라고 불리는 전기적 충격(Electrical Impulse)을 생성할 수 있다. 이러한 충격은 축삭을 따라 이동하고 시냅스 연결(Synaptic Connection)을 통해 다른 뉴런에 영향을 미치며, 신경계 전체에서 정보 전달(Information Transmission)이 이루어지도록 한다.

시냅스(Synapse)는 뉴런 사이에 존재하는 특수한 통신 인터페이스(Communication Interface)이며, 인공신경망(Artificial Neural Network)의 핵심적인 생물학적 영감(Biological Inspiration)을 제공한다. 시냅스 전달(Synaptic Transmission)의 효과는 연결된 뉴런의 특성과 활동에 따라 달라진다. 일부 시냅스 연결은 뉴런의 활성화(Neuronal Activation) 가능성을 증가시키는 반면, 다른 연결은 이를 억제한다. 인공신경망은 하나의 처리 단위가 다른 처리 단위에 얼마나 강한 영향을 미치는지를 결정하는 수치적 가중치(Numerical Weight)를 사용하여 이러한 영향을 근사적으로 구현한다.

생물학적 지능(Biological Intelligence)의 가장 중요한 특징 중 하나는 신경가소성(Neuroplasticity)으로, 이는 경험에 대응하여 신경계가 자신의 구조와 기능적 조직(Functional Organization)을 변화시키는 능력을 의미한다. 학습은 기존 시냅스의 강화, 불필요한 연결의 약화, 새로운 연결의 형성, 신경 회로의 재구성(Reorganization)을 포함할 수 있다. 이러한 메커니즘(Mechanism)은 생물학적 유기체(Biological Organism)가 지식을 습득하고, 환경 변화에 적응하며, 시간이 지남에 따라 행동 성능(Behavioral Performance)을 향상시킬 수 있도록 한다.

1943년 워런 매컬러(Warren McCulloch)와 월터 피츠(Walter Pitts)는 연결주의 인공지능(Connectionist AI)의 중요한 기반이 된 뉴런 활동의 수학적 모델(Mathematical Model)을 제안하였다. 이들의 계산 뉴런(Computational Neuron)은 여러 개의 이진 입력(Binary Input)을 수신하고 임계값 기반 의사결정 메커니즘(Threshold-Based Decision Mechanism)에 따라 출력을 생성하였다. 생물학적 뉴런과 비교하면 매우 단순화된 모델이었지만, 상호 연결된 계산 단위(Computational Unit)가 논리 연산(Logical Operation)을 구현하고 정보 처리(Information Processing)를 수행할 수 있음을 보여주었다.

도널드 헵(Donald Hebb)은 1949년에 일반적으로 헵 학습(Hebbian Learning)이라고 알려진 영향력 있는 생물학적 학습 이론(Biological Learning Theory)을 제안하였다. 이 이론은 연결된 뉴런 사이에서 반복적으로 발생하는 협응 활동(Coordinated Activity)이 시냅스 관계의 효율성을 증가시킬 수 있다고 설명한다. 이러한 원리는 경험(Experience)과 네트워크 수정(Network Modification) 사이의 중요한 개념적 연결을 확립하였다. 또한 뉴런의 활성화 패턴(Activation Pattern) 사이의 관계에 따라 연결 강도(Connection Strength)가 변화하는 계산적 학습 메커니즘(Computational Learning Mechanism)에 영감을 제공하였다.

생물학적 신경계는 분산 정보 처리(Distributed Information Processing)의 중요성을 보여준다. 많은 인지 기능은 완전한 개념을 표현하기 위해 개별 뉴런에만 의존하는 것이 아니라, 여러 뉴런 집단(Neuronal Population)에 걸친 협응 활동을 포함한다. 따라서 정보는 상호 연결된 네트워크 전체에 분산된 활성화 패턴을 통해 표현될 수 있다. 이러한 조직 원리(Organizational Principle)는 인공지능의 분산 표현(Distributed Representation)에 영감을 제공하였으며, 분산 표현에서는 지식이 다수의 계산 단위에 걸쳐 부호화(Encoding)된다.

또 다른 중요한 생물학적 영감은 감각 시스템(Sensory System) 내부의 계층적 정보 처리(Hierarchical Information Processing)이다. 시각 피질(Visual Cortex)에서는 서로 다른 뉴런 집단이 국소적인 방향성(Local Orientation)과 공간적 패턴(Spatial Pattern)부터 더욱 복잡한 객체 관련 특성(Object-Related Feature)에 이르기까지 다양한 복잡도를 가진 특징에 반응한다. 이러한 관찰은 계층적 인공신경망(Hierarchical Artificial Neural Network), 특히 원시 감각 정보(Raw Sensory Information)를 점진적으로 더욱 추상적인 표현(Abstract Representation)으로 변환하는 합성곱 신경망(Convolutional Neural Network, CNN)의 발전에 영향을 미쳤다.

생물학적 지능은 병렬 처리(Parallel Processing)의 효과성도 보여준다. 수많은 신경 회로가 동시에 작동하면서 감각 관측(Sensory Observation), 내부 상태(Internal State), 행동 반응(Behavioral Response)을 통합한다. 이러한 분산 계산 구조(Distributed Computational Organization)는 전통적인 순차적 프로그래밍(Sequential Programming) 접근 방식과 차이가 있다. 인공신경망은 병렬 수치 연산(Parallel Numerical Operation)을 통해 이와 유사한 원리를 채택하며, 현대의 컴퓨팅 가속기(Computing Accelerator)가 대량의 정보를 효율적으로 처리할 수 있도록 한다.

인간의 뇌는 생물학적 변동성(Biological Variability), 잡음(Noise), 국소적인 뉴런 손상(Localized Neuronal Damage)에도 불구하고 상당한 회복탄력성(Resilience)을 가진다. 분산 표현(Distributed Representation), 중복 경로(Redundant Pathway), 적응형 메커니즘(Adaptive Mechanism)은 특정 교란(Disturbance) 상황에서도 기능을 유지하는 데 기여할 수 있다. 이러한 특성은 불완전한 정보(Incomplete Information), 잡음이 포함된 관측(Noisy Observation), 제한적인 구성 요소의 장애(Component Failure)를 견딜 수 있는 강건한 인공신경망(Robust Artificial Neural Network)에 관한 연구를 촉진하였다. 그러나 생물학적 회복탄력성이 인공 계산 시스템(Artificial Computational System)에 자동으로 이전되는 것은 아니다.

생물학적 학습(Biological Learning)은 유기체와 환경 사이의 지속적인 상호작용(Continuous Interaction)과 밀접하게 연관되어 있다. 감각 관측은 내부 신경 활동(Internal Neural Activity)에 영향을 미치며, 행동적 행위(Behavioral Action)는 새로운 경험과 피드백(Feedback)을 생성한다. 도파민 관련 신호 전달 경로(Dopamine-Related Signaling Pathway)를 포함하는 신경조절 시스템(Neuromodulatory System)은 보상(Reward)과 예상하지 못한 결과로부터 학습하는 과정에 관여한다. 이러한 메커니즘은 인공 시스템의 강화학습(Reinforcement Learning), 적응 제어(Adaptive Control), 체화 지능(Embodied Intelligence)에 생물학적 영감을 제공한다.

이러한 유사성에도 불구하고 인공신경망은 여전히 생물학적 신경계를 매우 단순화한 추상화(Abstraction) 모델이다. 생물학적 뉴런은 복잡한 시간적 동역학(Temporal Dynamics), 생화학적 상호작용(Biochemical Interaction), 구조적 적응(Structural Adaptation), 다양한 통신 메커니즘(Communication Mechanism)을 나타낸다. 반면 전통적인 인공 뉴런(Artificial Neuron)은 일반적으로 수치적 변환(Numerical Transformation)과 수학적 활성화 함수(Mathematical Activation Function)를 통해 작동한다. 마찬가지로 표준 역전파(Backpropagation)는 공학적으로 설계된 최적화 방법(Optimization Method)이며, 생물학적 학습을 직접적으로 설명하는 확립된 메커니즘은 아니다.

스파이킹 신경망(Spiking Neural Network, SNN)과 뉴로모픽 컴퓨팅(Neuromorphic Computing)에 관한 연구는 생물학적 정보 처리의 추가적인 특성을 구현하고자 한다. 스파이킹 신경망은 이산적 사건(Discrete Event)을 통해 통신하며, 이러한 사건의 발생 시점(Timing)과 빈도(Frequency)를 통해 정보를 부호화할 수 있다. 뉴로모픽 하드웨어(Neuromorphic Hardware)는 사건 기반 연산(Event-Driven Computation)을 지원하고 불필요한 데이터 이동(Data Movement)을 감소시키는 것을 목표로 한다. 이러한 접근 방식은 생물학적 원리가 더욱 에너지 효율적(Energy-Efficient)이고, 적응적(Adaptive)이며, 시간적 변화에 민감하게 반응하는 인공지능의 구현에 기여할 수 있는지를 연구한다.

궁극적으로 생물학적 영감(Biological Inspiration)은 연결주의(Connectionism)와 현대 신경망 연산(Modern Neural Computation)으로의 발전을 이해하기 위한 개념적 기반(Conceptual Foundation)을 제공한다. 그 중요성은 인간의 뇌를 정확하게 복제하는 데 있는 것이 아니라, 학습(Learning), 적응(Adaptation), 분산 표현(Distributed Representation), 집단적 정보 처리(Collective Information Processing)를 지원하는 계산 원리(Computational Principle)를 식별하는 데 있다. 이러한 원리는 퍼셉트론(Perceptron), 인공신경망(Artificial Neural Network), 심층 신경망(Deep Neural Network), 현대 표현 학습(Modern Representation Learning)의 이론적 기반을 확립한다.

## 13.01 Perceptrons

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

퍼셉트론(Perceptron)은 연결주의(Connectionism)의 원리를 기반으로 하는 인공지능(Artificial Intelligence)의 초기 계산 모델(Computational Model) 중 하나이다. 생물학적 뉴런(Biological Neuron)에서 영감을 얻은 퍼셉트론은 계산 시스템(Computational System)이 내부 연결 강도(Connection Strength)를 조정함으로써 서로 다른 범주(Category)를 구별하는 방법을 학습할 수 있음을 보여준다. 명시적으로 프로그래밍된 규칙(Explicitly Programmed Rules)에 의존하는 전통적인 기호주의 시스템(Symbolic System)과 달리, 퍼셉트론은 학습 사례(Training Example)에 대한 노출을 통해 의사결정 능력(Decision-Making Capability)을 획득한다.

퍼셉트론의 역사적 기반(Historical Foundation)은 1943년 워런 매컬러(Warren McCulloch)와 월터 피츠(Walter Pitts)가 제안한 수학적 뉴런(Mathematical Neuron)에서 찾을 수 있다. 이들의 모델은 단순화된 계산 뉴런(Computational Neuron)이 상호 연결된 구조(Interconnected Structure)를 통해 논리 연산(Logical Operation)을 구현할 수 있음을 보여주었다. 이러한 개념을 바탕으로 프랭크 로젠블랫(Frank Rosenblatt)은 1957년에 퍼셉트론을 제안하고 1958년에 영향력 있는 연구 결과를 발표함으로써 적응형 계산 시스템(Adaptive Computational System)과 기계학습(Machine Learning)의 중요한 기반을 확립하였다.

퍼셉트론은 여러 개의 입력 변수(Input Variable), 이에 대응하는 수치적 가중치(Numerical Weight), 편향 항(Bias Term), 합산 메커니즘(Summation Mechanism), 활성화 함수(Activation Function)로 구성된다. 각각의 입력은 관측된 객체(Object) 또는 현상(Phenomenon)의 측정 가능한 특성이나 특징(Feature)을 나타낸다. 이에 대응하는 가중치는 해당 입력이 최종 의사결정에 기여하는 정도를 결정한다. 양의 가중치(Positive Weight)는 가중합(Weighted Sum)을 증가시키는 반면, 음의 가중치(Negative Weight)는 이를 감소시켜 모델이 서로 다른 입력 패턴(Input Pattern)을 구별할 수 있도록 한다.

퍼셉트론의 계산 연산(Computational Operation)은 각각의 입력값(Input Value)에 대응하는 가중치를 곱하고 이러한 곱의 합을 계산하는 과정에서 시작된다. 이후 가중합에 편향 항(Bias Term)을 추가함으로써 입력값과 독립적으로 의사결정 임계값(Decision Threshold)을 조정할 수 있도록 한다. 이렇게 생성된 수치적 값(Numerical Value)은 활성화 함수(Activation Function)를 통과하며, 활성화 함수는 내부 계산 결과를 특정 분류 결정(Classification Decision)을 나타내는 이산적 출력(Discrete Output)으로 변환한다.

고전적 퍼셉트론(Classical Perceptron)은 두 가지 가능한 출력값 중 하나를 생성하는 임계값 활성화 함수(Threshold Activation Function)를 사용한다. 편향을 포함한 가중합이 지정된 임계값(Threshold)에 도달하거나 이를 초과하면 퍼셉트론은 양성 분류(Positive Classification)를 생성한다. 그렇지 않으면 음성 분류(Negative Classification)를 생성한다. 이러한 메커니즘은 생물학적 뉴런 활성화(Biological Neuronal Activation)에 대한 단순화된 수학적 유사 모델(Mathematical Analogy)을 확립하지만, 생물학적 뉴런의 복잡한 전기적 및 생화학적 동역학(Electrical and Biochemical Dynamics)을 재현하지는 않는다.

기하학적 관점(Geometric Perspective)에서 퍼셉트론은 입력 관측값(Input Observation)을 두 개의 범주로 분리하는 선형 분류기(Linear Classifier)로 작동한다. 2차원 입력 데이터(Two-Dimensional Input Data)의 경우 분류 경계(Classification Boundary)는 직선(Straight Line)에 해당하며, 3차원 데이터(Three-Dimensional Data)의 경우 평면 경계(Planar Boundary)가 형성된다. 더 높은 차원의 특징 공간(Feature Space)에서는 이러한 경계가 초평면(Hyperplane)이 된다. 초평면의 방향(Orientation)과 위치(Position)는 퍼셉트론의 수치적 가중치와 편향에 의해 결정된다.

퍼셉트론 학습 알고리즘(Perceptron Learning Algorithm)은 지도학습(Supervised Learning)을 통해 모델이 내부 매개변수(Internal Parameter)를 조정할 수 있도록 한다. 학습 과정(Training Process)에서 퍼셉트론은 기대되는 분류 레이블(Classification Label)이 포함된 입력 사례(Input Example)를 수신한다. 이후 예측 출력(Predicted Output)을 계산하고 이러한 예측 결과를 기대 결과(Expected Result)와 비교한다. 분류 오류(Classification Error)가 발생하면 알고리즘은 유사한 관측값에 대해 올바른 예측을 생성할 가능성을 높이기 위해 가중치와 편향을 수정한다.

각각의 매개변수 조정(Parameter Adjustment) 크기는 개별 갱신(Update)의 규모를 제어하는 학습률(Learning Rate)의 영향을 받는다. 예측된 분류 결과가 올바르지 않으면 예측 오차(Prediction Error)와 이에 대응하는 입력값에 따라 가중치가 조정된다. 올바르게 분류된 관측값은 일반적으로 매개변수 수정(Parameter Modification)을 필요로 하지 않는다. 학습 사례에 반복적으로 노출되면서 퍼셉트론의 의사결정 경계(Decision Boundary)는 점진적으로 변화하며, 만족할 만한 분류 성능(Classification Performance)을 달성하거나 학습 종료 조건(Stopping Condition)에 도달할 때까지 이러한 과정이 지속된다.

퍼셉트론의 중요한 수학적 특성(Mathematical Property)은 퍼셉트론 수렴 정리(Perceptron Convergence Theorem)를 통해 설명된다. 이 정리는 학습 데이터(Training Data)가 선형 분리 가능(Linear Separability)한 경우, 고전적 퍼셉트론 학습 알고리즘이 유한한 횟수의 매개변수 갱신을 거쳐 분리 초평면(Separating Hyperplane)을 식별할 수 있음을 확립한다. 그러나 어떠한 선형 의사결정 경계(Linear Decision Boundary)도 범주를 올바르게 분리할 수 없는 경우, 표준 학습 알고리즘(Standard Learning Algorithm)은 안정적인 해(Stable Solution)에 도달하지 못한 채 매개변수를 지속적으로 갱신할 수 있다.

퍼셉트론의 계산적 단순성(Computational Simplicity)은 기본적인 논리 연산(Elementary Logical Operation)을 구현하는 데 적합하다. 단일 퍼셉트론(Single Perceptron)은 가중치와 편향을 적절하게 구성함으로써 논리곱(AND), 논리합(OR), 논리 부정(NOT) 함수를 표현할 수 있다. 이러한 사례는 수치적 계산(Numerical Computation)이 특정 형태의 기호 논리(Symbolic Logic)를 재현할 수 있음을 보여준다. 또한 연결주의 정보 처리(Connectionist Information Processing)와 전통적인 규칙 기반 계산 시스템(Rule-Based Computational System) 사이의 관계를 설명한다.

그러나 단층 퍼셉트론(Single-Layer Perceptron)은 가능한 모든 논리적 관계(Logical Relationship)를 표현할 수는 없다. 일반적으로 XOR이라고 알려진 배타적 논리합(Exclusive OR) 연산은 이러한 한계를 보여주는 대표적인 사례이다. 배타적 논리합의 양성 출력 패턴(Positive Output Pattern)과 음성 출력 패턴(Negative Output Pattern)은 단일 선형 의사결정 경계(Single Linear Decision Boundary)를 통해 분리될 수 없다. 이러한 한계는 가중치 조정만으로는 기반 계산 아키텍처(Computational Architecture)와 가용 표현 능력(Representational Capacity)에 의해 부과되는 제약을 극복할 수 없음을 보여준다.

1969년 마빈 민스키(Marvin Minsky)와 시모어 페퍼트(Seymour Papert)는 특정 퍼셉트론 아키텍처(Perceptron Architecture)의 능력과 한계를 수학적으로 분석한 저서인 퍼셉트론(Perceptrons)을 출판하였다. 이들의 분석은 단층 계산 모델(Single-Layer Computational Model)과 관련된 중요한 제약을 보여주었다. 비록 이들의 연구가 모든 신경망(Neural Network)이 근본적으로 복잡한 연산(Complex Computation)을 수행할 수 없다는 사실을 확립한 것은 아니었지만, 컴퓨팅 자원(Computing Resource)과 학습 방법(Training Method)의 한계와 더불어 초기 연결주의 연구(Connectionist Research)에 대한 관심이 감소하는 데 영향을 미쳤다.

다층 퍼셉트론(Multilayer Perceptron, MLP)의 발전은 단층 아키텍처(Single-Layer Architecture)가 가진 많은 한계를 극복할 수 있는 방법을 제공하였다. 중간 처리 계층(Intermediate Processing Layer)과 비선형 활성화 함수(Nonlinear Activation Function)를 도입함으로써 이러한 신경망은 비선형 의사결정 경계(Nonlinear Decision Boundary)를 구성하고 입력과 출력 사이의 더욱 복잡한 관계를 표현할 수 있다. 이후 역전파(Backpropagation)의 발전과 보편화는 상호 연결된 여러 계산 계층(Computational Layer)에 걸쳐 효율적인 매개변수 조정(Parameter Adjustment)을 가능하게 하였다.

퍼셉트론은 신경망 아키텍처(Network Architecture), 매개변수 최적화(Parameter Optimization), 표현 능력(Representational Capacity) 사이의 근본적인 관계를 이해하는 데 여전히 중요한 가치를 가진다. 퍼셉트론의 한계는 계산 복잡성(Computational Complexity)을 증가시키기 위해 개별 연결 가중치(Connection Weight)를 단순히 조정하는 것 이상의 접근 방식이 필요한 이유를 보여준다. 현대 신경망(Modern Neural Network)은 다중 계층(Multiple Layer), 미분 가능한 활성화 함수(Differentiable Activation Function), 정교한 최적화 알고리즘(Optimization Algorithm), 점점 더 강력해지는 계산 아키텍처(Computational Architecture)를 통해 이러한 원리를 확장한다.

궁극적으로 퍼셉트론(Perceptron)은 명시적으로 프로그래밍된 지능(Explicitly Programmed Intelligence)에서 경험을 통해 학습하는 계산 시스템(Computational System)으로 전환하는 근본적인 기반을 확립하였다. 비록 초기 퍼셉트론 아키텍처가 제한적인 표현력(Expressive Power)을 가지고 있지만, 가중 연결(Weighted Connection), 활성화 메커니즘(Activation Mechanism), 오차 기반 학습(Error-Driven Learning), 적응형 의사결정 경계(Adaptive Decision Boundary)의 원리는 현대 인공지능(Modern Artificial Intelligence)에 지속적으로 영향을 미치고 있다. 이러한 개념은 인공신경망(Artificial Neural Network), 심층학습(Deep Learning), 표현 학습(Representation Learning)을 이해하기 위한 필수적인 기반을 제공한다.

## 13.02 Neural Networks

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

인공신경망(Artificial Neural Network)은 연결주의(Connectionism)의 근본적인 계산 아키텍처(Computational Architecture)로, 개별 퍼셉트론(Perceptron)의 원리를 복잡한 관계를 학습할 수 있는 상호 연결된 시스템(Interconnected System)으로 확장한다. 인공신경망은 사전에 정의된 기호적 규칙(Predefined Symbolic Rules)에만 의존하는 대신, 경험을 통해 내부 매개변수(Internal Parameter)를 조정함으로써 계산 능력(Computational Capability)을 획득한다. 이러한 집단적 조직 구조(Collective Organization)는 기계가 점점 더 정교한 정보 처리 작업(Information Processing Task)을 수행할 수 있도록 한다.

인공신경망의 기본적인 계산 구성 요소(Computational Component)는 인공 뉴런(Artificial Neuron)이다. 인공 뉴런은 수치적 입력(Numerical Input)을 수신하고, 이에 대응하는 가중치(Weight)를 적용하며, 편향(Bias)을 추가한 후 활성화 함수(Activation Function)를 통해 출력을 생성한다. 생물학적 뉴런(Biological Neuron)에서 영감을 얻었지만, 인공 뉴런은 효율적인 연산을 위해 설계된 수학적 추상화(Mathematical Abstraction) 모델이다. 인공 뉴런의 중요성은 개별적인 연산보다는 상호 연결된 수많은 처리 단위(Processing Unit) 사이의 상호작용(Interaction)에서 주로 나타난다.

일반적인 신경망(Neural Network)은 입력 계층(Input Layer), 하나 이상의 은닉 계층(Hidden Layer), 출력 계층(Output Layer)으로 구성된다. 입력 계층은 외부 정보(External Information)의 수치적 표현(Numerical Representation)을 수신하며, 은닉 계층은 상호 연결된 계산 연산(Computational Operation)을 통해 이러한 표현을 변환한다. 출력 계층은 예측(Prediction), 분류(Classification) 또는 기타 수치적 결과(Numerical Result)를 생성한다. 이러한 계층적 조직 구조(Layered Organization)는 단순한 수학적 변환(Mathematical Transformation)을 기반으로 복잡한 계산 함수(Computational Function)를 구성할 수 있도록 한다.

인공 뉴런 사이의 연결에는 가중치(Weight)라고 알려진 수치적 매개변수(Numerical Parameter)가 할당된다. 이러한 가중치는 하나의 뉴런에서 생성된 출력이 다른 뉴런의 계산 활동(Computational Activity)에 얼마나 강한 영향을 미치는지를 결정한다. 편향 매개변수(Bias Parameter)는 개별 뉴런의 활성화 조건(Activation Condition)을 이동시킴으로써 추가적인 유연성(Flexibility)을 제공한다. 가중치와 편향은 함께 학습 가능한 매개변수(Trainable Parameter)를 구성하며, 신경망은 이를 통해 관측(Observation)과 경험(Experience)으로부터 학습한 관계를 부호화(Encoding)한다.

활성화 함수(Activation Function)는 신경망 연산(Neural Network Computation)에 비선형 변환(Nonlinear Transformation)을 도입한다. 비선형 활성화 함수(Nonlinear Activation Function)가 없다면 신경망의 깊이(Network Depth)와 관계없이 여러 개의 연속적인 선형 변환(Linear Transformation)은 하나의 선형 변환과 동일하게 유지된다. 대표적인 활성화 함수에는 시그모이드 함수(Sigmoid Function), 쌍곡탄젠트 함수(Hyperbolic Tangent), 정류 선형 유닛(Rectified Linear Unit, ReLU)이 포함된다. 이러한 함수는 고전적인 단층 퍼셉트론(Classical Single-Layer Perceptron)이 표현할 수 없는 비선형 관계(Nonlinear Relationship)를 신경망이 표현할 수 있도록 한다.

순방향 신경망(Feedforward Neural Network) 내부의 정보 처리는 입력 데이터(Input Data)가 연속적인 계산 계층(Computational Layer)을 통과하면서 시작된다. 각각의 계층은 이전 계층(Preceding Layer)에서 생성된 출력을 수신하고 이를 새로운 수치적 표현(Numerical Representation)으로 변환한다. 순전파(Forward Propagation)라고 알려진 이러한 과정은 신경망이 최종 출력(Final Output)을 생성할 때까지 지속된다. 추론(Inference) 과정에서 학습된 신경망(Trained Neural Network)은 내부 연결(Internal Connection)을 반드시 수정하지 않고도 이미 확립된 매개변수를 사용하여 결과를 생성한다.

신경망 학습(Neural Network Training)은 신경망이 원하는 계산 작업(Computational Task)을 수행할 수 있도록 적절한 매개변수 구성(Parameter Configuration)을 식별하는 과정을 포함한다. 손실 함수(Loss Function)는 예측 출력(Predicted Output)과 기대 결과(Expected Result) 또는 기타 학습 목표(Learning Objective) 사이의 불일치(Discrepancy)를 측정한다. 학습 과정은 신경망 매개변수(Network Parameter)를 조정함으로써 이러한 불일치를 최소화하고자 한다. 분류(Classification), 회귀(Regression), 예측(Prediction) 및 기타 학습 문제(Learning Problem)의 요구사항에 따라 서로 다른 손실 함수가 선택된다.

역전파(Backpropagation)는 개별 신경망 매개변수가 전체 손실(Overall Loss)에 어떻게 기여하는지를 계산하기 위한 체계적인 메커니즘(Systematic Mechanism)을 제공한다. 미분학(Differential Calculus)의 연쇄 법칙(Chain Rule)을 적용함으로써 역전파 알고리즘은 상호 연결된 계산 계층을 통해 기울기 정보(Gradient Information)를 역방향으로 전달한다. 이후 최적화 알고리즘(Optimization Algorithm)은 이러한 기울기를 사용하여 가중치와 편향을 갱신(Update)한다. 이러한 결합은 대규모의 학습 가능한 매개변수를 포함하는 신경망 전체에서 협응된 학습(Coordinated Learning)이 이루어지도록 한다.

신경망의 대표적인 특징 중 하나는 정보의 분산 표현(Distributed Representation)을 구성할 수 있는 능력이다. 신경망은 모든 개념(Concept)을 하나의 계산 단위(Computational Unit)에 할당하는 대신, 여러 뉴런에 걸쳐 분산된 활성화 패턴(Activation Pattern)을 통해 특성을 부호화할 수 있다. 개별 뉴런은 서로 다른 여러 개념을 표현하는 과정에 참여할 수 있으며, 복잡한 정보는 이러한 뉴런의 집단적 활동(Collective Activity)을 통해 출현한다. 이러한 원리는 유연하고 재사용 가능한 내부 표현(Reusable Internal Representation)을 지원한다.

신경망은 수행하는 계산 작업의 특성에 따라 서로 다른 아키텍처 구조(Architectural Organization)를 채택할 수 있다. 완전 연결 신경망(Fully Connected Neural Network)은 인접 계층(Adjacent Layer)의 모든 뉴런 사이에 연결을 형성하는 반면, 합성곱 신경망(Convolutional Neural Network, CNN)은 국소적 공간 관계(Local Spatial Relationship)를 활용한다. 순환 신경망(Recurrent Neural Network, RNN)은 순차적 정보(Sequential Information)를 처리하기 위해 피드백 연결(Feedback Connection)을 포함한다. 트랜스포머 아키텍처(Transformer Architecture)는 어텐션 메커니즘(Attention Mechanism)을 활용하여 입력 시퀀스(Input Sequence) 및 기타 구조화된 표현(Structured Representation) 내부의 요소 간 관계를 모델링한다.

보편 근사 정리(Universal Approximation Theorem)는 신경망의 표현 능력(Representational Capability)을 이해하기 위한 중요한 이론적 기반(Theoretical Foundation)을 제공한다. 적절한 수학적 조건(Mathematical Condition)에서 충분히 넓은 은닉 계층(Sufficiently Wide Hidden Layer)을 포함하는 순방향 신경망은 콤팩트 정의역(Compact Domain)에서 연속 함수(Continuous Function)를 임의의 정확도(Arbitrary Accuracy)로 근사할 수 있다. 그러나 이러한 이론적 능력이 효율적인 학습(Efficient Training), 계산적 실용성(Computational Practicality), 신뢰할 수 있는 일반화(Reliable Generalization), 적절한 매개변수 구성의 발견을 보장하는 것은 아니다.

일반화(Generalization)는 신경망 학습의 핵심적인 목표(Central Objective)를 나타낸다. 성공적으로 학습된 신경망은 학습 사례(Training Example)를 단순히 암기(Memorization)하는 것이 아니라, 이전에 관측하지 못한 데이터(Unseen Observation)에 대해서도 신뢰할 수 있는 출력을 생성해야 한다. 과도한 모델 복잡성(Model Complexity), 불충분한 학습 데이터(Insufficient Training Data), 부적절한 최적화(Inappropriate Optimization)는 과적합(Overfitting)을 유발할 수 있다. 정규화 기법(Regularization Technique), 검증 절차(Validation Procedure), 대표성을 갖춘 학습 데이터셋(Representative Training Dataset)은 신경망이 기존 학습 조건(Training Condition)을 넘어 작동할 수 있는 능력을 향상시키는 데 기여한다.

신경망은 뛰어난 계산 능력에도 불구하고 중요한 한계(Limitation)를 가지고 있다. 학습된 표현(Learned Representation)은 해석하기 어려울 수 있으며, 입력 데이터 분포(Input Distribution)가 학습 조건과 크게 달라지는 경우 예측의 신뢰성이 저하될 수 있다. 또한 신경망은 바람직하지 않은 통계적 상관관계(Statistical Correlation)를 학습하거나, 학습 데이터에 포함된 편향(Data Bias)을 재현하고, 정교하게 구성된 교란(Perturbation)에 민감하게 반응할 수 있다. 따라서 신경망의 신뢰성(Reliability)을 확보하기 위해서는 학습 성능(Training Performance)에만 근거한 가정이 아니라 체계적인 평가(Systematic Evaluation)가 필요하다.

연결주의(Connectionism)에서 신경망이 가지는 중요성은 분류와 예측 분야의 실용적 응용(Practical Application)을 넘어선다. 신경망은 협응된 매개변수 조정(Coordinated Parameter Adjustment)을 통해 지식 습득(Knowledge Acquisition), 적응적 행동(Adaptive Behavior), 정보 표현(Information Representation)이 출현하는 계산 프레임워크(Computational Framework)를 확립한다. 이러한 프레임워크는 심층 신경망(Deep Neural Network, DNN), 계층적 표현 학습(Hierarchical Representation Learning), 현대 기반 모델(Modern Foundation Model)의 토대를 제공하지만, 생물학적 지능(Biological Intelligence)에 대한 완전한 수학적 설명(Mathematical Explanation)과는 구별된다.

## 13.03 Deep Neural Networks

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

심층 신경망(Deep Neural Network, DNN)은 여러 계산 계층(Computational Layer)이 협력하여 복잡한 관계와 계층적 표현(Hierarchical Representation)을 학습하는 연결주의 인공지능(Connectionist AI)의 발전된 형태이다. 제한된 수의 은닉 계층(Hidden Layer)만을 포함하는 얕은 신경망(Shallow Neural Network)과 달리, 심층 신경망은 정보에 대한 연속적인 변환(Successive Transformation)을 수행한다. 이러한 아키텍처의 깊이(Architectural Depth)는 기계가 상대적으로 단순한 입력 데이터(Input Data)로부터 점점 더 추상적인 표현(Abstract Representation)을 구성할 수 있도록 한다.

심층 신경망의 근본적인 원리는 계층적 정보 처리(Hierarchical Information Processing)이다. 각각의 계산 계층은 이전 계층(Preceding Layer)으로부터 정보를 수신하고 이를 새로운 표현(Representation)으로 변환한다. 초기 계층(Early Layer)은 일반적으로 상대적으로 단순한 특성을 포착하며, 후속 계층(Subsequent Layer)은 이러한 특성을 더욱 정교한 패턴(Sophisticated Pattern)으로 결합할 수 있다. 반복적인 변환(Repeated Transformation)을 통해 심층 신경망은 얕은 아키텍처(Shallow Architecture)로 표현하기 어려운 복잡한 관계(Complex Relationship)를 표현할 수 있다.

신경망의 깊이(Network Depth)와 신경망의 너비(Network Width) 사이의 구분은 심층 신경망 아키텍처(Deep Neural Network Architecture)를 이해하는 데 중요하다. 깊이(Depth)는 연속적으로 구성된 계산 계층의 수를 의미하며, 너비(Width)는 개별 계층 내부에 존재하는 처리 단위(Processing Unit)의 수를 나타낸다. 너비를 증가시키면 표현 능력(Representational Capacity)을 확장할 수 있지만, 깊이를 증가시키면 수학적 함수(Mathematical Function)의 계층적 합성(Hierarchical Composition)이 가능해진다. 따라서 특정 복잡한 함수(Complex Function)는 더욱 깊은 계산 구조(Computational Structure)를 통해 효율적으로 표현될 수 있다.

비선형 활성화 함수(Nonlinear Activation Function)는 연속적인 계층이 비선형 변환(Nonlinear Transformation)을 구성할 수 있도록 하므로 심층 신경망의 필수적인 구성 요소이다. 비선형 연산(Nonlinear Operation)이 없다면 여러 개의 아핀 변환(Affine Transformation)은 하나의 아핀 변환과 동일하게 유지된다. 정류 선형 유닛(Rectified Linear Unit, ReLU), 가우시안 오차 선형 유닛(Gaussian Error Linear Unit, GELU), 시그모이드 함수(Sigmoid Function)와 같은 활성화 함수는 심층 아키텍처(Deep Architecture)가 입력 변수(Input Variable)와 목표 출력(Desired Output) 사이의 복잡한 관계를 포착할 수 있도록 한다.

심층 신경망의 학습(Deep Neural Network Training)은 상호 연결된 수많은 매개변수(Parameter)의 협응된 최적화(Coordinated Optimization)에 의존한다. 순전파(Forward Propagation) 과정에서 입력 정보(Input Information)는 연속적인 계산 계층을 통과하여 예측(Prediction)을 생성한다. 손실 함수(Loss Function)는 학습 목표(Learning Objective)에 따라 이러한 예측을 평가한다. 이후 역전파(Backpropagation)는 매개변수의 기울기(Parameter Gradient)를 계산하며, 최적화 알고리즘(Optimization Algorithm)은 이러한 기울기를 활용하여 신경망의 가중치(Network Weight)를 조정하고 성능(Performance)을 향상시킨다.

심층 신경망과 관련된 역사적인 기술적 과제(Technical Challenge) 중 하나는 기울기 소실 문제(Vanishing Gradient Problem)이다. 역전파 과정에서 기울기(Gradient)는 수많은 계산 계층을 통과하면서 점진적으로 작아질 수 있다. 결과적으로 초기 계층은 충분한 학습 신호(Learning Signal)를 수신하지 못할 수 있으며, 이로 인해 효과적인 매개변수 최적화(Parameter Optimization)가 어려워진다. 반대로 기울기 폭발(Exploding Gradient)은 지나치게 큰 매개변수 갱신(Parameter Update)을 발생시켜 불안정한 학습(Unstable Training)과 수치적 문제(Numerical Difficulty)를 초래할 수 있다.

여러 아키텍처 및 수학적 혁신(Architectural and Mathematical Innovation)은 이러한 학습 문제를 극복하는 데 기여하였다. 개선된 가중치 초기화(Weight Initialization), 정류 활성화 함수(Rectified Activation Function), 정규화 기법(Normalization Technique), 잔차 연결(Residual Connection)은 더욱 안정적인 정보 전파(Information Propagation)와 기울기 전파(Gradient Propagation)를 촉진한다. 잔차 연결은 정보가 특정 계산 변환(Computational Transformation)을 우회할 수 있도록 하여 더욱 깊은 아키텍처가 유용한 표현(Useful Representation)을 보존하고, 점점 더 복잡해지는 신경망을 성공적으로 최적화할 수 있도록 지원한다.

합성곱 신경망(Convolutional Neural Network, CNN)은 시각 정보 처리(Visual Information Processing)에서 심층 계층적 아키텍처(Deep Hierarchical Architecture)의 효과성을 보여준다. 초기 합성곱 계층(Convolutional Layer)은 일반적으로 경계선(Edge), 방향성(Orientation), 질감(Texture)과 같은 국소적 특성(Local Feature)을 식별한다. 중간 계층(Intermediate Layer)은 이러한 특성을 더욱 복잡한 공간적 패턴(Spatial Pattern)으로 결합하며, 더 깊은 계층(Deeper Layer)은 객체 관련 표현(Object-Related Representation)을 포착할 수 있다. 이러한 계층적 조직 구조(Hierarchical Organization)는 이미지 분류(Image Classification), 객체 검출(Object Detection), 분할(Segmentation), 시각적 인지(Visual Perception)를 지원한다.

심층 신경망은 순차적 정보(Sequential Information)와 문맥적 정보(Contextual Information)의 처리도 지원한다. 심층 순환 아키텍처(Deep Recurrent Architecture)는 연속적인 관측값(Successive Observation) 사이의 관계를 표현하기 위해 내부 상태(Internal State)를 포함하며, 트랜스포머 아키텍처(Transformer Architecture)는 여러 개의 어텐션 기반 계산 계층(Attention-Based Computational Layer)을 활용한다. 이러한 아키텍처는 점점 더 정교한 문맥적 표현(Contextual Representation)을 가능하게 하며, 자연어 처리(Natural Language Processing, NLP), 음성 인식(Speech Recognition), 시계열 분석(Time-Series Analysis), 멀티모달 정보 처리(Multimodal Information Processing) 분야의 응용을 지원한다.

심층 신경망의 대표적인 장점 중 하나는 자동 특징 추출(Automatic Feature Extraction)을 수행할 수 있는 능력이다. 전통적인 기계학습 시스템(Traditional Machine Learning System)은 특정 분야의 전문 지식(Domain-Specific Knowledge)을 통해 구성된 수작업 설계 특징(Manually Designed Feature)에 의존하는 경우가 많다. 반면 심층 아키텍처는 학습 데이터(Training Data)로부터 유용한 내부 표현(Internal Representation)을 직접 학습한다. 이러한 능력은 수작업 특징 공학(Handcrafted Feature Engineering)에 대한 의존성을 감소시키지만, 아키텍처 설계(Architectural Design), 데이터 준비(Data Preparation), 학습 목표(Learning Objective)는 여전히 신중하게 고려되어야 한다.

심층 신경망의 표현력(Expressive Power)은 수많은 수학적 변환(Mathematical Transformation)의 합성(Composition)에서 비롯된다. 복잡한 함수는 연속적인 계산 계층에 걸쳐 분산된 중간 연산(Intermediate Operation)으로 분해될 수 있다. 이러한 합성적 구조(Compositional Structure)는 신경망이 학습된 특징(Learned Feature)을 재사용하고 점점 더 정교한 관계를 구성할 수 있도록 한다. 그럼에도 불구하고 더 깊은 아키텍처(Architectural Depth)가 향상된 정확도(Accuracy), 효율성(Efficiency), 일반화(Generalization)를 자동으로 보장하는 것은 아니다.

심층 신경망의 실질적인 성공(Practical Success)은 컴퓨팅 인프라(Computational Infrastructure)의 발전에 크게 영향을 받아왔다. 그래픽 처리 장치(Graphics Processing Unit, GPU), 텐서 처리 장치(Tensor Processing Unit, TPU), 특수 목적 인공지능 가속기(Specialized AI Accelerator)는 대규모 행렬 연산(Large-Scale Matrix Operation)을 위한 병렬 연산 능력(Parallel Computational Capability)을 제공한다. 효율적인 소프트웨어 프레임워크(Software Framework) 및 분산 학습 기법(Distributed Training Technique)과 결합된 이러한 기술은 수백만 개에서 수십억 개에 이르는 학습 가능한 매개변수(Trainable Parameter)를 포함하는 신경망의 최적화를 가능하게 한다.

심층 신경망이 기존 학습 조건(Original Training Condition)을 넘어 신뢰성 있게 작동하기 위해서는 효과적인 일반화 메커니즘(Generalization Mechanism)이 필요하다. 과도한 표현 능력(Excessive Representational Capacity)은 신경망이 전이 가능한 지식(Transferable Knowledge)을 획득하지 못한 채 학습 관측값(Training Observation)을 암기하도록 만들 수 있다. 가중치 감쇠(Weight Decay), 드롭아웃(Dropout), 데이터 증강(Data Augmentation), 조기 종료(Early Stopping)와 같은 기법은 과적합(Overfitting)을 완화하는 데 기여한다. 독립적인 검증(Independent Validation)과 시험(Testing)은 이전에 관측하지 못한 조건(Unseen Condition)에서의 성능을 평가하기 위해 여전히 필수적이다.

심층 신경망은 뛰어난 능력에도 불구하고 해석 가능성(Interpretability), 계산 비용(Computational Cost), 강건성(Robustness), 데이터 의존성(Data Dependence)과 관련된 중요한 한계를 가지고 있다. 내부 표현은 상호 연결된 수많은 매개변수에 걸쳐 분산되어 있으므로 개별적인 의사결정(Individual Decision)을 설명하기 어렵다. 또한 심층 신경망은 의도하지 않은 통계적 상관관계(Unintended Statistical Correlation)를 활용하거나, 익숙하지 않은 환경(Unfamiliar Environment), 데이터 분포 변화(Distribution Shift), 적대적 교란(Adversarial Perturbation)에 직면했을 때 신뢰할 수 없는 예측(Unreliable Prediction)을 생성할 수 있다.

궁극적으로 심층 신경망(Deep Neural Network)은 계층적 변환(Hierarchical Transformation)과 협응된 매개변수 최적화(Coordinated Parameter Optimization)를 통해 복잡한 정보 처리(Complex Information Processing)가 출현하는 계산 프레임워크(Computational Framework)를 확립한다. 심층 신경망의 발전은 인공 뉴런(Artificial Neuron)과 분산 연산(Distributed Computation)의 원리를 대규모 학습 아키텍처(Large-Scale Learning Architecture)로 확장한 연결주의(Connectionism)의 중요한 진보를 나타낸다. 이러한 원리는 현대 표현 학습(Modern Representation Learning), 기반 모델(Foundation Model), 신경망 규모 확장 법칙(Neural Network Scaling Laws)에 관한 연구의 토대를 제공한다.

## 13.04 Representation Learning

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

표현 학습(Representation Learning)은 계산 시스템(Computational System)이 데이터로부터 유용한 내부 정보 표현(Internal Information Representation)을 직접 발견할 수 있도록 하는 연결주의 인공지능(Connectionist AI)의 핵심 원리이다. 표현 학습은 수작업으로 정의된 특징(Manually Defined Feature)이나 기호적 설명(Symbolic Description)에만 의존하는 대신, 상호 연결된 계산 매개변수(Computational Parameter)의 최적화(Optimization)를 통해 신경망이 내재된 구조(Underlying Structure), 관계(Relationship), 패턴(Pattern)을 식별할 수 있도록 한다.

표현(Representation)은 특정 학습 목표(Learning Objective)와 관련된 특성을 보존하는 정보의 계산적 부호화(Computational Encoding)를 의미한다. 이미지(Image), 오디오 신호(Audio Signal), 텍스트 시퀀스(Text Sequence), 센서 측정값(Sensor Measurement)과 같은 원시 관측값(Raw Observation)은 종종 중복 정보(Redundant Information)와 복잡한 관계를 포함한다. 표현 학습은 이러한 관측값을 분류(Classification), 예측(Prediction), 추론(Reasoning), 생성(Generation), 의사결정(Decision-Making)을 용이하게 하는 구조화된 수치적 형태(Structured Numerical Form)로 변환한다.

전통적인 기계학습(Traditional Machine Learning) 접근 방식은 인간 전문가(Human Expert)가 관련 입력 특성(Input Feature)을 수작업으로 식별하고 구성하는 특징 공학(Feature Engineering)에 의존하는 경우가 많다. 이러한 접근 방식은 명확하게 정의된 분야(Well-Defined Domain)에서 효과적일 수 있지만, 상당한 분야별 전문 지식(Domain Knowledge)을 요구하며 중요한 관계를 간과할 수 있다. 표현 학습은 계산 시스템이 대표성을 갖춘 학습 데이터(Representative Training Data)에 노출됨으로써 유용한 특징을 발견할 수 있도록 하여 이러한 의존성(Dependency)을 감소시킨다.

인공신경망(Artificial Neural Network)은 상호 연결된 계층(Interconnected Layer)에 걸쳐 분산된 연속적인 계산 변환(Successive Computational Transformation)을 통해 표현 학습을 지원한다. 각각의 계층은 학습된 가중치(Learned Weight), 편향(Bias), 활성화 함수(Activation Function)를 사용하여 입력을 새로운 내부 표현(Internal Representation)으로 변환한다. 학습 과정(Training Process)에서 이러한 변환은 학습 목표에 따라 점진적으로 최적화되며, 이를 통해 신경망은 유용한 정보를 포함하는 특성(Informative Feature)을 강조하는 동시에 관련성이 낮은 변동(Irrelevant Variation)을 억제할 수 있다.

계층적 표현 학습(Hierarchical Representation Learning)은 심층 신경망(Deep Neural Network, DNN)에서 특히 중요하다. 초기 계산 계층(Early Computational Layer)은 일반적으로 상대적으로 단순한 특성을 포착하는 반면, 더 깊은 계층(Deeper Layer)은 이러한 특성을 점점 더 추상적인 패턴(Abstract Pattern)으로 결합한다. 예를 들어, 시각 인식 시스템(Visual Recognition System)에서는 국소적인 경계선(Local Edge)과 질감(Texture)이 연속적인 계산 연산(Computational Operation)을 통해 형상(Shape), 객체 구성 요소(Object Component), 완전한 객체(Complete Object)에 대한 표현으로 변환될 수 있다.

분산 표현(Distributed Representation)은 연결주의 학습(Connectionist Learning)의 또 다른 근본적인 특징이다. 신경망은 각각의 개념(Concept)을 독립된 계산 단위(Isolated Computational Unit)에 할당하는 대신, 상호 연결된 수많은 뉴런(Neuron)에 걸쳐 분산된 활성화 패턴(Activation Pattern)을 통해 정보를 부호화한다. 개별 처리 단위(Processing Unit)는 여러 표현에 기여할 수 있으며, 이를 통해 신경망은 학습된 특성(Learned Feature)을 재사용하고 내부 활성화(Internal Activation)의 조합을 통해 복잡한 관계를 표현할 수 있다.

임베딩(Embedding)은 이산적 정보(Discrete Information) 또는 연속적 정보(Continuous Information)를 다차원 벡터 공간(Multidimensional Vector Space) 내부에 부호화하는 수치적 표현(Numerical Representation)이다. 단어(Word), 이미지(Image), 객체(Object) 및 기타 개체(Entity)는 학습 과정에서 획득한 특성을 기하학적 관계(Geometric Relationship)로 반영하는 벡터(Vector)로 표현될 수 있다. 학습 목표에 따라 유사한 개체는 표현 공간(Representation Space) 내에서 서로 인접한 영역에 위치할 수 있으며, 이를 통해 유사도 측정(Similarity Measurement), 정보 검색(Information Retrieval), 지식 조직화(Knowledge Organization)를 지원한다.

잠재 표현(Latent Representation)은 직접적으로 측정 가능한 속성(Measurable Property)에 반드시 대응하지 않으면서 관측 데이터(Observed Data)의 내재된 특성(Underlying Characteristic)을 포착하는 내부 변수(Internal Variable)를 의미한다. 잠재 공간(Latent Space)은 학습된 관계에 따라 복잡한 관측값을 조직화할 수 있는 계산 환경(Computational Environment)을 제공한다. 이러한 공간의 차원성(Dimensionality)과 구조(Structure)는 모델이 불필요한 복잡성(Complexity)과 중복성(Redundancy)을 감소시키면서 관련 정보를 얼마나 효과적으로 보존할 수 있는지에 영향을 미친다.

지도 표현 학습(Supervised Representation Learning)은 레이블이 지정된 학습 사례(Labeled Training Example)를 사용하여 내부 특징(Internal Feature)의 발견을 유도한다. 신경망은 이미지 분류(Image Classification) 또는 수치 예측(Numerical Prediction)과 같이 사전에 정의된 작업(Predefined Task)의 성능을 향상시키기 위해 내부 표현을 최적화한다. 이러한 표현은 특정 목표(Specific Objective)에 대해 매우 효과적일 수 있지만, 과도한 특화(Excessive Specialization)는 서로 다른 작업(Task), 환경(Environment), 데이터 분포(Data Distribution)로 전이될 때 그 유용성을 감소시킬 수 있다.

비지도 표현 학습(Unsupervised Representation Learning)은 인간이 명시적으로 제공하는 분류 레이블(Classification Label)에 의존하지 않고 의미 있는 구조(Meaningful Structure)를 발견하고자 한다. 예를 들어, 오토인코더(Autoencoder)는 입력 관측값(Input Observation)을 부호화(Encoding)하고 부호화된 형태(Encoded Form)로부터 이를 재구성(Reconstruction)함으로써 내부 표현을 학습한다. 아키텍처 제약 조건(Architectural Constraint)과 학습 목표에 따라 이러한 표현은 차원 축소(Dimensionality Reduction)를 수행하면서 중요한 패턴을 포착할 수 있으며, 데이터 압축(Data Compression)과 이상 탐지(Anomaly Detection)를 지원한다.

자기지도학습(Self-Supervised Learning)은 가용 데이터(Available Data)로부터 학습 목표를 직접 구성함으로써 표현 학습을 확장한다. 모델은 누락된 정보(Missing Information)를 예측하거나, 손상된 관측값(Corrupted Observation)을 재구성하거나, 입력 데이터의 서로 다른 부분 사이에 존재하는 관계를 식별하는 방법을 학습할 수 있다. 이러한 접근 방식은 신경망이 대량의 비레이블 데이터(Unlabeled Data)로부터 유용한 표현을 획득할 수 있도록 하며, 현대 언어 모델(Language Model), 비전 모델(Vision Model), 멀티모달 모델(Multimodal Model)의 중요한 기반을 확립한다.

대조 학습(Contrastive Learning)은 선택된 관련 관측값(Related Observation)이 표현 공간 내에서 유사한 영역에 위치하도록 유도하는 동시에 관련성이 없는 관측값(Unrelated Observation)과 구별되도록 함으로써 표현을 학습한다. 이러한 관계는 데이터 증강(Data Augmentation), 쌍을 이루는 관측값(Paired Observation), 문맥적 정보(Contextual Information)를 통해 확립될 수 있다. 대조 학습의 효과성(Effectiveness)은 이러한 관계가 후속 응용 분야(Downstream Application)와 관련된 의미적 특성(Semantic Characteristic)과 구조적 특성(Structural Characteristic)을 얼마나 정확하게 반영하는지에 따라 달라진다.

전이학습(Transfer Learning)은 재사용 가능한 표현(Reusable Representation)의 실질적인 가치를 보여준다. 충분히 광범위한 데이터셋(Broad Dataset)을 사용하여 학습된 신경망은 여러 후속 작업(Downstream Task)에서도 유용하게 활용될 수 있는 내부 특징을 획득할 수 있다. 이러한 표현은 미세조정(Fine-Tuning)을 통해 적응시키거나 특징 추출기(Feature Extractor)로 직접 활용할 수 있다. 효과적인 지식 전이(Knowledge Transfer)는 학습 비용(Training Cost)과 레이블 데이터 요구량(Labeled Data Requirement)을 감소시킬 수 있지만, 분야 간의 상당한 차이(Domain Difference)는 그 효과성을 제한할 수 있다.

멀티모달 표현 학습(Multimodal Representation Learning)은 서로 다른 감각적 또는 계산적 양식(Modality)에서 비롯된 정보 사이에 의미 있는 관계를 확립하고자 한다. 이미지(Image), 텍스트(Text), 오디오(Audio), 비디오(Video), 물리적 센서 관측값(Physical Sensor Observation)은 공유 표현 공간(Shared Representation Space) 또는 상호 연결된 표현 공간(Interconnected Representation Space) 내부에 부호화될 수 있다. 이러한 통합(Integration)은 교차 모달 검색(Cross-Modal Retrieval), 문맥적 이해(Contextual Understanding), 멀티모달 생성(Multimodal Generation), 환경 인지(Environmental Perception)를 언어(Language) 및 행동(Action)과 결합하는 지능형 시스템(Intelligent System)을 지원한다.

학습된 표현(Learned Representation)의 품질(Quality)은 아키텍처 설계(Architectural Design), 학습 데이터(Training Data), 최적화 방법(Optimization Method), 선택된 학습 목표에 따라 달라진다. 신경망은 바람직하지 않은 편향(Undesirable Bias), 관련성이 낮은 상관관계(Irrelevant Correlation), 기존 학습 환경(Training Environment)을 벗어났을 때 일반화되지 않는 특성을 부호화할 수 있다. 또한 분산 표현이 반드시 인간이 해석할 수 있는 개념(Human-Interpretable Concept)이나 인과관계(Causal Relationship)에 대응하는 것은 아니므로, 신뢰할 수 있는 배포(Reliable Deployment)를 위해서는 체계적인 평가(Systematic Evaluation)가 필수적이다.

궁극적으로 표현 학습(Representation Learning)은 수작업으로 명시된 지식 구조(Manually Specified Knowledge Structure)에서 계산적으로 획득된 내부 정보 모델(Computationally Acquired Internal Information Model)로 전환하는 근본적인 기반을 확립한다. 연결주의(Connectionism)의 관점에서 표현 학습은 상호 연결된 처리 단위가 학습(Learning)과 일반화(Generalization)를 지원하는 추상화(Abstraction)를 집단적으로 발견할 수 있음을 보여준다. 이러한 원리는 심층학습(Deep Learning), 기반 모델(Foundation Model), 신경망 규모 확장(Neural Network Scaling)을 통해 표현 능력(Representational Capability)이 어떻게 발전하는지에 관한 연구의 토대를 제공한다.

## 13.05 Scaling Laws

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

규모 확장 법칙(Scaling Laws)은 신경망(Neural Network)의 성능과 신경망 개발에 사용되는 계산 자원(Computational Resource) 사이의 경험적 관계(Empirical Relationship)를 설명한다. 연결주의 인공지능(Connectionist AI)에서 이러한 관계는 모델 크기(Model Size), 학습 데이터(Training Data), 계산 자원이 증가함에 따라 학습 능력(Learning Capability)이 어떻게 발전하는지를 이해하기 위한 정량적 프레임워크(Quantitative Framework)를 제공한다. 규모 확장 법칙은 대규모 신경망 아키텍처(Large-Scale Neural Architecture)를 설계하고 최적화하기 위한 중요한 기반이 되었다.

신경망 규모 확장(Neural Network Scaling)의 근본적인 원리는 적절한 조건에서 가용 자원(Available Resource)을 증가시키면 학습 성능(Learning Performance)이 체계적으로 향상될 수 있다는 것이다. 더 큰 신경망은 일반적으로 더 높은 표현 능력(Representational Capacity)을 가지며, 더 큰 데이터셋(Dataset)은 모델을 더욱 다양한 패턴(Pattern)과 관계(Relationship)에 노출시킨다. 추가적인 계산 자원은 더욱 광범위한 최적화(Optimization)를 가능하게 하며, 이러한 능력이 학습(Training)을 통해 발전할 수 있도록 한다.

많은 신경망 규모 확장 관계(Neural Network Scaling Relationship)는 수학적 멱법칙(Mathematical Power Law)을 사용하여 근사할 수 있다. 이러한 관계는 모델 매개변수(Model Parameter), 데이터셋 크기(Dataset Size), 계산 예산(Computational Budget)이 증가함에 따라 예측 오차(Prediction Error) 또는 학습 손실(Training Loss)이 어떻게 감소하는지를 설명한다. 실험적으로 검증된 범위(Experimentally Validated Range) 내에서 멱법칙적 거동(Power-Law Behavior)은 연구자가 규모가 작고 계산 비용이 낮은 실험에서 획득한 관측 결과를 사용하여 더 큰 모델의 성능을 추정할 수 있도록 한다.

모델 규모 확장(Model Scaling)은 신경망 내부의 학습 가능한 매개변수(Trainable Parameter) 수를 증가시키는 것을 의미한다. 추가적인 매개변수는 복잡한 관계(Complex Relationship)를 부호화(Encoding)하고, 분산 표현(Distributed Representation)을 구성하며, 정교한 수학적 함수(Mathematical Function)를 근사하는 모델의 능력을 확장할 수 있다. 그러나 충분한 학습 데이터나 효과적인 최적화 없이 매개변수 수(Parameter Count)를 증가시키면 비효율적인 자원 활용(Resource Utilization)과 제한적인 일반화(Generalization) 성능 향상을 초래할 수 있다.

데이터 규모 확장(Data Scaling)은 학습 성능과 학습 과정에서 활용할 수 있는 정보의 양 사이의 관계를 다룬다. 더 큰 데이터셋은 신경망을 더욱 다양한 관측값(Observation), 문맥적 관계(Contextual Relationship), 통계적 패턴(Statistical Pattern)에 노출시킬 수 있다. 그러나 데이터 품질(Data Quality), 다양성(Diversity), 관련성(Relevance), 중복성(Duplication)은 학습 결과(Learning Outcome)에 상당한 영향을 미친다. 품질이 낮거나 반복적인 데이터(Repetitive Data)의 양을 증가시키는 것이 반드시 비례적인 성능 향상(Proportional Performance Improvement)을 가져오는 것은 아니다.

연산 규모 확장(Compute Scaling)은 계산 자원의 투입량(Computational Expenditure)이 신경망 학습과 성능에 어떠한 영향을 미치는지를 연구한다. 계산 예산(Computational Budget)은 일반적으로 부동소수점 연산량(Floating-Point Operations, FLOPs), 가속기 활용률(Accelerator Utilization), 학습 시간(Training Duration)을 통해 표현된다. 가용 계산 자원을 증가시키면 연구자는 더 큰 아키텍처(Architecture)를 학습시키고, 추가적인 관측값을 처리하며, 더 많은 최적화 단계(Optimization Step)를 수행할 수 있다. 그러나 계산 자원의 배분(Compute Allocation) 방식은 그 효과성(Effectiveness)에 큰 영향을 미친다.

모델 크기, 데이터셋 크기, 계산 자원 사이의 상호작용(Interaction)은 연산 최적 학습(Compute-Optimal Training)의 개념을 확립한다. 연산 최적 접근 방식(Compute-Optimal Approach)은 각각의 자원을 독립적으로 최대화하는 대신, 지정된 계산 예산 내에서 적절한 균형(Balance)을 확보하고자 한다. 과도한 매개변수와 불충분한 학습 데이터를 가진 모델은 훨씬 더 많은 양의 대표성 있는 정보(Representative Information)를 사용하여 학습된 상대적으로 작은 모델보다 낮은 성능을 나타낼 수 있다.

2020년 카플란(Kaplan)과 동료 연구자들이 발표한 연구는 신경망 언어 모델(Neural Language Model)에서 체계적인 규모 확장 관계를 보여주었다. 이들의 실험은 언어 모델링 손실(Language Modeling Loss), 매개변수 수(Parameter Count), 데이터셋 크기(Dataset Size), 학습 연산량(Training Compute) 사이에 존재하는 예측 가능한 관계(Predictable Relationship)를 식별하였다. 이러한 연구 결과는 점점 더 큰 언어 모델(Language Model)의 개발을 촉진하였으며, 경험적 규모 확장 분석(Empirical Scaling Analysis)을 대규모 학습 실험(Large-Scale Training Experiment)을 계획하기 위한 중요한 방법론(Methodology)으로 확립하였다.

2022년 호프만(Hoffmann)과 동료 연구자들은 친칠라 언어 모델(Chinchilla Language Model)의 개발을 통해 수정된 연산 최적 규모 확장 권고사항(Compute-Optimal Scaling Recommendation)을 제시하였다. 이들의 연구 결과는 기존의 많은 대규모 언어 모델(Large Language Model, LLM)이 매개변수 수에 비해 불충분하게 학습(Undertraining)되었음을 나타냈다. 이러한 연구는 모델 매개변수와 학습 토큰(Training Token) 사이에 계산 자원을 더욱 균형 있게 배분함으로써 유사한 계산 예산(Comparable Computational Budget)에서도 성능을 향상시킬 수 있음을 보여주었다.

규모 확장 법칙은 심층 신경망(Deep Neural Network, DNN) 내부의 분산 표현(Distributed Representation) 발전에도 영향을 미친다. 아키텍처의 규모가 확대되고 학습 데이터셋이 더욱 다양해짐에 따라 모델은 점점 더 정교한 내부 표현(Internal Representation)을 획득할 수 있다. 이러한 표현은 더욱 광범위한 문맥적 이해(Contextual Understanding), 특징 재사용(Feature Reuse), 여러 작업에 걸친 지식 전이(Transfer Across Tasks)를 지원할 수 있다. 그러나 예측 손실(Predictive Loss)의 개선이 모든 인지 능력(Cognitive Capability)의 상응하는 향상을 반드시 보장하는 것은 아니다.

신경망 규모 확장과 창발적 능력(Emergent Capability) 사이의 관계는 여전히 중요한 연구 주제(Research Question)이다. 특정 능력은 모델이 일정 수준의 규모 또는 성능에 도달한 이후에만 관찰되는 것처럼 나타난다. 그러나 외견상 급격한 전환(Abrupt Transition)은 평가 지표(Evaluation Metric), 작업 정의(Task Definition), 측정 임계값(Measurement Threshold)에서 비롯될 수도 있다. 따라서 창발적 행동(Emergent Behavior)은 모델 크기의 증가에 따라 자동으로 발생한다고 가정하기보다는 체계적인 실험(Systematic Experimentation)을 통해 연구되어야 한다.

규모 확장 법칙은 동일한 수준의 절대적 성능 향상(Absolute Performance Improvement)을 달성하기 위해 점점 더 많은 자원 투자(Resource Investment)가 요구되는 수확 체감(Diminishing Returns) 현상을 나타내는 경우가 많다. 이러한 특성은 인공지능 개발(Artificial Intelligence Development)에 중요한 경제적 제약(Economic Constraint)과 공학적 제약(Engineering Constraint)을 발생시킨다. 따라서 연구자는 기대되는 성능 향상(Expected Performance Gain)이 하드웨어 인프라(Hardware Infrastructure), 전력 소비(Electricity Consumption), 학습 시간(Training Time), 운영 자원(Operational Resource)에 대한 추가적인 지출을 정당화할 수 있는지를 평가해야 한다.

아키텍처 혁신(Architectural Innovation)은 계산 자원 투입량과 모델 성능 사이의 실질적인 관계(Practical Relationship)를 변화시킬 수 있다. 전문가 혼합 아키텍처(Mixture-of-Experts Architecture, MoE), 희소 연산(Sparse Computation), 효율적인 어텐션 메커니즘(Efficient Attention Mechanism), 개선된 최적화 기법(Optimization Technique)은 계산 효율성(Computational Efficiency)을 향상시킬 수 있다. 이러한 혁신은 인공지능의 발전이 가용 자원의 확대뿐만 아니라, 가용 자원을 활용하는 메커니즘(Mechanism)의 개선에도 의존한다는 사실을 보여준다.

추론 시점 규모 확장(Inference-Time Scaling)은 연산 규모 확장의 개념을 기존 학습 과정(Original Training Process) 이후로 확장한다. 추론(Inference) 과정에서 추가적인 계산 자원을 활용하면 반복적 개선(Iterative Refinement), 후보 생성(Candidate Generation), 탐색(Search), 검증(Verification), 더욱 광범위한 추론 절차(Reasoning Procedure)를 지원할 수 있다. 이러한 접근 방식의 효과성은 모델 능력(Model Capability), 작업 특성(Task Characteristic), 평가 메커니즘(Evaluation Mechanism)에 따라 달라진다. 따라서 이러한 규모 확장 특성(Scaling Behavior)은 전통적인 학습 시점 규모 확장 법칙(Training-Time Scaling Laws)과 구별되어야 한다.

규모 확장 법칙은 지능(Intelligence)에 대한 보편적인 수학적 보장(Universal Mathematical Guarantee)이 아니라 경험적 경향(Empirical Trend)을 설명하기 때문에 중요한 한계(Limitation)를 가지고 있다. 특정 아키텍처, 데이터셋, 연산 조건(Computational Regime)에서 관찰된 관계는 상당히 다른 조건에서는 유효하게 유지되지 않을 수 있다. 또한 예측 손실(Prediction Loss)의 감소가 사실적 신뢰성(Factual Reliability), 인과적 이해(Causal Understanding), 강건한 추론(Robust Reasoning), 범용 인공지능(Artificial General Intelligence, AGI)의 확보를 자동으로 의미하는 것은 아니다.

궁극적으로 규모 확장 법칙(Scaling Laws)은 연결주의 인공지능(Connectionist AI)의 발전에 대한 정량적 관점(Quantitative Perspective)을 확립한다. 규모 확장 법칙은 표현 능력(Representational Capacity), 데이터 가용성(Data Availability), 최적화(Optimization), 컴퓨팅 인프라(Computational Infrastructure)를 통합된 실험적 프레임워크(Unified Experimental Framework) 내부에서 연결한다. 그 중요성은 규모 확장 자체의 한계를 명확하게 이해하는 동시에 자원 배분(Resource Allocation)과 아키텍처 개발(Architectural Development)의 방향을 제시하는 데 있으며, 더욱 효율적이고 신뢰할 수 있으며 높은 능력을 갖춘 학습 시스템(Learning System)의 발전을 위한 기반을 확립한다.
