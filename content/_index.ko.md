---
title: ''
summary: ''
date: 2026-05-06
type: landing

sections:
  # ─────────────────────────────────────────────────────────────────────────
  # NEWS (수상·논문 채택 등, 최신순)
  # ─────────────────────────────────────────────────────────────────────────
  - block: markdown
    id: news
    content:
      title: '뉴스'
      subtitle: ''
      text: |-
        <p class="text-sm font-semibold opacity-60 mb-3">2026년 11월 6일</p>

        <div class="grid gap-8 md:grid-cols-2 items-center">
          <div>
            <figure>
              <img src="/media/gallery/ack2026-award.webp"
                   alt="ACK 2026 행사 배너 앞에서 산학연협동우수상 상장을 든 주윤영 학부 인턴"
                   class="rounded-lg shadow-md w-full" />
              <figcaption class="text-xs text-center mt-2 opacity-75">
                ACK 2026 수상 후 — 주윤영 학부 인턴
              </figcaption>
            </figure>
          </div>
          <div>
            <p class="text-xl font-semibold mb-3">🏆 산학연협동우수상 수상</p>
            <p class="mb-2">
              <strong>우수논문상</strong><br/>
              ACK 2026 (한국정보처리학회 추계 학술발표대회)<br/>
              <span class="opacity-75">2026년 11월 6일, 서울</span>
            </p>
            <p class="mb-2">
              수상자: <strong>주윤영</strong> (한국기술교육대학교, 학부 인턴),
              장승연, 김수현, 이웅희 (한국에너지기술연구원)
            </p>
            <p class="text-sm opacity-90">
              논문: <em>밝기 밴드 투영을 이용한 C/SiC 복합재 잔류 실리콘 세그멘테이션</em>
            </p>
            <p class="mt-3">
              <a href="/publications/ack2026-csic-si-seg/" class="underline">논문 자세히 보기 →</a>
            </p>
          </div>
        </div>

        <hr class="my-10 opacity-20" />

        <p class="text-sm font-semibold opacity-60 mb-2">2026년 11월 3일</p>

        <p class="text-xl font-semibold mb-3">WSDM 2027 Findings 채택 🎉</p>
        <p class="mb-2">
          우리 연구가 <strong><a href="https://wsdm-conference.org/2027/" target="_blank" rel="noopener" class="underline">WSDM 2027</a></strong> Findings 트랙에
          채택되었습니다!
        </p>
        <ul class="mb-2">
          <li>한국정보과학회 최우수학술대회 / BK21 인정 IF=3</li>
          <li>채택률 합계 <strong>28.4%</strong>
            (main track 15.8%, findings track 12.6%)</li>
        </ul>
        <p class="text-sm opacity-90">
          논문: <em>Temporal Structural Entropy for Social Event Detection: When,
          Why, and at What Scale Temporal Information Helps</em><br/>
          이웅희(한국에너지기술연구원), 이재영, 김영훈(한양대학교) ·
          <span class="nowrap">2027년 2월 15-19일</span>, 홍콩
        </p>

        <hr class="my-10 opacity-20" />

        <p class="text-sm font-semibold opacity-60 mb-2">2026년 5월 21일</p>

        <p class="mb-1">
          🏆 <strong>동상</strong> — ASK 2026 학부생·고등학생 논문경진대회
          (한국정보처리학회 연차 학술발표대회, 강릉).
          수상자 <strong>최효은</strong> (충남대학교, 학부 인턴).
        </p>
        <p class="text-sm opacity-90">
          논문: <em>PEMFC 촉매 SEM 이미지 열화 분류에 대한 SHAP 및 CRAFT의 모델 구조별 비교 분석</em>
          · <a href="/publications/kips2026-shap-craft/" class="underline">자세히 보기 →</a>
        </p>
    design:
      columns: '1'

  # ─────────────────────────────────────────────────────────────────────────
  # ABOUT THE GROUP
  # ─────────────────────────────────────────────────────────────────────────
  - block: markdown
    id: about
    content:
      title: '소개'
      subtitle: 'Data · Analysis · Intelligence · System'
      text: |-
        **DAIS**는 한국에너지기술연구원(KIER) 에너지플랫폼연구실에 기반을 둔
        AI·데이터사이언스 연구 그룹입니다. 에너지·과학기술 연구에서 발생하는 복잡한 실제
        데이터를 연구의 출발점이자 검증 환경으로 삼아, 머신러닝, 과학문서 이해, 지식 기반
        추론, AI 에이전트 등 일반화 가능한 AI 방법론을 연구합니다. 특정 과제에만 적용되는
        일회성 솔루션을 넘어 다양한 과학·산업 문제로 확장할 수 있는 모델과 평가 방법,
        데이터 처리 파이프라인을 개발하고, 이를 학술적 성과와 실제 연구 도구로 연결하는
        것을 지향합니다.
    design:
      columns: '1'

  # ─────────────────────────────────────────────────────────────────────────
  # APPROACH (Data → Analysis → Intelligence → System)
  # ─────────────────────────────────────────────────────────────────────────
  - block: markdown
    id: approach
    content:
      title: 'Data → Analysis → Intelligence → System'
      subtitle: ''
      text: |-
        - **D — Data.** 비정형 문서(PDF, 보고서, 논문 등), 실험·공정 데이터 등
          연구 현장에서 발생하는 다양한 형태의 데이터를 수집·정리합니다.
        - **A — Analysis.** 문서의 구조 분석과 핵심 정보 추출, 실험·공정 데이터의
          전처리 등 후속 모델링이 가능한 형태로 데이터를 가공합니다.
        - **I — Intelligence.** 대규모 문서·데이터에 대한 분류·요약·검색·추천 모델링,
          실험·공정 데이터에 대한 예측·피팅 모델, 도메인 지식과 결합한 강건한 학습
          방법을 다룹니다.
        - **S — System.** 모델과 분석 결과를 다른 연구자가 자신의 데이터에 적용할 수
          있는 연구 도구로 만들고, 재현 가능한 분석 코드와 데이터 처리 파이프라인으로
          정리합니다.

        KIER 내부의 여러 부서, 그리고 외부 기관과 협력하여 연구를 진행하며, 개별 과제에
        국한되지 않고 다른 과제에서도 재사용 가능한 코드와 워크플로우의 형태로 정리하는
        것을 지향합니다.
    design:
      columns: '1'

  # ─────────────────────────────────────────────────────────────────────────
  # PROJECTS
  # ─────────────────────────────────────────────────────────────────────────
  - block: markdown
    id: projects
    content:
      title: '참여 연구 과제'
      subtitle: '현재 진행 중'
      text: |-
        - 배터리 제조공정 최적화를 위한 비접촉 초저함수율 측정 기술
        - 배터리 제조공정의 전주기 에너지 효율 솔루션 기술
        - 소재-공정 전주기 데이터 HUB 및 지능형 연구 설계 기반의 고성능 리튬 이차 전지 구현
        - 에너지 비용 15% 절감 건물·에너지 산업공정 설비 자율운전 국산 AI 에이전트 개발
        - 에너지 플랜트 운전 효율성 향상을 위한 통합 AI 예측 시스템 개발
        - 에너지 R&D 초융합을 위한 AI·계산과학 연구 체계 고도화
        - 청정수소 기술개발 정책지원 및 네트워크 기반 구축
        - AI 기반 에너지 소재 열화 예측 플랫폼 구축을 위한 첨단 분석 데이터 인프라 개발
        - AI 탐색설계 및 전주기 데이터 관리 기반 우주발사체용 초고온 내열 세라믹 소재 HUB 구축
    design:
      columns: '1'

  # ─────────────────────────────────────────────────────────────────────────
  # PUBLICATIONS
  # ─────────────────────────────────────────────────────────────────────────
  - block: markdown
    id: publications
    content:
      title: '연구 성과'
      subtitle: ''
      text: ''
    design:
      columns: '1'

  - block: collection
    id: pub-conference
    content:
      title: '국내 학술대회'
      filters:
        folders:
          - publications
        publication_type: 'paper-conference'
        exclude_featured: false
    design:
      view: citation

  - block: collection
    id: pub-software
    content:
      title: '소프트웨어 저작권'
      filters:
        folders:
          - publications
        publication_type: 'software'
        exclude_featured: false
    design:
      view: citation

  - block: collection
    id: pub-media
    content:
      title: '기고·언론'
      filters:
        folders:
          - publications
        publication_type: 'article-magazine'
        exclude_featured: false
    design:
      view: citation

  # ─────────────────────────────────────────────────────────────────────────
  # MEMBERS
  # ─────────────────────────────────────────────────────────────────────────
  - block: markdown
    id: members
    content:
      title: '구성원'
      subtitle: ''
      text: |-
        ### 연구책임자

        <div class="media-wide flex justify-center mt-6 mb-12">
          <div class="text-center w-56">
            <img src="/media/authors/woongheelee.webp" alt="이웅희"
                 class="rounded-full w-32 h-32 object-cover mx-auto mb-4 shadow-md" />
            <h4 class="text-xl font-semibold mb-1">이웅희, Ph.D.</h4>
            <p class="text-sm opacity-75 mb-2">선임연구원</p>
            <p class="text-sm">
              한국에너지기술연구원<br/>
              에너지플랫폼연구실
            </p>
            <p class="text-sm mt-2">
              <a href="mailto:woongheelee&#64;kier&#46;re&#46;kr">메일</a> ·
              <a href="https://woongheelee.github.io/" target="_blank" rel="noopener">CV ↗</a>
            </p>
          </div>
        </div>

        ### 학부 인턴

        <div class="media-wide flex flex-wrap justify-center gap-10 mt-6 mb-12">
          <div class="text-center w-56">
            <img src="/media/authors/jinsu.webp" alt="김진수"
                 class="rounded-full w-32 h-32 object-cover mx-auto mb-4 shadow-md" />
            <h4 class="text-xl font-semibold mb-1">김진수</h4>
            <p class="text-sm opacity-75 mb-2">학부 인턴 <span class="nowrap">(2026-12 ~ 2027-06)</span></p>
            <p class="text-sm">
              충남대학교<br/>
              인공지능학과<br/>
              <span class="opacity-75">RAG, 뉴럴 메모리</span>
            </p>
            <p class="text-sm mt-2">
              <a href="https://github.com/dev-jake-kim" target="_blank" rel="noopener"
                 class="hover:underline">GitHub ↗</a>
            </p>
          </div>
        </div>

        ### 이전 구성원

        <div class="media-wide flex flex-wrap justify-center gap-10 mt-6">
          <div class="text-center w-56">
            <img src="/media/authors/dongwan.webp" alt="유동완"
                 class="rounded-full w-32 h-32 object-cover mx-auto mb-4 shadow-md" />
            <h4 class="text-xl font-semibold mb-1">유동완</h4>
            <p class="text-sm opacity-75 mb-2">학부 인턴 <span class="nowrap">(2026-07 ~ 2026-12)</span></p>
            <p class="text-sm">
              충남대학교<br/>
              인공지능학과<br/>
              <span class="opacity-75">LLM 구조설계, 머신 언러닝</span>
            </p>
            <p class="text-sm mt-2">
              <a href="https://github.com/peradura" target="_blank" rel="noopener"
                 class="hover:underline">GitHub ↗</a>
            </p>
          </div>

          <div class="text-center w-56">
            <img src="/media/authors/yunyeong.webp" alt="주윤영"
                 class="rounded-full w-32 h-32 object-cover mx-auto mb-4 shadow-md" />
            <h4 class="text-xl font-semibold mb-1">주윤영</h4>
            <p class="text-sm opacity-75 mb-2">학부 인턴 <span class="nowrap">(2026-07 ~ 2026-12)</span></p>
            <p class="text-sm">
              한국기술교육대학교<br/>
              컴퓨터공학부<br/>
              <span class="opacity-75">컴퓨터 비전</span>
            </p>
            <p class="text-sm mt-2 opacity-75">
              ACK 2026 산학연협동우수상 수상
            </p>
            <p class="text-sm mt-2">
              <a href="https://github.com/dragonju02" target="_blank" rel="noopener"
                 class="hover:underline">GitHub ↗</a>
            </p>
          </div>

          <div class="text-center w-56">
            <img src="/media/authors/hyoeun.webp" alt="최효은"
                 class="rounded-full w-32 h-32 object-cover mx-auto mb-4 shadow-md" />
            <h4 class="text-xl font-semibold mb-1">최효은</h4>
            <p class="text-sm opacity-75 mb-2">학부 인턴 <span class="nowrap">(2026-03 ~ 2026-06)</span></p>
            <p class="text-sm">
              충남대학교<br/>
              컴퓨터융합학부<br/>
              <span class="opacity-75">컴퓨터 비전 · XAI</span>
            </p>
            <p class="text-sm mt-2 opacity-75">
              ASK 2026 학부생·고등학생 논문경진대회 동상 수상
            </p>
            <p class="text-sm mt-2">
              <a href="https://github.com/hekengi" target="_blank" rel="noopener">GitHub ↗</a>
            </p>
          </div>
        </div>

    design:
      columns: '1'

  # ─────────────────────────────────────────────────────────────────────────
  # GALLERY TEASER
  # ─────────────────────────────────────────────────────────────────────────
  - block: markdown
    content:
      title: '갤러리'
      subtitle: ''
      text: |-
        <div class="grid gap-8 md:grid-cols-2 items-center">
          <div>
            <figure>
              <img src="/media/gallery/ack2026-group.webp"
                   alt="ACK 2026 행사 배너 앞의 주윤영, 이웅희, 유동완"
                   class="rounded-lg shadow-md w-full" />
              <figcaption class="text-xs text-center mt-2 opacity-75">
                (왼쪽부터) 주윤영, 이웅희, 유동완
              </figcaption>
            </figure>
          </div>
          <div>
            <p class="text-xl font-semibold mb-2">ACK 2026 — 서울</p>
            <p class="opacity-75 mb-4">2026년 11월</p>
            <p><a href="/gallery/" class="underline">갤러리 전체 보기 →</a></p>
          </div>
        </div>
    design:
      columns: '1'

  # ─────────────────────────────────────────────────────────────────────────
  # CONTACT
  # ─────────────────────────────────────────────────────────────────────────
  - block: markdown
    id: contact
    content:
      title: '연락처'
      subtitle: ''
      text: |-
        <p>한국에너지기술연구원 · 대전광역시 유성구 가정로 152 (34129)<a
        href="https://map.naver.com/p/search/%ED%95%9C%EA%B5%AD%EC%97%90%EB%84%88%EC%A7%80%EA%B8%B0%EC%88%A0%EC%97%B0%EA%B5%AC%EC%9B%90" target="_blank" rel="noopener" class="map-chip"
        title="네이버 지도에서 보기"><img src="/media/icons/naver-map.webp" width="96"
        height="96" alt="네이버 지도에서 보기" loading="lazy" /></a><a
        href="https://map.kakao.com/?q=%ED%95%9C%EA%B5%AD%EC%97%90%EB%84%88%EC%A7%80%EA%B8%B0%EC%88%A0%EC%97%B0%EA%B5%AC%EC%9B%90" target="_blank" rel="noopener" class="map-chip"
        title="카카오맵에서 보기"><img src="/media/icons/kakao-map.webp" width="96"
        height="96" alt="카카오맵에서 보기" loading="lazy" /></a></p>

        <p>
        <a href="mailto:woongheelee&#64;kier&#46;re&#46;kr" class="inline-flex items-center gap-1 underline">메일 보내기 ↗</a>
        <span class="mx-2 opacity-60" aria-hidden="true">·</span>
        <a href="https://calendar.google.com/calendar/embed?src=gongdol2pooh%40gmail.com&ctz=Asia%2FSeoul" target="_blank" rel="noopener" class="inline-flex items-center gap-1 underline">미팅·논의 가능 시간대 보기 ↗</a>
        </p>

        미팅이나 공동연구 논의가 필요하시면 메일로 연락 바랍니다.

        **학연협동과정·인턴 지원 문의**

        학연협동과정(석·박사) 진학, 학부 인턴, 장기현장실습에 관심 있는 분은 CV,
        성적증명서, 연구계획서를 메일로 보내주세요.
    design:
      columns: '1'

  # ─────────────────────────────────────────────────────────────────────────
  # PARTNERS (협력 기관, 학교 이름 가나다순)
  # ─────────────────────────────────────────────────────────────────────────
  - block: markdown
    id: partners
    content:
      title: '협력 기관'
      subtitle: ''
      text: |-
        <div class="not-prose partner-strip media-wide">
          <a class="partner" href="https://plus.cnu.ac.kr/" target="_blank" rel="noopener">
            <span class="partner-mark"><img src="/media/partners/cnu.webp" alt="충남대학교" width="417" height="144" loading="lazy" /></span>
          </a>
          <a class="partner" href="https://www.koreatech.ac.kr/" target="_blank" rel="noopener">
            <span class="partner-mark"><img src="/media/partners/koreatech.webp" alt="한국기술교육대학교" width="445" height="144" loading="lazy" /></span>
          </a>
          <div class="partner-item">
            <a class="partner" href="https://www.hanyang.ac.kr/" target="_blank" rel="noopener">
              <span class="partner-mark"><img src="/media/partners/hanyang.webp" alt="한양대학교" width="708" height="144" loading="lazy" /></span>
            </a>
            <p class="partner-note"><a href="https://nongaussian.github.io/" target="_blank" rel="noopener">빅데이터마이닝연구실</a><a href="https://github.com/hyerica-bdml" target="_blank" rel="noopener">GitHub</a></p>
          </div>
        </div>
    design:
      columns: '1'
---
