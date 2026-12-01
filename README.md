# BBK Security Portfolio

배병권의 공개 보안 포트폴리오입니다. 육군에서 수행한 네트워크·정보체계 운영, 취약점 분석·관리, 보안관제 및 위협분석 경험과 관련 개인 프로젝트를 정리했습니다.

웹 페이지: https://bbk0416.github.io/bbk-security-portfolio/

## 실무 경험

- **취약점관리:** 2021~2024년 1,138건 식별, 1,054건 조치 완료 확인(92.6%). 점검계획 수립, 분기별 조치현황 확인, 약 1년 후 공식 이행점검
- **네트워크·서버:** L2/L3·VLAN·OSPF 장애 대응, Solaris·CentOS 및 JEUS 운영, Shell Script 기반 점검·모니터링과 백업 복원
- **보안관제·자동화:** Splunk SPL·Lookup·대시보드 구성. TMS 오탐성 이벤트는 SIEM 표시·조회 결과에서 필터링하고 NAC IP·MAC 이력 조회에 활용. 안랩 SOAR의 수동 상황등록·상태관리 기능은 초기 운영에 적용
- **보안기술 검증:** VMware vCenter·ESXi를 이용한 시험환경 구축·관리(상용 서비스 운영 아님)

## 취약점 신고·대외활동

- **KVE 식별번호 3건:** KVE-2022-0820 / KVE-2024-0341 / KVE-2025-0231
- **2026 CVD·VDP 시범사업:** 8개 서비스 점검, 7건 신고, 공식 유효 판정 5건(2건 무효)
- **국가정보원 초청:** 2026.12.04 예정 CVD·VDP 관련 초청행사 안내 수신 및 요청자료 회신. 2026.12.01 기준 참석 전
- **2023.10.12:** 대통령 주재 ‘청년 화이트해커와의 대화’ 참석
- **CCE 2023:** 공공부문 준우승(팀) / **CyberNet 2023:** 한국 우승팀 참가 / **Locked Shields 2023:** 대한민국 Blue Team 네트워크 분야 참가
- **2010:** 전국기능경기대회 컴퓨터정보통신 1위, Cisco Korea NetRiders 최우수상(팀)

## 연구·프로젝트

- **KillWeb** — *Computers & Security* 171 (2026), Article 105085 단독저자. [DOI](https://doi.org/10.1016/j.cose.2026.105085) · [재현 자료](https://osf.io/gzs7k/)
- **[VulnFlow](https://github.com/bbk0416/vulnflow)** — 취약점 조치·재검증 흐름을 구현한 공개 베타
- **[BreachScope](https://github.com/bbk0416/BreachScope)** — Windows Event Log 기반 DFIR 도구(합성·통제 데이터 검증)
- **VulnSignal** — KEV·EPSS·CPE 기반 취약점 인텔리전스 MVP
- **MCP-Guard / AuditSeal-CT / ORACLE-ZERO** — 관련 직무에 따라 소개하는 보조 프로젝트

## 공개 범위

군 내부자료, 개인정보, 취약점 신고 원문은 공개하지 않습니다. 개인 시험환경에서 확인한 내용과 실제 업무에 적용한 작업은 구분합니다.

## 로컬 확인

```bash
python -m http.server 8000
```

브라우저에서 `http://localhost:8000`을 열면 됩니다. GitHub Pages는 `main` 브랜치 루트에서 배포합니다.
