# Исправленные ошибки
### 1. Загрузка игры в браузере остановилась на 90%

_Build and run_ работал, но этого недостаточно.

[Сначала отключили сжатие](https://forum.unity.com/threads/uncaught-referenceerror-unityframework-is-not-defined-at-htmlscriptelement-script-onload-webgl.803967/page-2#post-6782027) в Player Settings → Player → Publishing Settings, но это не помогло, и появилась новая ошибка. При открытии игры в браузере выскакивала модалка. Она содержала в себе ошибку _both async and sync fetching of the wasm failed_. [Включили Decompression Fallback](https://answers.unity.com/questions/1798970/unity-20202-webgl-both-async-and-sync-fetching-of.html). Файл _web.config_ не понадобился
