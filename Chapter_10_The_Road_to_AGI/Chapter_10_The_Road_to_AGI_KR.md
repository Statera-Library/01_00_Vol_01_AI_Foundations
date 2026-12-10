**Volume 00.01. AI Foundations**

# 10. The Road to AGI

## 10.00 Current AI Limitations

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

인공지능(Artificial Intelligence, AI)은 패턴 인식(Pattern Recognition), 자연어 처리(Natural Language Processing), 컴퓨터 비전(Computer Vision), 자동화된 의사결정(Automated Decision-Making) 분야에서 놀라운 발전을 이루었다. 현대의 인공지능 시스템은 정교한 콘텐츠를 생성하고, 복잡한 수학적 문제를 해결하며, 특정 전문 작업에서 인간과 동등하거나 인간을 능가하는 성능을 발휘할 수 있다. 그러나 이러한 성과가 반드시 범용 인공지능(Artificial General Intelligence, AGI)을 의미하는 것은 아니다. 범용 인공지능은 다양한 환경에서 유연하고 신뢰할 수 있으며 전이 가능한 지능(Transferable Intelligence)을 요구한다.

현재 인공지능의 근본적인 한계 중 하나는 통계적 학습(Statistical Learning)에 대한 의존성이다. 대부분의 현대 인공지능 시스템은 대규모 데이터세트(Dataset)에서 패턴과 관계를 식별함으로써 지식을 획득한다. 통계적 표현(Statistical Representation)은 강력한 예측 능력을 제공하지만, 인과적 이해(Causal Understanding)나 논리적으로 일관된 추론(Logically Consistent Reasoning)을 자동으로 보장하지는 않는다. 시스템은 특정 답변이 왜 정확한지에 대한 신뢰할 수 있는 내부 설명(Internal Explanation)을 갖추지 않고도 정확한 답변을 생성할 수 있다.

일반화(Generalization)는 인공지능 분야에서 여전히 중요한 해결 과제로 남아 있다. 기계학습 모델(Machine Learning Model)은 일반적으로 운영 조건이 학습 환경과 유사할 때 우수한 성능을 발휘한다. 그러나 익숙하지 않은 상황, 데이터 분포 변화(Distribution Shift), 이전에 경험하지 못한 정보의 조합은 성능을 크게 저하시킬 수 있다. 범용 인공지능은 더욱 강건한 일반화(Robust Generalization) 능력을 필요로 하며, 이를 통해 특정 영역에서 획득한 지식을 완전히 다른 문제에 효과적으로 전이할 수 있어야 한다.

대규모 언어 모델(Large Language Model, LLM)은 뛰어난 언어적 역량(Linguistic Competence)을 보여주지만, 여전히 환각 현상(Hallucination)에 취약하다. 이러한 시스템은 설득력 있는 의사소통 방식을 유지하면서도 잘못된 사실, 존재하지 않는 참고문헌, 논리적으로 일관되지 않은 설명을 생성할 수 있다. 언어적 유창성(Linguistic Fluency)이 사실적 정확성(Factual Accuracy)을 보장하지 않기 때문에, 신뢰할 수 있는 지능을 구현하려면 증거 검증(Evidence Verification), 불확실성 추정(Uncertainty Estimation), 잘못된 결론의 체계적인 수정(Systematic Correction)을 위한 메커니즘이 필요하다.

현재 인공지능 시스템은 인과 추론(Causal Reasoning)에서도 한계를 나타낸다. 통계적 상관관계(Statistical Correlation)는 관측값 사이의 관계를 설명하지만, 이러한 관계를 발생시키는 근본적인 메커니즘(Underlying Mechanism)을 반드시 설명하는 것은 아니다. 인과관계(Causality)를 이해하려면 원인과 결과를 구분하고, 개입(Intervention)의 영향을 평가하며, 반사실적 결과(Counterfactual Outcome)를 예측할 수 있어야 한다. 이러한 능력은 과학적 발견(Scientific Discovery), 산업 자동화(Industrial Automation), 의료(Healthcare), 자율 로봇공학(Autonomous Robotics) 분야에서 특히 중요하다.

또 다른 핵심적인 한계는 추론의 일관성(Reasoning Consistency)과 관련된다. 고도화된 인공지능 모델은 어려운 문제를 해결할 수 있지만, 때로는 유사한 논리적 원리를 요구하는 더 간단한 작업에서 실패하기도 한다. 표현 방식(Wording), 문맥(Context), 문제 표현(Problem Representation)의 작은 변화가 상당히 다른 결과를 초래할 수 있다. 이러한 불일치(Inconsistency)는 높은 평균 성능(Average Performance)이 다양한 상황과 운영 조건에서 신뢰할 수 있는 추론 능력을 반드시 보장하지는 않는다는 사실을 보여준다.

장기 계획(Long-Horizon Planning)은 현대 인공지능 시스템에 또 다른 어려움을 제시한다. 인공지능 모델은 구조화된 계획(Structured Plan)을 생성하고 일련의 행동 순서(Action Sequence)를 제안할 수 있지만, 장시간의 실행 과정에서 일관성을 유지하는 것은 여전히 어렵다. 중간 단계에서 발생한 오류는 누적되어 최종 결과의 신뢰성을 저하시킬 수 있다. 효과적인 범용 지능을 구현하려면 지속적인 모니터링(Continuous Monitoring), 동적 재계획(Dynamic Replanning), 제약조건 관리(Constraint Management), 예상하지 못한 사건으로부터의 복구(Recovery) 능력이 필요하다.

기억(Memory)은 또 다른 주요 아키텍처적 한계(Architectural Limitation)를 나타낸다. 기존의 인공신경망(Artificial Neural Network)은 획득한 지식을 주로 모델 매개변수(Model Parameter)에 인코딩하는 반면, 언어 모델은 문맥 창(Context Window)과 외부 검색 메커니즘(External Retrieval Mechanism)에 크게 의존한다. 이러한 접근 방식은 지속적이고 체계적이며 계속 발전하는 기억을 자동으로 제공하지 않는다. 범용 지능은 작업 기억(Working Memory), 일화 기억(Episodic Memory), 의미 기억(Semantic Memory), 절차적 지식(Procedural Knowledge) 사이의 효과적인 조정을 필요로 한다.

현재 인공지능 시스템은 세계에 대한 다양한 수준의 암묵적 지식(Implicit Knowledge)을 보유하고 있지만, 내부 표현(Internal Representation)은 종종 불완전하거나 일관되지 않다. 포괄적인 세계 모델(World Model)은 환경 상태(Environmental State), 객체 간 관계(Object Relationship), 물리적 제약조건(Physical Constraint), 미래에 발생할 수 있는 변화를 표현할 수 있어야 한다. 신뢰할 수 있는 세계 모델링(World Modeling)이 없다면 지능형 시스템은 행동의 결과를 예측하고, 대안적 행동(Alternative Action)을 평가하며, 변화하는 환경 조건에서 효과적으로 작동하는 데 어려움을 겪을 수 있다.

자율 에이전트(Autonomous Agent)는 도구 활용(Tool Utilization), 작업 분해(Task Decomposition), 환경 상호작용(Environmental Interaction), 자동화된 실행(Automated Execution)을 통해 인공지능의 역량을 확장한다. 그럼에도 불구하고 자율성(Autonomy)은 추론 오류(Reasoning Error), 불완전한 정보(Incomplete Information), 신뢰할 수 없는 피드백(Unreliable Feedback), 제한적인 자기 모니터링(Self-Monitoring)에 의해 제약된다. 신뢰성의 개선 없이 운영 독립성(Operational Independence)만 증가시키면 오류가 증폭될 수 있다. 따라서 강건한 자율성(Robust Autonomy)을 구현하려면 검증 메커니즘(Verification Mechanism), 안전 제약조건(Safety Constraint), 효과적인 인간 감독(Human Oversight)이 필요하다.

체화 지능(Embodied Intelligence)은 순수한 디지털 환경(Digital Environment)에서는 드러나지 않을 수 있는 한계를 노출한다. 물리적 시스템(Physical System)은 불확실성과 환경적 외란(Environmental Disturbance)에 대응하면서 인지(Perception), 이동(Motion), 조작(Manipulation), 공간 추론(Spatial Reasoning), 실시간 제어(Real-Time Control)를 통합해야 한다. 텍스트나 이미지에서 획득한 지식만으로는 물리적 상호작용(Physical Interaction)을 완전히 대체할 수 없다. 체화 인공지능(Embodied AI)은 추상적 표현(Abstract Representation), 감각 관측(Sensory Observation), 측정 가능한 물리적 결과(Physical Consequence) 사이의 신뢰할 수 있는 연결 관계를 구축해야 한다.

지속 학습(Continual Learning)은 또 다른 미해결 과제이다. 많은 인공지능 모델은 배포(Deployment) 이전에 광범위한 학습을 수행하지만, 추가적인 학습 절차(Training Procedure) 없이 새로운 경험을 자체 모델 매개변수에 독립적으로 반영하지 못한다. 기존 지식을 갱신하는 과정에서는 이전에 획득한 능력이 저하되는 파국적 망각(Catastrophic Forgetting)이 발생할 수도 있다. 범용 지능은 기존에 확립된 지식을 보존하면서 새로운 정보와 경험을 통합할 수 있는 통제된 적응(Controlled Adaptation) 능력을 필요로 한다.

연산 효율성(Computational Efficiency)은 현대 인공지능에 실질적인 제약조건을 부과한다. 대규모 모델(Large-Scale Model)은 상당한 연산 자원(Computing Resource), 메모리 용량(Memory Capacity), 전기 에너지(Electrical Energy), 전문화된 인프라(Specialized Infrastructure)를 필요로 하는 경우가 많다. 모델 규모(Model Scale)의 증가는 다양한 역량을 향상시킬 수 있지만, 규모 확장(Scaling)만으로 범용 지능을 보장할 수는 없다. 미래의 인공지능 시스템은 연산 복잡도(Computational Complexity), 추론 깊이(Reasoning Depth), 응답 지연시간(Response Latency), 에너지 소비(Energy Consumption), 운영 신뢰성(Operational Reliability) 사이의 균형을 확보해야 한다.

평가(Evaluation)와 안전성(Safety)은 범용 인공지능으로 발전하는 과정에서 여전히 핵심적인 과제로 남아 있다. 기존의 벤치마크(Benchmark)는 사전에 정의된 작업의 성능을 측정하지만, 적응성(Adaptability), 장기 신뢰성(Long-Term Reliability), 불확실성 인식(Uncertainty Awareness), 익숙하지 않은 환경에서의 행동 특성을 충분히 평가하지 못할 수 있다. 더욱 포괄적인 평가 프레임워크(Evaluation Framework)는 지능형 시스템이 인간의 안전을 저해하지 않으면서 불완전한 정보, 상충하는 목표(Conflicting Objective), 예상하지 못한 장애(Unexpected Failure), 변화하는 운영 제약조건(Operational Constraint)에 어떻게 대응하는지를 검증해야 한다.

현재 인공지능의 한계를 극복하기 위해서는 기존 신경망 아키텍처(Neural Architecture)를 확장하는 것 이상의 접근 방식이 필요하다. 범용 인공지능을 향한 발전은 고급 추론(Advanced Reasoning), 계층적 계획(Hierarchical Planning), 영속적 기억(Persistent Memory), 세계 모델(World Model), 자율 에이전트(Autonomous Agent), 체화 지능(Embodied Intelligence), 통제된 자기 개선(Controlled Self-Improvement)의 통합을 포함할 가능성이 높다. 이러한 역량은 신뢰할 수 있는 지능형 아키텍처(Intelligent Architecture)의 상호 조정된 구성요소로 작동해야 하며, 개별 작업에 대한 수행 능력(Isolated Task Competence)을 적응 가능하고 검증 가능한 범용 지능(Adaptable and Verifiable General Intelligence)으로 발전시켜야 한다.

## 10.01 Reasoning and Planning

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

추론(Reasoning)과 계획(Planning)은 범용 인공지능(Artificial General Intelligence, AGI)의 개발에 필요한 근본적인 역량이다. 기존의 인공지능 시스템은 패턴 인식(Pattern Recognition)과 통계적 예측(Statistical Prediction)에서 뛰어난 성능을 발휘하지만, 범용 지능(General Intelligence)은 결론을 도출하고, 대안을 평가하며, 목표를 설정하고, 행동을 체계적으로 구성하는 능력을 필요로 한다. 이러한 역량은 지능형 시스템(Intelligent System)이 사전에 정의된 운영 시나리오(Operational Scenario)를 넘어 복잡한 문제를 해결할 수 있도록 한다.

추론(Reasoning)은 지능형 시스템이 이용 가능한 정보를 의미 있는 결론으로 변환하는 인지 과정(Cognitive Process)이다. 추론에는 관계 식별(Relationship Identification), 논리적 원리(Logical Principle)의 적용, 증거 평가(Evidence Evaluation), 불일치 해결(Inconsistency Resolution)이 포함된다. 단순한 패턴 매칭(Pattern Matching)과 달리, 추론은 특정 문맥(Context)에서 결론이 타당한지, 개연성이 있는지 또는 적절한지를 판단하기 위해 지식(Knowledge)과 표현(Representation)을 체계적으로 조작하는 과정을 필요로 한다.

연역적 추론(Deductive Reasoning)은 확립된 전제(Premise)와 규칙(Rule)으로부터 논리적으로 필연적인 결론을 도출한다. 귀납적 추론(Inductive Reasoning)은 구체적인 관측(Observation)으로부터 일반적인 원리를 식별하며, 귀추적 추론(Abductive Reasoning)은 불완전한 증거(Incomplete Evidence)에 대한 개연성 있는 설명을 도출한다. 범용 인공지능 시스템은 확립된 지식, 불확실한 관측(Uncertain Observation), 익숙하지 않은 상황, 불완전한 정보(Incomplete Information)가 포함된 문제를 해결하기 위해 이러한 상호 보완적인 추론 메커니즘(Reasoning Mechanism)을 조정하고 통합해야 한다.

인과 추론(Causal Reasoning)은 관측된 사건을 발생시키는 메커니즘(Mechanism)을 분석함으로써 지능을 통계적 연관성(Statistical Association) 이상의 수준으로 확장한다. 지능형 시스템은 상관관계(Correlation)와 인과관계(Causation)를 구분하고, 개입(Intervention)의 결과를 예측하며, 반사실적 시나리오(Counterfactual Scenario)를 평가할 수 있어야 한다. 이러한 역량은 의사결정(Decision-Making)이 환경을 변화시키는 상황에서 특히 중요하다. 성공적인 행동을 수행하려면 서로 다른 개입이 미래 상태(Future State)에 어떠한 영향을 미치는지 이해해야 하기 때문이다.

현대의 대규모 언어 모델(Large Language Model, LLM)은 학습된 표현(Learned Representation)과 문맥적 추론(Contextual Inference)을 통해 상당한 추론 능력을 보여준다. 사고의 연쇄 추론(Chain-of-Thought Reasoning), 추론 시점 연산(Inference-Time Computation), 구조화된 문제 분해(Structured Problem Decomposition)와 같은 기술은 복잡한 작업의 수행 성능을 향상시킬 수 있다. 그러나 생성된 추론 시퀀스(Reasoning Sequence)에는 발견하기 어려운 오류나 근거가 부족한 가정(Unsupported Assumption)이 포함될 수 있으므로, 언어적 일관성(Linguistic Coherence)에만 의존하지 않고 독립적인 검증(Independent Verification)을 수행해야 한다.

기호적 추론(Symbolic Reasoning)은 명시적 규칙(Explicit Rule), 논리적 표현(Logical Expression), 구조화된 관계(Structured Relationship)를 통해 지식을 표현하는 상호 보완적인 접근 방식을 제공한다. 순수한 신경망 기반 접근 방식(Neural Approach)과 달리, 기호적 시스템(Symbolic System)은 정의된 가정하에서 형식적 검증(Formal Verification)과 투명한 추론(Transparent Inference)을 지원할 수 있다. 신경-기호 아키텍처(Neuro-Symbolic Architecture)는 신경망 학습(Neural Learning)과 기호 조작(Symbolic Manipulation)을 통합하여 유연한 패턴 인식과 더욱 체계적인 추론 및 제약조건 적용(Constraint Enforcement)을 결합하고자 한다.

계획(Planning)은 목표(Objective)를 원하는 결과를 달성하기 위한 체계적인 행동 시퀀스(Action Sequence)로 변환하는 과정이다. 계획 시스템(Planning System)은 현재 상태(Current State)를 표현하고, 가능한 행동을 식별하며, 행동의 결과를 추정하고, 목표에 도달하기 위한 적절한 경로(Path)를 결정해야 한다. 효과적인 계획을 수립하기 위해서는 자원 가용성(Resource Availability), 시간적 의존성(Temporal Dependency), 환경적 제약조건(Environmental Constraint), 운영 불확실성(Operational Uncertainty), 대안적 전략(Alternative Strategy)에 수반되는 잠재적 위험(Potential Risk)도 고려해야 한다.

고전적 계획 알고리즘(Classical Planning Algorithm)은 일반적으로 명시적으로 정의된 상태 공간(State Space)과 행동 모델(Action Model) 내에서 작동한다. A\\\* 알고리즘(A\\\* Algorithm), 휴리스틱 탐색(Heuristic Search), 제약조건 기반 최적화(Constraint-Based Optimization)와 같은 탐색 알고리즘(Search Algorithm)은 상태 사이에서 발생할 수 있는 전이(Transition)를 평가한다. 이러한 방법은 명확하게 정의된 조건에서 신뢰할 수 있는 해결책을 제공할 수 있지만, 상태와 행동의 수 및 환경 변수(Environmental Variable)가 증가함에 따라 연산 복잡도(Computational Complexity)가 크게 증가한다.

계층적 계획(Hierarchical Planning)은 복잡한 목표를 점진적으로 더 작고 관리하기 쉬운 하위 작업(Subtask)으로 분해함으로써 문제를 해결한다. 상위 수준 계획(High-Level Planning)은 전략적 목표(Strategic Objective)를 설정하고, 중간 수준 계획(Intermediate Planning)은 운영 활동(Operational Activity)을 조정하며, 하위 수준 계획(Low-Level Planning)은 실행 가능한 행동(Executable Action)을 결정한다. 이러한 계층적 구조(Hierarchical Organization)는 문제 복잡도(Problem Complexity)를 감소시키고, 지능형 시스템이 다양한 시간 척도(Timescale)에 걸쳐 추상적 추론(Abstract Reasoning)과 실질적인 실행(Practical Execution)을 조정할 수 있도록 한다.

실제 환경에서의 계획(Real-World Planning)은 환경 상태(Environmental State)를 완전하게 관측할 수 없고 행동의 결과(Action Outcome)를 정확하게 예측할 수 없는 불확실성(Uncertainty)하에서 수행되는 경우가 많다. 마르코프 의사결정 과정(Markov Decision Process, MDP)과 부분 관측 마르코프 의사결정 과정(Partially Observable Markov Decision Process, POMDP)은 이러한 조건에서 순차적 의사결정(Sequential Decision-Making)을 수행하기 위한 수학적 프레임워크(Mathematical Framework)를 제공한다. 이를 통해 시스템은 기대 결과(Expected Outcome), 누적 보상(Accumulated Reward), 이용 가능한 정보(Available Information)를 기반으로 행동을 평가할 수 있다.

세계 모델(World Model)은 환경 동역학(Environmental Dynamics)을 표현하고 발생 가능한 미래 상태를 예측함으로써 고급 추론(Advanced Reasoning)과 계획을 위한 중요한 기반을 제공한다. 지능형 시스템은 대안적 행동(Alternative Action)을 실제로 실행하기 전에 내부적으로 시뮬레이션(Internal Simulation)할 수 있으며, 이를 통해 불필요한 실험(Experimentation)과 운영 위험(Operational Risk)을 감소시킬 수 있다. 이러한 접근 방식의 효과는 기반이 되는 예측 표현(Predictive Representation)의 정확성(Accuracy), 일관성(Consistency), 불확실성 인식(Uncertainty Awareness)에 따라 달라진다.

장기 계획(Long-Horizon Planning)은 지능형 시스템이 장시간에 걸친 행동 시퀀스 전반에서 목표와 운영 일관성(Operational Coherence)을 유지할 수 있어야 한다. 작은 예측 오류(Prediction Error), 예상하지 못한 외란(Unexpected Disturbance), 변화하는 환경 조건(Environmental Condition)은 시간이 지남에 따라 누적될 수 있다. 폐루프 계획(Closed-Loop Planning)은 지속적인 관측(Continuous Observation), 실행 모니터링(Execution Monitoring), 피드백 통합(Feedback Integration), 실제 결과가 예상 결과에서 벗어날 때 수행하는 동적 재계획(Dynamic Replanning)을 통해 이러한 문제를 해결한다.

메타인지(Metacognition)는 추론과 계획 과정을 모니터링하고 조절하는 능력을 도입한다. 고도화된 지능형 시스템은 불확실성을 인식하고, 모순(Contradiction)을 감지하며, 실패한 전략(Unsuccessful Strategy)을 식별하고, 추가 정보(Additional Information)가 필요한 시점을 판단할 수 있어야 한다. 효과적인 메타인지 메커니즘(Metacognitive Mechanism)은 오류 수정(Error Correction), 연산 자원 할당(Computational Resource Allocation), 전략 선택(Strategy Selection)을 지원할 수 있다. 그러나 신뢰할 수 있는 자기 평가(Self-Assessment)는 여전히 해결되지 않은 연구 과제(Research Challenge)로 남아 있다.

추론과 계획은 궁극적으로 인지(Perception), 기억(Memory), 지식 표현(Knowledge Representation), 세계 모델링(World Modeling), 행동 실행(Action Execution)을 연결하는 통합 아키텍처(Integrated Architecture) 내에서 작동해야 한다. 이러한 통합을 통해 지능형 시스템은 감각 관측(Sensory Observation)을 의미 있는 표현으로 변환하고, 결론을 도출하며, 목표를 설정하고, 적절한 행동을 실행하며, 그 결과를 평가할 수 있다. 안전 제약조건(Safety Constraint)과 검증 메커니즘(Verification Mechanism)은 이러한 지속적인 인지 순환 과정(Cognitive Cycle) 전반에서 활성화된 상태로 유지되어야 한다.

범용 인공지능으로 발전하기 위해서는 익숙하지 않은 영역(Unfamiliar Domain), 변화하는 환경(Changing Environment), 점차 복잡해지는 목표(Complex Objective)에서도 신뢰성을 유지할 수 있는 추론 및 계획 역량이 필요하다. 이러한 목표를 달성하려면 신경망 기반 추론(Neural Inference), 기호적 추론(Symbolic Reasoning), 확률적 의사결정(Probabilistic Decision-Making), 계층적 계획(Hierarchical Planning), 적응형 피드백 메커니즘(Adaptive Feedback Mechanism)을 결합해야 할 가능성이 높다. 현재 확립된 어떠한 단일 접근 방식도 범용 지능을 보장하지 못하므로, 아키텍처 통합(Architectural Integration)과 엄격한 평가(Rigorous Evaluation)가 필수적이다.

## 10.02 Memory and World Models

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

기억(Memory)과 세계 모델(World Model)은 범용 인공지능(Artificial General Intelligence, AGI)의 개발에 필요한 근본적인 아키텍처 구성요소(Architectural Component)이다. 기존의 인공지능 시스템은 주로 입력(Input)을 출력(Output)으로 변환하지만, 범용 지능(General Intelligence)은 지식을 유지하고, 경험을 축적하며, 환경 조건을 표현하고, 미래의 사건을 예측하는 능력을 필요로 한다. 이러한 역량은 과거의 관측(Past Observation), 현재의 추론(Present Reasoning), 미래의 의사결정(Future Decision-Making) 사이의 연속성(Continuity)을 확립한다.

기억(Memory)은 지능형 시스템(Intelligent System)이 감각 입력(Sensory Input)이나 연산 작업(Computational Task)의 즉각적인 처리 이후에도 정보를 보존할 수 있도록 한다. 효과적인 기억 메커니즘(Memory Mechanism)이 없다면 지능은 개별적인 상호작용(Isolated Interaction)과 반복적인 문제 해결(Repetitive Problem-Solving)에 제한된다. 포괄적인 기억 아키텍처(Memory Architecture)는 이전에 획득한 지식과 새롭게 관측된 정보 사이의 일관성을 유지하면서 정보 획득(Information Acquisition), 저장(Storage), 검색(Retrieval), 통합(Consolidation), 선택적 망각(Selective Forgetting)을 지원해야 한다.

작업 기억(Working Memory)은 현재 진행 중인 추론(Reasoning), 계획(Planning), 의사결정(Decision-Making)에 필요한 정보를 일시적으로 유지한다. 이를 통해 지능형 시스템은 중간 결과(Intermediate Result)를 조작하고, 대안(Alternative)을 비교하며, 즉각적인 목표(Immediate Objective)에 대한 인식을 유지할 수 있다. 대규모 언어 모델(Large Language Model, LLM)에서 문맥 창(Context Window)은 제한적인 형태의 작업 기억을 제공하지만, 기억 용량(Capacity), 지속성(Persistence), 관련 정보 관리 능력(Relevant Information Management Capability)에는 여전히 제약이 존재한다.

일화 기억(Episodic Memory)은 특정 경험에 관한 정보를 보존하며, 여기에는 시간적 순서(Temporal Sequence), 환경적 문맥(Environmental Context), 실행된 행동(Executed Action), 그에 따른 결과(Resulting Outcome)가 포함된다. 이러한 형태의 기억은 지능형 시스템이 이전의 상호작용으로부터 학습하고, 과거와 현재 상황 사이의 유사성(Similarity)을 인식할 수 있도록 한다. 자율 에이전트(Autonomous Agent)는 일화 기억을 활용하여 실패한 전략(Unsuccessful Strategy)의 반복을 방지하고, 축적된 운영 경험(Accumulated Operational Experience)을 통해 의사결정을 개선할 수 있다.

의미 기억(Semantic Memory)은 객체(Object), 개념(Concept), 관계(Relationship), 속성(Property), 확립된 원리(Established Principle)에 관한 일반화된 지식(Generalized Knowledge)을 표현한다. 개별적인 경험을 보존하는 일화 기억과 달리, 의미 기억은 여러 관측으로부터 지식을 추상화(Abstraction)한다. 신경망 표현(Neural Representation), 지식 그래프(Knowledge Graph), 벡터 데이터베이스(Vector Database), 구조화된 지식 저장소(Structured Knowledge Repository)는 지능형 시스템 내부에서 의미적 정보(Semantic Information)를 구성하고 검색하기 위한 상호 보완적인 메커니즘을 제공한다.

절차 기억(Procedural Memory)은 특정 작업(Task), 운영(Operation), 일련의 행동(Action Sequence)을 어떻게 수행해야 하는지에 관한 지식을 저장한다. 인공지능에서 절차적 지식(Procedural Knowledge)은 학습된 정책(Learned Policy), 실행 가능한 프로그램(Executable Program), 행동 규칙(Behavioral Rule), 재사용 가능한 기술(Reusable Skill)을 통해 표현될 수 있다. 고도화된 지능형 시스템은 익숙하지 않은 문제를 해결할 때 이전에 획득한 절차(Procedure)를 검색하고 적응시킴으로써 불필요한 학습과 연산 노력(Computational Effort)을 감소시킬 수 있어야 한다.

기억 통합(Memory Consolidation)은 일시적인 경험(Temporary Experience)을 더욱 안정적이고 체계적인 지식으로 변환하는 과정이다. 생물학적 지능(Biological Intelligence)은 복잡한 신경 메커니즘(Neural Mechanism)을 통해 이러한 과정을 수행하는 반면, 인공지능 시스템은 경험 재생(Experience Replay), 표현 학습(Representation Learning), 지식 증류(Knowledge Distillation), 주기적인 모델 갱신(Periodic Model Update)을 활용할 수 있다. 효과적인 기억 통합은 가치 있는 정보를 보존하면서 중복성(Redundancy)을 감소시키고, 지속 학습(Continual Learning) 과정에서 발생하는 파국적 망각(Catastrophic Forgetting)을 최소화해야 한다.

세계 모델(World Model)은 외부 환경(External Environment)의 관련 속성, 구조(Structure), 관계, 동역학(Dynamics)을 설명하는 내부 표현(Internal Representation)이다. 즉각적인 관측(Immediate Observation)에만 반응하는 대신, 세계 모델을 갖춘 지능형 시스템은 직접 관측되지 않는 환경 상태(Hidden Environmental State)를 추정하고 발생 가능한 변화를 예측할 수 있다. 이러한 표현은 직접 관측할 수 없거나 아직 발생하지 않은 상황에 대한 추론을 수행하기 위한 기반을 제공한다.

세계 모델은 일반적으로 상태 표현(State Representation), 전이 동역학(Transition Dynamics), 행동의 결과(Action Consequence), 환경적 제약조건(Environmental Constraint)을 포함한다. 상태 표현은 관련 환경 조건을 설명하는 반면, 전이 모델(Transition Model)은 이러한 조건이 시간에 따라 어떻게 변화하는지를 추정한다. 지능형 시스템은 관측 정보와 기존 지식(Prior Knowledge)을 통합함으로써 감각 정보(Sensory Information)가 불완전하거나, 잡음(Noise)을 포함하거나, 일시적으로 이용할 수 없는 상황에서도 지속적으로 갱신된 환경 상태 추정값(Environmental State Estimate)을 유지할 수 있다.

예측 모델링(Predictive Modeling)은 지능형 시스템이 대안적 행동(Alternative Action)을 물리적으로 실행하기 전에 그 결과를 예측할 수 있도록 한다. 내부 시뮬레이션(Internal Simulation)을 통해 시스템은 가능한 궤적(Trajectory)을 평가하고, 잠재적 장애(Potential Failure)를 식별하며, 기대 결과(Expected Outcome)를 비교할 수 있다. 이러한 역량은 높은 비용이 발생하거나 위험성이 존재하는 실제 환경 실험(Real-World Experimentation)에 대한 의존성을 감소시키고, 특히 로봇공학(Robotics), 자율 주행(Autonomous Navigation), 산업 자동화(Industrial Automation) 분야에서 더욱 효율적인 계획을 지원한다.

잠재 세계 모델(Latent World Model)은 관측 가능한 모든 세부 정보를 재현하는 대신, 압축된 내부 공간(Compressed Internal Space)에서 환경 정보를 표현한다. 이러한 표현은 연산 복잡도(Computational Complexity)를 감소시키면서 예측(Prediction), 추론, 제어(Control)에 관련된 특징(Feature)을 강조한다. 모델 기반 강화학습(Model-Based Reinforcement Learning)은 잠재 동역학(Latent Dynamics)을 활용하여 미래의 경험을 시뮬레이션하고, 정책(Policy)을 평가하며, 물리적 환경(Physical Environment)과 지속적으로 상호작용하지 않고도 의사결정 능력을 향상시킨다.

인과적 세계 모델(Causal World Model)은 환경 변화를 발생시키는 근본적인 메커니즘을 포착하고자 함으로써 예측 표현(Predictive Representation)을 확장한다. 통계적 연관성(Statistical Association)에만 의존하는 대신, 인과적 표현(Causal Representation)은 개입(Intervention)과 반사실적 결과(Counterfactual Outcome)에 대한 추론을 지원한다. 그러나 신뢰할 수 있는 인과적 지식(Causal Knowledge)이 항상 관측 데이터(Observational Data)만으로 도출될 수 있는 것은 아니므로, 실험(Experimentation), 사전 가정(Prior Assumption), 불확실성 모델링(Uncertainty Modeling)은 세계 이해(World Understanding)의 중요한 구성요소가 된다.

기억과 세계 모델의 통합(Integration)은 축적된 경험(Accumulated Experience)과 환경 예측(Environmental Prediction) 사이의 지속적인 관계를 형성한다. 기억은 과거의 관측 정보(Historical Observation), 확립된 지식(Established Knowledge), 이전에 학습된 전략(Previously Learned Strategy)을 제공하는 반면, 세계 모델은 이러한 정보를 발생 가능한 환경 변화에 대한 표현으로 구성한다. 예측 오류(Prediction Error)는 지식 수정(Knowledge Revision), 모델 정교화(Model Refinement), 변화하는 환경 조건에 대한 적응(Adaptation)을 유도할 수 있는 피드백(Feedback)을 제공한다.

신뢰할 수 있는 기억과 세계 모델은 불확실성(Uncertainty), 연산 제약(Computational Limitation), 정보 충돌(Information Conflict), 예측 오류의 누적(Accumulation of Prediction Errors) 문제를 해결해야 한다. 잘못된 기억(Incorrect Memory)이나 부정확한 환경 표현(Inaccurate Environmental Representation)은 추론과 계획 과정 전반으로 전파되어 체계적으로 잘못된 의사결정(Systematically Flawed Decision)을 초래할 수 있다. 따라서 정보 출처 및 이력(Information Provenance), 신뢰도 추정(Confidence Estimation), 일관성 검사(Consistency Checking), 독립적 검증(Independent Verification)은 신뢰할 수 있는 지능형 아키텍처(Intelligent Architecture)를 구현하기 위한 필수 요소이다.

범용 인공지능의 개발을 위해서는 인지(Perception), 추론, 계획, 자율 행동(Autonomous Action), 지속 학습과 일관되게 작동하는 기억 시스템(Memory System)과 세계 모델이 필요하다. 이러한 구성요소의 통합은 지능형 시스템이 장기간에 걸쳐 지식을 보존하고, 변화하는 환경을 이해하며, 의사결정의 결과를 예측할 수 있도록 할 것이다. 그러나 강건한 일반화(Robust Generalization)와 신뢰할 수 있는 세계 이해(Reliable World Understanding)를 달성하는 것은 여전히 해결되지 않은 연구 과제(Open Research Challenge)로 남아 있다.

## 10.03 Autonomous Agents

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

자율 에이전트(Autonomous Agent)는 범용 인공지능(Artificial General Intelligence, AGI)의 개발에서 중요한 아키텍처적 발전 방향(Architectural Direction)을 나타낸다. 개별 입력에 주로 반응하는 기존의 인공지능 시스템과 달리, 자율 에이전트는 관측(Observation), 추론(Reasoning), 계획(Planning), 행동(Action), 평가(Evaluation)의 지속적인 순환 과정을 통해 목표를 추구할 수 있다. 이러한 운영 구조(Operational Structure)는 지능형 시스템이 직접적인 인간 개입(Human Intervention)에 대한 의존성을 줄이면서 장시간에 걸친 작업을 수행할 수 있도록 한다.

자율 에이전트는 정의된 목표(Objective)를 추구하면서 환경(Environment)과 상호작용하도록 설계된 연산 시스템(Computational System)이다. 기본적인 아키텍처에는 인지 메커니즘(Perception Mechanism), 내부 상태 표현(Internal State Representation), 의사결정 과정(Decision-Making Process), 행동 실행 능력(Action Execution Capability)이 포함된다. 운영 환경(Operational Environment)에 따라 에이전트는 소프트웨어 애플리케이션(Software Application), 디지털 정보 시스템(Digital Information System), 물리적 기계(Physical Machine), 다른 지능형 에이전트(Intelligent Agent)와 상호작용할 수 있다.

인지-행동 루프(Perception-Action Loop)는 자율 에이전트의 운영 기반(Operational Foundation)을 확립한다. 각 순환 과정에서 에이전트는 환경을 관측하고, 이용 가능한 정보를 해석하며, 내부 표현(Internal Representation)을 갱신하고, 적절한 행동을 선택하며, 그 결과로 발생하는 환경 변화를 평가한다. 이러한 지속적인 피드백 메커니즘(Continuous Feedback Mechanism)은 실제 결과(Actual Outcome)가 예상 결과와 다르거나 운영 조건(Operational Condition)이 변화할 때 에이전트가 자신의 행동을 적응시킬 수 있도록 한다.

목표 지향적 행동(Goal-Oriented Behavior)은 자율 에이전트를 기존의 반응형 시스템(Reactive System)과 구분하는 특징이다. 즉각적인 자극(Immediate Stimulus)에만 반응하는 대신, 에이전트는 여러 상호작용에 걸쳐 의사결정을 유도하는 명시적 목표(Explicit Objective) 또는 암묵적 목표(Implicit Objective)를 유지한다. 효과적인 목표 관리(Goal Management)는 목표 분해(Objective Decomposition), 우선순위 결정(Priority Determination), 제약조건 평가(Constraint Evaluation), 진행 상황 모니터링(Progress Monitoring), 상충하는 운영 요구사항(Operational Requirement) 사이의 갈등 해결(Conflict Resolution)을 필요로 한다.

추론과 계획은 자율 에이전트가 추상적 목표(Abstract Objective)를 실행 가능한 행동 시퀀스(Executable Action Sequence)로 변환할 수 있도록 한다. 에이전트는 이용 가능한 자원(Available Resource)을 식별하고, 대안적 전략(Alternative Strategy)을 평가하며, 잠재적 결과(Potential Consequence)를 추정하고, 적절한 실행 경로(Execution Path)를 결정해야 한다. 계층적 계획(Hierarchical Planning)은 전체 임무(Overall Mission)와의 일관성을 유지하면서 장기 목표(Long-Term Objective)를 관리 가능한 하위 작업(Subtask)으로 분해함으로써 복잡한 운영을 지원한다.

기억(Memory)은 장시간에 걸친 자율 운영(Autonomous Operation)의 연속성(Continuity)을 제공한다. 작업 기억(Working Memory)은 현재 작업과 관련된 정보를 유지하고, 일화 기억(Episodic Memory)은 이전의 경험을 보존하며, 의미 기억(Semantic Memory)은 일반화된 지식(Generalized Knowledge)을 저장한다. 절차 기억(Procedural Memory)은 확립된 기술(Established Skill)의 재사용을 지원한다. 이러한 기억 메커니즘(Memory Mechanism)의 통합은 에이전트가 운영 경험(Operational Experience)을 축적하고, 이전에 획득한 지식을 익숙하지 않은 상황에 적응시킬 수 있도록 한다.

세계 모델(World Model)은 환경 상태(Environmental State), 관계(Relationship), 제약조건(Constraint), 전이 동역학(Transition Dynamics)을 표현함으로써 자율적 의사결정(Autonomous Decision-Making)을 향상시킨다. 예측적 세계 모델(Predictive World Model)을 갖춘 에이전트는 대안적 행동(Alternative Action)을 실제로 실행하기 전에 내부적으로 평가할 수 있다. 이러한 역량은 위험 감소(Risk Reduction), 자원 최적화(Resource Optimization), 장기 계획(Long-Horizon Planning)을 지원하지만, 그 효과는 기반이 되는 표현(Underlying Representation)의 정확성(Accuracy)과 신뢰성(Reliability)에 따라 달라진다.

대규모 언어 모델(Large Language Model, LLM)은 자연어 이해(Natural Language Understanding), 문맥적 추론(Contextual Reasoning), 코드 생성(Code Generation), 도구 활용(Tool Utilization)을 통해 자율 에이전트의 역량을 확장하였다. 대규모 언어 모델 기반 에이전트(LLM-Based Agent)는 복잡한 명령(Complex Instruction)을 해석하고, 계획을 수립하며, 외부 정보(External Information)를 검색하고, 소프트웨어 운영(Software Operation)을 조정할 수 있다. 그러나 언어적 역량(Linguistic Competence)만으로는 신뢰할 수 있는 자율 행동(Autonomous Behavior)이나 운영 목표(Operational Objective)의 일관된 달성을 보장할 수 없다.

도구 활용(Tool Utilization)은 에이전트의 역량을 내부 연산 아키텍처(Internal Computational Architecture)의 범위를 넘어 확장한다. 자율 에이전트는 데이터베이스(Database), 검색 엔진(Search Engine), 응용 프로그래밍 인터페이스(Application Programming Interface, API), 시뮬레이션 환경(Simulation Environment), 전문화된 연산 서비스(Specialized Computational Service)와 상호작용할 수 있다. 효과적인 도구 활용을 위해서는 적절한 도구 선택(Tool Selection), 매개변수 생성(Parameter Generation), 권한 관리(Permission Management), 출력 해석(Output Interpretation), 외부에서 생성된 결과의 검증(Verification)이 필요하다.

다중 에이전트 시스템(Multi-Agent System)은 복잡한 목표를 상호작용하는 여러 자율 에이전트에 분산한다. 개별 에이전트는 전문화된 지식(Specialized Knowledge), 연산 자원(Computational Resource), 운영 책임(Operational Responsibility)을 보유할 수 있다. 의사소통(Communication), 협력(Cooperation), 협상(Negotiation), 작업 할당(Task Allocation)을 통해 이러한 시스템은 개별 에이전트의 역량을 초과하는 문제를 해결할 수 있다. 그럼에도 불구하고 에이전트 간 조정(Coordination)은 통신 오버헤드(Communication Overhead)와 상충하는 의사결정(Conflicting Decision)에 관한 추가적인 문제를 발생시킨다.

물리적 환경(Physical Environment)에서 작동하는 자율 에이전트는 상위 수준 추론(High-Level Reasoning)을 실시간 인지(Real-Time Perception), 동작 계획(Motion Planning), 제어(Control)와 통합해야 한다. 로봇 에이전트(Robotic Agent)는 불확실한 센서 측정값(Uncertain Sensor Measurement), 기계적 제약조건(Mechanical Constraint), 환경적 외란(Environmental Disturbance), 안전 요구사항(Safety Requirement)에 직면한다. 따라서 신뢰할 수 있는 물리적 자율성(Physical Autonomy)을 구현하려면 변화하는 조건에서도 운영 안정성(Operational Stability)을 유지할 수 있도록 인지 아키텍처(Cognitive Architecture)와 결정론적 제어 메커니즘(Deterministic Control Mechanism) 사이의 조정이 필요하다.

자기 모니터링(Self-Monitoring)과 오류 복구(Error Recovery)는 지속적인 자율 운영에 필수적이다. 지능형 에이전트는 실행 실패(Execution Failure)를 감지하고, 불일치(Inconsistency)를 인식하며, 불확실성(Uncertainty)을 평가하고, 대안적 전략이 필요한지를 판단해야 한다. 폐루프 실행(Closed-Loop Execution), 독립적 검증(Independent Verification), 동적 재계획(Dynamic Replanning)은 오류의 누적(Accumulation of Errors)을 감소시킬 수 있다. 신뢰할 수 있는 복구가 불가능한 경우, 에이전트는 실행을 중단(Suspend Execution)하거나 인간의 지원(Human Assistance)을 요청해야 한다.

자율 에이전트가 더욱 높은 운영 독립성(Operational Independence)을 획득함에 따라 안전성(Safety)과 정렬(Alignment)의 중요성은 증가한다. 잘못된 목표(Incorrect Objective), 과도한 권한(Excessive Permission), 신뢰할 수 없는 추론(Unreliable Reasoning), 예상하지 못한 환경 상호작용(Unexpected Environmental Interaction)은 의도하지 않은 결과(Unintended Consequence)를 초래할 수 있다. 강건한 에이전트 아키텍처(Robust Agent Architecture)는 제한된 자율성(Bounded Autonomy), 접근 제어(Access Control), 실행 제약조건(Execution Constraint), 감사 추적 기록(Audit Trail), 인간의 승인(Human Authorization), 운영을 일시 중단하거나 종료하기 위한 신뢰할 수 있는 메커니즘을 포함해야 한다.

자율 에이전트를 평가(Evaluation)하기 위해서는 개별 추론 작업(Isolated Reasoning Task)의 성능을 측정하는 것 이상의 접근 방식이 필요하다. 포괄적인 평가(Comprehensive Evaluation)는 목표 달성(Objective Completion), 실행 신뢰성(Execution Reliability), 익숙하지 않은 환경에 대한 적응(Adaptation), 자원 효율성(Resource Efficiency), 오류 복구, 안전 제약조건(Safety Constraint)의 준수 여부를 검증해야 한다. 장시간 시험(Long-Duration Testing)은 특히 중요하다. 작은 오류가 연속적인 의사결정(Successive Decision) 과정에서 누적되어 전체 운영 신뢰성(Overall Operational Reliability)을 저하시킬 수 있기 때문이다.

범용 인공지능으로 발전하기 위해서는 인지, 추론, 계획, 영속적 기억(Persistent Memory), 세계 모델, 도구 활용, 통제된 학습(Controlled Learning)을 일관된 아키텍처(Coherent Architecture) 내에서 통합할 수 있는 자율 에이전트가 필요하다. 이러한 통합은 인공지능을 개별적인 연산 지원(Isolated Computational Assistance) 수준에서 적응 가능한 목표 지향적 시스템(Adaptable Goal-Directed System)으로 발전시킬 수 있다. 그러나 자율 운영만으로 범용 지능(General Intelligence)이 확립되는 것은 아니며, 신뢰할 수 있는 자율성(Dependable Autonomy)의 구현은 여전히 근본적인 연구 과제(Fundamental Research Challenge)로 남아 있다.

## 10.04 Embodied Intelligence

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

체화 지능(Embodied Intelligence)은 범용 인공지능(Artificial General Intelligence, AGI)의 개발에서 중요한 발전 방향을 나타내며, 지능적 행동(Intelligent Behavior)과 환경과의 물리적 상호작용(Physical Interaction) 사이의 관계를 강조한다. 디지털 정보 공간(Digital Information Space)에서만 작동하는 인공지능 시스템과 달리, 체화 시스템(Embodied System)은 인지(Perception), 이동(Movement), 조작(Manipulation), 물리적 세계(Physical World)와의 지속적인 상호작용을 통해 지식을 획득한다.

체화 지능의 근본적인 원리(Fundamental Principle)는 인지적 역량(Cognitive Capability)이 물리적 신체(Physical Body)의 특성 및 주변 환경(Surrounding Environment)과 밀접하게 연결되어 있다는 것이다. 감각 관측(Sensory Observation), 기계적 구조(Mechanical Structure), 이동 능력(Movement Capability), 환경적 제약조건(Environmental Constraint)은 지능이 어떻게 발달하고 작동하는지에 영향을 미친다. 이러한 관점에서 지능은 연산 과정(Computational Process)뿐만 아니라 인지(Perception), 인지적 사고(Cognition), 행동(Action) 사이의 상호작용을 통해서도 발현된다.

인지-행동 루프(Perception-Action Loop)는 체화 지능의 운영 기반(Operational Foundation)을 확립한다. 체화 에이전트(Embodied Agent)는 지속적으로 감각 정보(Sensory Information)를 획득하고, 환경 조건(Environmental Condition)을 해석하며, 적절한 행동을 결정하고, 그 결과로 발생하는 변화를 평가한다. 이러한 관측은 후속 의사결정(Subsequent Decision-Making)을 위한 피드백(Feedback)을 제공하며, 에이전트가 사전에 정의된 명령(Predefined Instruction)이나 정적 표현(Static Representation)에만 의존하지 않고 동적 환경(Dynamic Environment)에 자신의 행동을 적응시킬 수 있도록 한다.

다중 모달 인지(Multimodal Perception)는 체화 지능형 시스템이 카메라(Camera), 라이다(LiDAR), 관성 센서(Inertial Sensor), 촉각 센서(Tactile Sensor), 힘 센서(Force Sensor), 고유수용감각 측정(Proprioceptive Measurement)으로부터 상호 보완적인 정보를 획득할 수 있도록 한다. 센서 융합(Sensor Fusion)은 이러한 이종 관측 정보(Heterogeneous Observation)를 일관된 환경 표현(Environmental Representation)으로 통합한다. 신뢰할 수 있는 인지를 구현하려면 공간적 및 시간적 동기화(Spatial and Temporal Synchronization), 불확실성 추정(Uncertainty Estimation), 측정 오류(Measurement Error), 가려짐(Occlusion), 환경적 외란(Environmental Disturbance)에 대한 강건성(Robustness)이 필요하다.

물리적 체화(Physical Embodiment)는 순수한 디지털 지능(Digital Intelligence)에서는 대부분 존재하지 않는 제약조건(Constraint)을 도입한다. 기계적 구조, 액추에이터 성능(Actuator Capability), 마찰(Friction), 중력(Gravity), 에너지 소비(Energy Consumption), 동적 안정성(Dynamic Stability)은 어떠한 행동이 물리적으로 실현 가능한지를 결정한다. 체화 지능형 시스템은 이러한 제약조건을 추론(Reasoning)과 계획(Planning) 과정에 반영하여 추상적 목표(Abstract Objective)가 실현 가능하고 안전한 물리적 행동(Physical Action)으로 변환될 수 있도록 해야 한다.

공간 지능(Spatial Intelligence)은 체화 에이전트가 기하학적 관계(Geometric Relationship), 객체 위치(Object Location), 환경 구조(Environmental Structure), 주변 공간 내에서 자신의 위치를 이해할 수 있도록 한다. 위치 추정(Localization), 지도 작성(Mapping), 객체 인식(Object Recognition), 공간 추론(Spatial Reasoning)과 같은 역량은 자율 이동(Navigation)과 조작(Manipulation)을 지원한다. 고도화된 공간 지능은 동적 객체(Dynamic Object), 불완전한 관측(Incomplete Observation), 변화하는 환경(Changing Environment), 이전에 경험하지 못한 물리적 구성(Physical Configuration)에도 대응할 수 있어야 한다.

세계 모델(World Model)은 체화 에이전트에 환경 상태(Environmental State), 물리적 관계(Physical Relationship), 전이 동역학(Transition Dynamics)에 관한 내부 표현(Internal Representation)을 제공한다. 예측 모델링(Predictive Modeling)을 통해 에이전트는 자신의 행동이 주변 객체와 미래 조건(Future Condition)에 어떠한 영향을 미칠 수 있는지를 추정할 수 있다. 내부 시뮬레이션(Internal Simulation)은 물리적 실행(Physical Execution) 이전에 대안적 전략(Alternative Strategy)을 평가할 수 있도록 지원하며, 불필요한 실험(Experimentation)을 감소시키는 동시에 계획 효율성(Planning Efficiency)과 운영 안전성(Operational Safety)을 향상시킨다.

체화 학습(Embodied Learning)은 지능형 시스템이 환경과의 직접적인 상호작용(Direct Interaction)을 통해 지식을 획득할 수 있도록 한다. 강화학습(Reinforcement Learning), 모방학습(Imitation Learning), 자기지도학습(Self-Supervised Learning), 상호작용 학습(Interactive Learning)은 물리적 기술(Physical Skill)을 개발하기 위한 상호 보완적인 메커니즘(Mechanism)을 제공한다. 정적 데이터세트(Static Dataset)에서만 학습하는 방식과 달리, 체화 학습은 행동의 결과(Action Consequence)와 환경 피드백(Environmental Feedback)을 지능적 행동의 지속적인 개선(Continuous Refinement) 과정에 통합한다.

시뮬레이션 환경(Simulation Environment)은 지속적인 물리적 실험(Physical Experimentation) 없이 체화 지능형 시스템을 학습시키기 위한 확장 가능한 플랫폼(Scalable Platform)을 제공한다. 디지털 트윈(Digital Twin), 물리 엔진(Physics Engine), 합성 환경(Synthetic Environment)은 에이전트가 다양한 시나리오(Scenario)를 탐색하고 행동 정책(Behavioral Policy)을 개발할 수 있도록 한다. 그러나 시뮬레이션 환경과 물리적 환경 사이의 차이는 시뮬레이션-현실 간 격차(Simulation-to-Reality Gap)를 발생시키므로, 도메인 무작위화(Domain Randomization), 시스템 식별(System Identification), 실제 환경 적응(Real-World Adaptation)이 필요하다.

로봇 파운데이션 모델(Robot Foundation Model)은 대규모 학습(Large-Scale Learning)을 다중 모달 인지, 언어 이해(Language Understanding), 물리적 행동 생성(Physical Action Generation)과 통합함으로써 체화 지능을 확장한다. 비전-언어-행동 모델(Vision-Language-Action Model, VLA)은 의미적 명령(Semantic Instruction)을 실행 가능한 로봇 행동(Executable Robotic Behavior)과 연결하고자 한다. 이러한 아키텍처(Architecture)는 서로 다른 작업과 로봇 플랫폼(Robotic Platform) 사이에서 지식을 전이(Knowledge Transfer)할 수 있는 가능성을 제공하지만, 신뢰할 수 있는 물리적 일반화(Physical Generalization)는 여전히 중요한 기술적 과제(Technical Challenge)로 남아 있다.

계층적 제어 아키텍처(Hierarchical Control Architecture)는 상위 수준의 인지 과정(High-Level Cognitive Process)과 하위 수준의 물리적 실행(Low-Level Physical Execution)을 연결한다. 전략적 추론(Strategic Reasoning)은 목표를 결정하고, 작업 계획(Task Planning)은 운영 시퀀스(Operational Sequence)를 구성하며, 동작 계획(Motion Planning)은 실현 가능한 궤적(Feasible Trajectory)을 생성하고, 실시간 제어기(Real-Time Controller)는 물리적 움직임을 실행한다. 이러한 분리 구조(Separation)는 서로 다른 시간 척도(Timescale)에서의 조정(Coordination)을 유지하면서 높은 연산량을 요구하는 지능 메커니즘(Computationally Intensive Intelligence Mechanism)이 시간 제약이 엄격한 제어 시스템(Time-Critical Control System)과 함께 작동할 수 있도록 한다.

기억(Memory)과 지속 학습(Continual Learning)은 체화 에이전트가 운영 경험(Operational Experience)을 축적하고 장기간에 걸쳐 자신의 행동을 개선할 수 있도록 한다. 일화 기억(Episodic Memory)은 이전의 상호작용을 보존하고, 의미 기억(Semantic Memory)은 일반화된 환경 지식(Generalized Environmental Knowledge)을 표현하며, 절차 기억(Procedural Memory)은 재사용 가능한 물리적 기술(Reusable Physical Skill)을 지원한다. 이러한 메커니즘을 세계 모델과 통합하면 에이전트는 예측을 정교화하고, 반복적으로 발생하는 상황(Recurring Situation)을 인식하며, 변화하는 물리적 조건(Physical Condition)에 맞추어 전략을 적응시킬 수 있다.

체화 지능은 측정 가능한 물리적 결과(Physical Consequence)를 발생시키는 행동을 수행하므로 안전성(Safety)과 신뢰성(Reliability)이 필수적이다. 잘못된 추론(Incorrect Reasoning), 인지 실패(Perception Failure), 통신 지연(Communication Delay), 기계적 외란(Mechanical Disturbance)은 장비 손상(Equipment Damage)이나 인명 부상(Human Injury)을 초래할 수 있다. 강건한 아키텍처(Robust Architecture)는 독립적인 안전 메커니즘(Independent Safety Mechanism), 충돌 회피(Collision Avoidance), 운영 제약조건(Operational Constraint), 비상 정지(Emergency Stop), 불확실성 모니터링(Uncertainty Monitoring), 예상하지 못한 장애로부터의 통제된 복구(Controlled Recovery)를 포함해야 한다.

체화 지능을 평가(Evaluation)하기 위해서는 개별적인 디지털 벤치마크(Digital Benchmark)의 성능을 측정하는 것 이상의 접근 방식이 필요하다. 포괄적인 평가(Comprehensive Evaluation)는 물리적 작업 달성(Physical Task Completion), 환경 적응성(Environmental Adaptability), 인지 정확도(Perception Accuracy), 동작 안정성(Motion Stability), 에너지 효율성(Energy Efficiency), 운영 신뢰성(Operational Reliability), 안전 요구사항 준수(Safety Compliance)를 검증해야 한다. 학습된 역량이 실질적인 물리적 일반화(Meaningful Physical Generalization)를 나타내는지 판단하려면 익숙하지 않은 환경과 장시간의 운영 조건에서 시험(Testing)을 수행해야 한다.

범용 인공지능으로 발전하는 과정에는 체화 지능을 고급 추론(Advanced Reasoning), 계층적 계획(Hierarchical Planning), 영속적 기억(Persistent Memory), 예측적 세계 모델(Predictive World Model), 자율 에이전트(Autonomous Agent), 통제된 자기 개선(Controlled Self-Improvement)과 통합하는 접근 방식이 포함될 수 있다. 물리적 상호작용은 추상적 지식(Abstract Knowledge)을 관측 가능한 현실(Observable Reality)에 기반하도록 하는 중요한 메커니즘을 제공한다. 물리적 체화만으로 범용 지능(General Intelligence)이 확립되는 것은 아니지만, 적응 가능하고(Adaptable), 문맥을 인식하며(Context-Aware), 신뢰할 수 있는(Reliable) 지능형 시스템(Intelligent System)을 개발하기 위한 유망한 기반을 제공한다.

## 10.05 Self Improving AI

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

자기 개선형 인공지능(Self-Improving Artificial Intelligence)은 범용 인공지능(Artificial General Intelligence, AGI)의 개발에서 중요한 연구 방향(Research Direction)을 나타낸다. 초기 학습(Initial Training) 과정에서 대부분의 역량이 결정되는 기존 인공지능 시스템과 달리, 자기 개선형 시스템(Self-Improving System)은 축적된 경험(Accumulated Experience), 체계적인 평가(Systematic Evaluation), 통제된 적응(Controlled Adaptation)을 통해 지식(Knowledge), 추론 전략(Reasoning Strategy), 운영 정책(Operational Policy), 문제 해결 능력(Problem-Solving Ability)을 향상시키고자 한다.

자기 개선형 인공지능의 근본적인 원리(Fundamental Principle)는 성능 평가(Performance Evaluation)와 역량 향상(Capability Enhancement) 사이에 피드백 루프(Feedback Loop)를 확립하는 것이다. 지능형 시스템(Intelligent System)은 자신의 행동을 관측하고, 한계(Limitation)를 식별하며, 대안적 접근 방식(Alternative Approach)을 평가하고, 검증된 개선 사항(Validated Improvement)을 후속 운영(Subsequent Operation)에 반영한다. 이러한 반복적 과정(Iterative Process)은 모든 행동 수정(Behavioral Modification)을 인간 개발자(Human Developer)가 명시적으로 설계하지 않고도 점진적인 적응(Progressive Adaptation)을 가능하게 한다.

자기 개선(Self-Improvement)은 개별 의사결정(Individual Decision)의 정교화부터 기반 학습 메커니즘(Underlying Learning Mechanism)의 수정에 이르기까지 다양한 아키텍처 수준(Architectural Level)에서 발생할 수 있다. 인공지능 시스템은 추론 전략을 개선하고, 지식 저장소(Knowledge Repository)를 확장하며, 실행 가능한 절차(Executable Procedure)를 최적화하거나 모델 매개변수(Model Parameter)를 갱신할 수 있다. 이러한 개선 방식은 연산 요구사항(Computational Requirement), 운영 복잡도(Operational Complexity), 검증 난이도(Verification Difficulty), 잠재적 안전성 영향(Potential Safety Implication) 측면에서 상당한 차이를 나타낸다.

지속 학습(Continual Learning)은 시스템이 전체 운영 수명주기(Operational Lifetime)에 걸쳐 새로운 지식을 획득할 수 있도록 함으로써 자기 개선형 지능(Self-Improving Intelligence)의 기반을 제공한다. 학습(Training)과 배포(Deployment)를 분리하는 기존 학습 절차(Conventional Training Procedure)와 달리, 지속 학습은 이전에 획득한 역량을 상실하지 않으면서 새로운 경험을 통합하고자 한다. 경험 재생(Experience Replay), 정규화(Regularization), 모듈형 아키텍처(Modular Architecture)는 파국적 망각(Catastrophic Forgetting)을 완화하는 데 기여할 수 있다.

자기지도학습(Self-Supervised Learning)은 지능형 시스템이 광범위한 인간의 데이터 주석 작업(Human Annotation) 없이 이용 가능한 데이터로부터 학습 신호(Learning Signal)를 추출할 수 있도록 한다. 누락된 정보 예측(Missing Information Prediction), 관측 정보 재구성(Observation Reconstruction), 서로 다른 표현(Representation) 사이의 관계 식별(Relationship Identification)을 통해 인공지능 시스템은 점차 유용한 내부 지식(Internal Knowledge)을 개발할 수 있다. 그러나 자기지도 기반 개선(Self-Supervised Improvement)의 효과는 데이터 품질(Data Quality), 학습 목표(Learning Objective), 환경 다양성(Environmental Diversity)에 따라 달라진다.

강화학습(Reinforcement Learning)은 환경과의 상호작용(Environmental Interaction) 및 행동의 결과(Action Consequence)에 관한 피드백(Feedback)을 통해 자기 개선을 가능하게 한다. 지능형 에이전트(Intelligent Agent)는 보상(Reward)을 평가하고, 대안적 전략(Alternative Strategy)을 탐색하며, 실패한 결과(Unsuccessful Outcome)로부터 학습함으로써 행동 정책(Behavioral Policy)을 정교화할 수 있다. 신뢰할 수 있는 개선을 위해서는 의도하지 않은 지름길(Unintended Shortcut)이나 보상 악용(Reward Exploitation)을 조장하지 않으면서 의도된 행동(Intended Behavior)을 유도하도록 신중하게 설계된 보상 메커니즘(Reward Mechanism)이 필요하다.

메타인지(Metacognition)는 지능형 시스템이 자신의 추론 과정(Reasoning Process)을 평가하고 조절할 수 있도록 하는 메커니즘을 제공한다. 메타인지 아키텍처(Metacognitive Architecture)는 불확실성(Uncertainty)을 식별하고, 반복적으로 발생하는 오류(Recurring Error)를 인식하며, 문제 해결 전략(Problem-Solving Strategy)을 비교하고, 추가적인 연산(Additional Computation)이나 외부 정보(External Information)가 필요한 시점을 판단할 수 있다. 그럼에도 불구하고 인공지능 시스템이 자신의 행동에 대해 설득력 있는 설명(Convincing Explanation)을 생성할 수 있다는 이유만으로 정확한 자기 평가(Accurate Self-Assessment) 능력을 갖추었다고 가정할 수는 없다.

메타학습(Meta-Learning)은 지능형 시스템이 새로운 역량을 획득하는 과정 자체를 최적화함으로써 자기 개선을 확장한다. 개별 작업(Individual Task)만을 학습하는 대신, 메타학습은 익숙하지 않은 문제(Unfamiliar Problem)에 대한 적응을 가속화할 수 있는 전이 가능한 학습 전략(Transferable Learning Strategy)을 개발하고자 한다. 범용 지능(General Intelligence)은 다양한 영역(Diverse Domain)과 변화하는 운영 조건(Changing Operational Condition)에서 효율적인 지식 획득(Efficient Knowledge Acquisition)을 필요로 하므로, 이러한 역량은 범용 인공지능의 개발과 특히 밀접한 관련이 있다.

기억(Memory)과 세계 모델(World Model)은 지속적인 개선(Continuous Improvement)을 위한 상호 보완적인 기반을 제공한다. 기억은 이전의 경험(Previous Experience), 성공적인 절차(Successful Procedure), 확립된 지식(Established Knowledge)을 보존하는 반면, 세계 모델은 환경 동역학(Environmental Dynamics)을 표현하고 잠재적 결과(Potential Consequence)를 예측한다. 지능형 시스템은 예측 결과(Predicted Outcome)와 실제 관측(Actual Observation)을 비교함으로써 내부 표현(Internal Representation)의 결함(Deficiency)을 식별하고, 후속 학습(Subsequent Learning)과 모델 정교화(Model Refinement)를 유도할 수 있다.

자율 에이전트(Autonomous Agent)는 작업 평가(Task Evaluation), 전략 정교화(Strategy Refinement), 도구 활용(Tool Utilization), 재사용 가능한 지식(Reusable Knowledge)의 축적을 통해 운영 역량(Operational Capability)을 향상시킬 수 있다. 에이전트는 이전의 실행 실패(Execution Failure)를 분석하고, 계획 절차(Planning Procedure)를 수정하거나, 더욱 효과적인 문제 해결 방법(Problem-Solving Method)을 채택할 수 있다. 이러한 개선은 반드시 기반 신경망(Underlying Neural Network)의 수정을 필요로 하는 것은 아니며, 외부 인지 아키텍처(External Cognitive Architecture) 내에서도 이루어질 수 있다.

자동화된 기계학습(Automated Machine Learning, AutoML)과 신경망 아키텍처 탐색(Neural Architecture Search, NAS)은 모델 구성(Model Configuration), 학습 매개변수(Learning Parameter), 연산 구조(Computational Structure)를 개선하기 위한 메커니즘을 제공한다. 이러한 접근 방식은 사전에 정의된 성능 목표(Predefined Performance Objective)에 따라 대안적 아키텍처(Alternative Architecture)와 최적화 전략(Optimization Strategy)을 평가한다. 자동화된 최적화(Automated Optimization)는 수동 엔지니어링 작업(Manual Engineering Effort)을 감소시킬 수 있지만, 그 효과는 탐색 공간(Search Space), 평가 기준(Evaluation Criteria), 이용 가능한 연산 자원(Computational Resource)에 의해 제한된다.

재귀적 자기 개선(Recursive Self-Improvement, RSI)은 지능형 시스템이 자신의 개선을 담당하는 메커니즘 자체를 개선하는 가설적 과정(Hypothetical Process)을 의미한다. 각각의 성공적인 수정(Successful Modification)은 후속 개선 사항(Subsequent Improvement)을 개발하는 시스템의 역량을 잠재적으로 향상시킬 수 있다. 그러나 지속적인 재귀적 역량 성장(Recursive Capability Growth)이 필연적으로 발생하는 결과라는 사실은 아직 확립되지 않았으며, 연산 제약조건(Computational Constraint), 아키텍처적 한계(Architectural Limitation), 검증 요구사항(Verification Requirement)이 이러한 발전을 제한할 수 있다.

체화 지능(Embodied Intelligence)은 물리적 상호작용(Physical Interaction)을 통해 자기 개선을 위한 추가적인 기회와 해결 과제를 제공한다. 로봇 시스템(Robotic System)은 운영 피드백(Operational Feedback)을 활용하여 인지 모델(Perception Model), 동작 전략(Motion Strategy), 조작 기술(Manipulation Skill), 환경 예측(Environmental Prediction)을 정교화할 수 있다. 실패한 적응(Unsuccessful Adaptation)이 물리적 결과(Physical Consequence)를 초래할 수 있으므로, 학습 메커니즘은 독립적으로 적용되는 안전 제약조건(Independently Enforced Safety Constraint) 내에서 작동해야 하며, 실제 배포 이전에 타당성 검증(Validation)을 거쳐야 한다.

안전성(Safety)과 정렬(Alignment)은 자기 개선형 인공지능 아키텍처(Self-Improving AI Architecture)의 근본적인 요구사항이다. 모델 매개변수, 의사결정 절차(Decision-Making Procedure), 운영 정책의 변경은 예상하지 못한 행동(Unexpected Behavior), 역량 저하(Capability Degradation), 인간이 정의한 목표(Human-Defined Objective)와의 충돌을 초래할 수 있다. 따라서 통제된 개선(Controlled Improvement)을 위해서는 독립적 평가(Independent Evaluation), 버전 관리(Version Management), 승인 메커니즘(Authorization Mechanism), 이전 상태 복원 기능(Rollback Capability), 승인되지 않은 아키텍처 수정(Unauthorized Architectural Modification)에 대한 제한이 필요하다.

범용 인공지능으로 발전하는 과정에는 자기 개선을 고급 추론(Advanced Reasoning), 계층적 계획(Hierarchical Planning), 영속적 기억(Persistent Memory), 예측적 세계 모델(Predictive World Model), 자율 에이전트(Autonomous Agent), 체화 지능(Embodied Intelligence)과 통합하는 접근 방식이 포함될 수 있다. 이러한 역량은 전체 운영 수명주기에 걸쳐 지식을 축적하고 행동을 정교화할 수 있는 아키텍처를 확립할 가능성을 제공한다. 그럼에도 불구하고 신뢰할 수 있는 자기 개선(Reliable Self-Improvement)은 여전히 해결되지 않은 연구 과제(Unresolved Research Challenge)로 남아 있으며, 역량의 향상에는 엄격한 검증(Rigorous Verification)과 효과적인 인간 감독(Effective Human Oversight)이 반드시 수반되어야 한다.
