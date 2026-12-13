agent studio가 무엇인지? 이것이 무엇을 의미하는지, 그리고 이것을 왜 공개하는지?

agent studio의 핵심적인 것은, 사용자가 agent를 사용할때, 실패했던 trajectory를 분석해서, 이를 다시 agent를 개선하는데 활용하는 software임.

과거에는 LLM을 더 똑똑히 만들기 위해서 doc, video등의 데이터가 쓰였지만, agent를 더 개선하기 위해서는 문제 해결 과정 및 trial & error trajectory를 담은 records가 매우 중요함. 실패했던 원인을 구체적으로 분석해서, 이를 다시 agent를 개선하는데 활용한다면 agent의 성능을 모델 변경 없이도 개선할 수 있음. (Harness level)

Public Sector AI에서 Agent를 사용할때, 실패하는 경우가 많을 것임. 따라서, 이러한 실패를 다시 반복하지 않도록, trajectory를 분석해서 다시 agent를 강화하는데 사용해야됨. 이는 정확도 뿐만 아니라, agent의 속도를 더 빠르게 만드는데도 사용될 수 있음. 

왜 공개하는가? Agent Trajectory에 대한 실패 기록이 더 많을수록 우리는 더 진화된 Agent를 만들 수 있음. 즉, 우리는 이에 대한 생태계를 더 넓히고자.

우리는 일단 모델을 직접 만드는 것 대신, 어떤 모델과도 통합될 수 있는, 실패 기록 추적 및 분석기 및 개선 플랫폼을 만들고 있음. 

궁금한 점
- 그러면, 지금과 같이 사람들이 Codex, Cluade Code만 사용한다면, OpenAI 및 Anthropic만 점점 더 발전하는거 아닌가? 이 기업들도 결국 User의 Failure Trajectory를 더 수집할거고. 점점 더 기술적인 해자가 견고해 질 수도 있지 않을까?
- Trajectory를 바탕으로 Spec?
- 작은 모델이 있고, 큰 모델이 있다고 할때, 우선 큰 모델이 작업 흐름을 전부 만들어 놓고, 작은 모델이 이에 대해 작업 단위를 생성해서, target model이 이를 Prefill하고, ok, no여부만 판단하면 어떨까? 
- 일단 trajectory를 token level에서 분석해 보는것도 좋을듯.


