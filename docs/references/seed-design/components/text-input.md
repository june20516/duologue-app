<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/components/text-input
fetched: 2026-12-07T07:29:42.700Z
-->

Components(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# Text Input & Textarea

사용자로부터 텍스트를 입력받는 컴포넌트입니다.

Figma[React](/react/components/text-field-input)[Lynx](/lynx/components/text-field-input)iOSAndroid

![Text Input & Textarea cover image](/og/components/text-input.webp)

## [Text Input](#text-input)Copy Anchor Link

한 줄 텍스트를 입력받는 컴포넌트입니다.

[

### Field

Text Input을 Field 내부에서 사용하여 Text Field로 활용할 수 있습니다.







](/components/field)

### [Anatomy](#anatomy)Copy Anchor Link

![Text Input의 Anatomy 이미지. 입력 필드, Container, Clear Button, Prefix/Suffix Slot으로 구성됩니다.](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/3d6ce4d6-1a36-4aa8-9610-866afed24618)

Text Input은 입력 필드, 이를 감싸는 Container, Clear Button (Optional), 그리고 Prefix/Suffix Slot으로 구성됩니다.

### [Properties](#properties)Copy Anchor Link

#### [State](#state)Copy Anchor Link

![Text Input의 State - Enabled, Focused, Error, Error Focused, Disabled, Read Only, AI Loading](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/975cb269-ddc6-40ae-baca-b3e40171137c)

Text Input은 Enabled, Focused, Error, Error Focused, Disabled, Read Only, AI Loading (Figma Only) 상태를 가집니다.

#### [Has Value Property](#has-value-property)Copy Anchor Link

![Text Input의 Has Value Property](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/72764685-892d-4d91-b595-cdcb07a9fbfe)

Text Input에 값이 있는 경우 Has Value Property를 사용할 수 있습니다.

#### [Clear Button Property](#clear-button-property)Copy Anchor Link

![Text Input의 Clear Button Property](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/04393722-daed-4a46-a16a-86c371deabd7)

Text Input에 값이 존재하는 경우, 해당 값을 한 번에 삭제할 수 있는 Clear Button을 표시할 수 있습니다.

#### [Variant](#variant)Copy Anchor Link

![Text Input의 Variant - Outline, Underline](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/e4349975-f163-4444-93f9-5684188e0c1d)

Text Input은 Outline과 Underline 두 가지 스타일을 제공합니다.

![화면의 유일한 Text Input에 Underline Variant가 사용된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/8c53502b-9041-4394-a156-58aab87b3c6a)

![화면의 유일한 Text Input에 Outline Variant가 사용된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/c9a396a2-ee16-40d5-8b95-ee944d877bbb)

Don’t

화면에 하나의 Input만 있는 경우 Underline Variant를 사용하세요.

화면에 하나의 Input만 있는 경우 Underline 사용을 권장합니다.

### [Custom Input](#custom-input)Copy Anchor Link

![Text Input의 Custom Input 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/a1ea7887-cd4a-41ee-a0a6-f8b02c95d197)

Text Input의 입력 영역은 Slot으로 구성되어 있습니다.

특수한 포맷이나 마스킹 등의 기능이 필요한 경우, 포맷과 동작을 직접 정의해서 사용할 수 있습니다.

### [Text Input을 2열로 구성하기](#text-input을-2열로-구성하기)Copy Anchor Link

한 화면에서 입력할 내용이 많을 경우, Input을 2열 레이아웃으로 구성할 수 있습니다.

레이블과 입력값이 짧을 때만 사용하는 것을 권장하며, 레이아웃 사이 간격을 충분히 확보하여 사용자가 실수로 옆 Input을 선택하지 않도록 주의해주세요.

전화번호처럼 입력 형식이 정해진 경우, Input을 나누지 말고 값에 포맷을 자동으로 적용해서 추가 인터랙션 없이 한 번에 입력할 수 있도록 해주세요.

주민등록번호 뒷자리 첫 번째 자리만 받거나 카드번호 뒷자리를 가려야 하는 경우처럼 구간마다 입력 방식이 달라야 한다면, Text Input을 여러 개 나열하지 말고 [Segmented Text Input](/react/components/segmented-text-input)을 사용해주세요. 구간 사이 자동 이동과 붙여넣기를 처리하지만, 구간마다 input이 따로 있어 값 전체를 한 번에 선택하거나 수정할 수는 없습니다. 가릴 필요가 없는 일반 정보는 위처럼 하나의 Input에 포맷을 적용해 받으세요.

* * *

## [Textarea](#textarea)Copy Anchor Link

여러 줄의 텍스트를 입력받을 수 있는 컴포넌트로, 자동 리사이즈를 지원합니다.

[

### Field

Textarea를 Field 내부에서 사용하여 Textarea Field로 활용할 수 있습니다.







](/components/field)

### [Anatomy](#anatomy-1)Copy Anchor Link

![Textarea의 Anatomy 이미지. 입력 필드와 Container로 구성됩니다.](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/15180531-b1d6-4087-b1b0-b8ea143f8722)

Textarea는 입력 필드, 이를 감싸는 Container로 구성됩니다.

### [Properties](#properties-1)Copy Anchor Link

#### [State](#state-1)Copy Anchor Link

![Textarea의 State - Enabled, Focused, Error, Error Focused, Disabled, Read Only, AI Loading](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/11e6d575-f643-424b-be81-3e1e613e523c)

Textarea는 Enabled, Focused, Error, Error Focused, Disabled, Read Only, AI Loading (Figma Only) 상태를 가집니다.

#### [Has Value Property](#has-value-property-1)Copy Anchor Link

![Textarea의 Has Value Property](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/17b242d8-fb8e-4a38-9a26-d75539858098)

Textarea에 값이 있는 경우 Has Value Property를 사용할 수 있습니다.

#### [Auto Size](#auto-size)Copy Anchor Link

![Textarea의 Auto Size 옵션 - 자동 높이 조절](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/2a3c519a-5f3c-4165-b60f-b366b7516628)

Auto Size 옵션을 사용하면 입력된 글자 수에 따라 Textarea의 높이가 자동으로 늘어납니다. 이 경우 Textarea의 최소 높이는 3줄(95px)을 유지해야 합니다. 최대 높이는 기본적으로 제한이 없으며, 필요에 따라 최대 높이를 별도로 지정할 수 있습니다.

![Textarea의 Auto Size 비활성화 시 스크롤 동작](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/b4ad65e8-6011-4581-9303-1620a9c33a74)

Auto Size를 비활성화할 경우, 최소 높이는 2줄(70px)이어야 합니다. 이때는 반드시 최대 높이 값을 지정해야 하며, 내용이 최대 높이를 초과하면 Input 영역 내에서 스크롤이 생성됩니다.

## [Specification](#specification)Copy Anchor Link

### base

상태

슬롯

속성

값

enabled

root

strokeColor

[$color.stroke.neutral-weak](/foundations/design-token/reference/%24color.stroke.neutral-weak)

요소의 외곽을 그려 형태를 만드는 선입니다. 카드, 인풋 필드, 아웃라인 버튼처럼 선 자체가 요소의 경계를 정의할 때 사용됩니다. (weak)

[$color.palette.gray-alpha-400](/foundations/design-token/reference/%24color.palette.gray-alpha-400)

#000f3323

strokeDuration

enabled 상태의 stroke 위에 focused/invalid 상태의 stroke가 fade in/out 되는 데에 걸리는 시간입니다. stroke 두께나 색상 자체를 transition하지 않습니다.

0.1s

strokeTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

value

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

placeholder

color

[$color.fg.placeholder](/foundations/design-token/reference/%24color.fg.placeholder)

[$color.palette.gray-600](/foundations/design-token/reference/%24color.palette.gray-600)

#b0b3ba

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

prefixText

color

[$color.fg.neutral-subtle](/foundations/design-token/reference/%24color.fg.neutral-subtle)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (subtle)

[$color.palette.gray-700](/foundations/design-token/reference/%24color.palette.gray-700)

#868b94

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

prefixIcon

color

[$color.fg.neutral-muted](/foundations/design-token/reference/%24color.fg.neutral-muted)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (muted)

[$color.palette.gray-800](/foundations/design-token/reference/%24color.palette.gray-800)

#555d6d

suffixText

color

[$color.fg.neutral-subtle](/foundations/design-token/reference/%24color.fg.neutral-subtle)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (subtle)

[$color.palette.gray-700](/foundations/design-token/reference/%24color.palette.gray-700)

#868b94

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

suffixIcon

color

[$color.fg.neutral-muted](/foundations/design-token/reference/%24color.fg.neutral-muted)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (muted)

[$color.palette.gray-800](/foundations/design-token/reference/%24color.palette.gray-800)

#555d6d

focused

root

strokeColor

[$color.stroke.neutral-contrast](/foundations/design-token/reference/%24color.stroke.neutral-contrast)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (contrast)

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

invalid

root

strokeColor

[$color.stroke.critical-solid](/foundations/design-token/reference/%24color.stroke.critical-solid)

오류, 경고 또는 중요한 문제를 나타내는 데 사용됩니다. (solid)

[$color.palette.red-700](/foundations/design-token/reference/%24color.palette.red-700)

#fa342c

invalid, focused

root

strokeColor

[$color.stroke.critical-solid](/foundations/design-token/reference/%24color.stroke.critical-solid)

오류, 경고 또는 중요한 문제를 나타내는 데 사용됩니다. (solid)

[$color.palette.red-700](/foundations/design-token/reference/%24color.palette.red-700)

#fa342c

disabled

value

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

placeholder

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

prefixText

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

prefixIcon

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

suffixText

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

suffixIcon

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

### variant=outline

-   기본 스타일입니다.

상태

슬롯

속성

값

enabled

root

strokeWidth

1px

focused

root

strokeWidth

2px

invalid

root

strokeWidth

2px

readonly

root

color

[$color.bg.disabled](/foundations/design-token/reference/%24color.bg.disabled)

[$color.palette.gray-200](/foundations/design-token/reference/%24color.palette.gray-200)

#f3f4f5

disabled

root

color

[$color.bg.disabled](/foundations/design-token/reference/%24color.bg.disabled)

[$color.palette.gray-200](/foundations/design-token/reference/%24color.palette.gray-200)

#f3f4f5

### variant=outline, size=large

-   **variant=outline**: 기본 스타일입니다.
-   **size=large**: 뷰포트 너비와 관계없이 사용할 수 있습니다.

상태

슬롯

속성

값

enabled

root

gap

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

minHeight

[$dimension.x13](/foundations/design-token/reference/%24dimension.x13)

52px

cornerRadius

[$radius.r3](/foundations/design-token/reference/%24radius.r3)

12px

paddingX

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

value

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

placeholder

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

prefixText

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

prefixIcon

size

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

suffixText

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

suffixIcon

size

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

### variant=outline, size=medium

-   **variant=outline**: 기본 스타일입니다.
-   **size=medium**: Breakpoint \`lg\` 이상(데스크톱)에서만 사용하고, 모바일에서는 사용하지 않습니다. 정밀한 선택이 가능한 마우스 입력 환경에서 사이즈를 더 작게 만들고자 할 때 사용합니다.

상태

슬롯

속성

값

enabled

root

gap

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

minHeight

[$dimension.x10](/foundations/design-token/reference/%24dimension.x10)

40px

cornerRadius

[$radius.r2](/foundations/design-token/reference/%24radius.r2)

8px

paddingX

[$dimension.x3\_5](/foundations/design-token/reference/%24dimension.x3_5)

14px

value

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

placeholder

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

prefixText

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

prefixIcon

size

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

suffixText

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

suffixIcon

size

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

### variant=underline

-   화면에 하나의 Input만 있는 경우 사용을 권장합니다.

상태

슬롯

속성

값

enabled

root

strokeBottomWidth

1px

focused

root

strokeBottomWidth

2px

invalid

root

strokeBottomWidth

2px

readonly

value

color

[$color.fg.neutral-muted](/foundations/design-token/reference/%24color.fg.neutral-muted)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (muted)

[$color.palette.gray-800](/foundations/design-token/reference/%24color.palette.gray-800)

#555d6d

placeholder

color

[$color.fg.neutral-muted](/foundations/design-token/reference/%24color.fg.neutral-muted)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (muted)

[$color.palette.gray-800](/foundations/design-token/reference/%24color.palette.gray-800)

#555d6d

### variant=underline, size=large

-   **variant=underline**: 화면에 하나의 Input만 있는 경우 사용을 권장합니다.
-   **size=large**: 뷰포트 너비와 관계없이 사용할 수 있습니다.

상태

슬롯

속성

값

enabled

root

gap

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

minHeight

[$dimension.x10](/foundations/design-token/reference/%24dimension.x10)

40px

paddingY

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

value

fontSize

[$font-size.t6](/foundations/design-token/reference/%24font-size.t6)

1.125rem (18px)

lineHeight

[$line-height.t6](/foundations/design-token/reference/%24line-height.t6)

1.5rem (24px)

placeholder

fontSize

[$font-size.t6](/foundations/design-token/reference/%24font-size.t6)

1.125rem (18px)

lineHeight

[$line-height.t6](/foundations/design-token/reference/%24line-height.t6)

1.5rem (24px)

prefixText

fontSize

[$font-size.t6](/foundations/design-token/reference/%24font-size.t6)

1.125rem (18px)

lineHeight

[$line-height.t6](/foundations/design-token/reference/%24line-height.t6)

1.5rem (24px)

prefixIcon

size

[$dimension.x6](/foundations/design-token/reference/%24dimension.x6)

24px

suffixText

fontSize

[$font-size.t6](/foundations/design-token/reference/%24font-size.t6)

1.125rem (18px)

lineHeight

[$line-height.t6](/foundations/design-token/reference/%24line-height.t6)

1.5rem (24px)

suffixIcon

size

[$dimension.x6](/foundations/design-token/reference/%24dimension.x6)

24px

### variant=underline, size=medium

-   **variant=underline**: 화면에 하나의 Input만 있는 경우 사용을 권장합니다.
-   **size=medium**: Breakpoint \`lg\` 이상(데스크톱)에서만 사용하고, 모바일에서는 사용하지 않습니다. 정밀한 선택이 가능한 마우스 입력 환경에서 사이즈를 더 작게 만들고자 할 때 사용합니다.

상태

슬롯

속성

값

enabled

root

gap

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

minHeight

34px

paddingY

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

value

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

placeholder

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

prefixText

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

prefixIcon

size

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

suffixText

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

suffixIcon

size

[$dimension.x5](/foundations/design-token/reference/%24dimension.x5)

20px

### type=singleline

상태

슬롯

속성

값

### type=multiline, size=large

-   뷰포트 너비와 관계없이 사용할 수 있습니다.

상태

슬롯

속성

값

enabled

root

minHeight

94px

paddingY

[$dimension.x3\_5](/foundations/design-token/reference/%24dimension.x3_5)

14px

### type=multiline, size=medium

-   Breakpoint \`lg\` 이상(데스크톱)에서만 사용하고, 모바일에서는 사용하지 않습니다. 정밀한 선택이 가능한 마우스 입력 환경에서 사이즈를 더 작게 만들고자 할 때 사용합니다.

상태

슬롯

속성

값

enabled

root

minHeight

82px

paddingY

[$dimension.x3](/foundations/design-token/reference/%24dimension.x3)

12px

Last updated on 2026. 11. 3.

[이전 문서Tag Group](/components/tag-group)[다음 문서Time Picker](/components/time-picker)
