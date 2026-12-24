# cat_fx_3d 0.1.0 — 3D 이펙트 프리셋

원본은 **Godot_FX 레포**에 있다: `/Users/woody/dev/Godo_Project/Godot_FX` · `https://github.com/zzamjak-cloud/Godot_FX`

## 설치 조건

- Godot 4.7+, 의존 없음(`cat_fx` 불필요). `addons/cat_fx_3d` 폴더를 프로젝트 `addons/`에 복사하고 `--import`를 한 번 실행한다.
- 사용자가 고를 때는 원본 레포에서 `tools/viewer.sh <이름>_3d`를 안내한다.

## 최소 코드

```gdscript
CatFX3D.spawn(self, &"merge_burst", item.position)          # 끝나면 스스로 사라진다
CatFX3D.spawn(self, &"level_up", pos, 0.5, 120.0)           # 크기 0.5배, 색 120도 돌리기
var shield := CatFX3D.spawn(player, &"shield", Vector3.UP)  # 반복 이펙트
shield.stop()

await CatFX3D.warm_up(self, [&"merge_burst"])               # 로딩 화면: 첫 spawn 비용을 미리 치름
CatFX3D.quality = CatFX3D.Quality.LOW                       # 저사양: 입자 절반
CatFX3D.max_active = 40                                     # 동시 재생 상한(기본 0 = 제한 없음)
```

- `CatFXEffect3D`: `play()`, `stop()`, `finish()`, 신호 `finished`, `speed_scale`, `hue_shift`, `looping`.

## 프리셋

| 이름 | 한국어 | 쓰임 | 원점 | 반복 |
|---|---|---|---|---|
| `hit_spark` | 타격 불꽃 | 가벼운 공격 적중 | 가운데 |  |
| `hit_heavy` | 강타 | 무거운 공격 적중 | 가운데 |  |
| `slash_arc` | 검기 | 칼 휘두르기(-Z가 앞) | 가운데 |  |
| `ground_slam` | 지면 강타 | 땅을 내리쳐 균열이 생김 | 바닥 |  |
| `explosion_fire` | 화염 폭발 | 폭탄·대형 폭발 | 가운데 |  |
| `explosion_toon` | 만화 폭발 | 가벼운 카툰 폭발 | 가운데 |  |
| `explosion_real` | 실사 폭발 | 사실적인 폭발(플립북) | 가운데 |  |
| `smoke_real` | 실사 연기 | 사실적인 연기(플립북) | 가운데 |  |
| `smoke_puff` | 연기 퐁 | 사라짐·작은 연기 | 가운데 |  |
| `dust_land` | 착지 먼지 | 점프 착지·건물 배치 | 바닥 |  |
| `summon` | 소환 | 마법진에서 나타남 | 바닥 |  |
| `lightning_strike` | 낙뢰 | 하늘에서 떨어지는 번개 | 바닥 |  |
| `earth_spikes` | 바위 가시 | 땅에서 솟는 가시 | 바닥 |  |
| `tornado` | 회오리 | 바람 마법 | 바닥 | 예 |
| `merge_burst` | 머지 성공 | 합치기 성공 | 가운데 |  |
| `level_up` | 레벨 업 | 성장·강화·건물 완성 | 바닥 |  |
| `coin_burst` | 코인 분출 | 재화 획득 | 가운데 |  |
| `collect_sparkle` | 획득 반짝임 | 아이템 줍기 | 가운데 |  |
| `shield` | 보호막 | 방어·무적 | 가운데 | 예 |
| `heal` | 회복 | 체력 회복 | 바닥 |  |
| `fire_loop` | 불 | 모닥불·횃불 | 바닥 | 예 |
| `fire_real` | 실사 불 | 사실적인 모닥불·화재(플립북) | 바닥 | 예 |
| `target_marker` | 목표 표시 | 지면 조준·선택 | 바닥 | 예 |

## 흔한 실수

- 크기 1.0은 키 2m 캐릭터 기준이다. 블록 하나가 1m인 게임은 0.4~0.6부터 맞춘다.
- 원점이 「바닥」인 것은 바닥 높이에, 「가운데」인 것은 대상의 몸 가운데 높이에 둔다.
- `slash_arc`는 -Z가 앞이다. 노드를 돌려 방향을 맞춘다.
- 재생 중에 `scale`을 바꾸지 않는다. 크기는 `spawn`에서 정한다.
- 휴대폰 성능은 아직 재지 않았다. 여러 개를 겹쳐 띄우면 기기에서 확인한다.
