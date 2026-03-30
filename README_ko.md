# System Table Audit Dashboard

`system.access.audit` 로그를 활용하여 보안 감사 및 이상 징후를 탐지하는 Lakeview 대시보드를 배포하는 Databricks Asset Bundle 프로젝트입니다.

> **[English version](README.md)**

## Overview

이 대시보드는 Databricks 감사 로그(`system.access.audit`)를 분석하여 비인가 접근 시도, 의심스러운 활동 패턴, 워크스페이스 설정 변경 등을 포괄적으로 모니터링합니다. 최근 90일간의 데이터를 대상으로 합니다.

![System Table Audit Dashboard](docs/images/dashboard_screenshot.png)

대시보드는 두 개의 주요 페이지로 구성됩니다:

### UC & Data Access

| 위젯 | 설명 |
|------|------|
| Repeated Unauthorized UC Data Requests | 60분 윈도우 내 반복적인 데이터 접근 실패 탐지 |
| Repeated Unauthorized UC Requests | 시간 윈도우별 Unity Catalog 요청 실패 집계 |
| High Number of Read/Writes | 시간 윈도우 내 비정상적인 읽기/쓰기 패턴 탐지 |
| Unauthorized UC Requests (90일) | UC 요청 실패 일별 추이 |
| Unauthorized UC Data Requests (90일) | 데이터 접근 실패 일별 추이 |

### Account & Workspace

| 위젯 | 설명 |
|------|------|
| Account Settings Changes | 계정 수준 설정 변경 사항 |
| Changes to Admin Users | 관리자 권한 부여/회수 내역 |
| Changes to Workspace Configuration | 워크스페이스 설정 변경 내역 |
| Data Downloads from Control Plane | 컨트롤 플레인에서의 파일 다운로드 이벤트 |
| Databricks Access to Customer Workspaces | Databricks 지원팀의 워크스페이스 접근 이벤트 |
| Failed Login Attempts (90일) | 로그인 실패 일별 추이 |
| Repeated Failed Login Attempts | 시간 윈도우 내 반복 로그인 실패 탐지 |
| IP Access List Failures (90일) | IP 기반 접근 제어 위반 |
| Potential Privilege Escalation (90일) | 권한 상승을 의심할 수 있는 권한 변경 내역 |

## 데이터 소스

모든 쿼리는 `system.access.audit` 테이블을 기반으로 하며, 타임스탬프는 KST(Asia/Seoul)로 변환됩니다. 워크스페이스 이름 확인을 위해 워크스페이스 메타데이터와 조인합니다.

## 프로젝트 구조

```
System_Table_Audit_Dashboard/
├── databricks.yml                                      # DAB 번들 설정 (dev/prod 타겟)
├── resources/
│   └── system_table_audit_dashboard.yml                # Lakeview 대시보드 리소스
└── src/
    └── system_table_audit_dashboard.lvdash.json        # Lakeview 대시보드 정의
```

## 시작하기

### 사전 요구사항

- [Databricks CLI](https://docs.databricks.com/dev-tools/cli/databricks-cli.html) v0.18+
- Unity Catalog가 활성화된 Databricks Workspace
- `system.access.audit`에 대한 읽기 권한
- 대시보드 쿼리용 SQL Warehouse

### 설정

1. Databricks CLI 인증 설정:
   ```bash
   databricks configure
   ```

2. `databricks.yml`에서 workspace host를 본인 환경에 맞게 수정:
   ```yaml
   workspace:
     host: https://<your-workspace>.cloud.databricks.com
   ```

3. `resources/system_table_audit_dashboard.yml`의 `warehouse_id`를 본인의 SQL Warehouse에 맞게 수정

### 배포

```bash
# Development 배포
databricks bundle deploy --target dev

# Production 배포
databricks bundle deploy --target prod
```

배포 후, Databricks 워크스페이스의 **Lakeview Dashboards**에서 대시보드를 확인할 수 있습니다.

## 라이선스

이 프로젝트는 MIT 라이선스를 따릅니다 - [LICENSE](LICENSE) 파일을 참조하세요.

## 참고사항

- 모든 타임스탬프는 UTC에서 KST(Asia/Seoul)로 변환되어 표시됩니다
- 대시보드는 최근 90일간의 감사 로그 데이터를 대상으로 합니다
- Databricks Serverless SQL Warehouse에서 테스트되었습니다
