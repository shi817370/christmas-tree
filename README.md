# GitHub Pages 静态版

把本目录的文件（包括 .github/workflows/pages.yml 和 .nojekyll）提交到自己 GitHub 公共仓库的 main 分支。在 Settings → Pages 把 Source 设为 GitHub Actions，然后在 Actions 运行 Deploy Christmas tree。工作流会把 MediaPipe 运行库和模型下载到站点目录，页面运行时从自己的站点加载。

照片保存在访问者自己的浏览器中。发布后，请让收件人关闭代理，用实际访问网络验证首页和摄像头。
