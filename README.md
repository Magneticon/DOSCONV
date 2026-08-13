# DOSCONV
The fastest multimedia converting solution targeting MS-DOS / Windows 3.1 on 486 / 586 / Pentium MMX

Converts picture/audio/video format to compatible formats which can be used under Windows 3.1 / MS-DOS. A custom codecs might be needed on Windows 3.1 / MS-DOS systems, Intel Indeo video codec and optionally MPEG codecs for MPEG and MP3 formats, which are possible to install on such systems.

Use of Intel Indeo 4.1 codec for non-MPEG video conversion achieve superior conversion speed and resulting video quality over often used Cinepak codec, allowing conversion of large files and their use under Windows 3.1 on Pentium MMX compatible systems.

Converter program works in Windows 2000 and newer. Requires .NET framework 3.5

<img width="1160" height="907" alt="DOSCONV" src="https://github.com/user-attachments/assets/5842d447-ec22-4c0d-a8c7-4b77736ae767" />

Note: ffmpeg.exe and vdub.exe executables must be in the same directory as DOSCONV.EXE (obtain the FFMPEG binary from the ffmpeg project and vdub.exe from it's author - version 1.10.4 of Virtual Dub was used). Intel Indeo 4.2 codec might be required to be installed on your system. And input files in non-English characters are not supported by the program (you can convert them first by using UNI2C437 program).

<img width="1687" height="964" alt="DOS" src="https://github.com/user-attachments/assets/c39f967f-3b67-4166-9bd9-d9894f6d24a0" />

**Creating backup of your multimedia files prior converting is highly encouraged, as they might be overwritten/renamed/damaged during the conversion process.**

## Detailed information:

**Video format conversion settings (MPEG):**

- Output format: mpeg
- Codec: mpeg1video
- Maximal Resolution: 320x240, 24 fps
- Video Bitrate: variable 775kb/s
- Audio Sample Rate: 22050Hz
- Audio Bitrate: 128kb/s
- Audio Codec: mp2
- Metadata are removed

FFMPEG command:

GWC.WriteLine("   {0} -%ISCUDA% -i \"{1}\" -vn -b:a 128k -ar 44100 -ac 1 -acodec mp2 \"{2}\"", FFMPEGPTH, FNEW, FNEWA);
GWC.WriteLine("   {0} -%ISCUDA% -i \"{1}\" -i \"{2}\" -c:v mpeg1video -g 15 -sc_threshold 1G -flags +cgop -filter_complex \"scale='iw*min(1,min(320/iw,240/ih))':-1:flags=lanczos,fps=24,pad=ceil(iw/4)*4:ceil(ih/4)*4\" -map_metadata -1 -r 24000/1001 -b:v 775k -minrate 750k -maxrate 800k -video_track_timescale 24k -preset veryslow -acodec copy -map 0:v -map 1:a \"{3}\"", FFMPEGPTH, FNEW, FNEWA, FNEWMTAR);        

**Video format conversion settings (AVI - Intel Indeo 4.1):**

- Output format: avi
- Codec: iv41
- Maximal Resolution: 320x240, 12 fps
- Video Bitrate: variable 775kb/s
- Audio Sample Rate: 22050Hz
- Audio Bitrate: 128kb/s
- Audio Codec: pcm_s16le
- Metadata are removed   

**Audio format conversion settings:**

- Output format: wav
- Codec: pcm_s16le
- Audio Sample Rate: 22050Hz
- Audio Bitrate: 128kb/s
- Metadata are removed

FFMPEG command:

GWC.WriteLine("   {0} -%ISCUDA% -i \"{1}\" -acodec pcm_s16le -map 0:a -ar 22050 -ac 1 -b:a 128k -map_metadata -1 \"{2}\"", FFMPEGPTH, FPTHNEW, FNEW);

**Picture format conversion settings:**

- Output format: jpg
- Pixel format: argb
- Maximal Resolution: 640x480
- Metadata are removed

FFMPEG command:

GWC.WriteLine("   {0} -%ISCUDA% -i \"{1}\" -filter_complex \"scale='iw*min(1,min(640/iw,480/ih))':-1:flags=lanczos,pad=ceil(iw/4)*4:ceil(ih/4)*4\" -pix_fmt argb -map_metadata -1 \"{2}\"", FFMPEGPTH, FPTHNEW, FNEW);

Example of the program setup will all required external programs:

<img width="1687" height="964" alt="DOS" src="https://github.com/user-attachments/assets/c361f7f8-4952-4b82-b2d0-49bb8d6d4bab" />
