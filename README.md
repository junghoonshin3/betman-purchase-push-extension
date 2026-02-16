# 응큼픽 딱걸렸네 (Chrome Extension)

## 설치

1. Chrome 주소창에서 `chrome://extensions` 열기
2. 우측 상단 `개발자 모드` 활성화
3. `압축해제된 확장 프로그램을 로드합니다` 클릭
4. 다운로드 받은 zip파일 압축해제 후 폴더 선택
5. 확장 옵션에서 Discord Webhook URL 저장

## 사용

1. Betman 로그인 후 구매
2. 확장이 자동으로 감지해서 Discord로 이미지 전송
3. 옵션의 테스트 모드를 켜면 구매내역 페이지 진입 시 최신 1건을 즉시 강제 캡처/전송(테스트용, dedupe 우회)

## 감지 방식

1. 구매완료 결과 페이지 즉시 감지(핵심)
- `/main/mainPage/mypage/myPaymentResult.do`를 구매완료 이벤트로 인식
- `requestClient.requestPostMethod('/mypgPayment/paymentResult.do')`로 `buyList`를 즉시 수집
- API 실패 시 DOM에서 slip ID를 fallback 추출
- 큐(`betman_pending_capture_queue_v1`) 저장
- 즉시 `myPurchaseWinList.do`로 강제 이동 후 slip별 `#paperArea` 순차 캡처/전송

2. 이벤트 트리거
- `load`
- URL 전환(`pushState`, `replaceState`, `popstate`)
- `myPaymentResult.do` 렌더 대기용 mutation

## 전송/중복 정책

- 전송 형식: 이미지 파일 1장 + 고정 경고문구(`🚨 응큼픽 감지!!!!!!!!!!!!!!!!!!!!!!! 🚨`)
- 빠른 스크롤 대응: 캡처 중 잠깐 스크롤 잠금(`wheel`, `touchmove`, 스크롤 keydown 차단)
- 캡처 안정화: 세그먼트별 `scroll settle` 대기 + 최대 3회 재시도 + viewport 흔들림 프레임 폐기
- `captureVisibleTab` 안정화: sender window -> auto window -> active tab window -> short delay 재시도 순으로 복구
- 이미지 최종 실패 시 텍스트 폴백 1회 전송(캡처 실패/웹훅 실패를 구분한 제목 + slipId/실패코드/시각)
- 중복 방지: `slip_id` 기반 dedupe (24시간)
- baseline 저장: `last_seen_head_slip_id_v1`
- 큐 스키마: `{ slipIds, createdAt, reason, attemptsBySlip, fingerprint }`
- 구 단건 키(`betman_pending_capture_v1`)는 자동 마이그레이션

## 주요 실패 코드

- `payment_result_api_fetch_fail`
- `history_poll_failed`
- `row_not_found`
- `openGamePaper_failed`
- `paperArea_not_ready`
- `webhook_send_failed`
- `screenshot_capture_failed(capture_permission_denied|capture_tab_not_active|capture_visible_tab_failed)`

## 주요 큐 로그

- `pending_queue_item_retry`: 재시도 가능한 실패 코드에 대해 큐 재시도 예약
- `pending_queue_retry_scheduled`: 재시도 예약 후 타이머 기반 재진입 감지 예약
- `pending_queue_item_text_fallback_sent`: 이미지 최종 실패 후 텍스트 폴백 전송 성공
- `pending_queue_item_dropped`: 재시도/폴백 이후에도 실패하여 큐에서 항목 제거

## 테스트 모드 로그

- `history_test_force_capture_start`: 구매내역 진입 테스트 강제 캡처 시작
- `history_test_force_capture_retry_scheduled`: 테스트 강제 캡처 재시도 예약(최대 4회)
- `history_test_force_capture_sent`: 테스트 강제 캡처 전송 성공
- `history_test_force_capture_failed`: 테스트 강제 캡처 실패

## 테스트 모드 미동작 디버그 로그

- `skip_detect_in_progress`: 기존 감지가 끝나기 전에 중복 감지 호출됨
- `skip_invalid_webhook`: 웹훅 누락/형식 불일치로 조기 종료
- `skip_not_purchase_history`: 현재 페이지가 구매내역이 아님
- `skip_no_pending_queue_and_test_off`: 큐도 없고 테스트 모드도 꺼져 있음
- `skip_no_queue`: `resumePendingCapture` 진입 시 큐 없음
- `skip_push_or_resume_in_progress`: 전송/재개 작업이 이미 진행 중
