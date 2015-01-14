## Оглавление
1. **[Сборка расширения из исходников](#Сборка-расширения-из-исходников)**
1. **[Расширенные настройки](#Расширенные-настройки)**
1. **[Функции, доступные в VkOpt-e](#Функции-доступные-в-vkopt-e)**
1. **[Класс Inj](#класс-inj)**
1. **[Принцип организации работы расширения](#Принцип-организации-работы-расширения)**
1. **[Механизм плагинов](#Механизм-плагинов)**

## Сборка расширения из исходников
1. Сначала запустить /_build.bat (/_build.sh для Linux). Скрипты из папки /source/ скопируются в папку /builds/[браузер]/
1. запустить сборку для нужного браузера из папки /builds/
 * Если у вас установлен Python, запускаем _[браузер]_pack.bat
 * Если нет, но установлен WinRAR - то тогда \_winrar_[браузер].bat
1. собранное расширение появится в папке /builds/

## Расширенные настройки
Для целей отладки расширения существуют дополнительные настройки, которые скрыты. Для их изменения нужно открыть настройки VkOpt-a, нажать на значок лупы (поиск по настройкам) и написать "extra". Флаг VK_DEBUG включает режим отладки, в этом режиме:
* если подвести курсор мыши к правому верхнему углу, то появится кнопка для открытия окна с логом VkOpt-a
* в окне краткой информации о профиле появляются поля, сообщающие, пользуется ли человек VkOpt-ом, и есть ли мобильный телефон
* что-то ещё

## Функции, доступные в VkOpt-e
##### vk_aj.get(url, callback)
Используется для кросс-доменных запросов методом GET.

`url` - полный адрес

`callback` - функция, выполняемая после запроса. Должна принимать один параметр - тело ответа.
***
##### vk_aj.post(url, parsmsObj, callback)
Используется для кросс-доменных запросов методом POST.

`url` - полный адрес

`parsmsObj` - объект, содержащий дополнительные параметры запроса

`callback` - функция, выполняемая после запроса. Должна принимать один параметр - тело ответа.
***
##### dApi.call(method, inputParams, callback, captcha)
Вызов метода [ВКонтакте API](https://vk.com/dev/methods)

`method` - название метода, например `'users.get'`

`inputParams` - объект, содержащий параметры соответствующего метода API

`callback` - возможно 3 невзаимоисключающих варианта:
* функция, выполняемая после запроса в любом случае. Может принимать три параметра: `response,response.response,response.error`
* объект, имеющий метод ok, который по сути такой же, как и функция из предыдущего пункта
* объект, имеющий метод `error(response,response.error)`, который вызывается в случае ошибки

`captcha` - логическая переменная, указывающая, показывать ли окошко ввода капчи
***

### Класс Inj
Содержит методы, позволяющие изменять код существующих функций.
Список измененных функций:
* Notifier.pushEvents (добавлен еще один аргумент для кастомных звуков)

Полезные функции:

##### Inj.Start(func,inj_code)
Вставить новый код `inj_code` в начало функции `func`

##### Inj.End(func,inj_code)
Вставить новый код `inj_code` в конец функции `func`

##### Inj.Before(func,before_str,inj_code)
Вставить новый код `inj_code` в функцию `func` перед строкой `before_str`

##### Inj.After(func,after_str,inj_code)
Вставить новый код `inj_code` в функцию `func` после строки `after_str`
***

## Принцип организации работы расширения
VkOpt состоит из двух вспомогательных скриптов, исполняемых в песочницах браузеров: background.js и content_script.js - далее "загрузчик".

Их можно считать одним целым; их основная задача - инъектировать нужные скрипты в страницы. Загрузчик срабатывает в каждой странице vk.com и в каждом фрейме на ней.

Скрипты инъектируются в контекст страницы, а не исполняются в песочнице расширения, потому что они тесно взаимодействуют со скриптами самого сайта, которые, очевидно, видно только в контексте страницы.

Есть всего два варианта набора скриптов, которые инъектирует загрузчик:

* скрипты для основной страницы (для window.top),
* и скрипты для фрейма (запускаются в каждом фрейме).

Конкретные списки скриптов можно посмотреть в начале background.js.

```JS
   packed_scripts:[
      // Набор для основной страницы.
      {
         // 1 - для window.top, 0 - для фреймов. Кто-нибудь, назовите это адекватнее!
         "in_frames":1,

         // Отвечает за время инъектирования - до или после DOMContentLoaded/Load.
         "run_at":0,

         // Можно смело сжимать эти файлы в таком порядке.
         "files":[
            "vkopt.js",
            "vk_face.js",
            "vk_lib.js",
            "vk_main.js",
            "vk_media.js",
            "vk_page.js",
            "vk_resources.js",
            "vk_settings.js",
            "vk_skinman.js",
            "vk_txtedit.js",
            "vk_users.js",
            "vklang.js"
         ],

         // Инфа для загрузчика. Назначение вполне очевидно, хотя тоже можно рефакторить.
         "domain":"vkontakte\\.ru|vk\\.com",
         "exclude":"|notifier\\.php|im_frame\\.php|about:blank|i",
         "api_enabled":true
      },

      // Набор для фреймов.
      {
         // in_frames не указано, значит, нестрого равно 0 - для фреймов.

         // Всего один файл. Тоже можно смело его сжимать.
         "files":["vk_lib.js"],

         "domain":"vkontakte\\.ru|vk\\.com|vk\\.me|userapi\\.com",
         "exclude":"|notifier\\.php|im_frame\\.php|about:blank|i"
      }      
   ]
```
## Механизм плагинов
Чтобы по всякой мелочи не править код вкопта для подключения к часто используемым местам реализован механизм плагинов. Пример кода подключения плагина к этим обработчикам вкопта:
```JS
if (!window.vkopt_plugins) vkopt_plugins={};
(function(){
   var PLUGIN_ID = 'vkmyplugin';
   var PLUGIN_NAME = 'vk my test plugin';   
   var ADDITIONAL_CSS='';

   vkopt_plugins[PLUGIN_ID]={
      Name:PLUGIN_NAME,
      css:ADDITIONAL_CSS,
   // FUNCTIONS
      init:             function();                        // При подключении плагина к Вкопту
      onLocation:       function(nav_obj,cur_module_name); // При переходе на новую страницу. nav_obj - ссылка на nav.objLoc, cur_module_name - ссылка на cur.module
      onLibFiles:       function(file_name);               // При подключении скрипта. file_name - имя файла (например, feed.js)
      onStorage :       function(command_id,command_obj);  // не реализован
      processLinks:     function(link);                    // При появлении на странице новой ссылки. link - элемент тэга 'a'.
      processNode:      function(node, is_lite);           // При появлении нового элемента (?). node - этот элемент, а если не определен, значит надо обрабатывать весь документ. is_lite - определен и истинен, когда вызов идет из vkProcessNodeLite (что значит на деле - не знаю).
      pvActions:        function(photo_data); ||  String    //PHOTOVIEWER_ACTIONS. не оч понятно
      albumActions:     function(oid,aid); || Array with items. Example  [{l:'Link1', onClick:Link1Func},{l:'Link2', onClick:Link2Func}]
      videosActions:    see "albumActions"
      vidActLinks:      function(video_data,links_array); ||  String.   video_data may contain iframe url
      onResponseAnswer: function(answer,url,params); 'answer' is array. modify only array items
      UserMenuItems:    function(uid) || string
   };
   if (window.vkopt_ready) vkopt_plugin_run(PLUGIN_ID);
})();
```