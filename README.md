# Computer Graphics & WebGL Rendering Lab

[![Deploy static content to GitHub Pages](https://github.com/YuYeh/ComputerGraphics/actions/workflows/deploy.yml/badge.svg)](https://github.com/YuYeh/ComputerGraphics/actions/workflows/deploy.yml)

本專案以 **Three.js / WebGL / GLSL** 實作 3D 渲染管線、自訂著色器、幾何碰撞偵測與空間互動體驗，並透過 GitHub Actions 自動部署至 GitHub Pages。

🔗 [**作品集首頁預覽 (GitHub Pages)**](https://yuyeh.github.io/ComputerGraphics/)

---

## 🚀 技術亮點 (Technical Highlights)

* **階層建模與物理模擬**：實作多關節階層模型（Tank）、重力拋物線彈道、`THREE.Clock` 時間驅動動畫，以及 PD 回授控制模擬燈光開關延遲。
* **碰撞偵測與多視角渲染**：實作區域座標系下的 Rectangle-Circle 解析碰撞判定、`setScissorTest` 雙視窗分割畫面與雙鏡頭即時切換。
* **自訂 GLSL 著色器**：實作 Gooch Shading (NPR)、Object / World / Eye 三種座標空間轉換，以及 Per-Vertex 與 Per-Pixel 著色對比。
* **光影與空間互動**：整合雙聚光燈 `PCFSoftShadowMap`、OBJ/MTL 模型自動 `unitize()` 正規化，以及 Raycaster 3D 物件拾取與生命週期管理。

---

## 📂 作品導覽 (Project Gallery)

| 作品與線上預覽 | 核心技術重點 | 互動操作 | 預覽 |
| :--- | :--- | :--- | :---: |
| [**Clock Animation**](https://yuyeh.github.io/ComputerGraphics/Clock.html) | `THREE.Clock` 時間動畫、動態 `RingGeometry` 扇形重繪、3 種時鐘模式 | 點擊上方按鈕切換開始/暫停與顯示模式 | ![Clock](gifs/Clock.gif) |
| [**Tank Battle**](https://yuyeh.github.io/ComputerGraphics/Tank.html) | 階層式建模、拋物線彈道（`Ball` 類別）、目標命中判定、雙鏡頭切換 | `WASD` 移動、`J/L` 砲塔、`I/K` 砲管、`Space` 發射、`Enter` 切視角 | ![Tank](gifs/Tank.gif) |
| [**Smart Car Drive**](https://yuyeh.github.io/ComputerGraphics/Car.html) | OBJ/MTL 載入與 `unitize()`、運動學驅動、Rectangle-Circle 碰撞、雙視窗分割 | 方向鍵 `↑ ↓ ← →` 駕駛與轉向 | ![Car](gifs/Car.gif) |
| [**Shadow Map Lighting**](https://yuyeh.github.io/ComputerGraphics/Shadowmap.html) | 雙聚光燈 `PCFSoftShadowMap`、OBJ 場景建模、Raycaster 拾取、PD 回授控制 | 點擊桌上遙控器按鈕切換房間主燈 / 檯燈 | ![Shadowmap](gifs/Shadowmap.gif) |
| [**Basic GLSL Example**](https://yuyeh.github.io/ComputerGraphics/BasicGLSLExample.html) | 自訂 Vertex / Fragment Shader、三座標系轉換、Per-Vertex/Pixel 對比、Gooch Shading | 上方下拉選單切換座標空間與著色模式 | ![BasicGLSL](gifs/BasicGLSL.gif) |
| [**GLSL In Teapot Class**](https://yuyeh.github.io/ComputerGraphics/GLSLInTeapotClass.html) | OOP `Teapot` 類別封裝獨立 `ShaderMaterial`、Raycaster 生成與淡出回收 | 點擊地板生成茶壺；點擊茶壺暫停/繼續旋轉 | ![GLSLInTeapotClass](gifs/GLSLInTeapotClass.gif) |

---

## 📈 未來優化方向 (Future Roadmap)

- [x] **CI/CD 與介面現代化**：導入 GitHub Actions 自動部署、響應式 CSS Grid 首頁、ES6+ 語法與預覽 GIF 壓縮。
- [ ] **架構與版本統一**：統一 Three.js 版本，並將核心邏輯從 HTML 抽離封裝為 ES Modules (ESM)。
- [ ] **渲染效能優化**：導入 `InstancedMesh` 減少重複物件的渲染開銷 (Draw Calls)。
- [ ] **模型資源最佳化**：將高容量 OBJ 模型（如 `stay.obj`）轉換為壓縮後的 `.glb` 格式以提升載入速度。

---

## 📬 聯絡資訊

* **GitHub**：[YuYeh](https://github.com/YuYeh)
* **Email**：[kevinyytsai12@gmail.com](mailto:kevinyytsai12@gmail.com)
