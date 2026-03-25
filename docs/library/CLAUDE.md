# Library Documentation

UI 컴포넌트 라이브러리 (forms, layout, overlay, typography 등) 관련 문서입니다.

```
├── data-display/
│   ├── avatar.md          # 사용자 프로필 이미지나 이니셜 표시 컴포넌트
│   ├── badge.md           # 항목 상태를 강조하는 배지 컴포넌트
│   ├── callout-ll.md      # 사용자 주의를 끄는 callout 저수준 컴포넌트(root, icon, text)
│   ├── callout.md         # 사용자 주의를 끄는 알림 메시지 컴포넌트
│   ├── code_block.md      # 구문 강조와 줄 번호가 있는 코드 표시 컴포넌트
│   ├── data_list.md       # 키-값 쌍으로 메타데이터를 표시하는 DataList 컴포넌트
│   ├── icon.md            # Lucide 아이콘 라이브러리 기반 아이콘 컴포넌트
│   ├── list.md            # 순서 있는/없는 리스트를 표시하는 컴포넌트
│   ├── moment.md          # 날짜와 상대 시간을 표시하는 react-moment 래퍼 컴포넌트
│   ├── progress.md        # 작업 진행 상태를 시각적으로 표시하는 컴포넌트
│   ├── scroll_area.md     # 커스텀 스타일의 크로스 브라우저 스크롤 영역 컴포넌트
│   └── spinner.md         # 로딩 중 상태를 표시하는 애니메이션 컴포넌트
├── disclosure/
│   ├── accordion.md           # 접고 펼 수 있는 콘텐츠 섹션 컴포넌트
│   ├── segmented_control.md   # 상호 배타적인 값 간 전환을 위한 세그먼트 컨트롤
│   └── tabs.md                # 탭으로 구분된 콘텐츠를 전환하는 컴포넌트
├── dynamic-rendering/
│   ├── auto_scroll.md     # 새 콘텐츠 추가 시 자동으로 맨 아래로 스크롤하는 컴포넌트
│   ├── cond.md            # 조건에 따라 컴포넌트를 렌더링하는 rx.cond
│   ├── foreach.md         # 상태 변수의 리스트를 동적으로 렌더링하는 rx.foreach
│   └── match.md           # rx.cond의 대안으로 여러 조건을 처리하는 패턴 매칭
├── forms/
│   ├── button.md          # 클릭 이벤트를 트리거하는 버튼 컴포넌트
│   ├── checkbox.md        # 체크박스 입력 컴포넌트와 on_change 이벤트
│   ├── form-ll.md         # 폼 필드, 라벨, 유효성 검사를 위한 저수준 폼 컴포넌트
│   ├── form.md            # 폼 필드, 라벨, 유효성 검사를 위한 폼 컴포넌트
│   ├── input-ll.md        # Radix text field 기반 입력 컴포넌트(slot 포함)
│   ├── input.md           # 사용자 텍스트 입력을 받는 input 컴포넌트
│   ├── radio_group.md     # 하나만 선택 가능한 라디오 버튼 그룹
│   ├── select-ll.md       # 드롭다운 선택을 위한 저수준 select 컴포넌트(그룹, 분리자 지원)
│   ├── select.md          # 드롭다운 목록에서 옵션을 선택하는 컴포넌트
│   ├── slider.md          # 범위에서 값을 선택하는 슬라이더 컴포넌트
│   ├── switch.md          # 체크박스 대안으로 토글 스위치 컴포넌트
│   ├── text_area.md       # 여러 줄 텍스트 입력을 위한 컴포넌트
│   └── upload.md          # 파일 업로드 기능 구현 방법
├── graphing/
│   ├── charts/
│   │   ├── areachart.md       # 영역 채우기로 데이터를 시각화하는 Recharts 컴포넌트
│   │   ├── barchart.md        # 막대 그래프로 범주형 데이터를 표시하는 컴포넌트
│   │   ├── composedchart.md   # 여러 차트(area, line, bar)를 합성하여 표시하는 컴포넌트
│   │   ├── errorbar.md        # 데이터 포인트의 불확실성/변동성을 표시하는 오차 막대
│   │   ├── funnelchart.md     # 프로세스 흐름을 시각화하는 깔때기 차트 컴포넌트
│   │   ├── linechart.md       # 시간에 따른 변화를 선으로 표시하는 차트 컴포넌트
│   │   ├── piechart.md        # 원형 차트로 비율을 시각화하는 컴포넌트
│   │   ├── radarchart.md      # 다변량 데이터를 축에 매핑하는 레이더 차트 컴포넌트
│   │   ├── radialbarchart.md  # 원형으로 데이터를 표시하는 방사형 막대 차트 컴포넌트
│   │   └── scatterchart.md    # 두 수치 축에 데이터 포인트를 표시하는 산점도 컴포넌트
│   ├── general/
│   │   ├── axis.md            # Recharts 차트의 X/Y/Z 축 커스터마이징 컴포넌트
│   │   ├── brush.md           # 대량 데이터에서 범위를 선택하는 슬라이더 컴포넌트
│   │   ├── cartesiangrid.md   # 차트에 시각적 참조선을 추가하는 그리드 컴포넌트
│   │   ├── label.md           # 차트 축이나 데이터 포인트에 텍스트 라벨을 추가하는 컴포넌트
│   │   ├── legend.md          # 차트의 각 데이터 시리즈를 설명하는 범례 컴포넌트
│   │   ├── reference.md       # 차트에 참조선, 점, 영역을 추가하는 컴포넌트
│   │   └── tooltip.md         # 차트 데이터 포인트에 호버 시 정보를 표시하는 툴팁
│   └── other-charts/
│       ├── plotly.md          # Plotly 그래프를 Reflex에서 사용하는 래퍼 컴포넌트
│       └── pyplot.md          # Matplotlib 플롯을 Reflex에서 표시하는 래퍼 컴포넌트
├── layout/
│   ├── aspect_ratio.md    # 특정 비율(16:9, 4:3 등)로 콘텐츠를 표시하는 컴포넌트
│   ├── box.md             # 스타일링을 위한 기본 div 기반 컨테이너 컴포넌트
│   ├── card.md            # 테마 색상과 테두리가 있는 그룹화 컨테이너
│   ├── center.md          # 자식 요소를 중앙 정렬하는 Flex 기반 컴포넌트
│   ├── container.md       # 반응형 레이아웃을 위한 최대 너비 제한 컨테이너
│   ├── flex.md            # Flexbox 레이아웃을 위한 rx.flex 컴포넌트
│   ├── fragment.md        # 래퍼 노드 없이 여러 컴포넌트를 그룹화하는 React Fragment
│   ├── grid.md            # CSS Grid 레이아웃을 위한 rx.grid 컴포넌트
│   ├── inset.md           # 부모 컨테이너 가장자리까지 콘텐츠를 확장하는 음수 마진 컴포넌트
│   ├── section.md         # 페이지 콘텐츠 섹션을 구분하는 시맨틱 컴포넌트
│   ├── separator.md       # 콘텐츠를 시각적/의미적으로 구분하는 구분선 컴포넌트
│   ├── spacer.md          # Flex 컨테이너 내 요소 간 간격을 조정하는 컴포넌트
│   └── stack.md           # 수직/수평으로 요소를 정렬하는 레이아웃 컴포넌트
├── media/
│   ├── audio.md           # 오디오 파일 재생 컴포넌트
│   ├── image.md           # 이미지를 표시하는 rx.image 컴포넌트
│   └── video.md           # 비디오 파일 및 YouTube 임베드 컴포넌트
├── other/
│   ├── clipboard.md       # 복사/붙여넣기 이벤트를 처리하는 클립보드 컴포넌트
│   ├── html_embed.md      # 원시 HTML 코드를 렌더링하는 rx.html 컴포넌트
│   ├── html.md            # 표준 HTML 요소(rx.el.div, rx.el.span 등 소문자)를 직접 사용하는 방법
│   ├── memo.md            # 불필요한 재렌더링을 방지하는 메모이제이션 데코레이터
│   ├── script.md          # 인라인 또는 외부 JavaScript를 포함하는 컴포넌트
│   ├── skeleton.md        # 콘텐츠 로딩 중 플레이스홀더를 표시하는 컴포넌트
│   └── theme.md           # 앱 테마와 테마 패널을 설정하는 컴포넌트
├── overlay/
│   ├── alert_dialog.md    # 사용자 확인이 필요한 경고 다이얼로그
│   ├── context_menu.md    # 우클릭 시 표시되는 컨텍스트 메뉴 컴포넌트
│   ├── dialog.md          # 모달 다이얼로그를 표시하는 오버레이 컴포넌트
│   ├── drawer.md          # 화면 가장자리에서 슬라이드되는 패널 컴포넌트
│   ├── dropdown_menu.md   # 클릭 시 메뉴 항목이 표시되는 드롭다운 컴포넌트
│   ├── hover_card.md      # 호버 시 추가 정보를 표시하는 카드 컴포넌트
│   ├── popover.md         # 클릭 시 팝업되는 콘텐츠를 표시하는 컴포넌트
│   ├── toast.md           # 일시적인 알림 메시지를 표시하는 토스트 컴포넌트
│   └── tooltip.md         # 호버 시 정보를 표시하는 툴팁 컴포넌트
├── tables-and-data-grids/
│   ├── data_editor.md     # Glide Data Grid 기반 편집 가능한 데이터 그리드
│   ├── data_table.md      # pandas DataFrame을 정적 테이블로 표시하는 컴포넌트
│   └── table.md           # 테이블 형식으로 데이터를 표시하는 컴포넌트
└── typography/
    ├── blockquote.md      # 인용문을 스타일링하는 블록쿼트 컴포넌트
    ├── code.md            # 인라인 코드를 스타일링하는 코드 컴포넌트
    ├── em.md              # 텍스트에 강조(기울임)를 적용하는 컴포넌트
    ├── heading.md         # 크기와 스타일 조절 가능한 제목 컴포넌트
    ├── kbd.md             # 키보드 입력이나 단축키를 표시하는 컴포넌트
    ├── link.md            # 내부/외부 페이지 탐색을 위한 링크 컴포넌트
    ├── markdown.md        # GitHub Flavored Markdown을 렌더링하는 컴포넌트
    ├── quote.md           # 짧은 인라인 인용문을 표시하는 rx.text.quote 컴포넌트
    ├── strong.md          # 중요한 텍스트를 강조하는 rx.text.strong 컴포넌트
    └── text.md            # 크기와 스타일 조절 가능한 텍스트 컴포넌트
```
