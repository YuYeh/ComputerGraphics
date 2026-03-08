# Computer Graphics & WebGL Rendering Lab

本專案專注於 **3D 渲染管線**、**底層 Shader 演算法** 與 **幾何碰撞偵測** 的實踐與探索。

🔗 [**作品集預覽 (GitHub Pages)** ](https://yuyeh.github.io/ComputerGraphics/index.html)

---

## 🚀 技術亮點 (Technical Highlights)

* **物理與幾何演算法**: 實作階層式建模 (Hierarchical Modeling) 與 Rectangle-Circle 碰撞判定。
* **著色器開發**: 實作 Gooch Shading (NPR) 與三種座標系（Object/World/Eye）的轉換運算。
* **空間互動**: 應用 Raycaster 進行 3D 空間拾取與動態物件生命週期管理。

---

## 📂 作品導覽 (Project Gallery)

| 技術專題 | 包含項目與技術重點 | 預覽 |
| :--- | :--- | :--- |
| **物理建模與動力學** | **Tank Battle / Clock**: 階層建模、Time-based 動畫、彈道運動計算 | ![Tank](gifs/tank.gif) |
| **運動學與碰撞偵測** | **Smart Car**: Kinematic Drive (運動學驅動)、幾何碰撞演算法 | ![Car](gifs/car.gif) |
| **進階著色器實作** | **GLSL Exploration**: 自定義 Shader、座標空間變換、Per-vertex/pixel 運算對比 | ![GLSL](gifs/BasicGLSL.gif) |
| **互動光影與 OOP** | **Shadow Map / Dynamic Teapots**: 陰影映射、Raycaster 互動、物件生命週期管理 | ![Shadow](gifs/Shadowmap.gif) |

---

## 📈 未來優化方向 (Future Roadmap)

為了持續提升專案品質，預計規劃以下技術改進：
- [ ] **架構現代化**: 計畫將核心邏輯從 HTML 抽離並封裝為 ES Modules (ESM)，提升程式碼複用性與可維護性。
- [ ] **渲染效能優化**: 計畫導入 `InstancedMesh` 減少重複物件的渲染開銷 (Draw Calls)。
- [ ] **資源管理優化**: 優化 3D 模型加載流程，將 OBJ 轉換為壓縮後的 `.glb` 格式以提升載入速度。

---

## 📬 聯絡資訊
* **GitHub**: [YuYeh](https://github.com/YuYeh)
* **Email**: [kevinyytsai12@gmail.com](mailto:kevinyytsai12@gmail.com)