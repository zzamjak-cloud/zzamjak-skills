# cat_fx 0.4.0 — 2D 이펙트 프리셋·스프라이트 상태 효과

원본은 다른 애드온과 달리 **Godot_FX 레포**에 있다: `/Users/woody/dev/Godo_Project/Godot_FX` · `https://github.com/zzamjak-cloud/Godot_FX`

## 설치 조건

- Godot 4.7+, 다른 애드온 의존 없음. 태그가 없으므로 원본 레포의 `addons/cat_fx` 폴더를 프로젝트 `addons/`에 복사하고 `--import`를 한 번 실행한다.
- 사용자가 고를 때는 원본 레포에서 `tools/viewer.sh [이름]`을 안내한다. 뷰어의 「AI 요청문 복사」 결과에는 이름·원점·코드가 들어 있다.

## 최소 코드

```gdscript
CatFX.spawn(self, &"merge_burst", item.position)            # 끝나면 스스로 사라진다
CatFX.spawn(self, &"hit_spark", pos, 0.5, 120.0)            # 크기 0.5배, 색 120도 돌리기

var shield := CatFX.spawn(player, &"shield")                # 반복 이펙트
shield.stop()                                               # 사그라든 뒤 사라진다

await CatFX.warm_up(self, [&"merge_burst", &"coin_burst"])  # 로딩 화면: 첫 spawn 비용을 미리 치름
CatFX.quality = CatFX.Quality.LOW                           # 저사양: 굴절 생략, 입자 절반
CatFX.max_active = 40                                       # 동시 재생 상한(기본 0 = 제한 없음)
```

- `CatFX.spawn(parent, preset, position, scale, hue_shift) -> CatFXEffect`, `CatFX.create(preset)`(트리에 붙이지 않음), `CatFX.get_preset_names()`, `CatFX.preload_presets(names)`(파일만 읽음)
- `CatFXEffect`: `play()`, `stop()`, `finish()`(바로 끝냄), 신호 `finished`, `speed_scale`, `hue_shift`, `looping`, `autoplay`, `free_on_finish`. `speed_scale`은 바꾼 뒤 `play()`를 다시 불러야 입자까지 적용된다.
- `CatFXCatalog.get_label()`·`get_group()`·`get_usage()`·`get_anchor()`: 아래 표를 코드에서 읽는다.

## 스프라이트 상태 효과

`Sprite2D`·`AnimatedSprite2D`·`TextureRect`의 자식으로 `CatFXSprite`를 붙인다. 실행 중 부모의 `material`을 대신 쓴다.

```gdscript
var fx := CatFXSprite.new()
sprite.add_child(fx)
fx.flash()                                  # 피격
await fx.dissolve(0.7).finished             # 사라짐. 반대는 appear()
fx.shine()
fx.set_outline(Color.YELLOW, 3.0)           # 해제: clear_outline()
fx.set_status(CatFXSprite.Status.FROZEN)    # PETRIFIED·POISONED·BURNING·SHADOW, 해제: NONE
fx.set_wobble(3.0)
```

## 프리셋

### 타격

| 이름 | 한국어 | 쓰임 | 원점 | 반복 |
|---|---|---|---|---|
| `hit_spark` | 타격 불꽃 | 가벼운 공격 적중 | 가운데 |  |
| `hit_heavy` | 강타 | 무거운 공격 적중(화면 굴절 포함) | 가운데 |  |
| `critical_hit` | 치명타 | 크리티컬 적중 | 가운데 |  |
| `slash_arc` | 검기 | 칼 휘두르기 | 가운데 |  |
| `claw_slash` | 할퀴기 | 발톱 세 줄 공격 | 가운데 |  |
| `thrust_pierce` | 찌르기 | 창·레이피어 찌르기 | 왼쪽 끝(→로 뻗음) |  |
| `guard_block` | 막기 | 방패·가드로 공격을 막음 | 가운데 |  |
| `ground_slam` | 지면 강타 | 땅을 내리쳐 균열이 생김 | 발밑 |  |
| `muzzle_flash` | 총구 화염 | 총·대포 발사 | 왼쪽 끝(→로 뻗음) |  |
| `splat` | 점액 튐 | 슬라임·잉크·피 튐(색 돌리기로 변경) | 가운데 |  |
| `shield_break` | 보호막 깨짐 | 보호막·유리 파괴 | 가운데 |  |
| `speed_lines` | 집중선 | 강조·돌진 화면 연출 | 화면 가운데(1280x720) | 예 |

### 폭발·연기

| 이름 | 한국어 | 쓰임 | 원점 | 반복 |
|---|---|---|---|---|
| `explosion_fire` | 화염 폭발 | 폭탄·대형 폭발(화면 굴절 포함) | 가운데 |  |
| `explosion_toon` | 만화 폭발 | 가벼운 카툰 폭발 | 가운데 |  |
| `explosion_real` | 실사 폭발 | 사실적인 폭발(플립북, 화면 굴절 포함) | 가운데 |  |
| `smoke_real` | 실사 연기 | 사실적인 연기(플립북, 색 변경 가능) | 가운데 |  |
| `smoke_puff` | 연기 퐁 | 사라짐·작은 연기 | 가운데 |  |
| `dust_land` | 착지 먼지 | 점프 착지 | 발밑 |  |

### 마법·원소

| 이름 | 한국어 | 쓰임 | 원점 | 반복 |
|---|---|---|---|---|
| `magic_circle` | 마법진 | 마법 시전 | 가운데 |  |
| `lightning_strike` | 낙뢰 | 하늘에서 떨어지는 번개 | 발밑 |  |
| `chain_lightning` | 연쇄 번개 | 대상 사이를 잇는 번개 | 왼쪽 끝(→로 뻗음) | 예 |
| `ice_burst` | 얼음 폭발 | 빙결 공격 | 가운데 |  |
| `earth_spikes` | 바위 가시 | 땅에서 솟는 가시 | 발밑 |  |
| `water_splash` | 물 튀김 | 물에 빠짐·물 공격 | 발밑 |  |
| `tornado` | 회오리 | 바람 마법 | 발밑 | 예 |
| `poison_cloud` | 독구름 | 독 공격 | 가운데 |  |
| `dark_burst` | 암흑 폭발 | 빨아들인 뒤 터지는 어둠 | 가운데 |  |
| `holy_light` | 신성한 빛 | 축복·부활·신성 공격 | 발밑 |  |
| `black_hole` | 블랙홀 | 주변을 빨아들임 | 가운데 | 예 |
| `beam` | 광선 | 레이저 발사 | 왼쪽 끝(→로 뻗음) | 예 |
| `projectile_fireball` | 화염구 | 날아가는 불덩이 | 움직여야 꼬리 | 예 |
| `projectile_orb` | 마력구 | 날아가는 에너지 구 | 움직여야 꼬리 | 예 |
| `fire_loop` | 불 | 모닥불·횃불 | 발밑 | 예 |

### 보상·UI

| 이름 | 한국어 | 쓰임 | 원점 | 반복 |
|---|---|---|---|---|
| `merge_burst` | 머지 폭발 | 블록·아이템 합치기 | 가운데 |  |
| `level_up` | 레벨 업 | 레벨 상승 | 발밑 |  |
| `collect_sparkle` | 획득 반짝임 | 작은 아이템 줍기 | 가운데 |  |
| `coin_burst` | 코인 분출 | 돈 획득 | 가운데 |  |
| `gem_burst` | 보석 분출 | 유료 재화·보석 획득 | 가운데 |  |
| `chest_open` | 상자 열기 | 보물 상자·뽑기 개봉 | 발밑 |  |
| `confetti` | 색종이 | 축하 | 발밑 |  |
| `fireworks` | 불꽃놀이 | 대형 축하·스테이지 완료 | 가운데 |  |
| `hearts` | 하트 | 호감·좋아요 | 가운데 |  |
| `star_pop` | 별 획득 | 결과 화면 별 채우기 | 가운데 |  |
| `reward_rays` | 보상 빛살 | 보상 아이콘 뒤 빛살 | 가운데 | 예 |
| `rarity_glow` | 희귀 후광 | 희귀 아이템 뒤 후광 | 가운데 | 예 |
| `frame_glow` | 테두리 빛 | 카드·버튼 둘레를 도는 빛 | 가운데 | 예 |
| `tap_ripple` | 탭 물결 | 화면 터치 반응 | 가운데 |  |

### 이동·등장

| 이름 | 한국어 | 쓰임 | 원점 | 반복 |
|---|---|---|---|---|
| `dash` | 대시 | 오른쪽으로 돌진 | 가운데 |  |
| `teleport` | 순간이동 | 사라지거나 나타남 | 발밑 |  |
| `summon` | 소환 | 바닥 마법진에서 등장 | 발밑 |  |
| `portal` | 포털 | 차원문 | 가운데 | 예 |
| `run_dust` | 달리기 먼지 | 달리는 발밑(오른쪽 진행) | 발밑 | 예 |
| `trail_sparkle` | 반짝이 꼬리 | 날아가는 아이템·요정 | 움직여야 꼬리 | 예 |

### 상태

| 이름 | 한국어 | 쓰임 | 원점 | 반복 |
|---|---|---|---|---|
| `heal` | 회복 | 체력 회복 | 가운데 |  |
| `shield` | 보호막 | 무적·방어막 | 가운데 | 예 |
| `power_aura` | 파워 오라 | 강화 상태 | 발밑 | 예 |
| `buff_up` | 버프 | 능력치 상승 | 발밑 | 예 |
| `debuff_down` | 디버프 | 능력치 하락 | 발밑 | 예 |
| `charge_up` | 기 모으기 | 차지 공격 준비 | 가운데 | 예 |
| `shocked` | 감전 | 감전·마비 상태 | 가운데 | 예 |
| `stun_stars` | 기절 별 | 머리 위를 도는 별 | 가운데 | 예 |
| `sleep_zzz` | 수면 | 머리 위 Z | 가운데 | 예 |
| `target_marker` | 대상 표시 | 선택·조준·이동 지점 | 가운데 | 예 |

### 환경

| 이름 | 한국어 | 쓰임 | 원점 | 반복 |
|---|---|---|---|---|
| `rain` | 비 | 화면 전체 비 | 화면 가운데(1280x720) | 예 |
| `snow` | 눈 | 화면 전체 눈 | 화면 가운데(1280x720) | 예 |
| `petals` | 꽃잎 | 흩날리는 꽃잎 | 화면 가운데(1280x720) | 예 |
| `leaves` | 낙엽 | 흩날리는 잎 | 화면 가운데(1280x720) | 예 |
| `fireflies` | 반딧불 | 밤 배경의 빛 | 화면 가운데(1280x720) | 예 |
| `fire_real` | 실사 불 | 사실적인 모닥불·화재(플립북) | 발밑 | 예 |
| `chimney_smoke` | 굴뚝 연기 | 굴뚝·모닥불 연기 | 발밑 | 예 |

## 흔한 실수

- 3D 게임에는 이 애드온 대신 `cat_fx_3d`([cat_fx_3d.md](cat_fx_3d.md))를 쓴다.
- 원점이 「화면 가운데」인 것은 `CanvasLayer`에 넣고 화면 크기에 맞춰 `scale`을 정한다.
- 원점이 「왼쪽 끝」인 것은 노드를 회전시켜 방향을 정한다. `run_dust`는 오른쪽으로 달릴 때 기준이므로 반대면 `scale.x`를 음수로 둔다.
- 재생 중에 `scale`을 바꾸면 월드 좌표 입자(꼬리·날씨)는 따라오지 않는다. 크기는 `spawn`에서 정하거나 바꾼 뒤 `play()`를 부른다.
- 반복 이펙트를 `stop()` 없이 두면 계속 남는다.
- `hit_heavy`·`explosion_fire`·`explosion_real`은 화면을 복사해 굴절시킨다. 모바일에서 여러 개를 동시에 띄우지 않는다.
- 색만 다른 이펙트가 필요하면 새로 만들지 말고 `hue_shift`를 쓴다(예: `splat` -110 피, 130 잉크).
