# 트랜스포머를 만든 사람이, 트랜스포머로 가장 크게 이긴 곳으로 갔다

> 묘수의관점 · 분석 노트
> 작성일 2026-06-18 · 주제: Noam Shazeer, 구글 → OpenAI

한 줄 요약: **구글이 "OpenAI를 따라잡으라"고 27억 달러를 들여 데려온 사람이, 2년도 못 채우고 그 OpenAI로 건너갔다.** 그리고 그가 OpenAI에서 맡은 자리는 — 하필 — *아키텍처 연구 총괄*이다.

---

## 사실 확정표 (확정 / 추정 구분)

콘텐츠에서 단정과 추정을 섞으면 신뢰가 무너진다. 이번 건은 발표 직후 빠르게 정보가 갱신됐으니, 다음 선을 분명히 긋고 간다.

| 항목 | 상태 | 내용 |
|---|---|---|
| 6/18 구글 이탈·OpenAI 합류 | **확정** | 본인 X 게시 · CNBC · Reuters · The Information |
| 구글 내 직책 | **확정** | VP of Engineering 겸 Gemini technical **co-lead** |
| OpenAI 직책 | **확정** | OpenAI CRO Mark Chen이 직접 "**lead for architecture research**"로 발표 |
| 2024년 27억 달러 딜 | **확정** | Character.AI 기술 라이선싱 + 창업자·연구진 복귀(사실상 역인수) |
| 본인 현금화 규모 | **확정** | Character.AI 지분에서 약 **7.5억~10억 달러**(≈1조 원대) |
| OpenAI 연내 IPO | **뉘앙스** | "상장 논의"는 사실이나, Altman은 "타이밍에 집중 안 한다"는 입장 — 중반기 상장은 어렵고 연말 가능성이 더 높게 거론됨 |

> 처음엔 "OpenAI 역할 미공개"였지만, 발표 당일 Mark Chen의 공개 멘트로 **직책이 확정**됐다. 이 한 줄이 이번 분석의 무게중심을 바꾼다. 더 이상 "왜 이 사람을 데려갔나"가 추정의 영역이 아니라, OpenAI가 *직책 이름으로* 답을 내놓았기 때문이다.

---

## 起 — 트랜스포머를 그린 사람

1994년 IMO 만점 금메달. 2000년, 창업 2년 차의 작은 구글에 합류. 검색 철자교정과 AdSense 알고리즘을 거쳐, 2017년 **"Attention Is All You Need"** 8인 공저자가 된다.

지금의 GPT·Gemini·Claude·Llama는 전부 이 논문의 트랜스포머 위에 서 있다. 그는 **현대 AI의 엔진 설계도를 그린 사람** 중 하나다. 그리고 중요한 건 — 그가 그 뒤로도 *엔진을 더 빠르고 싸게 돌리는* 쪽을 팠다는 점이다. MoE(Mixture-of-Experts), multi-query attention, efficient decoding. 화제성은 적지만 모든 대형 모델의 추론 비용을 좌우하는 영역. 이게 結에서 다시 등장한다.

## 承 — 떠나서 만든 챗봇, 그리고 27억 달러의 귀환

구글이 사내 대화형 모델(Meena → LaMDA 계열)을 공개하지 않자, 답답함을 안고 2021년 퇴사해 **Character.AI**를 창업한다. ChatGPT보다 먼저 대중 앞에 선 대화형 AI였다.

그러다 2024년, 구글이 약 **27억 달러**를 들여 Character.AI의 기술을 라이선싱하고 그를 비롯한 핵심 인력을 다시 데려온다. 형식은 라이선싱이지만, 업계는 이를 "껍데기만 남긴 인수"로 읽었다. 복귀한 그는 **Gemini의 공동 리드**가 되어, ChatGPT와의 격차를 좁히는 핵심 인물로 평가받는다.

즉 그는 구글이 'OpenAI를 잡으라'며 천문학적 돈을 주고 장전한 무기였다.

## 轉 — 그 무기가 적진으로 넘어가다

2026년 6월 18일, 반전. **OpenAI를 잡으라고 데려온 사람이, 그 OpenAI로 갔다.**

트랜스포머를 *발명한 곳*(구글)에서, 그 발명으로 *가장 크게 성공한 곳*(OpenAI)으로 본인이 직접 건너가는 그림. 27억 달러짜리 리텐션은 2년을 못 버텼다. 그리고 이 이동은 OpenAI가 상장 시나리오를 입에 올리기 시작한 시점과 겹친다. (단, Altman 본인은 "타이밍에 집중하지 않는다"며 연내 상장설을 눌러두고 있다 — 여기서 한 발 빼고 말해야 정확하다.)

여기서 종전 보도와 결정적으로 달라진 한 줄: OpenAI CRO **Mark Chen**이 그를 "**lead for architecture research**(아키텍처 연구 총괄)"로 공개 발표했다. "스타 영입"이 아니라 **직무가 박힌 영입**이다.

## 結 — 묘수는 어디에 놓였나

바둑에서 묘수는 돌이 놓인 *위치*가 아니라, 그 한 수가 바꾸는 *판 전체의 방향*에서 드러난다. 이번 건의 묘수는 "Shazeer가 옮겼다"가 아니다. 진짜 수는 **OpenAI가 그를 '아키텍처 연구 총괄'이라는 이름으로 앉힌 것** 자체다.

**1. 돈으로 못 묶는 단계에 들어섰다.**
이미 Character.AI 딜로 1조 원대를 현금화한 사람이다. 27억 달러 리텐션이 안 통했다는 건, 최상위 연구자는 연봉이 아니라 *가장 야심 찬 작업 + 지분 업사이드 + 영향력*으로 움직인다는 신호다. 인재 전쟁의 축이 '연봉'에서 '미션·지분'으로 넘어간 단면.

**2. 상징성이 실제 타격보다 크다.**
구글은 짧은 감사 성명으로 담담히 보냈다. 하지만 Gemini 공동 리드를, 상장을 입에 올리는 OpenAI에 내준 그림 자체가 메시지다. 시장이 읽는 건 숫자가 아니라 *방향성*이고, 이 장면은 무게추가 OpenAI 쪽으로 기운 것처럼 보이게 만든다.

**3. 진짜 관전 포인트 — 그래서 OpenAI는 무엇을 사려 한 건가.**
직책이 답을 줬다. *아키텍처와 효율성*. Mark Chen이 환영사에서 콕 집은 것도 transformers·MoE·efficient decoding이다. 이건 단순 스타 영입이 아니라, **"트랜스포머 스케일링 그다음"에 베팅하겠다**는 포석으로 읽을 수 있다.
지금까지 프런티어 경쟁은 사실상 *같은 아키텍처를 더 크게* 키우는 싸움이었다. 트랜스포머 자체를 설계한 사람을 '아키텍처 총괄'로 앉혔다는 건, OpenAI가 *다음 도약은 규모가 아니라 구조에서 나온다*고 보기 시작했다는 신호일 수 있다. — 트랜스포머를 만든 사람에게 "트랜스포머 다음"을 맡긴 셈.

**4. 구글에게 더 무서운 질문.**
"왜 떠났나"보다 무서운 질문은 이거다 — **"그가 떠나도 괜찮을 만큼 Gemini가 자생력을 얻은 건가, 아니면 내부에 균열이 있나."** 둘 중 어느 쪽이냐가 진짜 정보값이다. 보도는 아직 답하지 않았다. 이건 며칠 더 지켜봐야 할 빈칸으로 남겨둔다.

---

### 한 문장 결론

> 진짜 묘수는 *사람의 이동*이 아니라 *직책의 선택*이었다. OpenAI는 트랜스포머를 만든 사람을 데려와 "트랜스포머 다음"을 맡겼고 — 그 한 수로, 이 경쟁이 **'누가 더 크게 키우나'에서 '누가 다음 구조를 먼저 그리나'로** 옮겨갈 수 있음을 시장에 흘렸다.

---

### 출처

- Mark Chen (OpenAI CRO), X — Shazeer를 "lead for architecture research"로 발표: https://x.com/markchen90/status/2067402457500758375
- CNBC — "Google Gemini co-lead Noam Shazeer leaves for OpenAI": https://www.cnbc.com/2026/06/18/google-gemini-co-lead-noam-shazeer-leaves-for-openai.html
- The Information — "Star Google AI Researcher Shazeer Joins OpenAI": https://www.theinformation.com/articles/star-google-ai-researcher-shazeer-joins-openai
- Neowin — "Google Gemini co-lead Noam Shazeer is leaving for OpenAI": https://www.neowin.net/news/google-gemini-co-lead-noam-shazeer-is-leaving-for-openai/
- PYMNTS — "Google Reportedly Spent $2.7 Billion to Rehire Character.AI Founder": https://www.pymnts.com/artificial-intelligence-2/2024/google-reportedly-spent-2-7-billion-to-rehire-character-ai-founder/
- Crypto Briefing — "OpenAI IPO unlikely by mid-2026, Altman not focused on timing": https://cryptobriefing.com/openai-ipo-unlikely-by-mid-2026-altman-not-focused-on-timing/
- Wikipedia — Noam Shazeer: https://en.wikipedia.org/wiki/Noam_Shazeer
