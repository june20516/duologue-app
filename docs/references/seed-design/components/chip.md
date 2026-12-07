<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/components/chip
fetched: 2026-12-07T07:29:40.216Z
-->

Components(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# Chip

사용자가 선택하거나 입력하는 값을 표시하는 컴포넌트입니다.

Figma[React](/react/components/chip)[Lynx](/lynx/components/chip)iOSAndroid

![Chip cover image](/og/components/chip.webp)

## [Anatomy](#anatomy)Copy Anchor Link

![Chip의 Anatomy 이미지. Container, Label, Prefix Item, Suffix Item으로 구성됩니다.](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/1ae25cf9-e93d-414d-b97e-f3e8d7f02184)

Chip은 Container와 Label로 구성되며, Prefix Item과 Suffix Item을 가질 수 있습니다.

## [Properties](#properties)Copy Anchor Link

### [Variant](#variant)Copy Anchor Link

![Chip의 Variant Property - Solid, Outline Strong, Outline Weak](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/858f4746-4a05-4303-9c6a-6610cd891741)

Chip은 Solid, Outline Strong, Outline Weak 세 가지 스타일의 Variant를 가집니다. 각각 선택된 상태를 표시할 수 있습니다.

### [Size](#size)Copy Anchor Link

![Chip의 Size Property - Large, Medium, Small](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/b80edf1f-c64e-4676-8edb-07274ef17f09)

Chip은 Large, Medium, Small 세 가지 Size를 가집니다.

### [State](#state)Copy Anchor Link

![Chip의 State - Enabled, Pressed, Disabled](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/03eef8a3-c573-4f2d-84d9-1f52aaf52161)

Chip은 선택 여부에 따라 각각 Enabled, Pressed, Disabled 상태를 가집니다.

### [Prefix Property](#prefix-property)Copy Anchor Link

![Chip의 Prefix Property - Icon, Avatar, Image](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/34e15c8a-1648-403d-8aa6-5c0995f04503)

Prefix Slot은 Label의 왼쪽에 위치합니다. Prefix에는 Icon, Avatar, Image 세 가지의 타입을 프리셋 형태로 제공합니다.

**Prefix Slot에 들어오는 요소에 따라 좌측 여백이 달라지므로 Custom Slot은 사용을 권장하지 않습니다.**

### [Suffix Property](#suffix-property)Copy Anchor Link

![Chip의 Suffix Property - Icon, Custom](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/708ed2af-d471-42f0-b755-f939b30f6508)

Suffix Slot은 Label의 오른쪽에 위치합니다. Suffix에는 Icon 타입을 프리셋 형태로 제공합니다.

포함된 타입 이외에 다른 요소를 사용하고 싶은 경우 Custom Child Swap을 통해서 변경해주세요.

## [Guidelines](#guidelines)Copy Anchor Link

### [Chip의 활용](#chip의-활용)Copy Anchor Link

![Chip, Chip Group](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/efcc6dd7-d7e1-425d-9bb6-5fb5e0b412e1)

![Filter Bar](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/000b80f9-2e63-4fed-846a-b266e0767ab4)

![Tabs - Chip Variant](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/fe428b62-dc1d-4304-9d77-e97499e4ac1b)

Chip은 사용자가 선택하거나 입력하는 값을 표시할 때 단독으로 사용할 수 있으며 여러 개의 Chip을 함께 사용하는 경우 Chip Group 템플릿을 사용합니다.

Chip Group은 제안하는 항목 (Suggestion), 단일 또는 다중 선택 (Selection)의 용도로 사용할 수 있습니다.

콘텐츠 목록에서 조건의 적용 및 해제를 제어하는 Filter 역할로 사용할 때는 Filter Bar 템플릿을 사용합니다.

Chip을 Tab 역할로 사용하는 경우 [Tabs](/components/tabs) 컴포넌트의 Chip Variant를 사용합니다.

### [Chip Group Layout](#chip-group-layout)Copy Anchor Link

![Chip Group Layout - Scrollable과 Overflow 레이아웃](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/6c29efee-61e5-4a26-b030-492c3f0af25b)

Chip Group은 한 줄에 표시하는 Scrollable Layout과 모든 Chip을 표시하는 Overflow Layout 두 가지 방법으로 표시할 수 있습니다.

### [Filter Bar](#filter-bar)Copy Anchor Link

![Filter Bar 사용 예시 - 필터 비활성과 필터 활성화](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/95fb0be3-3afc-4350-956c-4f095f877c84)

콘텐츠 목록에서 조건의 적용 및 해제를 제어하는 Filter 역할로 Chip을 사용할 때는 Filter Bar 템플릿을 사용합니다.

Filter Bar는 활성화된 필터가 있는 경우 필터 선택을 해제할 수 있는 Clear 버튼이 나타나는 동작을 포함합니다.

### [Chip을 Selection으로 사용하기](#chip을-selection으로-사용하기)Copy Anchor Link

![Chip을 Selection으로 사용하는 예시 - 다중 선택과 단일 선택](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/7bf204b0-b4db-4cc2-b180-a3b3a53b9cd1)

필터 항목, 입력폼 같이 단일 또는 다중 선택 동작에 Chip Group을 사용할 수 있습니다. 화면에 Selected 된 값이 여러 개 표시될 수 있으므로 주목도가 낮은 Outline Weak 스타일 사용을 권장합니다.

### [Chip을 Suggestion으로 사용하기](#chip을-suggestion으로-사용하기)Copy Anchor Link

![Chip을 Suggestion으로 사용하는 예시 - 채팅 추천 메시지, 추천 검색어](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/0fff5eb5-7680-48d4-8490-4cf278e5ce63)

사용자에게 제안하는 항목에 Chip을 사용할 수 있습니다. 화면 내 다른 요소와의 조합에 따라 스타일을 선택해 사용해주세요.

### [Chip을 Input으로 사용하기](#chip을-input으로-사용하기)Copy Anchor Link

![Chip을 Input으로 사용하는 예시 - Suffix에 Remove 버튼 포함](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/ce4e1665-d1aa-42f5-90ba-af2f62362baf)

사용자가 입력한 내용을 Chip에 표시할 수 있습니다. 이 경우 Suffix Slot에 Chip을 제거할 수 있는 Remove 버튼을 사용해주세요.

## [Specification](#specification)Copy Anchor Link

### base

상태

슬롯

속성

값

enabled

root

colorDuration

[$duration.color-transition](/foundations/design-token/reference/%24duration.color-transition)

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

colorTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

cornerRadius

[$radius.full](/foundations/design-token/reference/%24radius.full)

9999px

prefixIcon

Icon, Avatar, Image를 넣을 수 있습니다. 들어오는 요소에 따라 좌측 여백이 달라집니다.

paddingLeft

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

prefixAvatar

size

[$dimension.x6](/foundations/design-token/reference/%24dimension.x6)

24px

suffixIcon

paddingRight

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

label

fontWeight

[$font-weight.medium](/foundations/design-token/reference/%24font-weight.medium)

500

paddingX

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

icon

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

pressed

root

scaleScope

self

### variant=solid

-   기본 스타일입니다.

상태

슬롯

속성

값

enabled

root

color

[$color.bg.neutral-weak-alpha](/foundations/design-token/reference/%24color.bg.neutral-weak-alpha)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (weak-alpha) \`$color.layer.basement\` 위에서 컴포넌트의 가시성을 보장하기 위해 사용됩니다.

[$color.palette.gray-alpha-200](/foundations/design-token/reference/%24color.palette.gray-alpha-200)

#14273b0d

label

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

prefixIcon

Icon, Avatar, Image를 넣을 수 있습니다. 들어오는 요소에 따라 좌측 여백이 달라집니다.

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

suffixIcon

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

icon

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

pressed

root

color

[$color.bg.neutral-weak-alpha-pressed](/foundations/design-token/reference/%24color.bg.neutral-weak-alpha-pressed)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (weak-alpha-pressed) \`$color.layer.basement\` 위에서 컴포넌트의 가시성을 보장하기 위해 사용됩니다.

[$color.palette.gray-alpha-300](/foundations/design-token/reference/%24color.palette.gray-alpha-300)

#000f2d11

disabled

root

opacity

0.5

selected

root

color

[$color.bg.neutral-solid](/foundations/design-token/reference/%24color.bg.neutral-solid)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (solid)

[$color.palette.gray-900](/foundations/design-token/reference/%24color.palette.gray-900)

#2a3038

label

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

prefixIcon

Icon, Avatar, Image를 넣을 수 있습니다. 들어오는 요소에 따라 좌측 여백이 달라집니다.

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

suffixIcon

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

icon

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

selected, pressed

root

color

[$color.bg.neutral-solid-pressed](/foundations/design-token/reference/%24color.bg.neutral-solid-pressed)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (solid-pressed)

[$color.palette.gray-800](/foundations/design-token/reference/%24color.palette.gray-800)

#555d6d

selected, disabled

root

opacity

0.5

### variant=outlineStrong

-   명확한 구분이 필요한 경우 사용합니다.

상태

슬롯

속성

값

enabled

root

color

[$color.bg.transparent](/foundations/design-token/reference/%24color.bg.transparent)

#00000000

strokeColor

[$color.stroke.neutral-weak](/foundations/design-token/reference/%24color.stroke.neutral-weak)

요소의 외곽을 그려 형태를 만드는 선입니다. 카드, 인풋 필드, 아웃라인 버튼처럼 선 자체가 요소의 경계를 정의할 때 사용됩니다. (weak)

[$color.palette.gray-alpha-400](/foundations/design-token/reference/%24color.palette.gray-alpha-400)

#000f3323

strokeWidth

1px

label

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

prefixIcon

Icon, Avatar, Image를 넣을 수 있습니다. 들어오는 요소에 따라 좌측 여백이 달라집니다.

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

suffixIcon

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

icon

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

pressed

root

color

[$color.bg.transparent-pressed](/foundations/design-token/reference/%24color.bg.transparent-pressed)

[$color.palette.static-black-alpha-100](/foundations/design-token/reference/%24color.palette.static-black-alpha-100)

#00000007

disabled

root

opacity

0.5

selected

root

color

[$color.bg.neutral-solid](/foundations/design-token/reference/%24color.bg.neutral-solid)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (solid)

[$color.palette.gray-900](/foundations/design-token/reference/%24color.palette.gray-900)

#2a3038

label

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

prefixIcon

Icon, Avatar, Image를 넣을 수 있습니다. 들어오는 요소에 따라 좌측 여백이 달라집니다.

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

suffixIcon

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

icon

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

selected, pressed

root

color

[$color.bg.neutral-solid-pressed](/foundations/design-token/reference/%24color.bg.neutral-solid-pressed)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (solid-pressed)

[$color.palette.gray-800](/foundations/design-token/reference/%24color.palette.gray-800)

#555d6d

selected, disabled

root

opacity

0.5

### variant=outlineWeak

-   Selection 사용 시 주목도가 낮은 스타일로 권장됩니다.

상태

슬롯

속성

값

enabled

root

color

[$color.bg.transparent](/foundations/design-token/reference/%24color.bg.transparent)

#00000000

strokeColor

[$color.stroke.neutral-weak](/foundations/design-token/reference/%24color.stroke.neutral-weak)

요소의 외곽을 그려 형태를 만드는 선입니다. 카드, 인풋 필드, 아웃라인 버튼처럼 선 자체가 요소의 경계를 정의할 때 사용됩니다. (weak)

[$color.palette.gray-alpha-400](/foundations/design-token/reference/%24color.palette.gray-alpha-400)

#000f3323

strokeWidth

1px

label

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

prefixIcon

Icon, Avatar, Image를 넣을 수 있습니다. 들어오는 요소에 따라 좌측 여백이 달라집니다.

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

suffixIcon

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

icon

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

pressed

root

color

[$color.bg.transparent-pressed](/foundations/design-token/reference/%24color.bg.transparent-pressed)

[$color.palette.static-black-alpha-100](/foundations/design-token/reference/%24color.palette.static-black-alpha-100)

#00000007

disabled

root

opacity

0.5

selected

root

strokeColor

[$color.stroke.neutral-contrast](/foundations/design-token/reference/%24color.stroke.neutral-contrast)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (contrast)

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

color

[$color.bg.neutral-weak](/foundations/design-token/reference/%24color.bg.neutral-weak)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (weak)

[$color.palette.gray-200](/foundations/design-token/reference/%24color.palette.gray-200)

#f3f4f5

selected, pressed

root

color

[$color.bg.neutral-weak-pressed](/foundations/design-token/reference/%24color.bg.neutral-weak-pressed)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (weak-pressed)

[$color.palette.gray-300](/foundations/design-token/reference/%24color.palette.gray-300)

#eeeff1

selected, disabled

root

opacity

0.5

### size=small

상태

슬롯

속성

값

enabled

root

height

32px

paddingX

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

label

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

prefixIcon

Icon, Avatar, Image를 넣을 수 있습니다. 들어오는 요소에 따라 좌측 여백이 달라집니다.

size

[$dimension.x3\_5](/foundations/design-token/reference/%24dimension.x3_5)

14px

suffixIcon

size

[$dimension.x3\_5](/foundations/design-token/reference/%24dimension.x3_5)

14px

prefixAvatar

size

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

icon

size

[$dimension.x3\_5](/foundations/design-token/reference/%24dimension.x3_5)

14px

### size=medium

상태

슬롯

속성

값

enabled

root

height

36px

paddingX

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

label

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

prefixIcon

Icon, Avatar, Image를 넣을 수 있습니다. 들어오는 요소에 따라 좌측 여백이 달라집니다.

size

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

suffixIcon

size

[$dimension.x3\_5](/foundations/design-token/reference/%24dimension.x3_5)

14px

prefixAvatar

size

[$dimension.x6](/foundations/design-token/reference/%24dimension.x6)

24px

icon

size

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

### size=large

상태

슬롯

속성

값

enabled

root

height

40px

paddingX

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

label

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

prefixIcon

Icon, Avatar, Image를 넣을 수 있습니다. 들어오는 요소에 따라 좌측 여백이 달라집니다.

size

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

paddingLeft

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

suffixIcon

size

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

prefixAvatar

size

[$dimension.x7](/foundations/design-token/reference/%24dimension.x7)

28px

icon

size

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

### size=small, layout=withText

상태

슬롯

속성

값

enabled

root

minWidth

44px

### size=medium, layout=withText

상태

슬롯

속성

값

enabled

root

minWidth

[$dimension.x12](/foundations/design-token/reference/%24dimension.x12)

48px

### size=large, layout=withText

상태

슬롯

속성

값

enabled

root

minWidth

[$dimension.x13](/foundations/design-token/reference/%24dimension.x13)

52px

### size=small, layout=iconOnly

상태

슬롯

속성

값

enabled

root

minWidth

[$dimension.x8](/foundations/design-token/reference/%24dimension.x8)

32px

### size=medium, layout=iconOnly

상태

슬롯

속성

값

enabled

root

minWidth

[$dimension.x9](/foundations/design-token/reference/%24dimension.x9)

36px

### size=large, layout=iconOnly

상태

슬롯

속성

값

enabled

root

minWidth

[$dimension.x10](/foundations/design-token/reference/%24dimension.x10)

40px

Last updated on 2026. 8. 17.

[이전 문서Checkbox](/components/checkbox)[다음 문서Content Placeholder](/components/content-placeholder)
