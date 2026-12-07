<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/components/alert-dialog
fetched: 2026-12-07T07:29:39.341Z
-->

Components(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# Alert Dialog

사용자의 확인이 반드시 필요한 경우 강력한 표현 및 경고 수단으로 활용하는 컴포넌트입니다.

Figma[React](/react/components/alert-dialog)[Lynx](/lynx/components/alert-dialog)iOSAndroid

![Alert Dialog cover image](/og/components/alert-dialog.webp)

## [Anatomy](#anatomy)Copy Anchor Link

![Alert Dialog의 Anatomy 이미지. Backdrop(Overlay)와 Dialog Content로 구성됩니다.](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/220651ab-3ae3-43e0-a329-5762956e4a9a)

Alert Dialog는 Backdrop(Overlay)와 Dialog Content가 결합된 형태로 하나의 컴포넌트로 제공됩니다.

## [Properties](#properties)Copy Anchor Link

### [Layout Property](#layout-property)Copy Anchor Link

![Alert Dialog의 Layout Property](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/60e220a8-0430-40f3-babe-b80960e05ea9)

[Action Button](/components/action-button) 가로 배열을 기본으로 제공합니다. [Action Button](/components/action-button) Label 길이가 긴 경우 세로 배열을 사용할 수 있습니다.

### [Show Title](#show-title)Copy Anchor Link

![Alert Dialog의 Show Title Property - 제목 표시 여부](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/e051a739-7031-4367-8e48-bdc7e54bf050)

상황에 따라서 제목을 표시하지 않을 수 있습니다.

## [Guidelines](#guidelines)Copy Anchor Link

### [알림 또는 확인이 필요한 상황에서 사용](#알림-또는-확인이-필요한-상황에서-사용)Copy Anchor Link

![Alert Dialog를 알림 또는 확인이 필요한 상황에서 사용하는 예시 - Neutral](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/ee7559d7-58de-4a4f-b0e2-133a1eb2e81d)

![Alert Dialog를 알림 또는 확인이 필요한 상황에서 사용하는 예시 - Neutral](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/3d93c8ed-9671-48a2-bae7-047f53dee686)

Alert Dialog는 사용자가 반드시 알아야할 정보나 옵션 선택이 필요한 경우 사용할 수 있습니다. 기본적으로 Neutral 사용을 권장하지만, 제품의 핵심 가치와 맞닿아 있는 정보를 안내하는 경우 Brand를 사용할 수 있습니다.

### [경고가 필요한 상황에서 사용](#경고가-필요한-상황에서-사용)Copy Anchor Link

![Alert Dialog를 경고가 필요한 상황에서 사용하는 예시 - Critical](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/7df966d3-a093-43bf-80a6-db62e7f1c7e9)

데이터 삭제, 사용자가 작성한 내용이 지워질 수 있는 경우, 설정 초기화 등 사용자가 행동한 무언가가 유실될 수 있는 상황에서는 Critical로 표현하세요. 경고가 필요한 액션을 의미하는 버튼이 Critical로 표시되어야 합니다.

![Alert Dialog에서 '취소' 버튼에 Critical을 사용한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/b7124a6f-2c0c-4b5d-b824-11e2b4da8dae)

Don’t

Critical Action Button은 경고가 필요한 액션에 지정되어야 합니다.

### [긴 버튼 Label을 사용하는 경우](#긴-버튼-label을-사용하는-경우)Copy Anchor Link

![긴 버튼 Label을 사용하는 경우 - Responsive-wrapping 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/ee896b6e-1024-40a5-a72b-bf678e14d3fb)

긴 Action Button Label이 필요하거나 번역했을 때 의도하지 않게 길어지는 경우 Action Button 레이아웃이 Overflow될 수 있습니다.

**Alert Dialog는 Responsive-wrapping 컨테이너를 제공하기 때문에 설정된 로직에 따라서 자동으로 레이아웃을 전환됩니다.**

### [Nonpreferred 레이아웃 사용하기 (사용 시 주의)](#nonpreferred-레이아웃-사용하기-사용-시-주의)Copy Anchor Link

![None preferred 레이아웃 사용 예시 - Secondary Ghost Button](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/7b25588e-1c82-4f27-a331-59d6a8ca13d3)

Primary Action Button과 Secondary Action Button 사이에 중요도 차이가 큰 경우 해당 레이아웃 옵션을 사용할 수 있습니다.

중요도는 현재 맥락에서 강조가 필요한 정도를 기준으로 판단되어야 합니다. 다만 개별 도메인마다 맥락이 다르기 때문에 자체적으로 판단이 필요합니다. 무분별하게 사용하기보다는 경고보다 약한 강조의 의미로 사용하세요.

### [임의로 다양한 콘텐츠를 조합하는 경우](#임의로-다양한-콘텐츠를-조합하는-경우)Copy Anchor Link

Alert Dialog는 경고, 알림을 목적으로 표시되는 컴포넌트라서 사용처에서 임의로 수정하거나 변형시켜서 활용하는 것을 금지합니다. 사용처는 Alert Dialog를 사용할 때 주어진 Prop을 그대로 사용해야 합니다.

![Alert Dialog를 임의로 커스텀하거나 콘텐츠 정렬을 변경한 잘못된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/7e6c3a1f-e018-408a-8d43-7703092c7fc6)

Don’t

임의로 커스텀하거나 콘텐츠 정렬을 변경하지 마세요.

![Alert Dialog를 제공되는 형태 그대로 사용한 올바른 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/77a38797-accc-43f2-9221-2692c00995bb)

Do

제공되는 형태 그대로 사용하고 정렬이 항상 유지되어야 합니다.

### [Alert Dialog UX Writing](#alert-dialog-ux-writing)Copy Anchor Link

적절한 Alert Dialog 안내 문구 작성 방법은 별도 Notion 문서에서 설명합니다.

## [Alert Dialog vs. Menu Sheet](#alert-dialog-vs-menu-sheet)Copy Anchor Link

### [Alert Dialog, Menu Sheet 비교](#alert-dialog-menu-sheet-비교)Copy Anchor Link

![Alert Dialog와 Menu Sheet 사용 예시 비교](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/57651f03-293f-40bd-a7ca-1c00a0479302)

Alert Dialog와 [Menu Sheet](/components/menu-sheet)는 유사한 UI이지만, 사용 목적과 제공하는 기능에 차이가 있습니다.

[Menu Sheet](/components/menu-sheet)는 Alert Dialog와 달리 바깥을 탭하면 닫을 수 있습니다.

구분

Alert Dialog

Menu Sheet

**목적**

반드시 선택이 필요, 되돌릴 수 없는 액션에 대한 안내

사용할 수 있는 여러개의 메뉴와 액션을 제공

**제공 액션 개수**

2개 이하 (닫기 포함)

2개 이상 (닫기 포함)

**액션 구성**

양자택일 (삭제 여부 / 이탈 여부 등)

여러개로 구성

**내용 표시 여부**

액션에 대한 부연설명이 반드시 필요

설명이 필요 없을 수 있음

**표시 위치**

화면 정중앙

화면 하단

**닫기 액션**

명시적인 닫기, 취소 등 버튼을 탭해야 닫힘

닫기 등의 버튼이나 바깥 영역을 탭해도 닫힘

## [Specification](#specification)Copy Anchor Link

### base

상태

슬롯

속성

값

enabled

backdrop

color

[$color.bg.overlay](/foundations/design-token/reference/%24color.bg.overlay)

[$color.palette.static-black-alpha-700](/foundations/design-token/reference/%24color.palette.static-black-alpha-700)

#00000074

enterDuration

[$duration.d2](/foundations/design-token/reference/%24duration.d2)

100ms

enterTimingFunction

[$timing-function.enter](/foundations/design-token/reference/%24timing-function.enter)

cubic-bezier(0, 0, 0.15, 1)

enterOpacity

0

exitDuration

[$duration.d2](/foundations/design-token/reference/%24duration.d2)

100ms

exitTimingFunction

[$timing-function.exit](/foundations/design-token/reference/%24timing-function.exit)

cubic-bezier(0.35, 0, 1, 1)

exitOpacity

0

content

content는 가로 기준으로 안전 영역의 가운데에 놓입니다. 세로 기준으로는 상단과 하단 inset 중 큰 값을 위아래에 똑같이 두어 화면 가운데에 놓이고, 높이는 그 사이 높이를 넘지 않습니다.

color

[$color.bg.layer-floating](/foundations/design-token/reference/%24color.bg.layer-floating)

화면의 모든 콘텐츠 위를 덮으며(floating) 나타나는 임시 레이어입니다. 사용자의 상호작용을 필요로 하는 모달(Modal)성 요소들이 여기에 속합니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

cornerRadius

[$radius.r5](/foundations/design-token/reference/%24radius.r5)

20px

marginX

content와 좌우 안전 영역 경계 사이의 최소 간격입니다. 화면 끝이 아니라 안전 영역 경계부터 잽니다.

[$dimension.x8](/foundations/design-token/reference/%24dimension.x8)

32px

marginY

[$dimension.x16](/foundations/design-token/reference/%24dimension.x16)

64px

maxWidth

272px

enterDuration

[$duration.d4](/foundations/design-token/reference/%24duration.d4)

200ms

enterTimingFunction

[$timing-function.enter-expressive](/foundations/design-token/reference/%24timing-function.enter-expressive)

cubic-bezier(0.03, 0.4, 0.1, 1)

enterOpacity

0

enterScale

1.3

exitDuration

[$duration.d2](/foundations/design-token/reference/%24duration.d2)

100ms

exitTimingFunction

[$timing-function.exit](/foundations/design-token/reference/%24timing-function.exit)

cubic-bezier(0.35, 0, 1, 1)

exitOpacity

0

header

gap

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

paddingX

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

paddingTop

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

footer

gap

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

paddingX

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

paddingTop

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

paddingBottom

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

title

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

fontSize

[$font-size.t7](/foundations/design-token/reference/%24font-size.t7)

1.25rem (20px)

lineHeight

[$line-height.t7](/foundations/design-token/reference/%24line-height.t7)

1.6875rem (27px)

fontWeight

[$font-weight.bold](/foundations/design-token/reference/%24font-weight.bold)

700

description

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

Last updated on 2026. 9. 30.

[이전 문서Action Button](/components/action-button)[다음 문서Attachment Input](/components/attachment-input)
