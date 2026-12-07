<!--
자동 생성됨. 직접 편집하지 마세요.
source: https://seed-design.io/docs/foundation/motion
fetched: 2026-12-07T07:29:37.812Z
-->

Foundations(function(){let e=(e,t)=>{let n=async()=>{await(await e())()},r=typeof t.value==\`object\`?t.value:void 0,i={timeout:r==null?void 0:r.timeout};\`requestIdleCallback\`in window?window.requestIdleCallback(n,i):setTimeout(n,i.timeout||200)};(self.Astro||(self.Astro={})).idle=e,window.dispatchEvent(new Event(\`astro:idle\`))})();LLMS.txt

# Motion

모션은 유저 인터페이스의 표현력을 높이고 쉽게 사용할 수 있도록 도와줍니다.

![Motion cover image](/og/foundations/motion.webp)

## [매크로 / 마이크로 모션](#매크로--마이크로-모션)Copy Anchor Link

매크로 모션은 전체적인 레이아웃이나 페이지 전환과 같은 큰 규모의 모션을 의미합니다. 예를 들어 페이지 전환, 모달 팝업, 슬라이드 메뉴 등이 있습니다.

마이크로 모션은 작은 규모의 모션을 의미합니다. 예를 들어 버튼 클릭, 입력창 포커스, 스크롤 등이 있습니다.

마이크로 모션은 0.2초 이하의 시간을 가지며, 매크로 모션은 0.2초를 초과합니다.

사용자의 입력에 반응하는 마이크로 모션 중, 누름에 대한 반응은 [Feedback](/foundations/feedback)에서 별도로 정의합니다.

## [Timing function](#timing-function)Copy Anchor Link

### [easing](#easing)Copy Anchor Link

버튼 클릭, 입력창 포커스, 등의 기능적인 마이크로 모션에 사용합니다.

### [enter](#enter)Copy Anchor Link

다이얼로그, 시트 등이 나타나는 매크로 모션에 사용합니다.

### [exit](#exit)Copy Anchor Link

다이얼로그, 시트 등이 사라지는 매크로 모션에 사용합니다.

### [expressive](#expressive)Copy Anchor Link

enter, exit 모션에서 특히 강조되어야 하는 움직임에 사용합니다.

### [Timing Function Tokens](#timing-function-tokens)Copy Anchor Link

이름

값

[$timing-function.linear](/foundations/design-token/reference/%24timing-function.linear)

cubic-bezier(0, 0, 1, 1)

[$timing-function.easing](/foundations/design-token/reference/%24timing-function.easing)

cubic-bezier(0.35, 0, 0.35, 1)

[$timing-function.enter](/foundations/design-token/reference/%24timing-function.enter)

cubic-bezier(0, 0, 0.15, 1)

[$timing-function.exit](/foundations/design-token/reference/%24timing-function.exit)

cubic-bezier(0.35, 0, 1, 1)

[$timing-function.enter-expressive](/foundations/design-token/reference/%24timing-function.enter-expressive)

cubic-bezier(0.03, 0.4, 0.1, 1)

[$timing-function.exit-expressive](/foundations/design-token/reference/%24timing-function.exit-expressive)

cubic-bezier(0.35, 0, 0.95, 0.55)

[$timing-function.pressed-scale](/foundations/design-token/reference/%24timing-function.pressed-scale)

cubic-bezier(0, 0, 0.15, 1)

## [Duration](#duration)Copy Anchor Link

### [Duration Tokens](#duration-tokens)Copy Anchor Link

이름

값

[$duration.d1](/foundations/design-token/reference/%24duration.d1)

50ms

[$duration.d2](/foundations/design-token/reference/%24duration.d2)

100ms

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

[$duration.d4](/foundations/design-token/reference/%24duration.d4)

200ms

[$duration.d5](/foundations/design-token/reference/%24duration.d5)

250ms

[$duration.d6](/foundations/design-token/reference/%24duration.d6)

300ms

[$duration.color-transition](/foundations/design-token/reference/%24duration.color-transition)

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

[$duration.pressed-scale](/foundations/design-token/reference/%24duration.pressed-scale)

[$duration.d3](/foundations/design-token/reference/%24duration.d3)

150ms

Last updated on 2026. 8. 31.

[이전 문서Layout](/foundations/layout)[다음 문서Radius](/foundations/radius)
