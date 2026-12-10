**Volume 00.01. AI Foundations**

# 19. Representation Learning

## 19.00 Embeddings

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

임베딩(Embedding)은 복잡한 정보를 연속적인 수학적 공간(Continuous Mathematical Space) 내의 벡터(Vector)로 변환하는 수치적 표현(Numerical Representation)이다. 임베딩은 표현 학습(Representation Learning)의 핵심 메커니즘으로, 인공지능(Artificial Intelligence) 시스템이 단어, 이미지, 소리, 객체 및 다양한 형태의 정보를 공통된 계산 프레임워크(Computational Framework)를 통해 처리할 수 있도록 한다. 주요 목적은 학습(Learning), 추론(Reasoning), 예측(Prediction)을 지원하는 의미 있는 특성과 관계를 포착하는 것이다.

전통적인 컴퓨팅 시스템(Computational System)은 일반적으로 이산 식별자(Discrete Identifier), 범주형 변수(Categorical Variable) 또는 수작업으로 설계된 특징(Manually Engineered Feature)을 통해 정보를 표현한다. 이러한 접근 방식은 구조화된 문제에는 효과적이지만, 개체 사이의 의미적 관계(Semantic Relationship)를 포착하는 데 한계가 있다. 임베딩은 분산된 수치 패턴(Distributed Numerical Pattern)을 통해 정보를 표현함으로써 이러한 한계를 극복하고, 학습 데이터(Training Data)의 통계적 구조에서 서로 다른 개념 사이의 관계가 형성되도록 한다.

임베딩은 일반적으로 여러 수치적 구성 요소를 포함하는 고정 차원 벡터(Fixed-Dimensional Vector)로 구성된다. 각각의 구성 요소는 전체 표현에 기여하지만, 개별 차원(Dimension)이 반드시 독립적으로 해석 가능한 특성에 대응하는 것은 아니다. 의미는 벡터 구성 요소의 집합적 구성(Collective Configuration)으로부터 형성되며, 이를 통해 복잡한 속성을 명시적인 기호적 정의(Symbolic Definition)가 아닌 분산 표현(Distributed Representation)으로 인코딩할 수 있다.

임베딩의 차원성(Dimensionality)은 표현 능력(Representational Capacity)과 계산 요구사항(Computational Requirement)을 결정한다. 고차원 임베딩(High-Dimensional Embedding)은 잠재적으로 더욱 복잡한 관계를 포착할 수 있는 반면, 저차원 임베딩(Low-Dimensional Embedding)은 메모리 사용량(Memory Consumption), 계산 효율성(Computational Efficiency), 정보 압축(Information Compression) 측면에서 장점을 제공한다. 적절한 차원성을 선택하려면 표현 품질(Representational Quality)과 대상 응용 분야의 실질적인 제약조건 사이에서 균형을 유지해야 한다.

임베딩 공간(Embedding Space)의 기하학적 구조(Geometric Structure)는 표현된 개체 사이의 관계를 나타내는 메커니즘을 제공한다. 유사한 특성을 가진 객체는 서로 가까운 위치에 존재할 수 있으며, 상당히 다른 객체는 상대적으로 멀리 떨어진 위치에 존재할 수 있다. 코사인 유사도(Cosine Similarity), 유클리드 거리(Euclidean Distance), 내적(Dot Product)과 같은 수학적 연산을 통해 인공지능 시스템은 정확한 기호적 일치(Symbolic Matching)에만 의존하지 않고 개체 사이의 관계를 평가할 수 있다.

단어 임베딩(Word Embedding)은 학습된 벡터 표현(Learned Vector Representation)이 초기에 널리 활용된 대표적인 응용 사례 중 하나이다. 단어를 독립적인 범주형 기호(Categorical Symbol)로 처리하는 대신, 단어 임베딩 알고리즘은 언어적 문맥(Linguistic Context)으로부터 수치적 표현을 학습한다. Word2Vec, GloVe, FastText와 같은 방법은 단어 사이의 통계적 관계(Statistical Relationship)를 포착하여 의미적(Semantic) 또는 구문적(Syntactic)으로 관련된 표현들이 각각의 임베딩 공간에서 유사성을 나타내도록 한다.

문맥적 임베딩(Contextual Embedding)은 주변 정보에 따라 달라지는 표현을 생성함으로써 기존의 단어 임베딩을 확장한다. 여러 의미를 가진 단어는 문장 내에서 사용되는 방식에 따라 서로 다른 벡터 표현(Vector Representation)을 가질 수 있다. 트랜스포머 기반 아키텍처(Transformer-Based Architecture)는 어텐션 메커니즘(Attention Mechanism)을 활용하여 문맥 의존적 표현(Context-Sensitive Representation)을 구성하고, 언어 모델(Language Model)이 모호성(Ambiguity), 문법적 관계(Grammatical Relationship), 의미적 의존성(Semantic Dependency)을 구별하는 능력을 향상시킨다.

임베딩은 개별 단어나 토큰(Token)에만 국한되지 않는다. 문장 임베딩(Sentence Embedding)과 문서 임베딩(Document Embedding)은 관련 정보를 요약하는 벡터를 통해 더욱 큰 언어적 구조(Linguistic Structure)를 표현한다. 이러한 표현은 의미 기반 검색(Semantic Search), 문서 분류(Document Classification), 정보 검색(Information Retrieval), 추천 시스템(Recommendation System), 지식 발견(Knowledge Discovery)을 지원한다. 그 효과는 학습 목적(Training Objective)과 대상 작업에 필요한 정보를 보존하는 능력에 따라 달라진다.

시각적 임베딩(Visual Embedding)은 이미지와 비디오 프레임(Video Frame)을 형태(Shape), 질감(Texture), 공간적 배열(Spatial Arrangement), 객체 특성(Object Characteristic) 등의 패턴을 포착하는 수치적 표현으로 변환한다. 심층 신경망(Deep Neural Network)은 연속적인 계산 계층(Computational Layer)을 통해 점차 추상화된 시각적 특징(Visual Feature)을 학습한다. 생성된 임베딩은 이미지 유사도 분석(Image Similarity Analysis), 객체 인식(Object Recognition), 시각 정보 검색(Visual Retrieval), 이상 탐지(Anomaly Detection), 서로 다른 응용 분야 사이의 학습된 시각적 지식 전이(Knowledge Transfer)를 가능하게 한다.

멀티모달 임베딩(Multimodal Embedding)은 서로 다른 정보 양식(Information Modality)에 걸쳐 표현 학습을 확장한다. 텍스트, 이미지, 오디오, 비디오 및 센서 관측 데이터(Sensor Observation)는 적절한 학습 목적을 통해 상호 호환 가능한 표현 공간(Representational Space)으로 매핑될 수 있다. 서로 다른 정보 양식에 존재하는 관련 정보를 정렬(Alignment)함으로써 인공지능 시스템은 언어적 설명과 시각적 관측을 연관시키고, 소리와 사건을 연결하며, 이질적 정보(Heterogeneous Information)를 통합할 수 있다.

임베딩 생성(Embedding Generation)에는 지도 학습(Supervised Learning), 비지도 학습(Unsupervised Learning), 자기지도 학습(Self-Supervised Learning)이 활용될 수 있다. 지도 학습은 레이블이 지정된 학습 사례(Labeled Example)를 사용하여 표현을 최적화하는 반면, 자기지도 학습은 데이터에 내재된 관계로부터 학습 신호(Learning Signal)를 도출한다. 대조 학습(Contrastive Learning), 예측 학습(Predictive Learning), 재구성 기반 목적함수(Reconstruction-Based Objective)는 의미 있는 통계적 및 구조적 속성에 따라 임베딩 공간을 구성하는 다양한 메커니즘을 제공한다.

임베딩의 품질은 학습 데이터(Training Data), 모델 아키텍처(Model Architecture), 최적화 전략(Optimization Strategy), 학습 목적(Learning Objective)에 크게 의존한다. 특정 작업에 최적화된 표현이 다른 작업에 필요한 정보를 반드시 보존하는 것은 아니다. 따라서 임베딩의 평가는 수치적 근접성(Numerical Proximity)이 항상 의미 있는 의미적 유사성(Semantic Similarity)에 대응한다고 가정하는 대신, 검색 정확도(Retrieval Accuracy), 분류 성능(Classification Performance), 일반화(Generalization), 강건성(Robustness), 전이 가능성(Transferability)을 측정하는 과정으로 이루어진다.

현대 인공지능 인프라(Artificial Intelligence Infrastructure)는 대규모 임베딩 집합을 관리하기 위해 벡터 데이터베이스(Vector Database)와 유사도 검색(Similarity Search) 메커니즘을 점차 적극적으로 도입하고 있다. 근사 최근접 이웃 알고리즘(Approximate Nearest-Neighbor Algorithm)은 방대한 벡터 저장소(Vector Repository)에서 효율적인 정보 검색을 가능하게 한다. 검색 증강 생성(Retrieval-Augmented Generation, RAG) 시스템에서 임베딩은 사용자 질의(User Query)와 관련 외부 정보를 연결하여 언어 모델이 응답을 생성하는 과정에서 추가적인 문맥적 근거(Contextual Evidence)를 활용할 수 있도록 한다.

임베딩은 해석 가능성(Interpretability), 정보 손실(Information Loss), 편향(Bias), 신뢰성(Reliability)과 관련된 중요한 한계도 가지고 있다. 학습된 표현은 학습 데이터에 존재하는 바람직하지 않은 통계적 연관성(Statistical Association)을 재현하거나, 미묘하지만 실제 운영에서 중요한 차이를 구별하지 못할 수 있다. 또한 의미적 유사성은 사실적 정확성(Factual Correctness), 논리적 동등성(Logical Equivalence), 인과적 관계(Causal Relationship)를 보장하지 않는다. 따라서 신뢰할 수 있는 응용 시스템을 구현하려면 벡터 유사도(Vector Similarity)를 넘어서는 추가적인 검증(Validation)이 필요하다.

표현 학습(Representation Learning)의 광범위한 프레임워크에서 임베딩은 오토인코더(Autoencoder), 대조 학습(Contrastive Learning), 자기지도 학습(Self-Supervised Learning), 잠재 공간(Latent Space), 기반 표현(Foundation Representation)을 위한 개념적 토대(Conceptual Foundation)를 형성한다. 이러한 접근 방식은 인공지능 시스템이 복잡한 관측 데이터로부터 재사용 가능한 구조(Reusable Structure)를 발견하는 능력을 확장한다. 결과적으로 임베딩은 원시 정보(Raw Information)와 고차원적 계산 지능(Higher-Level Computational Intelligence)을 연결하는 핵심 인터페이스(Interface)로 기능한다.

## 19.01 Autoencoders

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

오토인코더(Autoencoder)는 원래의 입력 데이터를 재구성(Reconstruction)함으로써 데이터의 의미 있는 표현(Meaningful Representation)을 학습하도록 설계된 신경망 아키텍처(Neural Network Architecture)이다. 외부에서 제공되는 레이블(Label)에만 의존하는 대신, 오토인코더는 입력 데이터와 재구성된 출력 사이의 관계를 통해 내재된 패턴(Underlying Pattern)을 발견한다. 이러한 능력으로 인해 오토인코더는 표현 학습(Representation Learning), 차원 축소(Dimensionality Reduction), 특징 추출(Feature Extraction), 정보 압축(Information Compression)을 위한 핵심적인 접근 방식으로 활용된다.

오토인코더의 기본 아키텍처는 인코더(Encoder), 잠재 표현(Latent Representation), 디코더(Decoder)로 구성된다. 인코더는 고차원 입력 데이터(High-Dimensional Input Data)를 중간 수치적 표현(Intermediate Numerical Representation)으로 변환하며, 디코더는 해당 표현으로부터 원래의 입력 데이터를 재구성한다. 반복적인 최적화(Optimization)를 통해 신경망은 성공적인 재구성에 기여하는 정보를 보존하는 동시에 중복되거나 관련성이 낮은 특성을 잠재적으로 억제하는 방법을 학습한다.

흔히 병목 구조(Bottleneck)라고 불리는 잠재 표현(Latent Representation)은 전통적인 오토인코더 아키텍처에서 핵심적인 역할을 수행한다. 이러한 중간 표현의 차원성(Dimensionality)이나 정보 용량(Information Capacity)을 제한함으로써 신경망이 입력 데이터에 내재된 핵심 구조(Essential Structure)를 식별하도록 유도한다. 그러나 효과적인 표현 학습을 위해서는 적절한 아키텍처 제약조건(Architectural Constraint)이 필요하다. 제약조건이 없는 신경망은 의미 있는 추상화(Abstraction)를 발견하지 않고 단순히 입력 데이터를 암기(Memorization)할 수 있기 때문이다.

오토인코더의 학습은 일반적으로 원래의 입력과 재구성된 출력 사이의 차이를 측정하는 재구성 손실(Reconstruction Loss)을 최소화하는 과정으로 이루어진다. 데이터의 특성에 따라 평균 제곱 오차(Mean Squared Error), 평균 절대 오차(Mean Absolute Error), 이진 교차 엔트로피(Binary Cross-Entropy) 등이 일반적으로 사용된다. 역전파(Backpropagation)와 경사 기반 최적화(Gradient-Based Optimization)는 인코더와 디코더의 매개변수(Parameter)를 점진적으로 조정하여 재구성 정확도(Reconstruction Accuracy)와 표현의 효과성(Representational Effectiveness)을 향상시킨다.

과소완전 오토인코더(Undercomplete Autoencoder)는 원래의 입력 데이터보다 적은 차원으로 구성된 잠재 표현을 사용한다. 이러한 아키텍처 제약조건은 신경망이 입력 변수(Input Variable) 사이의 중요한 관계를 식별하여 정보를 압축하도록 유도한다. 제곱 재구성 오차(Squared Reconstruction Error)를 사용하여 학습된 선형 과소완전 오토인코더(Linear Undercomplete Autoencoder)는 주성분 분석(Principal Component Analysis, PCA)과 유사한 주성분 부분 공간(Principal Subspace)을 복원할 수 있는 반면, 비선형 아키텍처(Nonlinear Architecture)는 선형 변환(Linear Transformation)으로 충분히 표현할 수 없는 더욱 복잡한 구조를 포착할 수 있다.

희소 오토인코더(Sparse Autoencoder)는 개별 입력에 대해 제한된 일부 잠재 특징(Latent Feature)만 활성화되도록 유도하는 추가적인 제약조건을 도입한다. 과소완전 아키텍처와 달리 희소 오토인코더는 입력 데이터와 동일하거나 더 높은 차원성을 가진 잠재 표현을 포함할 수 있다. 희소성 정규화(Sparsity Regularization)는 선택적 특징 활성화(Selective Feature Activation)를 촉진하여 표현의 해석 가능성(Representational Interpretability)을 잠재적으로 향상시키고, 복잡한 데이터세트(Dataset)에 내재된 구별되는 패턴을 발견할 수 있도록 한다.

잡음 제거 오토인코더(Denoising Autoencoder)는 의도적으로 손상된 관측 데이터(Corrupted Observation)로부터 깨끗한 입력 데이터를 재구성함으로써 강건한 표현(Robust Representation)을 학습한다. 학습 과정에서는 잡음(Noise), 결측값(Missing Value) 또는 기타 통제된 왜곡(Controlled Distortion)이 입력 데이터에 추가되며, 손상되지 않은 원래의 데이터가 재구성 목표(Reconstruction Target)로 사용된다. 이러한 과정은 신경망이 표면적인 변화를 단순히 재현하는 대신 안정적인 내재 구조(Stable Underlying Structure)를 식별하도록 유도하여 특정 형태의 환경적 불확실성(Environmental Uncertainty)에 대한 강건성(Robustness)을 향상시킨다.

수축 오토인코더(Contractive Autoencoder)는 입력 데이터의 작은 변화에 대한 잠재 표현의 과도한 민감도(Sensitivity)에 불이익을 부여하는 정규화 메커니즘(Regularization Mechanism)을 포함한다. 표현 공간(Representation Space) 내의 국소적 안정성(Local Stability)을 촉진함으로써 이러한 아키텍처는 핵심적인 특성을 보존하는 동시에 중요하지 않은 섭동(Perturbation)에 대한 민감도를 감소시키고자 한다. 이러한 제약조건은 특징의 강건성(Feature Robustness)을 향상시킬 수 있지만, 그 효과는 부과된 불변성(Invariance)과 실제 응용 분야의 요구사항 사이의 관계에 따라 달라진다.

변분 오토인코더(Variational Autoencoder, VAE)는 잠재 공간(Latent Space)에 확률적 모델링(Probabilistic Modeling)을 도입함으로써 전통적인 오토인코더 아키텍처를 확장한다. 각각의 입력 데이터를 단일 결정론적 벡터(Deterministic Vector)로 직접 매핑하는 대신, 인코더는 잠재 변수(Latent Variable)를 샘플링(Sampling)할 수 있는 확률 분포(Probability Distribution)의 매개변수를 추정한다. 학습 과정에서는 재구성 정확도와 근사 사후 분포(Approximate Posterior Distribution)가 사전에 정의된 사전 분포(Prior Distribution)와 일관성을 유지하도록 유도하는 정규화 항(Regularization Term) 사이의 균형을 유지한다.

변분 오토인코더의 확률적 구조(Probabilistic Structure)는 잠재 사전 분포(Latent Prior Distribution)로부터 샘플링하여 새로운 관측 데이터를 생성할 수 있도록 함으로써 생성 모델링(Generative Modeling)을 지원한다. 잠재 표현 사이의 보간(Interpolation)은 학습된 특성 사이의 연속적인 전이(Continuous Transition)를 보여줄 수도 있다. 그러나 생성된 샘플(Generated Sample)의 품질과 잠재 특징의 구성은 아키텍처 선택(Architectural Choice), 분포적 가정(Distributional Assumption), 재구성과 확률적 정규화(Probabilistic Regularization) 사이의 균형에 따라 달라진다.

합성곱 오토인코더(Convolutional Autoencoder)는 이미지, 깊이 맵(Depth Map), 다차원 센서 관측 데이터(Multidimensional Sensor Observation)와 같이 공간적으로 구조화된 정보(Spatially Structured Information)를 처리하기 위해 합성곱 신경망(Convolutional Neural Network, CNN)을 활용한다. 인코더는 계층적 공간 특징(Hierarchical Spatial Feature)을 추출하며, 디코더는 업샘플링(Upsampling) 또는 관련 변환을 통해 관측 데이터를 재구성한다. 합성곱 아키텍처(Convolutional Architecture)는 국소적 공간 관계(Local Spatial Relationship)와 매개변수 공유(Parameter Sharing)를 활용함으로써 고차원 시각 정보(High-Dimensional Visual Information)로부터 표현을 학습하기 위한 효율적인 메커니즘을 제공한다.

오토인코더는 재구성 동작(Reconstruction Behavior)이 이전에 학습된 패턴으로부터의 편차(Deviation)를 나타내는 근거를 제공할 수 있기 때문에 이상 탐지(Anomaly Detection)에 널리 활용된다. 주로 정상 관측 데이터(Normal Observation)를 사용하여 학습된 모델은 익숙하지 않거나 비정상적인 조건(Abnormal Condition)에 직면했을 때 더 큰 재구성 오차(Reconstruction Error)를 발생시킬 수 있다. 이러한 접근 방식은 산업 검사(Industrial Inspection), 장비 모니터링(Equipment Monitoring), 사이버 보안(Cybersecurity), 의료 분석(Medical Analysis)을 지원하지만, 재구성 오차만으로 정상 관측과 비정상 관측 사이의 신뢰할 수 있는 구별을 보장할 수는 없다.

로보틱스(Robotics)와 체화 인공지능(Embodied Artificial Intelligence)에서 오토인코더는 고차원 카메라 이미지, 라이다 측정 데이터(LiDAR Measurement), 기타 센서 관측 데이터를 압축된 상태 표현(Compact State Representation)으로 변환할 수 있다. 이러한 표현은 후속 인식(Perception), 계획(Planning), 제어(Control) 알고리즘의 계산 요구사항(Computational Requirement)을 감소시킬 수 있다. 월드 모델(World Model)에 통합될 경우 오토인코더 기반 아키텍처(Autoencoder-Based Architecture)는 예측 학습(Predictive Learning), 환경 모델링(Environmental Modeling), 순차적 의사결정(Sequential Decision-Making)을 지원하는 잠재 관측 데이터(Latent Observation)를 제공할 수 있다.

오토인코더는 후속 작업(Downstream Task)에 적응할 수 있는 사전학습된 인코더(Pretrained Encoder)를 제공함으로써 전이 학습(Transfer Learning)도 지원한다. 재구성 기반 학습(Reconstruction-Based Training)이 완료된 이후 디코더를 제거하고 인코더를 분류(Classification), 회귀(Regression) 또는 인식(Recognition) 아키텍처에 통합할 수 있다. 이러한 접근 방식은 특히 레이블이 없는 관측 데이터(Unlabeled Observation)가 대량으로 확보된 경우 레이블이 지정된 데이터세트(Labeled Dataset)에 대한 의존성을 감소시킬 수 있다. 다만 재구성 중심 특징(Reconstruction-Oriented Feature)이 후속 작업에 필요한 모든 특성을 반드시 보존하는 것은 아니다.

오토인코더는 다양한 활용 가능성에도 불구하고 정보 손실(Information Loss), 과적합(Overfitting), 잠재 공간 구성(Latent Space Organization), 계산 복잡도(Computational Complexity)와 관련된 한계에 직면한다. 높은 재구성 정확도가 반드시 의미적 이해(Semantic Understanding)나 효과적인 일반화(Generalization)를 나타내는 것은 아니다. 따라서 신뢰할 수 있는 표현 학습을 위해서는 잠재 특징, 후속 작업 성능(Downstream Task Performance), 강건성에 대한 신중한 평가(Evaluation)가 필요하다. 오토인코더는 대조 학습(Contrastive Learning), 자기지도 학습(Self-Supervised Learning), 잠재 공간 모델링(Latent Space Modeling), 현대적인 기반 표현(Foundation Representation)을 위한 중요한 토대를 형성한다.

## 19.02 Contrastive Learning

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

대조 학습(Contrastive Learning)은 인공지능(Artificial Intelligence) 시스템이 서로 다른 관측 데이터(Observation)를 비교함으로써 의미 있는 관계를 발견할 수 있도록 하는 표현 학습(Representation Learning) 접근 방식이다. 원래의 입력 데이터를 재구성(Reconstruction)하거나 사전에 정의된 레이블(Predefined Label)에만 의존하는 대신, 대조 학습은 유사성(Similarity)과 차이점(Difference)에 따라 표현을 구성한다. 기본적인 목적은 후속 계산 작업(Downstream Computational Task)에 필요한 관계를 보존하는 임베딩 공간(Embedding Space)을 구축하는 것이다.

대조 학습의 핵심 원리는 양성 쌍(Positive Pair)과 음성 쌍(Negative Pair)을 구별하는 것이다. 양성 쌍은 일반적으로 유사한 표현을 가져야 하는 관련 관측 데이터로 구성되며, 음성 쌍은 서로 구별되어야 하는 관측 데이터를 나타낸다. 반복적인 최적화(Optimization)를 통해 학습 알고리즘(Learning Algorithm)은 임베딩 공간 내에서 양성 쌍의 표현이 서로 가까워지도록 유도하는 동시에 음성 쌍의 표현이 서로 멀어지도록 한다.

양성 쌍은 데이터 증강(Data Augmentation), 시간적 관계(Temporal Relationship), 의미적 연관성(Semantic Association) 또는 서로 다른 정보 양식(Information Modality) 사이의 대응 관계(Correspondence)를 통해 구성할 수 있다. 예를 들어, 동일한 이미지에 서로 다른 데이터 증강을 적용하여 생성한 두 이미지는 하나의 양성 쌍을 구성할 수 있다. 이러한 관측 데이터를 서로 연관시키는 방법을 학습함으로써 신경망(Neural Network)은 원래 정보의 핵심적인 특성을 보존하는 변환(Transformation)에 대해 상대적으로 안정적인 표현을 개발한다.

음성 쌍은 신경망이 관련성이 없거나 유사하지 않은 관측 데이터를 구별하도록 유도함으로써 상호 보완적인 학습 신호(Learning Signal)를 제공한다. 그러나 적절한 음성 사례(Negative Example)를 선택하는 것은 중요한 기술적 과제이다. 음성 사례로 처리된 관측 데이터가 실제로는 의미 있는 의미적 특성(Semantic Characteristic)을 공유하여 거짓 음성 관계(False-Negative Relationship)를 형성할 수 있기 때문이다. 따라서 효과적인 대조 학습을 위해서는 샘플링 전략(Sampling Strategy)과 내재된 데이터 분포(Data Distribution)를 신중하게 고려해야 한다.

대조 손실 함수(Contrastive Loss Function)는 학습된 표현 사이에서 요구되는 관계를 수학적으로 정의한다. 대표적인 접근 방식으로는 대조 손실(Contrastive Loss), 삼중항 손실(Triplet Loss), 정보 잡음 대조 추정(Information Noise-Contrastive Estimation, InfoNCE)이 있다. 이러한 목적함수(Objective Function)는 임베딩 사이의 관계를 평가하기 위해 유사도 측정(Similarity Measurement)이나 거리 함수(Distance Function)를 활용한다. 최적화 과정은 정의된 관계적 제약조건(Relational Constraint)을 충족하는 표현을 생성하도록 신경망 매개변수(Network Parameter)를 점진적으로 수정한다.

삼중항 손실(Triplet Loss)은 기준 관측 데이터(Anchor Observation), 양성 사례(Positive Example), 음성 사례(Negative Example)를 중심으로 학습을 구성한다. 목적함수는 기준 표현과 양성 표현 사이의 거리가 기준 표현과 음성 표현 사이의 거리보다 지정된 마진(Margin)만큼 작아지도록 유도한다. 이러한 접근 방식은 얼굴 인식(Facial Recognition), 거리 척도 학습(Metric Learning), 이미지 검색(Image Retrieval) 및 관련 개체와 관련성이 없는 개체를 구별해야 하는 다양한 작업에 널리 적용되어 왔다.

정보 잡음 대조 추정(InfoNCE)은 양성 사례를 여러 경쟁 후보(Competing Candidate)와 구별함으로써 표현을 학습하기 위해 널리 채택된 프레임워크(Framework)를 제공한다. 목적함수는 양성 쌍에 더 높은 상대적 유사도(Relative Similarity)를 부여하는 동시에 음성 쌍의 상대적 유사도를 감소시킨다. 온도 매개변수(Temperature Parameter)는 유사도 분포(Similarity Distribution)의 민감도(Sensitivity)를 제어하며, 최적화 동작(Optimization Behavior)과 임베딩 공간 내에서 학습된 표현의 구성에 영향을 미친다.

SimCLR(Simple Framework for Contrastive Learning of Visual Representations)은 수작업으로 주석이 지정된 학습 데이터세트(Manually Annotated Training Dataset) 없이도 대조 학습을 통해 효과적인 시각적 표현(Visual Representation)이 형성될 수 있음을 보여준다. 해당 아키텍처(Architecture)는 확률적 데이터 증강(Stochastic Data Augmentation), 신경망 인코더(Neural Network Encoder), 투영 헤드(Projection Head), 대조 목적함수(Contrastive Objective)를 결합한다. 이 프레임워크는 레이블이 없는 시각적 관측 데이터로부터 전이 가능한 표현(Transferable Representation)을 개발하는 과정에서 데이터 증강 전략, 학습 배치 크기(Training Batch Size), 비선형 투영 메커니즘(Nonlinear Projection Mechanism)의 중요성을 강조한다.

모멘텀 대조 학습(Momentum Contrast, MoCo)은 충분히 크고 일관된 음성 표현(Negative Representation)의 집합을 유지하는 기술적 과제를 해결한다. MoCo는 모멘텀 방식으로 갱신되는 인코더(Momentum-Updated Encoder)와 이전에 생성된 임베딩을 저장하는 큐(Queue)를 활용한다. 이러한 아키텍처는 방대한 비교 사전(Comparison Dictionary)을 유지하면서 매우 큰 학습 배치(Training Batch)에 대한 의존성을 감소시키며, 대규모 시각적 데이터세트(Visual Dataset)에서 효율적인 대조 표현 학습(Contrastive Representation Learning)을 지원한다.

표현 비교(Representation Comparison)에 기반한 모든 현대적 접근 방식이 명시적인 음성 사례(Explicit Negative Example)를 요구하는 것은 아니다. BYOL(Bootstrap Your Own Latent)과 SimSiam(Simple Siamese Networks)과 같은 방법은 비대칭 신경망 구조(Asymmetric Network Structure), 예측 메커니즘(Prediction Mechanism), 경사 중단 연산(Stop-Gradient Operation)을 활용하여 증강된 관측 데이터 사이의 관계를 학습한다. 이러한 관련 비대조 학습(Non-Contrastive Learning) 접근 방식은 표현 붕괴(Representational Collapse)를 방지하는 적절한 메커니즘이 존재할 경우 음성 쌍을 직접 분리하지 않고도 의미 있는 표현이 형성될 수 있음을 보여준다.

표현 붕괴(Representational Collapse)는 학습 시스템이 상당히 서로 다른 관측 데이터에 대해 동일하거나 거의 동일한 임베딩을 생성할 때 발생한다. 이러한 표현은 단순한 유사도 목적함수(Similarity Objective)를 충족할 수 있지만, 의미 있는 구별(Discrimination)에 필요한 충분한 정보를 포함하지 않는다. 표현 붕괴를 방지하려면 적절한 최적화 목적함수(Optimization Objective), 아키텍처 제약조건(Architectural Constraint), 통계적 정규화(Statistical Regularization) 또는 표현 공간(Representation Space) 내의 다양성(Diversity)을 보존하는 메커니즘이 필요하다.

멀티모달 대조 학습(Multimodal Contrastive Learning)은 이질적인 정보 소스(Heterogeneous Information Source)에 걸쳐 관계적 표현 학습(Relational Representation Learning)을 확장한다. CLIP(Contrastive Language-Image Pretraining)과 같은 아키텍처는 서로 대응하는 이미지와 텍스트 설명 사이의 유사도를 증가시키는 동시에 불일치 쌍(Mismatched Pair)을 구별함으로써 시각적 표현과 텍스트 표현(Textual Representation)을 정렬(Alignment)한다. 이러한 정렬은 근본적으로 서로 다른 정보 양식에서 생성된 정보 사이의 교차 모달 검색(Cross-Modal Retrieval), 제로샷 분류(Zero-Shot Classification), 의미적 연관성(Semantic Association)을 가능하게 한다.

로보틱스(Robotics)와 체화 인공지능(Embodied Artificial Intelligence)에서 대조 학습은 시각적 관측 데이터(Visual Observation), 센서 측정 데이터(Sensor Measurement), 로봇 행동(Robot Action), 환경 상태(Environmental State) 사이의 의미 있는 관계를 형성할 수 있다. 시간적으로 관련된 관측 데이터 또는 서로 다른 센서에서 동기화된 측정 데이터(Synchronized Measurement)는 유용한 학습 신호를 제공할 수 있다. 이러한 표현은 환경 인식(Environmental Recognition), 장소 식별(Place Identification), 상태 추정(State Estimation), 센서 융합(Sensor Fusion), 적응형 의사결정(Adaptive Decision-Making)을 지원할 수 있다.

대조 학습의 효과성(Effectiveness)은 데이터 다양성(Data Diversity), 데이터 증강 정책(Augmentation Policy), 유사도 척도(Similarity Metric), 음성 샘플링(Negative Sampling), 계산 자원(Computational Resource)에 따라 달라진다. 평가(Evaluation) 과정에서는 후속 작업의 분류 정확도(Classification Accuracy), 검색 성능(Retrieval Performance), 전이 가능성(Transferability), 데이터 분포 변화(Distribution Shift)에 대한 강건성(Robustness)을 고려해야 한다. 과도한 불변성(Invariance)은 실제 운영에 중요한 정보를 제거할 수 있으며, 불충분한 불변성은 표현이 관련성이 낮은 환경적 변화(Environmental Variation)에 지나치게 의존하도록 만들 수 있다.

표현 학습(Representation Learning)의 광범위한 프레임워크에서 대조 학습은 입력 데이터의 직접적인 복원(Input Recovery)보다 관계를 강조함으로써 재구성 기반 방법(Reconstruction-Based Method)을 보완한다. 대조 학습은 임베딩(Embedding), 자기지도 학습(Self-Supervised Learning), 잠재 공간 구성(Latent Space Organization), 기반 표현(Foundation Representation) 사이의 중요한 연결 관계를 형성한다. 대규모 데이터세트(Large-Scale Dataset)로부터 재사용 가능한 관계적 구조(Reusable Relational Structure)를 추출함으로써 대조 학습은 적응 가능한 인공지능 시스템(Adaptable Artificial Intelligence System)의 발전에 기여한다.

## 19.03 Self Supervised Learning

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

자기지도 학습(Self-Supervised Learning)은 인공지능(Artificial Intelligence) 시스템이 사람이 생성한 대규모 주석(Human-Generated Annotation) 없이도 데이터로부터 의미 있는 표현(Meaningful Representation)을 획득할 수 있도록 하는 기계 학습 패러다임(Machine Learning Paradigm)이다. 외부에서 제공되는 레이블(Label)에 의존하는 대신, 자기지도 학습은 이용 가능한 관측 데이터(Observation)의 구조로부터 직접 지도 신호(Supervisory Signal)를 도출한다. 이러한 접근 방식은 대규모 비레이블 정보(Unlabeled Information) 집합으로부터 학습하기 위한 확장 가능한 기반(Scalable Foundation)을 제공한다.

자기지도 학습의 기본 원리는 이용 가능한 데이터의 특정 부분이나 변환(Transformation)이 다른 부분에 대한 정보를 제공하도록 학습 목적함수(Learning Objective)를 구성하는 것이다. 시스템은 누락된 내용(Missing Content)을 예측하거나, 관계(Relationship)를 식별하거나, 서로 다른 관측 데이터 사이의 일관성(Consistency)을 유지하는 방법을 학습한다. 이러한 과정을 통해 신경망(Neural Network)은 복잡한 데이터세트(Dataset)에 내재된 통계적 규칙성(Statistical Regularity)과 구조적 의존성(Structural Dependency)을 포착하는 표현을 획득한다.

명시적으로 레이블이 지정된 입력-출력 쌍(Input-Output Pair)을 요구하는 전통적인 지도 학습(Supervised Learning)과 달리, 자기지도 학습은 데이터 자체로부터 학습 목표(Training Target)를 자동으로 생성한다. 이러한 차이점은 수작업 주석(Manual Annotation)과 관련된 비용 및 복잡성을 크게 감소시킨다. 자기지도 학습은 비지도 학습(Unsupervised Learning)과 밀접한 관련이 있지만, 원래의 관측 데이터에 내재된 정보를 활용하여 명시적인 지도 목적함수(Supervisory Objective)를 구성한다는 점에서 구별되는 특징을 가진다.

사전 과제(Pretext Task)는 자기지도 학습을 구현하기 위한 중요한 메커니즘(Mechanism)이다. 이러한 과제는 신경망이 자동으로 생성된 문제를 해결하는 과정에서 유용한 표현(Useful Representation)을 발견하도록 설계된다. 대표적인 사례로는 누락된 이미지 영역(Missing Image Region) 예측, 손상된 관측 데이터(Corrupted Observation) 재구성, 시간적 관계(Temporal Relationship) 추정, 변환 식별(Transformation Identification) 등이 있다. 이렇게 학습된 표현은 이후 실제 후속 응용 분야(Downstream Application)로 전이(Transfer)될 수 있다.

마스킹 모델링(Masked Modeling)은 자기지도 학습에서 가장 영향력 있는 접근 방식 중 하나이다. 학습 과정에서 입력 데이터의 선택된 일부 영역을 가리고, 신경망은 나머지 문맥(Context)을 활용하여 누락된 정보를 예측하거나 재구성(Reconstruction)한다. 성공적인 예측(Prediction)을 위해서는 모델이 관측 가능한 요소 사이의 관계를 포착해야 하며, 이를 통해 개별 입력 특성(Isolated Input Characteristic)을 넘어서는 문맥적 표현(Contextual Representation)의 형성이 촉진된다.

자연어 처리(Natural Language Processing, NLP)에서 마스킹 언어 모델링(Masked Language Modeling, MLM)은 BERT와 같은 시스템이 단어와 토큰(Token) 사이의 문맥적 관계(Contextual Relationship)를 학습할 수 있도록 한다. 자기회귀 언어 모델링(Autoregressive Language Modeling)은 이전 시퀀스(Preceding Sequence)로부터 후속 토큰(Subsequent Token)을 예측함으로써 또 다른 자기지도 학습 메커니즘을 제공한다. 두 접근 방식 모두 언어에 내재된 구조를 활용하여 수작업으로 레이블이 지정된 사례 없이 언어적 표현(Linguistic Representation), 의미적 연관성(Semantic Association), 통계적 지식(Statistical Knowledge)을 획득한다.

자기지도 학습은 신경망이 대규모 비레이블 이미지(Unlabeled Image) 집합으로부터 시각적 표현(Visual Representation)을 획득할 수 있도록 함으로써 컴퓨터 비전(Computer Vision) 분야에도 혁신적인 변화를 가져왔다. 마스킹 오토인코더(Masked Autoencoder, MAE)는 가려진 이미지 패치(Image Patch)를 재구성하며, 대조 학습(Contrastive Learning)과 자기 증류(Self-Distillation) 방법은 변환된 관측 데이터 사이의 관계를 형성한다. 이러한 접근 방식은 객체 인식(Object Recognition), 분할(Segmentation), 이미지 검색(Image Retrieval) 및 기타 후속 작업(Downstream Task)을 지원할 수 있는 시각적 특징(Visual Feature)의 발견을 촉진한다.

대조 학습(Contrastive Learning)은 자기지도 학습을 구성하는 주요 방법론 중 하나이다. SimCLR과 MoCo와 같은 프레임워크(Framework)는 관측 데이터 사이의 양성 관계(Positive Relationship)와 음성 관계(Negative Relationship)를 구성하여 임베딩 공간(Embedding Space)을 조직화한다. 관련된 표현 사이의 일관성을 촉진하는 동시에 경쟁 사례(Competing Example)를 구별함으로써 대조 학습 방법은 전이 가능한 특징(Transferable Feature)을 학습할 수 있다. 이러한 방법의 효과성은 구성된 관계가 원래 데이터에 내재된 의미 있는 속성(Meaningful Property)을 얼마나 충실하게 반영하는지에 따라 달라진다.

자기 증류(Self-Distillation) 접근 방식은 명시적인 음성 사례(Explicit Negative Example) 없이 표현을 학습하기 위한 대안적인 메커니즘을 제공한다. BYOL(Bootstrap Your Own Latent)과 DINO(Self-Distillation with No Labels)와 같은 아키텍처(Architecture)는 학생 신경망(Student Network)과 교사 신경망(Teacher Network) 사이의 상호작용을 활용하여 동일한 관측 데이터의 서로 다른 뷰(View) 사이에서 일관성을 형성한다. 교사 표현(Teacher Representation)은 자동으로 생성된 학습 목표를 제공하며, 아키텍처 및 최적화 메커니즘(Optimization Mechanism)은 자명한 해(Trivial Solution)의 발생을 방지하고 유용한 정보를 포함하는 특징(Informative Feature)의 형성을 촉진한다.

시간적 예측(Temporal Prediction)은 자기지도 학습을 비디오, 오디오, 센서 측정 데이터(Sensor Measurement), 환경 관측 데이터(Environmental Observation)를 포함하는 순차적 정보(Sequential Information)로 확장한다. 미래 관측 데이터(Future Observation) 또는 해당 데이터의 잠재 표현(Latent Representation)을 예측함으로써 신경망은 시간적 의존성(Temporal Dependency)과 반복적인 패턴(Recurring Pattern)을 학습할 수 있다. 이러한 표현은 관측 데이터가 지속적으로 변화하는 동적 환경(Dynamic Environment)에서 월드 모델링(World Modeling), 행동 예측(Behavioral Prediction), 움직임 분석(Motion Analysis), 의사결정(Decision-Making)을 수행하는 데 특히 유용하다.

멀티모달 자기지도 학습(Multimodal Self-Supervised Learning)은 서로 다른 정보 양식(Information Modality) 사이의 관계를 활용하여 지도 신호를 구성한다. 서로 대응하는 이미지, 텍스트 설명(Text Description), 오디오 기록(Audio Recording), 동기화된 센서 관측 데이터(Synchronized Sensor Observation)는 공통된 사건이나 객체에 대한 상호 보완적 정보(Complementary Information)를 제공할 수 있다. 이러한 관계로부터 학습함으로써 인공지능 시스템은 교차 모달 검색(Cross-Modal Retrieval), 인식(Recognition), 정보 통합(Information Integration)을 지원하는 정렬된 표현(Aligned Representation)을 개발할 수 있다.

로보틱스(Robotics)와 체화 인공지능(Embodied Artificial Intelligence)에서 자기지도 학습은 시스템이 물리적 환경(Physical Environment)과의 상호작용(Interaction)을 통해 지식을 획득할 수 있도록 한다. 카메라 관측 데이터(Camera Observation), 고유수용감각 측정 데이터(Proprioceptive Measurement), 로봇 행동(Robot Action), 그에 따른 환경 변화(Environmental Change)는 자연적으로 발생하는 학습 신호(Learning Signal)를 제공한다. 이러한 신호는 공간적 이해(Spatial Understanding), 객체 조작(Object Manipulation), 내비게이션(Navigation), 상태 추정(State Estimation), 예측 제어(Predictive Control)를 위한 표현의 개발을 지원할 수 있다.

사전학습(Pretraining)과 후속 작업 적응(Downstream Adaptation)은 자기지도 학습의 핵심적인 운영 프레임워크(Operational Framework)를 구성한다. 신경망은 먼저 대규모 비레이블 데이터세트(Unlabeled Dataset)로부터 범용 표현(General-Purpose Representation)을 획득한 후, 미세조정(Fine-Tuning), 선형 탐색 평가(Linear Probing) 또는 기타 전이 학습(Transfer Learning) 기법을 통해 특화된 작업(Specialized Task)에 적응한다. 이러한 표현 획득(Representation Acquisition)과 작업 특화(Task Specialization) 사이의 분리는 데이터 효율성(Data Efficiency)을 향상시키고 대규모 작업별 주석(Task-Specific Annotation)에 대한 필요성을 감소시킬 수 있다.

자기지도 학습은 다양한 장점에도 불구하고 계산 요구사항(Computational Requirement), 데이터 품질(Data Quality), 목적함수 선택(Objective Selection), 표현 편향(Representational Bias)과 관련된 과제에 직면한다. 자동으로 생성된 지도 신호는 신경망이 의미 있는 구조 대신 피상적인 상관관계(Superficial Correlation)를 학습하도록 유도할 수 있다. 따라서 평가(Evaluation) 과정에서는 사전학습 손실(Pretraining Loss)에만 의존하지 않고, 후속 작업 성능(Downstream Performance), 샘플 효율성(Sample Efficiency), 강건성(Robustness), 데이터 분포 변화(Distribution Shift)에 대한 일반화(Generalization) 능력을 고려해야 한다.

표현 학습(Representation Learning)의 광범위한 프레임워크에서 자기지도 학습은 임베딩(Embedding), 오토인코더(Autoencoder), 대조 학습(Contrastive Learning), 잠재 공간(Latent Space), 기반 표현(Foundation Representation)을 연결한다. 대규모 비레이블 정보를 활용할 수 있는 능력은 현대적인 기반 모델(Foundation Model)을 구성하는 핵심 메커니즘으로 발전하였다. 자연적으로 발생하는 데이터 관계(Data Relationship)를 학습 신호로 변환함으로써 자기지도 학습은 더욱 높은 적응 능력을 갖춘 인공지능 시스템(Adaptable Artificial Intelligence System)의 발전을 지원한다.

## 19.04 Latent Spaces

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

잠재 공간(Latent Space)은 복잡한 관측 데이터(Observation)를 내재된 특성과 관계를 포착하는 수치적 구조(Numerical Structure)로 인코딩하는 추상적인 수학적 표현(Abstract Mathematical Representation)이다. 정보를 원래의 관측 가능한 속성(Observable Property)만으로 표현하는 대신, 잠재 공간은 학습된 내부 변수(Learned Internal Variable)를 통해 데이터를 기술한다. 이러한 표현은 인공지능(Artificial Intelligence)에서 추상화(Abstraction), 일반화(Generalization), 지식 획득(Knowledge Acquisition)을 위한 핵심적인 메커니즘을 구성한다.

잠재 변수(Latent Variable)의 개념은 관측 가능한 현상(Observable Phenomenon)에 영향을 미치는 특정 요인을 직접 측정할 수 없는 통계적 모델링(Statistical Modeling)에서 유래하였다. 표현 학습(Representation Learning)에서 신경망(Neural Network)은 계산적 최적화(Computational Optimization)를 통해 이러한 숨겨진 요인(Hidden Factor)을 발견하고자 한다. 잠재 공간은 이러한 요인들을 집합적으로 표현할 수 있는 수학적 환경(Mathematical Environment)을 제공하여 복잡한 관측 데이터가 학습된 통계적 관계(Statistical Relationship)에 따라 구성될 수 있도록 한다.

잠재 공간은 고차원 관측 데이터(High-Dimensional Observation)에 포함된 핵심 정보를 포착하기 위해 저차원 표현(Low-Dimensional Representation)을 빈번하게 활용한다. 예를 들어, 수백만 개의 픽셀 값(Pixel Value)을 포함하는 이미지는 압축된 수치 벡터(Compact Numerical Vector)로 변환될 수 있다. 이러한 변환(Transformation)은 중요한 특성을 보존하면서 계산 복잡도(Computational Complexity)를 감소시킬 수 있다. 그러나 잠재 표현(Latent Representation)이 반드시 원래의 입력 데이터보다 낮은 차원성을 가지는 것은 아니다.

잠재 공간의 기하학적 구조(Geometric Structure)는 표현된 관측 데이터 사이의 관계가 어떻게 구성되는지를 결정한다. 유사한 관측 데이터는 서로 인접한 영역에 위치할 수 있으며, 상당히 다른 관측 데이터는 서로 분리될 수 있다. 공간 내의 거리(Distance), 방향(Direction), 군집(Cluster), 궤적(Trajectory)은 학습된 관계(Learned Relationship)를 반영할 수 있다. 그러나 이러한 기하학적 속성(Geometric Property)의 의미적 중요성(Semantic Significance)은 아키텍처(Architecture), 학습 데이터(Training Data), 최적화 목적함수(Optimization Objective)에 따라 달라진다.

다양체 가설(Manifold Hypothesis)은 잠재 공간을 이해하기 위한 중요한 이론적 관점(Theoretical Perspective)을 제공한다. 이 가설은 다양한 형태의 고차원 실제 세계 데이터(High-Dimensional Real-World Data)가 상대적으로 훨씬 낮은 내재적 차원성(Intrinsic Dimensionality)을 가진 구조 주변에 집중되어 있다고 제안한다. 표현 학습은 이러한 구조를 발견하고 근사(Approximation)함으로써 인공지능 시스템이 원래 관측 데이터의 모든 차원을 명시적으로 모델링하지 않고도 의미 있는 변화(Meaningful Variation)를 포착할 수 있도록 한다.

오토인코더(Autoencoder)는 재구성 기반 학습(Reconstruction-Based Learning)을 통해 잠재 공간을 구축하기 위한 핵심적인 메커니즘을 제공한다. 인코더(Encoder)는 관측 데이터를 잠재 표현으로 변환하며, 디코더(Decoder)는 이러한 표현으로부터 원래의 정보를 재구성(Reconstruction)한다. 정보 용량(Information Capacity)에 적절한 제약조건(Constraint)을 도입함으로써 오토인코더는 핵심적인 특성을 보존하는 동시에 중복 정보(Redundant Information)를 잠재적으로 감소시키는 재사용 가능한 구조(Reusable Structure)의 발견을 촉진한다.

변분 오토인코더(Variational Autoencoder, VAE)는 관측 데이터를 결정론적 벡터(Deterministic Vector)만으로 표현하는 대신 확률 분포(Probability Distribution)를 통해 표현함으로써 잠재 공간에 확률적 구성(Probabilistic Organization)을 도입한다. 정규화(Regularization)는 이러한 분포가 사전에 정의된 사전 분포(Prior Distribution)와 일관성을 유지하도록 유도한다. 이러한 확률적 구조(Probabilistic Structure)는 잠재 공간 샘플링(Latent Sampling), 보간(Interpolation), 생성 모델링(Generative Modeling)을 용이하게 하지만, 확률적 제약조건(Probabilistic Constraint)만으로 의미 있는 공간 구성이 자동으로 보장되는 것은 아니다.

잠재 공간 보간(Latent Space Interpolation)은 기존에 인코딩된 관측 데이터 사이의 중간 표현(Intermediate Representation)을 구성하는 과정이다. 표현 공간(Representation Space)이 적절하게 구성되어 있다면 중간 지점(Intermediate Point)을 디코딩(Decoding)하여 관측 가능한 특성 사이의 점진적인 전이(Gradual Transition)를 생성할 수 있다. 이러한 능력은 이미지 생성(Image Generation), 설계 탐색(Design Exploration), 동작 합성(Motion Synthesis) 및 학습된 정보의 서로 다른 구성 사이에서 연속적인 변환(Continuous Transformation)이 요구되는 다양한 응용 분야를 지원한다.

분리된 표현(Disentangled Representation)은 서로 구별되는 내재적 요인(Underlying Factor)이 독립적으로 표현되거나 통계적 의존성(Statistical Dependence)이 감소된 형태로 표현될 수 있도록 잠재 공간을 구성하고자 한다. 시각적 응용 분야(Visual Application)에서 이러한 요인에는 객체 방향(Object Orientation), 형태(Shape), 색상(Color), 조명(Illumination), 공간적 위치(Spatial Position) 등이 포함될 수 있다. 관측 데이터만으로는 고유한 내재적 생성 요인(Underlying Generative Factor)을 식별하기 위한 충분한 근거를 제공하지 못할 수 있으므로, 의미 있는 표현 분리(Disentanglement)를 달성하는 것은 여전히 어려운 과제이다.

대조 학습(Contrastive Learning)은 관련된 관측 데이터가 유사한 표현을 획득하도록 유도하는 동시에 경쟁 사례(Competing Example)를 구별함으로써 잠재 공간 구성(Latent Space Organization)에 기여한다. 자기지도 학습(Self-Supervised Learning)은 예측 목적함수(Predictive Objective), 마스킹 모델링(Masked Modeling), 일관성 기반 학습(Consistency-Based Training)을 통해 이러한 과정을 더욱 확장한다. 이러한 메커니즘은 잠재 공간이 직접적인 재구성만을 활용하는 것보다 후속 응용 분야(Downstream Application)에 더욱 유용할 수 있는 관계를 포착하도록 한다.

생성형 인공지능(Generative Artificial Intelligence)은 계산 효율성(Computational Efficiency)과 표현 유연성(Representational Flexibility)을 향상시키기 위해 잠재 공간을 점차 적극적으로 활용하고 있다. 잠재 확산 모델(Latent Diffusion Model)은 고차원 관측 데이터를 직접 처리하는 대신 압축된 표현 공간(Compressed Representation Space) 내에서 반복적인 잡음 제거(Iterative Denoising)를 수행한다. 이후 디코더는 생성된 잠재 표현을 관측 가능한 정보(Observable Information)로 변환하여 복잡한 시각적 콘텐츠(Visual Content)와 기타 멀티모달 콘텐츠(Multimodal Content)를 효율적으로 합성할 수 있도록 한다.

로보틱스(Robotics)와 체화 인공지능(Embodied Artificial Intelligence)에서 잠재 공간은 환경 조건(Environmental Condition), 로봇 구성(Robot Configuration), 센서 관측 데이터(Sensory Observation), 상호작용 동역학(Interaction Dynamics)을 표현할 수 있다. 이질적인 관측 데이터(Heterogeneous Observation)를 압축된 상태 표현(Compact State Representation)으로 변환함으로써 로봇 시스템(Robotic System)은 인식(Perception), 계획(Planning), 제어(Control)를 더욱 효율적으로 수행할 수 있다. 효과적인 표현은 물리적 제약조건(Physical Constraint), 환경 변화(Environmental Change), 운영 안전성(Operational Safety)과 관련된 정보를 보존해야 한다.

잠재 동역학(Latent Dynamics)은 현대적인 월드 모델(World Model)의 핵심 구성 요소를 형성한다. 미래 환경에서 관측 가능한 모든 세부 정보를 예측하는 대신, 월드 모델은 행동(Action)과 환경적 외란(Environmental Disturbance)에 대응하여 내부 상태 표현(Internal State Representation)이 어떻게 변화하는지를 학습할 수 있다. 잠재 공간 내에서 수행되는 예측 모델링(Predictive Modeling)은 불필요한 계산 오버헤드(Computational Overhead)를 감소시키면서 시뮬레이션 경험(Simulated Experience), 궤적 평가(Trajectory Evaluation), 장기 계획(Long-Horizon Planning), 불확실성하의 의사결정(Decision-Making under Uncertainty)을 지원한다.

잠재 공간을 평가(Evaluation)하려면 재구성 정확도(Reconstruction Accuracy)를 측정하거나 시각적 군집(Visual Cluster)을 분석하는 것 이상의 과정이 필요하다. 관련 평가 기준에는 후속 작업 성능(Downstream Task Performance), 정보 보존(Information Preservation), 강건성(Robustness), 전이 가능성(Transferability), 데이터 분포 변화(Distribution Shift)에 대한 민감도(Sensitivity)가 포함된다. 학습된 표현에는 숨겨진 편향(Hidden Bias), 허위 상관관계(Spurious Correlation) 또는 핵심 변수(Critical Variable)에 대한 불충분한 정보가 포함될 수 있다. 따라서 기하학적 근접성(Geometric Proximity)을 인과적 이해(Causal Understanding)나 사실적 정확성(Factual Correctness)의 근거로 해석해서는 안 된다.

표현 학습(Representation Learning)의 광범위한 프레임워크에서 잠재 공간은 임베딩(Embedding), 오토인코더(Autoencoder), 대조 학습(Contrastive Learning), 자기지도 학습(Self-Supervised Learning), 기반 표현(Foundation Representation) 사이의 개념적 연결 관계(Conceptual Connection)를 형성한다. 잠재 공간은 복잡한 정보를 압축(Compression), 구성(Organization), 변환(Transformation), 재사용(Reuse)할 수 있는 계산적 환경(Computational Environment)을 제공한다. 잠재 공간의 지속적인 발전은 인식(Perception), 예측(Prediction), 생성(Generation), 의사결정(Decision-Making)을 통합할 수 있는 적응형 인공지능 시스템(Adaptable Artificial Intelligence System)을 구축하는 데 필수적이다.

## 19.05 Foundation Representations

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

기반 표현(Foundation Representation)은 다양한 데이터세트(Dataset)와 계산 작업(Computational Task)에 걸쳐 재사용 가능한 패턴(Reusable Pattern), 관계(Relationship), 구조(Structure)를 포착하는 광범위하게 적용 가능한 학습된 표현(Learned Representation)이다. 기존의 작업 특화 표현(Task-Specific Representation)과 달리, 기반 표현은 전체 재학습(Complete Retraining)이 아닌 적응(Adaptation)을 통해 다양한 후속 응용 분야(Downstream Application)를 지원하도록 설계된다. 이러한 표현은 표현 학습(Representation Learning)과 현대적인 기반 모델(Foundation Model)을 연결하는 핵심적인 메커니즘을 구성한다.

기반 표현의 등장은 작업 중심 학습(Task-Oriented Learning)에서 범용 표현 획득(General-Purpose Representation Acquisition)으로의 근본적인 전환을 반영한다. 전통적인 기계 학습 시스템(Machine Learning System)은 일반적으로 제한된 응용 영역(Application Domain) 내에서 사전에 정의된 목적함수(Predefined Objective)에 최적화된 특징(Feature)을 개발한다. 반면 기반 표현은 방대하고 다양한 학습 데이터(Training Data)를 활용하여 더욱 광범위한 작업을 지원할 수 있는 전이 가능한 계산 구조(Transferable Computational Structure)를 획득한다.

대규모 사전학습(Large-Scale Pretraining)은 기반 표현을 구축하기 위한 주요 메커니즘을 제공한다. 신경망(Neural Network)은 방대한 텍스트, 이미지, 오디오, 비디오 또는 기타 관측 데이터(Observation)에 노출되며, 예측 목적함수(Predictive Objective), 재구성 목적함수(Reconstructive Objective), 대조 목적함수(Contrastive Objective)를 통해 최적화된다. 이러한 과정을 통해 모델은 서로 다른 정보 영역(Information Domain)에 걸쳐 통계적 규칙성(Statistical Regularity), 문맥적 관계(Contextual Relationship), 반복적으로 나타나는 구조(Recurring Structure)를 포착하는 계층적 표현(Hierarchical Representation)을 획득한다.

자기지도 학습(Self-Supervised Learning)은 신경망이 광범위한 수작업 주석(Manual Annotation) 없이도 방대한 데이터세트를 활용할 수 있도록 하므로 기반 표현의 개발에서 특히 중요한 역할을 수행한다. 마스킹 모델링(Masked Modeling), 자기회귀 예측(Autoregressive Prediction), 대조 학습(Contrastive Learning), 자기 증류(Self-Distillation)는 재사용 가능한 정보(Reusable Information)를 추출하기 위한 상호 보완적인 메커니즘을 제공한다. 이렇게 생성된 표현은 이후 상대적으로 제한된 레이블 데이터(Labeled Data)를 활용하여 특화된 응용 분야(Specialized Application)를 지원할 수 있다.

자연어 처리(Natural Language Processing, NLP)에서 기반 표현은 사전학습 과정에서 획득된 언어적 구조(Linguistic Structure), 문맥적 의존성(Contextual Dependency), 의미적 관계(Semantic Relationship), 통계적 연관성(Statistical Association)을 포착한다. 트랜스포머 기반 언어 모델(Transformer-Based Language Model)은 다수의 계산 계층(Computational Layer)과 어텐션 메커니즘(Attention Mechanism)을 통해 이러한 특성을 구성한다. 내부 표현(Internal Representation)은 텍스트 분류(Text Classification), 번역(Translation), 정보 검색(Information Retrieval), 질의응답(Question Answering), 언어 생성(Language Generation)과 같은 응용 분야를 지원한다.

시각적 기반 표현(Visual Foundation Representation)은 컴퓨터 비전(Computer Vision) 시스템이 다양한 이미지 및 비디오 데이터 집합으로부터 전이 가능한 특징(Transferable Feature)을 획득할 수 있도록 한다. 비전 트랜스포머(Vision Transformer, ViT), DINO, 마스킹 오토인코더(Masked Autoencoder, MAE)와 같은 아키텍처(Architecture)는 범용 시각적 표현(General-Purpose Visual Representation)을 개발하기 위한 다양한 메커니즘을 보여준다. 이러한 학습된 특징(Learned Feature)은 각각의 응용 분야에 대해 독립적인 특징 학습(Feature Learning)을 수행하지 않고도 객체 인식(Object Recognition), 의미론적 분할(Semantic Segmentation), 깊이 추정(Depth Estimation), 시각 정보 검색(Visual Retrieval) 및 기타 작업을 지원할 수 있다.

멀티모달 기반 표현(Multimodal Foundation Representation)은 이질적인 정보 양식(Heterogeneous Information Modality)에 걸쳐 범용 학습(General-Purpose Learning)을 확장한다. 텍스트, 이미지, 오디오, 비디오 및 센서 관측 데이터(Sensor Observation)로부터 도출된 표현을 정렬(Alignment)하거나 통합(Integration)함으로써 인공지능(Artificial Intelligence) 시스템은 서로 다른 형태의 정보 사이에서 관계를 형성할 수 있다. CLIP(Contrastive Language-Image Pretraining)과 같은 아키텍처는 공유 표현 공간(Shared Representation Space)이 교차 모달 검색(Cross-Modal Retrieval), 제로샷 인식(Zero-Shot Recognition), 의미적 연관성(Semantic Association)을 어떻게 지원할 수 있는지를 보여준다.

계층적 구성(Hierarchical Organization)은 기반 표현의 중요한 특성을 나타낸다. 초기 계산 계층(Early Computational Layer)은 상대적으로 국소적인 패턴(Localized Pattern)을 포착할 수 있는 반면, 더욱 깊은 계층(Deeper Layer)은 점차 문맥적이고 추상적인 관계(Abstract Relationship)를 인코딩(Encoding)할 수 있다. 그러나 이러한 발전 과정이 모든 아키텍처와 작업에서 반드시 균일하게 나타나는 것은 아니다. 신경망 전체에 걸쳐 정보가 어떻게 분산(Distribution)되어 있는지를 이해하는 것은 표현 학습 분야에서 여전히 중요한 연구 과제(Research Challenge)로 남아 있다.

전이 학습(Transfer Learning)은 기반 표현이 특화된 작업(Specialized Task)에 적용될 수 있도록 하는 운영 프레임워크(Operational Framework)를 제공한다. 사전학습된 모델(Pretrained Model)은 전체 미세조정(Full Fine-Tuning), 매개변수 효율적 미세조정(Parameter-Efficient Fine-Tuning, PEFT), 선형 탐색 평가(Linear Probing), 작업 특화 예측 헤드(Task-Specific Prediction Head)를 통해 적응할 수 있다. 이러한 접근 방식은 개발자가 이전에 획득된 계산적 지식(Computational Knowledge)을 재사용할 수 있도록 하여 학습 비용(Training Cost), 개발 시간(Development Time), 대규모 응용 분야별 데이터세트(Application-Specific Dataset)에 대한 의존성을 잠재적으로 감소시킨다.

제로샷 학습(Zero-Shot Learning)과 퓨샷 학습(Few-Shot Learning)은 전이 가능한 기반 표현의 실질적인 장점을 보여준다. 제로샷 학습은 모델이 작업 특화 학습 사례(Task-Specific Training Example)를 제공받지 않고도 특정 작업을 수행할 수 있도록 하는 반면, 퓨샷 학습은 제한된 수의 사례만을 요구한다. 이러한 능력은 이전에 획득된 표현(Previously Acquired Representation), 작업 지시사항(Task Instruction), 대상 응용 분야(Target Application)의 특성 사이의 정렬(Alignment)에 따라 달라진다.

로보틱스(Robotics)와 체화 인공지능(Embodied Artificial Intelligence)에서 기반 표현은 시각적 관측 데이터(Visual Observation), 고유수용감각 측정 데이터(Proprioceptive Measurement), 언어적 지시사항(Linguistic Instruction), 로봇 행동(Robot Action), 환경 상태(Environmental State)를 통합할 수 있다. 이러한 표현은 내비게이션(Navigation), 조작(Manipulation), 환경 인식(Environmental Recognition), 물리적 상호작용(Physical Interaction)을 위한 재사용 가능한 계산 구조를 제공할 수 있다. 그 효과성(Effectiveness)은 기하학적 구조(Geometry), 동역학(Dynamics), 물리적 제약조건(Physical Constraint), 운영 안전성(Operational Safety)과 관련된 정보를 보존하는 능력에 따라 달라진다.

기반 표현은 환경 상태와 해당 상태 사이의 관계에 대한 재사용 가능한 내부 기술(Internal Description)을 제공함으로써 월드 모델(World Model)의 개발에도 기여한다. 예측 아키텍처(Predictive Architecture)는 이러한 표현이 행동(Action)과 외부 외란(External Disturbance)에 대응하여 시간의 흐름에 따라 어떻게 변화하는지를 학습할 수 있다. 이러한 접근 방식은 물리적 환경(Physical Environment)에서 관측 가능한 모든 세부 정보를 반드시 재구성하지 않고도 잠재 동역학 모델링(Latent Dynamics Modeling), 시뮬레이션 경험(Simulated Experience), 계획(Planning), 의사결정(Decision-Making)을 지원한다.

기반 표현의 확장성(Scalability)은 모델 용량(Model Capacity), 학습 데이터 다양성(Training Data Diversity), 계산 자원(Computational Resource), 최적화 목적함수(Optimization Objective) 사이의 상호작용에 따라 달라진다. 모델 크기(Model Size)나 학습 규모(Training Volume)를 증가시키면 표현 품질(Representational Quality)이 향상될 수 있지만, 규모 확장(Scaling)만으로 신뢰할 수 있는 일반화(Reliable Generalization)가 보장되는 것은 아니다. 데이터 포괄성(Data Coverage), 정보 품질(Information Quality), 아키텍처의 귀납적 편향(Architectural Inductive Bias), 학습 목적함수의 적합성(Suitability of Learning Objective)은 표현의 효과성(Representational Effectiveness)을 결정하는 핵심 요인으로 남아 있다.

기반 표현을 평가(Evaluation)하려면 다양한 후속 작업(Downstream Task), 응용 영역(Application Domain), 환경 조건(Environmental Condition)에 걸친 체계적인 평가(Systematic Assessment)가 필요하다. 주요 평가 기준에는 전이 가능성(Transferability), 샘플 효율성(Sample Efficiency), 강건성(Robustness), 정보 보존(Information Preservation), 계산 효율성(Computational Efficiency)이 포함된다. 학습된 표현에는 편향(Bias), 허위 상관관계(Spurious Correlation), 불완전한 지식(Incomplete Knowledge)이 포함될 수 있으므로, 안전이 중요한 환경(Safety-Critical Environment)이나 운영상 민감한 환경(Operationally Sensitive Environment)에 배포(Deployment)하기 전에 응용 분야별 검증(Application-Specific Validation)을 수행하는 것이 필수적이다.

표현 학습(Representation Learning)의 광범위한 프레임워크에서 기반 표현은 임베딩(Embedding), 오토인코더(Autoencoder), 대조 학습(Contrastive Learning), 자기지도 학습(Self-Supervised Learning), 잠재 공간 모델링(Latent Space Modeling)을 통해 확립된 원리들을 통합한다. 기반 표현은 기반 모델 패러다임(Foundation Model Paradigm)으로 발전하기 위한 개념적 및 계산적 연결고리(Conceptual and Computational Bridge)를 형성한다. 기반 표현의 지속적인 발전은 제한적으로 특화된 인공지능(Narrowly Specialized Artificial Intelligence)에서 점차 재사용 가능하고(Reusable), 멀티모달적이며(Multimodal), 적응 가능한(Adaptable) 지능형 시스템(Intelligent System)으로의 전환을 지원한다.
