# coffeetrip-config

CoffeeTrip 앱이 **런타임에 불러오는 공개 설정**입니다. 여기 파일을 수정하면 앱 재빌드 없이 **다음 앱 실행 시 반영**됩니다.

- `franchise_exclude.json` — 추천에서 제외할 프랜차이즈/비커피 브랜드(`excludeBrands`) + 보존 스페셜티(`keepSpecialty`).
  - 현황판 '🚫 프랜차이즈 제외' 탭에서 편집 → 이 파일에 반영(웹에서 직접 수정 또는 내보낸 내용 붙여넣기).
  - raw: https://raw.githubusercontent.com/bonoyoon/coffeetrip-config/main/franchise_exclude.json

- `search_cafes.json` — **장소 검색(지역·역 이름) 결과에 나와도 되는 카페 목록** (매일 자동 갱신, 크롤러 `place_search.py`).
  - 커피트립 기준(로스터리·스페셜티·브루잉) 통과 · 프랜차이즈 아님 · 좌표 있는 카페만. 키 = 서버 `ckey` 형식(`카페명공백제거|시군구`).
  - 값: `n` 이름 · `g` 등급(A 로스터리 / B 스페셜티·브루잉) · `q` 품질점수 · `lat`/`lng` · `addr` · `why` 근거.
  - 추천 규칙(`rule`): 기준점 = 검색한 장소 좌표 → 반경 1.5km(5곳 미만이면 3km → 5km) → 점수 `(A면 3) + q − 2×거리km` 높은 순.
  - raw: https://raw.githubusercontent.com/bonoyoon/coffeetrip-config/main/search_cafes.json
