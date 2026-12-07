<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/components/bottom-sheet
fetched: 2026-12-07T07:29:39.551Z
-->

Components(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# Bottom Sheet

화면 하단에서 올라오는 모달 컴포넌트입니다. 추가 정보나 액션 목록을 제공하면서도 현재 컨텍스트를 유지할 때 사용됩니다.

Figma[React](/react/components/bottom-sheet)[Lynx](/lynx/components/bottom-sheet)iOSAndroid

![Bottom Sheet cover image](/og/components/bottom-sheet.webp)

## [Anatomy](#anatomy)Copy Anchor Link

![Bottom Sheet의 Anatomy 이미지. Backdrop, Container, Header, Close button, Footer로 구성됩니다.](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/e30a843e-817f-40c8-9ec3-fa35359eb8c5)

Bottom Sheet는 Backdrop, Container, Header, Close button, Footer가 조합되어 제공됩니다.

## [Properties](#properties)Copy Anchor Link

### [Header Layout Property](#header-layout-property)Copy Anchor Link

![Bottom Sheet의 Header Layout Property](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/31b2952d-34ef-472a-aad8-9c6c0a043b5d)

Header는 Title과 Description으로 구성되며 콘텐츠에 따라 위치를 변경할 수 있습니다.

### [Show Handle Property](#show-handle-property)Copy Anchor Link

![Bottom Sheet의 Show Handle Property - Handle 표시 여부](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/e834cd42-4855-4fef-a25a-fd025165e066)

![Bottom Sheet의 Show Handle Property - Handle의 Enabled와 Pressed 상태](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/4cd3a9b1-d447-45e8-bfe6-224309b2550e)

Bottom Sheet를 드래그로 닫거나, 스냅 포인트를 설정해 확장 및 축소할 수 있는 Handle을 표시할 수 있습니다. Handle은 Enabled와 Pressed 상태를 가집니다.

### [Show Close Button Property](#show-close-button-property)Copy Anchor Link

![Bottom Sheet의 Show Close Button Property - Close Button 표시 여부](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/eccba539-a5e0-4f72-88e7-854cc15647aa)

Close Button 사용 여부를 제공합니다. Close Button은 내부에 터치 영역을 보장하기 위한 프레임이 포함되어있습니다.

![Bottom Sheet의 Close Button의 Target Size](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/d6e1eeb2-9cc2-4e56-ac32-9d7d15788015)

**Close Button의 Target Size는 40\*40입니다.**

### [Show Description Property](#show-description-property)Copy Anchor Link

![Bottom Sheet의 Show Description Property - Description 표시 여부](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/9c3f2337-b56f-4a23-a1d2-40ebcbba0274)

Header를 사용할 경우 Title은 반드시 포함되어야 하고, Description은 부가 설명을 위해 추가할 수 있습니다.

### [Show Footer Property](#show-footer-property)Copy Anchor Link

![Bottom Sheet의 Show Footer Property - Footer 표시 여부](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/7a212e23-a746-42de-a9de-1b2f762504a9)

Footer 사용 여부를 제공합니다.

### [Bottom Sheet Content](#bottom-sheet-content)Copy Anchor Link

Bottom Sheet Container 내부에는 디자인 편의를 위해서 Bottom Sheet에 자주 활용되는 케이스를 제공합니다. 이 옵션은 디자인 편의를 위해 Figma에서만 제공합니다.

![Bottom Sheet의 Content Area](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/b3304800-2b30-447c-be6b-04ac1b877c21)

## [Guidelines](#guidelines)Copy Anchor Link

### [Bottom Sheet의 Content Area](#bottom-sheet의-content-area)Copy Anchor Link

![Bottom Sheet의 Content Area - 유연한 크기 조정](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/dfba8d90-93a8-49d3-936d-e20bd535e866)

Bottom Sheet는 콘텐츠의 양과 사용 가능한 공간에 따라 유연하게 크기가 조정되고 모든 요소들을 담을 수 있습니다.

Content Area의 크기는 내부에 담긴 요소들이 차지하는 공간에 따라 결정됩니다.

**Figma tip: Content Area는 Slot을 활용해 표현할 수 있어요**

### [Bottom Sheet 최대 너비](#bottom-sheet-최대-너비)Copy Anchor Link

![Bottom Sheet 최대 너비 480px](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/89ac02f5-2346-4f8b-9fb3-19f355cc24fe)

Bottom Sheet는 화면 너비 최대 480px까지 보여집니다.

### [Bottom Sheet의 닫기 동작](#bottom-sheet의-닫기-동작)Copy Anchor Link

![Bottom Sheet의 닫기 동작 - 드래그, 바깥 영역 터치](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/45a5f9b1-26fd-4498-9fe8-bdd5d22b656a)

![Bottom Sheet의 닫기 동작 - CTA, Close Button](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/9b87f25b-88ef-4678-ba36-4bfbe45eb979)

Bottom Sheet는 기본적으로 아래로 드래그하거나 바깥을 누르면 닫힙니다. 필요에 따라 상단이나 하단 CTA에 닫는 동작을 추가할 수 있습니다.

복잡한 양식을 작성하거나 결제할 때처럼 실수하면 안 되는 중요한 작업이나, Bottom Sheet 안에서 화면이 바뀔 때는 상단에 닫기 버튼을 넣는 것이 좋습니다. 이런 경우에는 핸들을 제거해서 실수로 닫히는 것을 방지하는 것을 권장합니다.

### [Snap Point 사용하기](#snap-point-사용하기)Copy Anchor Link

![Bottom Sheet를 위로 드래그해서 확장](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/5fd01ed1-da4b-483d-a404-ddac3ac49b68)

![Bottom Sheet를 아래로 드래그해서 축소](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/22a8ef97-15b8-41f0-9a59-6cfed68c54b9)

Bottom Sheet에 Snap Point를 추가하여 시트의 높이를 확장하거나 축소할 수 있습니다.

스냅 포인트는 최소 2개(최대, 중간) 설정해야 하며, 필요한 경우 3개(최대, 중간, 최소)까지 설정할 수 있습니다.

스냅 포인트의 기본값은 최대(화면의 90%), 중간(50%), 최소(10%)로 설정되어 있습니다. 화면 비율(%)이나 픽셀(px) 단위로 지정할 수 있습니다.

**Snap Point를 추가하는 경우 Handle을 반드시 표시해야 합니다.**

### [Bottom Sheet 최대 높이](#bottom-sheet-최대-높이)Copy Anchor Link

![Bottom Sheet이 최대 높이를 차지한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/9a625e1d-16bf-471c-8c22-428d63563bd1)

![Bottom Sheet 대신 개별 페이지로 표현한 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/941f3ecf-d07f-4252-aad8-fe4954fdf387)

Bottom Sheet의 최대 높이는 화면 전체 높이의 90%를 넘지 않는 것을 권장합니다.

Bottom Sheet의 콘텐츠가 많아 화면 전체 높이의 90%를 넘는 경우 스크롤보다는 페이지로 표현하는 것을 권장합니다.

### [스크롤 시](#스크롤-시)Copy Anchor Link

![Bottom Sheet의 스크롤 영역](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/248063fc-992b-47d9-b741-a344c42119cb)

Bottom Sheet의 콘텐츠가 많거나 해상도 등으로 인해 화면 전체 높이의 90%를 넘는 경우 스크롤이 발생합니다. 스크롤은 content area 내에서 발생합니다.

![Bottom Sheet의 Scroll Fog 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/cc6dfe40-7efc-4de0-b448-673d2c956b08)

스크롤이 발생되는 경우, 하단에 콘텐츠가 더 있다는 것을 알려주는 시각적 장치로 [Scroll Fog](/components/scroll-fog)가 나타납니다.

### [Title, Description의 길이](#title-description의-길이)Copy Anchor Link

![너무 긴 Title과 Description을 사용하는 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/fb87c95f-3632-428f-bb67-72cebc164a3d)

Don’t

글이 너무 길어지지 않도록 주의해주세요.

글이 너무 길어지지 않도록 주의해주세요.

### [키보드가 나타날 경우](#키보드가-나타날-경우)Copy Anchor Link

![Bottom Sheet에서 키보드 표시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/864ac84b-73a5-4562-a093-01e4678bbc3d)

Bottom Sheet에서 텍스트 필드 등의 요소를 통해 키보드를 활성화해야 하는 경우, 키보드가 sheet 하단에 나타납니다.

Bottom Sheet 내에 [Input](/components/text-input) 등 키보드를 표시하는 요소가 있는 경우, 키보드 노출 여부에 따라 사용 가능한 화면 높이와 Bottom Sheet의 높이가 함께 달라질 수 있습니다.

## [Specification](#specification)Copy Anchor Link

### [Bottom Sheet](#bottom-sheet)Copy Anchor Link

#### base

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

[$duration.d6](/foundations/design-token/reference/%24duration.d6)

300ms

enterTimingFunction

[$timing-function.enter](/foundations/design-token/reference/%24timing-function.enter)

cubic-bezier(0, 0, 0.15, 1)

enterOpacity

0

exitDuration

[$duration.d4](/foundations/design-token/reference/%24duration.d4)

200ms

exitTimingFunction

[$timing-function.exit](/foundations/design-token/reference/%24timing-function.exit)

cubic-bezier(0.35, 0, 1, 1)

exitOpacity

0

content

content는 가로 기준으로 안전 영역의 가운데에 놓이고, 하단 inset을 content의 하단 패딩으로 적용합니다.

color

[$color.bg.layer-floating](/foundations/design-token/reference/%24color.bg.layer-floating)

화면의 모든 콘텐츠 위를 덮으며(floating) 나타나는 임시 레이어입니다. 사용자의 상호작용을 필요로 하는 모달(Modal)성 요소들이 여기에 속합니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

maxWidth

480px

maxHeightFraction

inset을 빼지 않은 viewport height 또는 parent height에 대한 최대 비율입니다. 최대 높이는 min(maxHeightFraction × 높이, 상단 inset을 뺀 높이)이므로, content는 상단 안전 영역 경계까지만 커집니다.

0.9

topCornerRadius

[$radius.r6](/foundations/design-token/reference/%24radius.r6)

24px

enterDuration

[$duration.d6](/foundations/design-token/reference/%24duration.d6)

300ms

enterTimingFunction

[$timing-function.enter-expressive](/foundations/design-token/reference/%24timing-function.enter-expressive)

cubic-bezier(0.03, 0.4, 0.1, 1)

exitDuration

[$duration.d4](/foundations/design-token/reference/%24duration.d4)

200ms

exitTimingFunction

[$timing-function.exit](/foundations/design-token/reference/%24timing-function.exit)

cubic-bezier(0.35, 0, 1, 1)

header

gap

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

paddingTop

[$dimension.x6](/foundations/design-token/reference/%24dimension.x6)

24px

paddingBottom

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

body

paddingX

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

footer

paddingX

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

paddingTop

[$dimension.x3](/foundations/design-token/reference/%24dimension.x3)

12px

paddingBottom

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

title

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

fontSize

[$font-size.t8](/foundations/design-token/reference/%24font-size.t8)

1.375rem (22px)

lineHeight

[$line-height.t8](/foundations/design-token/reference/%24line-height.t8)

1.875rem (30px)

fontWeight

[$font-weight.bold](/foundations/design-token/reference/%24font-weight.bold)

700

description

color

[$color.fg.neutral-muted](/foundations/design-token/reference/%24color.fg.neutral-muted)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (muted)

[$color.palette.gray-800](/foundations/design-token/reference/%24color.palette.gray-800)

#555d6d

fontSize

[$font-size.t5](/foundations/design-token/reference/%24font-size.t5)

1rem (16px)

lineHeight

[$line-height.t5](/foundations/design-token/reference/%24line-height.t5)

1.375rem (22px)

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

paddingX

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

closeButton

fromTop

[$dimension.x6](/foundations/design-token/reference/%24dimension.x6)

24px

fromRight

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

#### headerAlignment=left, closeButton=true

상태

슬롯

속성

값

enabled

title

paddingRight

56px

paddingLeft

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

#### headerAlignment=left, closeButton=false

상태

슬롯

속성

값

enabled

title

paddingLeft

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

paddingRight

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

#### headerAlignment=center, closeButton=true

상태

슬롯

속성

값

enabled

title

paddingLeft

56px

paddingRight

56px

#### headerAlignment=center, closeButton=false

상태

슬롯

속성

값

enabled

title

paddingLeft

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

paddingRight

[$dimension.spacing-x.global-gutter](/foundations/design-token/reference/%24dimension.spacing-x.global-gutter)

화면 전체에 적용되는 기본 수평 padding 값입니다.

[$dimension.x4](/foundations/design-token/reference/%24dimension.x4)

16px

### [Bottom Sheet Handle](#bottom-sheet-handle)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

fromTop

6px

width

36px

height

4px

color

[$color.palette.gray-400](/foundations/design-token/reference/%24color.palette.gray-400)

#dcdee3

borderRadius

9999px

colorDuration

[$duration.color-transition](/foundations/design-token/reference/%24duration.color-transition)

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

colorTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

touchArea

width

44px

height

44px

pressed

root

color

[$color.palette.gray-500](/foundations/design-token/reference/%24color.palette.gray-500)

#d1d3d8

### [Bottom Sheet Close Button](#bottom-sheet-close-button)Copy Anchor Link

#### base

상태

슬롯

속성

값

enabled

root

color

[$color.bg.neutral-weak](/foundations/design-token/reference/%24color.bg.neutral-weak)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (weak)

[$color.palette.gray-200](/foundations/design-token/reference/%24color.palette.gray-200)

#f3f4f5

cornerRadius

[$radius.full](/foundations/design-token/reference/%24radius.full)

9999px

targetSize

44px

size

28px

icon

color

[$color.fg.neutral](/foundations/design-token/reference/%24color.fg.neutral)

일반적인 콘텐츠에 사용되는 기본 색상입니다.

[$color.palette.gray-1000](/foundations/design-token/reference/%24color.palette.gray-1000)

#1a1c20

size

14px

pressed

root

color

[$color.bg.neutral-weak-pressed](/foundations/design-token/reference/%24color.bg.neutral-weak-pressed)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (weak-pressed)

[$color.palette.gray-300](/foundations/design-token/reference/%24color.palette.gray-300)

#eeeff1

scaleScope

self

Last updated on 2026. 8. 17.

[이전 문서Bottom Navigation](/components/bottom-navigation)[다음 문서Callout](/components/callout)
