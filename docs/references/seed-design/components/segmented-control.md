<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/components/segmented-control
fetched: 2026-12-07T07:29:41.275Z
-->

Components(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# Segmented Control

여러 옵션 중 하나를 선택하여 관련 콘텐츠를 즉시 필터링하거나 전환할 때 사용하는 컴포넌트입니다.

Figma[React](/react/components/segmented-control)[Lynx](/lynx/components/segmented-control)iOSAndroid

![Segmented Control cover image](/og/components/segmented-control.webp)

## [Anatomy](#anatomy)Copy Anchor Link

![Segmented Control의 Anatomy 이미지. Container, Segment, Label, Badge (Optional)로 구성됩니다.](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/d3bc3a92-08ee-40ab-ade6-d8ef2a1058ea)

Segmented Control은 전체를 감싸는 컨테이너(Container) 안에 여러 개의 세그먼트(Segment)가 자리 잡고 있으며, 각 세그먼트는 텍스트 레이블(Label)을 포함하여 구성됩니다.

새로운 세그먼트 혹은 해당 세그먼트에 새로운 내용이 추가되는 경우 [Notification Badge](/components/notification-badge)를 선택적으로 표시할 수 있습니다.

## [Properties](#properties)Copy Anchor Link

### [Number of Controls](#number-of-controls)Copy Anchor Link

![Segmented Control의 Number of Controls - 2개, 3개, 4개](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/a3bb309e-3651-462c-a309-b46a269cb9f6)

세그먼트화된 아이템은 2~4개의 세그먼트로 구성될 수 있습니다.

### [State](#state)Copy Anchor Link

![Segmented Control의 State - Selected-Enabled, Selected-Pressed, Pressed, Disabled, Selected-Disabled](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/60d5f7e4-baa8-41c6-b8c6-51a190aabb87)

Segmented Control은 Selected/Unselected 상태를 통해 세그먼트화된 아이템을 표시하며, Enabled, Pressed, Disabled와 같은 상호작용 상태를 함께 가집니다.

## [Guidelines](#guidelines)Copy Anchor Link

### [짧고 간단하게 작성하기](#짧고-간단하게-작성하기)Copy Anchor Link

![인기순, 추천순 Label을 포함하는 Segmented Control](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/1339dd1d-a75b-4aac-8575-19001b8f6fe9)

![가장 인기있는 리뷰, 추천이 많은 리뷰 Label을 포함하는 Segmented Control](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/4fa0baf6-b1cb-4af6-af6d-135afc69b295)

Don’t

Segment를 표현하는 라벨은 짧고 간결하게 작성해주세요.

라벨은 짧고 간결하게 유지하세요. 라벨이 세그먼트에 비해 너무 길다면 다른 구성 요소를 사용하는 것을 고려해 보세요.

### [4개 이하로 사용하기](#4개-이하로-사용하기)Copy Anchor Link

![3개의 선택지를 포함하는 Segmented Control](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/03fd63aa-b932-43ff-9652-25b28a3e3fea)

![5개의 선택지를 포함하는 Segmented Control](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/b50e152d-4a97-4706-b3d4-7efff7ae25c0)

Don’t

옵션을 5개 이상 사용하지 마세요.

선택지가 너무 많아지면 사용자가 인식하기 어렵고, 모바일 환경에서는 터치 영역이 좁아져 사용성이 떨어집니다. 더 많은 옵션이 필요하면 [Radio](/components/radio) Group, [Checkbox](/components/checkbox) Group과 같은 다른 구성 요소를 사용하는 것이 좋습니다.

### [한 화면에 한 개 이상 사용하지 않기](#한-화면에-한-개-이상-사용하지-않기)Copy Anchor Link

![한 화면에 2개의 Segmented Control이 사용된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/a25e1eca-0acb-48be-b1a4-87d508a3504a)

Don’t

한 화면에 한 개 이상 사용하는 것을 지양해요.

Segmented Control을 한 화면에 반복해서 사용하는 것은 권장되지 않습니다.

동일한 형태의 컨트롤이 여러 개 있으면 화면의 시각적 계층 구조가 모호해져, 사용자는 어떤 것을 먼저 조작해야 할지, 각 컨트롤이 어느 영역에 영향을 미치는지 파악하는 데 혼란을 느끼게 됩니다.

### [Segmented Control로 보기 전환하기](#segmented-control로-보기-전환하기)Copy Anchor Link

![지도, 거리뷰, 3D 중 지도 보기 중 전환하는 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/67babf2f-0f90-4eb8-b892-3033ce2fd1c7)

Segmented Control은 특정 콘텐츠 영역에 직접적인 영향을 미치는 상호작용에 사용해야 합니다.

동일한 데이터의 다른 표현 방식을 보여줄 때 사용합니다. 예를 들어, '지도로 보기'와 '거리뷰로 보기' 전환이 대표적입니다. 사용자는 즉각적으로 화면의 내용이 바뀌는 것을 기대합니다.

### [필터링으로 활용하기](#필터링으로-활용하기)Copy Anchor Link

![동네 필터링에 활용하는 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/da5eed61-0918-49a3-8003-ad3d01ba0cc5)

연관된 콘텐츠 그룹을 필터링할 때 Segmented Control을 사용하면 사용자가 보기 내 콘텐츠의 범위를 좁히거나 넓히며 원하는 콘텐츠를 쉽게 찾을 수 있습니다.

### [보기 내에서 콘텐츠를 탐색하기](#보기-내에서-콘텐츠를-탐색하기)Copy Anchor Link

![선택한 항목별로 다른 내용을 표시하는 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/835f74a6-e875-4a6b-897b-afe01c320c3d)

동일한 콘텐츠를 여러 다른 관점이나 기준으로 보여주고 싶을 때, Segmented Control로 각 기준을 손쉽게 전환하도록 만들 수 있습니다.

## [Segmented Control vs. Tabs](#segmented-control-vs-tabs)Copy Anchor Link

Segmented Control과 [Tabs](/components/tabs)는 시각적으로 비슷해서 자주 혼동되지만, 목적과 사용법에 있어 명확한 차이가 있습니다.

**핵심적으로 [Tabs](/components/tabs)는 탐색(Navigation)을 위한 것이고, Segmented Control은 조작(Manipulation)을 위한 것입니다.**

Segmented Control

Tabs

**핵심 용도**

화면 내 콘텐츠를 필터링, 정렬, 또는 다른 방식으로 볼 수 있음

서로 다른 콘텐츠를 담고있는 별개의 섹션이나 페이지로 이동

**위치**

자신이 제어하는 콘텐츠 바로 위에 배치

화면이나 특정 레이아웃의 최상단에 고정적으로 배치

**영향 범위**

현재 화면의 특정 부분에만 영향을 줌

탭 하단의 콘텐츠 영역 전체를 교체함

**동작**

선택 시 현재 뷰의 데이터만 변경됨

선택 시 새로운 뷰가 로드됨

![Tabs를 동네생활, 모임, 단지 간 화면 전환을 위해 사용한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/9608fc66-f108-4bda-95cd-39b3b1e37070)

![Segmented Control을 동네생활, 모임, 단지 간 화면 전환을 위해 사용한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/16878a16-fca8-4a41-9219-68c8a70a7a91)

Don’t

Segmented Control을 탐색 경험에 사용하지 마세요.

## [Specification](#specification)Copy Anchor Link

### [Segmented Control](#segmented-control)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

padding

[$dimension.x1](/foundations/design-token/reference/%24dimension.x1)

4px

cornerRadius

[$radius.full](/foundations/design-token/reference/%24radius.full)

9999px

color

[$color.bg.neutral-weak-alpha](/foundations/design-token/reference/%24color.bg.neutral-weak-alpha)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (weak-alpha) \`$color.layer.basement\` 위에서 컴포넌트의 가시성을 보장하기 위해 사용됩니다.

[$color.palette.gray-alpha-200](/foundations/design-token/reference/%24color.palette.gray-alpha-200)

#14273b0d

### [Segmented Control Item](#segmented-control-item)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

minWidth

86px

minHeight

34px

paddingX

[$dimension.x6](/foundations/design-token/reference/%24dimension.x6)

24px

paddingY

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

cornerRadius

[$radius.full](/foundations/design-token/reference/%24radius.full)

9999px

gap

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

colorDuration

[$duration.color-transition](/foundations/design-token/reference/%24duration.color-transition)

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

colorTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

label

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

fontWeight

[$font-weight.bold](/foundations/design-token/reference/%24font-weight.bold)

700

color

[$color.fg.neutral-subtle](/foundations/design-token/reference/%24color.fg.neutral-subtle)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (subtle)

[$color.palette.gray-700](/foundations/design-token/reference/%24color.palette.gray-700)

#868b94

colorDuration

[$duration.color-transition](/foundations/design-token/reference/%24duration.color-transition)

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

colorTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

pressed

root

color

[$color.bg.neutral-weak-pressed](/foundations/design-token/reference/%24color.bg.neutral-weak-pressed)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (weak-pressed)

[$color.palette.gray-300](/foundations/design-token/reference/%24color.palette.gray-300)

#eeeff1

strokeWidth

1px

strokeColor

[$color.stroke.neutral-muted](/foundations/design-token/reference/%24color.stroke.neutral-muted)

의미 단위가 바뀌는 경계를 나누는 선입니다. 섹션과 섹션 사이, 콘텐츠와 액션 영역 사이, 헤더와 본문 경계처럼 한 화면에 한두 번만 등장하는 구분에 사용됩니다. (muted)

[$color.palette.static-black-alpha-300](/foundations/design-token/reference/%24color.palette.static-black-alpha-300)

#00000010

scaleScope

content

selected

label

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

disabled

label

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

### [Segmented Control Indicator](#segmented-control-indicator)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

color

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

strokeColor

[$color.stroke.neutral-muted](/foundations/design-token/reference/%24color.stroke.neutral-muted)

의미 단위가 바뀌는 경계를 나누는 선입니다. 섹션과 섹션 사이, 콘텐츠와 액션 영역 사이, 헤더와 본문 경계처럼 한 화면에 한두 번만 등장하는 구분에 사용됩니다. (muted)

[$color.palette.static-black-alpha-300](/foundations/design-token/reference/%24color.palette.static-black-alpha-300)

#00000010

strokeWidth

1px

cornerRadius

[$radius.full](/foundations/design-token/reference/%24radius.full)

9999px

transformDuration

[$duration.d4](/foundations/design-token/reference/%24duration.d4)

200ms

transformTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

pressed

root

color

[$color.palette.gray-100](/foundations/design-token/reference/%24color.palette.gray-100)

#f7f8f9

disabled

root

color

[$color.bg.disabled](/foundations/design-token/reference/%24color.bg.disabled)

[$color.palette.gray-200](/foundations/design-token/reference/%24color.palette.gray-200)

#f3f4f5

Last updated on 2026. 8. 17.

[이전 문서Search Bar](/components/search-bar)[다음 문서Segmented Text Input](/components/segmented-text-input)
