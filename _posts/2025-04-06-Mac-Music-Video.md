---
layout: post
title: Mac 影音
tag: life
update: 2025-03-30
---

<a class="top-link hide" href="#" id="js-top">↑</a>


## 下载磁力链接

可使用 μTorrent 等软件下载磁力链接文件。

Q: What's the difference between a torrent file and a magnet link? \
A: A torrent file is a small file that contains metadata about the files to be shared, and a magnet link is a hyperlink that contains the same metadata as a torrent file, but in a more compact format. You don't need to download a torrent file to start downloading the files, you can simply click on the magnet link. In other words, a magnet link is a more convenient way to share files using the BitTorrent protocol.

**Useful repos:**

- [磁力熊](https://www.cilixiong.org)
- [YTS](https://yts.unblockninja.com)
- [1337x](https://www.1337x.to/home/)
- [EXT](https://ext.to)


### μTorrent

左侧菜单栏选择 Torrents > 点击左上角的 `Add Torrent +` 图标 > 粘贴磁力链接 > 点击 OK 即可开始下载。

- 添加下载路径
- 添加磁力链的时候会有预览，磁力链接里包含的文件，可以选择需要下载的文件。
- 添加磁力链接之后，可能需要等几分钟，μTorrent 才会开始下载。
  - 如果下载过程卡住不动，可以删除重新添加磁力链接。
  - 下载的速度只能说比百度网盘快多了，但是也就那样，速度不稳定，时快时慢。但总算能下载下来。
  
    一开始会非常慢，后面链接稳定后，会逐渐提速。一个优点是电脑休眠不影响下载。

Q: What is the `.nfo` file that comes with some torrent downloads? \
A: An NFO (abbr. for information) file is a plain text file that provides metadata and information about a related file or software, often containing release details, credits, ASCII art, or system information.

___

<a id="flac"></a>

## 无损音乐 flac

To play `.flac` files on Mac Music, convert it to ALAC (`.m4a`) first using `ffmpeg` command:

```bash
# Convert a single .flac file to .m4a (ALAC format)
ffmpeg -y -i "input.flac" -vn -c:a alac "output.m4a"

# Convert all .flac files in the current directory to .m4a (ALAC format) in batch
for f in *.flac; do ffmpeg -y -i "$f" -vn -c:a alac "${f%.flac}.m4a"; done
```

From mp4 to m4a:

```bash
ffmpeg -i input.mp4 -vn -c:a alac output.m4a
```

From mp4 to mp3:

```bash
ffmpeg -i input.mp4 -vn -c:a libmp3lame -q:a 0 output.mp3
```

Options:

- `-vn`: strip video
- `-c:a <encoder>`: specify audio encoder, e.g., `libmp3lame` for mp3, `alac` for ALAC
- `-q:a 0`: best quality for mp3



### 歌词

歌曲保存建议保存为 `歌手 - 歌曲名.mp3` 的文件名

iPhone 上可以显示离线歌词的 app: One Player (89 kr) 还行，支持加载本地 `.lrc` 歌词文件，wifi 传输歌词文件到手机。缺点是没有自动搜索歌词功能，必须手动下载歌词文件。


**下载资源库**

- [LyricsX](https://github.com/ddddxxx/LyricsX) 可搭配 Music.app 显示歌词。
  
  支持在线搜索歌词或者加载本地 `.lrc` 歌词文件。本地 `.lrc` 准确率更高。

  打开 Music.app 播放音乐，打开 LyricsX 显示歌词窗口，拖拽添加 `.lrc` 歌词文件，歌词就会滚动显示出来了。歌词会自动添加到 `~/Music/LyricsX` 文件夹。

  如果自动搜索的歌词不准确，可以选择不同的歌词版本，双击可预览歌词是否与你的歌曲匹配。歌曲播放过后，你选择的歌词会自动保存到 `~/Music/LyricsX` 文件夹，下一次播放同一首歌就会自动加载了。

  歌词会自动命名为 `歌曲名 - 歌手.lrcx`。

- 网页端 [lrclib](https://lrclib.net)
  
  从 <https://lrclib.net> 复制粘贴歌词到文本文件，保存为 `.lrc` 格式。

- [酷歌词](https://www.kugeci.com)

- 下载歌词 app
  
  LDDC: <https://github.com/chenmozhijin/LDDC>
  
  [使用说明](https://github.com/chenmozhijin/LDDC/wiki/使用方法)

--------------------------------------------------------------------------------

## Bilibili

**自动播放下一个视频**

播放器右下角【⚙️设置】→ 更多播放设置 → 播放方式选择 "自动切集"

<img src="{{site.baseurl}}/images/自动播放.png" alt="" style="display: block; margin-right: auto; margin-left: auto; zoom:80%;" />



--------------------------------------------------------------------------------