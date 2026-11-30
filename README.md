# Pre-Reg 규제 사전진단 시안

> 정리일: 2026-11-30 · 관리 분류: **재사용** · 제품 운영 상태: **시안 / 현재 실행 재검증 대기**

## 대표 실행

저장소 루트에서 별도 가상환경을 만든 뒤 실행합니다.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run "sejong_pre_reg_financial_mvp_v2_fixed 2.py"
```

대표 파일은 `altair`를 import합니다. 재현 환경에서 설치 여부를 확인하고 누락 시 `python -m pip install altair`를 실행합니다.

## 데이터와 자산

국내/EU 규제 목록과 영향도 점수가 코드에 들어 있습니다.

재사용 후보: 규제 영향도 지도, 진단 UI, Word 보고서.

## 현재 제한

점수는 규칙 기반 예시입니다. requirements에 altair가 명시되지 않아 설치 검증이 필요합니다. .pyc는 대응 소스 확인 전 보관하며 대표 진입점으로 쓰지 않습니다.

이번 정리는 소스·파일 구성 확인을 기준으로 하며 실제 실행·법적 정확성을 검증 완료로 표시하지 않습니다. 코드·데이터는 원본을 유지합니다.

## 다음 작업

[재현·분류 이슈 #1](https://github.com/sahara0212/sj_pre_reg/issues/1)의 완료 기준에 따라 확인합니다. 다음 검증에서는 환경·실행 커밋·입력 예시·화면/다운로드 결과를 기록합니다.

## 버전과 보관

조사 기준 커밋: `960d4538adfe966c54c7117082400fd050e488f2`. 대표 실행 파일을 검증한 뒤 `demo-YYYY-MM-DD` 태그와 검증 범위를 기록합니다. 검증 전에는 안정 버전으로 표시하지 않습니다. '보관'은 문서상 분류이며 GitHub Archive나 파일 삭제를 의미하지 않습니다.
