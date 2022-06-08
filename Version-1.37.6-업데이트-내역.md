## 2025/6/8

### 1. 포인트 클라우드 실시간 높이 조절 기능 구현
 * 초기 레이어 설정 시 JSLayer.setTileAltitudeOffset으로 설정된 값으로 포인트 클라우드 고도 설정
 * 실시간 렌더링 반영 형태로 변경
 * 드론 레이어와 동일한 높이 변경 기능으로 제공

<details markdown="1">
<summary>상세보기</summary>

```js
let layerList = new Module.JSLayerList(false);
let layer = layerList.nameAtLayer("레이어 명칭");

// 변경 전
layer.setTileAltitudeOffset("높이값");

// 변경 후 (실시간 반영)
layer.altitude_offset = layer.altitude_offset + 5;
```
</details>

### 2. Tile LOD Object 랜더링 모듈 수정
 * 랜더링 시 불필요한 연산 수정
---