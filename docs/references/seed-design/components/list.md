<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/components/list
fetched: 2026-12-07T07:29:40.979Z
-->

Components(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# List

가로 행으로 구성된 콘텐츠를 표현하는 컴포넌트입니다.

List Item

Figma[React](/react/components/list)[Lynx](/lynx/components/list)iOSAndroid

List Header

Figma[React](/react/components/list)[Lynx](/lynx/components/list)iOSAndroid

![List cover image](/og/components/list.webp)

## [Anatomy](#anatomy)Copy Anchor Link

![List의 Anatomy 이미지. List Item은 Suffix, Prefix, Title, Detail로 구성됩니다.](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/8a2bb523-187e-41db-9ab6-f7a609a60e83)

List Item은 Suffix, Prefix, Title, Detail로 구성됩니다.

**배경색은 가이드에서 시각적 구분을 위해 추가된 것이며, 컴포넌트 자체에는 배경색이 지정되어 있지 않습니다.**

## [Properties](#properties)Copy Anchor Link

### [Align Property](#align-property)Copy Anchor Link

![List Item의 Single Line과 Multi Line Variants](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/875f546d-a6bb-4568-a498-89fb94a2d0b4)

Align의 기본값은 Center입니다. Prefix와 Suffix가 콘텐츠 영역의 수직 중앙에 정렬됩니다. Title과 Detail이 한 줄로 짧게 표시되는 경우에 적합합니다.

![List Item을 상단으로 정렬한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/1e48ea1a-4fa8-4121-bdee-bca281fff893)

Align을 Top으로 설정하면 Prefix와 Suffix가 콘텐츠 영역의 상단에 고정됩니다. Title이 길어져 두 줄 이상으로 넘어가거나, Detail 텍스트가 많아질 때 사용합니다.

### [Highlighted Property](#highlighted-property)Copy Anchor Link

![List의 Highlighted Property](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/a7bc6d86-fb54-4316-85be-e15aacddb406)

List 컴포넌트의 Highlighted prop은 새로운 알림이나 업데이트처럼 사용자의 주목이 필요한 항목을 시각적으로 강조할 때 사용합니다.

### [List State](#list-state)Copy Anchor Link

![List의 State - Enabled, Pressed, Disabled](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/e44abf0c-1740-40d4-af70-8a342c80360e)

List 컴포넌트는 Enabled, Pressed, Disabled 상태를 제공합니다.

### [Prefix Property](#prefix-property)Copy Anchor Link

![List의 Prefix Property](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/daa5518d-d977-4280-bbde-39d8e7cd9f03)

Prefix Slot은 List 좌측에 위치합니다. List Item 컴포넌트는 Prefix에 여러 가지 타입을 프리셋 형태로 제공합니다. 포함된 타입 이외에 다른 요소를 사용하고 싶은 경우 Custom Child Swap을 통해서 변경해주세요.

### [Suffix Property](#suffix-property)Copy Anchor Link

![List의 Suffix Property](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/584c4486-79b7-4755-98a3-95a1cf5deb8b)

Suffix는 List 우측에 위치합니다. List Item 컴포넌트는 Suffix에 여러 가지 타입을 프리셋 형태로 제공합니다. 포함된 타입 이외에 다른 요소를 사용하고 싶은 경우 Custom Child Swap을 통해서 변경해주세요.

### [Detail Property](#detail-property)Copy Anchor Link

![List의 Detail Property](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/b99c7baf-e343-4c2e-b9a7-fd63ecd81982)

Detail은 List 제목 하단에 위치합니다. Sub Text, Tag Group을 기본으로 제공하며 사용처 필요에 따라서 Custom해서 사용할 수 있습니다.

## [Guidelines](#guidelines)Copy Anchor Link

### [List, List Item 사용하기](#list-list-item-사용하기)Copy Anchor Link

![List와 List Item 사용 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/25161a32-7d7b-4485-9835-dc5ff8cb2d36)

![List의 List Item 중 하나가 Pressed 상태인 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/cfa7b090-2622-4deb-bb00-4ae714d31ebe)

List Item은 정보를 가로 행으로 묶어서 표현되는 컴포넌트로 사용자가 빠르게 인지하고 단순한 액션을 필요로 할 때 사용해야 합니다. List는 여러개의 List Item을 묶어서 연속된 열로 표현해야할 때 사용합니다.

List의 부모 컨테이너는 사용처의 의도에 맞게 자유롭게 사용할 수 있습니다.

### [List Header로 묶어서 사용하기](#list-header로-묶어서-사용하기)Copy Anchor Link

![List Header로 묶어서 사용하는 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/8225fee6-2095-429a-b151-1cfbae176edf)

List를 그룹 단위로 묶어서 표현할 수 있도록 List Header 컴포넌트를 제공합니다.

### [List Item 클리커블 사용하지 않기](#list-item-클리커블-사용하지-않기)Copy Anchor Link

![List Item 클리커블을 사용하지 않는 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/a98115ef-dcbc-43aa-9166-3d8051c8ddf5)

List Item은 클리커블 동작을 기본으로 포함하고 있습니다. 사용처에서는 의도와 플로우, 맥락에 따라서 클리커블을 직접 제거해서 사용할 수 있습니다.

### [List Item 내부 간격 조정](#list-item-내부-간격-조정)Copy Anchor Link

![List Item 상하 padding 간격 조정 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/f0d6bfae-0df4-4135-b30e-e4efb1e7bef3)

![List Item 좌우 padding 간격 조정 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/3b5b575d-42f1-4fda-b34e-18ef60ce95b1)

![List Item 내부 간격 조정 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/a7eec513-ed7f-45a2-8efc-f95ecc959aa5)

![한 List 안에서 List Item 간 정렬이 다른 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/3dadd325-c370-410e-a922-b4969e58eb18)

Don’t

내부 간격을 조정할 때 각 Item의 정렬은 일관되어야 합니다.

List Item는 높이, 넓이 패딩 간격을 갖고 있으며, 사용처 의도에 따라서 자유롭게 조정해서 사용할 수 있습니다.

-   간격은 SEED에서 제공하는 Token을 활용해주세요.
-   넓이 간격을 조정할 때는 `{global-gutter=16px}` 보다 좁아지지 않도록 주의해주세요.
-   내부 간격을 조정할 때 List 안에서 각 Item의 정렬이 달라지지 않도록 조심하세요.

### [List Item 클리커블](#list-item-클리커블)Copy Anchor Link

![List Item 클릭 타겟 영역이 하나인 경우](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/735fa707-4bf6-486d-8077-04d2e6e4db86)

List Item은 기본으로 클릭 동작을 제공하며 여러개의 상호작용 가능한 요소와 조합되어 사용할 수 있습니다. List에서 제공하는 Button 컴포넌트 이외에 다른 요소를 Custom하게 사용할 경우 별도 Spec으로 동작 명세를 정의해주세요.

![List Item 클릭 타겟 영역이 두 개인 경우](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/1ee7b23e-e77a-459c-8da1-a305b12a6efe)

![List Item 클릭 타겟 영역이 세 개 이상인 경우](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/d6d382bf-d994-4fa9-bb54-f1cfcdd65c37)

![Help Bubble 등 Floating 요소를 하는 경우](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/dddd4ee7-e9dd-41ac-8424-87707438e4f9)

![List Item에 여러 상호작용 요소를 과도하게 배치한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/84e7cb37-aba6-4d8e-99ac-2e493f212034)

Don’t

하나의 List Item에 4개 이상 상호작용 요소를 구성하는 것은 지양합니다.

**List Item은 표현 공간에 제약이 있기 때문에 복잡하게 상호작용 요소를 조합하지 마세요.**

### [Switch/Checkmark/Radiomark 사용 시](#switchcheckmarkradiomark-사용-시)Copy Anchor Link

List Item의 prefix나 suffix에 [Switchmark](/components/switch#switchmark), [Checkmark](/components/checkbox#checkmark), [Radiomark](/components/radio#radio-mark)를 넣을 때는 List Item 전체를 하나의 클릭 영역으로 사용하여 행 어디를 눌러도 동작이 일어나도록 합니다. 이 경우 prefix/suffix에 [Action Button](/components/action-button)과 같이 자체 클릭 영역이 필요한 요소를 함께 넣지 않습니다.

![List Item suffix에 Switchmark를 배치하고 행 전체를 클릭 영역으로 사용한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/4e19b8cf-23e6-4050-a827-835264b75520)

약관과 같이 별도 화면에서 확인해야 하는 정보가 있는 경우, 레이블 텍스트 안에 하이퍼링크를 사용하되, 행 동작으로 탭이 전파되지 않도록 처리합니다.

![약관 동의 Bottom Sheet에서 각 약관 항목의 '보기' 하이퍼링크로 약관을 별도 화면에서 확인하도록 하고, 체크박스 행 동작과 분리한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/dd2f2506-63ba-4794-a270-8243cf99826b)

### [Concentric Radius](#concentric-radius)Copy Anchor Link

![Concentric Radius 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/88f36bd9-1661-4ba4-b3b5-803e305b9c1f)

List Item을 포함하는 컨테이너의 모서리 반경(radius)에 맞춰 항목의 pressed-inset radius를 유연하게 조정할 수 있습니다.

리스트가 R값을 가진 카드 컨테이너 안에 포함될 때, 컨테이너와 동일한 반경을 그대로 적용하면 시각적으로 반경이 맞지 않게 보일 수 있습니다.

이를 위해 내부 요소의 Radius는 상위 컨테이너의 반경에서 내부 패딩 값만큼 빼서 적용합니다. 예를 들면, 카드 컨테이너의 Radius가 16px, 카드의 Padding이 6px인 경우, 내부 리스트의 Radius는 = 16px - 6px = 10px입니다.

### [List Item을 Select로 Custom하기](#list-item을-select로-custom하기)Copy Anchor Link

![Bottom Sheet와 조합하여 사용하는 경우 - Checkmark](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/e3adcc0a-6ec9-42bd-9c03-957e101412fd)

![Bottom Sheet와 조합하여 사용하는 경우 - Radio Mark](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/9cd52a8a-611a-446f-abc1-a5aad754b9b9)

![List 내부에 Radio Mark를 사용한 경우](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/34eda38d-4139-4a2e-812c-e67956a5fa15)

List Item에 [Checkbox](/components/checkbox), Radio Mark를 조합한다면 Select로 사용할 수 있습니다. Checkbox는 Multi Select (복수 선택), Radio Mark는 Single Select (단일 선택)을 의미합니다.

Single Select을 사용할 경우 List Item이 반드시 2개 이상 포함되어 있어야 올바르게 Select를 구성할 수 있습니다.

![List Item에 Checkbox, Radio Mark를 혼합하여 사용한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/fb1dc7ed-81f3-4a18-b565-0f0aeb9ad998)

Don’t

Single Select(Radio)는 반드시 2개 이상 항목으로 구성되어야 합니다. Single, Multi Select를 하나의 그룹에서 혼합해서 사용하지 마세요.

## [Specification](#specification)Copy Anchor Link

### [List Item](#list-item)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

paddingY

[$dimension.x3](/foundations/design-token/reference/%24dimension.x3)

12px

paddingX

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

color

[$color.bg.transparent](/foundations/design-token/reference/%24color.bg.transparent)

#00000000

colorDuration

[$duration.color-transition](/foundations/design-token/reference/%24duration.color-transition)

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

colorTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

marginDuration

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

marginTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

borderRadiusDuration

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

borderRadiusTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

body

gap

[$dimension.x0\_5](/foundations/design-token/reference/%24dimension.x0_5)

2px

paddingRight

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

title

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

detail

color

[$color.fg.neutral-subtle](/foundations/design-token/reference/%24color.fg.neutral-subtle)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (subtle)

[$color.palette.gray-700](/foundations/design-token/reference/%24color.palette.gray-700)

#868b94

fontSize

[$font-size.t3](/foundations/design-token/reference/%24font-size.t3)

0.8125rem (13px)

lineHeight

[$line-height.t3](/foundations/design-token/reference/%24line-height.t3)

1.125rem (18px)

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

prefix

paddingRight

[$dimension.x3](/foundations/design-token/reference/%24dimension.x3)

12px

prefixIcon

size

22px

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

suffix

gap

[$dimension.x1](/foundations/design-token/reference/%24dimension.x1)

4px

suffixText

color

[$color.fg.neutral-subtle](/foundations/design-token/reference/%24color.fg.neutral-subtle)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (subtle)

[$color.palette.gray-700](/foundations/design-token/reference/%24color.palette.gray-700)

#868b94

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

suffixIcon

size

18px

color

[$color.fg.neutral-subtle](/foundations/design-token/reference/%24color.fg.neutral-subtle)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (subtle)

[$color.palette.gray-700](/foundations/design-token/reference/%24color.palette.gray-700)

#868b94

pressed

root

color

[$color.bg.transparent-pressed](/foundations/design-token/reference/%24color.bg.transparent-pressed)

[$color.palette.static-black-alpha-100](/foundations/design-token/reference/%24color.palette.static-black-alpha-100)

#00000007

marginX

pressed 시 배경 레이어는 좌우 폭이 marginX만큼 줄어들고, 배경 레이어 위 요소들이 위치하는 레이아웃 레이어는 scale로 인해 전체적으로 줄어드는 형태로 두 레이어가 별개로 작동합니다. 이 값은 OS 동작 줄이기 설정의 영향을 받지 않습니다.

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

cornerRadius

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

scaleScope

content

highlighted

root

color

[$color.bg.brand-weak](/foundations/design-token/reference/%24color.bg.brand-weak)

브랜드와 관련된 요소들이 즉각적으로 인식될 수 있도록 돕습니다. 화면에서 가장 중요한 액션을 강조하는데 사용할 수 있습니다. (weak)

[$color.palette.carrot-100](/foundations/design-token/reference/%24color.palette.carrot-100)

#fff2ec

highlighted, pressed

root

color

[$color.bg.brand-weak-pressed](/foundations/design-token/reference/%24color.bg.brand-weak-pressed)

브랜드와 관련된 요소들이 즉각적으로 인식될 수 있도록 돕습니다. 화면에서 가장 중요한 액션을 강조하는데 사용할 수 있습니다. (weak-pressed)

[$color.palette.carrot-200](/foundations/design-token/reference/%24color.palette.carrot-200)

#ffe8db

disabled

title

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

detail

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

prefixIcon

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

suffixIcon

color

[$color.fg.disabled](/foundations/design-token/reference/%24color.fg.disabled)

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

### [List Header](#list-header)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

paddingX

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

paddingY

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

gap

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

#### variant=mediumWeak

상태

슬롯

속성

값

enabled

root

fontWeight

[$font-weight.medium](/foundations/design-token/reference/%24font-weight.medium)

500

color

[$color.fg.neutral-subtle](/foundations/design-token/reference/%24color.fg.neutral-subtle)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (subtle)

[$color.palette.gray-700](/foundations/design-token/reference/%24color.palette.gray-700)

#868b94

#### variant=boldSolid

상태

슬롯

속성

값

enabled

root

fontWeight

[$font-weight.bold](/foundations/design-token/reference/%24font-weight.bold)

700

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

Last updated on 2026. 8. 17.

[이전 문서Input Button](/components/input-button)[다음 문서Manner Temp & Manner Temp Badge](/components/manner-temp)
