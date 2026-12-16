# 00.Graphify

[English](README.md) | 한국어

`graphify-context` Hermes 플러그인 **0.2.4** 버전의 소스 배포본입니다.
프로젝트별 코드 그래프와, 프로젝트 이름공간을 유지한 통합(전역) 그래프를
Obsidian Vault에 연결합니다. Obsidian이 실행 중일 필요는 없습니다. 분석 범위는
각 프로젝트의 `source/` 폴더이며, 임의의 `src/`·`lib/` 구조는 이번 릴리스에서
지원하지 않습니다.

## 요구 사항과 범위

- 네이티브 플러그인 설치와 플러그인 CLI 명령을 지원하는 Hermes
- 휴대용 bootstrap과 오프라인 테스트용 Python, 네이티브 설치용 Git
- `uv`와 외부 CLI 의존성 `graphifyy==0.9.121`. 이 의존성은 `uv tool`로 격리하고,
  Hermes 환경에 `pip`를 직접 실행하지 않습니다.
- 이미 존재하는 Obsidian Vault와 그 안의 Graphify 상대 폴더

Windows가 최초 검증 대상이며, macOS(Apple Silicon, Graphify 0.9.121)도 오프라인·통합
테스트를 통과합니다. 같은 호스트의 격리 홈 검사는 새 OS 설치 인증이 아니며, 다른
운영체제는 아직 인증되지 않았습니다.
새 MCP 서버, 스케줄러, 감시자(watcher), 다른 Profile 자동 배포, Hermes Core/Desktop/
Gateway 소스 수정은 없습니다. 그래프는 참고용 캐시이며 코드 편집 허용 조건이 아닙니다.
그래프 라벨과 절대 소스 경로가 민감할 수 있으니 Vault와 생성 그래프는 비공개로 유지하세요.

## GitHub에서 네이티브 설치

저장소: `gary3207/00.Graphify` (**공개**).
공개 소스는 비공개 저장소 인증이 필요 없습니다. 비공개 fork에서 설치한다면 채팅 밖에서
로컬 Git 자격 증명 관리자나 GitHub CLI로 인증하세요. 비밀번호나 토큰을 명령이나
패키지에 붙여 넣지 마세요. 패키지에는 자격 증명이나 인증 상태가 포함되지 않습니다.

`<40-character-commit-SHA>`는 검토를 마친 배포 커밋의 전체(40자) SHA로 바꿉니다.
브랜치 이름, 축약 SHA, 자리표시자 문자열 그대로는 사용하지 마세요. 설치할 Hermes
Profile에서 실행합니다.

```text
hermes plugins install gary3207/00.Graphify/source --ref <40-character-commit-SHA> --no-enable
hermes plugins enable graphify-context --no-allow-tool-override
hermes graphify setup --vault "C:/Notes/MyVault" --folder "Graphify"
hermes graphify status
```

검증된 Graphify CLI가 없으면 Profile 전용 도구 설치를 명시적으로 선택합니다.

```text
hermes graphify setup --vault "C:/Notes/MyVault" --folder "Graphify" --install-graphify
```

설치·활성화 후에는 **새 Hermes 세션**을 시작하세요. 번들 스킬은
`graphify-context:graphify-context`(코드 작업 흐름)와 `graphify-context:setup`
(설치·설정 안내)입니다. 예전 `source/profile/` 폴더를 이 릴리스의 플러그인으로
설치하지 마세요.

## 휴대용 ZIP 대안

허가된 비공개 경로로 `Hermes_Plugin_Graphify.zip`을 받아 신뢰할 수 있는 로컬 폴더에
압축을 풉니다. 압축을 푼 패키지 루트에서 실행합니다.

```text
python source/bootstrap.py --vault "C:/Notes/MyVault" --folder "Graphify"
```

Graphify가 없으면 격리된 의존성 설치를 명시적으로 선택합니다.

```text
python source/bootstrap.py --vault "C:/Notes/MyVault" --folder "Graphify" --install-graphify
```

필수 입력은 Vault 절대 경로와 그 안의 Graphify 상대 폴더 두 가지뿐입니다. 런타임과
플러그인 설치 위치는 자동으로 찾습니다. Bootstrap은 활성 Hermes 홈을 Hermes의
`get_hermes_home()` → `HERMES_HOME` → 플랫폼 기본값(Windows: `LOCALAPPDATA/hermes`)
순서로 결정합니다. 다른 Profile에 설치하려면 그 Profile의 환경에서 직접 설치하세요.
다른 Profile은 자동으로 수정되지 않습니다. 새 세션을 시작한 뒤 `hermes graphify status`로
확인합니다.

## 명령

```text
hermes graphify setup --vault "C:/Notes/MyVault" --folder "Graphify"
hermes graphify status
hermes graphify discover
hermes graphify sync --project "C:/Projects/Example"
hermes graphify query "packaging"
hermes graphify query "packaging" --project "C:/Projects/Example"
hermes graphify explain "build" --project "C:/Projects/Example"
hermes graphify affected "build" --project "C:/Projects/Example"
```

macOS도 같은 명령을 사용합니다. 예: `--vault "/Users/me/Notes/MyVault"`,
`--project "/Users/me/Projects/Example"`.

설정 전 `status`는 미설정 상태를 보고하며 Vault를 임의로 만들지 않습니다.
`query`는 기본적으로 통합 그래프를 검색하고, `--project`를 주면 한 프로젝트로 좁힙니다.
`explain`과 `affected`는 프로젝트 루트가 필요합니다. `discover`는 프로젝트를 찾고,
`sync`는 선택한 프로젝트의 그래프와 통합 그래프를 갱신합니다. 종료 코드 0만으로 그래프가
최신이라고 판단하지 말고 실제 출력의 오류와 소스 위치를 확인하세요.

설정, 캐시, 소유 표시(owner marker), 런타임 상태는 활성 홈의 plugin-data와 설정된 Vault에
로컬로 저장되며 휴대용 패키지에 포함되지 않습니다. 같은 두 입력으로 재설치하면 다시
연결되지만, 삭제된 비공개 데이터가 복구되지는 않습니다. 소유 표시는 기존 기록을 보호합니다.
사용자가 작성한 편집은 보존되고, 소유권 충돌은 지우지 말고 명시적으로 해결해야 합니다.
Vault는 별도로 백업하세요. `hermes plugins disable graphify-context`로 비활성화할 수 있으며,
이것이 Vault나 비공개 런타임 상태를 삭제해도 된다는 뜻은 아닙니다.

## 권장 에이전트 작업 순서

번들 스킬과 세션 안내는 질문에 답하는 가장 저렴한 명령을 쓰도록 안내합니다.
실제 프로젝트에서 측정한 호출당 출력 크기입니다.

| 질문 | 사용할 것 | 이유 |
|---|---|---|
| 이 심볼을 바꾸면 무엇이 영향받나? | `affected --project <루트> <심볼>` | 간접 호출자(깊이 2)까지 약 0.6KB. 수동 grep 연쇄는 약 2.7배 크고 같은 이름의 다른 함수가 섞임 |
| 이 심볼은 무엇과 연결되나? | `explain --project <루트> <심볼>` | 소스 줄 번호가 포함된 직접 연결, 약 0.6KB |
| 이름을 아는 함수의 호출자는? | 원본 소스에 `rg` | 어떤 그래프 명령보다 작고 빠짐없음 |
| X를 하는 기존 코드가 있나? | `query "<개념>"` | 전체 프로젝트 대상 개념 검색. 결과가 부정확하고 약 1,200토큰에서 잘리므로 후보로만 취급 |

호출자는 항상 원본 소스에서 확인하세요. 그래프는 값으로 전달된 참조(예: 기본값 인자로
쓰인 함수), 동적 디스패치, 문자열 import를 놓칠 수 있습니다. 코드를 바꾼 뒤에는 해당
프로젝트만 `sync --project <루트>`로 갱신합니다.

설정된 저장 위치는 Profile 로컬 런타임 데이터에 고정됩니다. 두 입력 중 하나를 바꿔 다른
루트를 가리키면 별도로 승인된 마이그레이션 전까지 거부되며, 플러그인 설정을 직접 고쳐도
이 검사를 우회할 수 없습니다. 수정되었거나 소유자가 없는 프로젝트별 그래프 입력은 통합
그래프에 병합되지 않습니다. 이 경우 sync는 참고용 실패를 보고하고 마지막 정상 통합 그래프를
유지합니다. 링크된 캐시·출력·잠금 경로(Windows junction 포함)는 쓰기 전에 거부됩니다.

Windows에서는 소스 검색과 읽기에 확장 경로를 사용합니다. Graphify 0.9.77은 추출 중 확장
접두사를 정규화해 버리므로, 긴 스테이징 경로에는 짧은 고유 별칭을 쓰고 소스 위치와 파일
라벨은 원래 이름으로 복원합니다. 소스 파일은 누락되거나 이동되지 않습니다. 경로 기반 import
연결은 여전히 놓칠 수 있으니 원본 코드에서 호출자를 확인하세요. Windows 시스템 정책을
바꾸거나 Hermes 의존성 설치 경로 제한을 해결하지는 않습니다.

Python bootstrap/검증기는 Windows `.CMD`/`.BAT` 실행기 인수에 셸 메타문자나 제어 문자가
있으면 거부합니다(`UNSAFE_BATCH_ARGUMENT`). 그런 프로젝트 경로는 이 실행기로 지원되지
않으며, 따옴표나 공백 처리만으로 안전해지지 않습니다. 배치가 아닌 네이티브 실행기는 인수를
그대로 전달합니다.

## Sync 제한 설정

기본 네이티브 추출 제한 시간은 **변경된 프로젝트당 300초**입니다. sync 전체의 제한
시간이 아닙니다. 선택 설정은 현재 Profile의
`plugins.entries.graphify-context.settings` 아래에 있습니다.

| 설정 | 기본값 | 의미 |
|---|---|---|
| `extract_timeout_seconds` | `300` | 추출 제한 시간(초, 양의 정수) |
| `project_extract_timeout_seconds` | `{}` | 프로젝트 ID → 제한 시간 매핑. 기본값보다 우선 |
| `source_exclusions` | `{}` | 프로젝트 ID → `source/` 기준 상대 경로의 제외 폴더 패턴 목록 |

예를 들어 해당 Profile에서 지원되는 설정 명령을 사용합니다.

```text
hermes config set plugins.entries.graphify-context.settings.extract_timeout_seconds 600
```

제외 설정도 같은 명령에 JSON 매핑을 넘깁니다(프로젝트 ID는
`<Graphify 폴더>/00_Index.md`에서 확인).

```text
hermes config set plugins.entries.graphify-context.settings.source_exclusions '{"p_0123abcd": ["third_party/UpstreamClone", "local-ai/.venv-*"]}'
hermes config get plugins.entries.graphify-context.settings.source_exclusions
```

패턴은 `source/` 기준 각 폴더의 상대 경로에 `fnmatchcase`로 비교합니다. `*`는 `/`도
넘어가므로 `*/test-sandboxes`는 어느 깊이에서든 일치합니다. 기본 제외 폴더는 `.git`,
`.venv`, `venv`, `node_modules`, `vendor`, `__pycache__`, `.graphify-cache`, `test-work`,
`runtime`, `cache`, `dist`, `build`입니다. `.venv-tools`처럼 이름이 다른 가상환경은 별도
규칙이 필요합니다. 제외하기 좋은 대상은 로컬 수정이 없는 외부 저장소 clone
(`git -C <폴더> status`와 `git -C <폴더> log @{u}..HEAD`로 확인), 가상환경, 내려받은 모델
저장소, 테스트 임시 폴더입니다. 설정 후 `sync --project <루트>`를 실행하면 새 프로젝트
그래프로 통합 그래프가 다시 만들어집니다. 외부 clone 하나가 통합 그래프 대부분을 차지해
실제 재사용 후보를 `query` 결과에서 밀어낼 수 있습니다.

프로젝트 ID는 설정된 인덱스/프로젝트 노트에서 확인하세요. 제외는 선택 사항입니다. 폴더
패턴을 추가하기 전에 생성된 사본을 누가 만들었는지 확인하세요. 유지 관리하는 소스, 테스트,
worktree는 남겨 두세요. Git ignore 규칙만으로는 코드를 빼도 된다는 근거가 되지 않습니다.
제외는 파일을 삭제하지 않으며, 명시적으로 설정한 프로젝트에만 적용됩니다. 각 프로젝트의
규칙은 문자열 하나나 매핑이 아닌 문자열 목록이어야 합니다. 형식이 잘못되면 검색이나
프로젝트 그래프 교체 전에 `INVALID_SOURCE_EXCLUSIONS`로 실패합니다. 개인 ID나 제외 정책은
기본값으로 배포되지 않습니다. 독립 실행용 설정에서는 같은 세 키가 `--config`로 넘기는 사용자
소유 JSON의 최상위 값입니다.

새로 추출한 프로젝트 메타데이터에는 `extract_timeout_seconds`, 실제 `extract_seconds`,
UTF-8 `graph_bytes`가 기록됩니다. 변경 없는 프로젝트는 다시 추출하지 않고 이전 메타데이터를
유지합니다. 제한 시간을 바꿔도 추출이 빨라지지는 않습니다.

프로젝트 그래프나 병합된 통합 그래프를 게시하기 전에, Graphify 기본(0.9.77·0.9.121)
**536,870,912바이트(512MiB)** 읽기 한도를 검사합니다. 크기를 넘으면 `GRAPH_TOO_LARGE`를
내고 해당 출력의 이전 그래프와 메타데이터를 유지합니다. 프로젝트 게시와 통합 게시는 하나의
트랜잭션이 아니라 별개이므로, 전체 sync 성공을 주장하기 전에 결과의 `errors` 전체와 실제
통합 query를 확인하세요. 제한 시간을 늘려도 최종 그래프 크기 초과는 해결되지 않으며, 이
릴리스는 샤딩이나 읽기 한도 상향을 하지 않습니다.

`error_details`는 고정 코드와 숫자 정보로 `EXTRACTION_TIMEOUT`, `GRAPH_TOO_LARGE`,
`SOURCE_CHANGED_DURING_EXTRACTION`을 구분합니다. 원시 예외 인수나 추출기 출력은 저장하지
않습니다. 기존 소스 변경·소유권 보호는 그대로 유지됩니다. `discover`는 현재 소스를 검사하지
않으므로 그 성공만으로 소스가 최신이라고 할 수 없습니다.

### 명령 전체 시간 예산과 제한 시간 정리

추출 제한 시간에는 소스 검색, 스테이징, 최종 소스 검증, 통합 게시가 포함되지 않습니다.
바깥 도구/배치의 제한 시간은 이 모든 단계를 포함해야 합니다. 600초 추출기를 90초나
360초 고정 제한 시간 명령으로 감싸지 마세요. 전체 예산이 터미널 포그라운드 한도를 넘으면
추적되는 백그라운드 실행을 쓰고 저장된 완료 결과를 확인하세요. 아직 실행 중인 같은 작업을
반복해서 다시 시작하지 마세요. 추출 제한 시간만 올려서는 더 짧은 바깥 마감을 해결할 수
없습니다.

Windows에서 내부 명령 제한 시간이 지나면 `EXTRACTION_TIMEOUT`을 반환하기 전에 해당 명령의
프로세스 트리를 종료하려고 시도하며, `cleanup_confirmed`에 Windows가 정리를 받아들였는지
기록합니다. 외부 도구가 operator 전체를 강제 종료한 경우의 정리는 보장하지 않습니다.
바깥 실행이 중단된 뒤 재시도하기 전에 소유 프로세스와 기존 잠금을 확인하세요.

### 단계별 실행 기록과 검증된 통합 그래프 재사용

런타임 데이터는 `sync-progress.json`과 마지막으로 완료된 `last-sync.json`을, discovery의
`discover-progress.json`과 기존 `last-run.json`과 분리해 보관합니다. 단계 전환마다 실행 ID,
프로젝트 ID, 시간, 고정 오류 메타데이터를 기록하며, 소스 텍스트·임의 예외 메시지·추출기
출력은 저장하지 않습니다. 이후 discovery가 성공해도 마지막 Sync 기록을 덮어쓰지 않습니다.
완료 없이 실행 중인 기록은 확인되지 않은 상태이며, 작업자가 살아 있거나 실패했다는 증거가
아닙니다. `hermes graphify status`는 소스를 검사하지 않고 이 기록들을 보여 줍니다.

변경 없는 통합 입력은 실제 프로젝트/통합 해시, 경계, 소유권, 현재 크기 한도를 확인한 뒤에만
JSON 파싱·그래프 병합·직렬화를 건너뜁니다. 프로젝트 식별자·이름·경로·순서와 병합 형식이
서명에 포함됩니다. 매니페스트/보고서는 현재 메타데이터를 반영하고, 손상된 기존 출력은 다시
만듭니다. 타임스탬프만 보는 캐시가 아니며, 선택한 프로젝트의 소스 지문 검사를 건너뛰지
않습니다.

네이티브 AST 캐시 재사용은 일부러 켜지 않았습니다. Graphify 0.9.77 테스트에서 호출 대상이
삭제된 뒤에도 캐시된 호출자가 낡은 import 연결을 유지하는 것이 확인됐습니다. 따라서 변경된
프로젝트는 매번 전체 코퍼스를 단일 작업자로 새로 추출(코드 전용)합니다. 이 릴리스는 증분
캐시나 병렬 추출 속도 향상을 주장하지 않으며, 편집/추가/삭제/import, `.pyw`, 긴 경로 검사가
새 출력 경로를 보호합니다.

## 회귀 검사와 관리자 패키징

전체 소스 체크아웃이나 압축을 푼 배포본에서 실행합니다.

```text
cd source
python -B -m unittest test_graphify_ops test_plugin test_build_package test_source_exclusions test_sync_safety -v
cd ..
```

테스트는 표준 라이브러리 `unittest`를 사용하며 테스트 데이터는 `source/` 아래에 만들어집니다.
패키징 테스트는 오프라인입니다. 플러그인/운영 통합 테스트에는 PATH에 Graphify 0.9.121 CLI가
있어야 하지만 LLM 호출은 하지 않습니다. 비공개 GitHub 자격 증명이 필요 없으며, 새 PC 설치를
인증하는 검사도 아닙니다. 내려받은 소스로 테스트할 때 실제 운영 설정을 대신 넣지 마세요.

일회용 Hermes 홈에서 실제 네이티브 설치를 점검합니다.

```text
python source/verify_install.py --package "<extracted-package-root>"
python source/verify_install.py --package "<source-checkout-root>" --repository gary3207/00.Graphify/source --ref <40-character-commit-SHA>
```

Git 모드는 저장소의 기존 접근 요건을 따릅니다. 이 검사는 네이티브 Plugin Doctor, 정확한
페이로드 바이트, 반복 setup, 실제 extract/query/explain/affected, LLM 추출 토큰 0, 사용자
작성 노트 보존, 다른 Profile 파일 무변경을 확인합니다. 검증기는 모델 자격 증명이나 실제
Vault를 쓰지 않습니다. `hermes skills inspect`는 외부 스킬 소스를 조회하는 명령이지 번들
플러그인 스킬 검사 도구가 아닙니다. 번들 스킬은 에이전트의 `skill_view`로 이름을 지정해
사용하고, `hermes graphify status`로 이름과 설정 기반 시작 안내를 확인하세요.

Windows에서는 일회용 Hermes 홈을 깊게 압축 해제된 패키지 경로 아래에 두지 마세요. 이
플러그인이 실행되기 전에 Hermes 의존성 준비가 Windows 경로 길이 제한을 넘을 수 있습니다.
`--work-root "C:/ShortProject/source/test-work"`로 검사용 데이터를 짧은 프로젝트 소스 경로
아래에 두세요. 이 패키지는 시스템 긴 경로 정책이나 Hermes 소스를 바꾸지 않습니다.

운영 페이로드를 검토하고 오프라인 검사를 마친 뒤 실행합니다.

```text
python -B source/build_package.py
```

표준 라이브러리 빌더는 코드에 적힌 `ALLOWLIST`만 사용합니다. 그 페이로드를
`source/release-repo/`에 복사하고 프로젝트 루트에 `Hermes_Plugin_Graphify.zip`을 만듭니다.
둘 다 `README.md`, `README.ko.md`, `LICENSE`, `.gitignore`, `.gitattributes`, `source/`
바로 아래의 운영 파일, 번들 스킬 2개, 빌더와 오프라인 테스트를 포함합니다. 프로젝트 소스를
재귀 복사하지 않습니다. 허용 목록의 파일이 없으면 빌드가 중단됩니다.

기존 배포용 `.git` 메타데이터는 건드리지 않고 압축에도 넣지 않습니다. 예상치 못한 배포
파일·폴더, 심볼릭 링크, Windows junction이 있으면 배포 쓰기 전에 실패하며, 임의로 삭제하지
않습니다. 충돌을 직접 검토한 뒤 다시 시도하세요. ZIP은 검증 후 원자적으로 교체되고, 배포
파일은 개별 검증될 뿐 Git 트랜잭션은 아닙니다. 빌더는 한 번에 하나만 실행하고, 실행 중에
입력이나 배포 폴더를 수정하지 마세요.

개인 `graphify-config.json`, 예전 `source/profile`, 스케줄러, `run-discovery.pyw`, 런타임/
캐시, 비공개 증거, worktree, Git 메타데이터, 자격 증명은 제외됩니다. **허용 목록은 비밀정보
검사기가 아닙니다.** 커밋이나 배포 전에 허용 목록의 코드/테스트/문서 내용을 검토하세요.
빌더는 커밋, push, GitHub 저장소 생성, 권한 변경, 설치, 실제 환경 변경을 하지 않습니다.
배포와 커밋 SHA 선택은 별도로 승인된 관리자 작업입니다.

## 변경 이력

### 0.2.4
- 번들 스킬의 `platforms`를 `plugin.yaml`과 같은 `[windows, macos]`로 맞췄습니다. 이전에는
  macOS에서 스킬을 불러올 수 없었습니다. 두 값이 어긋나지 않도록 테스트를 추가했습니다.
- 세션 안내, 스킬 작업 흐름, `10_Agent-Workflow.md`가 편집 전 `affected`/`explain`, 호출자
  확인은 `rg`, `query`는 재사용 탐색에만 쓰도록 안내합니다. `10_Agent-Workflow.md`를
  갱신하려면 같은 입력으로 `hermes graphify setup`을 다시 실행하세요.
- README: 한국어판, 에이전트 작업 순서, `source_exclusions` 예시를 추가했습니다.
- 안내 문구 테스트가 실행 PC의 실제 저장 위치 설정을 읽지 않도록 고쳤습니다.
- 저장소 참조를 `gary3207/00.Graphify`로 변경했습니다.

## 라이선스

이 플러그인 소스는 MIT입니다(`LICENSE` 참고). Hermes와 Graphify는 각자의 라이선스를 가진
별도 프로젝트이며, 그 바이너리/의존성은 포함되지 않습니다.
