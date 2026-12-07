<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/components/tabs
fetched: 2026-12-07T07:29:42.336Z
-->

Components(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# Tabs

한 화면 내에서 콘텐츠를 탭 단위로 구분하여 전환할 수 있는 컴포넌트입니다.

Figma[React](/react/components/tabs)[Lynx](/lynx/components/tabs)

![Tabs cover image](/og/components/tabs.webp)

## [Anatomy](#anatomy)Copy Anchor Link

![Tabs의 Anatomy 이미지 (Line Type)](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/109b0f9d-f5ac-4e68-9a80-79ca0402bb1e)

![Tabs의 Anatomy 이미지 (Chip Type)](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/e6101e13-eea4-41b4-9196-81bbd2830c5d)

Tabs는 Label이 있는 Tab Item의 모음으로 구성되어 있습니다. Tab Item에는 필요에 따라 [Notification Badge](/components/notification-badge)를 표시할 수 있습니다.

## [Properties](#properties)Copy Anchor Link

### [Variant](#variant)Copy Anchor Link

![Tabs의 Variant Property - Line Type과 Chip Type](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/6e3fa1b2-c47f-4cac-b4f8-8bcefc983820)

Tabs 컴포넌트는 두 가지 타입으로 구성되어 있습니다.

Type

스타일/레이아웃

**Line**

Fill 레이아웃 (Tab Item을 꽉 차게 표시), Hug 레이아웃 (레이블 길이에 맞게 표시)

**Chip**

Solid 스타일, Outline 스타일

### [Size](#size)Copy Anchor Link

![Tabs Line Type의 Size - Medium, Small](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/1f089cdd-5489-4f4d-83c6-964110d81e37)

![Tabs Chip Type의 Size - Large, Medium](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/3b3dbc2d-e2b7-4ba6-b488-966faac84561)

Line 타입은 Medium, Small 두 가지 Size를 가집니다. Chip 타입은 Large, Medium 두 가지 Size를 가집니다.

### [State](#state)Copy Anchor Link

![Tabs의 State - Enabled, Selected, Disabled](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/9cfc6ac2-2ba2-4719-978f-3a68960d35f5)

Tab Item은 Enabled, Selected, Disabled 상태를 가집니다.

### [Notification Property](#notification-property)Copy Anchor Link

![Tabs의 Notification Property - Notification Badge 표시 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/fa25acac-74d0-4cdd-ab34-9dad707e59b6)

Tab Item에 탭에 새로운 콘텐츠가 있음을 알리는 [Notification Badge](/components/notification-badge)를 표시할 수 있습니다.

## [Guidelines](#guidelines)Copy Anchor Link

### [Tabs 사이즈와 스타일 선택](#tabs-사이즈와-스타일-선택)Copy Anchor Link

![Line Style - Medium과 Small 사이즈](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/0f4c7a14-1552-4306-9bca-4babe58e8cc0)

![Chip Style - Large와 Medium 사이즈](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/df55d560-ecb4-46e0-b782-63f8d5ce1afd)

Tabs 컴포넌트는 Line과 Chip 두 가지 스타일로 구성되어 있습니다.

Line 타입은 Medium과 Small 두 가지 사이즈를 제공하며, Chip 타입은 Large와 Medium 두 가지 사이즈를 제공합니다. 화면 내 다른 요소와의 조합, 주목도에 따라 스타일과 사이즈를 선택하여 사용할 수 있습니다.

Large 사이즈는 화면 전체 콘텐츠를 전환하는 Navigation 역할에 적합하며, Medium 사이즈는 좁은 영역이나 스크롤 중간에서 서브 콘텐츠를 전환할 때 사용합니다.

Chip 타입을 사용하는 경우, 화면 전체의 콘텐츠를 전환하는 경우에 Solid 스타일을, 일부 콘텐츠를 전환하는 경우에는 Outline 타입을 사용하길 권장합니다.

![Line 스타일 Tabs와 Filter Chip을 조합하여 사용하는 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/9db8fa85-2756-4d06-afba-2fbba49e7f5c)

![Chip 스타일 Tabs와 Filter Chip을 중복하여 사용하는 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/449bceae-998f-4fb4-a4bb-dd4c18218836)

Don’t

Chip 스타일을 중복하여 사용하는 것은 권장하지 않습니다.

또한 화면 내 다른 [Chip](/components/chip) 요소와 조합하여 사용하는 경우 동작에 혼란이 없도록 서로 다른 스타일을 적용해야 합니다.

### [Line 스타일에서 Fill과 Hug 레이아웃 사용하기](#line-스타일에서-fill과-hug-레이아웃-사용하기)Copy Anchor Link

![Fill 레이아웃 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/ae735c80-302f-480d-a5d2-47c6451b730e)

![Hug 레이아웃 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/b82c65df-eb7c-4d7e-bc52-963b75058342)

Line 타입에서는 Tab Item을 꽉 차게 표시하는 Fill 레이아웃과 Tab Item을 레이블 길이에 맞게 표시하는 Hug 레이아웃을 사용할 수 있습니다.

Fill 레이아웃은 Tab Item이 많지 않을 경우에 적합하며, 최대 5개의 탭을 표시할 수 있습니다.

**Tab Item이 6개 이상이거나 레이블이 길어지는 경우에는 Hug 레이아웃 사용을 권장합니다.**

### [탭에 새로운 콘텐츠가 있음을 알리기](#탭에-새로운-콘텐츠가-있음을-알리기)Copy Anchor Link

![Notification Badge를 이벤트 탭에만 표시한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/bba6ddc2-76d5-489e-92e6-39358cd145be)

![여러 탭에 동시에 Notification Badge를 표시하는 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/757839cc-50ea-4add-9de5-1eadee08ff87)

Don’t

Notification을 여러 탭에 동시에 표시하는 것은 지양해야 합니다.

Tab Item에는 새로운 콘텐츠가 있음을 알리는 Notification Badge를 표시할 수 있습니다.

**Notification Badge는 콘텐츠를 확인하면 사라지는 동작을 하며, 여러 탭에 동시에 표시하는 것은 지양해야 합니다.**

### [2 Depth로 Tabs 구조 사용하기](#2-depth로-tabs-구조-사용하기)Copy Anchor Link

![2 Depth Tabs 구조 예시 - Line Fill + Solid Chip, Line Hug + Outline Chip](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/0f1dc484-14f4-47c7-bff0-eceaf68485ca)

2차 카테고리와 같이 Tab의 구조를 이중으로 표시하는 경우 서로 다른 탭의 스타일을 조합하여 사용합니다.

**1차 분류에는 Line 타입, 2차 분류에는 Chip 타입의 Tabs를 조합하여 사용하는 것을 권장합니다.**

## [Specification](#specification)Copy Anchor Link

### [Tablist](#tablist)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

strokeBottomWidth

1px

strokeColor

[$color.stroke.neutral-muted](/foundations/design-token/reference/%24color.stroke.neutral-muted)

의미 단위가 바뀌는 경계를 나누는 선입니다. 섹션과 섹션 사이, 콘텐츠와 액션 영역 사이, 헤더와 본문 경계처럼 한 화면에 한두 번만 등장하는 구분에 사용됩니다. (muted)

[$color.palette.static-black-alpha-300](/foundations/design-token/reference/%24color.palette.static-black-alpha-300)

#00000010

indicator

height

2px

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

transformDuration

[$duration.d4](/foundations/design-token/reference/%24duration.d4)

200ms

transformTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

#### layout=hug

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

indicator

insetX

0px

#### layout=fill

상태

슬롯

속성

값

enabled

root

paddingX

0px

indicator

insetX

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

#### size=small

상태

슬롯

속성

값

enabled

root

height

40px

#### size=medium

상태

슬롯

속성

값

enabled

root

height

44px

### [Tab](#tab)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

scrollMarginX

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

label

color

[$color.fg.neutral-subtle](/foundations/design-token/reference/%24color.fg.neutral-subtle)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (subtle)

[$color.palette.gray-700](/foundations/design-token/reference/%24color.palette.gray-700)

#868b94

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

pressed

root

scaleScope

self

#### size=medium

상태

슬롯

속성

값

enabled

root

minHeight

44px

paddingX

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

paddingY

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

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

#### size=small

상태

슬롯

속성

값

enabled

root

minHeight

40px

paddingX

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

paddingY

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

label

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

fontWeight

[$font-weight.bold](/foundations/design-token/reference/%24font-weight.bold)

700

### [Chip Tablist](#chip-tablist)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

paddingX

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

gap

8px

#### variant=neutralSolid

상태

슬롯

속성

값

enabled

root

gap

8px

#### variant=neutralOutline

상태

슬롯

속성

값

enabled

root

gap

8px

Last updated on 2026. 8. 17.

[이전 문서Table Pagination](/components/table-pagination)[다음 문서Tag Group](/components/tag-group)
