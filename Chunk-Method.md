# Chunk Method

## What does this setting do?
Av1an splits the source video into small chunks that are encoded in parallel. There are several different ways to split a video file, each with pros and cons. This option is set by `--chunk_method CHUNK_METHOD`.

## Comparison matrix

| Chunk Method | Frame accurate?    | No intermediate files? | Fast?                   | No other dependencies? |
|--------------|--------------------|------------------------|-------------------------|------------------------|
| segment      | :x:                | :x:                    | :heavy_check_mark:      | :heavy_check_mark:     |
| select       | :heavy_check_mark: | :heavy_check_mark:     | :x:                     | :heavy_check_mark:     |
| vs_ffms2     | :heavy_check_mark: | :heavy_check_mark:     | :heavy_check_mark:      | :x:                    |
| hybrid       | :heavy_check_mark: | :x:                    | :heavy_check_mark:\[1\] | :heavy_check_mark:     |

\[1\] hybrid is slightly slower

## Compatibility with other features
 - For aom reuse first pass (`--reuse_first_pass`), the chunk method must be frame accurate.

## In-depth explanation

### segment
This method uses [ffmpeg's segment muxer](https://ffmpeg.org/ffmpeg-formats.html#segment_002c-stream_005fsegment_002c-ssegment) to split a source file into different small files. The video stream from the source file is copied to the chunk files, so this consumes an additional amount of hard drive space roughly equal to the size of the source video. Since the video is copied, each chunk file must start on a keyframe. Depending on where keyframes are placed in the source, this may or may not be a scene cut frame.

### select
This method uses [ffmpeg's select filter](https://ffmpeg.org/ffmpeg-filters.html#select_002c-aselect) to only output the frames in a given chunk from the source file. This method needs to decode all frames that occur before a chunk, so for chunks near the end of a long source, this takes a long time. This method can take as much as 30% longer to complete an encode than segment on a 30 minute 30 fps video.

### vs_ffms2
This method uses [VapourSynth](http://www.vapoursynth.com/) and [FFMS2](https://github.com/FFMS/ffms2) to perform fast seeks to frames. Both of these must be installed and configured to use this method.

### hybrid
This method combines segment and select together. If a scene cut happens to have a keyframe in the source file, segment is used for that chunk. If not, a small file containing multiple chunks is generated with segment. Each individual chunk is accessed from this smaller file with select. This allows for frame accurate seeking, while limiting the number of frames that select must decode. This method takes a little longer than segment and vs_ffms2, but is no where near as slow as just select.