# Reflex Documentation Guide

This file helps Claude Code navigate the documentation structure.

```
docs
├── advanced_onboarding
│   ├── code_structure.md                    # Reflex 앱을 모듈과 패키지로 구조화하는 방법
│   ├── configuration.md                     # rxconfig.py, 환경변수, CLI를 통한 앱 설정 방법
│   └── how-reflex-works.md                  # Reflex의 프론트엔드/백엔드 아키텍처 동작 원리
├── ai_builder
│   ├── apis.md                              # 외부 REST/GraphQL API와 연동하는 방법
│   ├── app_lifecycle
│   │   ├── copy_app.md                      # Reflex Build에서 앱을 복제하는 기능
│   │   ├── deploy_app.md                    # Reflex Build에서 Reflex Cloud로 앱 배포
│   │   ├── download_app.md                  # Reflex Build 프로젝트를 로컬로 다운로드
│   │   ├── fork_app.md                      # 기존 앱을 포크하여 자신만의 버전으로 생성
│   │   ├── general.md                       # 앱 이름, ID, 삭제 등 일반 설정 관리
│   │   └── share_app.md                     # 배포 없이 앱을 공유 링크로 공유하는 기능
│   ├── features
│   │   ├── automated_testing.md             # AI가 자동으로 앱의 버그와 문제를 테스트
│   │   ├── connect_to_github.md             # GitHub 연동으로 진행 상황 저장 및 버전 관리
│   │   ├── customization.md                 # 앱의 색상, 타이포그래피, 테마 스타일 커스터마이징
│   │   ├── editor_modes.md                  # 에디터 모드와 AI 변경사항 비교를 위한 Diff 모드
│   │   ├── file_tree.md                     # 프로젝트 파일과 폴더를 관리하는 파일 트리 기능
│   │   ├── ide.md                           # Monaco Editor 기반 브라우저 내 IDE 기능
│   │   ├── image_as_prompt.md               # 이미지를 프롬프트로 사용하여 앱 생성
│   │   ├── installing_external_packages.md  # 외부 Python 패키지 설치 방법
│   │   ├── integration_shortcut.md          # 데이터베이스, OpenAI 등 외부 서비스 연동 바로가기
│   │   ├── knowledge.md                     # AI Builder가 참조할 컨텍스트와 규칙 추가
│   │   ├── restore_checkpoint.md            # 이전 상태로 앱을 롤백하는 체크포인트 복원 기능
│   │   └── secrets.md                       # API 키, 토큰 등 민감한 정보를 안전하게 저장
│   ├── figma.md                             # Figma 통합 (Coming Soon)
│   ├── files.md                             # AI Builder 지원 파일 형식 및 업로드 방법
│   ├── images.md                            # 이미지 업로드 및 앱 내 이미지 사용 방법
│   ├── integrations
│   │   ├── mcp_installation.md              # MCP 서버 설치 및 AI 도구(Claude, Windsurf 등) 연동
│   │   ├── mcp_overview.md                  # Model Context Protocol(MCP) 통합 개요
│   │   └── overview.md                      # AI Builder 통합 페이지 렌더링
│   ├── overview
│   │   ├── best_practices.md                # AI Builder 효과적 사용을 위한 모범 사례 가이드
│   │   ├── templates.md                     # Reflex Build의 인증된 템플릿 사용 방법
│   │   ├── tutorial.md                      # AI Builder로 첫 번째 대시보드 앱 만들기 튜토리얼
│   │   └── what_is_reflex_build.md          # Reflex Build AI 플랫폼 소개 및 주요 기능
│   ├── python_libraries.md                  # AI Builder에서 Python 라이브러리 직접 사용 방법
│   ├── urls.md                              # URL로 디자인 복사 또는 콘텐츠 스크래핑 방법
│   └── webhooks.md                          # 외부 서비스로 데이터를 전송하는 웹훅 사용법
├── api-reference
│   ├── browser_javascript.md                # Reflex 앱에서 커스텀 JavaScript 실행 방법
│   ├── browser_storage.md                   # 브라우저 쿠키와 로컬 스토리지(rx.Cookie, rx.LocalStorage) 사용법
│   ├── cli.md                               # Reflex CLI 명령어(init, run, deploy 등) 참조
│   ├── event_triggers.md                    # on_focus, on_blur, on_change 등 이벤트 트리거 설명
│   ├── plugins.md                           # Reflex 플러그인 시스템과 Sitemap, Tailwind 등 내장 플러그인
│   ├── special_events.md                    # console_log, redirect, download 등 특수 이벤트
│   ├── utils.md                             # run_in_thread 등 Reflex 유틸리티 함수
│   └── var_system.md                        # Var 시스템과 Python에서 JavaScript 표현식 변환
├── api-routes
│   └── overview.md                          # FastAPI/Starlette로 백엔드 API 확장하는 API Transformer
├── assets
│   ├── overview.md                          # assets 폴더의 정적 파일 참조 및 rx.asset 사용법
│   └── upload_and_download_files.md         # 파일 업로드와 다운로드 처리 방법
├── authentication
│   └── authentication_overview.md           # Reflex 앱 인증 구현 방법(Local Auth, Google Auth 등)
├── client_storage
│   └── overview.md                          # 브라우저 로컬 스토리지로 세션 간 상태 유지 방법
├── components
│   ├── conditional_rendering.md             # rx.cond를 사용한 조건부 렌더링 방법
│   ├── html_to_reflex.md                    # HTML/CSS를 Reflex Build로 Reflex 코드로 변환
│   ├── props.md                             # 컴포넌트 props 작동 방식과 공통/스타일 props 설명
│   └── rendering_iterables.md               # rx.foreach로 리스트 데이터를 동적으로 렌더링
├── custom-components
│   ├── command-reference.md                 # reflex component CLI 명령어(init, build, share) 참조
│   ├── overview.md                          # 커스텀 컴포넌트 생성, 테스트, PyPI 배포 방법
│   └── prerequisites-for-publishing.md      # PyPI 계정 생성 및 API 토큰 설정 방법
├── database
│   ├── overview.md                          # SQLModel/SQLAlchemy 기반 ORM과 데이터베이스 연결
│   ├── queries.md                           # 세션을 통한 데이터베이스 쿼리(SELECT, INSERT 등)
│   ├── relationships.md                     # Foreign Key를 사용한 테이블 간 관계 정의
│   └── tables.md                            # rx.Model로 데이터베이스 테이블 및 컬럼 타입 정의
├── enterprise
│   ├── ag_chart.md                          # 인터랙티브 차트와 데이터 시각화를 위한 AG Chart 라이브러리
│   ├── ag_grid
│   │   ├── aligned-grids.md                 # 여러 AG Grid를 동기화하여 정렬하는 방법
│   │   ├── cell-selection.md                # AG Grid에서 셀 선택 및 범위 선택 기능 사용법
│   │   ├── column-defs.md                   # AG Grid 컬럼 정의 및 기본 속성 설정 방법
│   │   ├── index.md                         # AG Grid 컴포넌트 개요와 기본 사용법
│   │   ├── model-wrapper.md                 # 데이터베이스 모델을 AG Grid와 연동하는 유틸리티
│   │   ├── pivot-mode.md                    # AG Grid의 피벗 모드로 데이터를 재구성하는 방법
│   │   ├── theme.md                         # AG Grid 테마(quartz, alpine, balham, material) 설정
│   │   └── value-transformers.md            # AG Grid에서 값 변환(value_getter, value_formatter) 사용법
│   ├── built-with-reflex.md                 # "Built with Reflex" 배지 표시 및 제거 설정
│   ├── components.md                        # Reflex Enterprise 컴포넌트 목록과 링크
│   ├── drag-and-drop.md                     # react-dnd 기반 드래그 앤 드롭 기능 구현(rxe.dnd)
│   ├── mantine
│   │   ├── autocomplete.md                  # 사용자 입력에 따른 자동완성 제안 컴포넌트
│   │   ├── collapse.md                      # 콘텐츠를 접고 펼 수 있는 컴포넌트
│   │   ├── combobox.md                      # 드롭다운 목록에서 옵션 선택 컴포넌트
│   │   ├── index.md                         # Reflex Enterprise에서 사용 가능한 Mantine 컴포넌트 목록
│   │   ├── json-input.md                    # JSON 데이터 입력 및 검증 컴포넌트
│   │   ├── loading-overlay.md               # 로딩 상태를 표시하는 오버레이 컴포넌트
│   │   ├── multi-select.md                  # 여러 항목을 선택할 수 있는 드롭다운 컴포넌트
│   │   ├── number-formatter.md              # 숫자 포맷팅(통화, 천 단위 구분) 컴포넌트
│   │   ├── pill.md                          # 태그나 레이블을 표시하는 작은 UI 컴포넌트
│   │   ├── ring-progress.md                 # 원형 진행률 표시 컴포넌트
│   │   ├── semi-circle-progress.md          # 반원형 진행률 표시 컴포넌트
│   │   ├── spoiler.md                       # 콘텐츠를 숨기고 펼칠 수 있는 스포일러 컴포넌트
│   │   ├── tags-input.md                    # 태그를 입력하고 관리하는 컴포넌트
│   │   ├── timeline.md                      # 이벤트나 단계를 시간순으로 표시하는 컴포넌트
│   │   └── tree.md                          # 계층적 데이터를 트리 구조로 표시하는 컴포넌트
│   ├── map
│   │   └── index.md                         # Leaflet 기반 인터랙티브 지도 컴포넌트
│   ├── overview.md                          # Reflex Enterprise 패키지 소개 및 설치 방법
│   ├── react_flow
│   │   ├── basic_flow.md                    # React Flow로 간단한 플로우 다이어그램 만드는 예제
│   │   ├── components.md                    # React Flow 주요 컴포넌트(Provider, Flow, Background) 문서
│   │   ├── edges.md                         # React Flow에서 엣지 정의 및 스타일링 방법
│   │   ├── examples.md                      # React Flow 인터랙티브 예제(노드 동적 추가 등)
│   │   ├── hooks.md                         # React Flow 인스턴스와 상호작용하는 API 훅
│   │   ├── interactivity.md                 # React Flow에서 노드/엣지 선택 및 연결 이벤트 처리
│   │   ├── nodes.md                         # React Flow에서 노드 정의 및 커스터마이징 방법
│   │   ├── overview.md                      # React Flow 핵심 개념(노드, 핸들, 엣지, 뷰포트) 설명
│   │   ├── theming.md                       # React Flow의 CSS 변수와 스타일 커스터마이징
│   │   └── utils.md                         # React Flow 경로 계산 및 그래프 유틸리티 함수
│   └── single-port-proxy.md                 # 단일 포트로 프론트엔드와 백엔드를 배포하는 설정
├── events
│   ├── background_events.md                 # UI를 블로킹하지 않는 백그라운드 이벤트 핸들러
│   ├── chaining_events.md                   # 이벤트 핸들러 간 호출 및 이벤트 체이닝
│   ├── decentralized_event_handlers.md      # State 클래스 외부에서 이벤트 핸들러 정의하는 방법
│   ├── event_actions.md                     # 이벤트 처리 시 DOM 동작 제어(prevent_default, throttle, debounce)
│   ├── event_arguments.md                   # 이벤트 핸들러에 인자 전달하는 방법
│   ├── events_overview.md                   # 이벤트 트리거와 이벤트 핸들러 개요
│   ├── page_load_events.md                  # 페이지 로드 시 실행되는 on_load 이벤트 설정 방법
│   ├── setters.md                           # set_VARNAME으로 상태 변수를 설정하는 내장 세터
│   ├── special_events.md                    # 브라우저 알림(window_alert) 등 특수 이벤트 사용법
│   └── yield_events.md                      # yield로 이벤트 핸들러 내에서 여러 UI 업데이트 전송
├── getting_started
│   ├── basics.md                            # 컴포넌트, 상태, 이벤트 등 Reflex 기본 개념
│   ├── chatapp_tutorial.md                  # OpenAI를 사용한 AI 채팅 앱 만들기 튜토리얼
│   ├── dashboard_tutorial.md                # 데이터 입력과 그래프가 있는 대시보드 만들기 튜토리얼
│   ├── installation.md                      # Reflex 설치 방법(uv, pip, 가상환경)
│   ├── introduction.md                      # Reflex 프레임워크 소개 및 목표(Pure Python, 배터리 포함)
│   ├── open_source_templates.md             # 커뮤니티가 만든 오픈소스 템플릿 갤러리
│   └── project-structure.md                 # Reflex 프로젝트 디렉토리 구조(.web, assets, rxconfig.py)
├── hosting
│   ├── adding-members.md                    # Reflex Cloud 프로젝트에 팀 멤버 추가하는 방법
│   ├── app-management.md                    # Reflex Cloud에서 앱 중지, 삭제 등 관리 방법
│   ├── billing.md                           # Reflex Cloud의 시트 및 컴퓨트 요금 청구 개요
│   ├── compute.md                           # Reflex Cloud의 초당 컴퓨트 요금 및 사용량 모니터링
│   ├── config_file.md                       # cloud.yml 설정 파일로 Reflex Cloud 배포 구성
│   ├── custom-domains.md                    # Enterprise 티어에서 커스텀 도메인 설정 방법
│   ├── databricks.md                        # Databricks Apps 플랫폼에 Reflex 앱 배포 가이드
│   ├── deploy-quick-start.md                # Reflex Cloud로 앱 배포하는 빠른 시작 가이드
│   ├── deploy-with-github-actions.md        # GitHub Actions로 Reflex Cloud 자동 배포
│   ├── logs.md                              # Reflex Cloud에서 앱 로그와 배포 히스토리 확인
│   ├── machine-types.md                     # CPU/RAM 조합인 VMType으로 앱 스케일링
│   ├── regions.md                           # 전 세계 18개 리전에서 앱 배포 위치 선택
│   ├── secrets-environment-vars.md          # 환경 변수와 시크릿을 CLI/UI로 관리
│   ├── self-hosting.md                      # 자체 서버에서 Reflex 앱 호스팅하는 방법
│   └── tokens.md                            # CLI 인증 및 GitHub Actions용 API 토큰 생성
├── library
│   ├── data-display
│   │   ├── avatar.md                        # 사용자 프로필 이미지나 이니셜 표시 컴포넌트
│   │   ├── badge.md                         # 항목 상태를 강조하는 배지 컴포넌트
│   │   ├── callout-ll.md                    # 사용자 주의를 끄는 callout 저수준 컴포넌트(root, icon, text)
│   │   ├── callout.md                       # 사용자 주의를 끄는 알림 메시지 컴포넌트
│   │   ├── code_block.md                    # 구문 강조와 줄 번호가 있는 코드 표시 컴포넌트
│   │   ├── data_list.md                     # 키-값 쌍으로 메타데이터를 표시하는 DataList 컴포넌트
│   │   ├── icon.md                          # Lucide 아이콘 라이브러리 기반 아이콘 컴포넌트
│   │   ├── list.md                          # 순서 있는/없는 리스트를 표시하는 컴포넌트
│   │   ├── moment.md                        # 날짜와 상대 시간을 표시하는 react-moment 래퍼 컴포넌트
│   │   ├── progress.md                      # 작업 진행 상태를 시각적으로 표시하는 컴포넌트
│   │   ├── scroll_area.md                   # 커스텀 스타일의 크로스 브라우저 스크롤 영역 컴포넌트
│   │   └── spinner.md                       # 로딩 중 상태를 표시하는 애니메이션 컴포넌트
│   ├── disclosure
│   │   ├── accordion.md                     # 접고 펼 수 있는 콘텐츠 섹션 컴포넌트
│   │   ├── segmented_control.md             # 상호 배타적인 값 간 전환을 위한 세그먼트 컨트롤
│   │   └── tabs.md                          # 탭으로 구분된 콘텐츠를 전환하는 컴포넌트
│   ├── dynamic-rendering
│   │   ├── auto_scroll.md                   # 새 콘텐츠 추가 시 자동으로 맨 아래로 스크롤하는 컴포넌트
│   │   ├── cond.md                          # 조건에 따라 컴포넌트를 렌더링하는 rx.cond
│   │   ├── foreach.md                       # 상태 변수의 리스트를 동적으로 렌더링하는 rx.foreach
│   │   └── match.md                         # rx.cond의 대안으로 여러 조건을 처리하는 패턴 매칭
│   ├── forms
│   │   ├── button.md                        # 클릭 이벤트를 트리거하는 버튼 컴포넌트
│   │   ├── checkbox.md                      # 체크박스 입력 컴포넌트와 on_change 이벤트
│   │   ├── form-ll.md                       # 폼 필드, 라벨, 유효성 검사를 위한 저수준 폼 컴포넌트
│   │   ├── form.md                          # 폼 필드, 라벨, 유효성 검사를 위한 폼 컴포넌트
│   │   ├── input-ll.md                      # Radix text field 기반 입력 컴포넌트(slot 포함)
│   │   ├── input.md                         # 사용자 텍스트 입력을 받는 input 컴포넌트
│   │   ├── radio_group.md                   # 하나만 선택 가능한 라디오 버튼 그룹
│   │   ├── select-ll.md                     # 드롭다운 선택을 위한 저수준 select 컴포넌트(그룹, 분리자 지원)
│   │   ├── select.md                        # 드롭다운 목록에서 옵션을 선택하는 컴포넌트
│   │   ├── slider.md                        # 범위에서 값을 선택하는 슬라이더 컴포넌트
│   │   ├── switch.md                        # 체크박스 대안으로 토글 스위치 컴포넌트
│   │   ├── text_area.md                     # 여러 줄 텍스트 입력을 위한 컴포넌트
│   │   └── upload.md                        # 파일 업로드 기능 구현 방법
│   ├── graphing
│   │   ├── charts
│   │   │   ├── areachart.md                 # 영역 채우기로 데이터를 시각화하는 Recharts 컴포넌트
│   │   │   ├── barchart.md                  # 막대 그래프로 범주형 데이터를 표시하는 컴포넌트
│   │   │   ├── composedchart.md             # 여러 차트(area, line, bar)를 합성하여 표시하는 컴포넌트
│   │   │   ├── errorbar.md                  # 데이터 포인트의 불확실성/변동성을 표시하는 오차 막대
│   │   │   ├── funnelchart.md               # 프로세스 흐름을 시각화하는 깔때기 차트 컴포넌트
│   │   │   ├── linechart.md                 # 시간에 따른 변화를 선으로 표시하는 차트 컴포넌트
│   │   │   ├── piechart.md                  # 원형 차트로 비율을 시각화하는 컴포넌트
│   │   │   ├── radarchart.md                # 다변량 데이터를 축에 매핑하는 레이더 차트 컴포넌트
│   │   │   ├── radialbarchart.md            # 원형으로 데이터를 표시하는 방사형 막대 차트 컴포넌트
│   │   │   └── scatterchart.md              # 두 수치 축에 데이터 포인트를 표시하는 산점도 컴포넌트
│   │   ├── general
│   │   │   ├── axis.md                      # Recharts 차트의 X/Y/Z 축 커스터마이징 컴포넌트
│   │   │   ├── brush.md                     # 대량 데이터에서 범위를 선택하는 슬라이더 컴포넌트
│   │   │   ├── cartesiangrid.md             # 차트에 시각적 참조선을 추가하는 그리드 컴포넌트
│   │   │   ├── label.md                     # 차트 축이나 데이터 포인트에 텍스트 라벨을 추가하는 컴포넌트
│   │   │   ├── legend.md                    # 차트의 각 데이터 시리즈를 설명하는 범례 컴포넌트
│   │   │   ├── reference.md                 # 차트에 참조선, 점, 영역을 추가하는 컴포넌트
│   │   │   └── tooltip.md                   # 차트 데이터 포인트에 호버 시 정보를 표시하는 툴팁
│   │   └── other-charts
│   │       ├── plotly.md                    # Plotly 그래프를 Reflex에서 사용하는 래퍼 컴포넌트
│   │       └── pyplot.md                    # Matplotlib 플롯을 Reflex에서 표시하는 래퍼 컴포넌트
│   ├── layout
│   │   ├── aspect_ratio.md                  # 특정 비율(16:9, 4:3 등)로 콘텐츠를 표시하는 컴포넌트
│   │   ├── box.md                           # 스타일링을 위한 기본 div 기반 컨테이너 컴포넌트
│   │   ├── card.md                          # 테마 색상과 테두리가 있는 그룹화 컨테이너
│   │   ├── center.md                        # 자식 요소를 중앙 정렬하는 Flex 기반 컴포넌트
│   │   ├── container.md                     # 반응형 레이아웃을 위한 최대 너비 제한 컨테이너
│   │   ├── flex.md                          # Flexbox 레이아웃을 위한 rx.flex 컴포넌트
│   │   ├── fragment.md                      # 래퍼 노드 없이 여러 컴포넌트를 그룹화하는 React Fragment
│   │   ├── grid.md                          # CSS Grid 레이아웃을 위한 rx.grid 컴포넌트
│   │   ├── inset.md                         # 부모 컨테이너 가장자리까지 콘텐츠를 확장하는 음수 마진 컴포넌트
│   │   ├── section.md                       # 페이지 콘텐츠 섹션을 구분하는 시맨틱 컴포넌트
│   │   ├── separator.md                     # 콘텐츠를 시각적/의미적으로 구분하는 구분선 컴포넌트
│   │   ├── spacer.md                        # Flex 컨테이너 내 요소 간 간격을 조정하는 컴포넌트
│   │   └── stack.md                         # 수직/수평으로 요소를 정렬하는 레이아웃 컴포넌트
│   ├── media
│   │   ├── audio.md                         # 오디오 파일 재생 컴포넌트
│   │   ├── image.md                         # 이미지를 표시하는 rx.image 컴포넌트
│   │   └── video.md                         # 비디오 파일 및 YouTube 임베드 컴포넌트
│   ├── other
│   │   ├── clipboard.md                     # 복사/붙여넣기 이벤트를 처리하는 클립보드 컴포넌트
│   │   ├── html_embed.md                    # 원시 HTML 코드를 렌더링하는 rx.html 컴포넌트
│   │   ├── html.md                          # 표준 HTML 요소(rx.el.*)를 직접 사용하는 방법
│   │   ├── memo.md                          # 불필요한 재렌더링을 방지하는 메모이제이션 데코레이터
│   │   ├── script.md                        # 인라인 또는 외부 JavaScript를 포함하는 컴포넌트
│   │   ├── skeleton.md                      # 콘텐츠 로딩 중 플레이스홀더를 표시하는 컴포넌트
│   │   └── theme.md                         # 앱 테마와 테마 패널을 설정하는 컴포넌트
│   ├── overlay
│   │   ├── alert_dialog.md                  # 사용자 확인이 필요한 경고 다이얼로그
│   │   ├── context_menu.md                  # 우클릭 시 표시되는 컨텍스트 메뉴 컴포넌트
│   │   ├── dialog.md                        # 모달 다이얼로그를 표시하는 오버레이 컴포넌트
│   │   ├── drawer.md                        # 화면 가장자리에서 슬라이드되는 패널 컴포넌트
│   │   ├── dropdown_menu.md                 # 클릭 시 메뉴 항목이 표시되는 드롭다운 컴포넌트
│   │   ├── hover_card.md                    # 호버 시 추가 정보를 표시하는 카드 컴포넌트
│   │   ├── popover.md                       # 클릭 시 팝업되는 콘텐츠를 표시하는 컴포넌트
│   │   ├── toast.md                         # 일시적인 알림 메시지를 표시하는 토스트 컴포넌트
│   │   └── tooltip.md                       # 호버 시 정보를 표시하는 툴팁 컴포넌트
│   ├── tables-and-data-grids
│   │   ├── data_editor.md                   # Glide Data Grid 기반 편집 가능한 데이터 그리드
│   │   ├── data_table.md                    # pandas DataFrame을 정적 테이블로 표시하는 컴포넌트
│   │   └── table.md                         # 테이블 형식으로 데이터를 표시하는 컴포넌트
│   └── typography
│       ├── blockquote.md                    # 인용문을 스타일링하는 블록쿼트 컴포넌트
│       ├── code.md                          # 인라인 코드를 스타일링하는 코드 컴포넌트
│       ├── em.md                            # 텍스트에 강조(기울임)를 적용하는 컴포넌트
│       ├── heading.md                       # 크기와 스타일 조절 가능한 제목 컴포넌트
│       ├── kbd.md                           # 키보드 입력이나 단축키를 표시하는 컴포넌트
│       ├── link.md                          # 내부/외부 페이지 탐색을 위한 링크 컴포넌트
│       ├── markdown.md                      # GitHub Flavored Markdown을 렌더링하는 컴포넌트
│       ├── quote.md                         # 짧은 인라인 인용문을 표시하는 rx.text.quote 컴포넌트
│       ├── strong.md                        # 중요한 텍스트를 강조하는 rx.text.strong 컴포넌트
│       └── text.md                          # 크기와 스타일 조절 가능한 텍스트 컴포넌트
├── pages
│   ├── dynamic_routing.md                   # [id] 형식의 동적 라우트 및 catch-all 라우트
│   └── overview.md                          # 페이지 생성, URL 라우팅, 메타데이터 설정
├── recipes
│   ├── auth
│   │   ├── login_form.md                    # 로그인 폼 UI 레시피 예제
│   │   └── signup_form.md                   # 회원가입 폼 UI 레시피(기본, 아이콘, 소셜 로그인 포함)
│   ├── content
│   │   ├── forms.md                         # 이벤트 생성 및 연락처 폼 UI 레시피 예제
│   │   ├── grid.md                          # 반응형 그리드 카드 레이아웃 레시피 예제
│   │   ├── multi_column_row.md              # 반응형 다중 컬럼/로우 레이아웃 레시피 예제
│   │   ├── stats.md                         # 대시보드용 통계 카드 UI 레시피 예제
│   │   └── top_banner.md                    # 페이지 상단 알림/프로모션 배너 레시피 예제
│   ├── layout
│   │   ├── footer.md                        # 웹페이지 하단 푸터 레이아웃 레시피 예제
│   │   ├── navbar.md                        # 네비게이션 바 UI 레시피 예제
│   │   └── sidebar.md                       # 사이드바 네비게이션 UI 레시피 예제
│   └── others
│       ├── checkboxes.md                    # 선택 개수 제한이 있는 체크박스 그룹 레시피 예제
│       ├── chips.md                         # 태그/카테고리 선택용 칩 UI 컴포넌트 레시피 예제
│       ├── dark_mode_toggle.md              # 다크/라이트 모드 전환 토글 레시피 예제
│       ├── pricing_cards.md                 # 가격 비교를 위한 프라이싱 카드 레시피 예제
│       └── speed_dial.md                    # 빠른 액션 버튼을 위한 스피드 다이얼 레시피 예제
├── state
│   └── overview.md                          # State 클래스로 인터랙티브 앱 만들기(vars, event handlers)
├── state_structure
│   ├── component_state.md                   # 컴포넌트 인스턴스별 독립 상태 관리(rx.ComponentState)
│   ├── mixins.md                            # 여러 State 클래스에서 재사용 가능한 상태 믹스인
│   ├── overview.md                          # 상태를 여러 서브스테이트 클래스로 분리하여 관리
│   └── shared_state.md                      # 여러 클라이언트 간 실시간 상태 공유(rx.SharedState)
├── styling
│   ├── common-props.md                      # 모든 컴포넌트에서 사용 가능한 CSS 스타일 props 참조
│   ├── custom-stylesheets.md                # 외부 및 로컬 CSS 스타일시트 추가 방법
│   ├── layout.md                            # Box, Stack, Flex, Grid, Container 레이아웃 컴포넌트 선택 가이드
│   ├── overview.md                          # CSS를 사용한 Reflex 컴포넌트 스타일링 방법
│   ├── responsive.md                        # 화면 크기에 따른 반응형 스타일링 방법
│   ├── tailwind.md                          # Tailwind CSS 플러그인 설정 및 사용법
│   └── theming.md                           # Radix 기반 테마 시스템으로 앱 외관 커스터마이징
├── ui
│   └── overview.md                          # UI 컴포넌트의 기본 개념(children, props)
├── utility_methods
│   ├── exception_handlers.md                # 프론트엔드/백엔드 예외 처리 핸들러 등록 방법
│   ├── lifespan_tasks.md                    # 서버 시작/종료 시 실행되는 백그라운드 작업
│   ├── other_methods.md                     # reset, get_value, dict, dirty_vars 등 State 유틸리티 메서드
│   └── router_attributes.md                 # 라우터 상태로 페이지, 세션, 헤더 정보 접근
├── vars
│   ├── base_vars.md                         # State 클래스의 기본 변수 정의 및 타입 어노테이션
│   ├── computed_vars.md                     # @rx.var 데코레이터로 다른 변수에서 파생된 변수 생성
│   ├── custom_vars.md                       # dataclass, TypedDict, Pydantic으로 복잡한 타입 정의
│   └── var-operations.md                    # 프론트엔드에서 Var에 연산을 적용하는 방법
└── wrapping-react
    ├── custom-code-and-hooks.md             # React 래핑 시 커스텀 JS 코드와 훅(useEffect 등) 추가 방법
    ├── example.md                           # reactflow 라이브러리 래핑하는 복잡한 예제
    ├── imports-and-styles.md                # React 래핑 시 add_imports와 add_style 메서드 정의 방법
    ├── library-and-tags.md                  # React 컴포넌트의 library, tag, NoSSRComponent 설정 방법
    ├── local-packages.md                    # 로컬 React 컴포넌트/패키지와 rx.asset 래핑 방법
    ├── more-wrapping-examples.md            # AG Charts, React Leaflet, PDF Renderer 래핑 예제
    ├── overview.md                          # React 컴포넌트를 Reflex에서 래핑하여 사용하는 방법
    ├── props.md                             # React 컴포넌트 래핑 시 props 정의 방법
    ├── serializers.md                       # @rx.serializer로 복잡한 타입(Figure 등)을 JSON으로 직렬화
    └── step-by-step.md                      # (빈 파일)
```

51 directories, 275 files
