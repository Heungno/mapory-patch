# Mapory Patch

맵포리(Mapory) 앱이 원격으로 읽는 패치 매니페스트 저장소입니다.

- 매니페스트: https://heungno.github.io/mapory-patch/manifest.json

## manifest.json

| 필드 | 설명 |
| --- | --- |
| `version` | 매니페스트 형식 버전 (현재 `1`) |
| `updatedAt` | 마지막 갱신 시각 (ISO 8601) |
| `packs` | 해외 상세 지도 팩 목록 |

### `packs[]` 항목

| 필드 | 설명 |
| --- | --- |
| `id` | 팩 고유 ID (예: `jp_admin2`) |
| `iso2` | ISO 3166-1 alpha-2 국가 코드 |
| `iso3` | ISO 3166-1 alpha-3 국가 코드 (geoBoundaries 조회용) |
| `flag` | 국기 이모지 |
| `titleKo` / `titleEn` | 한국어·영어 제목 |
| `subtitleKo` / `subtitleEn` | 한국어·영어 설명 |
| `approxSizeLabel` | 대략적인 다운로드 용량 표기 |
| `downloadUrl` | 직접 다운로드 URL. `null` 또는 생략 시 geoBoundaries ADM2 API를 사용합니다. |

`downloadUrl`이 있으면 응답이 gzip(`.gz` 또는 `0x1f 0x8b` 매직바이트)인 경우 그대로 검증·저장하고,
평문 GeoJSON이면 앱의 표준 형식으로 정규화해 gzip으로 저장합니다.
