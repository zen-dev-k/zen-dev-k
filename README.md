<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7AB8E8,50:90C8F4,100:B0D8FF&height=200&section=header&text=Zen&fontSize=60&fontColor=FFFFFF&fontAlignY=38&desc=Product%20Engineer%20%7C%20Solving%20real-world%20problems%20with%20code&descAlignY=58&descSize=15&descColor=E4F4FF" width="100%"/>

<br/>

<div align="center">

![whoami](https://img.shields.io/badge/whoami-product%20engineer-C8E4FF?style=for-the-badge&labelColor=5898C8)

![focus](https://img.shields.io/badge/focus-web%20%C2%B7%20desktop%20%C2%B7%20interactive%20UI-C8EEDD?style=for-the-badge&labelColor=5898C8)

![philosophy](https://img.shields.io/badge/philosophy-understand%20before%20you%20optimize-DDD0FF?style=for-the-badge&labelColor=5898C8)

</div>

<br/>

<div align="center">

![](https://img.shields.io/badge/web%20%26%20UI-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-DDD0FF?style=flat-square&labelColor=7AB8E8)
![](https://img.shields.io/badge/data%20%26%20infra-Supabase%20%C2%B7%20Vercel-C8E4FF?style=flat-square&labelColor=7AB8E8)
![](https://img.shields.io/badge/3D%20%26%20AI-Electron%20%C2%B7%20Three.js-C8EEDD?style=flat-square&labelColor=7AB8E8)

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Building&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

![](https://img.shields.io/badge/PROJECT__01-Web%20Booking%20%26%20Ops%20System-DDD0FF?style=for-the-badge&labelColor=7AB8E8)

![](https://img.shields.io/badge/Stack-HTML%20%C2%B7%20JS%20%C2%B7%20Supabase%20%C2%B7%20Vercel-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Goal-Auth%2C%20Payment%20%26%20Reservation-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Status-In%20progress-FFE0CC?style=flat&labelColor=D4906A)

- **로그인 응답 3.76s → 1.14s**: Vercel 서버 함수 리전 서울(icn1) 지정 · hydrate 중복 스키마 조회 11개 제거 · 조회 병렬화
- **결제 정합성**: 토스페이먼츠 승인 타임아웃 재시도와 `idempotency-key` · `lookup` 상태 재확인으로 이중 승인 차단, 카드 환불 후 기록 실패 시 3회 재시도와 예약 메모 마커로 유실 방어
- **DB 동시성 제어**: PostgreSQL `EXCLUDE USING gist` 제약으로 같은 객실 · 겹치는 날짜의 이중 예약 차단, `SECURITY DEFINER` RPC로 예약 생성 · 홀드 만료 처리

<br/>

![](https://img.shields.io/badge/PROJECT__02-J.A.R.V.I.S.%203D%20Workstation-DDD0FF?style=for-the-badge&labelColor=7AB8E8)

![](https://img.shields.io/badge/Stack-Electron%20%C2%B7%20Three.js%20%C2%B7%20Ollama%20%C2%B7%20sherpa--onnx-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Goal-3D%20Hologram%20AI%20Desktop%20App-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Status-In%20progress-FFE0CC?style=flat&labelColor=D4906A)

- **시작 응답 약 3초 단축**: 음성 모델 선적재(warm) · 인사 문장 합성 선주문(prepare) · 3D 모델은 staged와 `requestIdleCallback`으로 유휴 시간 분산 로드
- **3D 렌더링 파이프라인**: float32 `core.bin` 전환과 핵 · spokes · beams · 중간층 · ring.0~5 · halo 다층 구조 (Blender 선분 20,108개 · 한 프레임 24,552개)
- **검증**: 단위 테스트 36개 · Electron e2e · 오프라인 HTML 테스트 통과, 로컬 음성(sherpa-onnx)과 Ollama 라우팅, 위험 도구는 사용자 승인 후 실행

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Stack&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

**Languages & 3D**

![HTML5](https://img.shields.io/badge/HTML5-FFE0CC?style=flat&logo=html5&logoColor=A06030)
![CSS3](https://img.shields.io/badge/CSS3-C8E4FF?style=flat&logo=css3&logoColor=305090)
![JavaScript](https://img.shields.io/badge/JavaScript-FFF8CC?style=flat&logo=javascript&logoColor=907820)
![Three.js](https://img.shields.io/badge/Three.js-DDD0FF?style=flat&logo=threedotjs&logoColor=7060A8)

**Runtime, Desktop & Infra**

![Node.js](https://img.shields.io/badge/Node.js-C8EEDD?style=flat&logo=nodedotjs&logoColor=2D7050)
![Electron](https://img.shields.io/badge/Electron-C8E4FF?style=flat&logo=electron&logoColor=305090)
![Supabase](https://img.shields.io/badge/Supabase-C8EEDD?style=flat&logo=supabase&logoColor=2D7050)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-C8E4FF?style=flat&logo=postgresql&logoColor=305090)
![Vercel](https://img.shields.io/badge/Vercel-D8ECFF?style=flat&logo=vercel&logoColor=4A7FA8)

**Tools**

![Git](https://img.shields.io/badge/Git-FFE0CC?style=flat&logo=git&logoColor=A06030)
![GitHub](https://img.shields.io/badge/GitHub-D8ECFF?style=flat&logo=github&logoColor=4A7FA8)
![VS Code](https://img.shields.io/badge/VS%20Code-C8E4FF?style=flat&logo=visualstudiocode&logoColor=305090)

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Stats&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

<div align="center">

<img src="https://streak-stats.demolab.com/?user=zen-dev-k&background=F4F9FF&border=B8D8F0&ring=7AB8E8&fire=FFD4B8&currStreakLabel=4A7FA8&sideLabels=6A90A8&dates=8AAAC4&currStreakNum=4A7FA8&sideNums=4A7FA8&stroke=B8D8F0" height="165"/>

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Contact&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

<div align="center">

[![Gmail](https://img.shields.io/badge/zen.dev.k%40gmail.com-FFE0CC?style=flat&logo=gmail&logoColor=A06030)](mailto:zen.dev.k@gmail.com)
&nbsp;
[![GitHub](https://img.shields.io/badge/@zen--dev--k-C8E4FF?style=flat&logo=github&logoColor=4A7FA8)](https://github.com/zen-dev-k)

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5898C8,50:7AB8E8,100:90C8F4&height=100&section=footer" width="100%"/>
