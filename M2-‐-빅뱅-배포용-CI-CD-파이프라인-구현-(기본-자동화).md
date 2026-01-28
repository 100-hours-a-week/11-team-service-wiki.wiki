본 문서는 CI와 CD 작업의 전체 흐름도, 프론트엔드, 백엔드, 인공지능 각 레포지토리의 파이프라인 다이어그램, 그리고 구현 코드로 구성됩니다. 


## 1. CI 파이프라인

사용하는 CI 도구는 Github Actions로, 깃헙 레포지토리에 PR이 생성되는 때를 트리거 시점으로 하여 CI가 구동됩니다. 빌드, 단위/통합 테스트, 정적 분석의 일련의 과정을 거친 후 빌드 산출물/코드 스냅샷이 S3에 저장, 아카이빙됩니다. 

### CI 전체 파이프라인 다이어그램 (구현 전)
<img width="700" alt="ci-cd drawio_1" src="https://github.com/user-attachments/assets/7f5c1d75-195f-4682-944c-0b4097417a8a" />

### CI 전체 파이프라인 다이어그램 (구현 후)
<img width="700" alt="ci-cd-ci drawio_1" src="https://github.com/user-attachments/assets/4c5419e5-d495-40f2-a254-6f53e88f9ac4" />
