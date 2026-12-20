# cat_uv_pattern_flow — 기준 버전 1.1.0

의존 없음(`cat_core` 불필요). 설치: `addons/cat_uv_pattern_flow` 복사 → `--import`.
전체 설명·원본(Unity UVPatternFlow)과의 차이: 원본 레포 `addons/cat_uv_pattern_flow/README.md`. 예제 씬: `demo/cat_uv_pattern_flow/`(`pattern_demo.tscn`, `showcase/NN_*.tscn`).

2D 텍스처 무늬를 흘리고 돌리는 노드. 흐르는 배경, 무한 스크롤 무늬, 버튼·카드 안쪽 무늬, 아이콘 벽지, 무늬 모양 화면 전환에 쓴다. 3D 메쉬에는 쓸 수 없다.

## 노드 구성

`TextureRect` 또는 `Sprite2D`의 **자식**으로 붙인다(부모 하나에 하나만). 무늬 텍스처는 부모의 `texture`에 넣는다.

| class_name | 역할 |
|---|---|
| `CatUVPatternFlow` | 무늬 스크롤·타일링·회전 |
| `CatUVSheetGridFlow` | 스프라이트 시트를 셀로 깔고 셀마다 무작위 프레임 교체 + 스크롤 |
| `CatUVPatternTransition` | 무늬 모양으로 화면을 덮고 걷는 전환 |
| `CatUVEffectBase`, `CatUVFlowBase` | 추상 베이스(직접 쓰지 않음) |

## 최소 코드

```gdscript
var rect := TextureRect.new()
rect.texture = preload("res://pattern.png")
rect.expand_mode = TextureRect.EXPAND_IGNORE_SIZE   # stretch_mode는 기본값 SCALE 유지
rect.size = Vector2(1280, 720)
add_child(rect)

var flow := CatUVPatternFlow.new()
flow.uv_rect = Rect2(Vector2.ZERO, rect.size / rect.texture.get_size())   # 무늬 원래 크기로 반복
flow.scroll_speed = Vector2(0.2, 0.0)
rect.add_child(flow)                                # 자동 재생

# 아이콘 벽지: 부모 texture = 3x3 시트
var grid := CatUVSheetGridFlow.new()
grid.sheet_tiles = Vector2i(3, 3)
grid.grid_count = Vector2(16, 9)                    # 영역 비율과 맞추면 셀이 정사각형
sheet_rect.add_child(grid)
```

## 공통(흐름 노드 둘)

`play_on_ready`(true, 트리에 들어올 때마다 처음부터 재생), `play()`, `pause()`(위치 유지), `stop()`(처음으로), `advance(dt)`, 읽기 전용 `is_playing`. 신호는 없다. 에디터에서는 인스펙터의 미리보기 재생/정지 버튼을 쓴다.

## CatUVPatternFlow

| 속성 | 기본 | 설명 |
|---|---|---|
| `scroll_speed` | (0.1, 0) | 초당 UV 이동량. **양수면 무늬가 왼쪽(x)·위쪽(y)으로** 흐른다 |
| `uv_rect` | (0,0,1,1) | size = 타일링 수, position = 기본 오프셋 |
| `rotation` / `rotation_speed` | 0 / 0 | 도, 도/초. 양수 = 시계 방향 |
| `aspect_compensation` | true | 직사각형 영역에서 회전할 때 찌그러짐 보정 |

메서드: `set_offset(Vector2)`, `reset_offset()`(재생 상태 유지). 순서는 왜곡 → 회전 → 타일링 → 오프셋이고 스크롤은 회전된 축을 따른다.

1.1.0부터:

| 속성 | 기본 | 설명 |
|---|---|---|
| `color_mode` | `ColorMode.TEXTURE` | `GRADIENT` = 텍스처는 모양으로만 쓰고 그라데이션 배경까지 불투명하게 그린다(흰 무늬/투명 배경 또는 흑백 불투명 무늬) |
| `gradient_start` / `gradient_end` / `gradient_angle` | 파랑 / 보라 / 90 | 0 = 왼쪽→오른쪽, 90 = 위→아래 |
| `pattern_shade` | 0.25 | 무늬를 바탕보다 밝게(+)·어둡게(-), -1~1 |
| `wave_amplitude` / `wave_length` / `wave_speed` | 0 / 240 / 0.5 | 물결 폭(px, 0 = 끔) / 길이(px) / 초당 횟수 |
| `twirl` | 0 | 가운데를 비트는 각도(도). 150 이하 권장 |
| `tile_gap` | (0,0) | 무늬 한 장 대비 간격, 투명. 가장자리에서 이어지는 무늬에는 쓰지 않는다(잘려 보임) |
| `camera_follow` | (0,0) | `Camera2D` 패럴랙스. `CanvasLayer`의 화면 고정 배경에 쓴다. 0 = 고정, 1 = 월드 속도. 재생 중에만, 확대율은 무시 |

## CatUVPatternTransition (1.1.0부터)

화면 전체 크기 `TextureRect`(정사각형 그림, `mouse_filter = IGNORE`)의 자식. 텍스처 **알파**만 모양으로 쓴다. 자동 재생하지 않으며, 걷힌 동안에는 부모를 그리지 않는다(`visible`은 true 그대로).

```gdscript
# 씬이 바뀌어도 남는 오토로드 CanvasLayer에 둔다
transition.play_in()
await transition.covered
get_tree().change_scene_to_file(path)
await get_tree().scene_changed
transition.play_out()               # 끝나면 uncovered
```

속성: `color`, `cell_size`(120px), `max_scale`(3.0, 별처럼 파인 모양은 3.5 이상), `duration`(0.6초), `order`(`Order.SWEEP`/`Order.CENTER`), `sweep_angle`(0 = 왼쪽→오른쪽), `spread`(0.5, 0 = 동시에). 메서드: `set_covered(bool)`(재생 없이 상태만). 일시정지 중 전환하려면 `process_mode = ALWAYS`.

## CatUVSheetGridFlow

| 속성 | 기본 | 설명 |
|---|---|---|
| `sheet_tiles` | (3,3) | 시트 분할 수(Vector2i) |
| `grid_count` | (4,4) | 영역 안 셀 수(소수 가능) |
| `cell_gap` | (0.1,0.1) | 셀 대비 간격 0~0.9, 투명 |
| `scroll_speed` | (0.5,0) | 초당 셀 수. 양수 = 왼쪽·위쪽 |
| `switch_duration` | 0.5 | 프레임 교체 주기(초, 최소 0.05) |
| `frame_inset` | 0.005 | 옆 프레임 번짐 방지(0~0.05) |

## 대상·마스크

- `AtlasTexture`, `Sprite2D`의 `region_rect`·`hframes`/`vframes` 영역 안에서만 반복한다. `texture_repeat`는 필요 없다.
- `clip_children`(둥근 패널 등), `clip_contents`, `modulate`, `flip_h/v`가 그대로 적용된다.
- Forward+와 Compatibility 렌더러에서 확인했다.

## 흔한 실수

- 무늬가 한 장으로 늘어나 보인다 → `uv_rect.size` 기본이 1×1이다. `영역 크기 / 텍스처 크기`로 지정한다.
- `TextureRect.stretch_mode`가 `Scale`이 아니면 영역이 일부만 채워진다(노드 경고 표시).
- 노드가 붙어 있는 동안 부모의 원래 `material`은 그려지지 않는다. 이때 부모 `material`을 바꾸면 효과가 풀린다. 부모 `material` 속성은 바뀌지 않으므로 `material == null`이어도 정상이다.
- `ColorRect`·`Panel`·`NinePatchRect`·`TextureButton`에는 붙일 수 없다. 자식 `TextureRect`를 두고 거기에 붙인다.
- 작게 줄인 텍스처가 깜빡이면 임포트에서 밉맵을 켜고 `texture_filter`를 Linear Mipmap으로 둔다.
- Unity 값을 옮길 때 `scroll_speed.y`·`rotation`·`rotation_speed` 부호를 바꾸고, `uv_rect.position.y`는 `1 - 높이 - y`로 바꾼다.
