# 수리논술 도우미

기출문항에 손글씨 답안이나 텍스트 풀이를 제출하면 AI가 문항별 기준에 따라 풀이 단계마다 점수를 매깁니다. 결과에서 점수를 받은 이유와 빠진 근거를 확인할 수 있습니다. 2026년 SW·AI비즈니스응용설계 기말 제출본입니다.

[운영 서비스](https://surinonsul-study.netlify.app/) · [샘플 답안 5개](https://surinonsul-study.netlify.app/samples/) · [기말 실험 공개 집계](https://docs.google.com/spreadsheets/d/1bu6dSi5DGgVWhYKMMDcfvwi46PgOVnmjFM3r6Dy1cVk/edit#gid=82412041)

## 1. 제출한 소스코드로 사진 판독과 첨삭 실행하기

Python 3.12, Node.js 22.12 이상과 npm을 준비합니다. 터미널에서 `node --version`으로 버전을 확인합니다. Git을 사용하면 아래 명령으로 소스를 받을 수 있습니다. GitHub에서 **Code → Download ZIP**으로 받았다면 다운로드한 ZIP을 먼저 풀고 그 안에서 `surinonsul-source.zip`이 보이는 폴더를 엽니다. 이 경우 아래에서 `git clone`과 최초의 `cd surinonsul-final`은 생략합니다.

### macOS 또는 Linux

```sh
git clone https://github.com/surinonsul/surinonsul-final.git
cd surinonsul-final
python3.12 -m zipfile -e surinonsul-source.zip project
cd project
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Windows PowerShell

```powershell
git clone https://github.com/surinonsul/surinonsul-final.git
cd surinonsul-final
py -3.12 -m zipfile -e surinonsul-source.zip project
cd project
py -3.12 -m venv .venv
$env:Path = (Resolve-Path .\.venv\Scripts).Path + ";" + $env:Path
python -m pip install -r requirements.txt
```

### 로컬 서버 시작

실제 사진 판독과 첨삭에는 인터넷 연결, 기본 모델의 호출 권한, API 사용이 가능한 결제 상태가 필요합니다. 로컬 서버가 읽는 환경변수 이름은 `OPENAI_API_KEY`입니다. 평가용 컴퓨터에 실행자 본인의 유효한 키가 이미 설정되어 있다면 새 키를 발급할 필요가 없습니다. 개인 키는 본인의 서버 환경에 보관하세요. [OpenAI의 API 키 관리 안내](https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety)

위에서 설치를 마친 터미널의 `project/` 폴더에서 아래 명령 전체를 한 번에 실행합니다. macOS, Linux, Windows PowerShell에서 같습니다. 기존 환경변수가 있으면 그대로 사용합니다. 없으면 터미널에 입력란이 나타납니다. 키를 붙여 넣고 Enter를 누르면 됩니다. 입력 중에는 글자가 표시되지 않으며, 입력한 값은 이번 서버 프로세스에서만 사용합니다.

```sh
python -c "
import os
from getpass import getpass
import uvicorn

if not os.environ.get('OPENAI_API_KEY', '').strip():
    os.environ['OPENAI_API_KEY'] = getpass('OpenAI API key: ').strip()
if not os.environ['OPENAI_API_KEY']:
    raise SystemExit('API key required for live grading')
uvicorn.run('server.app:app', host='127.0.0.1', port=7860)
"
```

키 없이 화면과 샘플을 살펴볼 때는 같은 폴더에서 다음 명령으로 시작합니다. 채점 로직을 검사하는 방법은 3절에 있습니다.

```sh
python -m uvicorn server.app:app --host 127.0.0.1 --port 7860
```

### 홍익대 샘플로 실제 결과 확인

1. [로컬 서버 상태](http://127.0.0.1:7860/api/health)에서 `{"ok":true}`를 확인합니다. 이어서 [사진 판독 상태](http://127.0.0.1:7860/api/vision/status)와 [첨삭 상태](http://127.0.0.1:7860/api/grade/status)를 엽니다. 두 응답에 모두 `"available": true`가 표시되면 서버가 실행 설정을 인식한 상태입니다. 실제 모델 응답은 아래 단계에서 확인합니다.
2. [로컬 샘플 목록](http://127.0.0.1:7860/samples/)에서 **2023학년도 홍익대 2-1번 · 학생 M**의 **사진 다운로드**를 누릅니다. 같은 카드의 **이 문항 첨삭하기**를 눌러 [로컬 연습장](http://127.0.0.1:7860/practice/?problem=archive-2023-hongik-seoul-am-2-1)을 엽니다.
3. **손글씨 답안 → AI로 읽기**를 누르고 내려받은 사진을 선택합니다. 판독문을 원본과 비교합니다. **원본 대조**로 표시된 줄은 고치거나 **원본에 이렇게 적혀 있어요**를 누릅니다. **[판독 불가]**가 있으면 원본을 보고 직접 입력합니다.
4. **확인한 내용을 내 풀이에 반영 → AI로 첨삭받기**를 누릅니다. 결과에 **5점 만점**과 획득 점수(또는 판단 보류에 따른 점수 범위)가 나오는지, 항목별 평가 근거가 방금 확인한 풀이의 어느 부분을 설명하는지 확인합니다. 서버를 종료할 때는 터미널에서 `Ctrl+C`를 누릅니다.

사진 판독과 첨삭 상태가 모두 `false`라면 서버를 종료하고 키를 입력하는 시작 명령으로 다시 실행합니다. 사진 판독만 `true`라면 같은 터미널에서 `node --version`을 확인한 뒤 서버를 다시 시작합니다. 두 상태가 모두 `true`인데 실제 요청에서 오류가 나면 입력한 키의 모델 사용 권한과 API 이용 한도를 확인합니다.

## 2. 개인 키 없이 운영 사이트에서 실제 첨삭 받기

평가자가 OpenAI API 키를 발급하거나 입력할 필요가 없습니다. 운영 서버가 등록된 키로 사진 판독과 첨삭을 요청합니다. 비회원은 같은 브라우저에서 완료된 첨삭 5회까지, Google 로그인 사용자는 계정별 누적 횟수 제한 없이 이용할 수 있습니다.

1. 홈의 **샘플 사진 다운받기**를 누릅니다. 예를 들어 **2023학년도 홍익대 2-1번 · 학생 M** 카드에서 **사진 다운로드**를 누릅니다. [샘플 선택 화면](https://surinonsul-study.netlify.app/samples/)
2. 같은 카드의 **이 문항 첨삭하기**를 누릅니다. 문항 화면의 **손글씨 답안 → AI로 읽기**를 누르고 저장한 사진을 선택합니다. [홍익대 2-1번 첨삭 화면](https://surinonsul-study.netlify.app/practice/?problem=archive-2023-hongik-seoul-am-2-1)
3. **원본 대조**로 표시된 줄을 사진과 비교합니다. 정확하면 **원본에 이렇게 적혀 있어요**를 누르고, 다르면 고칩니다. **[판독 불가]** 표시가 있으면 원본을 보고 직접 입력합니다.
4. **확인한 내용을 내 풀이에 반영 → AI로 첨삭받기**를 차례로 누르고 결과가 나올 때까지 기다립니다. 홍익대 샘플은 5점 만점입니다. 결과에서 항목별 점수와 근거를 확인하세요. **판단 보류**가 있으면 해당 항목의 이유도 표시됩니다. 텍스트로 직접 입력한 풀이도 같은 버튼으로 첨삭할 수 있습니다.

Google 로그인, 계정별 이용 기록, 기말 통계 집계는 운영 사이트에서 확인할 수 있습니다.

다른 샘플은 2025학년도 서울과기대 2-3번(13점), 2024학년도 세종대 A형 3-1번(80점), 2026학년도 고려대 오후 4-1번(10점), 2022학년도 연세대 1-2번(4점)입니다.

## 3. 키 없이 제출 코드의 채점 동작 확인하기

로컬 서버를 종료한 후 같은 터미널에서 다음을 실행합니다. 설치 단계에서는 인터넷 연결이 필요합니다.

```sh
python -m pip install -r requirements-dev.txt
npm ci
node --test --test-name-pattern="Yonsei 1-2" tests/test_source_ai_grade.mjs
```

성공하면 `pass 1`, `fail 0`이 출력됩니다. 이 테스트는 **2022학년도 연세대 1-2번의 실제 문항별 채점 자료**를 불러오고, 외부 모델 응답만 준비된 값으로 대체합니다. 예시 판독문에서 결론 `83/6`이 맞고 각 단계의 근거가 있으면 2점·1점·1점으로 합계 4점이 되는지 검사합니다. 근거 한 줄이 보류된 사례에서는 점수 범위를 표시하고, 허용되지 않은 부분점수가 모델 응답에 들어온 사례에서는 결과를 거부하는지도 검사합니다. 로컬에서 실제 모델 응답을 확인하는 절차는 1절에 있습니다.

사진 판독 API와 운영 서버의 첨삭 요청·응답 처리도 다음 명령으로 각각 검사할 수 있습니다.

```sh
python -m unittest discover -s tests -p "test_vision_transcription.py"
node --test tests/test_grade_endpoint.mjs tests/test_hosted_transcription.mjs
```

## 4. 기말 가설 검정 재현하기

가상환경의 `project/`에서 다음 명령을 실행합니다. 제출본에는 2026년 12월 4일 14시부터 19시 직전까지 운영 서버가 집계한 CSV가 들어 있습니다.

```sh
python -m pip install scipy
python tools/final_demand_test.py examples/final-metrics-2026-12-04.csv
```

예상 출력은 `고유 방문 41, 첨삭 완료 2, 전환율 4.88%, 우측 정확이항 p=0.926096`입니다. 유의수준 5%에서 첨삭 전환율이 10%를 넘는다고 판단할 근거가 부족했습니다. 파일 경로를 생략하면 같은 검정을 운영 서버의 공개 CSV로 실행합니다.

## 5. 전체 테스트 및 정적 빌드

전체 테스트와 정적 빌드에는 저장소에 함께 있는 OCR 런타임 ZIP 두 개가 필요합니다. **1절에서 사용한 터미널의 `project/`에서** 아래 명령을 실행하면 두 파일을 현재 프로젝트에 복원합니다. macOS, Linux, Windows PowerShell에서 같은 명령을 사용합니다.

```sh
python -m zipfile -e ../ocr-runtime-1.zip .
python -m zipfile -e ../ocr-runtime-2.zip .
python -m pip install -r requirements-dev.txt
npm ci
npm --prefix tests/photo-ui ci
npm test
npm run build
```

`npm test`는 Python, Node.js, 화면 테스트를 실행합니다. `npm run build`는 배포용 정적 파일을 `public/`에 생성합니다. 기출 4,456개 목록과 채점 자료는 제출본에 들어 있습니다. 로컬에서 원본 문제·해설 지면을 처음 열 때 운영 사이트에서 페이지를 받아 SHA-256 값을 확인한 뒤 캐시에 저장하므로 인터넷 연결이 필요합니다. 별도의 운영자용 `npm run test:release`는 전체 원본 지면이 들어 있는 로컬 캐시까지 검사합니다. 이 검사를 수행하려면 전체 원본 자료를 별도로 준비해 `python tools/cache_exam_pages.py <원본ZIP>`으로 캐시를 채운 다음 실행합니다.

## 주요 파일

| 압축 해제 후 경로 | 내용 |
| --- | --- |
| `web/` | 홈, 샘플 사진 5장, 문항 연습장, 판독문 수정 및 점수 화면 |
| `server/` | 로컬 FastAPI 서버, 채점 자료 구성, OpenAI 사진 판독 및 채점 호출 |
| `netlify/`, `hosting_static/worker/` | 운영 서버 함수, 계정·비회원 사용량 처리, 공용 채점 엔진 |
| `tests/`, `tools/` | 회귀 테스트, 빌드, 기말 가설 검정 도구 |
| `examples/final-metrics-2026-12-04.csv` | 마감 시점의 공개 집계 4행 |
| `README.md` | 압축 내부의 상세 개발·운영 문서 |
