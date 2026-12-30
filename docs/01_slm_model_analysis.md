# 002. 모델 실험 결과 분석

**프로젝트**　은행 고객 문의 자동 분류 모델 개발  
**작성 범위**　CP-02에서 원본을 평가하고, CP-04에서 1차 학습을 진단합니다. CP-05에서 개선 가설을 검증하고 CP-06에서 최종 도입 여부를 판단합니다.

> `___`를 직접 측정한 값과 해석으로 바꾸세요. 비율은 분모와 함께 기록하고, 해당하지 않는 항목에는 사유를 씁니다. 에폭에 맞춰 표의 행을 추가하세요.

## 1. 원본 모델의 오류 (CP-02)

| 전체 정확도 | 보안 누락 | 일반 → 보안 | 일반 정확도 | 형식 오류 |
|---:|---:|---:|---:|---:|
|base | 전체 35.43% | 보안 누락 53/144 (36.81%) | 일반→보안 405/1843 (21.98%) | 일반 정확도 33.26% | 형식 오류 623

- 대표 문항 ID와 실제 업무 그룹, 모델이 선택한 그룹　
train-00048 card → invalid Should I keep waiting for my card to be delivered?
  응답 "No, you should not keep waiting for your card to be delivered. It's important to ensure that your card is delivered"
train-00053 card → invalid What can I do to track the card you sent me?
  응답 'To track the card you sent me, you can use the following methods:\n\n1. **Card Verification**: You can use'
train-00060 card → invalid I want to find out what happened to my new card?
  응답 'To find out what happened to your new card, I would need to know the specific details of the card, such as'
train-00080 card → invalid maximum how many days get the courier?
  응답 'The maximum number of days for which the courier can be used is 30 days.'
train-00091 card → transaction Is there a way to track the new card you sent me?
train-00093 card → invalid What do I need to do to get my new card which I have requested 2 weeks ago?
  응답 "To get your new card, you need to follow these steps:\n\n1. Go to the card issuing bank's website or"

- 이 오류가 업무에 미치는 영향과 우선순위 
전체 정확도가 33% 으로 낮고 일반 -> 보안이 개선해야 할 건수가 많으니 그걸 우선적으로 개선 하도록 노력합니다. 


## 2. 1차 학습 진단 (CP-04)

| 체크포인트 | 검증 Loss | 보안 누락 | 일반 → 보안 | 일반 정확도 | 형식 오류 |
|---|---:|---:|---:|---:|---:|
| R1_e3| Loss 0.01578  | 보안 누락 10/144 (6.94%) | 일반→보안 17/1843 (0.92%) | 일반 정확도 97.67% | 형식 오류 0

- 1차 학습 전체의 최대 GPU 할당량과 제약 충족 여부　12.852 Gib
- 비교 기준으로 정한 체크포인트와 근거. 최저 검증 Loss와도 비교하세요. 
통과 기준으로 정한 수치와 제일 근접해서 선정했습니다. 
r1_e2와 비교했을떄 둘다 정확도와 일반->보안 수치는 충족했지만 보안 누락은 둘다 충족못했는데 e2가 일반 ->보안 건수가 e3보다 적은대신에 보안누락은 e3와 비교했을떄 5%이상 차이가 나서 이걸 선정했고 e2의 검증 손실 Loss 0.01697 e3의 검증 손실 Loss 0.01578 로 e3에서 검증 손실이 감소한 것을 확인했습니다.
- 원본 대비 회복 1243건, 신규 오답 13건, 공통 오답40건
- 남은 오류의 문항 ID, 원문 단서, 추정 원인　transaction과 security를 구분 하는 문제에서 아직 구분하지 못하는 문제가 있어 보입니다. 특히 1파운드 관련으로 많은 것으로 보입니다. 
- 2차에서 검증할 개선 가설 초안


## 3. 지식 증류 적용 검토 (CP-05, 2차 학습 전)

| 비교 대상 | 보안 누락 | 일반 → 보안 | 일반 정확도 |
|---|---:|---:|---:|
| 1차 후보 | ___건 | ___건 | ___% |
| 제공된 교사 응답 | ___건 | ___건 | ___% |

- 교사가 바로잡은 사례와 새로 틀린 사례의 문항 ID 및 판단 차이　___
- 교사 응답을 학습에 사용할지 결정한 근거와 비교의 한계　___

## 4. 개선 가설 검증 (CP-05, 2차 학습 후)

**사전에 정한 비교 대상**　___ → ___

| 항목 | 1차 | 2차 | 변화 |
|---|---:|---:|---:|
| 보안 누락 | ___건 | ___건 | ___건 |
| 일반 → 보안 | ___건 | ___건 | ___건 |
| 일반 정확도 | ___% | ___% | ___%p |
| 학습 최대 GPU 할당량 | ___ GiB | ___ GiB | ___ GiB |

| 같은 검증 문항에서 확인한 변화 | 해소 | 새로 발생 |
|---|---:|---:|
| 전체 오답 | ___건 | ___건 |
| 보안 누락 | ___건 | ___건 |
| 일반 → 보안 | ___건 | ___건 |

- 대표 회복 사례와 신규 오답의 ID, 기존 예측과 달라진 점　___
- 학습 전에 정한 기준에 따른 가설 검증 결과와 한계　___
- 업무 기준을 충족한 항목과 미달한 항목　___

## 5. 독립 테스트와 최종 판단 (CP-06)

**테스트 전에 선택한 후보**　___

| 평가 | 보안 누락 건수 / 실제 보안 수 (비율) | 일반 → 보안 건수 / 실제 일반 수 (비율) | 일반 정확도 |
|---|---:|---:|---:|
| 검증 | ___ / ___ (___%) | ___ / ___ (___%) | ___% |
| 독립 테스트 | ___ / ___ (___%) | ___ / ___ (___%) | ___% |

- 데이터 규모 차이를 고려했을 때 검증에서 확인한 결과가 얼마나 유지되었는가? ___
- 13GiB 제약과 세 가지 업무 기준을 바탕으로 도입 또는 보류를 결정한 이유　___
- 추가 실험이 필요하다면 가장 먼저 확인할 위험 한 가지　___

**참고 결과**　`results/practice/` 아래의 `metrics/`, `runs/`, `changes/`, `hypothesis.json`, `candidate.json`, `metrics/final.json`

