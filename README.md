# OpenWrt Init.d Service Installation Skill

OpenWrt 서버에 백그라운드 서비스를 init.d 스크립트로 등록하는 방법을 문서화한 skill입니다.

## 주요 기능

- UCI (Unified Configuration Interface) 설정 분리
- Procd 기반 init.d 스크립트 생성
- 부팅 시 자동 시작
- 프로세스 크래시 시 자동 재시작 (respawn)
- 표준 로그 관리 (`/var/log/`)

## 사용 사례

- 모니터링 에이전트 (beszel-agent, telegraf 등)
- 커스텀 데몬
- 네트워크 서비스
- 데이터 수집기

## 설치 방법

```bash
# skill 복사
mkdir -p ~/.claude/skills/openwrt-initd-service
cp SKILL.md ~/.claude/skills/openwrt-initd-service/

# Claude Code 세션 재시작 후 자동 로드
```

## 실전 예제

### Beszel Agent on OpenWrt

- **서버**: arv.bun-bull.ts.net (OpenWrt 21.02+)
- **바이너리**: `/usr/bin/beszel-agent`
- **설정**: `/etc/config/beszel`
- **서비스**: `/etc/init.d/beszel-agent`
- **로그**: `/var/log/beszel-agent.log`

## 레퍼런스

- [OpenWrt procd documentation](https://openwrt.org/docs/guide-developer/procd)
- [Beszel Agent Installation](https://beszel.dev/guide/hub-installation)
