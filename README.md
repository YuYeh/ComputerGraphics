# Computer Graphics with Three.js

[![Deploy to GitHub Pages](https://github.com/YuYeh/ComputerGraphics/actions/workflows/deploy.yml/badge.svg)](https://github.com/YuYeh/ComputerGraphics/actions/workflows/deploy.yml)

以 **Three.js / WebGL / GLSL** 開發的 3D 電腦圖學與互動著色器作品，涵蓋階層建模、拋物線物理、幾何碰撞偵測、雙視窗渲染、即時光影互動與自訂 Shader。

[線上展示（GitHub Pages）](https://yuyeh.github.io/ComputerGraphics/)

---

## 技術重點

* **階層建模與物理模擬**：建立多關節坦克模型（車身、砲塔、砲管），實作重力拋物線彈道（`Ball` 類別）、`THREE.Clock` 時間驅動動畫，以及 PD 回授控制模擬燈光開關延遲。
* **模型載入、碰撞偵測與雙視窗**：以 `MTLLoader` / `OBJLoader` 載入並正規化外部模型（`unitize()`），在區域座標系下實作 Rectangle-Circle 碰撞判定，並透過 `setScissorTest` 呈現俯視與第三人稱雙視窗畫面。
* **光影場景與空間互動**：整合雙聚光燈軟陰影（`PCFSoftShadowMap`）、以程式化幾何與外部 OBJ 模型建構書房場景，並以 `Raycaster` 實作 3D 遙控器按鈕拾取與物件動態生成。
* **自訂 GLSL 著色器**：撰寫 Vertex / Fragment Shader 比較 Object / World / Eye 三種座標空間與 Per-Vertex / Per-Pixel 著色差異，並實作 Gooch Shading（NPR）與茶壺類別的透明度淡出生命週期。

---

## 作品列表

| 作品與連結 | 核心技術 | 操作方式 | 預覽 |
| :--- | :--- | :--- | :---: |
| [**Clock Animation**](https://yuyeh.github.io/ComputerGraphics/Clock.html) | `THREE.Clock` 計時動畫、動態 `RingGeometry` 扇形重繪、三種時鐘模式 | 上方按鈕切換開始/暫停與顯示模式（Quartz / Sector / Clock + Sector） | <img src="gifs/Clock.gif" width="220" alt="Clock Animation"> |
| [**Tank Battle**](https://yuyeh.github.io/ComputerGraphics/Tank.html) | 階層式坦克建模、重力拋物線砲彈、靶位命中判定、雙鏡頭切換 | `WASD` 移動、`J`/`L` 轉砲塔、`I`/`K` 調仰角、`Space` 發射、`Enter` 切視角 | <img src="gifs/Tank.gif" width="220" alt="Tank Battle"> |
| [**Smart Car Drive**](https://yuyeh.github.io/ComputerGraphics/Car.html) | OBJ/MTL 模型載入與 `unitize()`、運動學轉向、Rectangle-Circle 碰撞、左右分割雙視窗 | 方向鍵 `↑`/`↓`/`←`/`→` 控制加減速與轉向 | <img src="gifs/Car.gif" width="220" alt="Smart Car Drive"> |
| [**Shadow Map Lighting**](https://yuyeh.github.io/ComputerGraphics/Shadowmap.html) | 雙聚光燈 `PCFSoftShadowMap`、OBJ 書房場景、Raycaster 拾取、PD 回授控制 | 點擊桌上遙控器按鈕切換房間主燈（青色）與檯燈（洋紅） | <img src="gifs/Shadowmap.gif" width="220" alt="Shadow Map Lighting"> |
| [**Basic GLSL Example**](https://yuyeh.github.io/ComputerGraphics/BasicGLSLExample.html) | 自訂 Vertex / Fragment Shader、三座標系轉換、Per-Vertex/Pixel 對比、Gooch Shading | 上方下拉選單即時切換座標系、著色方式與 Gooch 茶壺模式 | <img src="gifs/BasicGLSL.gif" width="220" alt="Basic GLSL Example"> |
| [**GLSL In Teapot Class**](https://yuyeh.github.io/ComputerGraphics/GLSLInTeapotClass.html) | OOP `Teapot` 類別封裝獨立 `ShaderMaterial`、Raycaster 點擊生成與淡出回收 | 點擊地板生成新茶壺；點擊茶壺暫停/繼續旋轉與生命週期 | <img src="gifs/GLSLInTeapotClass.gif" width="220" alt="GLSL In Teapot Class"> |

---

## Roadmap

- [x] 導入 GitHub Actions 自動部署至 GitHub Pages
- [x] 壓縮預覽 GIF 至 5 MB 以內，改善載入速度
- [x] 重構作品集首頁卡片版面並為各互動子頁加上返回首頁導覽與操作提示
- [x] 統一各作品至 Three.js `r128`，並修復 API 相容性問題
- [ ] 將核心邏輯從 HTML 抽離封裝為 ES Modules
- [ ] 將大型 OBJ 模型（如 `resources/stay.obj`）轉為壓縮 `.glb` 以提升載入速度
- [ ] 導入 `InstancedMesh` 減少重複物件（如動態生成茶壺）的 Draw Calls

---

## 聯絡方式

* **GitHub**：[YuYeh](https://github.com/YuYeh)
* **Email**：[kevinyytsai12@gmail.com](mailto:kevinyytsai12@gmail.com)
