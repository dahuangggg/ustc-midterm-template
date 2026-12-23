# 中国科学技术大学专业学位研究生学位申请成果中期报告

依据研究生院培养处二零二五年三月制《4中期考核表（新版）》排版，沿用开题模板的字段名和跨页边框。空白样表共 5 页 A4，依次为封面、说明、简况、工作进展、已有成果与下一步安排。页码从简况开始。原 Word 文件末尾的空白节已省略。

## 填写和编译

1. 编辑 [content.tex](content.tex)。封面和简况共用中文题目、姓名与学号。已有开题稿可复制同名字段的值，摘要和进展请按中期情况更新。
2. 正式稿将 `\coversample` 的值清空，替换选题来源和正文四处提示文字。第二导师留空时仍保留横线。两个工作进展小标题由模板排版。
3. 在仓库根目录运行 `latexmk main.tex`，打开 `main.pdf` 检查。清理中间文件可运行 `latexmk -c main.tex`。

需要 XeLaTeX、latexmk 和中文 TeX 环境。TeX Live 可安装 `collection-langchinese`、`collection-xetex`、`collection-latexrecommended`、`pgf`、`tex-gyre`。在线编辑器请选择 [main.tex](main.tex) 作为主文件，编译器选 XeLaTeX。边框依赖多遍编译，若提示 `Frame heights changed`，请继续编译到提示消失。

## 常用字段

| 命令 | 填写方式 |
| --- | --- |
| `\studymode`、`\degreetype` | 填入原表选项，例如“全日制”和“硕士” |
| `\masterachievement`、`\doctorachievement` | 按学位填写对应一栏，例如“产品设计（作品创作）”。选项名称见源码注释 |
| `\keywords`、`\englishkeywords` | 中文词间用 `\quad`，英文词间用 ` / ` |
| `\overallprogress`、`\challenges` | 总体进展、重难点及措施，段落间用空行或 `\par` |
| `\existingresults`、`\researchplan` | 已有成果、下一步安排 |
| `\boxlayout` | “原表”保留手写空间，第三节另起一页。“紧凑”让各节随正文接排 |
| `\signdate` | 留空供手写，或填入 `\signdateformat{年}{月}{日}`，三个参数均用数字 |

正文可跨页，插图、跨页表格和脚注写法见 [content.tex](content.tex)。封面与简况的空间固定，长题目会换行，摘要等字段会尝试缩小字号。若日志提示内容过长，请精简后复查 PDF。

## 字体和签名

中文优先读取本地 `fonts/` 下的 `Simsun.ttc`、`SimHei.ttf`、`Kaiti.ttf`、`STXINGKA.ttf`，再查找系统字体。缺少对应字体时使用 Fandol，校名会回退为楷体。英文优先使用 Times New Roman，其次为 TeX Gyre Termes。不同字体可能改变换行。

签名默认留白。如需使用电子签名，可将图片放在 `signatures/`，在对应签名字段填写相对路径。字体目录、签名目录和生成的 PDF 均由 Git 忽略。填写后的 `content.tex` 仍由 Git 跟踪，分享前请检查个人信息。
