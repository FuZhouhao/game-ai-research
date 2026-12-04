# 源文归档｜spritesheet-explorer-vscode：VS Code 内的图集浏览/切片/动画预览扩展

## 元信息

- **原始URL**：https://github.com/abhisekp/spritesheet-explorer-vscode
- **README 原文**：https://raw.githubusercontent.com/abhisekp/spritesheet-explorer-vscode/HEAD/README.md
- **抓取日期**：2026-12-04（curl 直取 raw README 逐字；页面框架、图片未存）
- **GitHub API 元数据**（2026-12-04 核查）：abhisekp/spritesheet-explorer-vscode 创建于 2026-12-03T07:37:56Z，最后 push 2026-12-03T09:18:12Z，stars 0，TypeScript，MIT，topics：无
- **License**：MIT
- **类型**：开源仓库 / VS Code 扩展（图集浏览与切片工具）
- **关联条目**：daily/2026-12-04.md 条目 7；详尽版 daily/details/2026-12-04-open-toolchain.md
- **窗口口径**：仓库创建与 push 均在窗口内（2026-12-03），新建仓库即锚点；首日 0★ 单作者项目，置信低-中
- **收录边界**：功能面（元数据格式支持、导出行为）以 README 自述为准未实测；有元数据切片支持 XML TextureAtlas/JSON/Atlas/Plist/YAML——团队 free-tex-packer-cli 0.3.0 的 JSON (hash) 输出能否被识别需实测；另有 companion 网页版 abhisekp/spritesheet-explorer 同源
- **存档目的**：防 link rot；图集工作流的 IDE 侧轻工具补位——团队图集链（Aseprite → free-tex-packer → Godot）缺「拿到别人图集快速目检帧/切帧」的零开引擎手段，此扩展（若 JSON (hash) 兼容）即插即用

## 借鉴要点

1. IDE 侧目检不动源文件：右键图集 → Open Spritesheet Explorer，帧树 + 搜索、勾选帧 → 动画预览——不用开 Godot/Aseprite 就能核对图集内容，适合 review 外包/外部素材。
2. 两种切片路径：无元数据图集手动网格切；有元数据自动识别 XML TextureAtlas / JSON / Atlas / Plist / YAML——覆盖 TexturePacker 系主流格式；团队 free-tex-packer 的 JSON (hash) 是否在识别列表内需实测后再定用途。
3. 导出三条路：选中帧导出 PNG、sprites+manifest 打包 ZIP、仅导出 manifest——切出的帧可回灌团队资产管线，manifest 可 diff。
4. 纯本地处理无上传：README 声明全部本地完成、发版走 VSIX tag + Trusted Publishing——符合凭证/资产不出本机的规约底线。
5. 风险与用法：首日 0★ 单作者，当一次性轻工具用（坏了就弃，不进 CI）；装 VSIX 前 `code --install-extension` 本地试，网页版 spritesheet-explorer 可作免安装备选。

## 原文全文存档（逐字）

> 以下为 2026-12-04 curl 直取 raw README 逐字内容；页面框架（徽章、图片渲染）未存档。

# Spritesheet Explorer for VS Code

Browse and animate texture atlases in a VS Code editor tab. Sprite images and metadata are processed locally.

## Open an atlas

- Right-click an atlas file, sheet image, or atlas folder in Explorer and choose **Open Spritesheet Explorer**.
- Select the metadata and images together for atlases with multiple texture pages or unusual filenames.
- With a tab open, use **Open atlas**, choose a folder, or drop files onto the viewer.

Click a sprite in the atlas or search the sprite tree. Select frames with the checkboxes to preview animation. Use **Slice** for sheet images without metadata. **Export** saves the selected PNG, a ZIP of all sprites and the manifest, or the manifest by itself.

The Explorer context menu supports PNG, WebP, JPEG, GIF, and BMP sheets and XML TextureAtlas, JSON, Atlas, Plist, and YAML metadata. Compatible metadata layouts are inherited from [Spritesheet Explorer](https://github.com/abhisekp/spritesheet-explorer).

## Screenshots

![Sprite tree, selected sprite, and texture atlas in VS Code](vscode-atlas.png)

![Seven-frame animation preview in VS Code](vscode-animation.png)

## Development

Run `npm ci`, `npm test`, and `npm run build`. To debug, launch VS Code with `code --extensionDevelopmentPath=<absolute path to this checkout>`.

Pull requests and branch pushes build and package the extension. Push a tag matching the package version (for example, `v0.1.0`) to publish a release and attach the VSIX. Marketplace publishing uses GitHub Actions Trusted Publishing (OIDC) for the `abhisekp` publisher. The `extension.yml` workflow can also be run manually from `main` to publish its current package version.


---

本文档为研究用途的原文存档，版权归原方。
