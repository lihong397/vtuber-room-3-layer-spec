# 무료 2K 버튜버 가상 방송방 6종 + 투명 데스크·마이크 PNG + 방송 대기화면 4종 규격

> **한국어 안내** · 영어 원문: [README.md](./README.md)
>
> **무료 다운로드 & 2.5D 시차 실시간 피팅**: https://2dvtubermaker.com/ko/vtuber-background?utm_source=github.com

## 1. 무료 다운로드 규격 & 상업적 이용 라이선스 5대 보장

1. **요금 & 회원가입**: 기본 6종 방송방 + 투명 데스크·마이크 PNG + 4종 방송 대기화면 오버레이 키트 **100% 무료 · 회원가입 불필요** (선택형 AI 커스텀 룸 생성만 크레딧 사용).
2. **다운로드 횟수**: **무제한 무료 다운로드**.
3. **워터마크**: **완전 없음 (0%)**.
4. **해상도 & 파일 형식**: **2K / 1920×1080 (16:9) · 32-bit 투명 알파 PNG** — 치지직(CHZZK)·SOOP·유튜브 FHD 방송 규격 완벽 대응.
5. **상업적 이용 라이선스**: 수익 창출 방송·VOD·썸네일 사용 **허용(OK)** · 크레딧 표기 **권장(필수 아님)** · 원본 파일 단순 재배포 및 유료 재판매 **금지**.

## 2. 포함 에셋 전체 명세

- **2K 가상 방송방 6종**: `사이버 네온 게이밍룸` · `파스텔 코지 침실` · `마법사의 서재` · `벚꽃 다다미 스튜디오` · `로파이 야간 카페` · `별빛 천문대` + 동일 조명 **32-bit 투명 데스크·마이크 전경 PNG (`02_desk_foreground_transparent_rgba.png`)**
- **4종 방송 대기화면 오버레이 키트 (무료)**:
  1. `방송 시작 대기화면 (Starting Soon)`
  2. `잠시 자리 비움 (Be Right Back / BRB)`
  3. `방송 종료 (Stream Ending)`
  4. `잡담·게임 프레임 (Just Chatting)`

## 3. OBS Studio & VTube Studio 3레이어 2.5D 배치 순서

| 레이어 순서 (아래→위) | 파일 | 역할 |
| :--- | :--- | :--- |
| 1 (맨 아래) | `01_room_background_16x9.png` | 2K 16:9 방송방 배경 |
| 2 (중간 · Order 0) | 내 Live2D / PNGTuber 아바타 | 캐릭터 본체 |
| 3 (맨 위 · Order +1) | `02_desk_foreground_transparent_rgba.png` | 투명 데스크·마이크 전경 (크로마키 불필요) |

- **세트 추천 (무료 OBS 화면 전환 6종)**: https://2dvtubermaker.com/ko/tools/obs-stinger-transition?utm_source=github.com
