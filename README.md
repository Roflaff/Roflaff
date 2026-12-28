<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="김선표 (Kim Seonpyo). LLM 에이전트와 RAG를 만들고, 숫자로 검증합니다.">
</picture>
</p>

<p align="center">
<a href="mailto:kimsp0317@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&amp;logo=gmail&amp;logoColor=white" height="26" alt="Email"></a>
<a href="https://roflaisathome.tistory.com/"><img src="https://img.shields.io/badge/Tistory-EB531F?style=flat-square&amp;logo=tistory&amp;logoColor=white" height="26" alt="Tistory"></a>
<a href="https://velog.io/@rofla/posts"><img src="https://img.shields.io/badge/Velog-20C997?style=flat-square&amp;logo=velog&amp;logoColor=white" height="26" alt="Velog"></a>
<a href="https://doi.org/10.3390/app15158646"><img src="https://img.shields.io/badge/Paper-Applied%20Sciences%202025-1D4B8F?style=flat-square&amp;logo=doi&amp;logoColor=white" height="26" alt="Paper"></a>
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

</details>

## 논문

> **Enhancing Diffusion-Based Music Generation Performance with LoRA**<br>
> **Seonpyo Kim**, Geonhui Kim, Shoki Yagishita, Daewoon Han, Jeonghyeon Im, Yunsick Sung<br>
> *Applied Sciences* 15(15), 8646 (2025)
>
> 텍스트-음악 생성 모델 AudioLDM을 LoRA로 파인튜닝해 힙합 장르의 생성 품질을 높이고, CLAP, KAD, 청취 평가(MOS)로 검증했습니다.
>
> <a href="https://www.mdpi.com/2076-3417/15/15/8646"><img src="https://img.shields.io/badge/%EB%85%BC%EB%AC%B8-MDPI-1D4B8F?style=flat-square&amp;logo=doi&amp;logoColor=white" height="22" alt="논문"></a> <a href="https://github.com/2025-comprehensive-design/AudioLDM-with-LoRA"><img src="https://img.shields.io/badge/%EC%BD%94%EB%93%9C-AudioLDM--with--LoRA-4F5BD5?style=flat-square&amp;logo=github&amp;logoColor=white" height="22" alt="코드"></a>

## 공개 저장소

| 저장소 | 설명 |
|:--|:--|
| [**AudioLDM-with-LoRA**](https://github.com/2025-comprehensive-design/AudioLDM-with-LoRA) | 위 논문의 LoRA 파인튜닝 코드 |
| [**Sentinel**](https://github.com/Roflaff/Sentinel) | Prometheus와 Grafana로 시스템 지표(CPU, GPU, 디스크)를 모으고 보여 주는 모니터링 구성 |
| [**FastAPI-BE-template**](https://github.com/Roflaff/FastAPI-BE-template) | Poetry와 Docker 구성을 갖춘 FastAPI 백엔드 템플릿 |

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
<a href="mailto:ksp317@naver.com"><img src="https://img.shields.io/badge/Naver%20Mail-03C75A?style=flat-square&amp;logo=naver&amp;logoColor=white" height="22" alt="Naver Mail"></a>
<a href="https://www.instagram.com/rofla_ff/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=flat-square&amp;logo=instagram&amp;logoColor=white" height="22" alt="Instagram"></a>
<a href="https://www.discord.com/users/512831343332294659"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&amp;logo=discord&amp;logoColor=white" height="22" alt="Discord"></a>
<a href="https://www.facebook.com/sunpyu.kim/"><img src="https://img.shields.io/badge/Facebook-1877F2?style=flat-square&amp;logo=facebook&amp;logoColor=white" height="22" alt="Facebook"></a>
<a href="https://open.kakao.com/o/s90NrKAh"><img src="https://img.shields.io/badge/KakaoTalk-FFCD00?style=flat-square&amp;logo=kakaotalk&amp;logoColor=black" height="22" alt="KakaoTalk"></a>
<a href="https://soundcloud.com/d8fugmhwidri"><img src="https://img.shields.io/badge/SoundCloud-FF5500?style=flat-square&amp;logo=soundcloud&amp;logoColor=white" height="22" alt="SoundCloud"></a>
</p>
