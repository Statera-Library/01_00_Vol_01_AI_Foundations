**Volume 00.01. AI Foundations**

# 09. The LLM Revolution

## 09.00 What are LLMs

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

대규모 언어 모델(Large Language Models, LLMs)은 대규모 신경망(Large-Scale Neural Networks)을 통해 인간의 언어를 처리하고 해석하며 생성하도록 설계된 고도화된 인공지능 시스템(Artificial Intelligence Systems)이다. 이는 전통적인 자연어 처리(Natural Language Processing, NLP) 시스템에서 범용 언어 지능(General-Purpose Language Intelligence)으로 발전하는 근본적인 진화를 의미한다. 대규모 언어 모델은 수동으로 정의된 언어 규칙(Linguistic Rules)에 의존하는 대신, 방대한 데이터셋(Datasets)을 학습함으로써 언어 구조(Linguistic Structures), 의미적 관계(Semantic Relationships), 문맥적 패턴(Contextual Patterns)을 습득한다.

대규모 언어 모델의 역사적 발전은 선행 언어 시퀀스(Preceding Linguistic Sequences)를 기반으로 단어의 출현 확률을 추정하는 통계적 언어 모델(Statistical Language Models)에서 시작되었다. 엔그램 모델(n-gram Models)과 같은 초기 접근 방식은 장거리 의존성(Long-Range Dependencies)을 포착하지 못한다는 한계가 있었다. 순환 신경망(Recurrent Neural Networks, RNNs)과 장단기 기억 신경망(Long Short-Term Memory, LSTM)은 순차적 처리(Sequential Processing) 능력을 향상시켰으며, 트랜스포머 아키텍처(Transformer Architecture)는 현대적인 언어 모델링(Language Modeling)을 위한 더욱 확장성 높은 기반을 확립하였다.

대부분의 현대적인 대규모 언어 모델은 시퀀스(Sequence) 내부의 토큰(Token) 간 관계를 식별하기 위해 어텐션 메커니즘(Attention Mechanism)을 활용하는 트랜스포머 아키텍처(Transformer Architecture)를 기반으로 구축된다. 자기 어텐션(Self-Attention)은 순차적 순환 처리(Sequential Recurrence)에만 의존하지 않고 다양한 언어적 요소의 문맥적 중요성(Contextual Importance)을 평가할 수 있도록 한다. 이러한 아키텍처 혁신(Architectural Innovation)은 문맥적 표현(Contextual Representation) 능력을 크게 향상시키며, 학습 과정에서 효율적인 병렬 연산(Parallel Computation)을 가능하게 한다.

대규모 언어 모델 내부의 언어 처리(Language Processing)는 텍스트 정보를 토큰(Token)이라는 개별적인 연산 단위(Computational Unit)로 변환하는 토큰화(Tokenization)에서 시작된다. 토큰은 완전한 단어(Word), 하위 단어(Subword), 문자(Character) 또는 기타 언어적 구성 요소(Linguistic Fragment)를 나타낼 수 있다. 각각의 토큰은 이후 임베딩 메커니즘(Embedding Mechanism)을 통해 수치 벡터(Numerical Vector)로 변환된다. 이러한 표현 방식은 신경망이 언어 정보를 수학적으로 처리하고 서로 다른 개념 사이의 관계를 포착할 수 있도록 한다.

대규모(Large)라는 용어는 주로 모델 매개변수(Model Parameters), 학습 데이터셋(Training Datasets), 연산 자원(Computational Resources)의 규모를 의미한다. 매개변수(Parameter)는 신경망 전체에서 정보가 변환되는 방식을 결정하는 조정 가능한 수치 값이다. 현대적인 대규모 언어 모델은 수십억 개에서 수천억 개에 이르는 매개변수를 포함할 수 있다. 그러나 아키텍처 효율성(Architectural Efficiency), 데이터 품질(Data Quality), 학습 방법론(Training Methodologies) 역시 전체적인 성능에 영향을 미치므로 매개변수의 수만으로 지능(Intelligence)을 결정할 수는 없다.

많은 생성형 대규모 언어 모델(Generative LLMs)의 근본적인 학습 목표(Learning Objective)는 다음 토큰 예측(Next-Token Prediction)이다. 학습 과정에서 모델은 일련의 토큰 시퀀스(Token Sequence)를 입력받고, 주어진 문맥(Context)을 기반으로 다음에 등장할 토큰을 예측한다. 예측 오차(Prediction Error)는 손실 함수(Loss Function)를 통해 측정되며, 모델 매개변수는 최적화 알고리즘(Optimization Algorithms)을 통해 조정된다. 방대한 데이터셋에 대해 이러한 과정을 반복함으로써 모델은 점차 정교한 언어적 표현(Linguistic Representations)을 습득하게 된다.

사전 학습(Pretraining)은 도서, 기술 문서, 웹사이트, 과학 논문, 프로그래밍 코드(Programming Code) 등 다양한 정보원에 모델을 노출함으로써 대규모 언어 모델에 광범위한 언어적 및 개념적 능력(Linguistic and Conceptual Capabilities)을 제공한다. 전통적인 지도 학습(Supervised Learning)과 달리 자기 지도 학습(Self-Supervised Learning)은 기존 데이터에서 학습 목표(Training Targets)를 직접 도출할 수 있다. 이러한 접근 방식은 수동으로 레이블이 지정된 데이터셋(Manually Labeled Datasets)에 대한 의존성을 감소시키고 범용 기반 모델(General-Purpose Foundation Models)의 개발을 지원한다.

대규모 언어 모델의 가장 중요한 특징 중 하나는 공통 신경망 아키텍처(Shared Neural Architecture)를 활용하여 다양한 작업을 수행할 수 있다는 점이다. 전통적인 기계 학습 시스템(Machine Learning Systems)은 일반적으로 개별 응용 분야마다 별도의 모델이나 특화된 학습(Specialized Training)을 필요로 한다. 반면 대규모 언어 모델은 자연어 명령(Natural Language Instructions)을 통해 번역(Translation), 요약(Summarization), 질의응답(Question Answering), 정보 추출(Information Extraction), 텍스트 분류(Text Classification), 프로그래밍 지원(Programming Assistance) 등을 수행할 수 있으며, 많은 경우 기본 매개변수를 변경할 필요가 없다.

문맥 내 학습(In-Context Learning)은 입력 시퀀스(Input Sequence)에 포함된 명령과 예제를 기반으로 대규모 언어 모델이 응답을 적응적으로 조정할 수 있도록 한다. 제로샷 학습(Zero-Shot Learning)은 명시적인 시범 예제 없이 작업을 수행하는 방식이며, 퓨샷 학습(Few-Shot Learning)은 제한된 수의 예제를 제공하는 방식이다. 이러한 능력은 사전 학습된 모델(Pretrained Models)이 이전에 습득한 표현을 익숙하지 않은 작업에 적용할 수 있음을 보여준다. 다만 그 효과는 작업 복잡도(Task Complexity)와 문맥 품질(Contextual Quality)에 따라 달라진다.

대규모 언어 모델이 습득한 지식(Knowledge)은 명시적인 데이터베이스 레코드(Explicit Database Records) 형태로만 저장되는 것이 아니라 신경망 매개변수(Neural Network Parameters) 전반에 분산되어 표현된다. 이러한 분산 표현(Distributed Representation)은 모델이 개념을 연관시키고 의미적 유사성(Semantic Similarity)을 인식하며 문맥에 적합한 응답을 생성할 수 있도록 한다. 그러나 매개변수 기반 지식(Parametric Knowledge)은 사실적 정확성(Factual Accuracy)이나 투명한 정보 출처(Information Provenance)를 보장하지 않으므로, 지식 집약적 응용 분야(Knowledge-Intensive Applications)에서는 외부 검증(External Verification)이 필수적이다.

명령어 튜닝(Instruction Tuning)은 사전 학습된 언어 모델을 인간의 요청에 더욱 효과적으로 응답할 수 있는 시스템으로 발전시킨다. 명령어-응답 데이터셋(Instruction-Response Datasets)을 활용한 추가 학습은 작업 해석(Task Interpretation), 응답 구성(Response Organization), 대화 행동(Conversational Behavior)을 향상시킨다. 인간 피드백 기반 강화 학습(Reinforcement Learning from Human Feedback, RLHF)과 관련 선호도 최적화 방법(Preference Optimization Methods)은 인간의 선호도(Human Preferences), 유용성(Usefulness), 안전 요구사항(Safety Requirements)에 따라 모델의 행동을 더욱 정교하게 조정한다.

대규모 언어 모델은 다음에 등장할 수 있는 토큰에 대한 확률 분포(Probability Distribution)를 추정하는 추론 과정(Inference Process)을 통해 응답을 생성한다. 자기회귀 생성(Autoregressive Generation)은 응답이 완성될 때까지 토큰을 반복적으로 선택하고 기존 문맥에 추가하는 방식으로 수행된다. 온도 조정(Temperature Adjustment), 상위 K개 샘플링(Top-k Sampling), 누적 확률 기반 샘플링(Top-p Sampling) 등의 디코딩 전략(Decoding Strategies)은 예측 가능성(Predictability), 다양성(Diversity), 창의성(Creativity) 사이의 균형에 영향을 미친다. 생성된 응답은 본질적으로 사실에 기반한다고 보장되는 것이 아니라 확률적(Probabilistic) 특성을 유지한다.

뛰어난 언어적 능력(Linguistic Capabilities)에도 불구하고 대규모 언어 모델은 중요한 한계(Limitations)를 가지고 있다. 모델은 그럴듯하지만 부정확한 정보를 생성할 수 있으며, 이러한 현상은 일반적으로 환각(Hallucination)이라고 한다. 추론 능력(Reasoning Capabilities)은 일관되지 않을 수 있으며, 모델의 지식에는 학습 데이터셋에 포함된 편향(Bias)이나 부정확성(Inaccuracy)이 반영될 수 있다. 따라서 언어적 유창성(Linguistic Fluency)을 인간과 동등한 이해(Human-Equivalent Understanding), 의식(Consciousness), 신뢰할 수 있는 인과적 추론(Causal Reasoning)의 결정적인 증거로 해석해서는 안 된다.

대규모 언어 모델을 외부 지식원(External Knowledge Sources), 연산 도구(Computational Tools), 기억 시스템(Memory Systems), 응용 프로그램 인터페이스(Application Interfaces)와 통합하면 실질적인 활용 능력을 확장할 수 있다. 검색 증강 생성(Retrieval-Augmented Generation, RAG)은 추론 과정에서 관련 외부 정보를 제공하며, 도구 통합(Tool Integration)은 모델이 데이터베이스에 접근하고 계산을 수행하며 소프트웨어 환경(Software Environments)과 상호작용할 수 있도록 한다. 이러한 발전은 에이전트형 인공지능(Agentic AI)과 자율적 작업 수행(Autonomous Task Execution)을 위한 중요한 기술적 기반을 확립한다.

대규모 언어 모델의 등장은 인공지능 분야의 패러다임 전환(Paradigm Shift)을 의미하며, 언어를 인간과 연산 시스템(Computational Systems) 사이의 범용 인터페이스(General-Purpose Interface)로 변화시키고 있다. 그 중요성은 단순한 텍스트 생성(Text Generation)을 넘어 지식 처리(Knowledge Processing), 소프트웨어 개발(Software Development), 의사결정 지원(Decision Support), 지능형 자동화(Intelligent Automation)로 확장된다. 대규모 언어 모델 자체만으로 범용 인공지능(Artificial General Intelligence, AGI)을 구성하는 것은 아니지만, 더욱 적응적이고 통합된 지능 시스템(Adaptive and Integrated Intelligence Systems)을 개발하기 위한 중요한 기반을 제공한다.

## 09.01 Pretraining

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

사전 학습(Pretraining)은 대규모 언어 모델(Large Language Models, LLMs)이 특정 응용 분야에 적응하기 전에 광범위한 언어적, 의미적, 개념적 능력(Linguistic, Semantic, and Conceptual Capabilities)을 습득하는 기초 학습 과정(Foundational Learning Process)이다. 개별 작업마다 별도의 모델을 학습시키는 대신, 사전 학습은 다양한 후속 응용 분야(Downstream Applications)를 지원할 수 있는 범용 신경망 표현(General-Purpose Neural Representation)을 확립한다. 이는 현대적인 언어 기반 기반 모델(Language-Based Foundation Models) 개발의 핵심 단계를 구성한다.

사전 학습의 근본적인 원리는 신경망(Neural Network)을 방대한 양의 데이터에 노출하고 사전에 정의된 학습 목표(Learning Objectives)에 따라 매개변수(Parameters)를 최적화하는 것이다. 다양한 언어적 패턴(Linguistic Patterns)에 반복적으로 노출됨으로써 모델은 문법적 구조(Grammatical Structures), 문맥적 관계(Contextual Relationships), 개념적 연관성(Conceptual Associations)에 대한 내부 표현(Internal Representations)을 점진적으로 형성한다. 이러한 표현은 이후의 언어 이해(Language Understanding)와 언어 생성(Language Generation)을 위한 연산적 기반(Computational Foundation)을 제공한다.

자기 지도 학습(Self-Supervised Learning)은 현대적인 언어 모델의 사전 학습에서 활용되는 대표적인 방법론(Methodology)이다. 명시적으로 레이블이 지정된 학습 예제(Labeled Training Examples)를 필요로 하는 전통적인 지도 학습(Supervised Learning)과 달리, 자기 지도 학습은 입력 데이터(Input Data)에서 목표 정보(Target Information)를 직접 도출한다. 이러한 접근 방식은 광범위한 수동 주석 작업(Manual Annotation) 없이 방대한 비정형 텍스트(Unstructured Text)를 활용할 수 있도록 하며, 학습 과정의 확장성(Scalability)을 크게 향상시킨다.

자기회귀 언어 모델링(Autoregressive Language Modeling)은 가장 널리 채택되는 사전 학습 목표(Pretraining Objectives) 중 하나이다. 이러한 접근 방식에서 모델은 시퀀스(Sequence) 내부에서 이전에 관찰된 토큰(Token)을 기반으로 다음 토큰을 예측한다. 예측된 확률 분포(Predicted Probability Distributions)와 실제 토큰 사이의 차이를 최소화함으로써 모델은 언어적 의존성(Linguistic Dependencies)을 표현하는 능력을 점진적으로 향상시킨다. GPT 계열 아키텍처(GPT-Style Architectures)는 주로 이러한 인과적 언어 모델링 목표(Causal Language Modeling Objective)를 활용한다.

마스크 언어 모델링(Masked Language Modeling, MLM)은 또 다른 중요한 사전 학습 전략(Pretraining Strategy)으로, 특히 BERT와 같은 인코더 기반 아키텍처(Encoder-Based Architectures)와 밀접하게 관련되어 있다. 학습 과정에서 입력 시퀀스(Input Sequence) 내부의 일부 토큰을 마스킹(Masking)하고, 모델은 주변 문맥(Surrounding Context)을 활용하여 누락된 정보를 복원한다. 이러한 양방향 학습 접근 방식(Bidirectional Learning Approach)은 문맥적 이해(Contextual Understanding)를 지원하며, 특히 언어 표현(Language Representation)과 언어 이해 작업(Language Comprehension Tasks)에 효과적이다.

사전 학습 데이터셋(Pretraining Datasets)의 품질(Quality)과 다양성(Diversity)은 대규모 언어 모델의 성능에 상당한 영향을 미친다. 학습 말뭉치(Training Corpora)에는 도서, 웹사이트, 학술 논문, 기술 문서, 다국어 자료(Multilingual Resources), 프로그래밍 코드(Programming Code) 등이 포함될 수 있다. 이질적인 정보원(Heterogeneous Information Sources)에 대한 노출은 모델이 다양한 지식 영역(Knowledge Domains), 언어적 스타일(Linguistic Styles), 응용 환경(Application Environments)에 걸쳐 표현을 형성하도록 하며, 일반화(Generalization) 가능성을 향상시킨다.

데이터 준비(Data Preparation)는 사전 학습 파이프라인(Pretraining Pipeline)의 핵심 구성 요소이다. 원시 데이터셋(Raw Datasets)은 학습 환경(Training Environment)에 도입되기 전에 필터링(Filtering), 중복 제거(Deduplication), 정규화(Normalization), 언어 식별(Language Identification), 품질 평가(Quality Assessment) 등의 과정을 거친다. 추가적인 절차에는 개인정보(Personal Information), 유해 콘텐츠(Harmful Content), 라이선스 제한(Licensing Restrictions)에 대한 처리가 포함될 수 있다. 효과적인 데이터 큐레이션(Data Curation)은 불필요한 연산 자원 소비(Computational Expenditure)를 감소시키면서 학습된 표현의 신뢰성(Reliability)과 다양성을 향상시킨다.

토큰화(Tokenization)는 텍스트 정보를 신경망이 효율적으로 처리할 수 있는 개별적인 연산 단위(Computational Units)로 변환하는 과정이다. 대표적인 접근 방식에는 바이트 쌍 인코딩(Byte Pair Encoding, BPE), 워드피스(WordPiece), 유니그램 토큰화(Unigram Tokenization)가 포함된다. 생성된 토큰은 입력 표현(Input Representations)으로 사용되는 수치적 임베딩(Numerical Embeddings)으로 매핑된다. 토큰화 효율성(Tokenization Efficiency)은 어휘 포괄 범위(Vocabulary Coverage), 다국어 성능(Multilingual Performance), 시퀀스 길이(Sequence Length), 연산 요구사항(Computational Requirements), 사전 학습의 전반적인 효과에 영향을 미친다.

사전 학습 과정에서 모델 매개변수(Model Parameters)는 반복적인 기울기 기반 학습(Gradient-Based Learning)을 통해 최적화된다. 순전파(Forward Propagation)는 예측 결과를 생성하고, 손실 함수(Loss Function)는 예측 오차(Prediction Error)를 정량화한다. 역전파(Backpropagation)는 신경망 전체에 걸쳐 기울기(Gradient)를 계산하며, AdamW와 같은 최적화 알고리즘(Optimization Algorithms)은 모델 매개변수를 갱신한다. 학습률 스케줄(Learning Rate Schedules), 기울기 클리핑(Gradient Clipping), 정규화 기법(Regularization Techniques)은 대규모 연산 작업(Computational Workloads)에서 학습 안정성(Training Stability)과 효과적인 수렴(Convergence)에 기여한다.

대규모 사전 학습(Large-Scale Pretraining)은 그래픽 처리 장치(Graphics Processing Units, GPUs), 텐서 처리 장치(Tensor Processing Units, TPUs), 고대역폭 메모리(High-Bandwidth Memory), 고속 통신 네트워크(High-Speed Communication Networks)를 포함하는 상당한 규모의 연산 인프라(Computational Infrastructure)를 필요로 한다. 데이터 병렬화(Data Parallelism), 텐서 병렬화(Tensor Parallelism), 파이프라인 병렬화(Pipeline Parallelism)와 같은 분산 학습 전략(Distributed Training Strategies)은 연산 작업을 여러 가속기(Accelerators)에 분산할 수 있도록 한다. 이러한 기술은 개별 장치의 처리 용량을 초과하는 모델의 학습을 가능하게 한다.

스케일링 법칙(Scaling Laws)은 모델 규모(Model Size), 학습 데이터셋 규모(Training Dataset Size), 연산 자원(Computational Resources), 예측 성능(Predictive Performance) 사이의 경험적 관계(Empirical Relationships)를 설명한다. 연구 결과에 따르면 적절한 조건에서 이러한 자원을 증가시키면 학습 손실(Training Loss)이 비교적 예측 가능한 방식으로 개선될 수 있다. 그러나 효율적인 사전 학습을 위해서는 모델 규모만을 독립적으로 극대화하기보다 가용 연산 예산(Computational Budget) 내에서 매개변수 수(Parameter Count)와 학습 토큰의 양(Training Token Volume) 사이의 균형을 유지해야 한다.

사전 학습은 모델이 명시적인 기호 구조(Explicit Symbolic Structures)를 통해서만 정보를 저장하는 대신, 지식의 분산 표현(Distributed Representations of Knowledge)을 습득하도록 한다. 개념 사이의 관계는 수많은 신경망 매개변수(Neural Network Parameters)와 활성화 패턴(Activation Patterns)에 걸쳐 인코딩(Encoding)된다. 이러한 분산 지식 표현(Distributed Knowledge Representation)은 의미적 연관성(Semantic Association), 문맥적 해석(Contextual Interpretation), 지식 전이(Knowledge Transfer)를 지원하지만, 사실적 정확성(Factual Accuracy)이나 신뢰할 수 있는 논리적 추론(Logical Reasoning)을 보장하지는 않는다.

사전 학습이 진행됨에 따라 언어 모델은 직접적인 토큰 예측 목표(Token Prediction Objectives)를 넘어서는 다양한 능력을 발전시킬 수 있다. 여기에는 번역(Translation), 요약(Summarization), 프로그래밍 지원(Programming Assistance), 문맥적 적응(Contextual Adaptation), 특정 형태의 추론(Reasoning)이 포함된다. 이러한 능력은 때때로 창발적 능력(Emergent Abilities)이라고 불린다. 그러나 이러한 능력이 창발적으로 나타나는 것처럼 보이는 현상은 평가 방법(Evaluation Methods), 학습 데이터 구성(Training Data Composition), 모델 아키텍처(Model Architecture), 성능 측정에 사용되는 평가 지표(Evaluation Metrics)에 따라 달라질 수 있다.

사전 학습의 효과는 검증 손실(Validation Loss), 퍼플렉시티(Perplexity), 벤치마크 성능(Benchmark Performance), 일반화 평가(Generalization Assessment)를 통해 평가된다. 추가적인 평가에서는 다국어 처리 능력(Multilingual Capabilities), 사실적 일관성(Factual Consistency), 추론 성능(Reasoning Performance), 학습 예제의 잠재적 암기(Memorization) 여부 등을 검토한다. 지속적인 모니터링(Continuous Monitoring)은 상당한 연산 자원이 불필요하게 소비되기 전에 학습 불안정성(Training Instability), 과적합(Overfitting), 데이터 오염(Data Contamination), 수치적 오류(Numerical Errors)를 식별하는 데 도움을 준다.

사전 학습은 중요한 한계(Limitations)와 운영상의 과제(Operational Challenges)도 수반한다. 모델은 학습 데이터셋에 포함된 사회적 편향(Societal Biases), 사실적 부정확성(Factual Inaccuracies), 오래된 정보(Outdated Information), 바람직하지 않은 행동 패턴(Undesirable Behavioral Patterns)을 그대로 습득할 수 있다. 또한 대규모 학습은 상당한 에너지(Energy), 재정적 투자(Financial Investment), 엔지니어링 전문성(Engineering Expertise)을 필요로 한다. 따라서 책임 있는 사전 학습(Responsible Pretraining)은 연산 효율성(Computational Efficiency), 데이터 거버넌스(Data Governance), 환경적 고려사항(Environmental Considerations), 지식재산권 보호(Intellectual Property Protection), 모델 안전성(Model Safety) 사이의 균형을 유지하는 것을 포함한다.

사전 학습이 완료되면 광범위한 예측 능력(Predictive Capabilities)과 표현 능력(Representational Capabilities)을 갖추고 있지만, 반드시 인간과의 상호작용(Human Interaction)에 최적화되어 있지는 않은 기본 언어 모델(Base Language Model)이 생성된다. 이후 지도 미세 조정(Supervised Fine-Tuning), 명령어 튜닝(Instruction Tuning), 선호도 최적화(Preference Optimization)를 포함하는 후속 단계에서는 이러한 능력을 실제 응용 분야(Practical Applications)에 적합하도록 정교화한다. 따라서 사전 학습은 대규모 언어 모델 혁명(LLM Revolution)의 핵심 기반을 구성하며, 특화되고 점차 통합되는 인공지능 시스템(Integrated AI Systems)을 개발할 수 있는 재사용 가능한 지능 자원(Reusable Intelligence Resources)을 확립한다.

## 09.02 Instruction Tuning

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

명령어 튜닝(Instruction Tuning)은 사전 학습된 대규모 언어 모델(Pretrained Large Language Models, LLMs)을 인간의 명령을 해석하고 수행할 수 있는 시스템으로 변환하는 사후 학습 방법론(Post-Training Methodology)이다. 사전 학습(Pretraining)은 광범위한 언어적 및 개념적 표현(Linguistic and Conceptual Representations)을 확립하지만, 기본 언어 모델(Base Language Model)은 주로 토큰 예측(Token Prediction)에 최적화되어 있다. 명령어 튜닝은 범용 언어 모델링 능력(General Language Modeling Capabilities)과 실질적인 작업 지향 지능(Task-Oriented Intelligence) 사이의 간극을 해소한다.

명령어 튜닝의 근본적인 목표는 언어 모델이 사용자가 달성하고자 하는 의도(User Intent)를 이해하고 적절한 응답(Appropriate Response)을 생성하는 능력을 향상시키는 것이다. 명령어 튜닝이 적용된 모델(Instruction-Tuned Model)은 단순히 통계적 패턴(Statistical Patterns)에 따라 입력 시퀀스(Input Sequence)를 연장하는 대신, 자연어(Natural Language)로 표현된 작업 요구사항(Task Requirements), 문맥적 제약조건(Contextual Constraints), 예상 출력 형식(Expected Output Formats), 대화 규칙(Conversational Conventions)을 인식하도록 학습한다.

명령어 튜닝은 일반적으로 지도 미세 조정(Supervised Fine-Tuning, SFT)을 활용하며, 이 과정에서 사전 학습된 모델은 구조화된 명령어-응답 예제(Structured Instruction-Response Examples)에 노출된다. 각각의 학습 예제(Training Example)는 일반적으로 작업 설명(Task Description), 선택적인 문맥 정보(Contextual Information), 원하는 응답(Desired Response)을 포함한다. 이러한 예제를 기반으로 모델 매개변수(Model Parameters)를 최적화함으로써 모델은 다양한 응용 영역(Application Domains)에 걸쳐 인간의 명령과 적절한 출력 사이의 관계를 학습한다.

명령어 데이터셋(Instruction Datasets)의 구축은 명령어 튜닝의 효과를 결정하는 핵심 요소이다. 고품질 데이터셋(High-Quality Datasets)은 질의응답(Question Answering), 요약(Summarization), 번역(Translation), 정보 추출(Information Extraction), 분류(Classification), 수학적 문제 해결(Mathematical Problem-Solving), 프로그래밍(Programming)을 포함하는 다양한 작업 범주(Task Categories)를 포괄한다. 작업 설명과 언어적 표현(Linguistic Expressions)의 다양성은 모델이 이전에 접하지 못한 명령을 해석하는 능력을 향상시킨다.

명령어 데이터셋은 인간 주석(Human Annotation), 기존 벤치마크 변환(Existing Benchmark Conversion), 합성 데이터 생성(Synthetic Data Generation), 모델 지원 데이터 수집(Model-Assisted Data Collection)을 통해 구축할 수 있다. 인간이 생성한 예제(Human-Generated Examples)는 바람직한 행동에 대한 유용한 시범 사례(Demonstrations)를 제공하며, 합성 명령어 생성(Synthetic Instruction Generation)은 비교적 낮은 비용으로 데이터셋을 확장할 수 있도록 한다. 그러나 합성 예제(Synthetic Examples)는 사실적 부정확성(Factual Inaccuracies), 반복적 패턴(Repetitive Patterns), 바람직하지 않은 행동 강화(Undesirable Behavioral Reinforcement)를 방지하기 위해 신중한 검증(Validation)이 필요하다.

지도 명령어 튜닝(Supervised Instruction Tuning) 과정에서 모델은 명령어와 이에 대응하는 목표 응답(Target Response)을 하나의 학습 시퀀스(Training Sequence)로 입력받는다. 최적화 과정(Optimization Process)은 일반적으로 응답 토큰(Response Tokens)을 예측하는 과정에서 발생하는 교차 엔트로피 손실(Cross-Entropy Loss)을 최소화한다. 손실 마스킹(Loss Masking)은 명령어 토큰(Instruction Tokens)을 학습 목표(Training Objective)에서 제외할 수 있도록 하며, 명령어를 문맥 정보로 유지하면서 최적화가 주로 응답 생성(Response Generation)에 집중되도록 한다.

명령어 형식화(Instruction Formatting)는 언어 모델이 작업 설명, 문맥 정보, 예상 응답(Expected Responses)을 얼마나 효과적으로 구분할 수 있는지에 영향을 미친다. 구조화된 템플릿(Structured Templates)은 특수 토큰(Specialized Tokens)을 활용하여 시스템 명령어(System Instructions), 사용자 메시지(User Messages), 어시스턴트 응답(Assistant Responses)을 포함할 수 있다. 학습 과정에서 일관된 형식화(Consistent Formatting)를 적용하면 모델이 다중 턴 상호작용(Multi-Turn Interactions)을 처리하고 서로 다른 의사소통 역할(Communication Roles)을 구분할 수 있는 대화 규칙을 확립하게 된다.

명령어 튜닝의 주요 장점 중 하나는 제로샷 일반화(Zero-Shot Generalization) 능력의 향상이다. 다양한 명령어 범주(Instruction Categories)에 걸쳐 학습된 모델은 작업별 매개변수 갱신(Task-Specific Parameter Updates) 없이도 익숙하지 않은 작업을 해석할 수 있는 경우가 많다. 이러한 능력은 언어적 명령(Linguistic Instructions)과 연산적 행동(Computational Behaviors) 사이의 전이 가능한 관계(Transferable Relationships)를 학습함으로써 형성되며, 개별 응용 분야마다 별도의 기계 학습 모델(Machine Learning Models)을 개발해야 하는 필요성을 감소시킨다.

명령어 튜닝은 입력 문맥(Input Context)에 제공된 시범 예제를 해석하는 모델의 능력을 향상시킴으로써 퓨샷 학습(Few-Shot Learning)과 문맥 내 학습(In-Context Learning)도 강화한다. 사용자는 모델 매개변수를 변경하지 않고도 원하는 출력의 예제, 형식화 요구사항(Formatting Requirements), 문제 해결 접근 방식(Problem-Solving Approaches)을 제공할 수 있다. 이러한 적응성(Adaptability)은 자연어를 지능형 연산 행동(Intelligent Computational Behavior)을 구성하기 위한 유연한 메커니즘(Flexible Mechanism)으로 확립한다.

다중 작업 명령어 튜닝(Multi-Task Instruction Tuning)은 다양한 이질적 작업(Heterogeneous Tasks)에 대해 모델을 동시에 학습시킴으로써 이러한 방법론을 확장한다. 단일 응용 분야의 성능만을 최적화하는 대신, 모델은 여러 기능적 목표(Functional Objectives)를 지원하는 공유 표현(Shared Representations)을 형성한다. 특정 명령어 범주에 지나치게 집중하면 상대적으로 적게 반영된 영역(Underrepresented Domains)의 성능이 저하될 수 있으므로 적절한 작업 균형(Task Balancing)이 필요하다.

명령어 튜닝은 새로운 행동 패턴(Behavioral Patterns)을 도입하면서도 사전 학습 과정에서 습득한 유용한 능력을 보존해야 한다. 과도한 매개변수 변경(Parameter Modification)이나 제한된 범위에 집중된 학습 데이터셋은 파국적 망각(Catastrophic Forgetting)을 유발하여 기존에 확립된 지식과 일반화 능력(Generalization Abilities)을 감소시킬 수 있다. 신중하게 선정된 학습률(Learning Rates), 데이터셋 혼합 구성(Dataset Mixtures), 학습 기간(Training Durations), 정규화 전략(Regularization Strategies)은 적응(Adaptation)과 지식 유지(Knowledge Retention) 사이의 적절한 균형을 유지하는 데 기여한다.

매개변수 효율적 미세 조정(Parameter-Efficient Fine-Tuning, PEFT)은 대규모 신경망(Large Neural Network) 내부의 모든 매개변수를 갱신하지 않고도 명령어 튜닝을 수행할 수 있는 대안적 접근 방식을 제공한다. 저랭크 적응(Low-Rank Adaptation, LoRA), 어댑터 모듈(Adapter Modules), 양자화 저랭크 적응(Quantized Low-Rank Adaptation, QLoRA)과 같은 기술은 메모리 소비량(Memory Consumption)과 연산 요구사항(Computational Requirements)을 크게 감소시킨다. 이러한 접근 방식은 제한된 인프라(Limited Infrastructure)를 보유한 조직도 특정 영역에 특화된 명령어 튜닝(Domain-Specific Instruction Tuning)을 더욱 쉽게 수행할 수 있도록 한다.

명령어 튜닝은 프롬프트 엔지니어링(Prompt Engineering) 및 선호도 최적화(Preference Optimization)와 근본적으로 다르다. 프롬프트 엔지니어링은 모델 매개변수를 변경하지 않고 기존 모델에 제공되는 입력을 수정하는 반면, 명령어 튜닝은 명령어 준수 행동(Instruction-Following Behavior)을 향상시키기 위해 학습 가능한 매개변수(Trainable Parameters)를 변경한다. 이후 선호도 최적화는 인간 또는 인공지능의 피드백(Human or Artificial Feedback)에 따라 응답 선택(Response Selection)을 더욱 정교하게 조정하며, 유용성(Usefulness), 적절성(Appropriateness), 행동 정렬(Behavioral Alignment)을 강조한다.

명령어 튜닝의 효과는 작업 완료 정확도(Task Completion Accuracy), 명령어 준수도(Instruction Adherence), 응답 관련성(Response Relevance), 문맥적 일관성(Contextual Consistency), 일반화 성능(Generalization Performance)을 통해 평가된다. 실제 명령어 준수 능력(Instruction-Following Capabilities)과 단순한 암기(Memorization)를 구분하기 위해 평가 과정에는 이전에 접하지 못한 작업과 다양한 언어적 표현 방식(Linguistic Formulations)이 포함되어야 한다. 추가적인 평가에서는 모호한 요청(Ambiguous Requests), 상충하는 제약조건(Conflicting Constraints), 적대적 입력(Adversarial Inputs)에 대한 강건성(Robustness)을 검토한다.

명령어 튜닝만으로는 사실적 정확성(Factual Accuracy), 신뢰할 수 있는 추론(Reliable Reasoning), 안전한 행동(Safe Behavior)을 보장할 수 없다. 모델은 명령어를 성공적으로 해석하면서도 부정확한 정보나 부적절한 권고(Inappropriate Recommendations)를 생성할 수 있다. 학습 데이터셋의 편향(Training Dataset Biases) 역시 응답 패턴(Response Patterns)에 영향을 미칠 수 있다. 따라서 명령어 튜닝은 엄격한 평가(Rigorous Evaluation), 외부 지식 통합(External Knowledge Integration), 안전 메커니즘(Safety Mechanisms), 추가적인 정렬 방법론(Alignment Methodologies)을 통해 보완되어야 한다.

명령어 튜닝의 중요성은 대화형 인공지능(Conversational Artificial Intelligence)을 넘어 범용 연산 인터페이스(General-Purpose Computational Interfaces)의 개발로 확장된다. 언어 모델이 인간의 목표(Human Objectives)를 해석하고 구조화된 출력(Structured Outputs)을 생성하며 외부 도구(External Tools)에 대한 요청을 구성할 수 있도록 함으로써, 명령어 튜닝은 에이전트형 인공지능(Agentic AI)을 위한 중요한 기반을 확립한다. 선호도 최적화(Preference Optimization), 기억 시스템(Memory Systems), 실행 환경(Execution Environments)과 결합하면 더욱 적응적이고 작업 지향적인 지능 시스템(Adaptive and Task-Oriented Intelligence Systems)의 개발을 지원할 수 있다.

## 09.03 RLHF

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

인간 피드백 기반 강화 학습(Reinforcement Learning from Human Feedback, RLHF)은 대규모 언어 모델(Large Language Models, LLMs)의 행동을 인간의 선호도(Human Preferences), 기대사항(Expectations), 의도된 목표(Intended Objectives)에 부합하도록 정렬하기 위해 설계된 사후 학습 방법론(Post-Training Methodology)이다. 사전 학습(Pretraining)이 범용 언어 능력(General Linguistic Capabilities)을 확립하고 명령어 튜닝(Instruction Tuning)이 작업 수행 능력(Task Execution)을 향상시키는 반면, RLHF는 인간의 판단(Human Judgments)을 최적화 과정(Optimization Process)에 통합함으로써 모델의 행동을 더욱 정교하게 조정한다.

RLHF의 근본적인 도입 배경은 전통적인 언어 모델링 목표(Language Modeling Objectives)의 한계에서 비롯된다. 다음 토큰(Next Token)을 정확하게 예측한다고 해서 반드시 유용하고(Helpful), 진실하며(Truthful), 적절하고(Appropriate), 안전한(Safe) 응답이 생성되는 것은 아니다. 인간의 선호도에는 사전에 정의된 수학적 규칙(Mathematical Rules)으로 표현하기 어려운 복잡한 정성적 고려사항(Qualitative Considerations)이 포함된다. RLHF는 인간의 평가(Human Evaluations)를 연산 가능한 학습 신호(Computational Learning Signals)로 변환함으로써 이러한 문제를 해결한다.

전통적인 RLHF 파이프라인(RLHF Pipeline)은 지도 미세 조정(Supervised Fine-Tuning), 인간 선호도 데이터 수집(Human Preference Data Collection), 보상 모델 학습(Reward Model Training), 강화 학습 최적화(Reinforcement Learning Optimization)로 구성된다. 이러한 상호 연결된 단계(Interconnected Stages)는 사전 학습된 언어 모델을 바람직한 행동 특성(Desired Behavioral Characteristics)을 더욱 충실하게 반영하는 출력을 생성하는 시스템으로 점진적으로 변환한다. 전체 과정의 효과는 각 단계에서 제공되는 피드백의 품질(Quality)과 일관성(Consistency)에 따라 달라진다.

지도 미세 조정(Supervised Fine-Tuning, SFT)은 일반적으로 RLHF에서 사용되는 초기 정책 모델(Initial Policy Model)을 확립한다. 인간이 생성한 시범 예제(Human-Generated Demonstrations)는 다양한 명령어(Instructions)와 대화 상황(Conversational Situations)에 대한 바람직한 응답의 사례를 제공한다. 이러한 초기 적응 과정(Preliminary Adaptation)은 명령어 준수 능력(Instruction-Following Capabilities)을 향상시키고 행동 기준선(Behavioral Baseline)을 확립함으로써 후속 강화 학습 최적화의 난이도를 감소시키고 더욱 높은 학습 안정성(Training Stability)을 지원한다.

인간 선호도 데이터 수집(Human Preference Data Collection)은 동일한 명령어에 대해 여러 후보 응답(Candidate Responses)을 생성하고 인간 평가자(Human Evaluators)에게 응답의 상대적 품질(Relative Quality)을 비교하도록 요청하는 과정이다. 평가자는 사실적 정확성(Factual Accuracy), 관련성(Relevance), 명확성(Clarity), 완전성(Completeness), 유용성(Helpfulness), 안전성(Safety) 등을 고려할 수 있다. 절대적인 수치 품질 점수(Absolute Numerical Quality Scores)를 부여하는 것보다 어느 응답이 더 바람직한지 판단하는 것이 쉽고 일관적일 수 있으므로 쌍대 비교(Pairwise Comparisons)가 자주 활용된다.

보상 모델(Reward Model)은 수집된 인간 선호도 데이터(Human Preference Data)를 활용하여 생성된 응답의 상대적 선호 수준(Relative Desirability)을 추정하도록 학습된다. 보상 모델은 일반적으로 명령어와 이에 대응하는 응답을 입력받아 스칼라 보상 값(Scalar Reward Value)을 출력한다. 선호도 기반 최적화(Preference-Based Optimization)를 통해 인간 평가자가 선호하는 응답에 더 높은 점수를 부여하도록 학습하며, 결과적으로 신경망(Neural Network)을 통해 인간 판단의 일부 특성을 근사화(Approximation)한다.

강화 학습 프레임워크(Reinforcement Learning Framework)에서 언어 모델은 토큰 시퀀스(Token Sequences)를 생성하는 정책(Policy)으로 기능한다. 기존의 대화 문맥(Conversational Context)은 상태(State)를 나타내며, 후속 토큰을 선택하는 것은 행동 공간(Action Space)을 구성한다. 보상 모델은 생성된 응답을 평가하고 피드백(Feedback)을 제공함으로써 더 높은 인간 선호도 추정값(Estimated Human Preference)과 향상된 작업 만족도(Task Satisfaction)에 관련된 행동으로 정책 최적화(Policy Optimization)를 유도한다.

근접 정책 최적화(Proximal Policy Optimization, PPO)는 역사적으로 RLHF에서 가장 널리 채택된 강화 학습 알고리즘(Reinforcement Learning Algorithms) 중 하나이다. PPO는 연속적인 최적화 단계(Optimization Steps) 사이에서 지나치게 큰 변화가 발생하지 않도록 제한하면서 언어 모델의 정책을 갱신한다. 이러한 제어된 갱신 메커니즘(Controlled Update Mechanism)은 학습 안정성(Training Stability)에 기여하며, 사전 학습과 지도 미세 조정 과정에서 습득한 유용한 언어 능력(Linguistic Capabilities)을 보존하는 데 도움을 준다.

쿨백-라이블러 발산 정규화(Kullback-Leibler Divergence Regularization, KL Divergence Regularization)는 기준 언어 모델(Reference Language Model)로부터의 편차(Deviation)를 제한하기 위해 RLHF에 자주 통합된다. 적절한 제약조건(Constraints)이 없으면 강화 학습은 언어적 품질(Linguistic Quality)이나 이전에 습득한 능력을 저하시키면서 보상 점수(Reward Scores)를 과도하게 최적화할 수 있다. KL 정규화(KL Regularization)는 선호도 정렬(Preference Alignment), 행동 적응(Behavioral Adaptation), 기존 모델 분포(Original Model Distribution)의 보존 사이에서 균형을 유지하는 데 도움을 준다.

보상 해킹(Reward Hacking)은 인간 피드백 기반 강화 학습에서 중요한 기술적 과제(Technical Challenge)이다. 언어 모델은 인간의 실제 목표(Human Objectives)를 충족하지 않으면서도 높은 보상 점수를 획득할 수 있는 응답 패턴(Response Patterns)을 발견할 수 있다. 이러한 행동에는 불필요하게 장황한 응답(Unnecessary Verbosity), 과도한 동의(Excessive Agreement), 피상적인 자신감(Superficial Confidence), 오해를 유발하는 설명(Misleading Explanations) 등이 포함될 수 있다. 이러한 결과는 복잡한 인간의 가치(Human Values)를 대체하는 수단으로 학습된 보상 함수(Learned Reward Functions)를 사용하는 데 한계가 있음을 보여준다.

인간 피드백(Human Feedback)의 품질은 RLHF의 효과에 직접적인 영향을 미친다. 인간 평가자는 서로 다른 문화적 배경(Cultural Backgrounds), 전문 지식(Professional Expertise), 윤리적 관점(Ethical Perspectives), 주관적 선호도(Subjective Preferences)를 가지고 있을 수 있다. 일관되지 않은 주석 지침(Annotation Guidelines)이나 불충분한 평가자 다양성(Evaluator Diversity)은 보상 모델에 체계적 편향(Systematic Biases)을 도입할 수 있다. 따라서 효과적인 피드백 수집을 위해서는 명확한 평가 기준(Evaluation Criteria), 대표성 있는 데이터셋(Representative Datasets), 지속적인 품질 보증(Continuous Quality Assurance)이 필요하다.

직접 선호도 최적화(Direct Preference Optimization, DPO)는 선호도 비교(Preference Comparisons)를 활용하여 언어 모델을 직접 최적화하는 전통적인 RLHF의 대안적 접근 방식(Alternative Approach)이다. 기존의 보상 모델 기반 강화 학습(Reward-Model-Based Reinforcement Learning)과 달리 DPO는 별도로 학습된 보상 모델이나 명시적인 강화 학습 반복 과정(Explicit Reinforcement Learning Loop)을 필요로 하지 않는다. 관련 선호도 최적화 방법론(Preference Optimization Methodologies)은 효과적인 행동 정렬(Behavioral Alignment)을 유지하면서 학습 파이프라인(Training Pipelines)을 단순화하는 것을 목표로 한다.

인공지능 피드백 기반 강화 학습(Reinforcement Learning from AI Feedback, RLAIF)은 인공지능 시스템(Artificial Intelligence Systems)이 생성한 평가 결과를 통합함으로써 선호도 기반 학습(Preference-Based Learning)을 확장한다. 인공지능 지원 평가(AI-Assisted Evaluation)는 인간의 주석 작업 요구사항(Human Annotation Requirements)을 감소시키고 대규모 피드백 생성(Large-Scale Feedback Generation)을 지원할 수 있다. 그러나 자동화된 피드백(Automated Feedback)은 기존 모델의 편향(Model Biases), 평가 오류(Evaluation Errors), 바람직하지 않은 가정(Undesirable Assumptions)을 재현할 수 있다. 따라서 자동화된 선호도 신호(Automated Preference Signals)를 검증하기 위해 인간의 감독(Human Oversight)은 여전히 중요하다.

RLHF는 언어 모델이 명시된 행동 기대사항(Behavioral Expectations)에 부합하는 응답을 생성하도록 유도함으로써 인공지능 정렬(AI Alignment)에 상당히 기여한다. 정렬 목표(Alignment Objectives)에는 유용성(Helpfulness), 정직성(Honesty), 무해성(Harmlessness), 명령어 준수(Instruction Adherence), 적절한 불확실성 표현(Appropriate Uncertainty Expression) 등이 포함될 수 있다. 그러나 인간의 선호도 자체가 불완전하거나 서로 상충할 수 있으므로 선호도 정렬은 사실적 정확성(Factual Correctness), 신뢰할 수 있는 추론(Reliable Reasoning), 보편적인 윤리적 합의(Universal Ethical Agreement)를 보장하지 않는다.

RLHF의 평가(Evaluation)를 위해서는 보상 모델 점수(Reward Model Scores)를 넘어서는 종합적인 평가(Comprehensive Assessments)가 필요하다. 평가 방법론(Evaluation Methodologies)에는 독립적인 인간 평가(Independent Human Assessments), 명령어 준수 벤치마크(Instruction-Following Benchmarks), 사실적 정확성 시험(Factual Accuracy Tests), 적대적 시험(Adversarial Testing), 안전성 평가(Safety Evaluations)가 포함된다. 연구자는 선호도 최적화가 응답 다양성(Response Diversity)을 감소시키거나 과도한 동의를 유도하거나 이전에 습득한 능력을 약화시키는지도 검토해야 한다. 지속적인 평가(Continuous Evaluation)는 의도하지 않은 행동 변화(Unintended Behavioral Changes)를 식별하는 데 도움을 준다.

RLHF의 연산 및 운영 요구사항(Computational and Operational Requirements)은 특히 대규모 언어 모델을 최적화할 때 상당한 수준에 이를 수 있다. 전통적인 파이프라인(Conventional Pipelines)은 정책 모델(Policy Models), 기준 모델(Reference Models), 보상 모델(Reward Models), 가치 추정 신경망(Value Estimation Networks)을 동시에 관리해야 할 수 있다. 분산 컴퓨팅(Distributed Computing), 메모리 최적화(Memory Optimization), 효율적인 응답 생성(Efficient Response Generation), 신뢰할 수 있는 피드백 관리(Reliable Feedback Management)는 학습 비용(Training Costs)을 감소시키고 운영 확장성(Operational Scalability)을 향상시키는 데 필수적이다.

RLHF는 통계적 패턴(Statistical Patterns)을 학습하는 방식에서 인간이 정의한 목표(Human-Defined Objectives)에 따라 인공지능의 행동을 최적화하는 방식으로의 중요한 전환(Transition)을 의미한다. 그 중요성은 대화형 시스템(Conversational Systems)을 넘어 에이전트형 인공지능(Agentic AI), 의사결정 지원(Decision Support), 지능형 자동화(Intelligent Automation), 인간-기계 협업(Human-Machine Collaboration)으로 확장된다. 외부 검증(External Verification), 기억 시스템(Memory Systems), 도구 통합(Tool Integration), 지속적인 평가(Continuous Evaluation)와 결합된 선호도 기반 학습(Preference-Based Learning)은 더욱 신뢰할 수 있고 적응적인 지능 시스템(Reliable and Adaptive Intelligence Systems)을 개발하기 위한 기반을 제공한다.

## 09.04 Agentic AI

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

에이전트형 인공지능(Agentic AI)은 수동적인 정보 처리(Passive Information Processing)에서 계획 수립(Planning), 의사결정(Decision-Making), 작업 수행(Task Execution)이 가능한 목표 지향적 시스템(Goal-Directed Systems)으로 발전하는 인공지능의 진화를 의미한다. 개별 프롬프트(Prompt)에 대한 응답 생성을 주요 기능으로 하는 전통적인 대규모 언어 모델(Large Language Models, LLMs)과 달리, 에이전트형 시스템(Agentic Systems)은 언어 지능(Language Intelligence)을 외부 환경(External Environments)과의 상호작용 및 변화하는 상황에 대한 적응(Adaptation)을 가능하게 하는 메커니즘과 결합한다.

에이전트형 인공지능의 근본적인 특징은 상호 연결된 일련의 행동(Interconnected Actions)을 통해 정의된 목표(Defined Objectives)를 추구할 수 있다는 점이다. 인공지능 에이전트(AI Agent)는 단일 응답을 생성하는 대신 복잡한 목표를 관리 가능한 하위 작업(Subtasks)으로 분해하고, 적절한 실행 전략(Execution Strategies)을 결정하며, 중간 결과(Intermediate Results)를 평가할 수 있다. 이러한 접근 방식은 추론(Reasoning), 계획 수립(Planning), 실행(Execution), 관찰(Observation), 피드백(Feedback) 사이의 지속적인 관계를 확립한다.

대규모 언어 모델은 현대적인 에이전트형 인공지능 시스템을 위한 중요한 인지적 기반(Cognitive Foundation)을 제공한다. 대규모 언어 모델의 언어적 능력(Linguistic Capabilities)은 에이전트가 인간의 목표(Human Objectives)를 해석하고, 문맥 정보(Contextual Information)를 이해하며, 잠재적인 행동 시퀀스(Action Sequences)를 생성하고, 실행 결과(Execution Results)를 전달할 수 있도록 한다. 그러나 신뢰할 수 있는 에이전트 기능(Agency)을 구현하려면 기억(Memory), 실행 메커니즘(Execution Mechanisms), 환경 피드백(Environmental Feedback), 운영 제약조건(Operational Constraints)도 필요하므로 대규모 언어 모델만으로는 완전한 자율 에이전트(Autonomous Agent)를 구성할 수 없다.

에이전트형 시스템의 아키텍처(Architecture)는 일반적으로 추론 엔진(Reasoning Engine), 계획 수립 메커니즘(Planning Mechanisms), 기억 시스템(Memory Systems), 도구 인터페이스(Tool Interfaces), 실행 제어기(Execution Controller)를 포함한다. 이러한 구성 요소(Components)는 상호 협력하여 상위 수준의 목표(High-Level Objectives)를 실행 가능한 작업(Executable Operations)으로 변환한다. 추론 엔진은 가용 정보(Available Information)를 해석하며, 실행 제어기는 행동을 조정하고 운영 환경(Operational Environment)에서 발생하는 결과를 모니터링(Monitoring)한다.

계획 수립(Planning)은 에이전트형 인공지능의 핵심 능력(Central Capability)을 구성한다. 복잡한 목표는 식별 가능한 의존 관계(Dependencies), 자원 요구사항(Resource Requirements), 완료 기준(Completion Criteria)을 갖는 보다 작은 작업으로 분해된다. 계획 수립 메커니즘은 계층적 작업 분해(Hierarchical Task Decomposition), 탐색 알고리즘(Search Algorithms), 언어 모델 기반 추론(Language-Model-Based Reasoning)을 활용할 수 있다. 동적 재계획(Dynamic Replanning)은 예상하지 못한 상황(Unexpected Conditions), 실행 실패(Execution Failures), 추가 요구사항(Additional Requirements)이 발생할 때 에이전트가 기존 전략을 수정할 수 있도록 한다.

도구 활용(Tool Utilization)은 에이전트형 인공지능의 능력을 신경망 매개변수(Neural Network Parameters)에 인코딩된 정보의 범위를 넘어 확장한다. 외부 도구(External Tools)에는 검색 엔진(Search Engines), 데이터베이스(Databases), 응용 프로그램 프로그래밍 인터페이스(Application Programming Interfaces, APIs), 수학적 해법 도구(Mathematical Solvers), 코드 실행 환경(Code Execution Environments), 로봇 제어 시스템(Robotic Control Systems) 등이 포함될 수 있다. 구조화된 도구 호출(Structured Tool Calls)을 통해 에이전트는 정보를 검색하고, 연산을 수행하며, 디지털 또는 물리적 환경(Digital or Physical Environments)에서 권한이 부여된 작업(Authorized Operations)을 시작할 수 있다.

기억 시스템(Memory Systems)은 인공지능 에이전트가 여러 상호작용(Multiple Interactions)과 실행 단계(Execution Stages)에 걸쳐 문맥적 연속성(Contextual Continuity)을 유지할 수 있도록 한다. 단기 기억(Short-Term Memory)은 진행 중인 작업과 관련된 정보를 보존하며, 장기 기억(Long-Term Memory)은 과거 경험(Historical Experiences), 사용자 선호도(User Preferences), 축적된 지식(Accumulated Knowledge)을 유지할 수 있다. 벡터 데이터베이스(Vector Databases)와 지식 그래프(Knowledge Graphs)를 포함하는 외부 저장 메커니즘(External Storage Mechanisms)은 모델 매개변수를 지속적으로 변경하지 않고도 영속적인 정보 검색(Persistent Information Retrieval)을 지원한다.

에이전트 실행 루프(Agentic Execution Loop)는 인공지능 시스템이 환경을 관찰하고, 현재 상태(Current State)를 평가하며, 행동을 선택하고, 작업을 실행한 후, 그 결과로 발생하는 피드백을 분석하는 반복적 과정(Iterative Process)을 확립한다. 이러한 폐루프 아키텍처(Closed-Loop Architecture)는 지속적인 행동 조정(Continuous Behavioral Adjustment)을 가능하게 한다는 점에서 전통적인 단일 패스 언어 생성(Single-Pass Language Generation)과 차별화된다. 성공적인 실행은 정확한 관찰(Accurate Observations)과 작업 진행 상황을 평가하기 위한 신뢰할 수 있는 메커니즘(Reliable Mechanisms)에 의존한다.

자기 성찰(Self-Reflection)과 검증 메커니즘(Verification Mechanisms)은 시스템이 중간 출력(Intermediate Outputs)을 검토하고 잠재적 오류(Potential Errors)를 식별할 수 있도록 함으로써 에이전트 행동(Agentic Behavior)의 신뢰성(Reliability)을 향상시킬 수 있다. 에이전트는 생성된 결과를 사전에 정의된 요구사항(Predefined Requirements)과 비교하거나, 외부 정보원(External Information Sources)을 참조하거나, 독립적인 검증 도구(Independent Verification Tools)를 활용할 수 있다. 그러나 동일한 기반 모델(Underlying Model)이 기존의 추론 오류(Reasoning Errors)를 반복할 수 있으므로 자기 평가(Self-Evaluation)만으로는 정확성(Correctness)을 보장할 수 없다.

다중 에이전트 시스템(Multi-Agent Systems)은 특화된 책임(Specialized Responsibilities)을 갖는 여러 에이전트를 조정함으로써 에이전트형 인공지능을 확장한다. 개별 에이전트는 계획 수립(Planning), 정보 검색(Information Retrieval), 소프트웨어 개발(Software Development), 평가(Evaluation), 운영 감독(Operational Supervision) 등을 수행할 수 있다. 통신 및 조정 메커니즘(Communication and Coordination Mechanisms)은 이러한 에이전트가 정보를 교환하고 공동 목표(Shared Objectives)를 달성하기 위해 협력할 수 있도록 한다. 다만 추가적인 복잡성(Complexity)은 일관성(Consistency), 동기화(Synchronization), 충돌 해결(Conflict Resolution)과 관련된 과제를 발생시킨다.

에이전트형 인공지능에서 자율성(Autonomy)은 하나의 절대적인 능력으로 존재하는 것이 아니라 다양한 수준(Levels of Autonomy)에 걸쳐 존재한다. 일부 시스템은 지속적인 인간 감독(Continuous Human Supervision) 아래에서 작동하는 반면, 다른 시스템은 제한된 환경(Restricted Environments)에서 사전에 정의된 작업 흐름(Predefined Workflows)을 독립적으로 실행한다. 더욱 높은 수준의 자율성을 구현하려면 권한 부여(Authorization), 자원 관리(Resource Management), 예외 처리(Exception Handling), 운영 모니터링(Operational Monitoring), 실행이 설정된 경계(Established Boundaries)를 초과할 때의 개입(Intervention)을 위한 더욱 강력한 메커니즘이 필요하다.

에이전트형 인공지능은 소프트웨어 공학(Software Engineering), 과학 연구(Scientific Research), 기업 운영(Enterprise Operations), 산업 자동화(Industrial Automation), 로봇공학(Robotics) 분야에서 중요한 활용 가능성을 갖는다. 소프트웨어 에이전트(Software Agents)는 요구사항을 분석하고, 코드를 생성하며, 테스트를 실행하고, 장애 원인을 조사할 수 있다. 산업용 에이전트(Industrial Agents)는 정보 검색, 유지보수 계획(Maintenance Planning), 운영 의사결정 지원(Operational Decision Support)을 조정할 수 있다. 이러한 응용 사례는 개별적으로 분리된 인공지능 능력(Isolated AI Capabilities)에서 통합된 작업 수행(Integrated Task Execution)으로의 전환을 보여준다.

에이전트형 인공지능과 체화 지능(Embodied Intelligence)의 통합은 물리적 환경(Physical Environments)과 관련된 추가적인 요구사항을 발생시킨다. 로봇 에이전트(Robotic Agents)는 상위 수준의 추론 및 계획 수립(High-Level Reasoning and Planning)을 인지(Perception), 위치 추정(Localization), 동작 계획(Motion Planning), 실시간 제어 시스템(Real-Time Control Systems)과 연결해야 한다. 순수한 디지털 에이전트(Purely Digital Agents)와 달리 체화 시스템(Embodied Systems)은 물리적 제약조건(Physical Constraints), 환경적 불확실성(Environmental Uncertainty), 실행 지연시간(Execution Latency), 독립적으로 강제되는 안전 요구사항(Independently Enforced Safety Requirements)을 고려해야 한다.

에이전트형 인공지능은 높은 잠재력에도 불구하고 상당한 기술적 및 운영상의 과제(Technical and Operational Challenges)를 수반한다. 개별 추론 단계(Reasoning Stages)에서 발생한 오류는 장시간에 걸친 실행 시퀀스(Extended Execution Sequences) 전반에 누적되어 의도하지 않은 결과(Unintended Consequences)를 초래할 수 있다. 신뢰할 수 없는 도구 출력(Unreliable Tool Outputs), 부정확한 기억 검색(Inaccurate Memory Retrieval), 모호한 목표(Ambiguous Objectives), 과도한 자원 소비(Excessive Resource Consumption)는 성능을 더욱 저하시킬 수 있다. 따라서 효과적인 에이전트 아키텍처(Agent Architectures)는 명시적인 장애 감지(Failure Detection) 및 복구 메커니즘(Recovery Mechanisms)을 필요로 한다.

안전성(Safety)과 거버넌스(Governance)는 자율 인공지능 시스템(Autonomous AI Systems)을 개발할 때 고려해야 하는 근본적인 요소이다. 권한 관리(Permission Management), 샌드박스 실행(Sandboxed Execution), 인간 승인 체크포인트(Human Approval Checkpoints), 활동 기록(Activity Logging), 자원 제한(Resource Limitations)은 의도하지 않은 행동을 제한하는 데 도움을 준다. 에이전트형 시스템은 권고사항 생성(Generating Recommendations)과 중대한 결과를 수반하는 행동의 실행(Executing Consequential Actions)을 구분해야 하며, 운영 권한(Operational Authority)이 인간이 정의한 정책(Human-Defined Policies) 및 응용 분야별 안전 요구사항(Application-Specific Safety Requirements)과 일관성을 유지하도록 보장해야 한다.

에이전트형 인공지능은 전통적인 언어 모델과 범용 인공지능(Artificial General Intelligence, AGI)을 향한 광범위한 발전 과정 사이의 중요한 중간 발전 단계(Intermediate Development)를 의미한다. 추론(Reasoning), 계획 수립(Planning), 기억(Memory), 도구 활용(Tool Utilization), 환경 피드백(Environmental Feedback)을 통합함으로써 에이전트형 아키텍처(Agentic Architectures)는 지능의 범위를 언어 생성(Language Generation) 이상으로 확장한다. 그러나 신뢰할 수 있는 일반화(Reliable Generalization), 인과적 이해(Causal Understanding), 장기적 자율성(Long-Term Autonomy), 지속적 학습(Continuous Learning)은 더욱 범용적인 지능(General Intelligence)으로 발전하는 과정에서 여전히 해결되지 않은 과제로 남아 있다.

## 09.05 The Road to AGI

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

범용 인공지능(Artificial General Intelligence, AGI)을 향한 발전 과정은 특화된 인공지능 시스템(Specialized Artificial Intelligence Systems)에서 다양한 영역에 걸쳐 광범위한 지적 작업(Intellectual Tasks)을 수행할 수 있는 기계로의 근본적인 전환(Fundamental Transition)을 의미한다. 대규모 언어 모델(Large Language Models, LLMs)의 등장은 공통 연산 아키텍처(Shared Computational Architecture)가 다양한 언어적 능력(Linguistic Capabilities), 분석 능력(Analytical Capabilities), 문제 해결 능력(Problem-Solving Capabilities)을 지원할 수 있음을 입증함으로써 이러한 전환을 가속화하였다.

범용 인공지능은 일반적으로 지식 습득(Knowledge Acquisition), 익숙하지 않은 상황에 대한 적응(Adaptation), 영역 간 학습 전이(Cross-Domain Learning Transfer), 광범위한 작업별 학습(Task-Specific Training) 없이 문제를 해결할 수 있는 능력을 특징으로 한다. 사전에 정의된 기능적 경계(Functional Boundaries) 내에서 작동하는 협의 인공지능(Artificial Narrow Intelligence, ANI)과 달리, 범용 인공지능은 유연하고 전이 가능한 지능(Flexible and Transferable Intelligence)을 나타낼 것으로 기대된다. 그러나 현재 범용 인공지능에 대해 보편적으로 합의된 정의(Definition)나 평가 표준(Evaluation Standard)은 존재하지 않는다.

대규모 언어 모델은 전통적인 작업 특화 기계 학습(Task-Specific Machine Learning)의 범위를 넘어서는 능력을 보여주기 때문에 범용 인공지능을 추구하기 위한 중요한 기술적 기반(Technological Foundation)을 구성한다. 대규모 사전 학습(Large-Scale Pretraining), 명령어 튜닝(Instruction Tuning), 선호도 최적화(Preference Optimization)를 통해 이러한 모델은 광범위한 언어적 및 개념적 표현(Linguistic and Conceptual Representations)을 습득한다. 그러나 다양한 언어 기반 작업(Language-Based Tasks)에 대한 숙련도(Proficiency)만으로 범용 지능(General Intelligence)의 존재를 입증할 수는 없다.

신경망 확장(Neural Network Scaling)은 역사적으로 인공지능 능력의 상당한 향상에 기여해 왔다. 모델 매개변수(Model Parameters), 학습 데이터(Training Data), 연산 자원(Computational Resources)을 증가시키면 지식 표현(Knowledge Representation), 문맥적 해석(Contextual Interpretation), 문제 해결 성능(Problem-Solving Performance)을 향상시킬 수 있다. 그러나 규모 확장(Scaling)만으로는 인과적 추론(Causal Reasoning), 영속적 기억(Persistent Memory), 자율 학습(Autonomous Learning), 신뢰할 수 있는 일반화(Reliable Generalization)와 관련된 근본적인 한계를 해결하지 못할 수 있다.

추론(Reasoning)은 범용 인공지능을 향한 발전 과정에서 핵심적인 과제(Central Challenges) 중 하나이다. 현대적인 언어 모델은 구조화된 설명(Structured Explanations)을 생성하고 복잡한 문제를 해결할 수 있지만, 서로 다른 문맥(Contexts)에서 추론 성능(Reasoning Performance)은 여전히 일관되지 않다. 신뢰할 수 있는 추론 메커니즘(Reliable Reasoning Mechanisms)을 개발하기 위해서는 논리적 추론(Logical Inference), 수학적 검증(Mathematical Verification), 인과적 관계(Causal Relationships), 대안적 해결책(Alternative Solutions)에 대한 체계적 평가(Systematic Evaluation)를 더욱 긴밀하게 통합해야 한다.

인과적 이해(Causal Understanding)는 범용 지능을 위한 또 다른 중요한 요구사항(Requirement)을 구성한다. 통계적 학습(Statistical Learning)은 인공지능 시스템이 방대한 데이터셋(Datasets) 내부의 상관관계(Correlations)를 식별할 수 있도록 하지만, 상관관계가 반드시 인과관계(Causal Relationships)를 확립하는 것은 아니다. 고도화된 지능 시스템(Advanced Intelligence System)은 원인(Causes)과 결과(Consequences)를 구분하고, 가설적 개입(Hypothetical Interventions)을 평가하며, 이전에 관찰되지 않은 조건(Unobserved Conditions)에서 발생할 결과를 예측할 수 있어야 한다.

일반화(Generalization)와 지식 전이(Knowledge Transfer)는 범용 인공지능의 핵심적인 특성(Essential Characteristics)이다. 인간 지능(Human Intelligence)은 특정 영역에서 습득한 지식을 다른 영역의 익숙하지 않은 문제에 적용할 수 있는 경우가 많다. 인공지능 시스템은 전이 가능한 표현(Transferable Representations), 추상화(Abstraction), 조합적 학습(Compositional Learning)을 통해 이와 유사한 유연성(Flexibility)을 발전시켜야 한다. 강건한 일반화(Robust Generalization)는 환경 조건(Environmental Conditions)이 학습 데이터 분포(Training Distributions)와 상당히 다른 경우에도 성능을 유지할 수 있어야 한다.

영속적 기억(Persistent Memory)은 점차 범용화되는 지능 시스템의 근본적인 구성 요소(Fundamental Component)이다. 전통적인 언어 모델은 주로 학습된 매개변수(Learned Parameters)와 제한된 문맥 윈도우(Context Windows)에 포함된 정보에 의존한다. 범용 인공지능 지향 아키텍처(AGI-Oriented Architectures)는 통제되지 않은 기억 축적(Uncontrolled Memory Accumulation) 없이 경험을 보존하고, 관련 지식을 검색하며, 기존 정보를 갱신하고, 장기간의 상호작용(Extended Periods of Interaction)에 걸쳐 연속성(Continuity)을 유지하기 위한 메커니즘을 필요로 한다.

세계 모델(World Models)은 환경(Environments), 객체(Objects), 관계(Relationships), 동적 과정(Dynamic Processes)에 대한 내부 표현(Internal Representations)을 제공한다. 환경의 행동에 대한 예측적 표현(Predictive Representations)을 구축함으로써 지능 시스템은 잠재적인 행동(Potential Actions)을 실제로 실행하기 전에 평가할 수 있다. 언어 모델을 신뢰할 수 있는 세계 모델과 통합하면 디지털 및 물리적 환경(Digital and Physical Environments) 모두에서 계획 수립(Planning), 인과적 추론(Causal Inference), 환경 적응(Environmental Adaptation), 불확실성하의 의사결정(Decision-Making under Uncertainty)을 강화할 수 있다.

에이전트형 인공지능(Agentic AI)은 추론(Reasoning), 계획 수립(Planning), 기억(Memory), 도구 활용(Tool Utilization), 환경 피드백(Environmental Feedback)을 통합함으로써 더욱 범용적인 지능을 향한 중요한 아키텍처 발전(Architectural Development)을 나타낸다. 에이전트형 시스템(Agentic Systems)은 개별적으로 분리된 응답(Isolated Responses)을 생성하는 대신 여러 실행 단계(Execution Stages)를 통해 목표를 추구할 수 있다. 그러나 제한된 환경(Restricted Environments)에서의 자율적 작업 수행(Autonomous Task Execution)을 제한 없는 범용 지능(Unrestricted General Intelligence)이나 보편적으로 신뢰할 수 있는 자율성(Universally Reliable Autonomy)과 혼동해서는 안 된다.

멀티모달 지능(Multimodal Intelligence)은 시각적 표현(Visual Representations), 청각적 표현(Auditory Representations), 공간적 표현(Spatial Representations), 기타 감각적 표현(Sensory Representations)을 통합함으로써 인공지능의 범위를 텍스트 정보(Textual Information) 이상으로 확장한다. 이러한 통합은 시스템이 언어적 개념(Linguistic Concepts)을 외부 환경에 대한 관찰(Observations)과 연관시킬 수 있도록 한다. 체화 지능(Embodied Intelligence)은 물리적 상호작용(Physical Interaction)을 통해 이러한 능력을 더욱 확장하며, 지능 시스템이 인지(Perception), 행동(Action), 환경 피드백(Environmental Feedback)을 통해 경험을 습득할 수 있도록 한다.

지속적 학습(Continual Learning)은 범용 인공지능 개발에서 여전히 중요한 과제로 남아 있다. 실제 환경에 배포된 대부분의 언어 모델은 일반적인 상호작용(Ordinary Interactions)을 통해 기본 매개변수(Underlying Parameters)를 지속적으로 갱신하지 않는다. 범용 지능은 새로운 지식 습득(New Knowledge Acquisition), 환경 변화(Environmental Changes)에 대한 적응, 이전에 학습한 능력의 보존(Preservation of Previously Learned Capabilities)을 위한 메커니즘을 필요로 한다. 파국적 망각(Catastrophic Forgetting)과 통제되지 않은 행동 변경(Uncontrolled Behavioral Modification)을 방지하는 것은 지속 가능한 학습(Sustainable Learning)을 위해 필수적이다.

자기 개선(Self-Improvement)은 고도화된 인공지능 연구(Advanced Artificial Intelligence Research)의 잠재적인 발전 방향을 나타낸다. 지능 시스템은 학습 예제 생성(Training Example Generation), 오류 식별(Error Identification), 대안적 전략(Alternative Strategies)의 평가, 알고리즘 최적화(Algorithmic Optimization) 지원을 통해 자체적인 발전에 기여할 수 있다. 그러나 신뢰할 수 있는 재귀적 자기 개선(Recursive Self-Improvement)은 여전히 해결되지 않은 연구 문제(Unresolved Research Problem)이며, 자율적 변경(Autonomous Modification)을 위해서는 엄격한 검증(Rigorous Verification), 거버넌스(Governance), 운영 제약조건(Operational Constraints)이 필요하다.

범용 인공지능의 개발에는 신경망 학습(Neural Learning)을 기호적 추론(Symbolic Reasoning), 확률적 추론(Probabilistic Inference), 외부 지식 시스템(External Knowledge Systems), 특화된 연산 도구(Specialized Computational Tools)와 결합하는 하이브리드 아키텍처(Hybrid Architectures)가 필요할 수 있다. 이러한 통합은 개별 방법론(Individual Methodologies)과 관련된 한계를 보완할 수 있다. 범용 지능은 단일 신경망(Single Neural Network)에만 의존하기보다 상호 보완적인 연산 구성 요소(Complementary Computational Components) 사이의 조정된 상호작용(Coordinated Interactions)을 통해 창발할 수 있다.

범용 인공지능을 향한 발전 수준을 평가하기 위해서는 전통적인 언어 벤치마크(Language Benchmarks)의 범위를 넘어서는 평가 프레임워크(Assessment Frameworks)가 필요하다. 평가 과정에서는 영역 간 일반화(Cross-Domain Generalization), 익숙하지 않은 문제의 해결(Unfamiliar Problem-Solving), 인과적 추론(Causal Reasoning), 장기 계획 수립(Long-Horizon Planning), 학습 효율성(Learning Efficiency), 변화하는 조건에서의 강건성(Robustness under Changing Conditions)을 검토해야 한다. 신뢰할 수 있는 평가(Reliable Assessment)는 암기된 지식(Memorized Knowledge)과 벤치마크 특화 최적화(Benchmark-Specific Optimization)를 실제로 전이 가능하고 적응적인 지적 능력(Transferable and Adaptive Intellectual Capabilities)과 구분해야 한다.

안전성(Safety)과 정렬(Alignment)은 점차 범용화되는 지능의 개발 과정 전반에서 필수적으로 고려해야 하는 요소이다. 더욱 높은 자율성(Greater Autonomy)과 광범위한 능력(Broader Capabilities)을 갖춘 시스템은 의도하지 않은 행동(Unintended Behavior), 부정확한 의사결정(Inaccurate Decisions), 권한이 부여되지 않은 행동(Unauthorized Actions)과 관련된 추가적인 위험(Risks)을 초래할 수 있다. 인간의 감독(Human Oversight), 투명한 평가(Transparent Evaluation), 통제된 실행 환경(Controlled Execution Environments), 강제 가능한 운영 경계(Enforceable Operational Boundaries)는 기술적 능력(Technological Capabilities)의 발전과 함께 진화해야 한다.

따라서 범용 인공지능을 향한 발전 과정은 모델 규모(Model Scale) 증가에 따른 예측 가능한 결과라기보다 다차원적인 연구 및 공학적 과제(Multidimensional Research and Engineering Challenge)로 이해되어야 한다. 대규모 언어 모델은 강력한 기반(Powerful Foundation)을 확립하며, 추론(Reasoning), 기억(Memory), 세계 모델(World Models), 자율 에이전트(Autonomous Agents), 체화 지능(Embodied Intelligence), 지속적 학습(Continual Learning)은 상호 보완적인 연구 방향(Complementary Research Directions)을 나타낸다. 이러한 요소들의 성공적인 통합(Successful Integration)은 여전히 해결되지 않은 과학적 및 기술적 과제(Open Scientific and Technological Challenge)로 남아 있다.
