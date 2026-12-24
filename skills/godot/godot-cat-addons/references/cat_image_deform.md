# cat_image_deform — 기준 버전 1.0.0

의존 없음(`cat_core` 불필요). 설치: `addons/cat_image_deform` 복사 → `--import`. 뷰포트 핀 편집을 쓸 때만 플러그인을 켠다.
전체 설명·원본(Unity ImageDeform)과의 차이: 원본 레포 `addons/cat_image_deform/README.md`. 예제: `demo/cat_image_deform/characters/*.tscn`("그림 1장 + 핀 + idle 애니메이션" 8종), `showcase/NN_*.tscn`.

투명 배경 그림 한 장을 핀으로 변형해 움직인다. 캐릭터 idle, 꼬리·날개·머리카락, 젤리 출렁임, UI 이미지 숨쉬기에 쓴다. 관절이 크게 꺾이는 동작(걷기·공격)에는 맞지 않는다(Skeleton2D 사용).

## 노드 구성

| class_name | 바탕 | 역할 |
|---|---|---|
| `CatSpriteDeformMesh` | `Sprite2D` | 2D 이미지. 텍스처·프레임·region·색은 Sprite2D 속성 그대로 |
| `CatImageDeformMesh` | `TextureRect` | UI 이미지. `stretch_mode`는 TILE만 미지원(변형 없이 그림) |
| `CatDeformPin` | `Node2D` | 핀. 위 노드의 **직접 자식** |
| `CatDeformMotionPreset` | `Resource` | 핀 하나의 반복 움직임. `presets/*.tres` 9개 제공 |

## 최소 코드

```gdscript
var cat := CatSpriteDeformMesh.new()
cat.texture = preload("res://cat.png")
add_child(cat)
cat.add_pin(Vector2(0, 180), 170.0)               # 고정 핀(발)
var head := cat.add_pin(Vector2(0, -90), 190.0)   # 위치 = 노드 로컬 px, 반경
var tween := create_tween().set_loops()
tween.tween_property(head, "position", head.rest_position + Vector2(14, 6), 1.0)
tween.tween_property(head, "position", head.rest_position, 1.0)
```

키 없이 움직이는 idle(가장 간단):

```gdscript
var tail := cat.add_pin(Vector2(170, -50), 88.0)
tail.motion_preset = preload("res://addons/cat_image_deform/presets/tail.tres")
tail.motion_delay = 0.2      # 한 주기 = 1. 핀마다 조금씩 다르게
tail.spring_enabled = true   # 노드가 움직이면 늦게 따라오며 출렁임
cat.motion_time = randf() * 10.0   # 같은 캐릭터가 여럿이면 동작을 어긋나게
```

씬 파일(.tscn)로 만들 때는 핀 노드에 `position`과 `rest_position`을 **같은 값**으로 저장하고, `AnimationPlayer`의 value 트랙 경로를 `<핀 이름>:position`으로 둔다. `RESET` 애니메이션에도 기본 위치를 넣는다.

## 속성·메서드

- `CatDeformPin`: `position`(애니메이션 대상), `rest_position`(기본 자세), `radius`(100, `add_pin` 기본은 짧은 변/3). `rotation`·`scale`은 반경 안의 그림을 돌리고 키운다.
- 핀 모션: `motion_preset`(null), `motion_strength`(1), `motion_delay`(0), `motion_mirror`(false, 양쪽 날개 중 하나에). 프리셋: breathe·nod·sway·tail·hair·wing·float·jelly·flag. 직접 만들 때 필드는 `offset`(반경 = 1), `rotation`(도), `scale`(늘어나는 비율), `period`(초).
- 핀 스프링: `spring_enabled`(false), `spring_frequency`(2.5Hz), `spring_damping`(0.3). 노드를 순간 이동시킨 뒤 `reset_springs()`.
- 모션과 스프링은 `position`을 바꾸지 않고 위에 더해진다. AnimationPlayer·Tween과 함께 쓸 수 있다.
- 변형 노드 공통: `subdivision_x`/`subdivision_y`(8, 2~32), `falloff_power`(2.0, 0.5~4), `deform_mode`(`CatPinDeformCore.Mode.SMOOTH` 기본 / `RIGID` = 모양 유지, 핀 2개 이상, 계산 약 5~9배), `fit_to_alpha`(true), `simplify_mesh`(false, 분할 16 이상·RIGID에서 켜면 정점이 60~80% 줄어든다. 핀 구성이 바뀔 때마다 40~140ms가 더 드니 실행 중에 핀을 꽂는 노드에는 켜지 않는다), `motion_playing`(true), `motion_speed`(1), `motion_time`(0).
- 메서드: `add_pin(at, radius = 0) -> CatDeformPin`, `add_corner_pins()`(TL, TR, BL, BR), `remove_pin(pin)`, `get_pins()`, `rebind_pins()`(현재 위치를 기본 자세로), `get_local_rect()`. 신호는 없다.
- 가중치 = `(1 - 거리/radius)^falloff_power`, 합이 1을 넘을 때만 정규화.

## 흔한 실수

- `rest_position`을 안 넣고 핀을 직접 만들면 (0,0)에서 끌려온 것으로 계산되어 그림이 찌그러진다. `add_pin()`을 쓰거나 `rebind_pins()`를 부른다.
- 고정 핀이 없으면 발까지 함께 끌려간다.
- `CatSpriteDeformMesh`의 원점은 그림 가운데, `CatImageDeformMesh`의 원점은 왼쪽 위다.
- `TextureRect` 크기를 바꿔도 핀은 따라가지 않는다. 크기 연출은 `scale`로 한다.
- 좌우 반전은 `flip_h`가 아니라 `scale.x = -1`(핀까지 함께 뒤집힌다).
- 핀을 반경의 절반 넘게 움직이면 그림이 접힌다. 반경을 키우거나 이동량을 줄이거나 `RIGID`를 쓴다.
- 꼬리를 흔들 때 얼굴·몸이 찌그러지면 꼬리 핀의 반경이 얼굴까지 닿는 것이다. 반경을 줄인다. 틈이 넓으면 분할을 늘리는 것도 된다(`fit_to_alpha`가 빈 칸을 기준으로 부위를 나눈다).
- 눈 깜빡임은 눈 감은 그림(같은 크기)으로 `texture`나 `frame`을 0.1초쯤 바꾼다. 핀은 유지된다. 눈 핀의 `scale.y`를 줄이는 방법은 반쯤 감은 눈까지만 된다.

## 비용

- 모션·스프링 핀은 화면 밖이나 숨긴 상태에서 계산을 쉰다. AnimationPlayer·Tween으로 움직이는 핀은 계속 계산한다.
- 가중치는 처음 그릴 때 계산한다(8×8 약 3ms, 32×32 약 40ms, M1 Pro). 같은 그림·같은 핀 구성끼리 공유한다.
- 100개(8×8, 핀 6개)가 모두 움직일 때 프레임 약 5ms(M1 Pro, Compatibility). 모바일은 측정하지 않았다. 8×8 이하, 핀 3~8개 권장.
