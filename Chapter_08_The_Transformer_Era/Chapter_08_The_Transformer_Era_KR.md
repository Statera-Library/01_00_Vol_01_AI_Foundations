**Volume 00.01. AI Foundations**

# 08. The Transformer Era

## 08.00 The Attention Mechanism

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

주의 메커니즘(Attention Mechanism)은 인공지능(Artificial Intelligence)의 발전 과정에서 가장 중요한 아키텍처 혁신(Architectural Innovation) 중 하나이다. 이는 신경망(Neural Network)이 현재의 연산 목적(Computational Objective)에 따라 입력 데이터(Input Data)에서 관련 정보를 동적으로 식별하고, 우선순위를 부여하며, 통합할 수 있도록 한다. 모든 정보를 동일한 중요도로 처리하는 대신 개별 요소에 서로 다른 가중치(Weight)를 할당함으로써 모델이 더욱 의미 있는 문맥적 표현(Contextual Representation)을 구성할 수 있도록 한다.

주의 메커니즘이 도입되기 이전에는 시퀀스 처리(Sequence Processing)가 주로 순환 신경망(Recurrent Neural Network, RNN), 장단기 기억 신경망(Long Short-Term Memory, LSTM), 게이트 순환 유닛(Gated Recurrent Unit, GRU)에 의존하였다. 이러한 아키텍처는 이전 관측 정보를 요약하는 은닉 상태(Hidden State)를 유지하면서 정보를 순차적으로 처리하였다. 다양한 응용 분야에서 효과적이었지만, 장거리 의존성(Long-Range Dependency)을 유지하고 긴 시퀀스에 걸쳐 정보를 전달하는 데 어려움이 있었다.

전통적인 인코더-디코더 아키텍처(Encoder-Decoder Architecture)는 전체 입력 시퀀스를 고정 길이 문맥 벡터(Fixed-Length Context Vector)로 압축한다는 추가적인 한계를 가지고 있었다. 입력 시퀀스가 길어지고 복잡해짐에 따라 이러한 압축 과정은 정보 병목 현상(Information Bottleneck)을 발생시켰다. 주의 메커니즘은 디코더(Decoder)가 입력의 단일 압축 표현에만 의존하지 않고 개별 인코더 표현(Encoder Representation)에 동적으로 접근할 수 있도록 함으로써 이러한 한계를 해결하였다.

현대적인 신경망 주의 메커니즘(Neural Attention Mechanism)은 2014년과 2015년의 신경망 기계 번역(Neural Machine Translation) 연구를 통해 주목받기 시작하였다. 연구자들은 번역 시스템이 각각의 목표 언어 단어(Target Word)를 생성할 때 관련된 원본 언어 단어(Source Word)에 선택적으로 집중함으로써 성능을 향상시킬 수 있음을 입증하였다. 이러한 접근 방식은 입력 시퀀스와 출력 시퀀스 사이에 미분 가능한 정렬(Differentiable Alignment)을 도입하여 신경망이 수동으로 정의된 언어 규칙(Linguistic Rule) 없이도 문맥적 관계를 학습할 수 있도록 하였다.

주의 메커니즘의 기본적인 연산 원리(Computational Principle)는 질의(Query), 키(Key), 값(Value)이라는 세 가지 구성 요소를 포함한다. 질의는 현재 요청하고 있는 정보를 나타내며, 키는 관련 정보를 식별하는 데 사용되는 특성을 나타낸다. 값은 검색할 수 있는 실제 정보를 포함한다. 주의 메커니즘은 질의와 키를 비교하여 관련성 점수(Relevance Score)를 계산하고, 대응하는 값들의 가중 조합(Weighted Combination)을 구성하여 문맥 의존적 표현(Context-Dependent Representation)을 생성한다.

주의 점수(Attention Score)는 질의와 개별 키 사이의 관계를 정량화한다. 이러한 점수는 가산 함수(Additive Function), 내적(Dot Product) 또는 기타 유사도 측정 방식(Similarity Measure)을 사용하여 계산할 수 있다. 소프트맥스 함수(Softmax Function)는 일반적으로 이러한 점수를 합이 1이 되는 정규화된 주의 가중치(Normalized Attention Weight)로 변환한다. 이후 각각의 값에 대응하는 가중치를 곱하고, 그 결과로 얻어진 가중합(Weighted Sum)이 다음 연산 계층(Computational Layer)으로 전달되는 정보를 결정한다.

스케일링된 내적 주의(Scaled Dot-Product Attention)는 트랜스포머 아키텍처(Transformer Architecture)의 핵심 구성 요소가 되었다. 이 방식은 질의와 키 사이의 내적을 계산하고, 그 결과로 얻어진 점수를 키 차원(Key Dimension)의 제곱근(Square Root)으로 나눈 후 소프트맥스 정규화(Softmax Normalization)를 적용한다. 이러한 스케일링 연산(Scaling Operation)은 지나치게 큰 주의 점수로 인해 소프트맥스 함수가 포화(Saturation)되는 현상을 방지하여 더욱 안정적인 기울기 전파(Gradient Propagation)와 효과적인 신경망 학습을 지원한다.

자기 주의(Self-Attention)는 동일한 입력 시퀀스로부터 질의, 키, 값을 생성함으로써 주의 메커니즘을 확장한다. 각각의 요소는 상대적인 거리(Relative Distance)와 관계없이 접근 가능한 다른 요소들과의 관계를 직접 평가할 수 있다. 자연어 처리(Natural Language Processing, NLP)에서 자기 주의는 단어가 주변 단어들로부터 문법적 정보(Grammatical Information), 의미론적 정보(Semantic Information), 문맥적 정보(Contextual Information)를 통합하도록 하며, 서로 다른 언어적 환경에 동적으로 적응하는 표현을 생성한다.

다중 헤드 주의(Multi-Head Attention)는 여러 주의 연산(Attention Operation)을 병렬로 수행함으로써 표현 능력(Representational Capacity)을 향상시킨다. 각각의 주의 헤드(Attention Head)는 독립적으로 학습된 질의, 키, 값의 투영(Projection)을 사용하여 서로 보완적인 관계를 포착할 수 있다. 일부 헤드는 구문적 의존성(Syntactic Dependency)에 집중하는 반면, 다른 헤드는 의미론적 연관성(Semantic Association)이나 위치 패턴(Positional Pattern)을 식별할 수 있다. 이러한 출력은 결합된 후 하나의 통합 표현(Unified Representation)으로 투영된다.

교차 주의(Cross-Attention)는 서로 다른 시퀀스 또는 정보 출처(Information Source)에서 생성된 표현 사이의 관계를 형성한다. 질의는 하나의 표현에서 생성되는 반면, 키와 값은 다른 표현에서 생성된다. 이러한 메커니즘은 기계 번역(Machine Translation), 이미지 설명 생성(Image Captioning), 시각적 질의응답(Visual Question Answering), 다중 모달 정보 통합(Multimodal Information Integration)을 지원한다. 이를 통해 신경망은 작업 요구사항(Task Requirement)에 따라 서로 다른 표현 공간(Representational Space)에서 관련 정보를 검색할 수 있다.

주의 마스킹(Attention Masking)은 어떤 요소가 주의 연산에 참여할 수 있는지를 제어한다. 패딩 마스크(Padding Mask)는 인위적으로 추가된 패딩 토큰(Padding Token)이 의미 있는 표현에 영향을 미치는 것을 방지하며, 인과적 마스크(Causal Mask)는 자기회귀 모델(Autoregressive Model)이 미래 토큰(Future Token)에 접근하는 것을 방지한다. 반면 양방향 주의(Bidirectional Attention)는 문맥적 정보가 양방향으로 전달될 수 있도록 한다. 이러한 구성은 서로 다른 학습 목표(Learning Objective)와 정보 접근성 요구사항(Information Accessibility Requirement)을 지원한다.

순환 아키텍처(Recurrent Architecture)와 달리 자기 주의는 입력 요소의 순차적 순서(Sequential Order)를 자체적으로 인코딩하지 않는다. 따라서 위치 정보(Positional Information)는 사인파 위치 인코딩(Sinusoidal Positional Encoding), 학습된 위치 임베딩(Learned Positional Embedding), 상대적 위치 표현(Relative Position Representation), 회전 위치 임베딩(Rotary Position Embedding, RoPE) 등의 메커니즘을 통해 도입되어야 한다. 이러한 기술은 주의 기반 신경망(Attention-Based Neural Network)이 요소의 위치를 구분하고 순서 관계(Ordering Relationship)를 문맥적 연산에 반영할 수 있도록 한다.

주의 메커니즘의 주요 장점 중 하나는 병렬 컴퓨팅(Parallel Computing)과의 높은 호환성이다. 학습 과정에서 수많은 시퀀스 요소 사이의 관계를 순차적인 순환 갱신(Sequential Recurrent Update)이 아닌 행렬 연산(Matrix Operation)을 통해 동시에 계산할 수 있다. 이러한 연산 구조(Computational Structure)는 그래픽 처리 장치(Graphics Processing Unit, GPU) 및 텐서 처리 장치(Tensor Processing Unit, TPU)와 효과적으로 부합하며, 효율적인 대규모 학습(Large-Scale Training)을 가능하게 하고 멀리 떨어진 시퀀스 요소 사이의 연산 경로(Computational Path)를 단축한다.

이러한 장점에도 불구하고 기존의 밀집 자기 주의(Dense Self-Attention)는 상당한 연산상의 문제를 발생시킨다. N개의 요소를 포함하는 시퀀스에서 요소 쌍별 주의 점수(Pairwise Attention Score)의 개수는 N의 제곱에 비례하여 증가한다. 이러한 이차 복잡도(Quadratic Complexity)는 연산 요구량(Computational Requirement)을 증가시키고 상당한 메모리 오버헤드(Memory Overhead)를 발생시킬 수 있다. 따라서 방대한 문서, 고해상도 이미지(High-Resolution Image), 장시간 비디오(Long-Duration Video), 연속적인 센서 데이터 스트림(Continuous Sensor Stream)을 처리하기 위해서는 특화된 최적화 전략(Optimization Strategy)이 필요하다.

효율적 주의(Efficient Attention)에 관한 연구는 희소 주의(Sparse Attention), 슬라이딩 윈도우 주의(Sliding-Window Attention), 선형 주의(Linear Attention), 플래시 어텐션(FlashAttention)과 같은 메모리 효율적 구현(Memory-Efficient Implementation)을 도입하였다. 이러한 접근 방식은 연산 복잡도(Computational Complexity), 메모리 사용량(Memory Consumption), 하드웨어 활용률(Hardware Utilization)의 서로 다른 측면을 개선한다. 일부 방식은 주의 구조(Attention Structure) 자체를 변경하는 반면, 다른 방식은 정확한 주의 연산(Exact Attention)의 기본적인 수학적 정의를 변경하지 않고 메모리 접근(Memory Access)을 최적화한다.

2017년에 발표된 논문인 「주의만으로 충분하다(Attention Is All You Need)」는 주의 메커니즘을 트랜스포머 아키텍처의 핵심 연산 메커니즘(Central Computational Mechanism)으로 확립하였다. 트랜스포머는 순환 기반 시퀀스 처리(Recurrent Sequence Processing)를 주의 기반 연산(Attention-Based Operation)으로 대체함으로써 문맥적 표현 학습(Contextual Representation Learning)을 위한 확장 가능한 기반(Scalable Foundation)을 구축하였다. 이러한 아키텍처 전환(Architectural Transition)은 이후 양방향 인코더 표현 트랜스포머(Bidirectional Encoder Representations from Transformers, BERT), 생성형 사전학습 트랜스포머(Generative Pre-trained Transformer, GPT), 대규모 언어 모델(Large Language Model, LLM), 다중 모달 기반 모델(Multimodal Foundation Model)의 발전을 가능하게 하였다.

언어 처리(Language Processing)를 넘어 주의 메커니즘은 컴퓨터 비전(Computer Vision), 로보틱스(Robotics), 자율 시스템(Autonomous System), 과학 컴퓨팅(Scientific Computing)에서도 점차 중요해지고 있다. 이는 모델이 이질적인 정보 출처(Heterogeneous Information Source)에 걸쳐 공간적 관계(Spatial Relationship), 시간적 관계(Temporal Relationship), 다중 모달 관계(Multimodal Relationship)를 통합할 수 있도록 한다. 주의 가중치가 반드시 모델의 의사결정(Model Decision)에 대한 신뢰할 수 있는 설명을 제공하는 것은 아니지만, 주의 메커니즘은 적응형 정보 통합(Adaptive Information Integration)과 현대 인공지능 아키텍처(Modern AI Architecture)를 구성하는 핵심 기반 기술(Foundational Technology)로 자리 잡고 있다.

## 08.01 Encoder Decoder Architecture

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

인코더-디코더 아키텍처(Encoder-Decoder Architecture)는 하나의 표현 영역(Representational Domain)에서 다른 표현 영역으로 정보를 변환하기 위한 기본적인 연산 프레임워크(Computational Framework)이다. 이는 상호 보완적인 두 개의 신경망 구성 요소(Neural Network Component)를 통해 입력 정보의 처리와 출력 정보의 생성을 분리한다. 인코더(Encoder)는 입력에 대한 의미 있는 내부 표현(Internal Representation)을 구성하고, 디코더(Decoder)는 이러한 표현을 해석하여 목표 작업(Target Task)에 적합한 출력을 생성한다.

인코더-디코더 개념은 트랜스포머 아키텍처(Transformer Architecture)가 등장하기 이전부터 존재하였으며, 시퀀스-투-시퀀스 학습(Sequence-to-Sequence Learning)에 널리 적용되었다. 초기 구현 방식은 주로 순환 신경망(Recurrent Neural Network, RNN), 장단기 기억 신경망(Long Short-Term Memory, LSTM), 게이트 순환 유닛(Gated Recurrent Unit, GRU)에 의존하였다. 이러한 아키텍처는 신경망이 가변 길이 입력 시퀀스(Variable-Length Input Sequence)를 처리하고 서로 다른 길이의 출력 시퀀스(Output Sequence)를 생성할 수 있도록 하였다.

전통적인 순환형 인코더-디코더 시스템(Recurrent Encoder-Decoder System)에서 인코더는 입력 요소를 순차적으로 처리하고 해당 정보를 고정 길이 문맥 벡터(Fixed-Length Context Vector)로 압축하였다. 이후 디코더는 이러한 벡터를 사용하여 순환 연산(Recurrent Computation)을 통해 출력 요소를 생성하였다. 이러한 접근 방식은 기계 번역(Machine Translation)에서 상당한 성공을 거두었지만, 복잡한 문맥적 관계(Contextual Relationship)를 포함하는 긴 시퀀스를 처리할 때 정보 병목 현상(Information Bottleneck)이 발생하였다.

주의 메커니즘(Attention Mechanism)의 도입은 디코더가 개별 인코더 표현(Encoder Representation)에 동적으로 접근할 수 있도록 함으로써 인코더-디코더 아키텍처를 크게 개선하였다. 디코더는 단일 압축 문맥 벡터(Compressed Context Vector)에만 의존하는 대신 출력 생성(Output Generation) 과정에서 서로 다른 입력 위치(Input Position)로부터 관련 정보를 검색할 수 있게 되었다. 이러한 혁신은 문맥적 정렬(Contextual Alignment)을 향상시키고 긴 시퀀스에 걸쳐 발생하는 정보 손실(Information Loss)을 감소시켰다.

2017년 논문 「주의만으로 충분하다(Attention Is All You Need)」를 통해 소개된 트랜스포머 아키텍처는 인코더-디코더 프레임워크(Encoder-Decoder Framework)를 근본적으로 재설계하였다. 이는 순환 기반 시퀀스 처리(Recurrent Sequence Processing)를 주의 메커니즘과 위치별 순방향 신경망(Position-Wise Feedforward Neural Network)으로 대체하였다. 이러한 아키텍처 전환(Architectural Transformation)은 더욱 높은 연산 병렬성(Computational Parallelism), 장거리 의존성(Long-Range Dependency)에 대한 직접적인 모델링, 지속적으로 증가하는 데이터세트에 대한 확장성(Scalability) 향상을 가능하게 하였다.

트랜스포머 인코더(Transformer Encoder)는 순차적으로 배열된 여러 개의 연산 계층(Computational Layer)으로 구성된다. 각각의 계층은 일반적으로 다중 헤드 자기 주의 메커니즘(Multi-Head Self-Attention Mechanism)과 위치별 순방향 신경망을 포함한다. 잔차 연결(Residual Connection)과 계층 정규화(Layer Normalization)는 아키텍처 전체에서 안정적인 정보 전파(Information Propagation)를 지원한다. 입력 표현(Input Representation)이 연속적인 인코더 계층을 통과하면서 점차 문맥화(Contextualization)되고 복잡한 관계를 표현할 수 있는 능력을 갖추게 된다.

입력 정보는 먼저 임베딩 과정(Embedding Process)을 통해 수치적 표현(Numerical Representation)으로 변환된다. 자연어 처리(Natural Language Processing, NLP)에서는 개별 토큰(Token)이 학습된 표현 특성(Representational Characteristic)을 포착하는 고차원 임베딩 벡터(High-Dimensional Embedding Vector)로 매핑된다. 이후 시퀀스의 순서를 보존하기 위해 위치 정보(Positional Information)가 통합되며, 이를 통해 인코더는 입력 시퀀스 내에서 서로 다른 위치에 나타나는 동일한 토큰을 구별할 수 있다.

각각의 인코더 계층(Encoder Layer)에서 다중 헤드 자기 주의(Multi-Head Self-Attention)는 개별 입력 요소가 접근 가능한 다른 요소들과의 관계를 평가할 수 있도록 한다. 이러한 메커니즘은 인코더가 문법적 구조(Grammatical Structure), 의미론적 연관성(Semantic Association), 문맥적 의존성(Contextual Dependency), 장거리 관계(Long-Distance Relationship)를 동시에 포착할 수 있도록 한다. 순환 처리(Recurrent Processing)와 달리 인코더의 자기 주의는 일반적으로 전체 입력 시퀀스에 걸쳐 양방향 정보 교환(Bidirectional Information Exchange)을 허용한다.

위치별 순방향 신경망(Position-Wise Feedforward Network)은 문맥화된 각각의 표현에 독립적으로 비선형 변환(Nonlinear Transformation)을 적용한다. 일반적으로 표현을 더욱 높은 차원의 중간 공간(Intermediate Space)으로 확장한 후 원래의 모델 차원(Model Dimension)으로 다시 투영한다. 이러한 변환은 표현 능력(Representational Capacity)을 증가시키고 신경망이 복잡한 특징 조합(Feature Combination)을 학습할 수 있도록 함으로써 주의 기반 정보 통합(Attention-Based Information Integration)을 보완한다.

트랜스포머 디코더(Transformer Decoder) 역시 여러 개의 연산 계층으로 구성되지만, 내부 구조(Internal Structure)는 인코더와 다르다. 초기 트랜스포머의 각 디코더 계층(Decoder Layer)은 마스킹된 다중 헤드 자기 주의(Masked Multi-Head Self-Attention), 인코더-디코더 교차 주의(Encoder-Decoder Cross-Attention), 위치별 순방향 신경망으로 구성된다. 이러한 구성 요소들은 이전에 생성된 출력 정보와 인코더에서 제공하는 관련 문맥적 표현(Contextual Representation)을 통합하기 위해 상호 협력한다.

마스킹된 자기 주의(Masked Self-Attention)는 자기회귀 학습(Autoregressive Learning) 과정에서 디코더가 미래 출력 토큰(Future Output Token)에 접근하는 것을 방지한다. 특정 토큰을 예측할 때 디코더는 접근이 허용된 이전 위치와 현재 입력 위치에만 주의를 기울일 수 있다. 이러한 제한은 시퀀스 생성(Sequence Generation)의 인과적 구조(Causal Structure)를 유지하고 학습 과정에서 정보 누출(Information Leakage)을 방지하는 동시에, 입력이 알려진 경우 여러 목표 위치(Target Position)를 병렬로 처리할 수 있도록 한다.

인코더-디코더 교차 주의(Encoder-Decoder Cross-Attention)는 두 아키텍처 구성 요소 사이의 주요 통신 인터페이스(Communication Interface)를 제공한다. 질의(Query)는 디코더 표현(Decoder Representation)에서 생성되는 반면, 키(Key)와 값(Value)은 인코더 출력(Encoder Output)으로부터 생성된다. 이러한 메커니즘을 통해 디코더는 각각의 생성 단계(Generation Step)에서 관련 원본 정보(Source Information)를 동적으로 식별하며, 입력 표현과 점진적으로 생성되는 출력 시퀀스 사이의 문맥적 정렬을 지원한다.

자기회귀 추론(Autoregressive Inference) 과정에서 디코더는 출력 토큰을 점진적으로 생성한다. 새롭게 생성된 각각의 토큰은 이후 예측에 사용되는 문맥(Context)의 일부가 된다. 출력 투영 계층(Output Projection Layer)은 디코더 표현을 어휘 로짓(Vocabulary Logit)으로 변환하며, 이는 다시 확률 분포(Probability Distribution)로 변환된다. 탐욕적 디코딩(Greedy Decoding), 빔 탐색(Beam Search), 확률적 샘플링(Probabilistic Sampling)과 같은 생성 전략(Generation Strategy)은 개별 출력 토큰을 선택하는 방식을 결정한다.

인코더-디코더 모델의 학습(Training)은 일반적으로 쌍을 이루는 입력 시퀀스와 목표 시퀀스(Target Sequence)를 제공하고 역전파(Backpropagation)를 통해 예측 정확도(Prediction Accuracy)를 최적화하는 방식으로 수행된다. 교사 강요(Teacher Forcing)는 학습 과정에서 모델이 생성한 출력에만 의존하는 대신 올바른 이전 목표 토큰을 제공한다. 교차 엔트로피 손실(Cross-Entropy Loss)은 예측된 토큰 분포(Token Distribution)와 기대 목표값(Expected Target) 사이의 차이를 측정하여 인코더와 디코더 매개변수(Parameter)의 공동 최적화(Joint Optimization)를 가능하게 한다.

트랜스포머의 모듈형 구조(Modular Structure)는 이후 여러 가지 아키텍처 변형(Architectural Variation)의 발전을 가능하게 하였다. BERT와 같은 인코더 전용 모델(Encoder-Only Model)은 양방향 문맥 이해(Bidirectional Contextual Understanding)를 강조하는 반면, GPT와 같은 디코더 전용 모델(Decoder-Only Model)은 자기회귀 생성(Autoregressive Generation)을 강조한다. T5와 BART와 같은 완전한 인코더-디코더 모델(Encoder-Decoder Model)은 두 구성 요소를 모두 유지하며, 입력 시퀀스와 출력 시퀀스 사이의 조건부 변환(Conditional Transformation)을 포함하는 작업에 특히 적합하다.

자연어 처리를 넘어 인코더-디코더 아키텍처는 컴퓨터 비전(Computer Vision), 음성 인식(Speech Recognition), 로보틱스(Robotics), 다중 모달 인공지능(Multimodal Artificial Intelligence)을 지원한다. 인코더는 이미지(Image), 오디오 신호(Audio Signal), 센서 관측 정보(Sensor Observation), 이질적 데이터(Heterogeneous Data)를 내부 표현으로 변환할 수 있으며, 디코더는 텍스트 설명(Textual Description), 복원된 신호(Reconstructed Signal), 분할 출력(Segmentation Output), 행동 시퀀스(Action Sequence)를 생성할 수 있다. 이러한 유연성(Flexibility)은 아키텍처의 적용 범위를 전통적인 언어 번역(Language Translation) 이상으로 확장한다.

인코더-디코더 아키텍처는 현대적인 표현 학습(Representation Learning)과 조건부 생성(Conditional Generation)을 위한 확장 가능한 기반(Scalable Foundation)을 확립하였다. 정보 인코딩(Information Encoding), 문맥적 통합(Contextual Integration), 출력 생성(Output Generation)을 분리하는 구조는 지능형 시스템(Intelligent System)을 구축하기 위한 유연한 설계 원리(Design Principle)를 제공한다. 연산 복잡도(Computational Complexity)와 순차적 디코딩 지연시간(Sequential Decoding Latency)이 여전히 중요한 기술적 과제로 남아 있지만, 이러한 아키텍처는 기반 모델(Foundation Model)과 고도화된 인공지능 시스템(Advanced Artificial Intelligence System)의 발전에 지속적으로 영향을 미치고 있다.

## 08.02 BERT

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

트랜스포머 기반 양방향 인코더 표현(Bidirectional Encoder Representations from Transformers, BERT)은 현대 자연어 처리(Natural Language Processing, NLP)의 발전 과정에서 중요한 이정표(Milestone)를 나타낸다. 2018년 구글(Google) 연구진에 의해 소개된 BERT는 대규모 자기지도 사전학습(Large-Scale Self-Supervised Pretraining)을 통해 문맥적 언어 표현(Contextual Language Representation)을 학습하기 위한 강력한 프레임워크(Framework)를 확립하였다. BERT의 개발은 단일 사전학습 언어 모델(Pretrained Language Model)이 비교적 제한적인 아키텍처 수정(Architectural Modification)만으로 다양한 하위 작업(Downstream Task)에 적응할 수 있음을 입증하였다.

BERT가 등장하기 이전에는 많은 자연어 처리 시스템이 정적 단어 임베딩(Static Word Embedding), 순환 신경망(Recurrent Neural Network), 작업 특화 아키텍처(Task-Specific Architecture)에 의존하였다. Word2Vec 및 GloVe와 같은 정적 임베딩 방식(Static Embedding Method)은 주변 문맥과 관계없이 개별 단어에 고정된 수치적 표현(Numerical Representation)을 할당하였다. 결과적으로 여러 의미를 가진 단어들은 서로 다른 언어적 환경(Linguistic Environment)에서 의미론적 해석(Semantic Interpretation)이 상당히 달라지더라도 동일한 표현을 부여받았다.

BERT는 양방향 정보 처리(Bidirectional Information Processing)를 통해 심층적으로 문맥화된 표현(Deeply Contextualized Representation)을 구성함으로써 이러한 한계를 해결하였다. 주로 이전 토큰(Preceding Token)을 처리하는 기존의 단방향 언어 모델(Unidirectional Language Model)과 달리 BERT는 이전 토큰과 이후 토큰(Subsequent Token)의 정보를 동시에 통합한다. 이러한 양방향 구조(Bidirectional Structure)는 모델이 전체 입력 시퀀스(Input Sequence)에 걸쳐 문법적 관계(Grammatical Relationship), 의미론적 의존성(Semantic Dependency), 문맥적 변화(Contextual Variation)를 포착할 수 있도록 한다.

BERT의 아키텍처(Architecture)는 초기 트랜스포머(Transformer)의 인코더 구성 요소(Encoder Component)만을 기반으로 한다. 이는 다중 헤드 자기 주의 메커니즘(Multi-Head Self-Attention Mechanism), 위치별 순방향 신경망(Position-Wise Feedforward Network), 잔차 연결(Residual Connection), 계층 정규화(Layer Normalization)를 포함하는 여러 개의 적층된 트랜스포머 인코더 계층(Stacked Transformer Encoder Layer)으로 구성된다. 각각의 연속적인 계층은 입력 표현(Input Representation)을 점차 정교한 문맥적 특징(Contextual Feature)으로 변환하여 모델이 복잡한 언어적 관계(Linguistic Relationship)를 포착할 수 있도록 한다.

초기 BERT 구현(Implementation)은 BERT Base와 BERT Large라는 두 가지 주요 구성(Configuration)을 도입하였다. BERT Base는 12개의 트랜스포머 인코더 계층, 768개의 은닉 차원(Hidden Dimension), 12개의 주의 헤드(Attention Head), 약 1억 1천만 개의 매개변수(Parameter)를 포함한다. BERT Large는 24개의 인코더 계층, 1024개의 은닉 차원, 16개의 주의 헤드, 약 3억 4천만 개의 매개변수를 포함하며, 증가된 연산 비용(Computational Cost)을 수반하는 대신 더욱 높은 표현 능력(Representational Capacity)을 제공한다.

BERT는 워드피스 토큰화(WordPiece Tokenization)를 사용하여 텍스트 정보(Textual Information)를 처리하며, 이를 통해 단어를 하위 단어 토큰(Subword Token)이라고 하는 더 작은 언어 단위(Linguistic Unit)로 분해한다. 이러한 접근 방식은 어휘 크기(Vocabulary Size)를 감소시키면서도 모델이 익숙하지 않은 단어, 형태론적 변형(Morphological Variation), 전문 용어(Specialized Terminology)를 표현할 수 있도록 한다. 하위 단어 토큰화(Subword Tokenization)는 어휘 포괄 범위(Vocabulary Coverage), 연산 효율성(Computational Efficiency), 다양한 언어적 표현(Linguistic Expression)을 처리하는 능력 사이에서 실용적인 균형을 제공한다.

BERT의 입력 표현(Input Representation)은 토큰 임베딩(Token Embedding), 세그먼트 임베딩(Segment Embedding), 위치 임베딩(Positional Embedding)을 결합한다. 토큰 임베딩은 개별 언어 단위를 표현하는 반면, 세그먼트 임베딩은 서로 다른 입력 시퀀스를 구분한다. 위치 임베딩은 토큰의 순서(Token Ordering)에 관한 정보를 제공한다. 이러한 세 가지 임베딩 구성 요소(Embedding Component)는 서로 더해져 트랜스포머 인코더 계층에 제공되는 수치적 표현(Numerical Representation)을 구성한다.

BERT는 구조화된 입력 처리(Structured Input Processing)와 하위 응용 작업(Downstream Application)을 지원하기 위해 특수 토큰(Special Token)을 도입하였다. [CLS]로 표현되는 분류 토큰(Classification Token)은 입력 시퀀스의 시작 부분에 배치되며, 일반적으로 분류 작업(Classification Task)에 사용되는 표현을 제공한다. [SEP]로 표현되는 구분 토큰(Separator Token)은 시퀀스 경계(Sequence Boundary)를 식별하고 쌍을 이루는 텍스트 입력(Paired Textual Input)을 분리하여 여러 문장 사이의 관계를 다루는 작업을 지원한다.

마스킹 언어 모델링(Masked Language Modeling, MLM)은 초기 BERT 아키텍처의 주요 사전학습 목표(Pretraining Objective)를 구성한다. 학습 과정에서 전체 입력 토큰의 약 15%가 예측 대상(Prediction Target)으로 선택된다. 모델은 주변 문맥 정보(Surrounding Contextual Information)를 활용하여 해당 토큰의 원래 정체성(Original Identity)을 복원하도록 학습한다. 이러한 자기지도 학습 전략(Self-Supervised Learning Strategy)은 수동으로 주석이 부여된 언어 데이터세트(Manually Annotated Linguistic Dataset) 없이도 양방향 표현 학습(Bidirectional Representation Learning)을 가능하게 한다.

마스킹 언어 모델링을 위해 선택된 토큰 중 약 80%는 특수 마스크 토큰(Special Mask Token)으로 대체되고, 10%는 무작위로 선택된 토큰(Randomly Selected Token)으로 대체되며, 나머지 10%는 변경되지 않은 상태로 유지된다. 이러한 마스킹 전략(Masking Strategy)은 모델이 일반적인 입력 토큰에 대해서도 의미 있는 표현(Meaningful Representation)을 구성하도록 유도하는 동시에, 사전학습(Pretraining)과 하위 작업 미세조정(Downstream Fine-Tuning) 과정에서 발생하는 학습 조건의 차이(Discrepancy)를 감소시킨다.

초기 BERT 모델은 다음 문장 예측(Next Sentence Prediction, NSP)을 보조 사전학습 목표(Auxiliary Pretraining Objective)로 사용하였다. 이러한 작업은 두 번째 문장이 원본 문서(Original Document)에서 실제로 첫 번째 문장의 뒤에 이어지는 문장인지를 모델이 판단하도록 요구하였다. 이러한 목표는 문장 간 관계 학습(Intersentence Relationship Learning)을 지원하기 위해 설계되었지만, 이후의 연구에서는 이러한 특정 학습 목표(Training Objective) 없이도 효과적인 언어 표현(Effective Language Representation)을 학습할 수 있음을 입증하였다.

BERT는 초기 사전학습 과정에서 북스코퍼스(BooksCorpus)와 영어 위키백과(English Wikipedia)를 사용하여 다양한 언어적 구조(Linguistic Structure)와 문맥적 관계(Contextual Relationship)에 광범위하게 노출되었다. 대규모 최적화(Large-Scale Optimization)와 역전파(Backpropagation)를 통해 모델은 문법적 정보(Grammatical Information), 의미론적 정보(Semantic Information), 문맥적 정보(Contextual Information)를 포함하는 분산 표현(Distributed Representation)을 학습하였다. 이러한 표현은 다양한 자연어 처리 응용 분야에서 전이 학습(Transfer Learning)을 수행하기 위한 재사용 가능한 기반(Reusable Foundation)을 확립하였다.

미세조정(Fine-Tuning)은 비교적 작은 작업 특화 출력 계층(Task-Specific Output Layer)을 추가함으로써 사전학습된 BERT 모델이 특정 하위 작업에 적응할 수 있도록 한다. 지도 미세조정(Supervised Fine-Tuning) 과정에서는 일반적으로 레이블이 지정된 학습 예제(Labeled Training Example)를 사용하여 사전학습된 매개변수(Pretrained Parameter)와 추가된 계층을 함께 갱신한다. 이러한 방법론(Methodology)은 각각의 응용 분야를 위해 독립적인 신경망 아키텍처(Independent Neural Network Architecture)를 개발하고 처음부터 언어 표현을 학습해야 하는 필요성을 크게 감소시킨다.

BERT는 문장 분류(Sentence Classification), 감성 분석(Sentiment Analysis), 개체명 인식(Named Entity Recognition, NER), 추출형 질의응답(Extractive Question Answering), 자연어 추론(Natural Language Inference, NLI)에서 우수한 성능을 입증하였다. BERT의 문맥적 표현은 다양한 벤치마크 결과(Benchmark Result)를 개선하였으며, 사전학습 이후 미세조정을 수행하는 방식을 지배적인 개발 패러다임(Development Paradigm)으로 확립하였다. 이후 등장한 RoBERTa, ALBERT, DistilBERT, 다국어 BERT(Multilingual BERT, mBERT) 등의 모델은 BERT의 기능적 능력(Capability), 효율성(Efficiency), 언어적 포괄 범위(Linguistic Coverage)를 확장하였다.

상당한 기술적 성과에도 불구하고 BERT는 여러 가지 아키텍처적 한계(Architectural Limitation)를 가지고 있다. 기존의 자기 주의(Self-Attention)는 시퀀스 길이(Sequence Length)에 대해 이차 연산 복잡도(Quadratic Computational Complexity)를 발생시키며, 초기 구현에서는 최대 512개 토큰의 입력 길이(Maximum Input Length)를 지원한다. 또한 BERT의 양방향 인코더 구조(Bidirectional Encoder Structure)와 마스킹 언어 모델링 목표는 디코더 전용 언어 모델(Decoder-Only Language Model)과 같은 방식의 개방형 자기회귀 텍스트 생성(Open-Ended Autoregressive Text Generation)을 수행하도록 본질적으로 설계된 것은 아니다.

BERT의 역사적 중요성(Historical Significance)은 자연어 이해(Natural Language Understanding, NLU)의 성능 향상을 넘어선다. BERT는 트랜스포머 인코더를 문맥적 표현 학습(Contextual Representation Learning)을 위한 범용 아키텍처(General-Purpose Architecture)로 확립하였으며, 사전학습 기반 모델(Pretrained Foundation Model)로의 전환을 가속화하였다. 이러한 영향은 의미론적 검색(Semantic Search), 정보 검색(Information Retrieval), 문서 지능(Document Intelligence), 도메인 특화 언어 모델(Domain-Specific Language Model), 정교한 문맥적 이해(Sophisticated Contextual Understanding)를 요구하는 현대 인공지능 시스템(Modern Artificial Intelligence System)에서도 지속적으로 나타나고 있다.

## 08.03 GPT

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

생성형 사전학습 트랜스포머(Generative Pre-trained Transformer, GPT)는 인공지능(Artificial Intelligence)의 발전 과정에서 근본적인 아키텍처 및 방법론적 진보(Architectural and Methodological Advancement)를 나타낸다. 2018년 OpenAI에 의해 소개된 GPT는 대규모 언어 사전학습(Large-Scale Language Pretraining)과 트랜스포머 아키텍처(Transformer Architecture)의 결합이 다양한 자연어 처리 작업(Natural Language Processing Task)을 위한 재사용 가능한 기반(Reusable Foundation)을 확립할 수 있음을 입증하였다. GPT의 개발은 범용 생성형 언어 모델(General-Purpose Generative Language Model)로의 중요한 전환을 촉진하였다.

양방향 트랜스포머 인코더(Bidirectional Transformer Encoder)를 사용하는 BERT와 달리 GPT는 디코더 전용 트랜스포머 아키텍처(Decoder-Only Transformer Architecture)를 기반으로 한다. GPT는 인과적 자기 주의(Causal Self-Attention)를 통해 정보를 처리하며, 각각의 토큰(Token)이 미래 정보(Future Information)에 접근하지 않고 이전 토큰(Preceding Token)과 현재 입력 위치(Current Input Position)에 접근할 수 있도록 한다. 이러한 아키텍처 구성(Architectural Configuration)은 GPT가 순차적 관계(Sequential Relationship)를 학습하고 자기회귀 예측(Autoregressive Prediction)을 통해 일관성 있는 텍스트 출력(Coherent Textual Output)을 생성할 수 있도록 한다.

GPT의 기본적인 학습 목표(Learning Objective)는 다음 토큰 예측(Next-Token Prediction)이다. 이전 토큰의 시퀀스(Sequence)가 주어지면 모델은 전체 어휘(Vocabulary)에 걸쳐 다음 토큰의 확률 분포(Probability Distribution)를 추정한다. 학습 과정에서 예측된 분포(Predicted Distribution)는 실제 후속 토큰(Actual Subsequent Token)과 비교되며, 그 결과로 발생하는 예측 오차(Prediction Error)는 역전파(Backpropagation)를 통해 모델 매개변수(Model Parameter)를 갱신하는 데 사용된다. 이러한 과정은 방대한 텍스트 데이터세트(Textual Dataset)를 활용한 자기지도 학습(Self-Supervised Learning)을 가능하게 한다.

GPT는 먼저 토큰화(Tokenization)와 임베딩 연산(Embedding Operation)을 통해 텍스트 정보(Textual Information)를 수치적 표현(Numerical Representation)으로 변환한다. 하위 단어 토큰화(Subword Tokenization)는 텍스트 시퀀스를 연산적으로 처리하기 용이한 단위(Computationally Manageable Unit)로 분할하며, 토큰 임베딩(Token Embedding)은 이러한 단위를 고차원 벡터 공간(High-Dimensional Vector Space)으로 매핑한다. 순차적 관계를 보존하고 서로 다른 위치에 나타나는 토큰을 구분하기 위해 위치 정보(Positional Information)가 아키텍처에 통합된다.

GPT의 내부 아키텍처(Internal Architecture)는 인과적 다중 헤드 자기 주의(Causal Multi-Head Self-Attention), 순방향 신경망(Feedforward Neural Network), 잔차 연결(Residual Connection), 정규화 메커니즘(Normalization Mechanism)을 포함하는 여러 개의 적층된 트랜스포머 디코더 블록(Stacked Transformer Decoder Block)으로 구성된다. 각각의 연속적인 연산 계층(Computational Layer)은 토큰 표현(Token Representation)을 점차 문맥화된 특징(Contextualized Feature)으로 변환한다. 초기 트랜스포머 디코더와 달리 GPT는 별도의 인코더(Encoder) 또는 인코더-디코더 교차 주의 메커니즘(Encoder-Decoder Cross-Attention Mechanism)을 필요로 하지 않는다.

인과적 주의 마스킹(Causal Attention Masking)은 GPT의 연산 아키텍처(Computational Architecture)를 구성하는 필수 요소이다. 학습 과정에서 주의 마스크(Attention Mask)는 개별 위치가 입력 시퀀스(Input Sequence) 내의 후속 토큰(Subsequent Token)에 접근하는 것을 방지한다. 이러한 제한은 자기회귀 학습 목표(Autoregressive Learning Objective)를 유지하면서 알려진 학습 시퀀스(Training Sequence)에 대한 병렬 연산(Parallel Computation)을 가능하게 한다. 그러나 추론(Inference) 과정에서는 각각의 예측이 이전 출력에 의존하기 때문에 일반적으로 출력 토큰(Output Token)이 순차적으로 생성된다.

일반적으로 GPT-1이라고 불리는 초기 GPT 모델은 약 1억 1,700만 개의 매개변수(Parameter)를 포함하였으며, 12개의 계층으로 구성된 트랜스포머 아키텍처를 사용하였다. GPT-1은 비지도 생성형 사전학습(Unsupervised Generative Pretraining)과 이후의 지도 작업 특화 미세조정(Supervised Task-Specific Fine-Tuning)으로 구성되는 2단계 개발 방법론(Two-Stage Development Methodology)을 도입하였다. 이러한 접근 방식은 광범위하게 학습된 언어 표현(Linguistic Representation)이 다양한 자연어 이해 작업(Natural Language Understanding Task)의 성능을 향상시킬 수 있음을 입증하였다.

2019년에 소개된 GPT-2는 생성형 언어 모델링(Generative Language Modeling)의 규모를 크게 확장하였다. 가장 큰 모델 구성(Model Configuration)은 약 15억 개의 매개변수를 포함하였으며, 이전보다 훨씬 방대한 텍스트 데이터세트를 사용하여 학습되었다. GPT-2는 일관성 있는 텍스트 생성(Coherent Text Generation)과 제로샷 작업 수행(Zero-Shot Task Performance)에서 향상된 능력을 입증하였다. 이는 언어 모델이 각각의 개별 응용 분야에 대한 명시적인 지도 학습(Explicit Supervised Learning) 없이도 전이 가능한 능력(Transferable Capability)을 획득할 수 있음을 시사하였다.

2020년에 소개된 GPT-3는 1,750억 개의 매개변수를 포함하는 모델을 통해 생성형 사전학습 패러다임(Generative Pretraining Paradigm)을 더욱 확장하였다. GPT-3의 개발은 모델 용량(Model Capacity), 학습 데이터(Training Data), 연산 자원(Computational Resource)을 확장하는 방식의 효과를 입증하였다. GPT-3는 텍스트 생성(Text Generation), 언어 번역(Language Translation), 질의응답(Question Answering), 입력 문맥(Input Context) 내에 직접 제공된 예제를 통한 작업 적응(Task Adaptation)에서 상당한 성능 향상을 보여주었다.

문맥 내 학습(In-Context Learning)은 대규모 GPT 모델과 관련된 중요한 능력으로 등장하였다. 사용자는 기존의 미세조정(Conventional Fine-Tuning)을 통해 모델 매개변수를 수정하는 대신 입력 시퀀스 내에 지시사항(Instruction), 예제(Example), 문맥적 정보(Contextual Information)를 제공할 수 있다. 제로샷 학습(Zero-Shot Learning), 원샷 학습(One-Shot Learning), 퓨샷 학습(Few-Shot Learning)은 이러한 상호작용(Interaction)의 서로 다른 구성을 나타내며, 단일 사전학습 모델(Pretrained Model)이 추가적인 매개변수 갱신(Parameter Update) 없이 다양한 작업을 수행할 수 있도록 한다.

GPT의 생성 과정(Generation Process)은 후속 토큰을 반복적으로 예측하고 선택하는 방식에 의존한다. 출력 표현(Output Representation)은 어휘 로짓(Vocabulary Logit)으로 투영된 후 확률 분포로 변환된다. 온도(Temperature), 상위 K개 샘플링(Top-K Sampling), 핵 샘플링(Nucleus Sampling)과 같은 생성 매개변수(Generation Parameter)는 생성된 시퀀스의 다양성(Diversity)과 예측 가능성(Predictability)에 영향을 미친다. 키-값 캐싱(Key-Value Caching, KV Caching)은 연속적인 자기회귀 생성 단계(Autoregressive Generation Step)에서 중복된 주의 연산(Redundant Attention Computation)을 감소시킨다.

지시사항 조정(Instruction Tuning)과 인간 피드백(Human Feedback)은 이후 GPT의 기능을 기존의 언어 완성(Language Completion) 이상으로 확장하였다. 지도 미세조정(Supervised Fine-Tuning, SFT)과 인간 피드백 기반 강화학습(Reinforcement Learning from Human Feedback, RLHF)은 생성된 응답(Generated Response)이 사용자의 지시사항(User Instruction)과 인간의 선호도(Human Preference)에 부합하도록 지원하였다. 이러한 발전은 상호작용형 문제 해결(Interactive Problem-Solving), 정보 종합(Information Synthesis), 작업 지향적 의사소통(Task-Oriented Communication)을 지원할 수 있는 대화형 인공지능 시스템(Conversational Artificial Intelligence System)의 등장에 기여하였다.

상당한 능력에도 불구하고 GPT는 중요한 아키텍처적 및 인식론적 한계(Architectural and Epistemological Limitation)를 가지고 있다. GPT의 예측은 근본적으로 사실 검증(Factual Verification)이 보장된 결과가 아니라 학습된 통계적 관계(Learned Statistical Relationship)에서 도출된다. 결과적으로 생성된 출력에는 환각(Hallucination), 비일관성(Inconsistency), 오래된 정보(Outdated Information), 추론 오류(Reasoning Error)가 포함될 수 있다. 문맥 창의 한계(Context Window Limitation), 연산 요구사항(Computational Requirement), 순차적 생성 지연시간(Sequential Generation Latency) 역시 실제 시스템 성능(Practical System Performance)에 영향을 미친다.

GPT의 중요성은 자연어 생성(Natural Language Generation, NLG)을 넘어 소프트웨어 공학(Software Engineering), 과학 연구(Scientific Research), 교육(Education), 다중 모달 지능(Multimodal Intelligence), 자율 에이전트 시스템(Autonomous Agent System)으로 확장된다. GPT의 아키텍처는 외부 지식 검색(External Knowledge Retrieval), 연산 도구(Computational Tool), 기억 메커니즘(Memory Mechanism), 구조화된 추론 워크플로우(Structured Reasoning Workflow)를 통합하기 위한 기반을 제공한다. 이러한 확장(Extension)은 생성형 모델(Generative Model)이 외부 정보(External Information) 및 연산 환경(Computational Environment)과의 상호작용을 요구하는 점차 복잡해지는 작업에 참여할 수 있도록 한다.

GPT의 발전은 생성형 사전학습(Generative Pretraining)을 현대 인공지능(Modern Artificial Intelligence)의 핵심 패러다임(Central Paradigm)으로 확립하였다. 인과적 주의(Causal Attention), 대규모 자기지도 학습(Large-Scale Self-Supervised Learning), 전이 가능한 문맥적 표현(Transferable Contextual Representation)을 결합함으로써 GPT는 언어 모델링(Language Modeling)을 범용 연산 지능(General-Purpose Computational Intelligence)을 위한 기반으로 전환하였다. 그럼에도 불구하고 GPT의 능력 자체가 범용 인공지능(Artificial General Intelligence, AGI)의 확립을 의미하는 것은 아니며, 신뢰성(Reliability), 추론(Reasoning), 현실 기반 정합성(Grounding), 자율 학습(Autonomous Learning) 측면에서 추가적인 기술적 발전이 여전히 필요하다.

## 08.04 Mixture of Experts

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

전문가 혼합(Mixture of Experts, MoE)은 개별 예측에 필요한 연산 비용(Computational Cost)을 비례적으로 증가시키지 않으면서 인공지능 모델(Artificial Intelligence Model)의 표현 능력(Representational Capacity)을 확장하기 위해 설계된 아키텍처적 접근 방식(Architectural Approach)이다. 각각의 입력에 대해 모든 신경망 매개변수(Neural Network Parameter)를 활성화하는 대신, MoE는 전문가(Expert)라고 불리는 특화된 연산 구성 요소(Specialized Computational Component)를 선택적으로 활성화한다. 이러한 원리는 조건부 연산(Conditional Computation)을 가능하게 하며, 기존의 밀집 신경망 확장(Dense Neural Network Scaling)에 대한 대안적인 접근 방식을 제공한다.

전문가 혼합의 이론적 기반(Theoretical Foundation)은 1990년대 초반에 형성되었으며, 특히 적응형 지역 전문가 혼합(Adaptive Mixtures of Local Experts)에 관한 연구에서 비롯되었다. 이러한 초기 아키텍처는 복잡한 학습 문제(Complex Learning Problem)를 더 작은 연산 하위 문제(Computational Subproblem)로 분할하고, 서로 다른 입력 패턴(Input Pattern)에 특화된 신경망을 할당하였다. 게이팅 메커니즘(Gating Mechanism)은 개별 전문가의 출력(Expert Output)이 최종 예측(Final Prediction)에 어떻게 기여할 것인지를 결정함으로써 공동 학습(Joint Learning)을 통한 전문화(Specialization)를 가능하게 하였다.

기존의 밀집 트랜스포머 아키텍처(Dense Transformer Architecture)는 개별 토큰(Token)을 처리할 때 연산 계층(Computational Layer) 내의 사실상 모든 매개변수를 활성화한다. 따라서 모델 용량(Model Capacity)의 증가는 일반적으로 학습(Training)과 추론(Inference) 과정 모두에서 연산 요구량(Computational Requirement)의 증가로 이어진다. 전문가 혼합은 전체 매개변수 용량(Total Parameter Capacity)과 특정 입력을 처리하는 과정에서 실제로 활성화되는 매개변수의 수(Number of Active Parameters)를 분리함으로써 이러한 한계를 해결한다.

일반적인 트랜스포머 기반 전문가 혼합 아키텍처(Transformer-Based MoE Architecture)는 선택된 위치별 순방향 신경망(Position-Wise Feedforward Network)을 여러 개의 독립적인 전문가 신경망(Independent Expert Network)으로 대체한다. 각각의 전문가는 일반적으로 자체적인 학습 가능 매개변수(Trainable Parameter)와 비선형 변환 함수(Nonlinear Transformation Function)를 보유한다. 주의 메커니즘(Attention Mechanism)과 기타 공유 아키텍처 구성 요소(Shared Architectural Component)는 문맥적 정보 통합(Contextual Information Integration)을 담당하며, 전문가 신경망은 선택적으로 활성화되는 연산 변환(Computational Transformation)을 제공한다.

게이팅 신경망(Gating Network)이라고도 불리는 라우팅 메커니즘(Routing Mechanism)은 각각의 입력 토큰(Input Token)을 어떤 전문가가 처리할 것인지를 결정한다. 라우팅 메커니즘은 문맥화된 토큰 표현(Contextualized Token Representation)을 입력받고, 사용 가능한 전문가들과 관련된 라우팅 점수(Routing Score)를 계산한다. 이러한 점수는 입력 표현(Input Representation)과 전문가 매개변수(Expert Parameter) 사이에서 학습된 관계(Learned Relationship)를 반영한다. 이후 라우팅 메커니즘은 사전에 정의된 선택 전략(Selection Strategy)에 따라 적절한 전문가를 선택한다.

상위 K개 라우팅(Top-K Routing)은 희소 전문가 혼합 아키텍처(Sparse Mixture of Experts Architecture)에서 널리 채택되는 접근 방식이다. 라우터(Router)는 모든 토큰을 사용 가능한 전체 전문가에게 분배하는 대신 가장 높은 라우팅 점수를 가진 제한된 수의 전문가를 선택한다. 선택된 전문가의 출력은 라우팅 가중치(Routing Weight)를 사용하여 결합되며, 이를 통해 최종 표현(Final Representation)이 구성된다. 이러한 선택적 활성화(Selective Activation)는 모든 전문가를 동시에 활성화하는 방식과 비교하여 산술 연산(Arithmetic Operation)의 양을 크게 감소시킨다.

전문가 전문화(Expert Specialization)는 라우팅 결정(Routing Decision), 학습 데이터(Training Data), 매개변수 최적화(Parameter Optimization) 사이의 상호작용을 통해 나타난다. 서로 다른 전문가들은 특정 언어적 구조(Linguistic Structure), 의미론적 패턴(Semantic Pattern), 프로그래밍 언어(Programming Language) 또는 기타 표현 특성(Representational Characteristic)을 처리하는 데 점차 높은 효과성을 갖출 수 있다. 그러나 전문가 전문화가 반드시 해석 가능한 것(Interpretable)은 아니며, 개별 전문가가 항상 명확하게 식별할 수 있는 지식 영역(Knowledge Domain)에 대응하는 것은 아니다.

부하 균형(Load Balancing)은 전문가 혼합 아키텍처에서 중요한 기술적 과제(Technical Challenge)를 구성한다. 적절한 제약 조건(Constraint)이 없으면 라우팅 메커니즘은 일부 전문가만 반복적으로 선택하고 나머지 전문가의 활용도를 낮출 수 있다. 보조 부하 균형 손실(Auxiliary Load-Balancing Loss)과 라우팅 정규화(Routing Regularization)는 더욱 균형 잡힌 토큰 분배(Token Distribution)를 유도하여 연산 자원 활용률(Computational Resource Utilization)을 향상시키고, 대규모 모델 학습(Large-Scale Model Training) 과정에서 전문가 붕괴(Expert Collapse)가 발생할 위험을 감소시킨다.

전문가 용량(Expert Capacity)은 특정 연산 배치(Computational Batch) 내에서 개별 전문가가 처리할 수 있는 토큰의 수를 정의한다. 라우팅 할당(Routing Assignment)이 사용 가능한 용량을 초과하는 경우, 시스템은 토큰을 다른 전문가에게 재할당(Redirection)하거나 처리 용량(Processing Capacity)을 증가시키거나 선택된 전문가의 연산을 우회(Bypass)할 수 있다. 따라서 용량 관리(Capacity Management)는 연산 효율성(Computational Efficiency), 라우팅 유연성(Routing Flexibility), 학습 안정성(Training Stability), 유용한 입력 정보의 보존(Information Preservation) 사이의 균형을 유지하는 과정이다.

대규모 전문가 혼합 학습(Large-Scale MoE Training)은 서로 다른 전문가 신경망을 여러 연산 장치(Computational Device)에 분산 배치하는 전문가 병렬화(Expert Parallelism)를 필요로 하는 경우가 많다. 입력 토큰은 선택된 전문가가 배치된 장치로 동적으로 전송되고, 해당 장치에서 지역적으로 처리된 후 출력 집계(Output Aggregation)를 위해 반환된다. 이러한 분산 아키텍처(Distributed Architecture)는 상당한 매개변수 확장(Parameter Scaling)을 가능하게 하지만, 통신 오버헤드(Communication Overhead), 동기화 요구사항(Synchronization Requirement), 고속 상호연결 기술(High-Speed Interconnect)에 대한 의존성을 발생시킨다.

희소 게이팅 전문가 혼합(Sparsely Gated Mixture of Experts), GShard, 스위치 트랜스포머(Switch Transformer), GLaM과 같은 연구 프로젝트는 대규모 조건부 연산(Large-Scale Conditional Computation)의 실현 가능성(Feasibility)을 입증하였다. 이후 등장한 Mixtral과 DeepSeekMoE를 포함한 언어 모델(Language Model)은 추가적인 라우팅 전략(Routing Strategy)과 전문가 구성 전략(Expert Organization Strategy)을 도입하였다. 이러한 발전은 희소 전문가 활성화(Sparse Expert Activation)를 현대적인 트랜스포머 기반 모델(Transformer-Based Foundation Model)의 확장을 위한 중요한 아키텍처적 방향(Architectural Direction)으로 확립하였다.

전체 매개변수(Total Parameter)와 활성 매개변수(Active Parameter)의 구분은 전문가 혼합 시스템을 평가할 때 필수적이다. 하나의 모델은 수천억 개의 매개변수를 포함하면서도 각각의 토큰에 대해 전문가 매개변수 중 일부만 활성화할 수 있다. 그럼에도 불구하고 비활성 전문가(Inactive Expert)는 여전히 저장 공간(Storage Space)과 잠재적으로 상당한 메모리 자원(Memory Resource)을 필요로 한다. 따라서 활성 매개변수의 수(Active Parameter Count)만으로는 추론 지연시간(Inference Latency), 에너지 소비량(Energy Consumption), 배포 비용(Deployment Cost)을 결정할 수 없다.

추론 과정에서 동적 전문가 선택(Dynamic Expert Selection)은 메모리 대역폭(Memory Bandwidth), 장치 간 통신(Inter-Device Communication), 연산 스케줄링(Computational Scheduling), 배치 관리(Batch Management)와 관련된 추가적인 기술적 과제를 발생시킨다. 효율적인 배포(Efficient Deployment)를 위해서는 전문가 배치 최적화(Expert Placement Optimization), 양자화(Quantization), 전문가 캐싱(Expert Caching), 특화된 연산 커널(Specialized Computational Kernel)이 필요할 수 있다. 희소 활성화(Sparse Activation)의 실질적인 장점은 하드웨어 아키텍처(Hardware Architecture), 작업 부하 특성(Workload Characteristic), 기반 소프트웨어 인프라(Underlying Software Infrastructure)의 효율성에 크게 의존한다.

전문가 혼합은 라우팅 안정성(Routing Stability), 학습 복잡도(Training Complexity), 전문가 중복성(Expert Redundancy), 모델 신뢰성(Model Reliability)과 관련된 중요한 상충 관계(Trade-Off)를 발생시킨다. 입력 표현의 작은 변화가 전문가 선택(Expert Selection)을 변경할 수 있으며, 불균형한 라우팅(Imbalanced Routing)은 예측하기 어려운 연산 작업 부하(Computational Workload)를 발생시킬 수 있다. 따라서 전문가 혼합 아키텍처를 평가할 때는 모델 정확도(Model Accuracy), 처리량(Throughput), 지연시간(Latency), 메모리 사용량(Memory Consumption), 통신 효율성(Communication Efficiency), 운영 확장성(Operational Scalability)을 종합적으로 고려해야 한다.

언어 모델링(Language Modeling)을 넘어 전문가 혼합은 다중 모달 지능(Multimodal Intelligence), 컴퓨터 비전(Computer Vision), 로보틱스(Robotics), 과학 컴퓨팅(Scientific Computing), 이질적 정보 처리(Heterogeneous Information Processing)를 지원할 수 있다. 특화된 전문가(Specialized Expert)는 서로 다른 감각 모달리티(Sensory Modality) 또는 작업 분포(Task Distribution)에 대해 상호 보완적인 변환(Complementary Transformation)을 학습할 수 있다. 공유 표현(Shared Representation)과 조건부 연산을 결합함으로써 이러한 아키텍처는 다양한 연산 능력(Computational Capability)을 하나의 통합 모델(Unified Model) 내에 결합하기 위한 유연한 기반(Flexible Foundation)을 제공한다.

전문가 혼합의 역사적 중요성(Historical Significance)은 지능(Intelligence)을 향상시키기 위해 점점 더 큰 밀집 신경망을 활성화해야 한다는 기존의 가정(Assumption)에서 벗어났다는 점에 있다. 전문화(Specialization), 동적 라우팅(Dynamic Routing), 희소 활성화(Sparse Activation), 분산 컴퓨팅(Distributed Computing)을 결합함으로써 MoE는 인공지능을 위한 대안적인 확장 패러다임(Alternative Scaling Paradigm)을 제공한다. 이러한 아키텍처의 지속적인 발전은 라우팅 알고리즘(Routing Algorithm), 하드웨어 인프라(Hardware Infrastructure), 학습 안정성(Training Stability), 효율적인 자원 관리(Efficient Resource Management)의 기술적 진보에 의존한다.

## 08.05 Multimodal Transformers

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

다중 모달 트랜스포머(Multimodal Transformer)는 주의 기반 학습(Attention-Based Learning)을 기존의 텍스트 정보(Textual Information) 이상으로 확장하는 중요한 아키텍처적 진보(Architectural Advancement)를 나타낸다. 이러한 아키텍처는 인공지능 시스템(Artificial Intelligence System)이 텍스트(Text), 이미지(Image), 오디오(Audio), 비디오(Video), 센서 관측 정보(Sensor Observation)를 포함하는 여러 모달리티(Modality)에 걸쳐 정보를 처리하고, 통합하며, 생성할 수 있도록 한다. 이러한 발전은 통합 연산 프레임워크(Unified Computational Framework) 내에서 이질적 정보(Heterogeneous Information)를 해석할 수 있는 지능형 시스템(Intelligent System)을 구축하기 위한 기반을 확립한다.

전통적인 인공지능 시스템은 서로 다른 정보 모달리티(Information Modality)를 처리하기 위해 개별적인 아키텍처를 사용하는 경우가 많았다. 합성곱 신경망(Convolutional Neural Network, CNN)은 시각 정보 처리(Visual Processing)에 특화되었으며, 순환 신경망(Recurrent Neural Network, RNN)은 순차적 정보 처리(Sequential Information Processing)를 지원하고, 전용 신호 처리 아키텍처(Dedicated Signal Processing Architecture)는 오디오 및 센서 데이터(Sensor Data)를 처리하였다. 이러한 접근 방식은 개별 영역에서는 효과적이었지만, 이질적인 정보 출처(Heterogeneous Information Source) 사이의 관계를 통합하는 데 어려움이 있었다.

트랜스포머 아키텍처(Transformer Architecture)는 주의 메커니즘(Attention Mechanism)이 모달리티 특화 데이터 구조(Modality-Specific Data Structure)가 아닌 수치적 표현(Numerical Representation)을 기반으로 작동하기 때문에 다중 모달 학습(Multimodal Learning)을 위한 유연한 기반(Flexible Foundation)을 제공한다. 정보가 호환 가능한 임베딩 벡터(Compatible Embedding Vector)로 변환되면 주의 메커니즘은 서로 다른 표현 요소(Representational Element) 사이의 관계를 형성할 수 있다. 이러한 아키텍처적 유연성(Architectural Flexibility)은 텍스트, 시각, 음향 및 공간 정보(Spatial Information)가 공유 문맥 연산(Shared Contextual Computation)에 참여할 수 있도록 한다.

다중 모달 처리(Multimodal Processing)는 모달리티 특화 토큰화(Modality-Specific Tokenization)와 임베딩 연산(Embedding Operation)에서 시작된다. 텍스트는 언어 토큰(Linguistic Token)으로 분할되며, 이미지는 공간 패치(Spatial Patch)로 분할될 수 있고, 오디오 신호(Audio Signal)는 시간적 세그먼트(Temporal Segment) 또는 스펙트로그램 특징(Spectrogram Feature)을 통해 표현될 수 있다. 비디오와 센서 관측 정보는 추가적인 공간적 및 시간적 표현(Spatial and Temporal Representation)을 필요로 한다. 이러한 이질적 입력(Heterogeneous Input)은 이후 주의 기반 처리(Attention-Based Processing)를 위해 호환 가능한 연산 차원(Compatible Computational Dimension)으로 투영된다.

모달리티 특화 인코더(Modality-Specific Encoder)는 다중 모달 통합(Multimodal Integration)이 이루어지기 전에 원시 관측 정보(Raw Observation)를 의미 있는 내부 표현(Internal Representation)으로 변환한다. 비전 트랜스포머(Vision Transformer, ViT)는 시각적 특징(Visual Feature)을 추출할 수 있으며, 오디오 인코더(Audio Encoder)는 음향적 특성(Acoustic Characteristic)을 포착하고, 언어 인코더(Language Encoder)는 언어적 정보(Linguistic Information)를 표현할 수 있다. 이후 투영 계층(Projection Layer)과 모달리티 어댑터(Modality Adapter)는 이러한 표현을 공유 트랜스포머 아키텍처(Shared Transformer Architecture)의 차원적 및 통계적 요구사항(Dimensional and Statistical Requirement)에 맞추어 정렬한다.

다중 모달 융합(Multimodal Fusion)은 서로 다른 모달리티에서 생성된 정보가 어떻게 통합되는지를 결정한다. 초기 융합(Early Fusion)은 광범위한 문맥 처리(Contextual Processing)가 이루어지기 전에 표현을 결합하는 반면, 후기 융합(Late Fusion)은 독립적으로 처리된 표현을 후속 연산 단계(Computational Stage)에서 통합한다. 중간 융합(Intermediate Fusion)은 여러 신경망 계층(Network Layer)에 걸쳐 정보 교환(Information Exchange)을 가능하게 한다. 각각의 접근 방식은 연산 효율성(Computational Efficiency), 표현 유연성(Representational Flexibility), 교차 모달 상호작용(Cross-Modal Interaction)과 관련된 서로 다른 상충 관계(Trade-Off)를 발생시킨다.

교차 주의(Cross-Attention)는 다중 모달 트랜스포머 아키텍처 내에서 특히 중요한 메커니즘을 구성한다. 하나의 모달리티에서 생성된 질의(Query)는 다른 모달리티에서 도출된 키(Key) 및 값(Value)과 상호작용하며, 이를 통해 표현 경계(Representational Boundary)를 넘어 동적인 정보 검색(Dynamic Information Retrieval)이 가능해진다. 예를 들어 텍스트 질의(Textual Query)는 이미지 내에서 관련된 시각적 영역(Visual Region)을 식별할 수 있으며, 시각적 표현(Visual Representation)은 다중 모달 추론(Multimodal Reasoning) 과정에서 관련된 언어적 정보를 검색할 수 있다.

다중 모달 자기 주의(Multimodal Self-Attention)는 서로 다른 모달리티의 토큰(Token)을 하나의 공유 시퀀스(Shared Sequence) 내에서 결합함으로써 대안적인 통합 전략(Alternative Integration Strategy)을 제공한다. 개별 토큰은 원래의 정보 출처(Information Source)와 관계없이 접근 가능한 다른 토큰들과 관계를 형성할 수 있다. 모달리티 임베딩(Modality Embedding), 위치 인코딩(Positional Encoding), 주의 마스크(Attention Mask)는 구조적 구분(Structural Distinction)을 유지하는 동시에 언어적, 시각적, 음향적 및 시간적 표현 사이의 문맥적 관계(Contextual Relationship)를 형성할 수 있도록 지원한다.

교차 모달 정렬(Cross-Modal Alignment)은 이질적인 표현 사이에서 의미 있는 대응 관계(Meaningful Correspondence)를 확립하기 위해 필수적이다. 대조 학습(Contrastive Learning)은 이미지와 해당 텍스트 설명(Textual Description)처럼 의미론적으로 관련된 관측 정보(Semantically Related Observation)가 공유 임베딩 공간(Shared Embedding Space) 내에서 서로 가까운 위치를 차지하도록 유도한다. 관련성이 없는 관측 정보(Unrelated Observation)는 최적화 목표(Optimization Objective)를 통해 서로 분리된다. 이러한 과정은 다중 모달 검색(Multimodal Retrieval), 의미론적 매칭(Semantic Matching), 제로샷 분류(Zero-Shot Classification), 전이 가능한 표현 학습(Transferable Representation Learning)을 지원한다.

ViLBERT, LXMERT, CLIP, Flamingo와 같은 연구 아키텍처(Research Architecture)는 다중 모달 표현 학습(Multimodal Representation Learning)과 정보 통합(Information Integration)을 위한 서로 다른 접근 방식을 입증하였다. CLIP은 대조 학습을 통해 효과적인 이미지-텍스트 정렬(Image-Text Alignment)을 확립하였으며, Flamingo는 교차 주의를 통해 시각적 표현과 언어 생성(Language Generation)을 결합하였다. 이러한 발전은 점차 다양해지는 응용 분야(Application)를 지원할 수 있는 다중 모달 기반 모델(Multimodal Foundation Model)의 등장에 기여하였다.

다중 모달 생성형 트랜스포머(Multimodal Generative Transformer)는 표현 학습(Representation Learning)을 조건부 정보 생성(Conditional Information Generation)으로 확장한다. 이러한 시스템은 이미지로부터 텍스트 설명을 생성하고, 언어적 지시사항(Linguistic Instruction)으로부터 시각적 콘텐츠(Visual Content)를 생성하며, 비디오 시퀀스(Video Sequence)를 해석하고, 여러 입력 모달리티(Input Modality)에 걸쳐 정보를 종합할 수 있다. 아키텍처 설계(Architectural Design)에 따라 생성 과정은 자기회귀 예측(Autoregressive Prediction), 확산 과정(Diffusion Process), 공유 문맥적 표현(Shared Contextual Representation)에 연결된 특화된 모달리티별 디코더(Specialized Modality-Specific Decoder)를 포함할 수 있다.

다중 모달 트랜스포머의 학습(Training)은 서로 다른 모달리티에 걸쳐 적절하게 연관된 관측 정보를 포함하는 방대한 데이터세트(Dataset)를 필요로 한다. 이미지-설명 쌍(Image-Caption Pair), 동기화된 오디오-비디오 기록(Synchronized Audio-Video Recording), 주석이 부여된 시각적 문서(Annotated Visual Document), 시간적으로 정렬된 센서 측정값(Temporally Aligned Sensor Measurement)은 중요한 학습 자원(Learning Resource)을 제공한다. 학습 목표(Training Objective)는 상호 보완적인 표현 능력(Complementary Representational Capability)을 확립하기 위해 대조 학습, 마스킹 예측(Masked Prediction), 교차 모달 매칭(Cross-Modal Matching), 자기회귀 생성(Autoregressive Generation)을 결합할 수 있다.

다중 모달 트랜스포머는 이질적인 입력이 매우 긴 토큰 시퀀스(Token Sequence)를 생성할 수 있기 때문에 상당한 연산상의 과제(Computational Challenge)를 발생시킨다. 고해상도 이미지(High-Resolution Image), 장시간 비디오 기록(Extended Video Recording), 연속적인 센서 데이터 스트림(Continuous Sensor Stream)은 주의 연산 복잡도(Attention Complexity)와 메모리 사용량(Memory Consumption)을 크게 증가시킨다. 토큰 압축(Token Compression), 계층적 인코딩(Hierarchical Encoding), 희소 주의(Sparse Attention), 효율적인 특징 선택(Efficient Feature Selection)은 목표 작업(Target Task)과 관련된 정보를 보존하면서 이러한 연산 요구사항(Computational Requirement)을 관리할 수 있도록 지원한다.

로보틱스(Robotics)와 자율 시스템(Autonomous System)에서 다중 모달 트랜스포머는 카메라 관측 정보(Camera Observation), 깊이 측정값(Depth Measurement), 라이다 데이터(Light Detection and Ranging Data, LiDAR Data), 고유수용감각 정보(Proprioceptive Information), 자연어 지시사항(Natural Language Instruction)을 통합할 수 있다. 이러한 통합 표현(Integrated Representation)은 환경 인식(Environmental Perception), 공간 추론(Spatial Reasoning), 작업 계획(Task Planning), 행동 예측(Action Prediction)을 지원한다. 그러나 신뢰할 수 있는 물리적 환경 배포(Reliable Physical Deployment)를 위해서는 센서 동기화(Sensor Synchronization), 기하학적 일관성(Geometric Consistency), 실시간 처리(Real-Time Processing), 독립적인 안전 메커니즘(Independent Safety Mechanism)이 추가적으로 필요하다.

상당한 능력에도 불구하고 다중 모달 트랜스포머는 교차 모달 환각(Cross-Modal Hallucination), 비일관적인 정보 정렬(Inconsistent Information Alignment), 모달리티 누락(Missing Modality), 불충분한 물리적 기반 정합성(Insufficient Physical Grounding)과 관련된 한계를 가지고 있다. 모델은 실제 관측 정보(Actual Observation)에 의해 뒷받침되지 않는 그럴듯한 해석(Plausible Interpretation)을 생성할 수 있다. 따라서 신뢰할 수 있는 배포(Reliable Deployment)를 위해서는 모달리티별 정확도(Modality-Specific Accuracy), 교차 모달 일관성(Cross-Modal Consistency), 불확실성 추정(Uncertainty Estimation), 변화하는 환경 조건(Changing Environmental Condition)에서의 강건성(Robustness)에 대한 체계적인 평가(Systematic Evaluation)가 필요하다.

다중 모달 트랜스포머의 역사적 중요성(Historical Significance)은 고립된 모달리티 특화 지능(Isolated Modality-Specific Intelligence)에서 통합 정보 처리(Integrated Information Processing)로 전환하였다는 점에 있다. 주의 메커니즘, 공유 표현(Shared Representation), 교차 모달 정렬, 생성형 학습(Generative Learning)을 결합함으로써 이러한 아키텍처는 다중 모달 인공지능(Multimodal Artificial Intelligence)을 위한 기반을 제공한다. 이러한 아키텍처의 지속적인 발전은 더욱 높은 능력을 갖춘 기반 모델(Foundation Model), 체화 지능(Embodied Intelligence), 디지털 지식(Digital Knowledge)과 물리적 관측 정보(Physical Observation)를 연결하는 시스템의 발전을 지원한다.
