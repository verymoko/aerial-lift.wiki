# Решённые ошибки
### 1—2. Первый билд на WebGL. Загрузка игры остановилась на 90%.

[Отключили сжатие](https://forum.unity.com/threads/uncaught-referenceerror-unityframework-is-not-defined-at-htmlscriptelement-script-onload-webgl.803967/page-2#post-6782027) в Player Settings → Player → Publishing Settings, но лучше не стало.

Теперь при открытии странички игры выскакивала модалка. Она содержала в себе ошибку _both async and sync fetching of the wasm failed_. [Решение](https://answers.unity.com/questions/1798970/unity-20202-webgl-both-async-and-sync-fetching-of.html). Только файл _web.config_ не понадобился
