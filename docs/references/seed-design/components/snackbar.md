<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/components/snackbar
fetched: 2026-12-07T07:29:41.865Z
-->

Components(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# Snackbar

화면 하단에 일시적으로 나타나 상태나 결과를 안내하는 컴포넌트입니다.

Figma[React](/react/components/snackbar)iOSAndroid

![Snackbar cover image](/og/components/snackbar.webp)

## [Anatomy](#anatomy)Copy Anchor Link

![Snackbar의 Anatomy 이미지. Container, Text, Prefix Icon, Action으로 구성됩니다.](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/c2c42744-2264-47ab-a313-072284b09ee5)

Snackbar 컴포넌트는 텍스트와 컨테이너로 구성되며 필요에 따라 Prefix Icon과 Action을 표시할 수 있습니다.

## [Properties](#properties)Copy Anchor Link

### [Variant](#variant)Copy Anchor Link

![Snackbar의 Variant Property - Default, Positive, Critical](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/550eb889-2eda-4002-8162-e8233ba2d7c5)

Snackbar 컴포넌트는 기본적인 메시지 전달을 위한 Default, 완료나 성공 메시지를 표현하는 Positive, 오류나 실패 메시지를 표현하는 Critical 총 세 가지 타입을 제공합니다.

### [Action Property](#action-property)Copy Anchor Link

![Snackbar의 Action Property - Text 버튼](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/047dc880-58ca-4696-9fec-067df34f84bf)

Text로 구성된 보조 Action을 표시할 수 있습니다.

## [Guidelines](#guidelines)Copy Anchor Link

### [Snackbar 사용하기](#snackbar-사용하기)Copy Anchor Link

![Snackbar 사용 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/81e07676-ad67-43b2-ba26-fd36c2ca304e)

Snackbar는 텍스트를 통해 간결한 피드백을 제공하는 컴포넌트입니다.

저장/업로드/동기화 등 백그라운드 작업 완료 알림이나 사용자가 방금 수행한 액션에 대한 안내 용도로 사용할 수 있습니다. 또한 '되돌리기' 등 짧은 시간 동안만 유효한 보조 액션을 제공합니다.

Snackbar는 낮은 심각도의 상태를 공유하는 용도로만 사용해야 하며, 다음 상황에서는 사용을 피해야 합니다.

사용을 피해야 할 상황

대안

사용자의 결정이 필요한 중요한 선택

[Bottom Sheet](/components/bottom-sheet), [Alert Dialog](/components/alert-dialog)

지속적으로 표시되어야 하는 경고

[Page Banner](/components/page-banner), [Callout](/components/callout)

여러 단계 안내나 긴 텍스트

[Help Bubble](/components/help-bubble), [Callout](/components/callout)

### [Snackbar의 위치와 레이아웃](#snackbar의-위치와-레이아웃)Copy Anchor Link

![Snackbar 위치와 레이아웃 - Safe Area](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/dd17d085-b3c0-45e7-b7a8-7049d83cbfd6)

Snackbar는 기본적으로 화면 하단 중앙에 배치되며, 컴포넌트 자체에 여백을 포함합니다. 배치 시 OS의 세이프 에어리어를 고려해야 합니다.

![Snackbar 위치와 레이아웃 - Floating Action Button 위에 표시된 경우](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/668d5615-d1f4-4480-9290-08906a347539)

화면에 [Floating Action Button](/components/floating-action-button)이 있을 때 Snackbar가 나타나면, Snackbar는 항상 [Floating Action Button](/components/floating-action-button) 위에 표시됩니다.

텍스트가 길어 줄바꿈이 발생할 경우, 아이콘과 보조 버튼은 중앙 정렬됩니다.

![Snackbar 최대 너비 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/f7d2e69e-8669-47e6-9f6b-703d614ba51c)

Snackbar에는 최대 너비가 지정되어 있으며, 화면 너비가 이를 초과할 경우 화면 중앙에 배치됩니다.

### [내용 작성하기](#내용-작성하기)Copy Anchor Link

#### [간결하게 작성하기](#간결하게-작성하기)Copy Anchor Link

![Snackbar 내용으로 '게시글을 저장했어요'가 표시된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/abb2c9b2-5aaf-4d61-9ada-78d10da9da4b)

Do

결과를 짧고 분명하게 전달합니다.

![Snackbar 내용으로 '게시글 저장 처리가 완료되었습니다'가 표시된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/ed68a0ba-5734-4f1b-a96d-9219a305a5fc)

Don’t

길고 시스템 관점의 표현이라 한눈에 들어오지 않습니다.

메시지는 핵심만 짧게 작성합니다. 명사+동사 형식으로 사용자 액션의 결과를 먼저 보여주면 한눈에 이해할 수 있습니다.

#### [마침표는 문장 수에 따라](#마침표는-문장-수에-따라)Copy Anchor Link

![Snackbar 내용으로 '주문을 취소했어요. 환불은 3일 안에 처리돼요.'가 표시된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/f6a7a955-2105-4fea-b2e0-b743f060a4d8)

Do

두 문장 이상이면 모든 문장에 마침표를 붙입니다.

![Snackbar 내용으로 '주문을 취소했어요 환불은 3일 안에 처리돼요'가 표시된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/862f376c-33d8-41a3-82be-3f001415b955)

Don’t

문장이 둘인데 마침표가 없어 읽기 어렵습니다.

한 문장이면 마침표를 생략하고, 두 문장 이상이면 모든 문장 끝에 마침표를 붙입니다.

#### [긍정문으로 표현하기](#긍정문으로-표현하기)Copy Anchor Link

![Snackbar 내용으로 '업로드를 완료했어요'가 표시된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/c08d70fa-83cf-40d3-8131-ff5a99e40bfe)

Do

무엇이 됐는지 바로 알 수 있습니다.

![Snackbar 내용으로 '업로드에 실패하지 않았어요'가 표시된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/bf34d2d7-090e-4a9a-9c4f-a58fcbdf1636)

Don’t

이중 부정이라 결과를 한 번 더 해석해야 합니다.

명확하고 긍정적인 표현으로 혼란을 방지합니다. "실패하지 않았어요"와 같은 이중 부정보다 "업로드를 완료했어요"처럼 직접적으로 표현합니다.

### [Snackbar의 동작](#snackbar의-동작)Copy Anchor Link

![Snackbar 동작 - 4초 후 자동 닫힘, Snackbar 내용이 긴 경우 4초보다 길게 설정](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/1fd66163-a017-4741-859f-d97eb5e07bc1)

Snackbar는 기본적으로 4초 동안 표시됩니다. 메시지 내용이 길 경우, 사용자가 충분히 인지할 수 있도록 표시 시간을 적절히 조정해주세요.

![Snackbar 동작 - 사용자가 터치를 유지하는 경우 타이머 일시정지](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/739cb3fe-b8be-4b56-9f9a-53109e8148a2)

![한 화면에 3개의 Snackbar가 동시에 표시된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/dc0d6946-b1df-438c-8242-52a96c6da343)

Don’t

한 번에 여러 개의 Snackbar를 표시하지 않습니다.

사용자가 Snackbar에 터치를 유지하는 경우 타이머가 일시정지됩니다. 이를 통해 메시지를 더 오래 확인하고 싶을 때 Snackbar를 화면에 계속 표시할 수 있습니다.

화면에는 한 번에 1개의 Snackbar만 표시합니다. 새로운 Snackbar가 발생하면 자동으로 큐에 추가되어, 현재 표시 중인 항목이 사라진 후 순차적으로 표시됩니다.

### [액션 사용하기](#액션-사용하기)Copy Anchor Link

![Snackbar Action 레이블로 '되돌리기'가 표시된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/8ac4593d-fd43-4332-a8a2-8b8dc3f8fdc9)

![Snackbar Action 레이블로 '확인'이 표시된 예시](https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/9e48dfda-9cc1-41a2-827d-0a296af3af59)

Don’t

구체적인 액션을 명확하게 담은 단어를 사용해주세요.

최대 1개의 보조 액션 버튼을 Snackbar에 표시할 수 있습니다. 사용자가 빠르게 인지할 수 있도록 1-2단어로 간결하게 작성하는 것을 권장합니다.

액션 라벨에는 '취소', '확인' 등의 일반적이고 모호한 단어보다는 '되돌리기', '목록보기'와 같이 더 구체적인 액션을 명확하게 담은 단어를 사용해주세요.

내용의 추가 또는 삭제와 같은 중요한 변경 사항이 발생했을 때는 사용자가 쉽게 되돌릴 수 있도록 '되돌리기' 옵션을 함께 표시하는 것이 좋습니다.

## [Specification](#specification)Copy Anchor Link

### base

상태

슬롯

속성

값

enabled

region

region은 좌우와 하단 안전 영역 경계 안쪽에 배치되므로, paddingX와 하단 쪽 paddingY는 안전 영역 경계부터 잽니다.

paddingX

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

paddingY

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

offsetDuration

[$duration.d4](/foundations/design-token/reference/%24duration.d4)

200ms

offsetTimingFunction

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

root

color

[$color.bg.neutral-solid](/foundations/design-token/reference/%24color.bg.neutral-solid)

일반적인 콘텐츠에 사용되는 기본 색상입니다. (solid)

[$color.palette.gray-900](/foundations/design-token/reference/%24color.palette.gray-900)

#2a3038

cornerRadius

[$radius.r2](/foundations/design-token/reference/%24radius.r2)

8px

minHeight

44px

maxWidth

464px

paddingX

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

paddingY

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

enterOpacity

0

enterScale

0.8

enterDuration

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

enterTimingFunction

[$timing-function.enter](/foundations/design-token/reference/%24timing-function.enter)

cubic-bezier(0, 0, 0.15, 1)

exitOpacity

0

exitScale

0.8

exitDuration

[$duration.d2](/foundations/design-token/reference/%24duration.d2)

100ms

exitTimingFunction

[$timing-function.exit](/foundations/design-token/reference/%24timing-function.exit)

cubic-bezier(0.35, 0, 1, 1)

content

paddingX

[$dimension.x1\_5](/foundations/design-token/reference/%24dimension.x1_5)

6px

gap

[$dimension.x2\_5](/foundations/design-token/reference/%24dimension.x2_5)

10px

message

color

[$color.fg.on-neutral-solid](/foundations/design-token/reference/%24color.fg.on-neutral-solid)

Neutral Solid 배경 위의 전경 요소에 사용됩니다.

[$color.palette.gray-00](/foundations/design-token/reference/%24color.palette.gray-00)

#ffffff

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

fontWeight

[$font-weight.regular](/foundations/design-token/reference/%24font-weight.regular)

400

prefixIcon

size

24px

paddingRight

[$dimension.x0\_5](/foundations/design-token/reference/%24dimension.x0_5)

2px

actionButton

targetPaddingX

[$dimension.x2](/foundations/design-token/reference/%24dimension.x2)

8px

targetMinHeight

44px

color

[$color.fg.brand](/foundations/design-token/reference/%24color.fg.brand)

브랜드와 관련된 요소들이 즉각적으로 인식될 수 있도록 돕습니다.

[$color.palette.carrot-600](/foundations/design-token/reference/%24color.palette.carrot-600)

#ff6600

fontSize

[$font-size.t4](/foundations/design-token/reference/%24font-size.t4)

0.875rem (14px)

lineHeight

[$line-height.t4](/foundations/design-token/reference/%24line-height.t4)

1.1875rem (19px)

fontWeight

[$font-weight.bold](/foundations/design-token/reference/%24font-weight.bold)

700

pressed

actionButton

scaleScope

self

### variant=default

상태

슬롯

속성

값

### variant=positive

상태

슬롯

속성

값

enabled

prefixIcon

color

[$color.fg.positive](/foundations/design-token/reference/%24color.fg.positive)

성공적인 작업, 확인, 또는 긍정적인 상태를 나타내는 데 사용됩니다.

[$color.palette.green-700](/foundations/design-token/reference/%24color.palette.green-700)

#079171

### variant=critical

상태

슬롯

속성

값

enabled

prefixIcon

color

[$color.fg.critical](/foundations/design-token/reference/%24color.fg.critical)

오류, 경고 또는 중요한 문제를 나타내는 데 사용됩니다.

[$color.palette.red-700](/foundations/design-token/reference/%24color.palette.red-700)

#fa342c

Last updated on 2026. 8. 17.

[이전 문서Slider](/components/slider)[다음 문서Switch](/components/switch)
