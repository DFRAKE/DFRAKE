# 안녕하세요, 백엔드 개발자를 준비하는 김승진입니다

Spring Boot 기반 MSA와 클라우드 인프라를 공부하고, 매일 배운 것을 기록합니다. LLM의 허위 전제 환각을 실험한 연구로 KICSP 2026에 참여했습니다.

- 순천향대학교 정보통신공학과 4학년
- LG CNS AM Inspire Camp 6기 · 최종 프로젝트 「요리조리」 클라우드·인프라 담당
- 2027년 상반기 백엔드 인턴십 지원 중
- 관심 분야: 백엔드 · AI · 보안

## Tech Stack

**Backend**<br>
![Java](https://img.shields.io/badge/Java-007396?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4B8B2B?style=flat-square)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-4B8B2B?style=flat-square)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square)
![Spring AI](https://img.shields.io/badge/Spring%20AI-4B8B2B?style=flat-square)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square)

**Cloud & DevOps**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-1D78C1?style=flat-square)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square)
![Argo CD](https://img.shields.io/badge/Argo%20CD-C2562B?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1F6FD0?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-6B3FA8?style=flat-square)

**Etc**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square)
![Swift](https://img.shields.io/badge/Swift-C5432B?style=flat-square)

## Projects

| 프로젝트 | 설명 | 기술 | 내 역할 |
|---|---|---|---|
| [**요리조리**](https://github.com/LGCNS-AM06-Final-TEAM4/backend) | LG CNS 캠프 최종 프로젝트, 리테일 도메인 MSA | Spring Boot · Eureka · Gateway · Valkey · AWS ECS · Terraform | 클라우드·인프라, Gateway·Eureka·Config Server |
| [**LLM Hallucination (KICSP 2026)**](https://github.com/DFRAKE/llm-hallucination-KICSP2026) | GPT-4o에 허위 전제 질문 100케이스 × 2언어 × 3턴을 던져 환각을 측정하고 GPT-4o·Claude로 교차검증 | Python · OpenAI API · pandas | 실험 설계 · 라벨링 · 교차검증 |
| [**Local Culture Tour Guide**](https://github.com/jnnxeo/MINI_PROJECT_1_Local_Culture_Tour_Guide) | 서울 문화행사에 맞춰 하루 일정을 추천하는 웹 (캠프 미니 프로젝트 1) | Java · Spring Boot · MyBatis · React | JWT 로그인, 음식점 데이터 수집·전처리 |
| [**AI Travel Planner**](https://github.com/jinyoung0412/AI-Travel-Planner) | 졸업과제, AI 여행경로 추천 시스템 (5인 팀) | Python · Node.js · Flutter | 크롤링 · 전처리 |

## Blog

- [아이폰 알람 버그](https://velog.io/@dfrake/%EC%95%84%EC%9D%B4%ED%8F%B0-%EC%95%8C%EB%9E%8C-%EB%B2%84%EA%B7%B8)
- [개발자 포트폴리오를 만들어보자: 포트폴리오 제작기 3](https://velog.io/@dfrake/%EA%B0%9C%EB%B0%9C%EC%9E%90-%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4%EB%A5%BC-%EB%A7%8C%EB%93%A4%EC%96%B4%EB%B3%B4%EC%9E%90-%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4-%EC%A0%9C%EC%9E%91%EA%B8%B0-3)
- [LG CNS AM 6기 해커톤 후기: CARDOC](https://velog.io/@dfrake/LG-CNS-AM-6%EA%B8%B0-%ED%95%B4%EC%BB%A4%ED%86%A4-%ED%9B%84%EA%B8%B0-CARDOC)

<!-- BLOG-POST-LIST:START -->
- [[LG CNS 6기] 최종 프로젝트 31일차 TIL / [클라우드] - 보안 서비스 켜기와 테스트 전략](https://velog.io/@dfrake/LG-CNS-6%EA%B8%B0-%EC%B5%9C%EC%A2%85-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-31%EC%9D%BC%EC%B0%A8-TIL-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EB%B3%B4%EC%95%88-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%BC%9C%EA%B8%B0%EC%99%80-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A0%84%EB%9E%B5)
- [[LG CNS 6기] 최종 프로젝트 30일차 TIL / [클라우드] - AWS 첫 배포와 공격 시나리오 정리](https://velog.io/@dfrake/LG-CNS-6%EA%B8%B0-%EC%B5%9C%EC%A2%85-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-30%EC%9D%BC%EC%B0%A8-TIL-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-AWS-%EC%B2%AB-%EB%B0%B0%ED%8F%AC%EC%99%80-%EA%B3%B5%EA%B2%A9-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EC%A0%95%EB%A6%AC)
- [[LG CNS 6기] 최종 프로젝트 29일차 TIL / [클라우드] - AWS 보안 서비스와 배포 전 점검](https://velog.io/@dfrake/LG-CNS-6%EA%B8%B0-%EC%B5%9C%EC%A2%85-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-29%EC%9D%BC%EC%B0%A8-TIL-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-AWS-%EB%B3%B4%EC%95%88-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%99%80-%EB%B0%B0%ED%8F%AC-%EC%A0%84-%EC%A0%90%EA%B2%80)
- [[LG CNS 6기] 최종 프로젝트 28일차 TIL / [클라우드] - 첫 이미지 배포와 AWS 실행 환경 준비](https://velog.io/@dfrake/LG-CNS-6%EA%B8%B0-%EC%B5%9C%EC%A2%85-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-28%EC%9D%BC%EC%B0%A8-TIL-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EC%B2%AB-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B0%B0%ED%8F%AC%EC%99%80-AWS-%EC%8B%A4%ED%96%89-%ED%99%98%EA%B2%BD-%EC%A4%80%EB%B9%84)
- [[LG CNS 6기] 최종 프로젝트 27일차 TIL / [클라우드] - 기초 인프라와 Gateway 인증](https://velog.io/@dfrake/LG-CNS-6%EA%B8%B0-%EC%B5%9C%EC%A2%85-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-27%EC%9D%BC%EC%B0%A8-TIL-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EA%B8%B0%EC%B4%88-%EC%9D%B8%ED%94%84%EB%9D%BC%EC%99%80-Gateway-%EC%9D%B8%EC%A6%9D)
<!-- BLOG-POST-LIST:END -->

시리즈: [LG CNS AM 6기 TIL](https://velog.io/@dfrake/series/LG-CNS-AM-6%EA%B8%B0-TIL)

## Contact

[![Velog](https://img.shields.io/badge/Velog-178F6B?style=flat-square)](https://velog.io/@dfrake)
[![Tistory](https://img.shields.io/badge/Tistory-000000?style=flat-square)](https://dfrake.tistory.com)
[![Email](https://img.shields.io/badge/Email-C5372C?style=flat-square)](mailto:ydonghaa2963@gmail.com)
