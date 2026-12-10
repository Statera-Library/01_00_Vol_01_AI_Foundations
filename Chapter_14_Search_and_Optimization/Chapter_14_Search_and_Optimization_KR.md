**Volume 00.01. AI Foundations**

# 14. Search and Optimization

## 14.00 Search Algorithms

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

탐색 알고리즘(Search Algorithms)은 인공지능(Artificial Intelligence) 시스템이 가능한 대안들을 체계적으로 탐색하여 해결책을 발견할 수 있도록 하는 기본적인 계산 메커니즘(Computational Mechanism)이다. 지능형 시스템(Intelligent System)은 사전에 정의된 정답에만 의존하는 대신 후보 상태(Candidate State)를 검토하고, 실행 가능한 행동을 평가하며, 원하는 목표에 도달하기 위한 경로를 식별한다. 탐색(Search)은 문제 해결(Problem Solving), 추론(Reasoning), 계획(Planning), 의사결정(Decision-Making), 최적화(Optimization)를 위한 수학적·계산적 기반을 제공한다.

탐색 문제(Search Problem)는 일반적으로 초기 상태(Initial State), 상태 공간(State Space), 실행 가능한 행동 집합(Action Set), 전이 모델(Transition Model), 목표 조건(Goal Condition), 경로 비용 함수(Path Cost Function)로 정의된다. 초기 상태는 시작 구성을 나타내며, 상태 공간은 문제 내에서 접근할 수 있는 모든 가능한 구성을 포함한다. 전이 모델은 행동이 상태를 어떻게 변화시키는지 결정하고, 목표 조건은 만족스러운 해결책에 도달했는지를 판단한다.

상태 공간(State Space)은 그래프(Graph) 또는 탐색 트리(Search Tree)로 표현할 수 있으며, 노드(Node)는 상태 또는 경로에 대응하고 간선(Edge)은 상태 사이의 전이를 나타낸다. 탐색 알고리즘은 선택된 노드를 확장(Node Expansion)하여 추가적인 가능성을 발견한다. 탐색 경계(Frontier)는 생성되었지만 아직 확장되지 않은 노드를 포함하며, 탐색 완료 집합(Explored Set)은 이전에 방문한 상태를 기록할 수 있다. 효과적인 탐색 경계 관리(Frontier Management)와 중복 탐지(Duplicate Detection)는 불필요한 계산과 반복적인 탐색을 줄이는 데 기여한다.

비정보 탐색 알고리즘(Uninformed Search Algorithms)은 목표까지 남아 있는 거리나 비용에 대한 문제별 추정 정보를 사용하지 않고 상태 공간을 탐색한다. 너비 우선 탐색(Breadth-First Search, BFS)은 깊이가 증가하는 순서대로 노드를 탐색하므로 얕은 깊이에 존재하는 해결책을 발견하는 데 적합하다. 깊이 우선 탐색(Depth-First Search, DFS)은 다른 가능성으로 돌아가기 전에 개별 분기를 깊게 탐색한다. 이러한 방법들은 계산 복잡도(Computational Complexity), 메모리 소비량(Memory Consumption), 완전성(Completeness), 해결책의 품질(Solution Quality) 사이에서 서로 다른 상충 관계(Trade-off)를 보여준다.

균일 비용 탐색(Uniform-Cost Search, UCS)은 탐색 깊이가 아닌 누적 비용(Accumulated Cost)을 기준으로 경로의 우선순위를 결정함으로써 체계적인 탐색을 확장한다. 행동 비용(Action Cost)에 관한 적절한 조건이 충족되면 최소 비용 해결책(Minimum-Cost Solution)을 식별할 수 있다. 반복적 깊이 증가 탐색(Iterative Deepening Search)은 깊이 제한(Depth Limit)을 점진적으로 증가시키면서 깊이 제한 탐색(Depth-Limited Search)을 반복적으로 수행한다. 이를 통해 적절한 조건에서 깊이 우선 탐색의 상대적으로 낮은 메모리 요구량과 너비 우선 탐색의 완전성을 결합할 수 있다.

정보 기반 탐색 알고리즘(Informed Search Algorithms)은 휴리스틱 함수(Heuristic Function)를 활용하여 상태 공간 내에서 유망한 영역으로 탐색을 유도한다. 휴리스틱(Heuristic)은 후보 상태와 원하는 목표 사이에 남아 있는 비용이나 거리를 추정한다. 탐욕적 최선 우선 탐색(Greedy Best-First Search)은 유리한 휴리스틱 추정값을 가진 상태에 우선순위를 부여함으로써 탐색 시간을 단축할 수 있다. 그러나 휴리스틱 예측에 지나치게 의존하면 전체적으로 더 우수한 해결책을 제공하는 대안 경로(Alternative Path)를 간과할 수 있다.

A\\\* 탐색 알고리즘(A\\\* Search Algorithm)은 특정 상태에 도달하기까지 누적된 비용과 해당 상태에서 목표까지 도달하는 데 필요한 추정 비용을 결합한다. 평가 함수(Evaluation Function)는 일반적으로 f(n) = g(n) + h(n)으로 표현되며, g(n)은 실제 경로 비용(Actual Path Cost)을 나타내고 h(n)은 휴리스틱 추정값(Heuristic Estimate)을 나타낸다. 허용적 휴리스틱(Admissible Heuristic)과 반복 상태(Repeated State)에 대한 올바른 처리를 포함한 적절한 가정이 충족되면, A\\\* 탐색은 불필요한 탐색을 줄이면서 최적 해결책(Optimal Solution)을 발견할 수 있다.

휴리스틱 설계(Heuristic Design)는 탐색 효율성(Search Efficiency)을 결정하는 데 핵심적인 역할을 수행한다. 허용적 휴리스틱(Admissible Heuristic)은 실제 최소 잔여 비용(True Minimum Remaining Cost)을 절대로 과대평가하지 않으며, 일관적 휴리스틱(Consistent Heuristic)은 인접 상태(Neighboring State)와 전이 비용(Transition Cost) 사이의 특정 관계를 만족한다. 휴리스틱은 단순화된 문제 표현(Simplified Problem Representation), 기하학적 거리(Geometric Distance), 도메인 지식(Domain Knowledge), 학습된 예측 모델(Learned Predictive Model)을 활용하여 구성할 수 있다. 더욱 유용한 정보를 제공하는 휴리스틱은 평가해야 하는 상태의 수를 상당히 감소시킬 수 있다.

탐색 알고리즘은 일반적으로 완전성(Completeness), 최적성(Optimality), 시간 복잡도(Time Complexity), 공간 복잡도(Space Complexity)를 기준으로 평가된다. 완전성은 특정 조건에서 해결책이 존재할 경우 알고리즘이 이를 발견할 수 있는지를 나타내며, 최적성은 반환된 해결책이 가능한 최상의 비용을 달성하는지를 나타낸다. 시간 복잡도와 공간 복잡도는 각각 계산 및 메모리 요구량을 설명하며, 이러한 요구량은 탐색 공간(Search Space)의 분기 계수(Branching Factor)와 깊이(Depth)가 증가함에 따라 급격하게 증가하는 경우가 많다.

지역 탐색 알고리즘(Local Search Algorithms)은 상태 공간을 통과하는 전체 경로를 명시적으로 구성하기보다는 후보 구성(Candidate Configuration)을 개선하는 방식으로 문제 해결에 접근한다. 언덕 오르기 알고리즘(Hill Climbing)은 목적 함수(Objective Function)를 개선하는 인접 구성을 반복적으로 선택하지만, 지역 최적점(Local Optimum)이나 평탄 영역(Plateau)에 갇힐 수 있다. 모의 담금질(Simulated Annealing)은 선택 과정에 제어된 무작위성(Controlled Randomness)을 도입하여 일시적으로 열등한 구성을 수용함으로써 대안적인 영역을 탐색할 수 있도록 한다.

제약 충족 문제(Constraint Satisfaction Problem, CSP)는 탐색 알고리즘의 또 다른 중요한 응용 분야를 나타낸다. 이러한 문제는 사전에 정의된 제약 조건(Constraint)을 만족시키면서 변수(Variable)에 값을 할당하는 과정을 포함한다. 역추적 탐색(Backtracking Search)은 가능한 값의 할당을 체계적으로 탐색하고, 불일치(Inconsistency)가 발견되면 이전 결정을 되돌린다. 제약 전파(Constraint Propagation)와 변수 순서 결정 휴리스틱(Variable-Ordering Heuristic)은 실질적인 탐색 공간을 축소하여 일정 계획(Scheduling), 자원 할당(Resource Allocation), 구성 설정(Configuration), 논리적 추론(Logical Reasoning)에서의 성능을 향상시킨다.

적대적 탐색(Adversarial Search)은 여러 에이전트(Agent)가 서로 경쟁하는 목표를 추구하는 환경을 대상으로 한다. 미니맥스 알고리즘(Minimax Algorithm)은 상대 에이전트가 취할 수 있는 대응을 고려하여 대안 행동을 평가하며, 알파-베타 가지치기(Alpha-Beta Pruning)는 최종 의사결정에 영향을 미칠 수 없는 분기를 제거한다. 몬테카를로 트리 탐색(Monte Carlo Tree Search, MCTS)은 반복적인 표본 추출(Sampling)을 통해 대안 행동의 가치를 추정하며, 규모가 크고 복잡한 환경에서 의사결정을 수행하기 위한 실용적인 접근 방법을 제공한다.

현대 인공지능(Modern Artificial Intelligence)은 전통적인 탐색(Classical Search)을 기계학습(Machine Learning) 및 신경망(Neural Network)과 점차 통합하고 있다. 학습된 휴리스틱(Learned Heuristic), 정책 신경망(Policy Network), 가치 함수(Value Function)는 계산 요구량을 줄이면서 유망한 행동으로 탐색을 유도할 수 있다. 로봇공학(Robotics)에서 탐색은 자율주행(Navigation), 동작 계획(Motion Planning), 작업 실행(Task Execution)을 지원한다. 언어 모델(Language Model)과 자율 에이전트(Autonomous Agent)에서는 후보 생성(Candidate Generation), 추론(Reasoning), 도구 선택(Tool Selection), 대안 행동 시퀀스(Alternative Action Sequence)의 평가를 지원할 수 있다.

탐색(Search)과 최적화(Optimization)는 모두 계산적 제약 조건(Computational Constraint) 아래에서 다양한 대안을 탐색한다는 점에서 밀접한 관계를 가진다. 전통적으로 탐색은 실행 가능한 해결책(Feasible Solution)이나 경로를 발견하는 데 중점을 두는 반면, 최적화는 목적 함수를 최대화(Maximization)하거나 최소화(Minimization)하는 구성을 식별하는 데 중점을 둔다. 이러한 관계는 경사 하강법(Gradient Descent), 진화 알고리즘(Evolutionary Algorithms), 베이지안 최적화(Bayesian Optimization), 강화 기반 탐색(Reinforcement-Based Search), 메타 최적화(Meta-Optimization)를 이해하기 위한 개념적 기반을 제공한다.

궁극적으로 탐색 알고리즘(Search Algorithms)은 지능(Intelligence)을 수동적인 정보 처리(Passive Information Processing)에서 목표 지향적 계산 탐색(Goal-Directed Computational Exploration)으로 전환한다. 탐색 알고리즘의 효과는 문제 표현(Problem Representation), 평가 함수(Evaluation Function), 탐색 전략(Exploration Strategy), 사용 가능한 계산 자원(Computational Resources)에 따라 달라진다. 체계적 탐색(Systematic Search), 확률적 추론(Probabilistic Reasoning), 학습된 표현(Learned Representation)의 지속적인 통합은 더욱 적응적(Adaptive)이고 효율적(Efficient)이며 자율적(Autonomous)인 인공지능 시스템을 개발하기 위한 필수적인 기반을 제공한다.

## 14.01 Gradient Descent

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

경사 하강법(Gradient Descent)은 인공지능(Artificial Intelligence) 시스템이 모델 매개변수(Model Parameter)를 반복적으로 조정하여 성능을 향상시킬 수 있도록 하는 기본적인 최적화 알고리즘(Optimization Algorithm)이다. 개별 상태나 후보 해결책을 탐색하는 이산 탐색 알고리즘(Discrete Search Algorithm)과 달리, 경사 하강법은 주로 연속 매개변수 공간(Continuous Parameter Space)에서 작동한다. 목적 함수(Objective Function)를 감소시키는 방향을 식별하고, 더 낮은 오차(Error) 또는 비용(Cost)을 가지는 구성으로 점진적으로 이동한다.

경사 하강법의 수학적 기반은 미분학(Differential Calculus)과 함수(Function) 및 도함수(Derivative) 사이의 관계에 기초한다. 기울기(Gradient)는 개별 매개변수에 대해 목적 함수가 어떻게 변화하는지를 설명하는 편미분(Partial Derivative)의 벡터(Vector)를 나타낸다. 기울기는 국소적으로 가장 가파르게 증가하는 방향을 가리키며, 음의 기울기(Negative Gradient)는 유클리드 거리 척도(Euclidean Metric)에서 국소적으로 가장 가파르게 감소하는 방향을 나타낸다.

기계학습(Machine Learning)에서 목적 함수는 일반적으로 모델의 예측값(Prediction)과 기대 결과(Expected Outcome) 사이의 차이를 측정하는 손실 함수(Loss Function)로 표현된다. 가중치(Weight)와 편향(Bias)을 포함하는 모델 매개변수는 학습 시스템(Learning System)의 동작을 결정한다. 경사 하강법은 기울기를 반복적으로 계산하고 이러한 매개변수를 갱신함으로써 손실 함수를 최소화하며, 모델이 학습 데이터(Training Data) 내에서 유용한 관계를 발견할 수 있도록 한다.

표준 경사 하강법 갱신 규칙(Gradient Descent Update Rule)은 θ(t+1) = θ(t) − η∇J(θ(t))로 표현된다. 여기서 θ는 모델 매개변수(Model Parameter), η는 학습률(Learning Rate), ∇J는 목적 함수의 기울기(Gradient of Objective Function)를 나타낸다. 각 반복 과정(Iteration)은 기울기와 반대 방향으로 매개변수를 수정한다. 적절한 최적화 조건(Optimization Condition)이 충족되면 이러한 갱신 규칙을 반복적으로 적용하여 목적 함수의 값을 점진적으로 감소시킬 수 있다.

학습률(Learning Rate)은 각 매개변수 갱신의 크기를 결정하는 핵심적인 하이퍼파라미터(Hyperparameter)이다. 지나치게 높은 학습률은 최적화 과정(Optimization Process)이 바람직한 해결책을 지나치거나, 진동(Oscillation)하거나, 발산(Divergence)하도록 만들 수 있다. 반대로 지나치게 낮은 학습률은 느린 수렴(Convergence)과 비효율적인 계산 자원 활용(Computational Resource Utilization)을 초래할 수 있다. 따라서 적절한 학습률 선택(Learning Rate Selection)은 안정적이고 효율적인 모델 학습(Model Training)에 필수적이다.

배치 경사 하강법(Batch Gradient Descent)은 각 매개변수 갱신을 수행하기 전에 전체 학습 데이터셋(Training Dataset)을 사용하여 기울기를 계산한다. 이러한 접근 방식은 고정된 데이터셋과 목적 함수에 대해 결정론적 기울기 추정값(Deterministic Gradient Estimate)을 제공한다. 그러나 매 반복 과정에서 대규모 데이터셋을 처리하려면 상당한 계산 자원(Computational Resources)과 메모리 대역폭(Memory Bandwidth)이 필요할 수 있다. 따라서 배치 경사 하강법은 대규모 인공지능 모델(Large-Scale AI Model)을 학습할 때 실용성이 감소한다.

확률적 경사 하강법(Stochastic Gradient Descent, SGD)은 데이터셋에서 선택된 개별 학습 샘플(Training Sample)을 사용하여 모델 매개변수를 갱신한다. 개별 기울기 추정값에는 상당한 잡음(Noise)이 포함될 수 있지만, 빈번한 매개변수 갱신은 계산 효율성(Computational Efficiency)을 향상시키고 지속적인 학습(Continuous Learning)을 가능하게 한다. 확률적 변동(Stochastic Fluctuation)은 최적화 과정이 목적 함수 지형(Objective Landscape)의 일부 불리한 영역에서 벗어나는 데 도움을 줄 수 있지만, 전역 최적 해결책(Global Optimal Solution)으로의 수렴을 보장하지는 않는다.

미니배치 경사 하강법(Mini-Batch Gradient Descent)은 비교적 작은 학습 데이터 부분집합(Training Data Subset)에서 기울기를 계산함으로써 배치 경사 하강법과 확률적 경사 하강법의 특성을 결합한다. 이러한 접근 방식은 기울기 추정 정확도(Gradient Estimation Accuracy), 계산 효율성(Computational Efficiency), 메모리 소비량(Memory Consumption) 사이의 균형을 제공한다. 미니배치 처리(Mini-Batch Processing)는 그래픽 처리 장치(Graphics Processing Unit, GPU)와 기타 인공지능 가속기(AI Accelerator)에서 병렬 계산(Parallel Computation)을 가능하게 하므로 현대 심층학습(Deep Learning) 시스템의 표준적인 기술로 활용된다.

최적화 지형(Optimization Landscape)은 경사 하강법의 동작에 상당한 영향을 미친다. 볼록 목적 함수(Convex Objective Function)는 적절한 기울기 기반 알고리즘(Gradient-Based Algorithm)이 전역 최적 해결책에 접근할 수 있도록 하는 특성을 가진다. 그러나 심층 신경망(Deep Neural Network, DNN)은 일반적으로 안장점(Saddle Point), 평탄 영역(Flat Region), 지역 최솟값(Local Minimum), 복잡한 곡률(Curvature)을 포함하는 비볼록 목적 함수(Nonconvex Objective Function)를 가진다. 이러한 특성은 고차원 매개변수 공간(High-Dimensional Parameter Space)에서 최적화를 훨씬 더 어렵게 만든다.

모멘텀 기반 최적화(Momentum-Based Optimization)는 이전 매개변수 갱신에서 얻은 정보를 활용하여 전통적인 경사 하강법을 개선한다. 모멘텀(Momentum)은 연속적인 반복 과정에서 기울기 정보를 누적함으로써 지속적인 하강 방향(Descent Direction)으로의 이동을 가속하고, 기울기가 가파른 차원에서 발생하는 진동을 감소시킨다. 네스테로프 가속 기울기(Nesterov Accelerated Gradient, NAG)는 예상되는 매개변수 위치(Anticipated Parameter Position)에서 기울기를 평가하는 방식으로 이러한 개념을 확장하여 최적화 과정에서 더욱 민감하고 효과적인 조정을 가능하게 한다.

적응형 기울기 방법(Adaptive Gradient Method)은 개별 모델 매개변수에 대한 실질적인 학습률(Effective Learning Rate)을 자동으로 조정한다. 아다그라드(AdaGrad)는 제곱 기울기(Squared Gradient)를 누적하여 매개변수별 갱신 크기를 조정하며, 알엠에스프롭(RMSProp)은 이동 평균(Moving Average)을 사용하여 과도한 학습률 감소(Learning Rate Decay)를 완화한다. 아담(Adam)은 기울기의 1차 모멘트(First-Order Moment)와 2차 모멘트(Second-Order Moment)에 대한 추정값을 결합하여 다양한 신경망 아키텍처(Neural Network Architecture)와 학습 작업(Learning Task)에 효율적인 최적화 메커니즘을 제공한다.

경사 하강법은 다층 신경망(Multilayer Neural Network) 전체에서 기울기를 효율적으로 계산하는 역전파(Backpropagation)와 밀접한 관계를 가진다. 역전파는 미분의 연쇄 법칙(Chain Rule of Differentiation)을 적용하여 개별 매개변수가 최종 손실 함수(Final Loss Function)에 어떠한 영향을 미치는지를 결정한다. 역전파가 학습에 필요한 기울기를 계산하는 역할을 수행하는 반면, 경사 하강법과 그 변형 알고리즘(Algorithm Variant)은 계산된 기울기를 활용하여 모델 매개변수를 어떻게 수정할 것인지를 결정한다.

심층학습 최적화(Deep Learning Optimization)는 특히 긴 계산 경로(Long Computational Path)를 포함하는 아키텍처에서 기울기 소실(Vanishing Gradient)과 기울기 폭주(Exploding Gradient) 문제에 빈번하게 직면한다. 기울기 소실은 특정 신경망 계층(Network Layer)의 매개변수 갱신 크기를 감소시키는 반면, 기울기 폭주는 지나치게 큰 매개변수 갱신과 수치적 불안정성(Numerical Instability)을 발생시킨다. 적절한 매개변수 초기화(Parameter Initialization), 정규화 기법(Normalization Technique), 잔차 연결(Residual Connection), 기울기 절단(Gradient Clipping)은 이러한 문제를 완화하는 데 기여한다.

학습률 스케줄링(Learning Rate Scheduling)은 전체 학습 과정에서 학습률을 변화시킴으로써 최적화 성능을 추가적으로 향상시킨다. 준비 단계 전략(Warmup Strategy)은 학습 초기 단계에서 학습률을 점진적으로 증가시키는 반면, 감소 스케줄(Decay Schedule)은 최적화가 진행됨에 따라 학습률을 감소시킨다. 코사인 어닐링(Cosine Annealing)과 성능 기반 스케줄링(Performance-Based Scheduling)은 초기 단계의 신속한 탐색(Exploration)과 후기 학습 단계에서 점차 정밀해지는 매개변수 조정(Parameter Adjustment) 사이의 균형을 유지하기 위한 추가적인 메커니즘을 제공한다.

경사 하강법은 학습된 모델(Trained Model)이 이전에 관찰하지 못한 데이터(Unseen Data)에 대해 효과적으로 일반화(Generalization)할 수 있음을 자동으로 보장하지 않는다. 학습 손실(Training Loss)을 과도하게 최적화하면 과적합(Overfitting)이 발생할 수 있으므로, 검증(Validation)과 규제화(Regularization)는 기계학습의 필수적인 구성 요소가 된다. 가중치 감쇠(Weight Decay), 조기 종료(Early Stopping), 데이터 증강(Data Augmentation), 적절한 모델 평가(Model Evaluation)는 최적화 성능(Optimization Performance)과 일반화 능력(Generalization Capability), 강건성(Robustness), 실질적인 신뢰성(Practical Reliability) 사이의 균형을 유지하는 데 기여한다.

기울기 기반 최적화(Gradient-Based Optimization)는 신경망 학습(Neural Network Training)을 넘어 로봇공학(Robotics), 강화학습(Reinforcement Learning), 컴퓨터 비전(Computer Vision), 과학적 계산(Scientific Computing), 공학 설계(Engineering Design)로 확장된다. 이러한 최적화는 시스템이 제어 정책(Control Policy)을 최적화하고, 물리적 매개변수(Physical Parameter)를 추정하며, 예측 모델(Predictive Model)을 개선하고, 미분 가능한 의사결정 과정(Differentiable Decision-Making Process)을 향상시킬 수 있도록 한다. 경사 하강법은 진화 알고리즘(Evolutionary Algorithms), 베이지안 최적화(Bayesian Optimization), 기타 탐색 방법(Search Method)과 함께 적응형 인공지능(Adaptive Artificial Intelligence)을 구현하기 위한 핵심적인 계산 기반(Computational Foundation)을 확립한다.

## 14.02 Evolutionary Algorithms

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

진화 알고리즘(Evolutionary Algorithms)은 생물학적 진화(Biological Evolution)와 자연선택(Natural Selection)에서 영감을 얻은 개체군 기반 최적화 방법(Population-Based Optimization Method)이다. 수학적 기울기(Mathematical Gradient)에 의존하거나 가능한 모든 해결책을 체계적으로 조사하는 대신, 이러한 알고리즘은 연속적인 세대(Generation)에 걸쳐 후보 해결책(Candidate Solution)의 개체군을 생성하고 평가하며 수정한다. 주요 목적은 복잡하고 비선형적(Nonlinear)이며 잠재적으로 고차원적인 탐색 공간(High-Dimensional Search Space)에서 점차 효과적인 해결책을 발견하는 것이다.

진화 연산(Evolutionary Computation)의 기본 원리는 생물학적 개체군(Biological Population)이 유전(Inheritance), 변이(Variation), 선택(Selection)을 통해 환경 조건(Environmental Condition)에 적응한다는 관찰에서 비롯된다. 계산 시스템(Computational System)은 잠재적인 해결책을 개체군 내의 개별 개체(Individual)로 표현함으로써 이러한 메커니즘을 재현한다. 유리한 특성(Favorable Characteristic)을 보유한 개체는 후속 세대(Subsequent Generation)에 기여할 수 있는 더 많은 기회를 부여받으며, 이를 통해 개체군의 전체 적합도(Overall Fitness)가 점진적으로 향상된다.

진화 알고리즘은 일반적으로 무작위 방식(Random Initialization)이나 도메인 특화 지식(Domain-Specific Knowledge)을 활용하여 후보 해결책의 개체군을 초기화하는 것으로 시작한다. 각 개체는 자신의 특성과 의사결정 변수(Decision Variable)를 정의하는 인코딩 방식(Encoding Scheme)을 사용하여 표현된다. 일반적인 표현 방식에는 이진 문자열(Binary String), 실수값 벡터(Real-Valued Vector), 순열(Permutation), 기호 표현식(Symbolic Expression), 계산 그래프(Computational Graph)가 포함된다. 표현 방식(Representation)의 선택은 탐색 효율성(Search Efficiency)과 해결책의 품질(Solution Quality)에 상당한 영향을 미친다.

적합도 함수(Fitness Function)는 각 후보 해결책이 최적화 목표(Optimization Objective)를 얼마나 효과적으로 충족하는지를 평가한다. 적합도 함수는 문제별 요구사항(Problem-Specific Requirement)을 진화적 선택(Evolutionary Selection)을 유도하는 수치적 측정값(Numerical Measurement)으로 변환한다. 응용 분야에 따라 적합도는 예측 정확도(Prediction Accuracy), 에너지 효율성(Energy Efficiency), 제조 비용(Manufacturing Cost), 구조적 신뢰성(Structural Reliability), 운영 성능(Operational Performance)을 나타낼 수 있다. 부적절하게 설계된 적합도 함수는 외형상 수치적인 개선이 이루어지더라도 바람직하지 않은 해결책을 유도할 수 있다.

선택 메커니즘(Selection Mechanism)은 어떤 개체가 후속 세대에 유전 정보(Genetic Information)를 전달할 것인지를 결정한다. 룰렛 휠 선택(Roulette Wheel Selection)은 상대적 적합도(Relative Fitness)에 따라 선택 확률을 할당하며, 토너먼트 선택(Tournament Selection)은 무작위로 표본 추출된 개체들을 비교한다. 순위 기반 선택(Rank-Based Selection)은 절대 적합도 값(Absolute Fitness Value)이 아닌 개체군 내의 상대적 순위를 활용한다. 우수한 해결책의 보존과 충분한 개체군 다양성(Population Diversity) 사이의 균형을 유지하기 위해 선택 압력(Selection Pressure)을 신중하게 제어해야 한다.

교차(Crossover)와 돌연변이(Mutation)는 진화적 개체군(Evolutionary Population)에 변이를 도입한다. 교차는 여러 부모 해결책(Parent Solution)의 정보를 결합하여 유익한 특성을 물려받을 수 있는 자손(Offspring)을 생성한다. 돌연변이는 개별 개체의 표현에 무작위 변경(Random Modification)을 도입하여 이전에 조사하지 않았던 영역을 탐색할 수 있도록 한다. 이러한 메커니즘은 기존 해결책의 활용(Exploitation)과 새로운 가능성의 탐색(Exploration) 사이의 균형을 유지하고, 조기 수렴(Premature Convergence)을 방지하는 데 기여한다.

유전 알고리즘(Genetic Algorithms, GA)은 가장 널리 알려진 진화적 최적화 기술(Evolutionary Optimization Technique) 중 하나이다. 유전 알고리즘은 전통적으로 후보 해결책을 염색체(Chromosome)로 표현하고, 선택(Selection), 교차(Crossover), 돌연변이(Mutation)를 적용하여 연속적인 개체군을 생성한다. 유전 알고리즘은 기존의 기울기 기반 방법(Gradient-Based Method)을 적용할 수 없거나 적합하지 않은 조합 최적화(Combinatorial Optimization), 일정 계획(Scheduling), 특징 선택(Feature Selection), 공학 설계(Engineering Design) 분야에서 특히 유용하다.

진화 전략(Evolution Strategies, ES)은 돌연변이(Mutation), 재조합(Recombination), 선택(Selection)을 통한 연속적인 수치 매개변수(Continuous Numerical Parameter)의 최적화에 중점을 둔다. 일반적으로 CMA-ES로 알려진 공분산 행렬 적응 진화 전략(Covariance Matrix Adaptation Evolution Strategy)은 후보 해결책을 생성하는 데 사용되는 확률 분포(Probability Distribution)를 적응적으로 조정한다. CMA-ES는 의사결정 변수 사이의 관계를 학습함으로써 목적 함수(Objective Function)의 명시적인 도함수(Explicit Derivative)를 요구하지 않고도 복잡한 최적화 지형(Optimization Landscape)을 효율적으로 탐색할 수 있다.

차분 진화(Differential Evolution, DE)는 주로 연속 탐색 공간(Continuous Search Space)을 대상으로 설계된 또 다른 개체군 기반 최적화 방법이다. 차분 진화는 기존 개체군의 구성원과 선택된 개체 사이의 차이에 배율을 적용한 값을 결합하여 후보 해결책을 생성한다. 이러한 차이(Difference)는 개체군의 분포(Population Distribution)와 탐색 방향(Search Direction)에 관한 적응적 정보(Adaptive Information)를 제공한다. 차분 진화는 비교적 간단한 구현 방식과 다양한 비선형 최적화 문제(Nonlinear Optimization Problem)에서 나타나는 효과적인 성능으로 높은 평가를 받는다.

유전 프로그래밍(Genetic Programming, GP)은 진화 연산의 적용 범위를 매개변수 최적화(Parameter Optimization)에서 계산 구조(Computational Structure)의 자동 생성으로 확장한다. 후보 해결책은 수학적 표현식(Mathematical Expression), 실행 가능한 프로그램(Executable Program), 의사결정 트리(Decision Tree), 제어 정책(Control Policy)을 나타낼 수 있다. 진화 연산자(Evolutionary Operator)는 이러한 구조를 수정하여 적합도를 향상시킨다. 따라서 유전 프로그래밍은 자동화된 알고리즘 발견(Automated Algorithm Discovery), 기호 회귀(Symbolic Regression), 해석 가능한 모델링(Interpretable Modeling), 새로운 계산 전략(Computational Strategy)의 생성을 지원한다.

다목적 진화 알고리즘(Multi-Objective Evolutionary Algorithms, MOEA)은 서로 충돌할 가능성이 있는 복수의 목적(Multiple Objectives)을 포함하는 최적화 문제를 해결한다. 이러한 방법은 모든 측면에서 우수한 단일 해결책을 식별하는 대신, 파레토 최적 대안(Pareto-Optimal Alternative)의 집합을 근사적으로 도출한다. 비지배 정렬 유전 알고리즘 II(Non-Dominated Sorting Genetic Algorithm II, NSGA-II)와 같은 알고리즘은 파레토 전선(Pareto Front)을 향한 수렴(Convergence)과 해결책의 다양성(Solution Diversity) 사이의 균형을 유지한다. 이를 통해 의사결정자는 성능(Performance), 비용(Cost), 안전성(Safety), 효율성(Efficiency), 기타 요구사항 사이의 상충 관계(Trade-off)를 검토할 수 있다.

개체군 다양성(Population Diversity)은 효과적인 진화적 탐색(Evolutionary Exploration)을 유지하는 데 필수적이다. 개체들이 지나치게 유사해지면 알고리즘은 차선의 해결책(Suboptimal Solution)으로 조기에 수렴할 수 있다. 니칭(Niching), 적합도 공유(Fitness Sharing), 적응형 돌연변이(Adaptive Mutation), 개체군 재시작(Population Restart)을 포함하는 다양성 보존 기법(Diversity Preservation Technique)은 대안적인 탐색 방향을 유지하는 데 기여한다. 그러나 과도한 무작위성(Randomness)은 유망한 해결책(Promising Solution)을 효율적으로 개선하는 알고리즘의 능력을 저하시킬 수도 있다.

진화 알고리즘은 목적 함수가 불연속적(Discontinuous)이거나, 미분 불가능(Nondifferentiable)하거나, 잡음(Noisy)을 포함하거나, 수학적으로 표현하기 어려운 경우 상당한 이점을 제공한다. 개체군 기반 아키텍처(Population-Based Architecture)는 병렬 평가(Parallel Evaluation)를 지원하며, 이산 변수(Discrete Variable), 연속 변수(Continuous Variable), 혼합 변수(Mixed Variable)를 포함하는 최적화 문제를 처리할 수 있다. 그럼에도 불구하고 이러한 알고리즘은 상당한 계산 자원(Computational Resources)을 요구할 수 있으며, 특히 적합도 평가(Fitness Evaluation)에 비용이 많이 드는 시뮬레이션(Simulation), 실험(Experiment), 물리적 시험(Physical Testing)이 포함되는 경우 더욱 그러하다.

현대 인공지능(Modern Artificial Intelligence)은 진화 연산(Evolutionary Computation)을 기계학습(Machine Learning) 및 기울기 기반 최적화(Gradient-Based Optimization)와 점차 결합하고 있다. 신경 진화(Neuroevolution)는 진화적 메커니즘(Evolutionary Mechanism)을 신경망 아키텍처(Neural Network Architecture), 매개변수(Parameter), 학습 구성(Learning Configuration)에 적용한다. 하이브리드 최적화 시스템(Hybrid Optimization System)은 진화적 탐색을 활용하여 유망한 구성을 식별하고, 경사 하강법(Gradient Descent)을 활용하여 미분 가능한 매개변수(Differentiable Parameter)를 정밀하게 조정할 수 있다. 이를 통해 광범위한 탐색(Broad Exploration)과 효율적인 국소 개선(Local Improvement)을 결합할 수 있다.

로봇공학(Robotics)과 자율 시스템(Autonomous System)에서 진화 알고리즘은 기계 설계(Mechanical Design), 이동 동작 최적화(Locomotion Optimization), 궤적 생성(Trajectory Generation), 제어기 조정(Controller Tuning), 행동 적응(Behavioral Adaptation)을 지원한다. 후보 해결책은 시뮬레이션 환경(Simulation Environment)에서 평가될 수 있으며, 이후 선택된 구성에 대해 물리적 검증(Physical Validation)이 수행된다. 그러나 시뮬레이션 환경과 실제 환경 사이의 차이로 인해 강건성(Robustness), 안전 제약 조건(Safety Constraint), 불확실성(Uncertainty), 시뮬레이션과 현실 사이의 격차(Simulation-to-Reality Gap)를 신중하게 고려해야 한다.

진화 알고리즘(Evolutionary Algorithms)은 인공지능에서 적응형 탐색(Adaptive Search)과 최적화(Optimization)를 구현하기 위한 중요한 계산 기반(Computational Foundation)을 확립한다. 진화 알고리즘의 효과는 표현 설계(Representation Design), 적합도 평가(Fitness Evaluation), 개체군 다양성(Population Diversity), 계산 자원(Computational Resources), 종료 기준(Termination Criteria)에 따라 달라진다. 경사 하강법(Gradient Descent), 베이지안 최적화(Bayesian Optimization), 강화 기반 탐색(Reinforcement-Based Search), 메타 최적화(Meta-Optimization)와 함께 진화 연산은 지능형 시스템(Intelligent System)이 기존의 해석적 방법(Analytical Method)을 넘어 효과적인 해결책을 발견할 수 있는 능력을 확장한다.

## 14.03 Bayesian Optimization

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

베이지안 최적화(Bayesian Optimization)는 목적 함수(Objective Function)를 평가하는 데 많은 계산 비용(Computational Cost)과 시간이 소요되거나 실험적으로 평가하기 어려운 상황에서 효과적인 해결책을 발견하도록 설계된 순차적 최적화 방법론(Sequential Optimization Methodology)이다. 도함수 정보(Derivative Information)에 의존하는 경사 하강법(Gradient Descent)과 달리, 베이지안 최적화는 목적 함수의 확률적 표현(Probabilistic Representation)을 구성하고 이를 활용하여 다음에 평가해야 할 후보 해결책(Candidate Solution)을 결정한다.

베이지안 최적화의 기본 원리는 제한된 수의 관측값(Observation)을 통해 알려지지 않은 목적 함수(Unknown Objective Function)를 학습하는 것이다. 알고리즘은 의사결정 변수(Decision Variable)와 목적 함수 값(Objective Value) 사이의 관계를 추정하는 확률적 대리 모델(Probabilistic Surrogate Model)을 유지한다. 추가적인 관측값이 확보되면 모델은 예측값(Prediction)과 불확실성 추정값(Uncertainty Estimate)을 갱신하여 후속 평가(Subsequent Evaluation)를 수행할 위치에 대해 점차 더 많은 정보에 기반한 의사결정을 가능하게 한다.

베이지안 최적화는 목적 함수의 내부 수학적 구조(Internal Mathematical Structure)가 알려지지 않았거나 접근할 수 없는 블랙박스 최적화 문제(Black-Box Optimization Problem)에 특히 적합하다. 이러한 문제는 기계학습 하이퍼파라미터 조정(Machine Learning Hyperparameter Tuning), 공학 시뮬레이션(Engineering Simulation), 과학적 실험(Scientific Experiment), 산업 공정 최적화(Industrial Process Optimization)에서 빈번하게 발생한다. 이러한 환경에서는 단 한 번의 목적 함수 평가에도 상당한 계산 자원(Computational Resources)이나 물리적 실험(Physical Experimentation)이 필요할 수 있다.

대리 모델(Surrogate Model)은 실제 목적 함수에 대한 저비용 근사 모델(Inexpensive Approximation)을 제공하기 때문에 베이지안 최적화의 핵심 구성 요소(Core Component)를 나타낸다. 알고리즘은 수많은 후보 구성(Candidate Configuration)에 대해 원래의 목적 함수를 반복적으로 평가하는 대신 대리 모델의 예측값(Surrogate Prediction)을 활용하여 유망한 영역(Promising Region)을 식별한다. 효과적인 대리 모델은 기대 목적 함수 값(Expected Objective Value)과 예측 불확실성(Predictive Uncertainty)을 모두 추정하여 제한된 평가 예산(Evaluation Budget) 내에서 효율적인 탐색을 지원한다.

가우시안 프로세스(Gaussian Process, GP)는 전통적인 베이지안 최적화에서 가장 널리 사용되는 대리 모델 중 하나이다. 가우시안 프로세스는 사용 가능한 관측값과 사전 가정(Prior Assumption)에 부합하는 가능한 함수들에 대한 확률 분포(Probability Distribution)를 정의한다. 또한 기대 목적 함수 값을 나타내는 예측 평균(Predictive Mean)과 불확실성을 나타내는 예측 분산(Predictive Variance)을 제공한다. 이러한 통계적 특성(Statistical Property)을 통해 최적화 알고리즘은 유망한 해결책과 충분히 탐색되지 않은 영역을 구분할 수 있다.

일반적으로 커널(Kernel)이라고 불리는 공분산 함수(Covariance Function)는 가우시안 프로세스 내에서 서로 다른 위치의 관측값이 상호 간에 어떠한 영향을 미치는지를 결정한다. 빈번하게 사용되는 커널에는 방사 기저 함수 커널(Radial Basis Function Kernel, RBF Kernel)과 마테른 커널(Matérn Kernel)이 포함된다. 커널 선택(Kernel Selection)은 탐색 공간(Search Space) 전반의 평활성(Smoothness), 상관관계(Correlation), 변동성(Variability)에 관한 가정에 영향을 미친다. 부적절한 커널 가정(Kernel Assumption)은 예측 정확도(Predictive Accuracy)를 감소시키고 최적화 성능(Optimization Performance)에 부정적인 영향을 미칠 수 있다.

베이지안 최적화는 새로운 관측값이 확보될 때마다 대리 모델을 갱신하기 위해 베이지안 추론(Bayesian Inference)을 적용한다. 사전 분포(Prior Distribution)는 목적 함수에 대한 초기 가정(Initial Assumption)을 나타내며, 가능도(Likelihood)는 관측된 측정값(Observed Measurement)이 이러한 가정과 어떻게 관련되는지를 설명한다. 사후 분포(Posterior Distribution)는 사전 지식(Prior Knowledge)과 누적된 증거(Accumulated Evidence)를 결합하여 갱신된 확률적 표현(Updated Probabilistic Representation)을 생성하고, 이를 통해 후속 최적화 의사결정(Subsequent Optimization Decision)을 유도한다.

획득 함수(Acquisition Function)는 실제 목적 함수를 사용하여 어떤 후보 구성을 평가해야 하는지를 결정한다. 획득 함수는 대리 모델의 예측값과 불확실성 추정값을 평가 효용성(Evaluation Utility)에 대한 수치적 측정값(Numerical Measure)으로 변환한다. 베이지안 최적화는 획득 함수를 최적화함으로써 높은 기대 성능(Expected Performance), 가치 있는 정보(Valuable Information), 또는 이러한 두 가지 특성의 적절한 조합을 제공하는 후보 해결책을 식별한다.

기대 개선량(Expected Improvement, EI)은 후보 해결책에 대한 평가가 현재까지 관측된 최상의 해결책보다 얼마나 개선될 수 있는지를 기대값으로 추정하는 널리 사용되는 획득 함수이다. 개선 확률(Probability of Improvement, PI)은 후보 해결책이 현재의 기준값(Reference Value)보다 우수한 성능을 나타낼 가능성을 추정한다. 두 접근 방식 모두 유망한 후보 해결책에 대한 평가를 유도하지만, 기대 개선량은 단순한 확률뿐만 아니라 잠재적인 개선 크기(Potential Magnitude of Improvement)까지 추가적으로 고려한다.

신뢰 경계 기반 획득 함수(Confidence-Bound Acquisition Function)는 탐색(Exploration)과 활용(Exploitation) 사이의 균형을 유지하기 위한 또 다른 메커니즘을 제공한다. 최대화 문제(Maximization Problem)에서 상한 신뢰 경계(Upper Confidence Bound, UCB)는 예측된 목적 함수 값과 가중치가 적용된 불확실성 추정값(Weighted Uncertainty Estimate)을 결합한다. 최소화 문제(Minimization Problem)에서는 하한 신뢰 경계(Lower Confidence Bound, LCB)가 이에 상응하는 역할을 수행한다. 불확실성 가중 매개변수(Uncertainty Weighting Parameter)는 알고리즘이 이미 알려진 유망한 영역을 우선시할 것인지, 상대적으로 탐색되지 않은 대안 영역을 조사할 것인지에 영향을 미친다.

탐색(Exploration)과 활용(Exploitation) 사이의 균형은 베이지안 최적화의 핵심 원리이다. 활용은 높은 품질의 해결책(High-Quality Solution)이 존재할 것으로 예측되는 영역에 평가를 집중하는 반면, 탐색은 상당한 불확실성(Uncertainty)을 가진 영역을 조사한다. 과도한 활용은 더욱 우수한 대안을 간과할 수 있으며, 과도한 탐색은 제한된 평가 자원(Evaluation Resources)을 낭비할 수 있다. 획득 함수는 전체 최적화 과정(Optimization Process)에서 이러한 상충 관계(Trade-off)를 체계적으로 관리하기 위한 메커니즘을 제공한다.

일반적인 베이지안 최적화 절차(Bayesian Optimization Procedure)는 무작위 표본 추출(Random Sampling)이나 체계적인 실험 설계(Structured Experimental Design)를 통해 확보한 초기 후보 평가값(Initial Candidate Evaluation)의 집합으로 시작한다. 대리 모델은 이러한 관측값에 적합화(Model Fitting)되며, 획득 함수는 다음에 평가할 후보 해결책을 식별한다. 선택된 구성을 평가한 이후에는 그 결과로 얻어진 관측값을 데이터셋(Dataset)에 추가한다. 이러한 순차적 반복 과정(Sequential Cycle)은 평가 예산(Evaluation Budget)이 소진되거나 종료 기준(Termination Criterion)에 도달할 때까지 지속된다.

가우시안 프로세스는 효과적인 불확실성 모델링(Uncertainty Modeling)을 제공하지만, 기존 구현 방식(Conventional Implementation)은 관측값의 수가 증가함에 따라 상당한 계산 비용을 요구할 수 있다. 대안적인 대리 모델(Alternative Surrogate Model)에는 랜덤 포레스트(Random Forest), 베이지안 신경망(Bayesian Neural Network), 트리 구조 파르젠 추정기(Tree-Structured Parzen Estimator, TPE)가 포함된다. 이러한 접근 방식은 대규모 데이터셋(Large-Scale Dataset), 범주형 변수(Categorical Variable), 조건부 하이퍼파라미터(Conditional Hyperparameter), 이질적인 의사결정 변수(Heterogeneous Decision Variable)를 포함하는 복잡한 최적화 공간(Optimization Space)을 처리할 때 서로 다른 이점을 제공한다.

고급 베이지안 최적화 방법(Advanced Bayesian Optimization Method)은 기존 프레임워크(Conventional Framework)를 제약 최적화(Constrained Optimization), 다목적 최적화(Multi-Objective Optimization), 다중 충실도 최적화(Multi-Fidelity Optimization) 문제로 확장한다. 제약 최적화는 실행 가능성 추정값(Feasibility Estimate)을 통합하는 반면, 다목적 최적화는 파레토 최적 대안(Pareto-Optimal Alternative)에 대한 유용한 정보를 제공하는 근사 해집합을 탐색한다. 다중 충실도 최적화는 저비용 근사 평가(Inexpensive Approximate Evaluation)와 더욱 정확한 평가를 결합하며, 서로 다른 평가 충실도(Evaluation Fidelity) 사이에 유의미한 관계가 존재할 경우 계산 비용을 감소시킨다.

기계학습(Machine Learning)에서 베이지안 최적화는 하이퍼파라미터 선택(Hyperparameter Selection), 신경망 아키텍처 구성(Neural Architecture Configuration), 자동화된 기계학습(Automated Machine Learning, AutoML)에 광범위하게 적용된다. 후보 구성에는 학습률(Learning Rate), 배치 크기(Batch Size), 신경망 차원(Network Dimension), 규제화 강도(Regularization Strength), 최적화 설정(Optimization Setting)이 포함될 수 있다. 베이지안 최적화는 이전 학습 실험(Training Experiment)으로부터 정보를 학습함으로써 전수 격자 탐색(Exhaustive Grid Search)과 비교하여 불필요한 평가를 줄일 수 있으며, 특히 개별 학습 실행(Training Run)에 많은 비용이 소요되는 경우 효과적이다.

베이지안 최적화(Bayesian Optimization)는 제한된 시험 예산(Testing Budget) 내에서 설계 및 운영 매개변수(Operational Parameter)를 개선함으로써 로봇공학(Robotics), 제조업(Manufacturing), 신소재 발견(Material Discovery), 과학적 실험(Scientific Experimentation)을 지원한다. 베이지안 최적화의 효과는 대리 모델 정확도(Surrogate Model Accuracy), 불확실성 보정(Uncertainty Calibration), 획득 전략(Acquisition Strategy), 차원성(Dimensionality), 평가 비용(Evaluation Cost)에 따라 달라진다. 경사 하강법(Gradient Descent) 및 진화 알고리즘(Evolutionary Algorithms)과 함께 베이지안 최적화는 불확실성(Uncertainty) 아래에서 지능적이고 표본 효율적인 최적화(Sample-Efficient Optimization)를 구현하기 위한 핵심적인 기반을 제공한다.

## 14.04 Reinforcement Search

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

강화 탐색(Reinforcement Search)은 체계적인 탐색(Systematic Exploration)과 보상(Reward) 및 페널티(Penalty)에 기반한 학습 메커니즘(Learning Mechanism)을 결합하는 계산적 문제 해결(Computational Problem Solving) 접근 방식이다. 주로 사전에 정의된 평가 함수(Evaluation Function)에 의존하는 기존 탐색 알고리즘(Conventional Search Algorithm)과 달리, 강화 기반 탐색은 경험(Experience)을 통해 탐색 전략(Search Strategy)을 개선한다. 이를 통해 인공지능(Artificial Intelligence) 시스템은 복잡하고 불확실한 환경(Uncertain Environment)에서 효과적인 의사결정 시퀀스(Decision Sequence)를 발견할 수 있다.

강화 탐색의 기본 원리는 탐색 과정(Search Process)을 순차적 의사결정 문제(Sequential Decision-Making Problem)로 취급하는 것이다. 지능형 에이전트(Intelligent Agent)는 현재 상태(Current State)를 관찰하고, 행동(Action)을 선택하며, 피드백(Feedback)을 수신한 후 다른 상태로 전이(Transition)한다. 반복적인 상호작용(Interaction)을 통해 에이전트는 어떤 의사결정이 바람직한 결과(Desirable Outcome)에 기여하는지를 학습하며, 이를 통해 후속 탐색은 축적된 경험(Accumulated Experience)에 기반하여 점차 더욱 효과적으로 수행된다.

강화 탐색은 상태(State), 행동(Action), 전이 확률(Transition Probability), 보상(Reward), 할인 계수(Discount Factor)를 정의하는 마르코프 의사결정 과정(Markov Decision Process, MDP)을 사용하여 정식화할 수 있다. 상태는 탐색 공간(Search Space) 내의 구성을 나타내며, 행동은 가능한 상태 전이(State Transition)를 결정한다. 보상 함수(Reward Function)는 의사결정의 결과를 평가하고, 할인 계수는 순차적 최적화(Sequential Optimization) 과정에서 즉각적인 보상(Immediate Reward)과 미래 보상(Future Reward)의 상대적 중요도를 제어한다.

정책(Policy)은 에이전트가 특정 상태에서 행동을 선택하는 방식을 결정하기 때문에 강화 탐색의 핵심 구성 요소(Core Component)를 나타낸다. 결정론적 정책(Deterministic Policy)은 각 상태에 특정 행동을 할당하는 반면, 확률적 정책(Stochastic Policy)은 실행 가능한 행동에 대한 확률 분포(Probability Distribution)를 정의한다. 반복적 학습(Iterative Learning)을 통해 정책은 유리한 장기적 결과(Long-Term Outcome)와 관련된 영역으로 탐색을 유도하는 능력을 점차 향상시킬 수 있다.

가치 함수(Value Function)는 상태 또는 상태-행동 조합(State-Action Combination)과 관련된 기대 누적 보상(Expected Cumulative Reward)을 추정한다. 상태 가치 함수(State-Value Function)는 주어진 정책 아래에서 특정 상태로부터 얻을 수 있는 기대 수익(Expected Return)을 측정하는 반면, 행동 가치 함수(Action-Value Function)는 특정 행동을 선택함으로써 얻을 수 있는 기대 수익을 평가한다. 이러한 추정값(Estimate)은 가능한 모든 대안을 전수 평가(Exhaustive Evaluation)하지 않고도 유망한 탐색 방향(Promising Search Direction)에 우선순위를 부여할 수 있도록 학습된 지침(Learned Guidance)을 제공한다.

보상 함수(Reward Function)는 탐색 행동(Search Behavior)과 최적화 목표(Optimization Objective) 사이의 관계를 설정한다. 즉각적인 보상(Immediate Reward)은 중간 목표(Intermediate Goal)를 향한 진행을 장려할 수 있으며, 지연 보상(Delayed Reward)은 전체 행동 시퀀스(Action Sequence)의 전반적인 성공 여부를 평가한다. 부정확한 보상 신호(Reward Signal)는 의도하지 않은 행동(Unintended Behavior), 비효율적인 탐색(Inefficient Exploration), 또는 실질적인 요구사항(Practical Requirement)을 충족하지 못하면서 수치적 목표(Numerical Objective)만 만족하는 해결책을 유도할 수 있으므로 적절한 보상 함수 설계(Reward Function Design)가 필수적이다.

탐색(Exploration)과 활용(Exploitation)은 강화 탐색에서 근본적인 상충 관계(Trade-off)를 구성한다. 탐색은 에이전트가 익숙하지 않은 행동을 조사하고 잠재적으로 더욱 우수한 해결책을 발견할 수 있도록 하는 반면, 활용은 축적된 지식(Accumulated Knowledge)을 사용하여 유리한 결과와 관련된 행동을 선택한다. 엡실론 탐욕적 선택(Epsilon-Greedy Selection), 엔트로피 기반 탐색(Entropy-Based Exploration), 불확실성 기반 탐색(Uncertainty-Driven Exploration)과 같은 전략은 학습 과정에서 이러한 상충하는 요구사항 사이의 균형을 유지하는 데 기여한다.

Q-학습(Q-Learning)은 행동 가치 추정(Action-Value Estimation)을 통해 효과적인 탐색 전략을 발견하기 위한 기본적인 강화학습(Reinforcement Learning) 메커니즘을 제공한다. Q-학습은 관측된 보상(Observed Reward)과 미래 수익 추정값(Future Return Estimate)을 사용하여 추정된 행동 가치(Action Value)를 갱신한다. 적절한 이론적 조건(Theoretical Condition)이 충족되면 테이블 기반 Q-학습(Tabular Q-Learning)은 최적 행동 가치(Optimal Action Value)로 수렴할 수 있으며, 이를 통해 에이전트는 환경 전이 확률(Environmental Transition Probability)에 대한 명시적 모델(Explicit Model) 없이도 의사결정 능력을 향상시킬 수 있다.

심층 강화학습(Deep Reinforcement Learning, DRL)은 신경망(Neural Network)을 사용하여 정책(Policy)과 가치 함수(Value Function)를 근사함으로써 강화 탐색을 대규모 고차원 환경(High-Dimensional Environment)으로 확장한다. 심층 Q-네트워크(Deep Q-Network, DQN)는 행동 가치를 추정하는 반면, 액터-크리틱 아키텍처(Actor-Critic Architecture)는 정책 학습(Policy Learning)과 가치 추정(Value Estimation)을 결합한다. 이러한 방법은 기존의 테이블 기반 표현(Tabular Representation)이 계산적으로 비실용적인 환경에서 경험 기반 탐색(Experience-Driven Exploration)을 가능하게 한다.

몬테카를로 트리 탐색(Monte Carlo Tree Search, MCTS)은 강화학습(Reinforcement Learning)과 전통적인 트리 기반 탐색(Classical Tree-Based Exploration) 사이의 중요한 연결 관계를 제공한다. 몬테카를로 트리 탐색은 선택(Selection), 확장(Expansion), 시뮬레이션(Simulation), 가치 전파(Value Propagation)의 반복적인 순환 과정을 통해 대안적 의사결정(Alternative Decision)을 평가한다. 학습된 정책 신경망(Policy Network)과 가치 신경망(Value Network)은 이러한 연산을 유도할 수 있으며, 이를 통해 계산 자원(Computational Resources)을 전체 탐색 트리(Search Tree)에 균일하게 분배하는 대신 유망한 분기(Promising Branch)에 집중할 수 있다.

강화학습(Reinforcement Learning)과 몬테카를로 트리 탐색(Monte Carlo Tree Search)의 통합은 전략적 의사결정 시스템(Strategic Decision-Making System)에서 상당한 효과를 입증하였다. 알파고(AlphaGo)와 알파제로(AlphaZero)는 학습된 표현(Learned Representation)이 유망한 행동과 기대 결과(Expected Outcome)를 추정함으로써 구조화된 탐색(Structured Search)을 어떻게 보완할 수 있는지를 보여준다. 이러한 결합은 지능형 시스템이 축적된 경험(Accumulated Experience), 예측적 평가(Predictive Evaluation), 계산적 계획(Computational Planning) 사이의 상호작용을 통해 의사결정 품질(Decision Quality)을 향상시킬 수 있도록 한다.

모델 기반 강화 탐색(Model-Based Reinforcement Search)은 후보 행동(Candidate Action)의 결과를 예측하기 위해 학습되거나 사전에 정의된 환경 모델(Environmental Model)을 통합한다. 에이전트는 직접적인 환경 상호작용(Environmental Interaction)에만 의존하는 대신 내부 모델(Internal Model) 내에서 가상 궤적(Hypothetical Trajectory)을 탐색할 수 있다. 이러한 접근 방식은 표본 효율성(Sample Efficiency)을 향상시킬 수 있지만, 부정확한 예측(Inaccurate Prediction)은 장기간의 시뮬레이션 의사결정 시퀀스(Simulated Decision Sequence)에 걸쳐 누적되는 계획 오차(Planning Error)를 발생시킬 수 있다.

강화 탐색은 해결책 구성(Solution Construction)을 일련의 순차적 의사결정으로 변환함으로써 조합 최적화(Combinatorial Optimization)도 지원한다. 일정 계획(Scheduling), 경로 설정(Routing), 자원 할당(Resource Allocation), 구성 선택(Configuration Selection)을 포함하는 문제는 에이전트가 후보 해결책(Candidate Solution)을 점진적으로 구성하는 환경으로 표현할 수 있다. 학습된 탐색 정책(Learned Search Policy)은 서로 관련된 문제 사례(Problem Instance) 전반에서 계산 요구량(Computational Requirement)을 감소시킬 수 있지만, 익숙하지 않은 구성에 대한 일반화(Generalization)는 여전히 어려운 과제로 남아 있다.

로봇공학(Robotics)과 자율 시스템(Autonomous System)에서 강화 탐색은 자율주행(Navigation), 동작 계획(Motion Planning), 물체 조작(Manipulation), 적응형 제어(Adaptive Control)를 지원한다. 에이전트는 물리적 시스템(Physical System)에 배포되기 전에 시뮬레이션 환경(Simulation Environment) 내에서 대안 궤적(Alternative Trajectory)과 제어 전략(Control Strategy)을 탐색할 수 있다. 그러나 보상 최대화(Reward Maximization)만으로는 실제 운영 조건(Real-World Operating Condition)에서 신뢰할 수 있는 행동을 보장할 수 없으므로 안전 제약 조건(Safety Constraint), 불확실성 추정(Uncertainty Estimation), 충돌 회피(Collision Avoidance), 물리적 검증(Physical Validation)이 필수적이다.

강화 탐색의 효과는 보상 설계(Reward Design), 상태 표현(State Representation), 탐색 전략(Search Strategy), 표본 효율성(Sample Efficiency), 계산 자원(Computational Resources)에 따라 달라진다. 희소 보상(Sparse Reward), 지연된 피드백(Delayed Feedback), 불안정한 학습(Unstable Learning), 분포 변화(Distribution Shift)는 성능을 상당히 저하시킬 수 있다. 경험 재현(Experience Replay), 커리큘럼 학습(Curriculum Learning), 계층적 의사결정(Hierarchical Decision-Making), 하이브리드 계획 아키텍처(Hybrid Planning Architecture)는 이러한 한계를 해결하고 탐색 신뢰성(Search Reliability)을 향상시키기 위한 메커니즘을 제공한다.

강화 탐색(Reinforcement Search)은 전통적인 탐색(Classical Search), 순차적 최적화(Sequential Optimization), 경험 기반 지능(Experience-Driven Intelligence) 사이의 개념적 연결 관계를 확립한다. 경사 하강법(Gradient Descent)은 미분 가능한 매개변수(Differentiable Parameter)를 개선하고, 진화 알고리즘(Evolutionary Algorithms)은 개체군(Population)을 탐색하며, 베이지안 최적화(Bayesian Optimization)는 유용한 정보를 제공하는 평가(Informative Evaluation)에 우선순위를 부여하는 반면, 강화 탐색은 상호작용(Interaction)을 통해 탐색 방법 자체를 학습한다. 이러한 방법들의 통합은 적응형 최적화(Adaptive Optimization)를 지원하고, 점차 더욱 자율적인 지능형 시스템(Autonomous Intelligent System)을 구현하기 위한 기반을 제공한다.

## 14.05 Meta Optimization

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

메타 최적화(Meta-Optimization)는 특정 모델의 매개변수(Model Parameter)를 단순히 최적화하는 것을 넘어 최적화 과정(Optimization Process) 자체를 개선하는 데 중점을 두는 고급 계산적 접근 방식(Advanced Computational Approach)이다. 메타 최적화는 최적화 알고리즘(Optimization Algorithm), 학습 전략(Learning Strategy), 하이퍼파라미터(Hyperparameter), 탐색 메커니즘(Search Mechanism)이 최적화의 대상이 되는 상위 추상화 수준(Higher Level of Abstraction)에서 작동한다. 이러한 접근 방식은 인공지능(Artificial Intelligence) 시스템이 복잡한 문제를 해결하기 위한 더욱 효과적인 방법을 발견할 수 있도록 한다.

메타 최적화의 기본 원리는 다중 최적화 계층(Multiple Levels of Optimization)을 확립하는 것이다. 내부 계층(Inner Level)에서는 최적화 알고리즘이 특정 문제에 대한 해결책을 탐색하거나 모델 매개변수를 조정한다. 외부 계층(Outer Level)에서는 또 다른 최적화 과정이 내부 최적화기(Inner Optimizer)의 구성(Configuration)이나 동작(Behavior)을 평가하고 개선한다. 이러한 계층적 관계(Hierarchical Relationship)는 학습(Learning)과 적응(Adaptation)을 담당하는 메커니즘을 체계적으로 개선할 수 있도록 한다.

이중 수준 최적화(Bilevel Optimization)는 다양한 메타 최적화 문제(Meta-Optimization Problem)를 표현하기 위한 수학적 프레임워크(Mathematical Framework)를 제공한다. 내부 최적화 문제(Inner Optimization Problem)는 지정된 목적 함수(Objective Function)에 따라 모델 매개변수를 결정하는 반면, 외부 최적화 문제(Outer Optimization Problem)는 그 결과로 나타나는 성능에 기반하여 상위 수준 변수(Higher-Level Variable)를 조정한다. 이러한 변수에는 학습률(Learning Rate), 규제화 계수(Regularization Coefficient), 아키텍처 구성(Architectural Configuration), 최적화 알고리즘을 제어하는 매개변수가 포함될 수 있다.

하이퍼파라미터 최적화(Hyperparameter Optimization)는 메타 최적화의 가장 일반적인 실용적 응용 분야(Practical Application) 중 하나이다. 하이퍼파라미터는 기계학습 모델(Machine Learning Model)이 어떻게 구성되고 학습되며 평가되는지를 결정하지만, 일반적으로 기존 학습 절차(Conventional Training Procedure)를 통해 직접 학습되지는 않는다. 메타 최적화는 예측 정확도(Predictive Accuracy), 계산 효율성(Computational Efficiency), 수렴 안정성(Convergence Stability), 일반화 성능(Generalization Performance)을 향상시키는 효과적인 하이퍼파라미터 구성을 체계적으로 탐색한다.

기울기 기반 메타 최적화(Gradient-Based Meta-Optimization)는 최적화 매개변수(Optimization Parameter)의 변화가 후속 학습 결과(Subsequent Learning Outcome)에 어떠한 영향을 미치는지를 계산함으로써 기존 경사 하강법(Gradient Descent)을 확장한다. 하이퍼기울기(Hypergradient)는 내부 최적화 과정에 미치는 영향을 고려하여 하이퍼파라미터에 대한 외부 목적 함수(Outer Objective Function)의 도함수(Derivative)를 나타낸다. 이러한 도함수는 최적화 과정 전개(Unrolled Optimization), 암시적 미분(Implicit Differentiation), 근사 기울기 추정 기법(Approximate Gradient Estimation Technique)을 통해 계산할 수 있다.

최적화 방법 학습(Learning to Optimize)은 최적화기(Optimizer) 자체가 학습 가능한 계산 모델(Trainable Computational Model)이 되는 더욱 적응적인 형태의 메타 최적화를 나타낸다. 신경망(Neural Network)은 수작업으로 설계된 수학적 절차(Manually Designed Mathematical Procedure)에만 의존하는 대신 이전의 최적화 경험(Optimization Experience)으로부터 매개변수 갱신 규칙(Parameter Update Rule)을 학습할 수 있다. 순환형 아키텍처(Recurrent Architecture)와 기타 학습형 최적화기(Learned Optimizer)는 과거 기울기(Historical Gradient), 매개변수 궤적(Parameter Trajectory), 맥락 정보(Contextual Information)를 통합하여 적응형 갱신(Adaptive Update)을 생성할 수 있다.

메타 학습(Meta-Learning)은 여러 작업(Multiple Tasks)에 걸쳐 축적된 경험(Accumulated Experience)을 통해 학습 능력(Learning Capability)을 향상시키고자 한다는 점에서 메타 최적화와 밀접한 관계를 가진다. 모델 비종속적 메타 학습(Model-Agnostic Meta-Learning, MAML)은 비교적 적은 횟수의 기울기 갱신(Gradient Update)만으로 효과적인 적응이 이루어질 수 있도록 초기 모델 매개변수(Initial Model Parameter)를 최적화한다. 메타 학습이 학습하는 방법을 학습하는 것(Learning How to Learn)에 중점을 두는 반면, 메타 최적화는 더욱 광범위하게 최적화를 담당하는 알고리즘과 과정 자체를 개선하는 데 중점을 둔다.

진화적 메타 최적화(Evolutionary Meta-Optimization)는 최적화 알고리즘의 구성 및 설계에 개체군 기반 탐색 메커니즘(Population-Based Search Mechanism)을 적용한다. 후보 개체(Candidate Individual)는 학습 스케줄(Learning Schedule), 돌연변이 전략(Mutation Strategy), 최적화기 매개변수(Optimizer Parameter), 또는 완전한 알고리즘 구조(Algorithmic Structure)를 나타낼 수 있다. 선택(Selection), 교차(Crossover), 돌연변이(Mutation)를 통해 진화적 메커니즘(Evolutionary Mechanism)은 알고리즘 설계(Algorithm Design)와 성능(Performance) 사이에 미분 가능한 관계(Differentiable Relationship)를 요구하지 않고도 효과적인 최적화 구성을 발견할 수 있다.

베이지안 메타 최적화(Bayesian Meta-Optimization)는 후보 구성(Candidate Configuration)을 평가하는 데 많은 비용이 소요되는 경우 상위 수준의 최적화 의사결정(Higher-Level Optimization Decision)을 개선하기 위해 확률적 대리 모델(Probabilistic Surrogate Model)을 활용한다. 이전 최적화 실험(Optimization Experiment)은 후속 평가(Subsequent Evaluation)를 유도하는 관측값(Observation)을 제공한다. 예측 불확실성(Predictive Uncertainty)과 획득 함수(Acquisition Function)를 통합함으로써 베이지안 방법(Bayesian Method)은 불필요한 계산 실험(Computational Experiment)을 제한하면서 유망한 최적화기 구성(Promising Optimizer Configuration)을 효율적으로 식별할 수 있다.

강화학습(Reinforcement Learning)은 적응형 메타 최적화 전략(Adaptive Meta-Optimization Strategy)을 개발하기 위한 또 다른 메커니즘을 제공한다. 지능형 에이전트(Intelligent Agent)는 현재 최적화 상태(Optimization State)를 관찰하고, 최적화 동작(Optimization Behavior)을 수정하는 행동(Action)을 선택하며, 후속 성능(Subsequent Performance)에 기반한 보상(Reward)을 수신할 수 있다. 이러한 행동에는 학습률 조정(Learning Rate Adjustment), 탐색 연산자 선택(Search Operator Selection), 계산 자원 할당(Computational Resource Allocation), 실행 중 대안적인 최적화 알고리즘 사이의 전환(Algorithm Switching)이 포함될 수 있다.

신경망 아키텍처 탐색(Neural Architecture Search, NAS)은 메타 최적화가 수치적 매개변수 조정(Numerical Parameter Adjustment)을 넘어 자동화된 계산 구조 설계(Automated Computational Structure Design)로 어떻게 확장될 수 있는지를 보여준다. 외부 탐색 과정(Outer Search Process)은 유망한 신경망 아키텍처(Neural Network Architecture)를 식별하는 반면, 내부 학습 과정(Inner Training Process)은 해당 아키텍처의 성능을 평가한다. 진화적 방법(Evolutionary Method), 강화학습(Reinforcement Learning), 미분 가능 탐색(Differentiable Search), 베이지안 최적화(Bayesian Optimization)는 아키텍처 탐색 공간(Architectural Search Space)을 탐색하기 위한 대안적인 메커니즘을 제공한다.

개체군 기반 학습(Population-Based Training, PBT)은 병렬 최적화 과정(Parallel Optimization Process)을 통해 모델 학습(Model Training)과 지속적인 하이퍼파라미터 적응(Continuous Hyperparameter Adaptation)을 결합한다. 여러 모델은 서로 다른 구성을 사용하여 동시에 학습되며, 우수한 성능을 나타내는 모델은 상대적으로 낮은 성능을 나타내는 개체군 구성원(Population Member)에게 자신의 매개변수 또는 하이퍼파라미터를 주기적으로 전달한다. 이러한 접근 방식은 모든 후보 구성을 독립적으로 평가할 필요 없이 학습 스케줄(Learning Schedule)과 최적화 전략(Optimization Strategy)을 동적으로 조정할 수 있도록 한다.

알고리즘 선택(Algorithm Selection)과 자동화된 알고리즘 구성(Automated Algorithm Configuration)은 메타 최적화의 추가적인 측면을 나타낸다. 서로 다른 최적화 방법(Optimization Method)은 문제의 차원성(Problem Dimensionality), 목적 함수 구조(Objective Function Structure), 불확실성(Uncertainty), 계산적 제약 조건(Computational Constraint)에 따라 서로 다른 성능 특성(Performance Characteristic)을 나타낸다. 메타 최적화는 문제 특성(Problem Characteristic)과 알고리즘 성능(Algorithm Performance) 사이의 관계를 학습하여 더욱 충분한 정보에 기반한 적절한 최적화 전략의 선택을 지원할 수 있다.

메타 최적화의 효과는 상위 수준의 개선(Higher-Level Improvement)과 그에 수반되는 계산 비용(Computational Cost) 사이의 균형을 유지하는 데 달려 있다. 중첩 최적화 절차(Nested Optimization Procedure)는 수많은 학습 실행(Training Run), 시뮬레이션(Simulation), 평가(Evaluation)를 요구할 수 있으며, 이로 인해 자원 소비량(Resource Consumption)이 상당히 증가할 수 있다. 전이학습(Transfer Learning), 다중 충실도 평가(Multi-Fidelity Evaluation), 병렬 계산(Parallel Computation), 대리 모델링(Surrogate Modeling)은 이러한 비용을 감소시킬 수 있지만, 그 효과는 기반이 되는 문제(Underlying Problem)의 특성에 따라 달라진다.

메타 최적화는 또한 최적화 수준에서의 일반화(Generalization), 안정성(Stability), 재현성(Reproducibility), 과적합(Overfitting)과 관련된 문제를 발생시킨다. 특정 학습 작업 집합(Training Task Collection)에서 매우 우수한 성능을 나타내는 최적화기가 익숙하지 않은 문제(Unfamiliar Problem)에서는 낮은 성능을 나타낼 수 있다. 따라서 독립적 평가(Independent Evaluation), 다양한 작업 분포(Diverse Task Distribution), 명시적 자원 제약 조건(Explicit Resource Constraint), 강건한 검증 절차(Robust Validation Procedure)는 신뢰할 수 있는 메타 최적화 능력(Meta-Optimization Capability)을 확립하는 데 필수적이다.

인공지능(Artificial Intelligence)의 더욱 광범위한 프레임워크 내에서 메타 최적화(Meta-Optimization)는 전통적인 탐색(Classical Search), 경사 하강법(Gradient Descent), 진화 알고리즘(Evolutionary Algorithms), 베이지안 최적화(Bayesian Optimization), 강화 기반 탐색(Reinforcement-Based Search)을 상위 수준의 적응형 시스템(Higher-Level Adaptive System)으로 통합한다. 최적화 방법을 영구적으로 고정된 계산 절차(Fixed Computational Procedure)로 취급하는 대신, 메타 최적화는 이러한 방법들을 체계적으로 평가하고 개선할 수 있도록 한다. 이러한 능력은 자동화된 기계학습(Automated Machine Learning, AutoML), 적응형 지능(Adaptive Intelligence), 점차 더욱 자율적인 계산적 문제 해결(Autonomous Computational Problem Solving)을 구현하기 위한 중요한 기반을 제공한다.
