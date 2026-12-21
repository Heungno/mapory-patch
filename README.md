# Mapory Patch

맵포리(Mapory) 앱이 원격으로 읽는 패치 매니페스트 저장소입니다.

- 매니페스트: https://heungno.github.io/mapory-patch/manifest.json
- 현재 버전: `version: 4` — 14개국 상세팩 · 6개 언어(`ko`, `en`, `ja`, `zh`, `es`, `fr`) · 대륙 필터

## 구성

- `manifest.json`: 앱이 읽는 패치 매니페스트
- `packs/*.geojson.gz`: 직접 서빙하는 경량화된 상세 지도 팩 14개 (gzip 압축 GeoJSON)
  - `jp_admin2`, `tw_admin2`, `vn_admin2`, `th_admin2`, `us_admin2`, `fr_admin2`, `it_admin2`, `es_admin2`
  - `tr_admin2`, `mx_admin2`, `gb_admin2`, `gr_admin2`, `de_admin2`, `cn_admin2`
  - geoBoundaries `gbOpen` ADM2(단순화본)를 맵포리 표준 형식으로 정규화하고, Douglas-Peucker(허용 오차 약 0.002°, 약 220m)로 경량화해 gzip으로 저장했습니다. 데이터 출처: [geoBoundaries](https://www.geoboundaries.org/) (gbOpen, CC BY 4.0)

## manifest.json

| 필드 | 설명 |
| --- | --- |
| `version` | 매니페스트 형식 버전 (현재 `4`) |
| `updatedAt` | 마지막 갱신 시각 (ISO 8601) |
| `packs` | 해외 상세 지도 팩 목록 (14개국) |

### `packs[]` 항목

| 필드 | 설명 |
| --- | --- |
| `id` | 팩 고유 ID (예: `jp_admin2`) |
| `iso2` | ISO 3166-1 alpha-2 국가 코드 |
| `iso3` | ISO 3166-1 alpha-3 국가 코드 |
| `continent` | 대륙 코드 (`asia`, `europe`, `americas`, `oceania`, `africa`) |
| `flag` | 국기 이모지 |
| `titleKo` / `titleEn` | 한국어·영어 제목 (하위 호환용) |
| `subtitleKo` / `subtitleEn` | 한국어·영어 설명 (하위 호환용) |
| `titles` | 6개 언어 제목 맵 (`ko`, `en`, `ja`, `zh`, `es`, `fr`) |
| `subtitles` | 6개 언어 설명 맵 (`ko`, `en`, `ja`, `zh`, `es`, `fr`) |
| `approxSizeLabel` | 실제 압축 파일 기준 대략적인 다운로드 용량 표기 |
| `downloadUrl` | 직접 다운로드 URL. 14개국 모두 `packs/*.geojson.gz`를 가리키며, `null` 또는 생략 시 geoBoundaries ADM2 API를 사용합니다. |

`downloadUrl`이 있으면 응답이 gzip(`.gz` 또는 `0x1f 0x8b` 매직바이트)인 경우 그대로 검증·저장하고,
평문 GeoJSON이면 앱의 표준 형식으로 정규화해 gzip으로 저장합니다.
`downloadUrl`이 `null`이거나 비어 있으면 앱이 geoBoundaries ADM2 API에서 직접 받습니다.
