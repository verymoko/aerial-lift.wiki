# Свой свет

Возможно, что получится обойтить без него. Примерно в той же степени возможно, что не получится.

## Чисто кодом на ShaderLab

Если писать шейдеры на ShaderLab, то можно изменять результат вычисления встроенного света. Это не совсем свой свет, но уже открывает много возможностей. Например: <https://gamedev.stackexchange.com/questions/114232/shader-change-alpha-depending-on-light>

Причем самые главные недостатки заключаются не в ограничениях, но от того не менее неприятны:

* ShaderLab лучше всего работает с Built-in Render Pipeline, но он устарел и больше не рекомендуется.
* На ShaderLab можно писать в URP, но это не особо хорошо поддерживается (плохо документировано).
* Код ShaderLab просто менее удобен для экспериментов со стилизацией, чем графы (визуальный код) на Shader Graph.

## Shader Graph (со вставками кода на HLSL)

1. [Статья на Unity Blog.](https://blog.unity.com/technology/custom-lighting-in-shader-graph-expanding-your-graphs-in-2019) Хорошо написана, но затрагивает исключительно свет. Связанный с ней проект еще содержит translucency. Про реализацию теней молчат оба, например.
1. [Дополняющий комментарий к официальной статье.](https://medium.com/@larsbertram1?p=6a7c48008a1d) Про тени и удобные хитрости.
1. [Статья, похожая на официальную, но немного менее устаревшая и идет дальше.](https://nedmakesgames.medium.com/creating-custom-lighting-in-unitys-shader-graph-with-universal-render-pipeline-5ad442c27276) Например, она еще освещает bump mapping, тени, туман.
1. [Большой полноценный официальный проект со своим светом (наверное).](https://github.com/UnityTechnologies/open-project-1)

### Chop-chop

Наверное, лучший источник информации для этих целей.

* [Видео объясняет не только свой свет, но и дальнейшую реализацию теней, GI и рамп (toon shading).](https://youtu.be/GGTTHOpUQDE?t=72)
* [Сам проект содержит все вышеперечисленное, а так же каскады теней и световые пробы.](https://github.com/UnityTechnologies/open-project-1)
* [Вики-статья рассказывает, где конкретно найти вышеперечисленное в проекте.](https://github.com/UnityTechnologies/open-project-1/wiki/Shading-model)

Chop-chop также показывает, что какая-то из статей выше дает плохой совет, когда рекомендует перейти на Lit Master Node. (Наверное, это был хороший совет до появления Chop-chop, поскольку некоторые вещи просто не документированы. Теперь же можно использовать Chop-chop вместо документации хотя бы.)

P.S.: [Ryo Takemasa](https://www.behance.net/ryotakemasa)