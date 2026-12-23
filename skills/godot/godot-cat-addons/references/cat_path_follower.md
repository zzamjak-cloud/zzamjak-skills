# cat_path_follower — 기준 버전 1.1.0

의존 없음(`cat_core` 불필요). 설치: `addons/cat_path_follower` 복사 → `--import`. 인스펙터 경로 도구 버튼을 쓰려면 플러그인을 켠다(런타임에는 불필요).
전체 설명·원본(Unity PathFollower)과의 차이: 원본 레포 `addons/cat_path_follower/README.md`. 예제 씬: `demo/cat_path_follower/`(`path_demo_2d.tscn`, `path_demo_3d.tscn`, `showcase/NN_*.tscn`).

노드를 베지어 경로로 움직이고, 경로를 따라 흐르는 타일 띠를 그린다. 2D·UI는 `…2D`, 3D는 `…3D` 노드를 쓴다. 메서드 이름은 같다. 아래 설명은 2D 기준이고 3D의 차이는 「3D 노드」 절에 있다.

## 노드 구성

| class_name | 역할 |
|---|---|
| `CatPathFollower2D` (extends `Path2D`) | 경로 + 이동. 자신은 고정되고 `target`과 에이전트를 움직인다 |
| `CatPathRibbon2D` (extends `Node2D`) | `CatPathFollower2D`의 **자식**. 텍스처를 이어 붙인 띠 |
| `CatPathSnapshot2D` (Resource) | `snapshot_name`, `curve`, `is_loop` |
| `CatPathFollower3D` (extends `Path3D`) / `CatPathRibbon3D` (extends `MeshInstance3D`) / `CatPathSnapshot3D` | 3D 짝 |

## 최소 코드

```gdscript
var path := CatPathFollower2D.new()
path.position = Vector2(640, 360)
add_child(path)
path.set_circle(200.0)              # 또는 add_point(전역 좌표) 여러 번 → relax_path()
path.target = $Player               # Node2D 또는 Control(중심이 경로 위). 경로의 자식이 아니어도 된다
path.duration = 3.0
path.follow_rotation = true         # play_on_ready = true라 자동으로 움직인다

# 컨베이어 벨트: 물건이 벨트와 같은 속도로 움직인다
var belt := CatPathRibbon2D.new()
belt.texture = preload("res://belt.png")
path.add_child(belt)
path.add_agent(box)
```

## CatPathFollower2D

속성: `is_loop`(false), `target`, `duration`(5.0초), `speed`(0 = duration 사용, 0보다 크면 px/s·m/s), `markers`(`Dictionary[StringName, float]`, 이름: 길이 비율 0~1), `movement_curve`(`Curve`, null = 등속), `start_offset`(0~1), `follow_rotation`(false, 에이전트 포함), `loop_type`(`LoopType.NONE`/`RESTART`/`YOYO`, 기본 RESTART), `play_on_ready`(true), `snapshots`, `morphing_duration`(0.5초).
읽기 전용: `progress`, `is_playing`, `is_morphing`, `point_count`, `agent_count`, `current_snapshot_index`.
신호: `completed`(NONE에서 끝 도달), `looped`(한 바퀴 또는 방향 전환), `path_changed`, `marker_reached(marker_name, node)`(target·에이전트가 `markers` 지점을 지날 때).

| 분류 | 메서드 |
|---|---|
| 이동 | `play()`, `pause()`, `stop()`, `set_progress(t)`, `advance(dt)`, `get_lap_time()` |
| 이벤트 지점 | `set_marker(name, 0~1)`, `remove_marker(name)` |
| 에이전트 | `add_agent(node, start = 0)`(다시 부르면 다시 시작), `add_agents(nodes, spacing = 0)`(한 줄 배치, 첫 노드가 맨 앞, spacing은 거리, 0 = 고르게), `remove_agent(node)`, `clear_agents()`, `get_agent_progress(node)` |
| 모양 | `set_circle(radius, segments = 4)`, `set_polygon(sides, radius, angle_degrees = 0, corner_roundness = 0)`, `set_star(points, outer, inner, angle_degrees = 0)` — 중심은 노드 원점, `is_loop`를 켠다 |
| 도구 | `expand_path(px)`, `rotate_path(deg, indices = [])`, `scale_path(factor, indices = [])`, `relax_path()`, `relax_point(i)` |
| 정점 | `add_point(전역)`, `insert_point(i, 전역)`, `set_point_position(i, 전역)`, `set_point_handles(i, in, out)`(상대), `remove_point(i)`, `clear_points()`, `set_points(curve)` |
| 조회 | `get_point_at(t)`, `get_direction_at(t)`(전역, t = 길이 비율), `get_path_length()`, `get_point_global_position(i)`, `sample_polyline(interval)` |
| 스냅샷 | `save_as_snapshot(name)`, `switch_to_snapshot(i, time = morphing_duration)`, `overwrite_snapshot(i)`, `remove_snapshot(i)`, `get_snapshot(i)` |

## CatPathRibbon2D

`texture`(가로 = 진행 방향, `AtlasTexture` 가능), `width`(px, 0 = 텍스처 높이), `tile_length`(px, 0 = 비율 유지), `flip_x`/`flip_y`, `sample_interval`(10px), `enable_scroll`(true), `invert_scroll`(false). 색은 `modulate`. 읽기 전용 `effective_tile_length`.
스크롤은 **닫힌 경로에서만**, 부모의 `duration` 또는 `speed`와 같은 속도로 진행 방향으로 흐른다. 그림 위쪽은 진행 방향의 왼쪽(모양 생성 경로에서는 바깥쪽).

## 3D 노드

```gdscript
var path := CatPathFollower3D.new()
add_child(path)
path.set_circle(4.0)                # 바닥(XZ), 단위 m
path.target = $Player3D
path.follow_rotation = true         # 경사와 tilt까지 따른다
path.keep_upright = true            # 캐릭터처럼 세운 채 좌우로만 돌릴 때
path.use_model_front = true         # 모델 앞이 +Z일 때(기본은 -Z가 앞)
```

- `target`과 에이전트는 `Node3D`. `is_loop`는 `curve.closed`와 같은 값이다.
- 추가: `set_point_tilt(i, deg)`, `get_up_at(t)`, `rotate_path(deg, indices = [], axis = Vector3.UP)`.
- 모양은 위에서 볼 때 시계 방향으로 진행한다. 원은 +X, 다각형·별은 -Z에서 시작. `rotate_path` 양수는 위에서 볼 때 **반시계**(2D와 반대)라서 원의 시작점을 별에 맞추려면 `rotate_path(90)`.
- `CatPathRibbon3D`: `texture`(`AtlasTexture` 불가), `base_material`(복제해서 씀), `width`(1m), `tile_length`(0 = 비율), `sample_interval`(0.25m), `flip_x`/`flip_y`, `enable_scroll`, `invert_scroll`. 두께 없는 면이고 조명·그림자를 받는다. `mesh`는 자동 생성이므로 직접 넣지 않는다.

## 흔한 실수

- `CatPathFollower2D`를 움직일 노드의 자식으로 두면 경로가 대상과 함께 움직인다. 형제나 부모로 두고 `target`으로 지정한다.
- `add_point()`만 하면 꺾은선이다. 곡선은 `relax_path()`로 만든다.
- 모핑이 안 되고 바로 바뀐다 → 두 스냅샷의 정점 수가 다르다. `set_star(5, …)`는 정점 10개이므로 `set_circle(r, 10)`으로 맞춘다. 시작점도 다르면(원은 오른쪽, 별은 위) `rotate_path(-90)`으로 맞춘다.
- 모핑 중에 정점을 편집하면 모핑이 취소된다.
- 다른 노드의 경로를 가져올 때 `b.curve = a.curve`로 넣으면 곡선을 공유한다. `b.set_points(a.curve)`를 쓴다(씬 인스턴스끼리는 자동으로 분리된다).
- 여러 노드를 간격을 두고 놓으려고 `advance()`를 반복하지 않는다. `add_agents()`를 쓴다. 자식이 모두 `CanvasItem`(3D는 `Node3D`)이면 `get_children()` 결과도 그대로 넘길 수 있다.
- 열린 경로·`YOYO`에서 `spacing`을 주면 뒤쪽 노드는 출발점에 겹쳐서 기다린다.
- `NONE`으로 끝난 뒤 다시 재생하려면 `stop()` 다음에 `play()`를 부른다.
- `pause()`는 에이전트와 리본 스크롤을 멈추지 않는다. 리본은 `enable_scroll = false`로 멈춘다.
- 2D의 닫힌 경로는 Path2D 편집기의 "곡선 닫기" 대신 `is_loop`를 켠다.
- 2D 리본의 `material`을 바꾸면 스크롤이 동작하지 않는다.
- 2D에 Unity 값을 옮길 때 1유닛 = 100px, y와 회전 부호는 반대다.
