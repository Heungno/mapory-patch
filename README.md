# Mapory Patch

맵포리(Mapory) 앱이 원격으로 읽는 패치 매니페스트 저장소입니다.

- 매니페스트: https://heungno.github.io/mapory-patch/manifest.json
- 현재 버전: `version: 5` — 전 세계 200개국 상세팩 · 6개 언어(`ko`, `en`, `ja`, `zh`, `es`, `fr`) · 대륙 필터

## 구성

- `manifest.json`: 앱이 읽는 패치 매니페스트 (200개 팩)
- `packs/*.geojson.gz`: 직접 서빙하는 경량화된 상세 지도 팩 200개 (gzip 압축 GeoJSON, 전체 약 30 MB)
  - 기존 14개국 (`*_admin2`): `jp_admin2`, `tw_admin2`, `vn_admin2`, `th_admin2`, `cn_admin2`, `fr_admin2`, `it_admin2`, `es_admin2`, `tr_admin2`, `gb_admin2`, `gr_admin2`, `de_admin2`, `us_admin2`, `mx_admin2`
  - 신규 186개국: 아시아 41 · 유럽 39 · 아메리카 35 · 오세아니아 17 · 아프리카 54
    - ADM2 상세팩 165개국 (`{iso2}_admin2`)
    - ADM2 데이터가 없는 21개국은 ADM1 폴백 (`{iso2}_admin1`): 안도라, 아랍에미리트, 앤티가 바부다, 바레인, 바베이도스, 도미니카 연방, 그레나다, 그린란드, 세인트키츠 네비스, 리비아, 리히텐슈타인, 몰도바, 마셜 제도, 몰타, 몬테네그로, 모리셔스, 니우에, 나우루, 산마리노, 트리니다드 토바고, 세인트빈센트 그레나딘
  - 대한민국(`KR`)은 앱에 내장된 상세팩(`kr_submuni`, 시·군·구 읍면동)이 있어 중복 추가하지 않았습니다.
  - geoBoundaries `gbOpen` ADM2/ADM1 단순화본을 맵포리 표준 형식으로 정규화하고, Douglas-Peucker(기본 허용 오차 0.002°, 큰 국가는 최대 0.015°까지 조정해 gzip 1.5 MB 이하로 제한)로 경량화해 gzip으로 저장했습니다. 데이터 출처: [geoBoundaries](https://www.geoboundaries.org/) (gbOpen, 라이선스는 각 국가 메타데이터 기준 — CC BY / CC BY-SA / Public Domain)
  - 국가명 6개 언어는 [mledoze/countries](https://github.com/mledoze/countries) 번역 데이터를 사용했습니다.

## manifest.json

| 필드 | 설명 |
| --- | --- |
| `version` | 매니페스트 형식 버전 (현재 `5`) |
| `updatedAt` | 마지막 갱신 시각 (ISO 8601, KST) |
| `packs` | 해외 상세 지도 팩 목록 (200개국) |

### `packs[]` 항목

| 필드 | 설명 |
| --- | --- |
| `id` | 팩 고유 ID (예: `jp_admin2`, `ae_admin1`) |
| `iso2` | ISO 3166-1 alpha-2 국가 코드 |
| `iso3` | ISO 3166-1 alpha-3 국가 코드 |
| `continent` | 대륙 코드 (`asia`, `europe`, `americas`, `oceania`, `africa`) |
| `flag` | 국기 이모지 |
| `titleKo` / `titleEn` | 한국어·영어 제목 (하위 호환용) |
| `subtitleKo` / `subtitleEn` | 한국어·영어 설명 (하위 호환용) |
| `titles` | 6개 언어 제목 맵 (`ko`, `en`, `ja`, `zh`, `es`, `fr`) |
| `subtitles` | 6개 언어 설명 맵 (`ko`, `en`, `ja`, `zh`, `es`, `fr`) |
| `approxSizeLabel` | 실제 압축 파일 기준 대략적인 다운로드 용량 표기 |
| `downloadUrl` | 직접 다운로드 URL. 모두 `packs/*.geojson.gz`를 가리키며, `null` 또는 생략 시 geoBoundaries ADM2 API를 사용합니다. |

`downloadUrl`이 있으면 응답이 gzip(`.gz` 또는 `0x1f 0x8b` 매직바이트)인 경우 그대로 검증·저장하고,
평문 GeoJSON이면 앱의 표준 형식으로 정규화해 gzip으로 저장합니다.
`downloadUrl`이 `null`이거나 비어 있으면 앱이 geoBoundaries ADM2 API에서 직접 받습니다.

### 대륙별 팩 수 (200개)

| 대륙 | 팩 수 |
| --- | --- |
| `asia` | 46 |
| `europe` | 46 |
| `americas` | 37 |
| `oceania` | 17 |
| `africa` | 54 |
