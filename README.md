# tesla-apviz-models-ty（老款 Model Y / Intel MCU2 适配）

基于 [Zhangtaiy/tesla-apviz-models-ty](https://github.com/Zhangtaiy/tesla-apviz-models-ty) 转换的三个自车模型，
按老款 Model Y（Intel Atom MCU2）的 `Ego/Y/Model_Y_High.tscn` + `Model_Y.gd` 适配：

- Cybertruck 金属A档（`cybertruck`，1.4-y-old）
- Toyota AE86 Trueno (Initial D)（`ae86`，1.6-y-old）
- Harrier GR7 鹞式战斗机（`harrier-gr7`，1.8-y-old）

## 适配内容

- 自车场景 `Ego/3/Model_3.tscn` → `Ego/Y/Model_Y_High.tscn`；
- 根脚本 `Model_3.gd` → `Model_Y.gd`；
- `local_dir` → `Ego/Y`，`wheel_type` → `5`；
- 补老款 Y 根属性：`max_skin_alpha`、`charge_cap_right_*`、`brake_lights_trunk_global_path`；
- 添加三个隐藏占位节点（`Charge_Cap_Right`、`Charge_Cap_Right_GLOBAL`、`Brake_Lights_Center_GLOBAL`）；
- `wheel_model_path_override` 指向各模型自带的 `Ego/Wheels/Wheel_Pinwheel.tscn`（不依赖车上的轮毂配置）；
- `requires.cars = ["MODEL_Y"]`，`base_sha256 = de19bdb307f9d75a5684745602d7da0356d2a789592e6d827d0462460f74bcce`。

## 来源与致谢

- 适配基础仓库：[Zhangtaiy/tesla-apviz-models-ty](https://github.com/Zhangtaiy/tesla-apviz-models-ty)（上游 README 标注三个模型均**未上车验证**）；
- Toyota AE86 Trueno (Initial D)：Sketchfab 模型 by Flamestroke，CC-BY-4.0（来自上游 README）；
- Harrier GR7：Sketchfab 模型 by UraTera，CC BY（来自上游 README）；
- Cybertruck：来自上游仓库（来源说明以上游 README 为准）。

模型版权归原作者所有，使用/再分发时请遵守上游各模型的许可与署名要求。

## 使用

1. 把本仓库上传到公开 GitHub 仓库（或 fork 上游后把补丁文件覆盖进去）；
2. 车机「车辆模型」→ 订阅 → 添加你的仓库链接 → 信任；
3. 模型页下载三个模型之一；
4. 挂 P 挡点使用。

## 限制

- 仅针对 `Ego/Y/Model_Y_High.tscn` + `Model_Y.gd` 的老款 Y（原厂包 `de19…` / 2026.26.200.11）；
- 上游模型未经实车验证，灯光/门/箱动画可能和 F1 模型有差异；
- 切换失败时车辆模型会自动回退原厂；整车重启也会恢复原厂模型。
