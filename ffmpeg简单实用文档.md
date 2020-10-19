
### FFmpeg 语法简介

Android 调用 FFmpeg 所使用的命令行最终都会转换为 **字符串数组**。

部分封装好的 FFmpeg 库允许传入**字符串**格式的命令行，但这类库都有一套字符串分割的逻辑，主要是以 **" "** (空字符)、**‘’**(单引号)、**""**(双引号)进行分割。

FFmpeg 在不同平台、以及不同 FFmpeg 库之间，支持的命令行格式略有差别，使用过程中尤其需要注意以上三种字符的使用。建议直接使用**字符串数组**格式的命令，避免因命令行中传入的参数存在空字符导致命令行分割错误。

#### 主要参数

- `-i`	设置输入文件名
- `-y`	若输出文件已存在时则覆盖文件
- `-r`	设置帧率值，默认为25，帧率即每秒显示帧数(Frames per Second，简：FPS）或“赫兹”（Hz）
- `-s`	设置画面的宽与高
- `-vn`	不处理影像，于仅针对声音做处理时使用
- `-vcodec( -c:v )`	设置影像影像编解码器，未设置时则使用与输入文件相同之编解码器
- `-ar`	设置采样率
- `-ac`	设置声音的Channel数
- `-an`	不处理声音，于仅针对影像做处理时使用。
- `-acodec ( -c:a )` 	设置声音编解码器，未设置时与影像相同，使用与输入文件相同之编解码器
- `vol`	设置音量大小，256为标准音量。（要设置成两倍音量时则输入512，依此类推。）

#### 示例

##### 分离音视频

```kotlin
fun extractVideoAudio(
    inputVideoPath: String,
    outputAudioPath: String,
    outputVideoPath: String,
    videoCode: String = "libx264"
) {
    val order =
        "-y -i $inputVideoPath -acodec copy -vn $outputAudioPath -vcodec copy -an -c:v $videoCode -r 30 $outputVideoPath"
}
```

##### 无音频的视频 和 音频 合并

```kotlin
fun combineSilentVideoAudio(
    inputVideoPath: String,
    inputAudioPath: String,
    outputVideoPath: String
) {
    val order =
        "-y -i $inputVideoPath -i $inputAudioPath -vcodec copy -acodec copy $outputVideoPath"
}
```

##### 音频视频 合并

```kotlin
fun combineVideoWithAudio(
    inputVideoPath: String,
    inputAudioPath: String,
    outputVideoPath: String
) {
    val order = "-y -i $inputVideoPath -i $inputAudioPath -filter_complex \"[0:a][1:a]amix=inputs=2:duration=longest:dropout_transition=2[amixresult]\" -map 0:v -map \"[amixresult]\" -ac 1 -c:v copy $outputVideoPath"
}
```

- -filter_complex	表示滤镜操作，对输入流的特殊处理都基于此命令

- [0:a]	其中 0 表示第几个输入文件，0 表示第一个；a 表示流的类型， a 表示音频流、v 表示视频流。因此 [1:v] 表示第 2 输入文件的视频流。

- amix 	表示 Mixes multiple audio inputs into a single output. 合并多个音频

- inputs=2	表示要处理流的数量

- duration=longest	表示合并后的时长取值类型，三种类型：longest、shortest、first。first 表示以第一个输入流为主。输入流的顺序很重要哦。

- dropout_transition=2	表示输入流结束的过渡时间

- [amixresult]	表示滤镜变换后的结果，我称之为命名空间，相当于经过变换后重新命名的变量名，以便后续使用这个变换后的结果。

-  -map	表示指定文件中的流文件进行输出。-map 0:v 表示第 1 个输入文件的视频流；

  -map [amixresult] 表示输出滤镜变换后的结果 amixresult。

当输入音频流为 pcm 格式时需在音频文件输入前添加命令 -f s16be -ac 2 -ar 8000 -acodec pcm_s16le 指定格式，即此时音频输入命令为 -f s16be -ac 2 -ar 8000 -acodec pcm_s16le -i $inputAudioPath。（这个命令理解可能有错误，但是加上这个可以处理输入流为 pcm 报错的问题）

##### 视频添加文字图片

```kotlin
fun combineViewMediumVideo(
    inputVideoPath: String,
    avatarPath: String,
    fontPath: String,
    outVideoPath: String,
    notice: String,
) {
    val filterComplexDes =
        "[0:v]drawbox=enable='gte(t,1.18)':x=261:y=156:color=white@0.76:width=300:height=64:t=100,"            .plus("drawtext=enable='gte(t,5.18)':fontfile=$fontPath:y=624:x=85:text='${notice}':fontcolor_expr='#292825':fontsize=26[vid];")
            .plus("[1:v]scale=100:-1[a];")
            .plus("[vid][a]overlay=50:818")
    val command = CommandList()
        .append("-i")
        .append(inputVideoPath)
        .append("-itsoffset")
        .append("0.5")
        .append("-i")
        .append(avatarPath)
        .append("-filter_complex")
        .append(filterComplexDes)
        .append("-c:v")
        .append("libx264")
        .append("-r")
        .append("30")
        .append("-preset")
        .append("superfast")
        .append("-x264opts")
        .append("keyint=25")
        .append(outVideoPath)
        .build()
}
```

- drawbox	表示绘制矩形
- enable='gte(t,1.18)'	表示矩形展示的时间，从 1.18 秒开始至视频结束；也可以使用 enable='between(t,1.18,15)' 指定时间段，即显示时间从 1.18 秒开始到15秒
- x、y	起始坐标
- width、height	长宽
- t=100	线宽
- drawtext	表示绘制文字
- fontfile=$fontPath	字体文件的路径
- text='${notice}'	文本
- [1:v]scale=100:-1	表示将第 2 个输入流**宽:高**进行缩放，100:- 表示宽缩放为 100 高进行相应比例缩放
- [resul_1] [resul_2]overlay=50:818	表示将 resul_2 覆盖在 resul_1 的 (50,818) 位置
- -itsoffset	表示隔几秒输入下一个文件流，即隔几秒展示
- keyint=25 表示每 25 秒 添加一个关键帧

### 注意事项

- 指定 FFmpeg 输出文件的路径时，文件所在的文件夹必须存在。
- FFmpeg 的输出路径和输入路径不能一样。
- FFmpeg 在不同平台、以及不同 FFmpeg 库之间，可能因为**‘’**(单引号)、**""**(双引号)的**缺失**或者**多余**导致命令行报错。
- 建议使用**字符串数组**格式的命令。

### mobile-ffmpeg 说明

FFmpeg 的细化功能分在不同的功能包下。

项目中使用的 FFmpeg 库是 com.arthenica:mobile-ffmpeg-full-gpl:4.3.1，

根据 mobile-ffmpeg-XXX 可以依赖有不同功能的库。

其中 x264是一个开源的[H.264/MPEG-4 AVC](https://baike.baidu.com/item/H.264%2FMPEG-4 AVC)视频编码函数库，是最好的有损视频编码器之一。

freetype 是 drawbox 的功能包。

![image-20200330153239052](https://gitee.com/CodeFlys/PicGo/raw/develop/mix_mobile-FFmpeg.png)

