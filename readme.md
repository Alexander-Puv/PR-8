# Практическая работа №8. Ресурсы. Работа с медиа-элементами
#### Изучить способы добавления и отображения графических ресурсов, научиться работать с аудио- и видеофайлами в Android-приложениях, освоить управление воспроизведением медиа-контента

Выполнил ИНС-б-о-24-1, Пузанов Александр Александрович

### Ход выполнения практической работы:
#### 1. Галерея изображений
![img.png](img.png)
![img_1.png](img_1.png)
#### 2. Видеоплеер
![img_2.png](img_2.png)
#### 3. Фоновое аудио с приоритетами
AudioActivity.java:
```java
package com.example.medialab2;

import android.content.Intent;
import android.media.MediaPlayer;
import android.os.Bundle;
import android.os.Handler;
import android.widget.Button;

import androidx.appcompat.app.AppCompatActivity;

public class AudioActivity extends AppCompatActivity {

    public static MediaPlayer mediaPlayer;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_audio);

        Button btnPics = findViewById(R.id.btnPics);
        Button btnVideo = findViewById(R.id.btnVideo);

        if (mediaPlayer == null) {
            mediaPlayer = MediaPlayer.create(this, R.raw.audio_sample);
            mediaPlayer.setLooping(true);
        }

        if (!mediaPlayer.isPlaying()) {
            mediaPlayer.start();
        }

        btnPics.setOnClickListener(v -> {
            Intent intent = new Intent(AudioActivity.this, MainActivity.class);
            startActivity(intent);
        });
        btnVideo.setOnClickListener(v -> {
            Intent intent = new Intent(AudioActivity.this, VideoActivity.class);
            startActivity(intent);
        });
    }

    public static void pauseAudio() {
        if (mediaPlayer != null && mediaPlayer.isPlaying()) {
            mediaPlayer.pause();
        }
    }

    public static void resumeAudioWithDelay() {
        new Handler().postDelayed(() -> {
            if (mediaPlayer != null && !mediaPlayer.isPlaying()) {
                mediaPlayer.start();
            }
        }, 1500);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
    }
}
```
#### 4. Добавление SeekBar и Timer
```java
package com.example.medialab2;

import android.content.Intent;
import android.media.MediaPlayer;
import android.os.Bundle;
import android.os.Handler;
import android.widget.Button;
import android.widget.SeekBar;

import androidx.appcompat.app.AppCompatActivity;

import java.util.Timer;
import java.util.TimerTask;

public class AudioActivity extends AppCompatActivity {

    public static MediaPlayer mediaPlayer;

    private SeekBar seekBarAudio;
    private Timer timer;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_audio);

        Button btnPics = findViewById(R.id.btnPics);
        Button btnVideo = findViewById(R.id.btnVideo);
        seekBarAudio = findViewById(R.id.seekBarAudio);

        if (mediaPlayer == null) {
            mediaPlayer = MediaPlayer.create(this, R.raw.audio_sample);
            mediaPlayer.setLooping(true);
        }

        if (!mediaPlayer.isPlaying()) {
            mediaPlayer.start();
        }

        seekBarAudio.setMax(mediaPlayer.getDuration());
        seekBarAudio.setProgress(mediaPlayer.getCurrentPosition());

        seekBarAudio.setOnSeekBarChangeListener(
                new SeekBar.OnSeekBarChangeListener() {
                    @Override
                    public void onProgressChanged(
                            SeekBar seekBar,
                            int progress,
                            boolean fromUser
                    ) {
                        if (fromUser && mediaPlayer != null) {
                            mediaPlayer.seekTo(progress);
                        }
                    }

                    @Override
                    public void onStartTrackingTouch(SeekBar seekBar) {
                    }

                    @Override
                    public void onStopTrackingTouch(SeekBar seekBar) {
                    }
                }
        );

        timer = new Timer();
        timer.schedule(new TimerTask() {
            @Override
            public void run() {
                runOnUiThread(() -> {
                    if (mediaPlayer != null) {
                        seekBarAudio.setProgress(
                                mediaPlayer.getCurrentPosition()
                        );
                    }
                });
            }
        }, 0, 1000);

        btnPics.setOnClickListener(v -> {
            Intent intent =
                    new Intent(AudioActivity.this, MainActivity.class);
            startActivity(intent);
        });

        btnVideo.setOnClickListener(v -> {
            Intent intent =
                    new Intent(AudioActivity.this, VideoActivity.class);
            startActivity(intent);
        });
    }

    public static void pauseAudio() {
        if (mediaPlayer != null && mediaPlayer.isPlaying()) {
            mediaPlayer.pause();
        }
    }

    public static void resumeAudioWithDelay() {
        new Handler().postDelayed(() -> {
            if (mediaPlayer != null && !mediaPlayer.isPlaying()) {
                mediaPlayer.start();
            }
        }, 1500);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();

        if (timer != null) {
            timer.cancel();
        }
    }
}
```
![img_3.png](img_3.png)
### Контрольные вопросы:
1. Типы ресурсов в Android
- drawable - изображения (png, jpg, xml)
- raw - любые файлы (mp3, mp4, txt)
- values - строки, цвета, стили, массивы
2. Добавление изображения в ImageView

- Из ресурсов:
imageView.setImageResource(R.drawable.image1);
- Из файловой системы:
imageView.setImageURI(Uri.fromFile(file));
3. MediaPlayer жизненный цикл
Состояния: Idle -> Initialized -> Prepared -> Started -> Paused -> Stopped -> Released
```java
MediaPlayer mp = MediaPlayer.create(this, R.raw.audio);
mp.start();
mp.pause();
mp.release();
```
4. AudioManager
Используется для управления громкостью.

Получение:

AudioManager audioManager = (AudioManager) getSystemService(AUDIO_SERVICE);

Изменение громкости:

audioManager.setStreamVolume(AudioManager.STREAM_MUSIC, 5, 0);

5. VideoView и MediaController
- VideoView - проигрывает видео
- MediaController - кнопки (play, pause, seek)

Использование:
```java
videoView.setVideoURI(uri);
videoView.setMediaController(new MediaController(this));
videoView.start();
```
6. Почему runOnUiThread()? Потому что TimerTask работает в фоновом потоке, а UI можно менять только в главном потоке.
7. Зацикливание аудио

mediaPlayer.setLooping(true);

8. Разрешения для медиа (внешняя память)

Для отображения изображений используется виджет ImageView. Существует несколько способов установить изображение:
- Из ресурсов drawable: android:src="@drawable/my_image" в XML или imageView.setImageResource(R.drawable.my_image); в коде.
- Из файла на устройстве: с использованием BitmapFactory и указанием пути к файлу.

Для доступа к файлам на внешнем хранилище необходимо запросить соответствующее разрешение (в новых версиях Android — READ_EXTERNAL_STORAGE или READ_MEDIA_IMAGES для Android 13+).