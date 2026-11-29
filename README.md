**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 쉽게 따라 해 보면서 배우는 파이썬

**카페 · 편의점 · 쇼핑몰 데이터로 한 절씩 따라 하는 파이썬 데이터 연습장**

위키독스처럼 왼쪽 목차에서 절을 골라 한 페이지씩 따라 합니다. 절마다 Colab 코드, 실제 실행 결과, 읽는 법, 바꿔 보기, 완료 체크가 있고, 장부 상담소 식구 넷(박사 · 세라 · 초파리 · 주판봇)이 중간중간 묻고 답합니다.

| 편 | 상태 |
|---|---|
| 0편 시작하기 (6절) | 완성 |
| 1편 카페 Koi의 장부를 연다 (13절) | 완성 |
| 2편 편의점은 언제 바쁜가 (9절) | 완성 |
| 3편 해외 손님에게 가격을 알려 주자 (9절) | 완성 |
| 4편 가격을 바꾸면 이익이 움직인다 (8절) | 완성 |
| 마감 내 가게 한 장 | 완성 |

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [바로 보기](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [바로 보기](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [바로 보기](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [바로 보기](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [바로 보기](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [바로 보기](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [바로 보기](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages 에 올리기
이 repo 에는 **이미 빌드된 사이트가 `docs/` 폴더에** 들어 있다. 따로 빌드할 필요가 없다.
1. 이 폴더 내용을 repo 맨 위에 그대로 올린다(웹 업로드도 된다).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, 폴더: **/docs** → Save.
3. 1~2분 뒤 `https://adminmrobo.github.io/learn-python-by-doing/` 에서 표지가 열린다.

원고를 고친 뒤에는 아래처럼 다시 빌드해서 `docs/` 를 함께 올린다.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 내 컴퓨터에서 미리 보기
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## 폴더
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 편 고치기
원고 `tools/epN_content.py` 를 고친 뒤 아래를 실행하면 페이지와 실행 결과, 그림, 노트북이 다시 만들어진다. 문장 속 `⟦식⟧` 자리는 실행한 숫자로 채워진다.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 말풍선 쓰는 법 (마크다운 안에서)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
제작 안상선 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
예제 속 가게와 숫자는 모두 지어낸 것입니다. 주판봇은 연구실 캐릭터이며, 극 중 대사는 비유일 뿐 투자 권유가 아닙니다.

---

<a id="en"></a>

# Learn Python by Doing

**A hands-on Python data workbook with cafe, convenience store, and shopping mall data, one section at a time**

Like a WikiDocs book, pick a section from the table of contents on the left and follow along one page at a time. Each section has Colab code, actual run results, how to read them, things to try, and a completion check. The four members of the Ledger Consultation Office (Doctor · Sera · Fruit Fly · AbaBot) ask and answer along the way.

| Ep. | Status |
|---|---|
| Ep. 0 Getting started (6 sections) | Complete |
| Ep. 1 Open Koi cafe's ledger (13 sections) | Complete |
| Ep. 2 When is the convenience store busy? (9 sections) | Complete |
| Ep. 3 Tell overseas customers the price (9 sections) | Complete |
| Ep. 4 Change the price and the profit moves (8 sections) | Complete |
| Finale: One sheet for my shop | Complete |

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Publishing to GitHub Pages
This repo **already includes the built site in the `docs/` folder**. No separate build is needed.
1. Upload this folder's contents as-is to the top of the repo (uploading via the web also works).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.
3. After 1–2 minutes, the cover opens at `https://adminmrobo.github.io/learn-python-by-doing/`.

After revising the manuscript, rebuild as below and upload `docs/` together.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Preview on your computer
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Folder
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Editing an episode
After editing the manuscript `tools/epN_content.py`, run the command below to rebuild the page, the execution results, the figures, and the notebook. The `⟦expr⟧` slots in the text are filled in with the numbers from the run.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## How to write speech bubbles (inside Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Produced by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
All shops and numbers in the examples are fictional. AbaBot is a lab character, and the lines in the story are metaphors, not investment advice.

---

<a id="zh"></a>

# 边做边学的 Python 入门

**用咖啡店、便利店、购物商场的数据，一节一节跟着做的 Python 数据练习本**

像维基文库一样，从左侧目录挑一节，一页一页跟着做。每节都有 Colab 代码、实际运行结果、阅读方法、尝试修改和完成检查；账本咨询室的四位成员（博士、Sera、果蝇、算盘宝）会在中途提问并作答。

| 集 | 状态 |
|---|---|
| 第0集 开始之前（6节） | 完成 |
| 第1集 打开咖啡店 Koi 的账本（13节） | 完成 |
| 第2集 便利店什么时候最忙（9节） | 完成 |
| 第3集 向海外客人报价（9节） | 完成 |
| 第4集 改价格，利润就会动（8节） | 完成 |
| 结课：我家店的一张纸 | 完成 |

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会自动跳转到对应语言版。如果直接以译文地址打开，则保持原样。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## 发布到 GitHub Pages
本仓库中**已经构建好的网站放在 `docs/` 文件夹**里，无需另行构建。
1. 将该文件夹的内容原样上传到仓库根目录（也可以通过网页上传）。
2. Settings → Pages → Source：**Deploy from a branch**，Branch：**main**，文件夹：**/docs** → Save。
3. 1~2 分钟后，在 `https://adminmrobo.github.io/learn-python-by-doing/` 即可打开封面。

修改原稿后，请按下面的方法重新构建，并一起上传 `docs/`。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 在自己的电脑上预览
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## 文件夹
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 修改某一集
修改原稿 `tools/epN_content.py` 后，运行下面的命令即可重新生成页面、运行结果、图表和笔记本。正文中的 `⟦式⟧` 位置会被运行得到的数字替换。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 如何写气泡对话（在 Markdown 中）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安尚善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
示例中的店铺与数字均为虚构。算盘宝是研究室角色，剧中台词仅为比喻，并非投资建议。

---

<a id="ja"></a>

# かんたんに真似しながら学ぶPython

**カフェ・コンビニ・ショッピングモールのデータで、一節ずつ手を動かして学ぶPythonデータ練習帳**

ウィキドキュメントのように左の目次から節を選び、一ページずつ進めます。各節には Colab のコード、実際の実行結果、読み方、試してみること、完了チェックがあり、帳簿相談所の仲間4人（博士・セラ・ショウジョウバエ・アバボット）が途中で質問し、答えてくれます。

| 話 | 状態 |
|---|---|
| 第0話 はじめに（6節） | 完成 |
| 第1話 カフェ Koiの帳簿を開く（13節） | 完成 |
| 第2話 コンビニはいつ忙しいのか（9節） | 完成 |
| 第3話 海外のお客さんに値段を伝えよう（9節） | 完成 |
| 第4話 値段を変えると利益が動く（8節） | 完成 |
| 締めくくり あなたのお店の1枚 | 完成 |

## 言語

このシリーズは韓国語の原文と、外国語版6種類で見ることができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま表示されます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesに公開する
このリポジトリには、**すでにビルド済みのサイトが `docs/` フォルダに**入っています。別途ビルドする必要はありません。
1. このフォルダの中身を、リポジトリの一番上にそのまま上げます（ウェブからのアップロードでも可能です）。
2. Settings → Pages → Source：**Deploy from a branch**、Branch：**main**、フォルダ：**/docs** → Save。
3. 1〜2分後、`https://adminmrobo.github.io/learn-python-by-doing/` で表紙が開きます。

原稿を直したら、下記のように再ビルドして `docs/` も一緒に上げます。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 自分のパソコンでプレビューする
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## フォルダ
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 話の修正
原稿 `tools/epN_content.py` を直したあと、下記を実行するとページ・実行結果・図・ノートブックが再生成されます。文中の `⟦式⟧` の部分は、実行した数値で埋められます。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 吹き出しの書き方（マークダウン内）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安相善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
例題に出てくる店と数字はすべて作り話です。アバボットは研究室のキャラクターで、劇中のセリフは比喩にすぎず、投資の勧誘ではありません。

---

<a id="uz"></a>

# Oson ergashib, Python o'rganish

**Kafe · do‘kon · savdo markazi ma’lumotlari bilan bo‘limma-bo‘lim Python mashq daftari**

Vikikitob kabi chap menyudan bo‘lim tanlab, sahifama-sahifa bajaring. Har bo‘limda Colab kodi, haqiqiy natija, o‘qish yo‘riqnomasi, o‘zgartirib ko‘rish va bajarildi belgisi bor. Hisobchi maslahatxonasi a’zolari — Doktor, Sera, Meva pashshasi va AbaBot — oraliqda savol beradi va javob beradi.

| qism | Holat |
|---|---|
| 0-qism Boshlash (6 bo‘lim) | Tayyor |
| 1-qism Kafe Koi daftarini ochamiz (13 bo‘lim) | Tayyor |
| 2-qism Do‘kon qachon gavjud (9 bo‘lim) | Tayyor |
| 3-qism Chet ellik mehmonlarga narxni ko‘rsataylik (9 bo‘lim) | Tayyor |
| 4-qism Narxni o‘zgartirsangiz, foyda harakatlanadi (8 bo‘lim) | Tayyor |
| Yakuniy: do‘konim bir varaqda | Tayyor |

## Til

Bu seriyani koreyscha asl nusxa va 6 ta xorijiy tilda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.til-kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages ga joylash
Bu repoda **tayyor qurilgan sayt `docs/` papkasida** bor. Alohida qurish shart emas.
1. Bu papka mazmunini reponing eng yuqori qismiga shu holicha joylang (veb-yuklash ham mumkin).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, papka: **/docs** → Save.
3. 1–2 daqiqadan so‘ng `https://adminmrobo.github.io/learn-python-by-doing/` da muqova ochiladi.

Matnni tahrirlagach, quyidagicha qayta qurib, `docs/` ni birga yuklang.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Kompyuteringizda oldindan ko‘rish
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Papka
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Qismni tahrirlash
Matn `tools/epN_content.py` ni tahrirlagach, quyidagini ishga tushiring — sahifalar, natijalar, grafiklar va daftarlar qayta yaratiladi. Gapdagi `⟦formula⟧` o‘rni bajarilgan raqamlar bilan to‘ldiriladi.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Nutq pufagini qanday yozish (markdown ichida)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Muallif Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Misollardagi do'konlar va raqamlar o'ylab topilgan. AbaBot — laboratoriya personaji, sahnadagi gaplar metafora, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на практике: Python шаг за шагом

**Практикум по данным на примерах кафе, магазинов и интернет-магазинов: один раздел — один шаг кода**

Как на Викидоксе: выберите раздел в оглавлении слева и проходите страницу за страницей. В каждом разделе есть код Colab, реальный результат запуска, как его читать, что попробовать самому и чеклист. По ходу дела четверо из команды «Бухгалтерской консультации» (Доктор, Села, дрозофила и АбаБот) задают вопросы и отвечают.

| Часть | Статус |
|---|---|
| Часть 0. Начало работы (6 разделов) | Готово |
| Часть 1. Открываем бухгалтерию кафе Koi (13 разделов) | Готово |
| Часть 2. Когда в магазине у кассы больше всего народу (9 разделов) | Готово |
| Часть 3. Скажем цену иностранным гостям (9 разделов) | Готово |
| Часть 4. Меняем цену — прибыль сдвигается (8 разделов) | Готово |
| Финал. Одна страница о моём магазине | Готово |

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, или откройте плашку 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Чтобы сразу открыть нужный язык, допишите к адресу что-то вроде `?lang=en`.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Публикация на GitHub Pages
В этом репозитории **уже есть собранный сайт в папке `docs/`**. Отдельно собирать ничего не нужно.
1. Загрузите содержимое этой папки в корень репозитория как есть (можно и через веб-интерфейс).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка: **/docs** → Save.
3. Через 1–2 минуты обложка откроется по адресу `https://adminmrobo.github.io/learn-python-by-doing/`.

После правок текста пересоберите сайт, как показано ниже, и загрузите обновлённую `docs/` вместе с остальным.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Просмотр на своём компьютере
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Папка
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Правка части
Отредактируйте текст `tools/epN_content.py`, затем запустите команду ниже: страницы, результаты запусков, рисунки и блокноты пересоберутся заново. Места `⟦формула⟧` в тексте заполняются числами, полученными при запуске.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Как писать выноску с репликой (в Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Автор: Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 Все права защищены.
Магазины и цифры в примерах выдуманы. АбаБот — персонаж лаборатории, реплики персонажей — метафоры, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học Python bằng cách làm theo từng bước dễ dàng

**Sổ tay thực hành Python dữ liệu, làm theo từng mục với dữ liệu quán cà phê · cửa hàng tiện lợi · trung tâm mua sắm**

Giống như trang Wikidocs, bạn chọn mục ở mục lục bên trái và làm theo từng trang. Mỗi mục có mã Colab, kết quả chạy thật, cách đọc, gợi ý thử đổi, và ô đánh dấu hoàn thành. Bốn thành viên của Phòng Sổ Sách (Tiến sĩ · Sera · Ruồi giấm · AbaBot) sẽ hỏi và đáp xen kẽ.

| Tập | Trạng thái |
|---|---|
| Bài 0 Bắt đầu (6 mục) | Hoàn thành |
| Tập 1 Mở sổ sách của quán cà phê Koi (13 mục) | Hoàn thành |
| Tập 2 Khi nào cửa hàng tiện lợi đông khách (9 mục) | Hoàn thành |
| Tập 3 Báo giá cho khách nước ngoài (9 mục) | Hoàn thành |
| Tập 4 Đổi giá thì lợi nhuận dịch chuyển (8 mục) | Hoàn thành |
| Tổng kết Một trang về cửa hàng của bạn | Hoàn thành |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Đưa lên GitHub Pages
Repo này **đã có sẵn trang web đã dựng trong thư mục `docs/`**. Không cần dựng lại.
1. Đưa nguyên nội dung thư mục này lên đầu repo (tải lên qua web cũng được).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, thư mục: **/docs** → Save.
3. Sau 1–2 phút, trang bìa sẽ mở tại `https://adminmrobo.github.io/learn-python-by-doing/`.

Sau khi sửa nội dung, hãy dựng lại như bên dưới rồi đưa `docs/` lên cùng.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Xem trước trên máy tính của bạn
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Thư mục
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Sửa một tập
Sau khi sửa bản thảo `tools/epN_content.py`, chạy lại các lệnh dưới đây để tạo lại trang, kết quả chạy, hình và sổ tay. Chỗ `⟦công thức⟧` trong câu sẽ được điền bằng số lấy từ lần chạy.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Cách viết bong bóng lời thoại (trong markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Thiết kế Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Cửa hàng và con số trong các ví dụ đều là hư cấu. AbaBot là nhân vật của phòng thí nghiệm, lời thoại trong truyện chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Learn Python by Doing

**A hands-on Python data workbook with cafe, convenience store, and shopping mall data, one section at a time**

Like a WikiDocs book, pick a section from the table of contents on the left and follow along one page at a time. Each section has Colab code, actual run results, how to read them, things to try, and a completion check. The four members of the Ledger Consultation Office (Doctor · Sera · Fruit Fly · AbaBot) ask and answer along the way.

| Ep. | Status |
|---|---|
| Ep. 0 Getting started (6 sections) | Complete |
| Ep. 1 Open Koi cafe's ledger (13 sections) | Complete |
| Ep. 2 When is the convenience store busy? (9 sections) | Complete |
| Ep. 3 Tell overseas customers the price (9 sections) | Complete |
| Ep. 4 Change the price and the profit moves (8 sections) | Complete |
| Finale: One sheet for my shop | Complete |

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Publishing to GitHub Pages
This repo **already includes the built site in the `docs/` folder**. No separate build is needed.
1. Upload this folder's contents as-is to the top of the repo (uploading via the web also works).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.
3. After 1–2 minutes, the cover opens at `https://adminmrobo.github.io/learn-python-by-doing/`.

After revising the manuscript, rebuild as below and upload `docs/` together.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Preview on your computer
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Folder
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Editing an episode
After editing the manuscript `tools/epN_content.py`, run the command below to rebuild the page, the execution results, the figures, and the notebook. The `⟦expr⟧` slots in the text are filled in with the numbers from the run.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## How to write speech bubbles (inside Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Produced by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
All shops and numbers in the examples are fictional. AbaBot is a lab character, and the lines in the story are metaphors, not investment advice.

---

<a id="en"></a>

# Learn Python by Doing

**A hands-on Python data workbook with cafe, convenience store, and shopping mall data, one section at a time**

Like a WikiDocs book, pick a section from the table of contents on the left and follow along one page at a time. Each section has Colab code, actual run results, how to read them, things to try, and a completion check. The four members of the Ledger Consultation Office (Doctor · Sera · Fruit Fly · AbaBot) ask and answer along the way.

| Ep. | Status |
|---|---|
| Ep. 0 Getting started (6 sections) | Complete |
| Ep. 1 Open Koi cafe's ledger (13 sections) | Complete |
| Ep. 2 When is the convenience store busy? (9 sections) | Complete |
| Ep. 3 Tell overseas customers the price (9 sections) | Complete |
| Ep. 4 Change the price and the profit moves (8 sections) | Complete |
| Finale: One sheet for my shop | Complete |

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Publishing to GitHub Pages
This repo **already includes the built site in the `docs/` folder**. No separate build is needed.
1. Upload this folder's contents as-is to the top of the repo (uploading via the web also works).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.
3. After 1–2 minutes, the cover opens at `https://adminmrobo.github.io/learn-python-by-doing/`.

After revising the manuscript, rebuild as below and upload `docs/` together.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Preview on your computer
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Folder
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Editing an episode
After editing the manuscript `tools/epN_content.py`, run the command below to rebuild the page, the execution results, the figures, and the notebook. The `⟦expr⟧` slots in the text are filled in with the numbers from the run.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## How to write speech bubbles (inside Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Produced by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
All shops and numbers in the examples are fictional. AbaBot is a lab character, and the lines in the story are metaphors, not investment advice.

---

<a id="zh"></a>

# 边做边学的 Python 入门

**用咖啡店、便利店、购物商场的数据，一节一节跟着做的 Python 数据练习本**

像维基文库一样，从左侧目录挑一节，一页一页跟着做。每节都有 Colab 代码、实际运行结果、阅读方法、尝试修改和完成检查；账本咨询室的四位成员（博士、Sera、果蝇、算盘宝）会在中途提问并作答。

| 集 | 状态 |
|---|---|
| 第0集 开始之前（6节） | 完成 |
| 第1集 打开咖啡店 Koi 的账本（13节） | 完成 |
| 第2集 便利店什么时候最忙（9节） | 完成 |
| 第3集 向海外客人报价（9节） | 完成 |
| 第4集 改价格，利润就会动（8节） | 完成 |
| 结课：我家店的一张纸 | 完成 |

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会自动跳转到对应语言版。如果直接以译文地址打开，则保持原样。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## 发布到 GitHub Pages
本仓库中**已经构建好的网站放在 `docs/` 文件夹**里，无需另行构建。
1. 将该文件夹的内容原样上传到仓库根目录（也可以通过网页上传）。
2. Settings → Pages → Source：**Deploy from a branch**，Branch：**main**，文件夹：**/docs** → Save。
3. 1~2 分钟后，在 `https://adminmrobo.github.io/learn-python-by-doing/` 即可打开封面。

修改原稿后，请按下面的方法重新构建，并一起上传 `docs/`。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 在自己的电脑上预览
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## 文件夹
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 修改某一集
修改原稿 `tools/epN_content.py` 后，运行下面的命令即可重新生成页面、运行结果、图表和笔记本。正文中的 `⟦式⟧` 位置会被运行得到的数字替换。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 如何写气泡对话（在 Markdown 中）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安尚善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
示例中的店铺与数字均为虚构。算盘宝是研究室角色，剧中台词仅为比喻，并非投资建议。

---

<a id="ja"></a>

# かんたんに真似しながら学ぶPython

**カフェ・コンビニ・ショッピングモールのデータで、一節ずつ手を動かして学ぶPythonデータ練習帳**

ウィキドキュメントのように左の目次から節を選び、一ページずつ進めます。各節には Colab のコード、実際の実行結果、読み方、試してみること、完了チェックがあり、帳簿相談所の仲間4人（博士・セラ・ショウジョウバエ・アバボット）が途中で質問し、答えてくれます。

| 話 | 状態 |
|---|---|
| 第0話 はじめに（6節） | 完成 |
| 第1話 カフェ Koiの帳簿を開く（13節） | 完成 |
| 第2話 コンビニはいつ忙しいのか（9節） | 完成 |
| 第3話 海外のお客さんに値段を伝えよう（9節） | 完成 |
| 第4話 値段を変えると利益が動く（8節） | 完成 |
| 締めくくり あなたのお店の1枚 | 完成 |

## 言語

このシリーズは韓国語の原文と、外国語版6種類で見ることができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま表示されます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesに公開する
このリポジトリには、**すでにビルド済みのサイトが `docs/` フォルダに**入っています。別途ビルドする必要はありません。
1. このフォルダの中身を、リポジトリの一番上にそのまま上げます（ウェブからのアップロードでも可能です）。
2. Settings → Pages → Source：**Deploy from a branch**、Branch：**main**、フォルダ：**/docs** → Save。
3. 1〜2分後、`https://adminmrobo.github.io/learn-python-by-doing/` で表紙が開きます。

原稿を直したら、下記のように再ビルドして `docs/` も一緒に上げます。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 自分のパソコンでプレビューする
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## フォルダ
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 話の修正
原稿 `tools/epN_content.py` を直したあと、下記を実行するとページ・実行結果・図・ノートブックが再生成されます。文中の `⟦式⟧` の部分は、実行した数値で埋められます。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 吹き出しの書き方（マークダウン内）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安相善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
例題に出てくる店と数字はすべて作り話です。アバボットは研究室のキャラクターで、劇中のセリフは比喩にすぎず、投資の勧誘ではありません。

---

<a id="uz"></a>

# Oson ergashib, Python o'rganish

**Kafe · do‘kon · savdo markazi ma’lumotlari bilan bo‘limma-bo‘lim Python mashq daftari**

Vikikitob kabi chap menyudan bo‘lim tanlab, sahifama-sahifa bajaring. Har bo‘limda Colab kodi, haqiqiy natija, o‘qish yo‘riqnomasi, o‘zgartirib ko‘rish va bajarildi belgisi bor. Hisobchi maslahatxonasi a’zolari — Doktor, Sera, Meva pashshasi va AbaBot — oraliqda savol beradi va javob beradi.

| qism | Holat |
|---|---|
| 0-qism Boshlash (6 bo‘lim) | Tayyor |
| 1-qism Kafe Koi daftarini ochamiz (13 bo‘lim) | Tayyor |
| 2-qism Do‘kon qachon gavjud (9 bo‘lim) | Tayyor |
| 3-qism Chet ellik mehmonlarga narxni ko‘rsataylik (9 bo‘lim) | Tayyor |
| 4-qism Narxni o‘zgartirsangiz, foyda harakatlanadi (8 bo‘lim) | Tayyor |
| Yakuniy: do‘konim bir varaqda | Tayyor |

## Til

Bu seriyani koreyscha asl nusxa va 6 ta xorijiy tilda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.til-kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages ga joylash
Bu repoda **tayyor qurilgan sayt `docs/` papkasida** bor. Alohida qurish shart emas.
1. Bu papka mazmunini reponing eng yuqori qismiga shu holicha joylang (veb-yuklash ham mumkin).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, papka: **/docs** → Save.
3. 1–2 daqiqadan so‘ng `https://adminmrobo.github.io/learn-python-by-doing/` da muqova ochiladi.

Matnni tahrirlagach, quyidagicha qayta qurib, `docs/` ni birga yuklang.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Kompyuteringizda oldindan ko‘rish
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Papka
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Qismni tahrirlash
Matn `tools/epN_content.py` ni tahrirlagach, quyidagini ishga tushiring — sahifalar, natijalar, grafiklar va daftarlar qayta yaratiladi. Gapdagi `⟦formula⟧` o‘rni bajarilgan raqamlar bilan to‘ldiriladi.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Nutq pufagini qanday yozish (markdown ichida)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Muallif Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Misollardagi do'konlar va raqamlar o'ylab topilgan. AbaBot — laboratoriya personaji, sahnadagi gaplar metafora, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на практике: Python шаг за шагом

**Практикум по данным на примерах кафе, магазинов и интернет-магазинов: один раздел — один шаг кода**

Как на Викидоксе: выберите раздел в оглавлении слева и проходите страницу за страницей. В каждом разделе есть код Colab, реальный результат запуска, как его читать, что попробовать самому и чеклист. По ходу дела четверо из команды «Бухгалтерской консультации» (Доктор, Села, дрозофила и АбаБот) задают вопросы и отвечают.

| Часть | Статус |
|---|---|
| Часть 0. Начало работы (6 разделов) | Готово |
| Часть 1. Открываем бухгалтерию кафе Koi (13 разделов) | Готово |
| Часть 2. Когда в магазине у кассы больше всего народу (9 разделов) | Готово |
| Часть 3. Скажем цену иностранным гостям (9 разделов) | Готово |
| Часть 4. Меняем цену — прибыль сдвигается (8 разделов) | Готово |
| Финал. Одна страница о моём магазине | Готово |

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, или откройте плашку 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Чтобы сразу открыть нужный язык, допишите к адресу что-то вроде `?lang=en`.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Публикация на GitHub Pages
В этом репозитории **уже есть собранный сайт в папке `docs/`**. Отдельно собирать ничего не нужно.
1. Загрузите содержимое этой папки в корень репозитория как есть (можно и через веб-интерфейс).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка: **/docs** → Save.
3. Через 1–2 минуты обложка откроется по адресу `https://adminmrobo.github.io/learn-python-by-doing/`.

После правок текста пересоберите сайт, как показано ниже, и загрузите обновлённую `docs/` вместе с остальным.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Просмотр на своём компьютере
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Папка
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Правка части
Отредактируйте текст `tools/epN_content.py`, затем запустите команду ниже: страницы, результаты запусков, рисунки и блокноты пересоберутся заново. Места `⟦формула⟧` в тексте заполняются числами, полученными при запуске.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Как писать выноску с репликой (в Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Автор: Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 Все права защищены.
Магазины и цифры в примерах выдуманы. АбаБот — персонаж лаборатории, реплики персонажей — метафоры, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học Python bằng cách làm theo từng bước dễ dàng

**Sổ tay thực hành Python dữ liệu, làm theo từng mục với dữ liệu quán cà phê · cửa hàng tiện lợi · trung tâm mua sắm**

Giống như trang Wikidocs, bạn chọn mục ở mục lục bên trái và làm theo từng trang. Mỗi mục có mã Colab, kết quả chạy thật, cách đọc, gợi ý thử đổi, và ô đánh dấu hoàn thành. Bốn thành viên của Phòng Sổ Sách (Tiến sĩ · Sera · Ruồi giấm · AbaBot) sẽ hỏi và đáp xen kẽ.

| Tập | Trạng thái |
|---|---|
| Bài 0 Bắt đầu (6 mục) | Hoàn thành |
| Tập 1 Mở sổ sách của quán cà phê Koi (13 mục) | Hoàn thành |
| Tập 2 Khi nào cửa hàng tiện lợi đông khách (9 mục) | Hoàn thành |
| Tập 3 Báo giá cho khách nước ngoài (9 mục) | Hoàn thành |
| Tập 4 Đổi giá thì lợi nhuận dịch chuyển (8 mục) | Hoàn thành |
| Tổng kết Một trang về cửa hàng của bạn | Hoàn thành |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Đưa lên GitHub Pages
Repo này **đã có sẵn trang web đã dựng trong thư mục `docs/`**. Không cần dựng lại.
1. Đưa nguyên nội dung thư mục này lên đầu repo (tải lên qua web cũng được).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, thư mục: **/docs** → Save.
3. Sau 1–2 phút, trang bìa sẽ mở tại `https://adminmrobo.github.io/learn-python-by-doing/`.

Sau khi sửa nội dung, hãy dựng lại như bên dưới rồi đưa `docs/` lên cùng.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Xem trước trên máy tính của bạn
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Thư mục
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Sửa một tập
Sau khi sửa bản thảo `tools/epN_content.py`, chạy lại các lệnh dưới đây để tạo lại trang, kết quả chạy, hình và sổ tay. Chỗ `⟦công thức⟧` trong câu sẽ được điền bằng số lấy từ lần chạy.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Cách viết bong bóng lời thoại (trong markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Thiết kế Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Cửa hàng và con số trong các ví dụ đều là hư cấu. AbaBot là nhân vật của phòng thí nghiệm, lời thoại trong truyện chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 边做边学的 Python 入门

**用咖啡店、便利店、购物商场的数据，一节一节跟着做的 Python 数据练习本**

像维基文库一样，从左侧目录挑一节，一页一页跟着做。每节都有 Colab 代码、实际运行结果、阅读方法、尝试修改和完成检查；账本咨询室的四位成员（博士、Sera、果蝇、算盘宝）会在中途提问并作答。

| 集 | 状态 |
|---|---|
| 第0集 开始之前（6节） | 完成 |
| 第1集 打开咖啡店 Koi 的账本（13节） | 完成 |
| 第2集 便利店什么时候最忙（9节） | 完成 |
| 第3集 向海外客人报价（9节） | 完成 |
| 第4集 改价格，利润就会动（8节） | 完成 |
| 结课：我家店的一张纸 | 完成 |

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会自动跳转到对应语言版。如果直接以译文地址打开，则保持原样。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## 发布到 GitHub Pages
本仓库中**已经构建好的网站放在 `docs/` 文件夹**里，无需另行构建。
1. 将该文件夹的内容原样上传到仓库根目录（也可以通过网页上传）。
2. Settings → Pages → Source：**Deploy from a branch**，Branch：**main**，文件夹：**/docs** → Save。
3. 1~2 分钟后，在 `https://adminmrobo.github.io/learn-python-by-doing/` 即可打开封面。

修改原稿后，请按下面的方法重新构建，并一起上传 `docs/`。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 在自己的电脑上预览
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## 文件夹
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 修改某一集
修改原稿 `tools/epN_content.py` 后，运行下面的命令即可重新生成页面、运行结果、图表和笔记本。正文中的 `⟦式⟧` 位置会被运行得到的数字替换。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 如何写气泡对话（在 Markdown 中）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安尚善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
示例中的店铺与数字均为虚构。算盘宝是研究室角色，剧中台词仅为比喻，并非投资建议。

---

<a id="en"></a>

# Learn Python by Doing

**A hands-on Python data workbook with cafe, convenience store, and shopping mall data, one section at a time**

Like a WikiDocs book, pick a section from the table of contents on the left and follow along one page at a time. Each section has Colab code, actual run results, how to read them, things to try, and a completion check. The four members of the Ledger Consultation Office (Doctor · Sera · Fruit Fly · AbaBot) ask and answer along the way.

| Ep. | Status |
|---|---|
| Ep. 0 Getting started (6 sections) | Complete |
| Ep. 1 Open Koi cafe's ledger (13 sections) | Complete |
| Ep. 2 When is the convenience store busy? (9 sections) | Complete |
| Ep. 3 Tell overseas customers the price (9 sections) | Complete |
| Ep. 4 Change the price and the profit moves (8 sections) | Complete |
| Finale: One sheet for my shop | Complete |

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Publishing to GitHub Pages
This repo **already includes the built site in the `docs/` folder**. No separate build is needed.
1. Upload this folder's contents as-is to the top of the repo (uploading via the web also works).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.
3. After 1–2 minutes, the cover opens at `https://adminmrobo.github.io/learn-python-by-doing/`.

After revising the manuscript, rebuild as below and upload `docs/` together.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Preview on your computer
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Folder
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Editing an episode
After editing the manuscript `tools/epN_content.py`, run the command below to rebuild the page, the execution results, the figures, and the notebook. The `⟦expr⟧` slots in the text are filled in with the numbers from the run.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## How to write speech bubbles (inside Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Produced by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
All shops and numbers in the examples are fictional. AbaBot is a lab character, and the lines in the story are metaphors, not investment advice.

---

<a id="zh"></a>

# 边做边学的 Python 入门

**用咖啡店、便利店、购物商场的数据，一节一节跟着做的 Python 数据练习本**

像维基文库一样，从左侧目录挑一节，一页一页跟着做。每节都有 Colab 代码、实际运行结果、阅读方法、尝试修改和完成检查；账本咨询室的四位成员（博士、Sera、果蝇、算盘宝）会在中途提问并作答。

| 集 | 状态 |
|---|---|
| 第0集 开始之前（6节） | 完成 |
| 第1集 打开咖啡店 Koi 的账本（13节） | 完成 |
| 第2集 便利店什么时候最忙（9节） | 完成 |
| 第3集 向海外客人报价（9节） | 完成 |
| 第4集 改价格，利润就会动（8节） | 完成 |
| 结课：我家店的一张纸 | 完成 |

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会自动跳转到对应语言版。如果直接以译文地址打开，则保持原样。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## 发布到 GitHub Pages
本仓库中**已经构建好的网站放在 `docs/` 文件夹**里，无需另行构建。
1. 将该文件夹的内容原样上传到仓库根目录（也可以通过网页上传）。
2. Settings → Pages → Source：**Deploy from a branch**，Branch：**main**，文件夹：**/docs** → Save。
3. 1~2 分钟后，在 `https://adminmrobo.github.io/learn-python-by-doing/` 即可打开封面。

修改原稿后，请按下面的方法重新构建，并一起上传 `docs/`。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 在自己的电脑上预览
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## 文件夹
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 修改某一集
修改原稿 `tools/epN_content.py` 后，运行下面的命令即可重新生成页面、运行结果、图表和笔记本。正文中的 `⟦式⟧` 位置会被运行得到的数字替换。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 如何写气泡对话（在 Markdown 中）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安尚善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
示例中的店铺与数字均为虚构。算盘宝是研究室角色，剧中台词仅为比喻，并非投资建议。

---

<a id="ja"></a>

# かんたんに真似しながら学ぶPython

**カフェ・コンビニ・ショッピングモールのデータで、一節ずつ手を動かして学ぶPythonデータ練習帳**

ウィキドキュメントのように左の目次から節を選び、一ページずつ進めます。各節には Colab のコード、実際の実行結果、読み方、試してみること、完了チェックがあり、帳簿相談所の仲間4人（博士・セラ・ショウジョウバエ・アバボット）が途中で質問し、答えてくれます。

| 話 | 状態 |
|---|---|
| 第0話 はじめに（6節） | 完成 |
| 第1話 カフェ Koiの帳簿を開く（13節） | 完成 |
| 第2話 コンビニはいつ忙しいのか（9節） | 完成 |
| 第3話 海外のお客さんに値段を伝えよう（9節） | 完成 |
| 第4話 値段を変えると利益が動く（8節） | 完成 |
| 締めくくり あなたのお店の1枚 | 完成 |

## 言語

このシリーズは韓国語の原文と、外国語版6種類で見ることができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま表示されます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesに公開する
このリポジトリには、**すでにビルド済みのサイトが `docs/` フォルダに**入っています。別途ビルドする必要はありません。
1. このフォルダの中身を、リポジトリの一番上にそのまま上げます（ウェブからのアップロードでも可能です）。
2. Settings → Pages → Source：**Deploy from a branch**、Branch：**main**、フォルダ：**/docs** → Save。
3. 1〜2分後、`https://adminmrobo.github.io/learn-python-by-doing/` で表紙が開きます。

原稿を直したら、下記のように再ビルドして `docs/` も一緒に上げます。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 自分のパソコンでプレビューする
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## フォルダ
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 話の修正
原稿 `tools/epN_content.py` を直したあと、下記を実行するとページ・実行結果・図・ノートブックが再生成されます。文中の `⟦式⟧` の部分は、実行した数値で埋められます。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 吹き出しの書き方（マークダウン内）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安相善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
例題に出てくる店と数字はすべて作り話です。アバボットは研究室のキャラクターで、劇中のセリフは比喩にすぎず、投資の勧誘ではありません。

---

<a id="uz"></a>

# Oson ergashib, Python o'rganish

**Kafe · do‘kon · savdo markazi ma’lumotlari bilan bo‘limma-bo‘lim Python mashq daftari**

Vikikitob kabi chap menyudan bo‘lim tanlab, sahifama-sahifa bajaring. Har bo‘limda Colab kodi, haqiqiy natija, o‘qish yo‘riqnomasi, o‘zgartirib ko‘rish va bajarildi belgisi bor. Hisobchi maslahatxonasi a’zolari — Doktor, Sera, Meva pashshasi va AbaBot — oraliqda savol beradi va javob beradi.

| qism | Holat |
|---|---|
| 0-qism Boshlash (6 bo‘lim) | Tayyor |
| 1-qism Kafe Koi daftarini ochamiz (13 bo‘lim) | Tayyor |
| 2-qism Do‘kon qachon gavjud (9 bo‘lim) | Tayyor |
| 3-qism Chet ellik mehmonlarga narxni ko‘rsataylik (9 bo‘lim) | Tayyor |
| 4-qism Narxni o‘zgartirsangiz, foyda harakatlanadi (8 bo‘lim) | Tayyor |
| Yakuniy: do‘konim bir varaqda | Tayyor |

## Til

Bu seriyani koreyscha asl nusxa va 6 ta xorijiy tilda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.til-kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages ga joylash
Bu repoda **tayyor qurilgan sayt `docs/` papkasida** bor. Alohida qurish shart emas.
1. Bu papka mazmunini reponing eng yuqori qismiga shu holicha joylang (veb-yuklash ham mumkin).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, papka: **/docs** → Save.
3. 1–2 daqiqadan so‘ng `https://adminmrobo.github.io/learn-python-by-doing/` da muqova ochiladi.

Matnni tahrirlagach, quyidagicha qayta qurib, `docs/` ni birga yuklang.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Kompyuteringizda oldindan ko‘rish
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Papka
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Qismni tahrirlash
Matn `tools/epN_content.py` ni tahrirlagach, quyidagini ishga tushiring — sahifalar, natijalar, grafiklar va daftarlar qayta yaratiladi. Gapdagi `⟦formula⟧` o‘rni bajarilgan raqamlar bilan to‘ldiriladi.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Nutq pufagini qanday yozish (markdown ichida)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Muallif Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Misollardagi do'konlar va raqamlar o'ylab topilgan. AbaBot — laboratoriya personaji, sahnadagi gaplar metafora, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на практике: Python шаг за шагом

**Практикум по данным на примерах кафе, магазинов и интернет-магазинов: один раздел — один шаг кода**

Как на Викидоксе: выберите раздел в оглавлении слева и проходите страницу за страницей. В каждом разделе есть код Colab, реальный результат запуска, как его читать, что попробовать самому и чеклист. По ходу дела четверо из команды «Бухгалтерской консультации» (Доктор, Села, дрозофила и АбаБот) задают вопросы и отвечают.

| Часть | Статус |
|---|---|
| Часть 0. Начало работы (6 разделов) | Готово |
| Часть 1. Открываем бухгалтерию кафе Koi (13 разделов) | Готово |
| Часть 2. Когда в магазине у кассы больше всего народу (9 разделов) | Готово |
| Часть 3. Скажем цену иностранным гостям (9 разделов) | Готово |
| Часть 4. Меняем цену — прибыль сдвигается (8 разделов) | Готово |
| Финал. Одна страница о моём магазине | Готово |

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, или откройте плашку 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Чтобы сразу открыть нужный язык, допишите к адресу что-то вроде `?lang=en`.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Публикация на GitHub Pages
В этом репозитории **уже есть собранный сайт в папке `docs/`**. Отдельно собирать ничего не нужно.
1. Загрузите содержимое этой папки в корень репозитория как есть (можно и через веб-интерфейс).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка: **/docs** → Save.
3. Через 1–2 минуты обложка откроется по адресу `https://adminmrobo.github.io/learn-python-by-doing/`.

После правок текста пересоберите сайт, как показано ниже, и загрузите обновлённую `docs/` вместе с остальным.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Просмотр на своём компьютере
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Папка
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Правка части
Отредактируйте текст `tools/epN_content.py`, затем запустите команду ниже: страницы, результаты запусков, рисунки и блокноты пересоберутся заново. Места `⟦формула⟧` в тексте заполняются числами, полученными при запуске.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Как писать выноску с репликой (в Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Автор: Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 Все права защищены.
Магазины и цифры в примерах выдуманы. АбаБот — персонаж лаборатории, реплики персонажей — метафоры, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học Python bằng cách làm theo từng bước dễ dàng

**Sổ tay thực hành Python dữ liệu, làm theo từng mục với dữ liệu quán cà phê · cửa hàng tiện lợi · trung tâm mua sắm**

Giống như trang Wikidocs, bạn chọn mục ở mục lục bên trái và làm theo từng trang. Mỗi mục có mã Colab, kết quả chạy thật, cách đọc, gợi ý thử đổi, và ô đánh dấu hoàn thành. Bốn thành viên của Phòng Sổ Sách (Tiến sĩ · Sera · Ruồi giấm · AbaBot) sẽ hỏi và đáp xen kẽ.

| Tập | Trạng thái |
|---|---|
| Bài 0 Bắt đầu (6 mục) | Hoàn thành |
| Tập 1 Mở sổ sách của quán cà phê Koi (13 mục) | Hoàn thành |
| Tập 2 Khi nào cửa hàng tiện lợi đông khách (9 mục) | Hoàn thành |
| Tập 3 Báo giá cho khách nước ngoài (9 mục) | Hoàn thành |
| Tập 4 Đổi giá thì lợi nhuận dịch chuyển (8 mục) | Hoàn thành |
| Tổng kết Một trang về cửa hàng của bạn | Hoàn thành |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Đưa lên GitHub Pages
Repo này **đã có sẵn trang web đã dựng trong thư mục `docs/`**. Không cần dựng lại.
1. Đưa nguyên nội dung thư mục này lên đầu repo (tải lên qua web cũng được).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, thư mục: **/docs** → Save.
3. Sau 1–2 phút, trang bìa sẽ mở tại `https://adminmrobo.github.io/learn-python-by-doing/`.

Sau khi sửa nội dung, hãy dựng lại như bên dưới rồi đưa `docs/` lên cùng.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Xem trước trên máy tính của bạn
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Thư mục
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Sửa một tập
Sau khi sửa bản thảo `tools/epN_content.py`, chạy lại các lệnh dưới đây để tạo lại trang, kết quả chạy, hình và sổ tay. Chỗ `⟦công thức⟧` trong câu sẽ được điền bằng số lấy từ lần chạy.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Cách viết bong bóng lời thoại (trong markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Thiết kế Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Cửa hàng và con số trong các ví dụ đều là hư cấu. AbaBot là nhân vật của phòng thí nghiệm, lời thoại trong truyện chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# かんたんに真似しながら学ぶPython

**カフェ・コンビニ・ショッピングモールのデータで、一節ずつ手を動かして学ぶPythonデータ練習帳**

ウィキドキュメントのように左の目次から節を選び、一ページずつ進めます。各節には Colab のコード、実際の実行結果、読み方、試してみること、完了チェックがあり、帳簿相談所の仲間4人（博士・セラ・ショウジョウバエ・アバボット）が途中で質問し、答えてくれます。

| 話 | 状態 |
|---|---|
| 第0話 はじめに（6節） | 完成 |
| 第1話 カフェ Koiの帳簿を開く（13節） | 完成 |
| 第2話 コンビニはいつ忙しいのか（9節） | 完成 |
| 第3話 海外のお客さんに値段を伝えよう（9節） | 完成 |
| 第4話 値段を変えると利益が動く（8節） | 完成 |
| 締めくくり あなたのお店の1枚 | 完成 |

## 言語

このシリーズは韓国語の原文と、外国語版6種類で見ることができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま表示されます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesに公開する
このリポジトリには、**すでにビルド済みのサイトが `docs/` フォルダに**入っています。別途ビルドする必要はありません。
1. このフォルダの中身を、リポジトリの一番上にそのまま上げます（ウェブからのアップロードでも可能です）。
2. Settings → Pages → Source：**Deploy from a branch**、Branch：**main**、フォルダ：**/docs** → Save。
3. 1〜2分後、`https://adminmrobo.github.io/learn-python-by-doing/` で表紙が開きます。

原稿を直したら、下記のように再ビルドして `docs/` も一緒に上げます。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 自分のパソコンでプレビューする
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## フォルダ
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 話の修正
原稿 `tools/epN_content.py` を直したあと、下記を実行するとページ・実行結果・図・ノートブックが再生成されます。文中の `⟦式⟧` の部分は、実行した数値で埋められます。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 吹き出しの書き方（マークダウン内）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安相善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
例題に出てくる店と数字はすべて作り話です。アバボットは研究室のキャラクターで、劇中のセリフは比喩にすぎず、投資の勧誘ではありません。

---

<a id="en"></a>

# Learn Python by Doing

**A hands-on Python data workbook with cafe, convenience store, and shopping mall data, one section at a time**

Like a WikiDocs book, pick a section from the table of contents on the left and follow along one page at a time. Each section has Colab code, actual run results, how to read them, things to try, and a completion check. The four members of the Ledger Consultation Office (Doctor · Sera · Fruit Fly · AbaBot) ask and answer along the way.

| Ep. | Status |
|---|---|
| Ep. 0 Getting started (6 sections) | Complete |
| Ep. 1 Open Koi cafe's ledger (13 sections) | Complete |
| Ep. 2 When is the convenience store busy? (9 sections) | Complete |
| Ep. 3 Tell overseas customers the price (9 sections) | Complete |
| Ep. 4 Change the price and the profit moves (8 sections) | Complete |
| Finale: One sheet for my shop | Complete |

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Publishing to GitHub Pages
This repo **already includes the built site in the `docs/` folder**. No separate build is needed.
1. Upload this folder's contents as-is to the top of the repo (uploading via the web also works).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.
3. After 1–2 minutes, the cover opens at `https://adminmrobo.github.io/learn-python-by-doing/`.

After revising the manuscript, rebuild as below and upload `docs/` together.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Preview on your computer
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Folder
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Editing an episode
After editing the manuscript `tools/epN_content.py`, run the command below to rebuild the page, the execution results, the figures, and the notebook. The `⟦expr⟧` slots in the text are filled in with the numbers from the run.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## How to write speech bubbles (inside Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Produced by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
All shops and numbers in the examples are fictional. AbaBot is a lab character, and the lines in the story are metaphors, not investment advice.

---

<a id="zh"></a>

# 边做边学的 Python 入门

**用咖啡店、便利店、购物商场的数据，一节一节跟着做的 Python 数据练习本**

像维基文库一样，从左侧目录挑一节，一页一页跟着做。每节都有 Colab 代码、实际运行结果、阅读方法、尝试修改和完成检查；账本咨询室的四位成员（博士、Sera、果蝇、算盘宝）会在中途提问并作答。

| 集 | 状态 |
|---|---|
| 第0集 开始之前（6节） | 完成 |
| 第1集 打开咖啡店 Koi 的账本（13节） | 完成 |
| 第2集 便利店什么时候最忙（9节） | 完成 |
| 第3集 向海外客人报价（9节） | 完成 |
| 第4集 改价格，利润就会动（8节） | 完成 |
| 结课：我家店的一张纸 | 完成 |

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会自动跳转到对应语言版。如果直接以译文地址打开，则保持原样。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## 发布到 GitHub Pages
本仓库中**已经构建好的网站放在 `docs/` 文件夹**里，无需另行构建。
1. 将该文件夹的内容原样上传到仓库根目录（也可以通过网页上传）。
2. Settings → Pages → Source：**Deploy from a branch**，Branch：**main**，文件夹：**/docs** → Save。
3. 1~2 分钟后，在 `https://adminmrobo.github.io/learn-python-by-doing/` 即可打开封面。

修改原稿后，请按下面的方法重新构建，并一起上传 `docs/`。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 在自己的电脑上预览
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## 文件夹
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 修改某一集
修改原稿 `tools/epN_content.py` 后，运行下面的命令即可重新生成页面、运行结果、图表和笔记本。正文中的 `⟦式⟧` 位置会被运行得到的数字替换。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 如何写气泡对话（在 Markdown 中）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安尚善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
示例中的店铺与数字均为虚构。算盘宝是研究室角色，剧中台词仅为比喻，并非投资建议。

---

<a id="ja"></a>

# かんたんに真似しながら学ぶPython

**カフェ・コンビニ・ショッピングモールのデータで、一節ずつ手を動かして学ぶPythonデータ練習帳**

ウィキドキュメントのように左の目次から節を選び、一ページずつ進めます。各節には Colab のコード、実際の実行結果、読み方、試してみること、完了チェックがあり、帳簿相談所の仲間4人（博士・セラ・ショウジョウバエ・アバボット）が途中で質問し、答えてくれます。

| 話 | 状態 |
|---|---|
| 第0話 はじめに（6節） | 完成 |
| 第1話 カフェ Koiの帳簿を開く（13節） | 完成 |
| 第2話 コンビニはいつ忙しいのか（9節） | 完成 |
| 第3話 海外のお客さんに値段を伝えよう（9節） | 完成 |
| 第4話 値段を変えると利益が動く（8節） | 完成 |
| 締めくくり あなたのお店の1枚 | 完成 |

## 言語

このシリーズは韓国語の原文と、外国語版6種類で見ることができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま表示されます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesに公開する
このリポジトリには、**すでにビルド済みのサイトが `docs/` フォルダに**入っています。別途ビルドする必要はありません。
1. このフォルダの中身を、リポジトリの一番上にそのまま上げます（ウェブからのアップロードでも可能です）。
2. Settings → Pages → Source：**Deploy from a branch**、Branch：**main**、フォルダ：**/docs** → Save。
3. 1〜2分後、`https://adminmrobo.github.io/learn-python-by-doing/` で表紙が開きます。

原稿を直したら、下記のように再ビルドして `docs/` も一緒に上げます。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 自分のパソコンでプレビューする
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## フォルダ
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 話の修正
原稿 `tools/epN_content.py` を直したあと、下記を実行するとページ・実行結果・図・ノートブックが再生成されます。文中の `⟦式⟧` の部分は、実行した数値で埋められます。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 吹き出しの書き方（マークダウン内）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安相善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
例題に出てくる店と数字はすべて作り話です。アバボットは研究室のキャラクターで、劇中のセリフは比喩にすぎず、投資の勧誘ではありません。

---

<a id="uz"></a>

# Oson ergashib, Python o'rganish

**Kafe · do‘kon · savdo markazi ma’lumotlari bilan bo‘limma-bo‘lim Python mashq daftari**

Vikikitob kabi chap menyudan bo‘lim tanlab, sahifama-sahifa bajaring. Har bo‘limda Colab kodi, haqiqiy natija, o‘qish yo‘riqnomasi, o‘zgartirib ko‘rish va bajarildi belgisi bor. Hisobchi maslahatxonasi a’zolari — Doktor, Sera, Meva pashshasi va AbaBot — oraliqda savol beradi va javob beradi.

| qism | Holat |
|---|---|
| 0-qism Boshlash (6 bo‘lim) | Tayyor |
| 1-qism Kafe Koi daftarini ochamiz (13 bo‘lim) | Tayyor |
| 2-qism Do‘kon qachon gavjud (9 bo‘lim) | Tayyor |
| 3-qism Chet ellik mehmonlarga narxni ko‘rsataylik (9 bo‘lim) | Tayyor |
| 4-qism Narxni o‘zgartirsangiz, foyda harakatlanadi (8 bo‘lim) | Tayyor |
| Yakuniy: do‘konim bir varaqda | Tayyor |

## Til

Bu seriyani koreyscha asl nusxa va 6 ta xorijiy tilda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.til-kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages ga joylash
Bu repoda **tayyor qurilgan sayt `docs/` papkasida** bor. Alohida qurish shart emas.
1. Bu papka mazmunini reponing eng yuqori qismiga shu holicha joylang (veb-yuklash ham mumkin).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, papka: **/docs** → Save.
3. 1–2 daqiqadan so‘ng `https://adminmrobo.github.io/learn-python-by-doing/` da muqova ochiladi.

Matnni tahrirlagach, quyidagicha qayta qurib, `docs/` ni birga yuklang.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Kompyuteringizda oldindan ko‘rish
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Papka
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Qismni tahrirlash
Matn `tools/epN_content.py` ni tahrirlagach, quyidagini ishga tushiring — sahifalar, natijalar, grafiklar va daftarlar qayta yaratiladi. Gapdagi `⟦formula⟧` o‘rni bajarilgan raqamlar bilan to‘ldiriladi.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Nutq pufagini qanday yozish (markdown ichida)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Muallif Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Misollardagi do'konlar va raqamlar o'ylab topilgan. AbaBot — laboratoriya personaji, sahnadagi gaplar metafora, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на практике: Python шаг за шагом

**Практикум по данным на примерах кафе, магазинов и интернет-магазинов: один раздел — один шаг кода**

Как на Викидоксе: выберите раздел в оглавлении слева и проходите страницу за страницей. В каждом разделе есть код Colab, реальный результат запуска, как его читать, что попробовать самому и чеклист. По ходу дела четверо из команды «Бухгалтерской консультации» (Доктор, Села, дрозофила и АбаБот) задают вопросы и отвечают.

| Часть | Статус |
|---|---|
| Часть 0. Начало работы (6 разделов) | Готово |
| Часть 1. Открываем бухгалтерию кафе Koi (13 разделов) | Готово |
| Часть 2. Когда в магазине у кассы больше всего народу (9 разделов) | Готово |
| Часть 3. Скажем цену иностранным гостям (9 разделов) | Готово |
| Часть 4. Меняем цену — прибыль сдвигается (8 разделов) | Готово |
| Финал. Одна страница о моём магазине | Готово |

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, или откройте плашку 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Чтобы сразу открыть нужный язык, допишите к адресу что-то вроде `?lang=en`.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Публикация на GitHub Pages
В этом репозитории **уже есть собранный сайт в папке `docs/`**. Отдельно собирать ничего не нужно.
1. Загрузите содержимое этой папки в корень репозитория как есть (можно и через веб-интерфейс).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка: **/docs** → Save.
3. Через 1–2 минуты обложка откроется по адресу `https://adminmrobo.github.io/learn-python-by-doing/`.

После правок текста пересоберите сайт, как показано ниже, и загрузите обновлённую `docs/` вместе с остальным.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Просмотр на своём компьютере
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Папка
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Правка части
Отредактируйте текст `tools/epN_content.py`, затем запустите команду ниже: страницы, результаты запусков, рисунки и блокноты пересоберутся заново. Места `⟦формула⟧` в тексте заполняются числами, полученными при запуске.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Как писать выноску с репликой (в Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Автор: Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 Все права защищены.
Магазины и цифры в примерах выдуманы. АбаБот — персонаж лаборатории, реплики персонажей — метафоры, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học Python bằng cách làm theo từng bước dễ dàng

**Sổ tay thực hành Python dữ liệu, làm theo từng mục với dữ liệu quán cà phê · cửa hàng tiện lợi · trung tâm mua sắm**

Giống như trang Wikidocs, bạn chọn mục ở mục lục bên trái và làm theo từng trang. Mỗi mục có mã Colab, kết quả chạy thật, cách đọc, gợi ý thử đổi, và ô đánh dấu hoàn thành. Bốn thành viên của Phòng Sổ Sách (Tiến sĩ · Sera · Ruồi giấm · AbaBot) sẽ hỏi và đáp xen kẽ.

| Tập | Trạng thái |
|---|---|
| Bài 0 Bắt đầu (6 mục) | Hoàn thành |
| Tập 1 Mở sổ sách của quán cà phê Koi (13 mục) | Hoàn thành |
| Tập 2 Khi nào cửa hàng tiện lợi đông khách (9 mục) | Hoàn thành |
| Tập 3 Báo giá cho khách nước ngoài (9 mục) | Hoàn thành |
| Tập 4 Đổi giá thì lợi nhuận dịch chuyển (8 mục) | Hoàn thành |
| Tổng kết Một trang về cửa hàng của bạn | Hoàn thành |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Đưa lên GitHub Pages
Repo này **đã có sẵn trang web đã dựng trong thư mục `docs/`**. Không cần dựng lại.
1. Đưa nguyên nội dung thư mục này lên đầu repo (tải lên qua web cũng được).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, thư mục: **/docs** → Save.
3. Sau 1–2 phút, trang bìa sẽ mở tại `https://adminmrobo.github.io/learn-python-by-doing/`.

Sau khi sửa nội dung, hãy dựng lại như bên dưới rồi đưa `docs/` lên cùng.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Xem trước trên máy tính của bạn
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Thư mục
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Sửa một tập
Sau khi sửa bản thảo `tools/epN_content.py`, chạy lại các lệnh dưới đây để tạo lại trang, kết quả chạy, hình và sổ tay. Chỗ `⟦công thức⟧` trong câu sẽ được điền bằng số lấy từ lần chạy.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Cách viết bong bóng lời thoại (trong markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Thiết kế Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Cửa hàng và con số trong các ví dụ đều là hư cấu. AbaBot là nhân vật của phòng thí nghiệm, lời thoại trong truyện chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Oson ergashib, Python o'rganish

**Kafe · do‘kon · savdo markazi ma’lumotlari bilan bo‘limma-bo‘lim Python mashq daftari**

Vikikitob kabi chap menyudan bo‘lim tanlab, sahifama-sahifa bajaring. Har bo‘limda Colab kodi, haqiqiy natija, o‘qish yo‘riqnomasi, o‘zgartirib ko‘rish va bajarildi belgisi bor. Hisobchi maslahatxonasi a’zolari — Doktor, Sera, Meva pashshasi va AbaBot — oraliqda savol beradi va javob beradi.

| qism | Holat |
|---|---|
| 0-qism Boshlash (6 bo‘lim) | Tayyor |
| 1-qism Kafe Koi daftarini ochamiz (13 bo‘lim) | Tayyor |
| 2-qism Do‘kon qachon gavjud (9 bo‘lim) | Tayyor |
| 3-qism Chet ellik mehmonlarga narxni ko‘rsataylik (9 bo‘lim) | Tayyor |
| 4-qism Narxni o‘zgartirsangiz, foyda harakatlanadi (8 bo‘lim) | Tayyor |
| Yakuniy: do‘konim bir varaqda | Tayyor |

## Til

Bu seriyani koreyscha asl nusxa va 6 ta xorijiy tilda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.til-kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages ga joylash
Bu repoda **tayyor qurilgan sayt `docs/` papkasida** bor. Alohida qurish shart emas.
1. Bu papka mazmunini reponing eng yuqori qismiga shu holicha joylang (veb-yuklash ham mumkin).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, papka: **/docs** → Save.
3. 1–2 daqiqadan so‘ng `https://adminmrobo.github.io/learn-python-by-doing/` da muqova ochiladi.

Matnni tahrirlagach, quyidagicha qayta qurib, `docs/` ni birga yuklang.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Kompyuteringizda oldindan ko‘rish
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Papka
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Qismni tahrirlash
Matn `tools/epN_content.py` ni tahrirlagach, quyidagini ishga tushiring — sahifalar, natijalar, grafiklar va daftarlar qayta yaratiladi. Gapdagi `⟦formula⟧` o‘rni bajarilgan raqamlar bilan to‘ldiriladi.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Nutq pufagini qanday yozish (markdown ichida)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Muallif Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Misollardagi do'konlar va raqamlar o'ylab topilgan. AbaBot — laboratoriya personaji, sahnadagi gaplar metafora, investitsiya tavsiyasi emas.

---

<a id="en"></a>

# Learn Python by Doing

**A hands-on Python data workbook with cafe, convenience store, and shopping mall data, one section at a time**

Like a WikiDocs book, pick a section from the table of contents on the left and follow along one page at a time. Each section has Colab code, actual run results, how to read them, things to try, and a completion check. The four members of the Ledger Consultation Office (Doctor · Sera · Fruit Fly · AbaBot) ask and answer along the way.

| Ep. | Status |
|---|---|
| Ep. 0 Getting started (6 sections) | Complete |
| Ep. 1 Open Koi cafe's ledger (13 sections) | Complete |
| Ep. 2 When is the convenience store busy? (9 sections) | Complete |
| Ep. 3 Tell overseas customers the price (9 sections) | Complete |
| Ep. 4 Change the price and the profit moves (8 sections) | Complete |
| Finale: One sheet for my shop | Complete |

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Publishing to GitHub Pages
This repo **already includes the built site in the `docs/` folder**. No separate build is needed.
1. Upload this folder's contents as-is to the top of the repo (uploading via the web also works).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.
3. After 1–2 minutes, the cover opens at `https://adminmrobo.github.io/learn-python-by-doing/`.

After revising the manuscript, rebuild as below and upload `docs/` together.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Preview on your computer
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Folder
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Editing an episode
After editing the manuscript `tools/epN_content.py`, run the command below to rebuild the page, the execution results, the figures, and the notebook. The `⟦expr⟧` slots in the text are filled in with the numbers from the run.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## How to write speech bubbles (inside Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Produced by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
All shops and numbers in the examples are fictional. AbaBot is a lab character, and the lines in the story are metaphors, not investment advice.

---

<a id="zh"></a>

# 边做边学的 Python 入门

**用咖啡店、便利店、购物商场的数据，一节一节跟着做的 Python 数据练习本**

像维基文库一样，从左侧目录挑一节，一页一页跟着做。每节都有 Colab 代码、实际运行结果、阅读方法、尝试修改和完成检查；账本咨询室的四位成员（博士、Sera、果蝇、算盘宝）会在中途提问并作答。

| 集 | 状态 |
|---|---|
| 第0集 开始之前（6节） | 完成 |
| 第1集 打开咖啡店 Koi 的账本（13节） | 完成 |
| 第2集 便利店什么时候最忙（9节） | 完成 |
| 第3集 向海外客人报价（9节） | 完成 |
| 第4集 改价格，利润就会动（8节） | 完成 |
| 结课：我家店的一张纸 | 完成 |

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会自动跳转到对应语言版。如果直接以译文地址打开，则保持原样。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## 发布到 GitHub Pages
本仓库中**已经构建好的网站放在 `docs/` 文件夹**里，无需另行构建。
1. 将该文件夹的内容原样上传到仓库根目录（也可以通过网页上传）。
2. Settings → Pages → Source：**Deploy from a branch**，Branch：**main**，文件夹：**/docs** → Save。
3. 1~2 分钟后，在 `https://adminmrobo.github.io/learn-python-by-doing/` 即可打开封面。

修改原稿后，请按下面的方法重新构建，并一起上传 `docs/`。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 在自己的电脑上预览
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## 文件夹
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 修改某一集
修改原稿 `tools/epN_content.py` 后，运行下面的命令即可重新生成页面、运行结果、图表和笔记本。正文中的 `⟦式⟧` 位置会被运行得到的数字替换。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 如何写气泡对话（在 Markdown 中）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安尚善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
示例中的店铺与数字均为虚构。算盘宝是研究室角色，剧中台词仅为比喻，并非投资建议。

---

<a id="ja"></a>

# かんたんに真似しながら学ぶPython

**カフェ・コンビニ・ショッピングモールのデータで、一節ずつ手を動かして学ぶPythonデータ練習帳**

ウィキドキュメントのように左の目次から節を選び、一ページずつ進めます。各節には Colab のコード、実際の実行結果、読み方、試してみること、完了チェックがあり、帳簿相談所の仲間4人（博士・セラ・ショウジョウバエ・アバボット）が途中で質問し、答えてくれます。

| 話 | 状態 |
|---|---|
| 第0話 はじめに（6節） | 完成 |
| 第1話 カフェ Koiの帳簿を開く（13節） | 完成 |
| 第2話 コンビニはいつ忙しいのか（9節） | 完成 |
| 第3話 海外のお客さんに値段を伝えよう（9節） | 完成 |
| 第4話 値段を変えると利益が動く（8節） | 完成 |
| 締めくくり あなたのお店の1枚 | 完成 |

## 言語

このシリーズは韓国語の原文と、外国語版6種類で見ることができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま表示されます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesに公開する
このリポジトリには、**すでにビルド済みのサイトが `docs/` フォルダに**入っています。別途ビルドする必要はありません。
1. このフォルダの中身を、リポジトリの一番上にそのまま上げます（ウェブからのアップロードでも可能です）。
2. Settings → Pages → Source：**Deploy from a branch**、Branch：**main**、フォルダ：**/docs** → Save。
3. 1〜2分後、`https://adminmrobo.github.io/learn-python-by-doing/` で表紙が開きます。

原稿を直したら、下記のように再ビルドして `docs/` も一緒に上げます。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 自分のパソコンでプレビューする
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## フォルダ
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 話の修正
原稿 `tools/epN_content.py` を直したあと、下記を実行するとページ・実行結果・図・ノートブックが再生成されます。文中の `⟦式⟧` の部分は、実行した数値で埋められます。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 吹き出しの書き方（マークダウン内）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安相善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
例題に出てくる店と数字はすべて作り話です。アバボットは研究室のキャラクターで、劇中のセリフは比喩にすぎず、投資の勧誘ではありません。

---

<a id="uz"></a>

# Oson ergashib, Python o'rganish

**Kafe · do‘kon · savdo markazi ma’lumotlari bilan bo‘limma-bo‘lim Python mashq daftari**

Vikikitob kabi chap menyudan bo‘lim tanlab, sahifama-sahifa bajaring. Har bo‘limda Colab kodi, haqiqiy natija, o‘qish yo‘riqnomasi, o‘zgartirib ko‘rish va bajarildi belgisi bor. Hisobchi maslahatxonasi a’zolari — Doktor, Sera, Meva pashshasi va AbaBot — oraliqda savol beradi va javob beradi.

| qism | Holat |
|---|---|
| 0-qism Boshlash (6 bo‘lim) | Tayyor |
| 1-qism Kafe Koi daftarini ochamiz (13 bo‘lim) | Tayyor |
| 2-qism Do‘kon qachon gavjud (9 bo‘lim) | Tayyor |
| 3-qism Chet ellik mehmonlarga narxni ko‘rsataylik (9 bo‘lim) | Tayyor |
| 4-qism Narxni o‘zgartirsangiz, foyda harakatlanadi (8 bo‘lim) | Tayyor |
| Yakuniy: do‘konim bir varaqda | Tayyor |

## Til

Bu seriyani koreyscha asl nusxa va 6 ta xorijiy tilda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.til-kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages ga joylash
Bu repoda **tayyor qurilgan sayt `docs/` papkasida** bor. Alohida qurish shart emas.
1. Bu papka mazmunini reponing eng yuqori qismiga shu holicha joylang (veb-yuklash ham mumkin).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, papka: **/docs** → Save.
3. 1–2 daqiqadan so‘ng `https://adminmrobo.github.io/learn-python-by-doing/` da muqova ochiladi.

Matnni tahrirlagach, quyidagicha qayta qurib, `docs/` ni birga yuklang.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Kompyuteringizda oldindan ko‘rish
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Papka
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Qismni tahrirlash
Matn `tools/epN_content.py` ni tahrirlagach, quyidagini ishga tushiring — sahifalar, natijalar, grafiklar va daftarlar qayta yaratiladi. Gapdagi `⟦formula⟧` o‘rni bajarilgan raqamlar bilan to‘ldiriladi.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Nutq pufagini qanday yozish (markdown ichida)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Muallif Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Misollardagi do'konlar va raqamlar o'ylab topilgan. AbaBot — laboratoriya personaji, sahnadagi gaplar metafora, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на практике: Python шаг за шагом

**Практикум по данным на примерах кафе, магазинов и интернет-магазинов: один раздел — один шаг кода**

Как на Викидоксе: выберите раздел в оглавлении слева и проходите страницу за страницей. В каждом разделе есть код Colab, реальный результат запуска, как его читать, что попробовать самому и чеклист. По ходу дела четверо из команды «Бухгалтерской консультации» (Доктор, Села, дрозофила и АбаБот) задают вопросы и отвечают.

| Часть | Статус |
|---|---|
| Часть 0. Начало работы (6 разделов) | Готово |
| Часть 1. Открываем бухгалтерию кафе Koi (13 разделов) | Готово |
| Часть 2. Когда в магазине у кассы больше всего народу (9 разделов) | Готово |
| Часть 3. Скажем цену иностранным гостям (9 разделов) | Готово |
| Часть 4. Меняем цену — прибыль сдвигается (8 разделов) | Готово |
| Финал. Одна страница о моём магазине | Готово |

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, или откройте плашку 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Чтобы сразу открыть нужный язык, допишите к адресу что-то вроде `?lang=en`.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Публикация на GitHub Pages
В этом репозитории **уже есть собранный сайт в папке `docs/`**. Отдельно собирать ничего не нужно.
1. Загрузите содержимое этой папки в корень репозитория как есть (можно и через веб-интерфейс).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка: **/docs** → Save.
3. Через 1–2 минуты обложка откроется по адресу `https://adminmrobo.github.io/learn-python-by-doing/`.

После правок текста пересоберите сайт, как показано ниже, и загрузите обновлённую `docs/` вместе с остальным.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Просмотр на своём компьютере
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Папка
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Правка части
Отредактируйте текст `tools/epN_content.py`, затем запустите команду ниже: страницы, результаты запусков, рисунки и блокноты пересоберутся заново. Места `⟦формула⟧` в тексте заполняются числами, полученными при запуске.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Как писать выноску с репликой (в Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Автор: Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 Все права защищены.
Магазины и цифры в примерах выдуманы. АбаБот — персонаж лаборатории, реплики персонажей — метафоры, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học Python bằng cách làm theo từng bước dễ dàng

**Sổ tay thực hành Python dữ liệu, làm theo từng mục với dữ liệu quán cà phê · cửa hàng tiện lợi · trung tâm mua sắm**

Giống như trang Wikidocs, bạn chọn mục ở mục lục bên trái và làm theo từng trang. Mỗi mục có mã Colab, kết quả chạy thật, cách đọc, gợi ý thử đổi, và ô đánh dấu hoàn thành. Bốn thành viên của Phòng Sổ Sách (Tiến sĩ · Sera · Ruồi giấm · AbaBot) sẽ hỏi và đáp xen kẽ.

| Tập | Trạng thái |
|---|---|
| Bài 0 Bắt đầu (6 mục) | Hoàn thành |
| Tập 1 Mở sổ sách của quán cà phê Koi (13 mục) | Hoàn thành |
| Tập 2 Khi nào cửa hàng tiện lợi đông khách (9 mục) | Hoàn thành |
| Tập 3 Báo giá cho khách nước ngoài (9 mục) | Hoàn thành |
| Tập 4 Đổi giá thì lợi nhuận dịch chuyển (8 mục) | Hoàn thành |
| Tổng kết Một trang về cửa hàng của bạn | Hoàn thành |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Đưa lên GitHub Pages
Repo này **đã có sẵn trang web đã dựng trong thư mục `docs/`**. Không cần dựng lại.
1. Đưa nguyên nội dung thư mục này lên đầu repo (tải lên qua web cũng được).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, thư mục: **/docs** → Save.
3. Sau 1–2 phút, trang bìa sẽ mở tại `https://adminmrobo.github.io/learn-python-by-doing/`.

Sau khi sửa nội dung, hãy dựng lại như bên dưới rồi đưa `docs/` lên cùng.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Xem trước trên máy tính của bạn
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Thư mục
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Sửa một tập
Sau khi sửa bản thảo `tools/epN_content.py`, chạy lại các lệnh dưới đây để tạo lại trang, kết quả chạy, hình và sổ tay. Chỗ `⟦công thức⟧` trong câu sẽ được điền bằng số lấy từ lần chạy.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Cách viết bong bóng lời thoại (trong markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Thiết kế Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Cửa hàng và con số trong các ví dụ đều là hư cấu. AbaBot là nhân vật của phòng thí nghiệm, lời thoại trong truyện chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Учимся на практике: Python шаг за шагом

**Практикум по данным на примерах кафе, магазинов и интернет-магазинов: один раздел — один шаг кода**

Как на Викидоксе: выберите раздел в оглавлении слева и проходите страницу за страницей. В каждом разделе есть код Colab, реальный результат запуска, как его читать, что попробовать самому и чеклист. По ходу дела четверо из команды «Бухгалтерской консультации» (Доктор, Села, дрозофила и АбаБот) задают вопросы и отвечают.

| Часть | Статус |
|---|---|
| Часть 0. Начало работы (6 разделов) | Готово |
| Часть 1. Открываем бухгалтерию кафе Koi (13 разделов) | Готово |
| Часть 2. Когда в магазине у кассы больше всего народу (9 разделов) | Готово |
| Часть 3. Скажем цену иностранным гостям (9 разделов) | Готово |
| Часть 4. Меняем цену — прибыль сдвигается (8 разделов) | Готово |
| Финал. Одна страница о моём магазине | Готово |

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, или откройте плашку 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Чтобы сразу открыть нужный язык, допишите к адресу что-то вроде `?lang=en`.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Публикация на GitHub Pages
В этом репозитории **уже есть собранный сайт в папке `docs/`**. Отдельно собирать ничего не нужно.
1. Загрузите содержимое этой папки в корень репозитория как есть (можно и через веб-интерфейс).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка: **/docs** → Save.
3. Через 1–2 минуты обложка откроется по адресу `https://adminmrobo.github.io/learn-python-by-doing/`.

После правок текста пересоберите сайт, как показано ниже, и загрузите обновлённую `docs/` вместе с остальным.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Просмотр на своём компьютере
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Папка
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Правка части
Отредактируйте текст `tools/epN_content.py`, затем запустите команду ниже: страницы, результаты запусков, рисунки и блокноты пересоберутся заново. Места `⟦формула⟧` в тексте заполняются числами, полученными при запуске.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Как писать выноску с репликой (в Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Автор: Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 Все права защищены.
Магазины и цифры в примерах выдуманы. АбаБот — персонаж лаборатории, реплики персонажей — метафоры, а не инвестиционная рекомендация.

---

<a id="en"></a>

# Learn Python by Doing

**A hands-on Python data workbook with cafe, convenience store, and shopping mall data, one section at a time**

Like a WikiDocs book, pick a section from the table of contents on the left and follow along one page at a time. Each section has Colab code, actual run results, how to read them, things to try, and a completion check. The four members of the Ledger Consultation Office (Doctor · Sera · Fruit Fly · AbaBot) ask and answer along the way.

| Ep. | Status |
|---|---|
| Ep. 0 Getting started (6 sections) | Complete |
| Ep. 1 Open Koi cafe's ledger (13 sections) | Complete |
| Ep. 2 When is the convenience store busy? (9 sections) | Complete |
| Ep. 3 Tell overseas customers the price (9 sections) | Complete |
| Ep. 4 Change the price and the profit moves (8 sections) | Complete |
| Finale: One sheet for my shop | Complete |

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Publishing to GitHub Pages
This repo **already includes the built site in the `docs/` folder**. No separate build is needed.
1. Upload this folder's contents as-is to the top of the repo (uploading via the web also works).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.
3. After 1–2 minutes, the cover opens at `https://adminmrobo.github.io/learn-python-by-doing/`.

After revising the manuscript, rebuild as below and upload `docs/` together.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Preview on your computer
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Folder
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Editing an episode
After editing the manuscript `tools/epN_content.py`, run the command below to rebuild the page, the execution results, the figures, and the notebook. The `⟦expr⟧` slots in the text are filled in with the numbers from the run.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## How to write speech bubbles (inside Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Produced by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
All shops and numbers in the examples are fictional. AbaBot is a lab character, and the lines in the story are metaphors, not investment advice.

---

<a id="zh"></a>

# 边做边学的 Python 入门

**用咖啡店、便利店、购物商场的数据，一节一节跟着做的 Python 数据练习本**

像维基文库一样，从左侧目录挑一节，一页一页跟着做。每节都有 Colab 代码、实际运行结果、阅读方法、尝试修改和完成检查；账本咨询室的四位成员（博士、Sera、果蝇、算盘宝）会在中途提问并作答。

| 集 | 状态 |
|---|---|
| 第0集 开始之前（6节） | 完成 |
| 第1集 打开咖啡店 Koi 的账本（13节） | 完成 |
| 第2集 便利店什么时候最忙（9节） | 完成 |
| 第3集 向海外客人报价（9节） | 完成 |
| 第4集 改价格，利润就会动（8节） | 完成 |
| 结课：我家店的一张纸 | 完成 |

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会自动跳转到对应语言版。如果直接以译文地址打开，则保持原样。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## 发布到 GitHub Pages
本仓库中**已经构建好的网站放在 `docs/` 文件夹**里，无需另行构建。
1. 将该文件夹的内容原样上传到仓库根目录（也可以通过网页上传）。
2. Settings → Pages → Source：**Deploy from a branch**，Branch：**main**，文件夹：**/docs** → Save。
3. 1~2 分钟后，在 `https://adminmrobo.github.io/learn-python-by-doing/` 即可打开封面。

修改原稿后，请按下面的方法重新构建，并一起上传 `docs/`。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 在自己的电脑上预览
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## 文件夹
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 修改某一集
修改原稿 `tools/epN_content.py` 后，运行下面的命令即可重新生成页面、运行结果、图表和笔记本。正文中的 `⟦式⟧` 位置会被运行得到的数字替换。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 如何写气泡对话（在 Markdown 中）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安尚善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
示例中的店铺与数字均为虚构。算盘宝是研究室角色，剧中台词仅为比喻，并非投资建议。

---

<a id="ja"></a>

# かんたんに真似しながら学ぶPython

**カフェ・コンビニ・ショッピングモールのデータで、一節ずつ手を動かして学ぶPythonデータ練習帳**

ウィキドキュメントのように左の目次から節を選び、一ページずつ進めます。各節には Colab のコード、実際の実行結果、読み方、試してみること、完了チェックがあり、帳簿相談所の仲間4人（博士・セラ・ショウジョウバエ・アバボット）が途中で質問し、答えてくれます。

| 話 | 状態 |
|---|---|
| 第0話 はじめに（6節） | 完成 |
| 第1話 カフェ Koiの帳簿を開く（13節） | 完成 |
| 第2話 コンビニはいつ忙しいのか（9節） | 完成 |
| 第3話 海外のお客さんに値段を伝えよう（9節） | 完成 |
| 第4話 値段を変えると利益が動く（8節） | 完成 |
| 締めくくり あなたのお店の1枚 | 完成 |

## 言語

このシリーズは韓国語の原文と、外国語版6種類で見ることができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま表示されます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesに公開する
このリポジトリには、**すでにビルド済みのサイトが `docs/` フォルダに**入っています。別途ビルドする必要はありません。
1. このフォルダの中身を、リポジトリの一番上にそのまま上げます（ウェブからのアップロードでも可能です）。
2. Settings → Pages → Source：**Deploy from a branch**、Branch：**main**、フォルダ：**/docs** → Save。
3. 1〜2分後、`https://adminmrobo.github.io/learn-python-by-doing/` で表紙が開きます。

原稿を直したら、下記のように再ビルドして `docs/` も一緒に上げます。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 自分のパソコンでプレビューする
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## フォルダ
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 話の修正
原稿 `tools/epN_content.py` を直したあと、下記を実行するとページ・実行結果・図・ノートブックが再生成されます。文中の `⟦式⟧` の部分は、実行した数値で埋められます。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 吹き出しの書き方（マークダウン内）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安相善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
例題に出てくる店と数字はすべて作り話です。アバボットは研究室のキャラクターで、劇中のセリフは比喩にすぎず、投資の勧誘ではありません。

---

<a id="uz"></a>

# Oson ergashib, Python o'rganish

**Kafe · do‘kon · savdo markazi ma’lumotlari bilan bo‘limma-bo‘lim Python mashq daftari**

Vikikitob kabi chap menyudan bo‘lim tanlab, sahifama-sahifa bajaring. Har bo‘limda Colab kodi, haqiqiy natija, o‘qish yo‘riqnomasi, o‘zgartirib ko‘rish va bajarildi belgisi bor. Hisobchi maslahatxonasi a’zolari — Doktor, Sera, Meva pashshasi va AbaBot — oraliqda savol beradi va javob beradi.

| qism | Holat |
|---|---|
| 0-qism Boshlash (6 bo‘lim) | Tayyor |
| 1-qism Kafe Koi daftarini ochamiz (13 bo‘lim) | Tayyor |
| 2-qism Do‘kon qachon gavjud (9 bo‘lim) | Tayyor |
| 3-qism Chet ellik mehmonlarga narxni ko‘rsataylik (9 bo‘lim) | Tayyor |
| 4-qism Narxni o‘zgartirsangiz, foyda harakatlanadi (8 bo‘lim) | Tayyor |
| Yakuniy: do‘konim bir varaqda | Tayyor |

## Til

Bu seriyani koreyscha asl nusxa va 6 ta xorijiy tilda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.til-kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages ga joylash
Bu repoda **tayyor qurilgan sayt `docs/` papkasida** bor. Alohida qurish shart emas.
1. Bu papka mazmunini reponing eng yuqori qismiga shu holicha joylang (veb-yuklash ham mumkin).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, papka: **/docs** → Save.
3. 1–2 daqiqadan so‘ng `https://adminmrobo.github.io/learn-python-by-doing/` da muqova ochiladi.

Matnni tahrirlagach, quyidagicha qayta qurib, `docs/` ni birga yuklang.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Kompyuteringizda oldindan ko‘rish
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Papka
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Qismni tahrirlash
Matn `tools/epN_content.py` ni tahrirlagach, quyidagini ishga tushiring — sahifalar, natijalar, grafiklar va daftarlar qayta yaratiladi. Gapdagi `⟦formula⟧` o‘rni bajarilgan raqamlar bilan to‘ldiriladi.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Nutq pufagini qanday yozish (markdown ichida)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Muallif Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Misollardagi do'konlar va raqamlar o'ylab topilgan. AbaBot — laboratoriya personaji, sahnadagi gaplar metafora, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на практике: Python шаг за шагом

**Практикум по данным на примерах кафе, магазинов и интернет-магазинов: один раздел — один шаг кода**

Как на Викидоксе: выберите раздел в оглавлении слева и проходите страницу за страницей. В каждом разделе есть код Colab, реальный результат запуска, как его читать, что попробовать самому и чеклист. По ходу дела четверо из команды «Бухгалтерской консультации» (Доктор, Села, дрозофила и АбаБот) задают вопросы и отвечают.

| Часть | Статус |
|---|---|
| Часть 0. Начало работы (6 разделов) | Готово |
| Часть 1. Открываем бухгалтерию кафе Koi (13 разделов) | Готово |
| Часть 2. Когда в магазине у кассы больше всего народу (9 разделов) | Готово |
| Часть 3. Скажем цену иностранным гостям (9 разделов) | Готово |
| Часть 4. Меняем цену — прибыль сдвигается (8 разделов) | Готово |
| Финал. Одна страница о моём магазине | Готово |

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, или откройте плашку 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Чтобы сразу открыть нужный язык, допишите к адресу что-то вроде `?lang=en`.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Публикация на GitHub Pages
В этом репозитории **уже есть собранный сайт в папке `docs/`**. Отдельно собирать ничего не нужно.
1. Загрузите содержимое этой папки в корень репозитория как есть (можно и через веб-интерфейс).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка: **/docs** → Save.
3. Через 1–2 минуты обложка откроется по адресу `https://adminmrobo.github.io/learn-python-by-doing/`.

После правок текста пересоберите сайт, как показано ниже, и загрузите обновлённую `docs/` вместе с остальным.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Просмотр на своём компьютере
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Папка
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Правка части
Отредактируйте текст `tools/epN_content.py`, затем запустите команду ниже: страницы, результаты запусков, рисунки и блокноты пересоберутся заново. Места `⟦формула⟧` в тексте заполняются числами, полученными при запуске.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Как писать выноску с репликой (в Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Автор: Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 Все права защищены.
Магазины и цифры в примерах выдуманы. АбаБот — персонаж лаборатории, реплики персонажей — метафоры, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học Python bằng cách làm theo từng bước dễ dàng

**Sổ tay thực hành Python dữ liệu, làm theo từng mục với dữ liệu quán cà phê · cửa hàng tiện lợi · trung tâm mua sắm**

Giống như trang Wikidocs, bạn chọn mục ở mục lục bên trái và làm theo từng trang. Mỗi mục có mã Colab, kết quả chạy thật, cách đọc, gợi ý thử đổi, và ô đánh dấu hoàn thành. Bốn thành viên của Phòng Sổ Sách (Tiến sĩ · Sera · Ruồi giấm · AbaBot) sẽ hỏi và đáp xen kẽ.

| Tập | Trạng thái |
|---|---|
| Bài 0 Bắt đầu (6 mục) | Hoàn thành |
| Tập 1 Mở sổ sách của quán cà phê Koi (13 mục) | Hoàn thành |
| Tập 2 Khi nào cửa hàng tiện lợi đông khách (9 mục) | Hoàn thành |
| Tập 3 Báo giá cho khách nước ngoài (9 mục) | Hoàn thành |
| Tập 4 Đổi giá thì lợi nhuận dịch chuyển (8 mục) | Hoàn thành |
| Tổng kết Một trang về cửa hàng của bạn | Hoàn thành |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Đưa lên GitHub Pages
Repo này **đã có sẵn trang web đã dựng trong thư mục `docs/`**. Không cần dựng lại.
1. Đưa nguyên nội dung thư mục này lên đầu repo (tải lên qua web cũng được).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, thư mục: **/docs** → Save.
3. Sau 1–2 phút, trang bìa sẽ mở tại `https://adminmrobo.github.io/learn-python-by-doing/`.

Sau khi sửa nội dung, hãy dựng lại như bên dưới rồi đưa `docs/` lên cùng.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Xem trước trên máy tính của bạn
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Thư mục
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Sửa một tập
Sau khi sửa bản thảo `tools/epN_content.py`, chạy lại các lệnh dưới đây để tạo lại trang, kết quả chạy, hình và sổ tay. Chỗ `⟦công thức⟧` trong câu sẽ được điền bằng số lấy từ lần chạy.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Cách viết bong bóng lời thoại (trong markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Thiết kế Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Cửa hàng và con số trong các ví dụ đều là hư cấu. AbaBot là nhân vật của phòng thí nghiệm, lời thoại trong truyện chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Học Python bằng cách làm theo từng bước dễ dàng

**Sổ tay thực hành Python dữ liệu, làm theo từng mục với dữ liệu quán cà phê · cửa hàng tiện lợi · trung tâm mua sắm**

Giống như trang Wikidocs, bạn chọn mục ở mục lục bên trái và làm theo từng trang. Mỗi mục có mã Colab, kết quả chạy thật, cách đọc, gợi ý thử đổi, và ô đánh dấu hoàn thành. Bốn thành viên của Phòng Sổ Sách (Tiến sĩ · Sera · Ruồi giấm · AbaBot) sẽ hỏi và đáp xen kẽ.

| Tập | Trạng thái |
|---|---|
| Bài 0 Bắt đầu (6 mục) | Hoàn thành |
| Tập 1 Mở sổ sách của quán cà phê Koi (13 mục) | Hoàn thành |
| Tập 2 Khi nào cửa hàng tiện lợi đông khách (9 mục) | Hoàn thành |
| Tập 3 Báo giá cho khách nước ngoài (9 mục) | Hoàn thành |
| Tập 4 Đổi giá thì lợi nhuận dịch chuyển (8 mục) | Hoàn thành |
| Tổng kết Một trang về cửa hàng của bạn | Hoàn thành |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Đưa lên GitHub Pages
Repo này **đã có sẵn trang web đã dựng trong thư mục `docs/`**. Không cần dựng lại.
1. Đưa nguyên nội dung thư mục này lên đầu repo (tải lên qua web cũng được).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, thư mục: **/docs** → Save.
3. Sau 1–2 phút, trang bìa sẽ mở tại `https://adminmrobo.github.io/learn-python-by-doing/`.

Sau khi sửa nội dung, hãy dựng lại như bên dưới rồi đưa `docs/` lên cùng.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Xem trước trên máy tính của bạn
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Thư mục
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Sửa một tập
Sau khi sửa bản thảo `tools/epN_content.py`, chạy lại các lệnh dưới đây để tạo lại trang, kết quả chạy, hình và sổ tay. Chỗ `⟦công thức⟧` trong câu sẽ được điền bằng số lấy từ lần chạy.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Cách viết bong bóng lời thoại (trong markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Thiết kế Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Cửa hàng và con số trong các ví dụ đều là hư cấu. AbaBot là nhân vật của phòng thí nghiệm, lời thoại trong truyện chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="en"></a>

# Learn Python by Doing

**A hands-on Python data workbook with cafe, convenience store, and shopping mall data, one section at a time**

Like a WikiDocs book, pick a section from the table of contents on the left and follow along one page at a time. Each section has Colab code, actual run results, how to read them, things to try, and a completion check. The four members of the Ledger Consultation Office (Doctor · Sera · Fruit Fly · AbaBot) ask and answer along the way.

| Ep. | Status |
|---|---|
| Ep. 0 Getting started (6 sections) | Complete |
| Ep. 1 Open Koi cafe's ledger (13 sections) | Complete |
| Ep. 2 When is the convenience store busy? (9 sections) | Complete |
| Ep. 3 Tell overseas customers the price (9 sections) | Complete |
| Ep. 4 Change the price and the profit moves (8 sections) | Complete |
| Finale: One sheet for my shop | Complete |

## Language

This series is available in the Korean original and six translations.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language files are named in the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View now |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [View now](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Publishing to GitHub Pages
This repo **already includes the built site in the `docs/` folder**. No separate build is needed.
1. Upload this folder's contents as-is to the top of the repo (uploading via the web also works).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, folder: **/docs** → Save.
3. After 1–2 minutes, the cover opens at `https://adminmrobo.github.io/learn-python-by-doing/`.

After revising the manuscript, rebuild as below and upload `docs/` together.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Preview on your computer
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Folder
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Editing an episode
After editing the manuscript `tools/epN_content.py`, run the command below to rebuild the page, the execution results, the figures, and the notebook. The `⟦expr⟧` slots in the text are filled in with the numbers from the run.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## How to write speech bubbles (inside Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Produced by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
All shops and numbers in the examples are fictional. AbaBot is a lab character, and the lines in the story are metaphors, not investment advice.

---

<a id="zh"></a>

# 边做边学的 Python 入门

**用咖啡店、便利店、购物商场的数据，一节一节跟着做的 Python 数据练习本**

像维基文库一样，从左侧目录挑一节，一页一页跟着做。每节都有 Colab 代码、实际运行结果、阅读方法、尝试修改和完成检查；账本咨询室的四位成员（博士、Sera、果蝇、算盘宝）会在中途提问并作答。

| 集 | 状态 |
|---|---|
| 第0集 开始之前（6节） | 完成 |
| 第1集 打开咖啡店 Koi 的账本（13节） | 完成 |
| 第2集 便利店什么时候最忙（9节） | 完成 |
| 第3集 向海外客人报价（9节） | 完成 |
| 第4集 改价格，利润就会动（8节） | 完成 |
| 结课：我家店的一张纸 | 完成 |

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是受支持的语言，会自动跳转到对应语言版。如果直接以译文地址打开，则保持原样。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## 发布到 GitHub Pages
本仓库中**已经构建好的网站放在 `docs/` 文件夹**里，无需另行构建。
1. 将该文件夹的内容原样上传到仓库根目录（也可以通过网页上传）。
2. Settings → Pages → Source：**Deploy from a branch**，Branch：**main**，文件夹：**/docs** → Save。
3. 1~2 分钟后，在 `https://adminmrobo.github.io/learn-python-by-doing/` 即可打开封面。

修改原稿后，请按下面的方法重新构建，并一起上传 `docs/`。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 在自己的电脑上预览
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## 文件夹
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 修改某一集
修改原稿 `tools/epN_content.py` 后，运行下面的命令即可重新生成页面、运行结果、图表和笔记本。正文中的 `⟦式⟧` 位置会被运行得到的数字替换。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 如何写气泡对话（在 Markdown 中）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安尚善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
示例中的店铺与数字均为虚构。算盘宝是研究室角色，剧中台词仅为比喻，并非投资建议。

---

<a id="ja"></a>

# かんたんに真似しながら学ぶPython

**カフェ・コンビニ・ショッピングモールのデータで、一節ずつ手を動かして学ぶPythonデータ練習帳**

ウィキドキュメントのように左の目次から節を選び、一ページずつ進めます。各節には Colab のコード、実際の実行結果、読み方、試してみること、完了チェックがあり、帳簿相談所の仲間4人（博士・セラ・ショウジョウバエ・アバボット）が途中で質問し、答えてくれます。

| 話 | 状態 |
|---|---|
| 第0話 はじめに（6節） | 完成 |
| 第1話 カフェ Koiの帳簿を開く（13節） | 完成 |
| 第2話 コンビニはいつ忙しいのか（9節） | 完成 |
| 第3話 海外のお客さんに値段を伝えよう（9節） | 完成 |
| 第4話 値段を変えると利益が動く（8節） | 完成 |
| 締めくくり あなたのお店の1枚 | 完成 |

## 言語

このシリーズは韓国語の原文と、外国語版6種類で見ることができます。

- 選び方：画面最上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで開いた場合はそのまま表示されます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開けます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesに公開する
このリポジトリには、**すでにビルド済みのサイトが `docs/` フォルダに**入っています。別途ビルドする必要はありません。
1. このフォルダの中身を、リポジトリの一番上にそのまま上げます（ウェブからのアップロードでも可能です）。
2. Settings → Pages → Source：**Deploy from a branch**、Branch：**main**、フォルダ：**/docs** → Save。
3. 1〜2分後、`https://adminmrobo.github.io/learn-python-by-doing/` で表紙が開きます。

原稿を直したら、下記のように再ビルドして `docs/` も一緒に上げます。
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## 自分のパソコンでプレビューする
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## フォルダ
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## 話の修正
原稿 `tools/epN_content.py` を直したあと、下記を実行するとページ・実行結果・図・ノートブックが再生成されます。文中の `⟦式⟧` の部分は、実行した数値で埋められます。
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## 吹き出しの書き方（マークダウン内）
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
制作 安相善（Ahn, Sang-Sun）· sangsun.ahn@gmail.com · © 2026 All rights reserved.
例題に出てくる店と数字はすべて作り話です。アバボットは研究室のキャラクターで、劇中のセリフは比喩にすぎず、投資の勧誘ではありません。

---

<a id="uz"></a>

# Oson ergashib, Python o'rganish

**Kafe · do‘kon · savdo markazi ma’lumotlari bilan bo‘limma-bo‘lim Python mashq daftari**

Vikikitob kabi chap menyudan bo‘lim tanlab, sahifama-sahifa bajaring. Har bo‘limda Colab kodi, haqiqiy natija, o‘qish yo‘riqnomasi, o‘zgartirib ko‘rish va bajarildi belgisi bor. Hisobchi maslahatxonasi a’zolari — Doktor, Sera, Meva pashshasi va AbaBot — oraliqda savol beradi va javob beradi.

| qism | Holat |
|---|---|
| 0-qism Boshlash (6 bo‘lim) | Tayyor |
| 1-qism Kafe Koi daftarini ochamiz (13 bo‘lim) | Tayyor |
| 2-qism Do‘kon qachon gavjud (9 bo‘lim) | Tayyor |
| 3-qism Chet ellik mehmonlarga narxni ko‘rsataylik (9 bo‘lim) | Tayyor |
| 4-qism Narxni o‘zgartirsangiz, foyda harakatlanadi (8 bo‘lim) | Tayyor |
| Yakuniy: do‘konim bir varaqda | Tayyor |

## Til

Bu seriyani koreyscha asl nusxa va 6 ta xorijiy tilda ko‘rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki o‘ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.til-kodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages ga joylash
Bu repoda **tayyor qurilgan sayt `docs/` papkasida** bor. Alohida qurish shart emas.
1. Bu papka mazmunini reponing eng yuqori qismiga shu holicha joylang (veb-yuklash ham mumkin).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, papka: **/docs** → Save.
3. 1–2 daqiqadan so‘ng `https://adminmrobo.github.io/learn-python-by-doing/` da muqova ochiladi.

Matnni tahrirlagach, quyidagicha qayta qurib, `docs/` ni birga yuklang.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Kompyuteringizda oldindan ko‘rish
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Papka
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Qismni tahrirlash
Matn `tools/epN_content.py` ni tahrirlagach, quyidagini ishga tushiring — sahifalar, natijalar, grafiklar va daftarlar qayta yaratiladi. Gapdagi `⟦formula⟧` o‘rni bajarilgan raqamlar bilan to‘ldiriladi.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Nutq pufagini qanday yozish (markdown ichida)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Muallif Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Misollardagi do'konlar va raqamlar o'ylab topilgan. AbaBot — laboratoriya personaji, sahnadagi gaplar metafora, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на практике: Python шаг за шагом

**Практикум по данным на примерах кафе, магазинов и интернет-магазинов: один раздел — один шаг кода**

Как на Викидоксе: выберите раздел в оглавлении слева и проходите страницу за страницей. В каждом разделе есть код Colab, реальный результат запуска, как его читать, что попробовать самому и чеклист. По ходу дела четверо из команды «Бухгалтерской консультации» (Доктор, Села, дрозофила и АбаБот) задают вопросы и отвечают.

| Часть | Статус |
|---|---|
| Часть 0. Начало работы (6 разделов) | Готово |
| Часть 1. Открываем бухгалтерию кафе Koi (13 разделов) | Готово |
| Часть 2. Когда в магазине у кассы больше всего народу (9 разделов) | Готово |
| Часть 3. Скажем цену иностранным гостям (9 разделов) | Готово |
| Часть 4. Меняем цену — прибыль сдвигается (8 разделов) | Готово |
| Финал. Одна страница о моём магазине | Готово |

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню страницы — поле выбора языка 🌐, или откройте плашку 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этом языке. Если вы зашли по адресу перевода, он откроется сразу.
- Чтобы сразу открыть нужный язык, допишите к адресу что-то вроде `?lang=en`.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Публикация на GitHub Pages
В этом репозитории **уже есть собранный сайт в папке `docs/`**. Отдельно собирать ничего не нужно.
1. Загрузите содержимое этой папки в корень репозитория как есть (можно и через веб-интерфейс).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка: **/docs** → Save.
3. Через 1–2 минуты обложка откроется по адресу `https://adminmrobo.github.io/learn-python-by-doing/`.

После правок текста пересоберите сайт, как показано ниже, и загрузите обновлённую `docs/` вместе с остальным.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Просмотр на своём компьютере
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Папка
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Правка части
Отредактируйте текст `tools/epN_content.py`, затем запустите команду ниже: страницы, результаты запусков, рисунки и блокноты пересоберутся заново. Места `⟦формула⟧` в тексте заполняются числами, полученными при запуске.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Как писать выноску с репликой (в Markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Автор: Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 Все права защищены.
Магазины и цифры в примерах выдуманы. АбаБот — персонаж лаборатории, реплики персонажей — метафоры, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học Python bằng cách làm theo từng bước dễ dàng

**Sổ tay thực hành Python dữ liệu, làm theo từng mục với dữ liệu quán cà phê · cửa hàng tiện lợi · trung tâm mua sắm**

Giống như trang Wikidocs, bạn chọn mục ở mục lục bên trái và làm theo từng trang. Mỗi mục có mã Colab, kết quả chạy thật, cách đọc, gợi ý thử đổi, và ô đánh dấu hoàn thành. Bốn thành viên của Phòng Sổ Sách (Tiến sĩ · Sera · Ruồi giấm · AbaBot) sẽ hỏi và đáp xen kẽ.

| Tập | Trạng thái |
|---|---|
| Bài 0 Bắt đầu (6 mục) | Hoàn thành |
| Tập 1 Mở sổ sách của quán cà phê Koi (13 mục) | Hoàn thành |
| Tập 2 Khi nào cửa hàng tiện lợi đông khách (9 mục) | Hoàn thành |
| Tập 3 Báo giá cho khách nước ngoài (9 mục) | Hoàn thành |
| Tập 4 Đổi giá thì lợi nhuận dịch chuyển (8 mục) | Hoàn thành |
| Tổng kết Một trang về cửa hàng của bạn | Hoàn thành |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc ở biểu ngữ 🌐 phía dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `docs/assets/chars/index.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.html) |
| English | `docs/assets/chars/index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.en.html) |
| 中文 | `docs/assets/chars/index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.zh.html) |
| 日本語 | `docs/assets/chars/index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ja.html) |
| Oʻzbekcha | `docs/assets/chars/index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.uz.html) |
| Русский | `docs/assets/chars/index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.ru.html) |
| Tiếng Việt | `docs/assets/chars/index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/learn-python-by-doing_Korean/docs/assets/chars/index.vi.html) |
<!-- /i18n:langtable -->

## Đưa lên GitHub Pages
Repo này **đã có sẵn trang web đã dựng trong thư mục `docs/`**. Không cần dựng lại.
1. Đưa nguyên nội dung thư mục này lên đầu repo (tải lên qua web cũng được).
2. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, thư mục: **/docs** → Save.
3. Sau 1–2 phút, trang bìa sẽ mở tại `https://adminmrobo.github.io/learn-python-by-doing/`.

Sau khi sửa nội dung, hãy dựng lại như bên dưới rồi đưa `docs/` lên cùng.
```bash
pip install -r requirements.txt
mkdocs build        # src/ 원고 → docs/ 사이트
```

## Xem trước trên máy tính của bạn
```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Thư mục
```
src/                  사이트 원고 (마크다운). 절 하나 = 파일 하나
docs/                 빌드된 사이트 (GitHub Pages 가 여는 폴더. 직접 고치지 않는다)
  ep0/ … ep4/, final/ 편별 페이지 (src 안)
  data/               편별 실습 zip (ep0-start.zip)
  notebooks/          편별 Colab 노트북 (ep0.ipynb)
  assets/chars/       캐릭터 그림 넣는 곳 (없으면 글자 배지)
  stylesheets/, javascripts/   말풍선 · Colab 버튼 · 완료 체크
tools/make_ep0.py     0편 데이터와 그림을 만들고 실행 결과를 확인
tools/make_ep1_data.py   1편 실습 데이터(ep1-cafe.zip)를 만든다
tools/ep1_content.py     1편 원고 (설명, 코드, 대사)
tools/make_ep2_data.py   2편 실습 데이터(ep2-cvs.zip)
tools/ep2_content.py     2편 원고
tools/make_ep3_data.py   3편 실습 데이터(ep3-shop.zip). 환율 백업은 연습용 값
tools/ep3_content.py     3편 원고
tools/ep4_content.py     4편 원고 (데이터는 1편 ep1-cafe.zip 을 다시 쓴다)
tools/build_episode.py   원고의 코드를 실제로 실행해 src/epN/*.md, 그림, 노트북, 목차를 만든다
mkdocs.yml            사이트 설정과 목차
```

## Sửa một tập
Sau khi sửa bản thảo `tools/epN_content.py`, chạy lại các lệnh dưới đây để tạo lại trang, kết quả chạy, hình và sổ tay. Chỗ `⟦công thức⟧` trong câu sẽ được điền bằng số lấy từ lần chạy.
```bash
pip install pandas==2.2.3 matplotlib openpyxl
python tools/build_episode.py 1     # 2편이면 2
mkdocs build                        # docs/ 다시 만들기
```

## Cách viết bong bóng lời thoại (trong markdown)
```html
<div class="say" data-who="asst">세라의 질문</div>
<div class="say" data-who="doc">박사의 답</div>
<div class="say" data-who="fly">초파리의 의심</div>
<div class="say" data-who="robo" data-state="success">삐빅! 맞았어!</div>   <!-- idle|thinking|confused|wrong|success -->
```

---
Thiết kế Ahn Sang-Sun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Cửa hàng và con số trong các ví dụ đều là hư cấu. AbaBot là nhân vật của phòng thí nghiệm, lời thoại trong truyện chỉ là ví von, không phải khuyến nghị đầu tư.
