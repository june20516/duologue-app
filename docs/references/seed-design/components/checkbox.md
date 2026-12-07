<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/components/checkbox
fetched: 2026-12-07T07:29:39.968Z
-->

Components(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# Checkbox

사용자가 하나 이상의 옵션을 선택할 수 있게 해주는 컴포넌트입니다. 목록에서 여러 항목을 선택하거나 약관 동의와 같은 선택적 작업에 사용됩니다.

Figma[React](/react/components/checkbox)[Lynx](/lynx/components/checkbox)iOSAndroid

![Checkbox cover image](/og/components/checkbox.webp)

[

### Field

Checkbox Group을 Field 내부에서 사용하여 Checkbox Group Field로 활용할 수 있습니다.







](/components/field)

## [Anatomy](#anatomy)Copy Anchor Link

![Checkbox의 Anatomy 이미지. Checkmark와 Label로 구성됩니다.](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/4abee357-6c7d-4176-b62d-bb5018ee3889)

Checkbox는 Checkmark와 Label로 구성됩니다. Checkmark는 개별 컴포넌트로 제공되어서 자유롭게 조합해서 사용할 수 있습니다.

## [Properties](#properties)Copy Anchor Link

### [Size, Weight](#size-weight)Copy Anchor Link

![Checkbox의 Size와 Weight Property - Medium, Large 사이즈와 Regular, Bold 굵기](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/b0981b81-370d-47ab-b9cc-583a81ef3fe4)

Checkbox는 Medium, Large 사이즈로 제공됩니다. 강조해야 하거나 그룹으로 사용해야 하는 경우에 따라서 Weight를 조정해서 활용할 수 있습니다.

### [Tone](#tone)Copy Anchor Link

![Checkbox의 Tone Property - Neutral](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/b6b75e17-8b9c-49ed-addd-06c78b568e23)

Checkbox는 Neutral을 기본으로 사용할 수 있습니다.

### [Shape](#shape)Copy Anchor Link

![Checkbox의 Shape Property - Square, Ghost](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/01233f6a-d921-4367-94a5-16cb8effa532)

Checkbox는 Square, Ghost 두 가지 Shape으로 제공됩니다. Checkmark도 동일하게 제공되니 참고하세요.

### [State](#state)Copy Anchor Link

![Checkbox의 State - Selected, Unselected, Indeterminate 상태와 Enabled, Pressed, Disabled 조합](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/d8601edd-6d6d-40cc-8c03-6ca3023e93a4)

Checkbox는 선택(Selected), 미선택(Unselected), 불확실(Indeterminate) 상태를 가지며, 이 각각의 상태는 사용자의 상호작용에 따라 활성화(Enabled), 비활성화(Disabled), 눌림(Pressed)의 상태로 조합되어 표현됩니다.

## [Guidelines](#guidelines)Copy Anchor Link

### [Checkbox touch target](#checkbox-touch-target)Copy Anchor Link

![Checkbox의 Touch Target 영역 - Label 포함 영역](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/4c7f28c7-da5f-4601-8fa1-03f624503449)

![Checkbox의 Touch Target 영역 - Row 전체 영역](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/1dbf2549-cf85-44f3-91a5-cb312038d9b6)

Checkbox는 Label을 포함한 영역이 Target으로 동작합니다. List처럼 Checkmark를 조합해서 사용하는 경우 전체 Row가 Target 영역이 되어야 합니다.

### [Checkbox group 사용하기](#checkbox-group-사용하기)Copy Anchor Link

![Checkbox Group 사용 예시 - 부모 Checkbox와 자식 Checkbox 구성: 모든 항목 선택 안 됨](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/338bf4ce-182f-425c-9025-0c22437064c6)

![Checkbox Group 사용 예시 - 부모 Checkbox와 자식 Checkbox 구성: 모든 항목 선택됨](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/962c0da2-f997-4740-b8b7-c20aca94fd78)

![Checkbox Group 사용 예시 - 부모 Checkbox와 자식 Checkbox 구성: 일부 항목 선택됨](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/cb34889b-288f-4bc0-9916-46913f562ac1)

![Checkbox Group 사용 예시 - 부모 Checkbox가 없는 구성](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/ccdd29b1-ceff-4b6c-b1f8-a826be3b21f7)

![Checkbox Group 사용 예시 - 응용](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/084bad1d-d2d4-4bd3-9529-336e2048f758)

Checkbox는 여러 항목을 그룹으로 묶어서 제공할 수 있습니다. 그룹으로 묶이는 경우 필요에 따라서 부모 Checkbox를 최상단에 배치하세요.

부모 Checkbox를 선택하면 모든 자식 Checkbox가 선택됩니다. 자식 Checkbox 일부만 선택하면 부모 Checkbox는 Indeterminate 상태로 표시됩니다.

### [Shape 결정하기](#shape-결정하기)Copy Anchor Link

![Checkbox Shape 선택 가이드 - Ghost](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/d315cc82-fa01-46d9-9721-f1fbc9f0da9a)

![Checkbox Shape 선택 가이드 - Square](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/e4c16c89-273c-4f50-a3d1-aa5b494af2f1)

필수 선택 항목이 아니고, 3개 이하 항목으로 구성되는 경우 Ghost를 사용하는 것을 권장합니다. 필수 선택 항목이고 사용자가 해당 내용을 인지해야 하는 경우 명시적인 Square을 사용하세요.

### [Checkbox vs. Switch](#checkbox-vs-switch)Copy Anchor Link

![Checkbox와 Switch 비교표](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/f694b0f1-704c-4e02-9269-30550ce3563b)

Checkbox와 [Switch](/components/switch)는 사용자의 선택 여부를 표시하는 컴포넌트입니다.

속성

Checkbox

Switch

**선택값 적용**

저장하기 등의 액션을 수행해야 값이 저장됨 (권장)

별다른 액션이 없어도 즉시 적용됨 (권장)

**항목 구성 방식**

하나의 카테고리에 여러 항목으로 나열할 수 있음

개별 항목으로 구성하는 것을 권장

**하위 항목 구성**

부모가 모든 하위 항목을 선택/해제할 수 있음

부모와 하위 항목간 관계가 없음

## [Specification](#specification)Copy Anchor Link

### [Checkbox Group](#checkbox-group)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

gapY

[$dimension.x1](/foundations/design-token/reference/%24dimension.x1)

4px

### [Checkbox](#checkbox)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

label

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

root

root 전체가 누르는 영역이며, pressed 피드백은 Checkmark의 축소로 표현됩니다.

gap

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

disabled

label

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

#### weight=regular

상태

슬롯

속성

값

enabled

label

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

#### weight=bold

상태

슬롯

속성

값

enabled

label

fontWeight

[$font-weight.bold](/foundations/design-token/reference/%24font-weight.bold)

700

#### size=medium

상태

슬롯

속성

값

enabled

root

root 전체가 누르는 영역이며, pressed 피드백은 Checkmark의 축소로 표현됩니다.

minHeight

[$dimension.x8](/foundations/design-token/reference/%24dimension.x8)

32px

label

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

#### size=large

상태

슬롯

속성

값

enabled

root

root 전체가 누르는 영역이며, pressed 피드백은 Checkmark의 축소로 표현됩니다.

minHeight

[$dimension.x9](/foundations/design-token/reference/%24dimension.x9)

36px

label

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

### [Checkmark](#checkmark)Copy Anchor Link

#### base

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

pressed

root

scaleScope

감싸는 컴포넌트가 자체 pressed 피드백을 주는 경우(List Item 등)에는 이 값이 적용되지 않습니다.

self

#### variant=square

-   필수 선택 항목이고 사용자가 해당 내용을 인지해야 하는 경우 사용합니다.

상태

슬롯

속성

값

enabled

root

strokeWidth

1px

strokeColor

[$color.stroke.neutral-weak](/foundations/design-token/reference/%24color.stroke.neutral-weak)

요소의 외곽을 그려 형태를 만드는 선입니다. 카드, 인풋 필드, 아웃라인 버튼처럼 선 자체가 요소의 경계를 정의할 때 사용됩니다. (weak)

[$color.palette.gray-alpha-400](/foundations/design-token/reference/%24color.palette.gray-alpha-400)

#000f3323

pressed

root

color

[$color.bg.transparent-pressed](/foundations/design-token/reference/%24color.bg.transparent-pressed)

[$color.palette.static-black-alpha-100](/foundations/design-token/reference/%24color.palette.static-black-alpha-100)

#00000007

enabled, selected

root

strokeWidth

0px

strokeColor

#00000000

disabled

root

color

[$color.bg.disabled](/foundations/design-token/reference/%24color.bg.disabled)

[$color.palette.gray-200](/foundations/design-token/reference/%24color.palette.gray-200)

#f3f4f5

strokeColor

[$color.stroke.neutral-weak](/foundations/design-token/reference/%24color.stroke.neutral-weak)

요소의 외곽을 그려 형태를 만드는 선입니다. 카드, 인풋 필드, 아웃라인 버튼처럼 선 자체가 요소의 경계를 정의할 때 사용됩니다. (weak)

[$color.palette.gray-alpha-400](/foundations/design-token/reference/%24color.palette.gray-alpha-400)

#000f3323

icon

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

disabled, selected

icon

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

#### variant=square, tone=brand

-   필수 선택 항목이고 사용자가 해당 내용을 인지해야 하는 경우 사용합니다.

상태

슬롯

속성

값

enabled, selected

root

color

[$color.bg.brand-solid](/foundations/design-token/reference/%24color.bg.brand-solid)

브랜드와 관련된 요소들이 즉각적으로 인식될 수 있도록 돕습니다. 화면에서 가장 중요한 액션을 강조하는데 사용할 수 있습니다. (solid)

[$color.palette.carrot-600](/foundations/design-token/reference/%24color.palette.carrot-600)

#ff6600

icon

color

[$color.fg.on-brand-solid](/foundations/design-token/reference/%24color.fg.on-brand-solid)

브랜드 Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.static-white](/foundations/design-token/reference/%24color.palette.static-white)

#ffffff

pressed, selected

root

color

[$color.bg.brand-solid-pressed](/foundations/design-token/reference/%24color.bg.brand-solid-pressed)

브랜드와 관련된 요소들이 즉각적으로 인식될 수 있도록 돕습니다. 화면에서 가장 중요한 액션을 강조하는데 사용할 수 있습니다. (solid-pressed)

[$color.palette.carrot-700](/foundations/design-token/reference/%24color.palette.carrot-700)

#e14d00

#### variant=square, tone=neutral

-   필수 선택 항목이고 사용자가 해당 내용을 인지해야 하는 경우 사용합니다.

상태

슬롯

속성

값

enabled, selected

root

color

[$color.bg.neutral-solid](/foundations/design-token/reference/%24color.bg.neutral-solid)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (solid)

[$color.palette.gray-900](/foundations/design-token/reference/%24color.palette.gray-900)

#2a3038

icon

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

pressed, selected

root

color

[$color.bg.neutral-solid-pressed](/foundations/design-token/reference/%24color.bg.neutral-solid-pressed)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (solid-pressed)

[$color.palette.gray-800](/foundations/design-token/reference/%24color.palette.gray-800)

#555d6d

#### variant=ghost

-   필수 선택 항목이 아니고, 3개 이하 항목으로 구성되는 경우 사용하는 것을 권장합니다.

상태

슬롯

속성

값

enabled

icon

color

[$color.fg.placeholder](/foundations/design-token/reference/%24color.fg.placeholder)

[$color.palette.gray-600](/foundations/design-token/reference/%24color.palette.gray-600)

#b0b3ba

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

[$color.bg.transparent-pressed](/foundations/design-token/reference/%24color.bg.transparent-pressed)

[$color.palette.static-black-alpha-100](/foundations/design-token/reference/%24color.palette.static-black-alpha-100)

#00000007

disabled

icon

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

disabled, selected

icon

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

#### variant=ghost, tone=brand

-   필수 선택 항목이 아니고, 3개 이하 항목으로 구성되는 경우 사용하는 것을 권장합니다.

상태

슬롯

속성

값

enabled, selected

icon

color

[$color.fg.brand](/foundations/design-token/reference/%24color.fg.brand)

브랜드와 관련된 요소들이 즉각적으로 인식될 수 있도록 돕습니다.

[$color.palette.carrot-600](/foundations/design-token/reference/%24color.palette.carrot-600)

#ff6600

pressed, selected

root

color

[$color.palette.carrot-200](/foundations/design-token/reference/%24color.palette.carrot-200)

#ffe8db

#### variant=ghost, tone=neutral

-   필수 선택 항목이 아니고, 3개 이하 항목으로 구성되는 경우 사용하는 것을 권장합니다.

상태

슬롯

속성

값

enabled, selected

icon

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

pressed, selected

root

color

[$color.palette.gray-200](/foundations/design-token/reference/%24color.palette.gray-200)

#f3f4f5

#### size=medium

상태

슬롯

속성

값

enabled

root

size

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

cornerRadius

[$radius.r1](/foundations/design-token/reference/%24radius.r1)

4px

#### size=large

상태

슬롯

속성

값

enabled

root

size

[$dimension.x6](/foundations/design-token/reference/%24dimension.x6)

24px

cornerRadius

[$radius.r1](/foundations/design-token/reference/%24radius.r1)

4px

#### variant=square, size=medium

-   필수 선택 항목이고 사용자가 해당 내용을 인지해야 하는 경우 사용합니다.

상태

슬롯

속성

값

enabled

icon

size

12px

#### variant=square, size=large

-   필수 선택 항목이고 사용자가 해당 내용을 인지해야 하는 경우 사용합니다.

상태

슬롯

속성

값

enabled

icon

size

14px

#### variant=ghost, size=medium

-   필수 선택 항목이 아니고, 3개 이하 항목으로 구성되는 경우 사용하는 것을 권장합니다.

상태

슬롯

속성

값

enabled

icon

size

14px

#### variant=ghost, size=large

-   필수 선택 항목이 아니고, 3개 이하 항목으로 구성되는 경우 사용하는 것을 권장합니다.

상태

슬롯

속성

값

enabled

icon

size

18px

Last updated on 2026. 8. 17.

[이전 문서Callout](/components/callout)[다음 문서Chip](/components/chip)
