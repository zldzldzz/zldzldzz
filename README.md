## 👋 About Me

**서비스가 사용자에게 닿는 길을 따라 네트워크까지 내려온, 신입 네트워크 엔지니어 지망생 이원진입니다.**

- 안양대학교 컴퓨터공학과 4학년 (2027.02 졸업 예정)
- 백엔드 개발로 시작해 실서비스를 운영하며, 장애의 원인이 코드가 아닌 **로드밸런서 상태 검사 설정**에 있던 경험을 계기로 네트워크로 방향을 정했습니다.
- 한국전파진흥협회(RAPA) 클라우드 아키텍처 전문가 양성 과정(1,000시간)에서 라우팅·스위칭, 데이터센터 패브릭, 가상화를 실습하고 있습니다.
- 일하는 원칙: **변경 전에는 되돌아갈 길을 먼저 만들고, 결과는 명령어 출력과 시험으로 확인하고, 과정은 기록으로 남깁니다.**

---

## 📜 Certifications

| 취득일 | 자격증 | 발행처 |
| --- | --- | --- |
| 2026.10 | **CCNA** (Cisco Certified Network Associate) | Cisco |
| 2026.11 | **VMware VCP-DCV** | Broadcom |
| 2026.06 | SQL 개발자 (SQLD) | 한국데이터산업진흥원 |

---

## 🌐 Network & Infra Stack

| 분야 | 다뤄 본 기술 |
| --- | --- |
| Switching | VLAN · VTP · STP · EtherChannel · HSRP / VRRP |
| Routing | Static · OSPF · BGP · VRF |
| Data Center | Spine-Leaf · VXLAN BGP EVPN (팀 프로젝트) · OOB 관리망 |
| Security | ACL · NAT · ASA Failover · GRE / IPsec VPN · TACACS+ (Cisco ISE) |
| Operations | Zabbix · SNMPv3 · Syslog · NTP · Wireshark |
| Vendor OS | Cisco IOS / NX-OS · Arista EOS |
| Virtualization | VMware vSphere (ESXi · vCenter) · PNETLab |
| Cloud | AWS (EC2 · RDS · S3 · ALB) · Docker |

<details>
<summary>Backend Stack</summary>

- Java · Spring Boot · Spring Security · JPA
- MySQL · Redis
- GitHub Actions · Swagger · Notion · Git / GitHub

</details>

---

## 🛠️ Featured Projects

### 🏢 NexSphere — 그룹 통합 데이터센터 패브릭 구축 `RAPA 최종 프로젝트` `2026.11 ~ 2026.12`
> 팀장(PM) · 관리망·감사 영역 PL · **개인 우수상**

- 5명이 Cisco Nexus 6대 · Arista 8대로 2개 Pod의 Spine-Leaf 패브릭(VXLAN BGP EVPN, 계열사별 VRF)을 구축하고, 고객 요구사항별로 구현·시험·완료 보고
- **관리망**: 전용 관리 포트를 OOB 관리망과 관리 VRF로 서비스망과 분리, 비상 계정 전용 In-band 예비 경로 구성
- **장애 감시**: Zabbix + SNMPv3(authPriv)로 장비 14대 수집, 알림이 오지 않던 원인(인증 방식 불일치, 알림 미활성화)을 찾아 수정 → 링크 단절 후 장애 메일까지 **약 41초 → 약 1.5초**
- **관리자 인증·감사**: Cisco ISE(TACACS+)로 역할별 명령 권한 적용, 장비가 잠기지 않도록 2단계로 적용하고 콘솔·비상 계정 경로 확보
- 시험으로 확인한 것과 남은 한계(관리 접근 ACL 미적용 등)를 구분해 보고

### 📦 [NexERP](https://github.com/TAVE-9RP) — 기업 재고·물류 통합 관리 서비스 `2025.11 ~ 2026.01`
> 백엔드 리드 · **TAVE 16기 후반기 프로젝트 최우수상**

- 삭제한 경로로 주기적으로 들어오던 500 에러를 **출발지(VPC 사설 대역)와 주기성**으로 추적해, 원인이 **ALB 상태 검사 경로 설정**임을 규명하고 해결안 전달
- 표준 로그 형식과 예외 정책을 팀 규약으로 적용, 운영 이슈를 가설·근거·조치·검증 형식으로 문서화
- tokenVersion 기반으로 별도 저장소 없이 즉시 무효화가 가능한 인증 체계로 재설계

### 🎉 [Passtival](https://github.com/Passtival) — 안양대학교 축제 올인원 서비스 `2025.08 ~ 2025.09`
> 백엔드 · 총학생회 협업

- 축제 3일간 **방문자 10,005명 · PV 102,226회 · 최대 동시 접속 106명 · 만족도 4.81/5** 실트래픽 운영
- 카카오 OAuth2 + JWT 인증, 1,070명이 참여한 소개팅 자동 매칭 구현
- 스캔봇 의심 트래픽을 서비스 로직 진입 전에 분리해 알림·로그 노이즈 감소

---

## 🏠 Affiliation

| 소속 | 기간 | 내용 |
| --- | --- | --- |
| 한국전파진흥협회 (RAPA) | 2026.07 ~ 2026.12 | 클라우드 아키텍처 전문가 양성 과정 (1,000시간) |
| 전국 대학생 IT 연합 동아리 UMC | 2026.03 ~ 2026.08 | 10기 안양대학교 운영진 · `SpringBoot 파트장` |
| TAVE Makers | 2026.03 ~ 2026.06 | 동아리 통합 관리 서비스 SURF 백엔드 |
| 대학생 IT 연합 동아리 <a href='https://www.tave-wave.com/activity'>TAVE</a> | 2025.09 ~ 2026.01 | 16기 BE YB |
| 안양대학교 관재과 | 2025.03 ~ 2026.03 | 행정 인턴 · 실습실 PC·소프트웨어 유지보수 |
| KaKao X Goorm <a href='https://9oormthon.university'>구름톤 유니브</a> | 2025.03 ~ 2025.09 | 4기 BE 교내 운영진 수료 |
| <a href='https://www.hultprize.org/'>Hult Prize</a> | 2024.09 ~ 2025.02 | Korea UN 후원 글로벌 사회혁신 창업 대회 `디렉터` |
| NETWORK LAB | 2024.11 ~ 2026.12 |  |
| 교내 IT 동아리 (구름) | 2024.03 ~ 2024.12 |  |
| 안양대학교 | 2021.03 ~ 2027.2 | 컴퓨터공학과 |

---

## 🏆 Awards

| 시기 | 내용 | 기관 |
| --- | --- | --- |
| 2026.12 | 클라우드 아키텍처 전문가 양성 과정 최종 프로젝트 **개인 우수상** | 한국전파진흥협회 |
| 2026.11 | Capstone Day **우수상** | 안양대학교 |
| 2026.06 | TAVE 16기 후반기 프로젝트(NexERP) **최우수상** | TAVE |
| 2025.11 | TAVE 16기 스터디 **대상** | TAVE |
| 2025.02 | Hult Prize On Campus **총장상** | 안양대학교 |
| 재학 중 | 성적 우수 장학금 3회 (수석 1, 차석 2) | 안양대학교 |

---

## 📚 Activity

- 국토 교통 데이터 활용 경진대회 <a href='https://github.com/Jeonse-ive'>Jeonse-ive</a> [2025.04 ~ 2025.06]
- KaKao X Goorm 구름톤 유니브 경인 X 경기북부 해커톤(9ITHON) <a href='https://github.com/9ITHON/1-TheSynthetics-EmoBin-BE'>EmoBin</a> [2025.06 ~ 2025.07]
- TAVE 스터디 (1위 수상) <a href='https://github.com/multithread-java-study'>JAVA를 잡아</a> [2025.09 ~ 2025.11]
  - 우리의 인연은 계속 된다! <a href='https://github.com/first-hired-first-out-algorithm-study'>알고리즘 스터디</a> [2026.01 ~ ING]

---

[![Solved.ac Profile](http://mazassumnida.wtf/api/generate_badge?boj=zldzldzz)](https://solved.ac/zldzldzz)

---

## 📬 Contact Me (But nicely)

- ✉️ Email: [wjl100735@gmail.com](mailto:wjl100735@gmail.com)
- 💼 Blog: [My Tistory Playground](https://blogger0456.tistory.com)
