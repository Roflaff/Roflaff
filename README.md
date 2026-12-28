<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="김선표 (Kim Seonpyo). LLM 에이전트와 RAG를 만들고, 숫자로 검증합니다.">
</picture>
</p>

<p align="center">
<a href="mailto:kimsp0317@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email"></a>
<a href="https://doi.org/10.3390/app15158646"><img src="https://img.shields.io/badge/Paper-Applied%20Sciences%202025-1D4B8F?style=for-the-badge&amp;logo=doi&amp;logoColor=white" alt="Paper"></a>
</p>

## 소개

METABUILD에서 LLM 에이전트와 RAG 시스템을 만듭니다.

답이 틀렸을 때 검색이 문제인지 생성이 문제인지부터 가르고, 고친 것이 정말 나아졌는지 숫자로 확인하는 일을 좋아합니다. 학부에서는 텍스트-음악 생성 모델을 LoRA로 가볍게 파인튜닝하는 연구를 했습니다.

## 하는 일

| 분야 | 내용 |
|:--|:--|
| **LLM 에이전트와 RAG** | LangGraph 기반 에이전트, MCP 도구 호출, 하이브리드 검색(dense + BM25)과 리랭킹 |
| **평가** | LLM 채점 파이프라인, 검색 평가셋 구축, 검색 오류와 생성 오류 가르기 |
| **LLM 관측** | vLLM 서빙 지표를 Prometheus와 Grafana로 수집, Langfuse 트레이스 분석 |
| **생성 오디오** | AudioLDM LoRA 파인튜닝 ([논문](#논문)) |

<details>
<summary><b>English</b></summary>
<br>

I build LLM agents and RAG systems at METABUILD.

When an answer is wrong, I start by working out whether retrieval or generation failed, and I check with numbers whether a fix really helped. As an undergraduate I worked on lightweight LoRA fine-tuning of a text-to-music diffusion model.

| Area | What I do |
|:--|:--|
| **LLM agents and RAG** | LangGraph agents, tool calling over MCP, hybrid search (dense + BM25) with reranking |
| **Evaluation** | LLM-judge pipelines, retrieval gold sets, telling retrieval errors apart from generation errors |
| **LLM observability** | Prometheus and Grafana for vLLM serving, Langfuse trace analysis |
| **Generative audio** | LoRA fine-tuning of AudioLDM ([paper](#논문)) |

**Current project.** The welfare-administration track of Korea's Public AX Project (run by the Ministry of Science and ICT and NIPA): *AI-based public welfare guidance solution*, carried out by METABUILD with the Ministry of Health and Welfare and the Korea Social Security Information Service. I work on the RAG agent that answers welfare questions from guidelines and statutes with sources, and on its evaluation.

</details>

## 프로젝트

> **AI 기반 대국민 복지안내 솔루션 개발 및 실증** (2025~2026)<br>
> 과학기술정보통신부와 정보통신산업진흥원(NIPA)의 공공 AX 프로젝트 가운데 복지행정 과제입니다. 보건복지부, 한국사회보장정보원과 협업하고 메타빌드가 수행기관입니다.
>
> 복지급여 신청부터 사후관리까지 복지행정 업무를 돕는 AI 서비스를 만들어 시범 지자체에서 실증합니다. 저는 복지 제도 질문에 지침과 법령 문서를 검색해 출처와 함께 답하는 RAG 에이전트와 그 평가를 맡고 있습니다.
>
> 관련 기사: [수행기관 선정 (바이라인네트워크, 2025.10)](https://byline.network/2025/10/20-491/), [복지행정 AI 에이전트 개발 현황 (전자신문, 2026.04)](https://www.etnews.com/20260429000238)

## 논문

> **Enhancing Diffusion-Based Music Generation Performance with LoRA**<br>
> **Seonpyo Kim**, Geonhui Kim, Shoki Yagishita, Daewoon Han, Jeonghyeon Im, Yunsick Sung<br>
> *Applied Sciences* 15(15), 8646 (2025)
>
> 텍스트-음악 생성 모델 AudioLDM을 LoRA로 파인튜닝해 힙합 장르의 생성 품질을 높이고, CLAP, KAD, 청취 평가(MOS)로 검증했습니다.
>
> <a href="https://www.mdpi.com/2076-3417/15/15/8646"><img src="https://img.shields.io/badge/%EB%85%BC%EB%AC%B8-MDPI-1D4B8F?style=flat-square&amp;logo=doi&amp;logoColor=white" alt="논문"></a> <a href="https://github.com/2025-comprehensive-design/AudioLDM-with-LoRA"><img src="https://img.shields.io/badge/%EC%BD%94%EB%93%9C-AudioLDM--with--LoRA-4F5BD5?style=flat-square&amp;logo=github&amp;logoColor=white" alt="코드"></a>

## 기술 스택

| 분야 | 기술 |
|:--|:--|
| **언어** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) |
| **LLM과 에이전트** | ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-57606A?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square) ![Langfuse](https://img.shields.io/badge/Langfuse-0A60B5?style=flat-square) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) |
| **검색** | ![Milvus](https://img.shields.io/badge/Milvus-00A1EA?style=flat-square&logo=milvus&logoColor=white) ![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white) |
| **모델 학습** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Diffusers](https://img.shields.io/badge/Diffusers-9059FF?style=flat-square&logo=huggingface&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-4D77CF?style=flat-square&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) |
| **백엔드** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| **데이터** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black) ![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white) |
| **관측** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| **인프라** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square) ![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) |

## 활동

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Roflaff&amp;hide_border=true&amp;theme=dark&amp;background=0D1117&amp;ring=8C9BFF&amp;fire=F59E0B&amp;currStreakLabel=8C9BFF">
  <img src="https://streak-stats.demolab.com/?user=Roflaff&amp;hide_border=true&amp;ring=4F5BD5&amp;fire=F59E0B&amp;currStreakLabel=4F5BD5" alt="GitHub 연속 기여 기록">
</picture>
</p>

<p align="center">
<img src="https://img.shields.io/github/followers/Roflaff?style=flat-square" alt="GitHub followers">
<img src="https://img.shields.io/github/stars/Roflaff?style=flat-square" alt="GitHub stars">
<a href="https://myhits.vercel.app"><img src="https://myhits.vercel.app/api/hit/https%3A%2F%2Fgithub.com%2FRoflaff?color=blue&amp;label=hits&amp;size=small" alt="hits"></a>
</p>

<p align="center">
<a href="mailto:ksp317@naver.com"><img src="https://img.shields.io/badge/Naver%20Mail-03C75A?style=flat-square&amp;logo=naver&amp;logoColor=white" alt="Naver Mail"></a>
<a href="https://www.instagram.com/rofla_ff/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=flat-square&amp;logo=instagram&amp;logoColor=white" alt="Instagram"></a>
<a href="https://www.discord.com/users/512831343332294659"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&amp;logo=discord&amp;logoColor=white" alt="Discord"></a>
<a href="https://www.facebook.com/sunpyu.kim/"><img src="https://img.shields.io/badge/Facebook-1877F2?style=flat-square&amp;logo=facebook&amp;logoColor=white" alt="Facebook"></a>
<a href="https://open.kakao.com/o/s90NrKAh"><img src="https://img.shields.io/badge/KakaoTalk-FFCD00?style=flat-square&amp;logo=kakaotalk&amp;logoColor=black" alt="KakaoTalk"></a>
<a href="https://soundcloud.com/d8fugmhwidri"><img src="https://img.shields.io/badge/SoundCloud-FF5500?style=flat-square&amp;logo=soundcloud&amp;logoColor=white" alt="SoundCloud"></a>
</p>
