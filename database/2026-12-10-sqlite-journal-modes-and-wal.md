# SQLite 저널 모드와 WAL (Write-Ahead Logging)

SQLite는 트랜잭션의 원자성(Atomicity)과 지속성(Durability)을 보장하기 위해 **Rollback Journal 계열**(`DELETE`·`TRUNCATE`·`PERSIST`·`MEMORY`), **WAL(Write-Ahead Logging)**, **저널 비활성화(`OFF`)** 총 6가지 `PRAGMA journal_mode`를 제공합니다. 이 문서는 SQLite의 저널 모드별 차이, 도입 역사, WAL이 Redo-only와 Cache Spill로 동작하는 원리, 체크포인트 모드, 그리고 실무 운영 제약을 정리합니다.

---

## 1. 핵심 구조: Rollback Journal(Undo-only) vs WAL(Redo-only)

### "WAL은 Commit 시 한꺼번에 처리하는 Redo-only인가?"

**절반은 맞고, 절반은 다릅니다.**

1. **Redo-only인가? → 예 (정확히는 Page-level Full After-Image Redo 로그)**
   - **Rollback Journal 계열(`DELETE`·`TRUNCATE`·`PERSIST`·`MEMORY`)**은 **Undo-only 로그**입니다. 변경 전 원본 페이지(Before-image)를 `-journal` 파일에 백업한 뒤 원본 `.db` 파일을 직접 수정합니다. 크래시나 `ROLLBACK`이 발생하면 저널에서 원본 페이지를 읽어 되돌립니다(Undo).
   - **WAL(`journal_mode=WAL`)**은 **Redo-only 로그**입니다. 원본 `.db` 파일은 전혀 건드리지 않고, 변경된 페이지 전체(After-image)를 `-wal` 파일 끝에 순차 추가(append)합니다. 롤백할 때는 Undo 복원 없이 WAL 쓰기 오프셋만 트랜잭션 시작 전으로 되돌리고 메모리 캐시의 dirty 페이지를 버리면 됩니다.
2. **Commit 시 한꺼번에 쓰는가? → 작은 트랜잭션은 그렇지만, 큰 트랜잭션은 커밋 전에도 미리 씁니다**
   - SQLite는 수정된 페이지를 먼저 메모리 페이지 캐시(`cache_size`)에 모아둡니다.
   - 트랜잭션이 캐시 안에 들어가면 `COMMIT` 시점에 dirty 페이지들을 `-wal` 파일 끝에 한꺼번에 append합니다.
   - 하지만 변경량이 캐시를 초과하면 **Commit 전이라도(Cache Spill)** 미확정 페이지 프레임을 `-wal` 파일에 미리 흘려보냅니다.
   - 대신 **`COMMIT` 시점의 마지막 프레임 헤더에 Commit 표시(`db_size > 0`)**를 기록합니다. 이 표시가 없는 미완성 프레임들은 다른 Reader나 크래시 복구 시 완전히 무시되므로 원자성이 보장됩니다.
   - 원본 `.db` 파일로 반영하는 작업은 `COMMIT` 때가 아니라 이후 **Checkpoint** 시점에 별도로 수행합니다.

### Rollback Journal vs WAL 쓰기·복구 경로

```mermaid
flowchart LR
    subgraph RB["Rollback Journal (Undo-only)"]
        direction TB
        R1["1. 원본 페이지를 -journal에 백업"] --> R2["2. 원본 .db 파일을 직접 덮어씀"]
        R2 --> R3["3. 커밋 시 -journal 삭제/절단/무효화"]
        R2 -. "ROLLBACK 또는 크래시" .-> R4["-journal의 Before-image로 원본 복원"]
    end

    subgraph WAL["WAL (Page-level Redo-only)"]
        direction TB
        W1["1. dirty 페이지를 메모리 캐시에 축적 (초과 시 Cache Spill)"] --> W2["2. After-image 프레임을 -wal 끝에 append"]
        W2 --> W3["3. 커밋 시 마지막 프레임에 commit 마커(db_size > 0) 기록"]
        W3 --> W4["4. Checkpoint 시 -wal의 확정 페이지를 원본 .db에 복사"]
        W2 -. "ROLLBACK 또는 미커밋 크래시" .-> W5["commit 마커 없는 프레임 무시 (원본 .db 무손상)"]
    end
```

### SQLite WAL vs ARIES 계열 RDBMS WAL 비교

PostgreSQL, MySQL(InnoDB), CUBRID 같은 일반 클라이언트-서버 RDBMS의 WAL과 SQLite WAL은 이름이 같지만 설계가 크게 다릅니다.

| 비교 항목 | SQLite WAL | ARIES 계열 RDBMS WAL (PostgreSQL · InnoDB · CUBRID 등) |
| --- | --- | --- |
| 기록 단위 | **페이지 전체(After-image)** (예: 4 KB 통째로 기록) | 레코드/연산 단위 (Physical / Logical LSN 로그 + 필요 시 Full-Page Image) |
| 버퍼 정책 | **No-Steal** (Checkpoint 전까지 원본 `.db`에 미커밋 페이지 절대 미반영) | **Steal / No-Force** (체크포인트나 버퍼 압박 시 미커밋 dirty 페이지도 데이터 파일에 내려갈 수 있음) |
| Undo 필요 여부 | **불필요** (원본 `.db`를 안 건드리므로 Redo-only) | **필요** (Steal 정책 때문에 크래시 시 미커밋 변경을 되돌리는 Undo 단계 수행) |
| 동시 Writer | 파일당 **1명만** 가능 | 페이지/행 단위 락 및 MVCC로 **다수 동시 Writer** 지원 |
| 인덱스/탐색 보조 | `-shm` (mmap 공유 메모리 해시 인덱스) | DB 서버 프로세스 내부 공유 버퍼 풀 / 락 매니저 |

---

## 2. SQLite 저널 모드(`PRAGMA journal_mode`) 6가지 비교표

| 모드 | 계열 | 커밋 시 동작 | 읽기↔쓰기 동시성 | 크래시/정전 안전성 | 장점 | 단점 및 주요 제약 |
| --- | --- | --- | --- | --- | --- | --- |
| **`DELETE`** (기본값) | Rollback (Undo) | `-journal` 파일을 `unlink`(삭제) | 상호 차단 | 안전 | 가장 범용적. 네트워크 FS에서도 상대적으로 호환. 추가 상주 파일 없음 | 매 트랜잭션마다 파일 생성/삭제 + 디렉터리 메타데이터 `fsync` 비용 큼 |
| **`TRUNCATE`** | Rollback (Undo) | `-journal` 파일을 삭제하지 않고 크기 `0`으로 절단 | 상호 차단 | 안전 | `unlink` 생략으로 파일 생성/삭제가 느린 FS(Windows, 일부 플래시 FS)에서 `DELETE`보다 빠름 | `-journal` 파일(0바이트)이 디스크에 계속 남음 |
| **`PERSIST`** | Rollback (Undo) | `-journal` 헤더 첫 부분만 `0`으로 덮어써 무효화 | 상호 차단 | 안전 | 파일 삭제와 크기 변경 메타데이터 갱신이 없어 `DELETE`·`TRUNCATE`보다 빠름 | 마지막 최대 트랜잭션 크기의 `-journal` 파일이 디스크 공간을 계속 점유 |
| **`MEMORY`** | Rollback (Undo) | RAM에 보관한 저널을 폐기 | 상호 차단 | **위험 (손상 가능)** | 디스크 저널 I/O가 전혀 없어 쓰기가 빠름 | 트랜잭션 도중 프로세스 크래시·OS 크래시·정전 시 Undo 불가 → **DB 손상 가능** |
| **`WAL`** | Redo (Append-only) | `-wal` 끝에 commit 프레임 마커 기록 (원본 반영은 지연) | **동시 실행 가능** (Reader ↔ Writer) | 안전 (`FULL` 무손실, `NORMAL` 무손상) | 높은 동시성, 순차 쓰기로 빠름, `fsync` 감소, DB 헤더에 설정 영구 저장 | **네트워크 FS(NFS/SMB) 불가**(`-shm` 제약), Writer는 1개씩, 긴 Reader가 Checkpoint 방해 시 `-wal` 비대화 |
| **`OFF`** | 없음 | 저널을 생성하지 않음 | 상호 차단 | **매우 위험** | 저널 오버헤드 0, 최대 쓰기 속도 | **`ROLLBACK` 동작 깨짐** + 쓰기 중 크래시/정전 시 즉시 **DB 손상**. 재생성 가능한 임시 DB 외 사용 금지 |

---

## 3. WAL 내부 동작: 파일 구조 · 읽기/쓰기 · 체크포인트

### 생성되는 파일 3종

WAL 모드를 활성화하면 DB 파일 옆에 2개의 보조 파일이 생성되며, 마지막 연결이 정상 종료(`sqlite3_close`)될 때 자동으로 체크포인트 후 정리됩니다.

- `mydb.db`: 원본 데이터베이스 파일 (마지막 체크포인트 시점의 상태 유지)
- `mydb.db-wal`: 아직 원본에 병합되지 않은 최신 변경 페이지 프레임들이 쌓이는 append-only 로그 파일
- `mydb.db-shm`: WAL 인덱스(공유 메모리 `mmap` 파일). 여러 프로세스가 `-wal`을 처음부터 훑지 않고 특정 페이지의 최신 프레임을 `O(1)`에 가깝게 찾기 위한 해시 인덱스

### 동시 읽기 · 쓰기 · 체크포인트 흐름

1. **쓰기(Writer)**: 수정된 페이지를 `-wal` 끝에 append하고 커밋 마커를 남깁니다. 기존 Reader들이 읽고 있는 앞부분은 덮어쓰지 않습니다.
2. **읽기(Reader)**: 트랜잭션 시작 시 `-wal`의 유효한 마지막 commit 프레임 위치(end mark)를 스냅샷으로 고정합니다. 페이지를 읽을 때 `-shm` 인덱스를 조회해 **내 스냅샷 이하의 최신 프레임**이 `-wal`에 있으면 거기서 읽고, 없으면 원본 `.db`에서 읽습니다.
3. **체크포인트(Checkpoint)**: `-wal`에 확정된 페이지들을 원본 `.db`로 복사합니다. 기본 설정에서는 `-wal`이 **1000페이지(페이지 크기 4 KB 기준 약 4 MB)**에 도달하면 쓰기 커밋 후 자동으로 실행됩니다(`PRAGMA wal_autocheckpoint`).

```mermaid
sequenceDiagram
    participant R1 as Reader 1
    participant W as Writer
    participant WAL as mydb.db-wal / -shm
    participant DB as mydb.db

    R1->>WAL: 트랜잭션 시작 (end mark = 프레임 10 고정)
    W->>WAL: 프레임 11..15 append + commit 마커 기록
    R1->>WAL: 페이지 P 조회 (-shm에서 프레임 10 이하 탐색)
    alt 프레임 10 이하에 존재
        WAL-->>R1: -wal의 이전 버전 반환 (격리 유지)
    else -wal에 없음
        R1->>DB: 원본 .db에서 페이지 P 읽기
    end
    W->>DB: Checkpoint 실행 (프레임 15까지 .db에 복사)
    Note over WAL,DB: R1이 열려 있는 동안 프레임 11 이후 구간 재사용 제한 가능
```

### 체크포인트 모드 4가지

수동 체크포인트(`PRAGMA wal_checkpoint(MODE);`)는 대기 여부와 WAL 파일 초기화 강도에 따라 4가지 모드를 제공합니다.

| 모드 | 동작 방식 | 기존 Reader/Writer 대기 여부 | `-wal` 재사용/축소 여부 |
| --- | --- | --- | --- |
| **`PASSIVE`** (자동 체크포인트 기본값) | 다른 연결이 막지 않는 범위까지만 `.db`로 복사 | 대기 안 함 | 끝까지 복사가 끝나도 Writer가 `-wal`을 즉시 0으로 줄이지는 않음 |
| **`FULL`** | 진행 중인 Writer 완료를 대기하고, 새 Writer를 막은 뒤 기존 Reader가 방해하지 않는 지점까지 복사 | 필요 시 `busy_timeout` 동안 대기 | 복사 완료 후 새 Writer가 WAL 앞부분부터 덮어쓰기 가능 |
| **`RESTART`** | `FULL`과 같지만, 모든 Reader가 기존 `-wal` 읽기를 끝낼 때까지 대기해 WAL을 처음부터 재사용하도록 리셋 | Writer와 Reader 모두 완료 대기 가능 | `-wal` 오프셋을 처음으로 리셋 (파일 크기 자체는 유지) |
| **`TRUNCATE`** | `RESTART` 수행 후 `-wal` 파일 크기를 실제로 `0`바이트로 절단 | Writer와 Reader 모두 완료 대기 가능 | **디스크 상의 `-wal` 파일 크기를 0으로 축소** |

---

## 4. SQLite 저널 모드의 역사

| 시기 | SQLite 버전 | 변화 내용 | 배경과 의미 |
| --- | --- | --- | --- |
| **2000 ~ 2004** | `1.0` ~ `3.0` | `DELETE` Rollback Journal 단일 지원 | 단순하고 견고한 원자적 커밋을 구현했으나, 트랜잭션마다 파일 생성/삭제 비용과 읽기-쓰기 상호 차단 한계가 존재 |
| **2008** | `3.5.9` ~ `3.6.5` | `PRAGMA journal_mode` 도입 (`PERSIST`, `TRUNCATE`, `MEMORY`, `OFF` 추가) | 모바일·임베디드 플래시 스토리지 및 Windows 환경에서 파일 `unlink`와 디렉터리 `fsync` 병목을 완화하기 위해 저널 파일 재사용 옵션 추가 |
| **2010-07** | `3.7.0` | **`WAL` 모드 도입** | 웹·모바일·멀티프로세스 환경의 "읽기가 쓰기를 막고, 쓰기가 UI 읽기를 막는" 문제를 해결하기 위해 Redo-only 아키텍처 도입 |
| **2010-12** | `3.7.4` | `WAL` + `locking_mode=EXCLUSIVE`에서 `-shm` 생략 지원 | 단일 프로세스 전용 환경에서는 공유 메모리 파일(`-shm`) 없이 프로세스 힙 메모리에 WAL 인덱스를 두어 일부 환경 제약 완화 |
| **실험 브랜치** | `WAL2` (메인라인 미병합) | 이중 WAL(`-wal`, `-wal2`) 교대 사용 프로토타입 | 긴 Reader로 인한 Checkpoint Starvation을 근본 해결하려 했으나 호환성·복잡도 이유로 공식 메인라인 기본 기능에는 미편입 |

---

## 5. 제약 사항 및 운영 주의점

1. **네트워크 파일시스템(NFS · SMB · CIFS) 사용 불가**
   - `-shm` 파일의 공유 메모리 매핑(`mmap`)과 바이트 범위 파일 락이 같은 OS 커널 내 호스트에서만 보장됩니다. 서로 다른 호스트가 NFS 위에서 같은 SQLite WAL DB에 접근하면 **데이터베이스가 손상**됩니다. 네트워크 FS가 불가피하면 `DELETE`/`TRUNCATE` 모드를 쓰거나 클라이언트-서버 DBMS로 전환해야 합니다.
2. **동시 Writer는 여전히 1개뿐**
   - WAL은 **Reader ↔ Writer** 동시성을 개선할 뿐, **Writer ↔ Writer**는 여전히 직렬화됩니다. 읽기 트랜잭션(`BEGIN DEFERRED`)으로 시작했다가 중간에 `UPDATE`/`INSERT`로 승격할 때는 대기하지 않고 즉시 `SQLITE_BUSY`가 발생할 수 있으므로, 쓰기 트랜잭션은 **`BEGIN IMMEDIATE` + `PRAGMA busy_timeout`** 조합을 사용해야 합니다.
3. **Checkpoint Starvation과 `-wal` 파일 무한 비대화**
   - 장시간 열린 읽기 트랜잭션(예: ORM 세션 미종료, 긴 리포트 쿼리, 커서 미반납)이 있으면, 그 스냅샷 이후의 WAL 구간을 덮어쓰지 못해 `-wal` 파일이 수 GB까지 커질 수 있습니다.
4. **단순 파일 복사 백업 시 데이터 유실**
   - 실행 중인 WAL DB에서 `.db` 파일만 `cp`로 복사하면 아직 체크포인트되지 않은 `-wal`의 최신 커밋이 빠지거나 일관성이 깨진 스냅샷을 얻게 됩니다. 반드시 **SQLite Online Backup API** 또는 **`VACUUM INTO 'backup.db'`**를 사용해야 합니다.
5. **읽기 전용 매체 및 디렉터리 권한 제약**
   - `-wal`과 `-shm` 파일을 생성할 쓰기 권한이 없는 디렉터리나 읽기 전용 매체에서는 기존 WAL 상태의 DB를 열지 못할 수 있습니다. 읽기 전용으로 배포하기 전 `PRAGMA journal_mode = DELETE;`로 전환해 clean close하거나 URI 파라미터 `immutable=1`을 사용합니다.
6. **`PRAGMA page_size` 변경 제한**
   - `WAL` 모드 상태에서는 `VACUUM`을 실행해도 `page_size`가 변경되지 않습니다. 페이지 크기를 바꾸려면 일시적으로 `PRAGMA journal_mode = DELETE;`로 전환한 뒤 `PRAGMA page_size = ...; VACUUM;`을 실행하고 다시 `WAL`로 돌려야 합니다.

---

## 6. 실무 권장 설정과 점검 명령어

### 애플리케이션 연결 시 권장 조합

```sql
-- DB 헤더에 영구 저장되므로 최초 1회(또는 마이그레이션 시) 실행
PRAGMA journal_mode = WAL;

-- 연결(connection)마다 실행하는 세션 설정
PRAGMA synchronous = NORMAL;   -- OS 크래시 시 마지막 몇 커밋은 롤백될 수 있으나 DB 손상은 없음
PRAGMA busy_timeout = 5000;    -- Writer 경합 시 5초까지 대기 후 SQLITE_BUSY 반환
```

- 정전이나 OS 패닉 상황에서도 **단 하나의 커밋된 트랜잭션도 유실되면 안 된다면** `PRAGMA synchronous = FULL;`을 유지합니다(커밋마다 추가 `fsync`가 발생해 쓰기 지연이 늘어남).

### `sqlite3` CLI 점검 및 수동 체크포인트

```bash
# 대상 DB가 있는 호스트에서 현재 저널 모드·동기화·자동 체크포인트 설정 확인
sqlite3 app.db "PRAGMA journal_mode; PRAGMA synchronous; PRAGMA wal_autocheckpoint;"

# 현재 WAL 반영 상태 확인 (반환 컬럼: busy | log_frames | checkpointed_frames)
sqlite3 app.db "PRAGMA wal_checkpoint(PASSIVE);"

# 비대해진 -wal 파일을 원본 .db에 반영하고 크기를 0으로 축소
sqlite3 app.db "PRAGMA wal_checkpoint(TRUNCATE);"

# 실행 중 WAL DB를 안전하게 단일 파일로 핫 백업
sqlite3 app.db "VACUUM INTO './app-backup.db';"
```

---

## 7. 참고 자료

- [SQLite Write-Ahead Logging 공식 문서](https://www.sqlite.org/wal.html)
- [SQLite `PRAGMA journal_mode` 레퍼런스](https://www.sqlite.org/pragma.html#pragma_journal_mode)
- [SQLite Atomic Commit 설계 문서](https://www.sqlite.org/atomiccommit.html)
