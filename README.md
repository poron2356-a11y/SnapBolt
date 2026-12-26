# SnapBolt · Screenshots and screen recording for Windows

Need to show someone where to click? Press **Print Screen**, select an area and draw an arrow. Press **Enter** to copy, then paste the screenshot into your reply.

Recording a quick walkthrough? Click **Finish & Edit**, cut out the wait and add “Click Save” just as the button appears. Save the clip as a silent MP4 or GIF.

[Get SnapBolt on Microsoft Store](https://apps.microsoft.com/detail/9MTBJHKWKM43?cid=sb_github_01) · [Website](https://snapbolt.dev/en?utm_source=github&utm_campaign=issue_clip_01) · [Windows x64 downloads](https://github.com/poron2356-a11y/SnapBolt/releases/latest) · [日本語の使い方](#日本語の使い方)

[![An arrow and red box show which button saves the monthly report.](https://snapbolt.dev/assets/demo/v277/en/arrow.png)](https://snapbolt.dev/en/demo/arrow?utm_source=github&utm_campaign=issue_clip_01)

[Watch the 8-second screenshot example](https://snapbolt.dev/en/demo/arrow?utm_source=github&utm_campaign=issue_clip_01) · [Draw an arrow on a sample screenshot](https://snapbolt.dev/en/tools/screenshot-annotate?utm_source=github&utm_campaign=issue_clip_01)

## Cut a pause and add a caption

1. With SnapBolt running, press **Ctrl + Shift + R** and select an area to record.
2. Click **Finish & Edit** to keep your recording. Choose **Cut Range**, drag across the pause and click **Cut Selected Range**.
3. Choose **Subtitles** and drag across the time range for your caption. Type the text, move it into place and click **Apply Subtitle Here**.
4. Save or copy the result as a GIF or MP4.

Closing the recording bar discards the recording. A clip can contain up to 1,500 frames. At the default 12 fps that’s about 2 minutes and 5 seconds.

[![The caption “Click Save” is shown only during the selected part.](https://snapbolt.dev/assets/demo/v277/en/caption.png)](https://snapbolt.dev/en/demo/recording?t=4&utm_source=github&utm_campaign=issue_clip_01)

[Edit a 5-second clip in your browser](https://snapbolt.dev/en/screen-recorder-gif-mp4?utm_source=github&utm_campaign=issue_clip_01#try-edit) · [Watch the 14-second edit](https://snapbolt.dev/en/demo/recording?utm_source=github&utm_campaign=issue_clip_01) · [Read the steps](https://snapbolt.dev/en/blog/record-screen-to-gif-windows-11-free)

[Cut out a pause, add a caption and save a GIF](https://snapbolt.dev/en/tools/video-to-gif?utm_source=github&utm_campaign=gif_tool_01). Try the sample or open a short MP4 or WebM. Your video stays in your browser.

For longer pages, **Ctrl + Shift + L** takes a scrolling screenshot. Use **Ctrl + Shift + O** to copy text from an error message.

## What is free?

You can copy or save an unedited screenshot and record up to five seconds without points. A standard first-time Pro trial lasts seven days. After the trial, one point returns every 12 hours, up to six.

| Action | Points |
|---|---:|
| Save or copy a screenshot with arrows, boxes or numbers | 1 |
| Automatic redaction, text recognition (OCR), adding a background frame or an image stamp | 3 each |
| Capture a scrolling page or record more than five seconds | 5 each |

For recordings, the point cost depends on the length before any cuts. Pro is a one-time purchase with no point limits. See the [current plans](https://snapbolt.dev/en#pricing).

## Installation

[What changed in v2.7.9](https://github.com/poron2356-a11y/SnapBolt/releases/tag/v2.7.9) · Please update before opening capture history. This release fixes a bug that could rename or delete some images and keeps manually saved files where you put them.

Windows 10 and 11, x64. Choose the [Microsoft Store](https://apps.microsoft.com/detail/9MTBJHKWKM43?cid=sb_github_01) for Store updates. For a standalone installer or portable ZIP, open [Releases](https://github.com/poron2356-a11y/SnapBolt/releases/latest) and look under **Assets** for the files named **SnapBolt**. The desktop app is proprietary. This repository hosts documentation and downloads.

**Microsoft Store via Windows Package Manager**

```powershell
winget install --id 9MTBJHKWKM43 --source msstore
```

**Scoop**

```powershell
scoop bucket add snapbolt https://github.com/poron2356-a11y/scoop-snapbolt
scoop install snapbolt
```

## 日本語の使い方

SnapBolt（スナップボルト）は、スクショも録画も撮ったその場で編集できる、Windows用の軽いソフトです。

「どこを押せばいい？」と聞かれたら、**Print Screen** を押して範囲を囲みます。ボタンに矢印を引いて **Enter** でコピー。あとは返信欄に貼るだけです。

[矢印で返信する実演（8秒）](https://snapbolt.dev/demo/arrow?utm_source=github&utm_campaign=issue_clip_01) · [見本のスクショに矢印を引いてみる](https://snapbolt.dev/tools/screenshot-annotate?utm_source=github&utm_campaign=issue_clip_01)

動きも見せたいときは **Ctrl + Shift + R** で画面録画。**「完了・編集」** を押すと、すぐにカットやテロップ入れができます。

- **待ち時間をカット**　「区間カット」で不要な部分をドラッグし、「この区間をカット」を押します。
- **テロップを入れる**　「字幕・テロップ」で文字を出す区間をドラッグ。「ここをクリック」と入力し、位置を決めて「この場所に字幕を書き込む」を押します。

MP4かGIFで保存できます。音声は入りません。録画バーを閉じると録画は破棄されます。録画は1回1,500コマまでで、標準の毎秒12コマなら約2分5秒です。

[v2.7.9の変更点](https://github.com/poron2356-a11y/SnapBolt/releases/tag/v2.7.9)　**履歴を開く前に更新してください。** 一部の画像が改名・削除される不具合と、保存先を選んだ画像が移動する不具合を直しました。

[カットとテロップの実演（14秒）](https://snapbolt.dev/demo/recording?utm_source=github&utm_campaign=issue_clip_01) · [5秒の録画でカットとテロップを試す](https://snapbolt.dev/ja/windows-gif-recorder?utm_source=github&utm_campaign=issue_clip_01#try-edit)

[録画の待ち時間を切り、テロップを入れてGIFにする](https://snapbolt.dev/tools/video-to-gif?utm_source=github&utm_campaign=gif_tool_01)。見本のほかに、手元の短いMP4やWebMもブラウザ内で編集できます。動画はアップロードされません。

編集していないスクショの保存・コピーと、カット前の長さが5秒までの録画にはポイントを使いません。通常7日間のPro体験後は、矢印を入れた画像のコピーや保存に1ポイント、文字認識や自動モザイクなどに各3ポイント、スクロール撮影や5秒を超える録画に各5ポイント使います。12時間に1ポイント、最大6ポイントまで回復します。買い切りのProではポイントを使いません。

[日本語サイト](https://snapbolt.dev/?utm_source=github&utm_campaign=issue_clip_01) · [無料で試せるWebツール](https://snapbolt.dev/tools) · [Microsoft Store](https://apps.microsoft.com/detail/9MTBJHKWKM43?hl=ja-jp&gl=JP&cid=sb_github_01)

[掲載用の画像と動画](https://snapbolt.dev/press) · [使い方一覧](https://snapbolt.dev/guides)

## Languages

[日本語](https://snapbolt.dev/) · [English](https://snapbolt.dev/en) · [繁體中文](https://snapbolt.dev/zh-tw) · [简体中文](https://snapbolt.dev/zh-cn) · [한국어](https://snapbolt.dev/ko) · [Deutsch](https://snapbolt.dev/de) · [Español](https://snapbolt.dev/es) · [Português](https://snapbolt.dev/pt)

## Privacy and support

Screenshot editing and video export run on your PC. The app uses a network connection for functions such as licensing and update checks. See the [privacy policy](https://snapbolt.dev/privacy).

[Report an issue](https://github.com/poron2356-a11y/SnapBolt/issues) with your Windows and SnapBolt versions and the steps to reproduce it. Use sample data for screenshots. Leave out license codes and personal details.
