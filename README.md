# 수리논술 도우미

기출문항을 고르고 손글씨 답안을 올리면, 인식된 수식을 직접 확인한 뒤 단계별 연습 점수와 감점 근거를 확인할 수 있습니다. 감점된 개념과 관련 있는 다른 기출도 이어서 풀 수 있습니다. 2026년 SW·AI비즈니스응용설계 기말 제출본입니다.

[운영 서비스](https://surinonsul-study.netlify.app/) · [기말 실험 공개 집계](https://docs.google.com/spreadsheets/d/1bu6dSi5DGgVWhYKMMDcfvwi46PgOVnmjFM3r6Dy1cVk/edit#gid=82412041)

## 교수자 로컬 실행

Python 3.12와 Git이 필요합니다. macOS 또는 Linux 터미널에서 실행합니다. GitHub의 **Code → Download ZIP**으로 받았다면 바깥 ZIP을 풀고 그 폴더로 이동한 후 세 번째 명령부터 실행합니다.

```sh
git clone https://github.com/surinonsul/surinonsul-final.git
cd surinonsul-final
python3.12 -m zipfile -e surinonsul-source.zip project
cd project
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn server.app:app --host 127.0.0.1 --port 7860
```

Windows PowerShell에서는 `python3.12` 대신 `py -3.12`, 가상환경 활성화에는 `.\.venv\Scripts\Activate.ps1`을 사용합니다. 서버를 종료할 때는 `Ctrl+C`를 누릅니다.

1. 브라우저에서 `http://127.0.0.1:7860/`을 엽니다. `http://127.0.0.1:7860/api/health`는 `{"ok":true}`를 반환합니다.
2. 홈에서 학년도와 아주대 또는 인하대, 회차, 소문항을 고릅니다. 문제를 열고 ‘풀이 쓰기’에서 답안을 입력합니다. 기출 탐색, 답안 입력, 아래의 모의 응답 테스트와 가설 검정은 키 없이 실행할 수 있습니다.
3. 실제 AI를 평가할 때는 서버 프로세스의 `OPENAI_API_KEY`에 사용할 수 있는 OpenAI 프로젝트 키를 설정한 뒤 서버를 다시 시작합니다. macOS·Linux에서는 아래 명령을 가상환경이 활성화된 터미널에서 실행합니다. 첫 줄 실행 후 키를 입력하고 Enter를 누릅니다. 글자가 화면에 보이지 않는 것이 정상입니다. 기본 모델에 대한 API 접근 권한이 필요합니다. 모델 설정은 `project/README.md`에 있습니다.

```sh
read -rs OPENAI_API_KEY
export OPENAI_API_KEY
python -m uvicorn server.app:app --host 127.0.0.1 --port 7860
```

4. 답안 사진을 골라 판독한 다음 원본과 비교해 지수와 부호를 수정합니다. ‘AI로 첨삭받기’를 눌러 부분점수, 점수를 받은 풀이 단계, 감점 근거를 확인합니다. 사진 없이 풀이를 직접 입력해도 채점을 실행할 수 있습니다.

## 소스 구성과 배포 환경

`surinonsul-source.zip`에는 읽을 수 있는 전체 애플리케이션 소스, 학년도별 문항 메타데이터, 테스트와 상세 문서가 들어 있습니다. 압축을 푼 `project/`에서 다음 경로를 확인할 수 있습니다.

| 경로 | 역할 |
| --- | --- |
| `web/` | 기출 탐색, 답안 사진 판독문 수정, 점수 표시, 후속 문항 추천 |
| `server/` | 로컬 FastAPI 서버, 문항별 자료 조회, OpenAI 판독·부분점수 처리 |
| `netlify/` | 운영 서버 함수, Google 로그인 기반 사용량 제한, 기말 방문·첨삭 집계 |
| `tools/`, `tests/` | 배포 빌드, 기말 검정 재현, 모의 응답 기반 자동 테스트 |
| `examples/final-metrics-2026-12-04.csv` | 마감 시점에 운영 서버가 공개한 채널별 집계 4행 |

운영 서비스는 Netlify Functions, Netlify Identity의 Google 로그인, Netlify Blobs를 사용합니다. 배포 환경의 AI 키 이름은 `SURI_OPENAI_API_KEY`입니다. 로컬 FastAPI의 키 이름은 `OPENAI_API_KEY`입니다. 원래 5시간 체험의 방문·사용량 통계는 운영 서버에서 집계했습니다. 로컬 실행은 그 통계에 포함되지 않습니다.

공개 제출본은 4,456개 문항의 목록과 채점 자료를 포함합니다. 문제·해설 지면 이미지는 처음 열 때 운영 사이트에서 가져와 원본과 SHA-256이 일치하는지 확인한 뒤 캐시에 저장합니다. 처음 보는 지면을 내려받을 때는 인터넷 연결이 필요합니다.

## 마감 집계와 검정 재현

`project/`에서 다음 명령을 실행합니다. `python tools/final_demand_test.py`처럼 인자를 생략하면 같은 검정을 운영 서버의 공개 CSV로 실행합니다.

```sh
python -m pip install scipy
python tools/final_demand_test.py examples/final-metrics-2026-12-04.csv
```

2026년 12월 4일 14시 이상 19시 미만에 고유 브라우저 41개가 지정 링크로 유입됐고, 2개에서 첨삭 점수를 받았습니다. 관측 전환율은 4.88%입니다. 사전에 정한 우측 정확 이항검정에서 p값은 0.9261로, 유의수준 5%에서 10% 초과를 뒷받침할 근거가 부족했습니다.

## 키 없이 기능 점검하기

가상환경을 활성화하고 `project/`에서 실행합니다. 실제 AI 응답은 별도로 평가할 수 있고, 이 테스트에서는 준비한 응답으로 판독·채점 흐름을 점검합니다.

```sh
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -p 'test_vision_transcription.py'
```

Node.js 22.12 이상에서 Netlify 서버 함수까지 확인하려면 같은 디렉터리에서 실행합니다.

```sh
npm ci
node --test tests/test_grade_endpoint.mjs tests/test_hosted_transcription.mjs
```

기본 연습장 실행은 첫 번째 ZIP만 사용합니다. 정적 배포 빌드에 필요한 OCR 런타임까지 복원하려면 **저장소 루트**에서 아래 두 ZIP을 같은 `project/`에 풉니다. 각 런타임 묶음에는 원래의 라이선스 고지가 포함돼 있습니다. 전체 회귀 테스트에는 두 런타임도 풀고 가상환경에서 `python -m pip install -r requirements-dev.txt`, `npm ci`, `npm --prefix tests/photo-ui ci`, `npm test`를 실행합니다. 전체 원본 지면을 사용하는 별도의 운영자용 자료 감사에는 원본 지면 캐시가 필요합니다.

```sh
python3.12 -m zipfile -e ocr-runtime-1.zip project
python3.12 -m zipfile -e ocr-runtime-2.zip project
cd project
npm ci
npm run build
```
