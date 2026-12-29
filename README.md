Last updated: 2026-12-06

# مكتبة pins للغة APL

مكتبة pins للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pins`.

## التثبيت

```
عمار مكتبة تحميل pins
```

أو من داخل مشروعك:

```apl
استورد pins
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pins`، فلازم تكون متسطبة:

```
pip install pins
```

## الكلمات اللي بتضيفها

**224 عنصراً عربياً** (الدوال: 208، الثوابت: 16).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بينس_إعداد_جلب_الو_بيكل_اقرأ` | `pins.config.get_allow_pickle_read` | دالة |
| `بينس_إعداد_جلب_الو_رسك_شورت_اسم` | `pins.config.get_allow_rsc_short_name` | دالة |
| `بينس_إعداد_جلب_بيانات_دير` | `pins.config.get_data_dir` | دالة |
| `بينس_إعداد_جلب_ذاكرة_مؤقتة_دير` | `pins.config.get_cache_dir` | دالة |
| `بينس_إعداد_جلب_فيتور_بريفيو` | `pins.config.get_feature_preview` | دالة |
| `بينس_بوردس_I_ملف_سيستيم` | `pins.boards.IFileSystem` | دالة |
| `بينس_بوردس_I_ملف_سيستيم_افتح` | `pins.boards.IFileSystem.open` | دالة |
| `بينس_بوردس_I_ملف_سيستيم_بوت` | `pins.boards.IFileSystem.put` | دالة |
| `بينس_بوردس_I_ملف_سيستيم_جلب` | `pins.boards.IFileSystem.get` | دالة |
| `بينس_بوردس_I_ملف_سيستيم_رم` | `pins.boards.IFileSystem.rm` | دالة |
| `بينس_بوردس_I_ملف_سيستيم_لس` | `pins.boards.IFileSystem.ls` | دالة |
| `بينس_بوردس_I_ملف_سيستيم_معلومات` | `pins.boards.IFileSystem.info` | دالة |
| `بينس_بوردس_I_ملف_سيستيم_مكدير` | `pins.boards.IFileSystem.mkdir` | دالة |
| `بينس_بوردس_I_ملف_سيستيم_يكسيستس` | `pins.boards.IFileSystem.exists` | دالة |
| `بينس_بوردس_أساس_بورد` | `pins.boards.BaseBoard` | دالة |
| `بينس_بوردس_أساس_بورد_بريبار_بين_فيرسيون` | `pins.boards.BaseBoard.prepare_pin_version` | دالة |
| `بينس_بوردس_أساس_بورد_بين_احذف` | `pins.boards.BaseBoard.pin_delete` | دالة |
| `بينس_بوردس_أساس_بورد_بين_اقرأ` | `pins.boards.BaseBoard.pin_read` | دالة |
| `بينس_بوردس_أساس_بورد_بين_اكتب` | `pins.boards.BaseBoard.pin_write` | دالة |
| `بينس_بوردس_أساس_بورد_بين_بروس` | `pins.boards.BaseBoard.pin_browse` | دالة |
| `بينس_بوردس_أساس_بورد_بين_دونلود` | `pins.boards.BaseBoard.pin_download` | دالة |
| `بينس_بوردس_أساس_بورد_بين_سيرتش` | `pins.boards.BaseBoard.pin_search` | دالة |
| `بينس_بوردس_أساس_بورد_بين_فيتش` | `pins.boards.BaseBoard.pin_fetch` | دالة |
| `بينس_بوردس_أساس_بورد_بين_فيرسيون_احذف` | `pins.boards.BaseBoard.pin_version_delete` | دالة |
| `بينس_بوردس_أساس_بورد_بين_فيرسيونس` | `pins.boards.BaseBoard.pin_versions` | دالة |
| `بينس_بوردس_أساس_بورد_بين_فيرسيونس_برون` | `pins.boards.BaseBoard.pin_versions_prune` | دالة |
| `بينس_بوردس_أساس_بورد_بين_قائمة` | `pins.boards.BaseBoard.pin_list` | دالة |
| `بينس_بوردس_أساس_بورد_بين_ميتا` | `pins.boards.BaseBoard.pin_meta` | دالة |
| `بينس_بوردس_أساس_بورد_بين_وبلود` | `pins.boards.BaseBoard.pin_upload` | دالة |
| `بينس_بوردس_أساس_بورد_بين_يكسيستس` | `pins.boards.BaseBoard.pin_exists` | دالة |
| `بينس_بوردس_أساس_بورد_رتّب_بين_فيرسيونس` | `pins.boards.BaseBoard.sort_pin_versions` | دالة |
| `بينس_بوردس_أساس_بورد_فاليدات_بين_اسم` | `pins.boards.BaseBoard.validate_pin_name` | دالة |
| `بينس_بوردس_أساس_بورد_كونستروكت_مسار` | `pins.boards.BaseBoard.construct_path` | دالة |
| `بينس_بوردس_أساس_بورد_كيب_فينال_مسار_كومبونينت` | `pins.boards.BaseBoard.keep_final_path_component` | دالة |
| `بينس_بوردس_أساس_بورد_مسار_إلى_بين` | `pins.boards.BaseBoard.path_to_pin` | دالة |
| `بينس_بوردس_أساس_بورد_مسار_إلى_ديبلوي_فيرسيون` | `pins.boards.BaseBoard.path_to_deploy_version` | دالة |
| `بينس_بوردس_بورد_ديبارس` | `pins.boards.board_deparse` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت` | `pins.boards.BoardRsConnect` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_بريبار_بين_فيرسيون` | `pins.boards.BoardRsConnect.prepare_pin_version` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_بين_اكتب` | `pins.boards.BoardRsConnect.pin_write` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_بين_سيرتش` | `pins.boards.BoardRsConnect.pin_search` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_بين_فيرسيون_احذف` | `pins.boards.BoardRsConnect.pin_version_delete` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_بين_فيرسيونس_برون` | `pins.boards.BoardRsConnect.pin_versions_prune` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_بين_قائمة` | `pins.boards.BoardRsConnect.pin_list` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_رتّب_بين_فيرسيونس` | `pins.boards.BoardRsConnect.sort_pin_versions` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_فاليدات_بين_اسم` | `pins.boards.BoardRsConnect.validate_pin_name` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_كونستروكت_مسار` | `pins.boards.BoardRsConnect.construct_path` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_مسار_إلى_بين` | `pins.boards.BoardRsConnect.path_to_pin` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_مسار_إلى_ديبلوي_فيرسيون` | `pins.boards.BoardRsConnect.path_to_deploy_version` | دالة |
| `بينس_بوردس_بورد_رس_كونيكت_وسير_اسم` | `pins.boards.BoardRsConnect.user_name` | دالة |
| `بينس_بوردس_بورد_مانوال` | `pins.boards.BoardManual` | دالة |
| `بينس_بوردس_بورد_مانوال_بين_دونلود` | `pins.boards.BoardManual.pin_download` | دالة |
| `بينس_بوردس_بورد_مانوال_بين_فيرسيونس` | `pins.boards.BoardManual.pin_versions` | دالة |
| `بينس_بوردس_بورد_مانوال_بين_قائمة` | `pins.boards.BoardManual.pin_list` | دالة |
| `بينس_بوردس_بورد_مانوال_بين_ميتا` | `pins.boards.BoardManual.pin_meta` | دالة |
| `بينس_بوردس_بورد_مانوال_كونستروكت_مسار` | `pins.boards.BoardManual.construct_path` | دالة |
| `بينس_داتابريكس_فس_داتابريكس_فس` | `pins.databricks.fs.DatabricksFs` | دالة |
| `بينس_داتابريكس_فس_داتابريكس_فس_افتح` | `pins.databricks.fs.DatabricksFs.open` | دالة |
| `بينس_داتابريكس_فس_داتابريكس_فس_بوت` | `pins.databricks.fs.DatabricksFs.put` | دالة |
| `بينس_داتابريكس_فس_داتابريكس_فس_جلب` | `pins.databricks.fs.DatabricksFs.get` | دالة |
| `بينس_داتابريكس_فس_داتابريكس_فس_رم` | `pins.databricks.fs.DatabricksFs.rm` | دالة |
| `بينس_داتابريكس_فس_داتابريكس_فس_لس` | `pins.databricks.fs.DatabricksFs.ls` | دالة |
| `بينس_داتابريكس_فس_داتابريكس_فس_مكدير` | `pins.databricks.fs.DatabricksFs.mkdir` | دالة |
| `بينس_داتابريكس_فس_داتابريكس_فس_يكسيستس` | `pins.databricks.fs.DatabricksFs.exists` | دالة |
| `بينس_دريفيرس_افتراضي_تيتل` | `pins.drivers.default_title` | دالة |
| `بينس_دريفيرس_حمّل_بيانات` | `pins.drivers.load_data` | دالة |
| `بينس_دريفيرس_حمّل_مسار` | `pins.drivers.load_path` | دالة |
| `بينس_دريفيرس_حمّل_ملف` | `pins.drivers.load_file` | دالة |
| `بينس_دريفيرس_ساف_بيانات` | `pins.drivers.save_data` | دالة |
| `بينس_ذاكرة_مؤقتة_احذف_فيرسيون` | `pins.cache.delete_version` | دالة |
| `بينس_ذاكرة_مؤقتة_بروتوكول_إلى_نص` | `pins.cache.protocol_to_string` | دالة |
| `بينس_ذاكرة_مؤقتة_برومبت_ذاكرة_مؤقتة_برون` | `pins.cache.prompt_cache_prune` | دالة |
| `بينس_ذاكرة_مؤقتة_بريفيكس_ذاكرة_مؤقتة` | `pins.cache.prefix_cache` | دالة |
| `بينس_ذاكرة_مؤقتة_بينس_اكسيس_وقت_ذاكرة_مؤقتة` | `pins.cache.PinsAccessTimeCache` | دالة |
| `بينس_ذاكرة_مؤقتة_بينس_اكسيس_وقت_ذاكرة_مؤقتة_مابير` | `pins.cache.PinsAccessTimeCacheMapper` | دالة |
| `بينس_ذاكرة_مؤقتة_بينس_اكسيس_وقت_ذاكرة_مؤقتة_هاش_اسم` | `pins.cache.PinsAccessTimeCache.hash_name` | دالة |
| `بينس_ذاكرة_مؤقتة_بينس_ذاكرة_مؤقتة` | `pins.cache.PinsCache` | دالة |
| `بينس_ذاكرة_مؤقتة_بينس_ذاكرة_مؤقتة_هاش_اسم` | `pins.cache.PinsCache.hash_name` | دالة |
| `بينس_ذاكرة_مؤقتة_بينس_رسك_ذاكرة_مؤقتة_مابير` | `pins.cache.PinsRscCacheMapper` | دالة |
| `بينس_ذاكرة_مؤقتة_بينس_ورل_ذاكرة_مؤقتة` | `pins.cache.PinsUrlCache` | دالة |
| `بينس_ذاكرة_مؤقتة_بينس_ورل_ذاكرة_مؤقتة_هاش_اسم` | `pins.cache.PinsUrlCache.hash_name` | دالة |
| `بينس_ذاكرة_مؤقتة_تاوتش_اكسيس_وقت` | `pins.cache.touch_access_time` | دالة |
| `بينس_ذاكرة_مؤقتة_ديسك_وساج` | `pins.cache.disk_usage` | دالة |
| `بينس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_برون` | `pins.cache.cache_prune` | دالة |
| `بينس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_برونير` | `pins.cache.CachePruner` | دالة |
| `بينس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_برونير_برون` | `pins.cache.CachePruner.prune` | دالة |
| `بينس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_برونير_شاولد_برون_فيرسيون` | `pins.cache.CachePruner.should_prune_version` | دالة |
| `بينس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_برونير_فيرسيونس` | `pins.cache.CachePruner.versions` | دالة |
| `بينس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_برونير_ولد_فيرسيونس` | `pins.cache.CachePruner.old_versions` | دالة |
| `بينس_ذاكرة_مؤقتة_ذاكرة_مؤقتة_معلومات` | `pins.cache.cache_info` | دالة |
| `بينس_ذاكرة_مؤقتة_هاش_مابير` | `pins.cache.HashMapper` | دالة |
| `بينس_رسكونيكت_ابي_أساس_ينتيتي` | `pins.rsconnect.api.BaseEntity` | دالة |
| `بينس_رسكونيكت_ابي_باجيناتيد` | `pins.rsconnect.api.Paginated` | دالة |
| `بينس_رسكونيكت_ابي_بوندل` | `pins.rsconnect.api.Bundle` | دالة |
| `بينس_رسكونيكت_ابي_بوندل_جلب_اسم` | `pins.rsconnect.api.Bundle.get_name` | دالة |
| `بينس_رسكونيكت_ابي_بوندل_جلب_يد` | `pins.rsconnect.api.Bundle.get_id` | دالة |
| `بينس_رسكونيكت_ابي_تاسك` | `pins.rsconnect.api.Task` | دالة |
| `بينس_رسكونيكت_ابي_تاسك_جلب_اسم` | `pins.rsconnect.api.Task.get_name` | دالة |
| `بينس_رسكونيكت_ابي_تاسك_جلب_يد` | `pins.rsconnect.api.Task.get_id` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي` | `pins.rsconnect.api.RsConnectApi` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_إنشاء_وسير` | `pins.rsconnect.api.RsConnectApi.create_user` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_احذف_كونتينت_بوندل` | `pins.rsconnect.api.RsConnectApi.delete_content_bundle` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_احذف_كونتينت_عنصر` | `pins.rsconnect.api.RsConnectApi.delete_content_item` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_باتش_كونتينت_عنصر` | `pins.rsconnect.api.RsConnectApi.patch_content_item` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_بوست_كونتينت_بوندل` | `pins.rsconnect.api.RsConnectApi.post_content_bundle` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_بوست_كونتينت_عنصر` | `pins.rsconnect.api.RsConnectApi.post_content_item` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_بوست_كونتينت_عنصر_ديبلوي` | `pins.rsconnect.api.RsConnectApi.post_content_item_deploy` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_بول_تاسكس` | `pins.rsconnect.api.RsConnectApi.poll_tasks` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_جلب_تاسكس` | `pins.rsconnect.api.RsConnectApi.get_tasks` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_جلب_كونتينت` | `pins.rsconnect.api.RsConnectApi.get_content` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_جلب_كونتينت_بوندل` | `pins.rsconnect.api.RsConnectApi.get_content_bundle` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_جلب_كونتينت_بوندل_ارتشيف` | `pins.rsconnect.api.RsConnectApi.get_content_bundle_archive` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_جلب_كونتينت_بوندليس` | `pins.rsconnect.api.RsConnectApi.get_content_bundles` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_جلب_كونتينت_عنصر` | `pins.rsconnect.api.RsConnectApi.get_content_item` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_جلب_وسير` | `pins.rsconnect.api.RsConnectApi.get_user` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_جلب_وسيرس` | `pins.rsconnect.api.RsConnectApi.get_users` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_خطأ` | `pins.rsconnect.api.RsConnectApiError` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_ريكويست_خطأ` | `pins.rsconnect.api.RsConnectApiRequestError` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_كويري` | `pins.rsconnect.api.RsConnectApi.query` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_كويري_ف_1` | `pins.rsconnect.api.RsConnectApi.query_v1` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_ميسك_بينج` | `pins.rsconnect.api.RsConnectApi.misc_ping` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_ميسك_جلب_ابليكاتيونس` | `pins.rsconnect.api.RsConnectApi.misc_get_applications` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_ميسك_جلب_كونتينت_بوندل_ملف` | `pins.rsconnect.api.RsConnectApi.misc_get_content_bundle_file` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_ميسينج_كونتينت_خطأ` | `pins.rsconnect.api.RsConnectApiMissingContentError` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_نتيجة_خطأ` | `pins.rsconnect.api.RsConnectApiResultError` | دالة |
| `بينس_رسكونيكت_ابي_رس_كونيكت_ابي_والك_باجيناتيد_وفسيتس` | `pins.rsconnect.api.RsConnectApi.walk_paginated_offsets` | دالة |
| `بينس_رسكونيكت_ابي_كونتينت` | `pins.rsconnect.api.Content` | دالة |
| `بينس_رسكونيكت_ابي_كونتينت_جلب_اسم` | `pins.rsconnect.api.Content.get_name` | دالة |
| `بينس_رسكونيكت_ابي_كونتينت_جلب_يد` | `pins.rsconnect.api.Content.get_id` | دالة |
| `بينس_رسكونيكت_ابي_لوجين_كونيكت_ابي` | `pins.rsconnect.api.LoginConnectApi` | دالة |
| `بينس_رسكونيكت_ابي_لوجين_كونيكت_ابي_إنشاء_ابي_مفتاح` | `pins.rsconnect.api.LoginConnectApi.create_api_key` | دالة |
| `بينس_رسكونيكت_ابي_لوجين_كونيكت_ابي_لوجين` | `pins.rsconnect.api.LoginConnectApi.login` | دالة |
| `بينس_رسكونيكت_ابي_وسير` | `pins.rsconnect.api.User` | دالة |
| `بينس_رسكونيكت_ابي_وسير_جلب_اسم` | `pins.rsconnect.api.User.get_name` | دالة |
| `بينس_رسكونيكت_ابي_وسير_جلب_يد` | `pins.rsconnect.api.User.get_id` | دالة |
| `بينس_رسكونيكت_فس_بوندل_مسار` | `pins.rsconnect.fs.BundlePath` | دالة |
| `بينس_رسكونيكت_فس_بوندل_ملف_مسار` | `pins.rsconnect.fs.BundleFilePath` | دالة |
| `بينس_رسكونيكت_فس_بين_بوندل_مانيفيست` | `pins.rsconnect.fs.PinBundleManifest` | دالة |
| `بينس_رسكونيكت_فس_بين_بوندل_مانيفيست_أضف_مانيفيست_إلى_ديريكتوري` | `pins.rsconnect.fs.PinBundleManifest.add_manifest_to_directory` | دالة |
| `بينس_رسكونيكت_فس_بين_بوندل_مانيفيست_إلى_قاموس` | `pins.rsconnect.fs.PinBundleManifest.to_dict` | دالة |
| `بينس_رسكونيكت_فس_بين_بوندل_مانيفيست_فروم_ديريكتوري` | `pins.rsconnect.fs.PinBundleManifest.from_directory` | دالة |
| `بينس_رسكونيكت_فس_بين_بوندل_مانيفيست_ميتاداتا` | `pins.rsconnect.fs.PinBundleManifestMetadata` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس` | `pins.rsconnect.fs.RsConnectFs` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_افتح` | `pins.rsconnect.fs.RsConnectFs.open` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_بارس_مسار` | `pins.rsconnect.fs.RsConnectFs.parse_path` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_بوت` | `pins.rsconnect.fs.RsConnectFs.put` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_جلب` | `pins.rsconnect.fs.RsConnectFs.get` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_جلب_ملف` | `pins.rsconnect.fs.RsConnectFs.get_file` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_رم` | `pins.rsconnect.fs.RsConnectFs.rm` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_لس` | `pins.rsconnect.fs.RsConnectFs.ls` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_معلومات` | `pins.rsconnect.fs.RsConnectFs.info` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_مكدير` | `pins.rsconnect.fs.RsConnectFs.mkdir` | دالة |
| `بينس_رسكونيكت_فس_رس_كونيكت_فس_يكسيستس` | `pins.rsconnect.fs.RsConnectFs.exists` | دالة |
| `بينس_رسكونيكت_فس_كونتينت_مسار` | `pins.rsconnect.fs.ContentPath` | دالة |
| `بينس_رسكونيكت_فس_وسير_مسار` | `pins.rsconnect.fs.UserPath` | دالة |
| `بينس_رسكونيكت_فس_وسير_مسار_مسار_إلى_فيلد` | `pins.rsconnect.fs.UserPath.path_to_field` | دالة |
| `بينس_رسكونيكت_فس_يمبتي_مسار` | `pins.rsconnect.fs.EmptyPath` | دالة |
| `بينس_فيرسيونس_جويس_فيرسيون` | `pins.versions.guess_version` | دالة |
| `بينس_فيرسيونس_فيرسيون` | `pins.versions.Version` | دالة |
| `بينس_فيرسيونس_فيرسيون_إلى_قاموس` | `pins.versions.Version.to_dict` | دالة |
| `بينس_فيرسيونس_فيرسيون_بارس_كريتيد` | `pins.versions.Version.parse_created` | دالة |
| `بينس_فيرسيونس_فيرسيون_راو` | `pins.versions.VersionRaw` | دالة |
| `بينس_فيرسيونس_فيرسيون_راو_إلى_قاموس` | `pins.versions.VersionRaw.to_dict` | دالة |
| `بينس_فيرسيونس_فيرسيون_ريندير_كريتيد` | `pins.versions.Version.render_created` | دالة |
| `بينس_فيرسيونس_فيرسيون_سيتوب` | `pins.versions.version_setup` | دالة |
| `بينس_فيرسيونس_فيرسيون_فروم_فيليس` | `pins.versions.Version.from_files` | دالة |
| `بينس_فيرسيونس_فيرسيون_فروم_ميتا_فيلدس` | `pins.versions.Version.from_meta_fields` | دالة |
| `بينس_فيرسيونس_فيرسيون_فروم_نص` | `pins.versions.Version.from_string` | دالة |
| `بينس_فيرسيونس_فيرسيون_هاش_ملف` | `pins.versions.Version.hash_file` | دالة |
| `بينس_كونستروكتورس_افتراضي` | `pins.constructors.DEFAULT` | دالة |
| `بينس_كونستروكتورس_بورد` | `pins.constructors.board` | دالة |
| `بينس_كونستروكتورس_بورد_ازور` | `pins.constructors.board_azure` | دالة |
| `بينس_كونستروكتورس_بورد_تيمب` | `pins.constructors.board_temp` | دالة |
| `بينس_كونستروكتورس_بورد_جكس` | `pins.constructors.board_gcs` | دالة |
| `بينس_كونستروكتورس_بورد_جيثوب` | `pins.constructors.board_github` | دالة |
| `بينس_كونستروكتورس_بورد_داتابريكس` | `pins.constructors.board_databricks` | دالة |
| `بينس_كونستروكتورس_بورد_س_3` | `pins.constructors.board_s3` | دالة |
| `بينس_كونستروكتورس_بورد_فولدير` | `pins.constructors.board_folder` | دالة |
| `بينس_كونستروكتورس_بورد_كونيكت` | `pins.constructors.board_connect` | دالة |
| `بينس_كونستروكتورس_بورد_لوكال` | `pins.constructors.board_local` | دالة |
| `بينس_كونستروكتورس_بورد_ورل` | `pins.constructors.board_url` | دالة |
| `بينس_كونستروكتورس_بورد_ورلس` | `pins.constructors.board_urls` | دالة |
| `بينس_ميتا_ميتا` | `pins.meta.Meta` | دالة |
| `بينس_ميتا_ميتا_V_0` | `pins.meta.MetaV0` | دالة |
| `بينس_ميتا_ميتا_V_0_إلى_بين_قاموس` | `pins.meta.MetaV0.to_pin_dict` | دالة |
| `بينس_ميتا_ميتا_V_0_إلى_بين_يامل` | `pins.meta.MetaV0.to_pin_yaml` | دالة |
| `بينس_ميتا_ميتا_V_0_إلى_قاموس` | `pins.meta.MetaV0.to_dict` | دالة |
| `بينس_ميتا_ميتا_V_0_فروم_بين_قاموس` | `pins.meta.MetaV0.from_pin_dict` | دالة |
| `بينس_ميتا_ميتا_إلى_بين_قاموس` | `pins.meta.Meta.to_pin_dict` | دالة |
| `بينس_ميتا_ميتا_إلى_بين_يامل` | `pins.meta.Meta.to_pin_yaml` | دالة |
| `بينس_ميتا_ميتا_إلى_قاموس` | `pins.meta.Meta.to_dict` | دالة |
| `بينس_ميتا_ميتا_راو` | `pins.meta.MetaRaw` | دالة |
| `بينس_ميتا_ميتا_فاكتوري` | `pins.meta.MetaFactory` | دالة |
| `بينس_ميتا_ميتا_فاكتوري_إنشاء` | `pins.meta.MetaFactory.create` | دالة |
| `بينس_ميتا_ميتا_فاكتوري_إنشاء_راو` | `pins.meta.MetaFactory.create_raw` | دالة |
| `بينس_ميتا_ميتا_فاكتوري_اقرأ_بين_يامل` | `pins.meta.MetaFactory.read_pin_yaml` | دالة |
| `بينس_ميتا_ميتا_فاكتوري_جلب_فيرسيون_فور_ميتا` | `pins.meta.MetaFactory.get_version_for_meta` | دالة |
| `بينس_ميتا_ميتا_فاكتوري_جلب_ميتا_اسم` | `pins.meta.MetaFactory.get_meta_name` | دالة |
| `بينس_ميتا_ميتا_فروم_بين_قاموس` | `pins.meta.Meta.from_pin_dict` | دالة |
| `بينس_وتيلس_فس_بروتوكول` | `pins.utils.fs_protocol` | دالة |
| `بينس_وتيلس_مدّد_ميثود_دوك` | `pins.utils.ExtendMethodDoc` | دالة |
| `بينس_وتيلس_هاش_اسم` | `pins.utils.hash_name` | دالة |
| `بينس_وتيلس_وارن_ديبريكاتيد` | `pins.utils.warn_deprecated` | دالة |
| `بينس_وتيلس_يسفيليليك` | `pins.utils.isfilelike` | دالة |
| `بينس_وتيلس_ينفورم` | `pins.utils.inform` | دالة |
| `بينس_يرورس_بينس_خطأ` | `pins.errors.PinsError` | دالة |
| `بينس_يرورس_بينس_فيرسيون_خطأ` | `pins.errors.PinsVersionError` | دالة |
| `بينس_يرورس_بينس_ينسيكور_اقرأ_خطأ` | `pins.errors.PinsInsecureReadError` | دالة |
| `بينس_إعداد_PINS_ENV_ALLOW_RSC_SHORT_NAME` | `pins.config.PINS_ENV_ALLOW_RSC_SHORT_NAME` | ثابت |
| `بينس_إعداد_PINS_ENV_CACHE_DIR` | `pins.config.PINS_ENV_CACHE_DIR` | ثابت |
| `بينس_إعداد_PINS_ENV_DATA_DIR` | `pins.config.PINS_ENV_DATA_DIR` | ثابت |
| `بينس_إعداد_PINS_ENV_فيتور_بريفيو` | `pins.config.PINS_ENV_FEATURE_PREVIEW` | ثابت |
| `بينس_إعداد_PINS_ENV_ينسيكور_READ` | `pins.config.PINS_ENV_INSECURE_READ` | ثابت |
| `بينس_إعداد_PINS_NAME` | `pins.config.PINS_NAME` | ثابت |
| `بينس_دريفيرس_PINS_ENV_ينسيكور_READ` | `pins.drivers.PINS_ENV_INSECURE_READ` | ثابت |
| `بينس_ذاكرة_مؤقتة_بلاسيهولدير_FILE` | `pins.cache.PLACEHOLDER_FILE` | ثابت |
| `بينس_ذاكرة_مؤقتة_بلاسيهولدير_فيرسيون` | `pins.cache.PLACEHOLDER_VERSION` | ثابت |
| `بينس_رسكونيكت_ابي_RSC_API_KEY` | `pins.rsconnect.api.RSC_API_KEY` | ثابت |
| `بينس_رسكونيكت_ابي_RSC_CODE_وبجيكت_DOES_NOT_EXIST` | `pins.rsconnect.api.RSC_CODE_OBJECT_DOES_NOT_EXIST` | ثابت |
| `بينس_رسكونيكت_ابي_RSC_CODE_ينفاليد_نوميريك_PATH` | `pins.rsconnect.api.RSC_CODE_INVALID_NUMERIC_PATH` | ثابت |
| `بينس_رسكونيكت_فس_RSC_CODE_وبجيكت_DOES_NOT_EXIST` | `pins.rsconnect.fs.RSC_CODE_OBJECT_DOES_NOT_EXIST` | ثابت |
| `بينس_فيرسيونس_فيرسيون_TIME_فورمات` | `pins.versions.VERSION_TIME_FORMAT` | ثابت |
| `بينس_ميتا_META_فيلينام` | `pins.meta.META_FILENAME` | ثابت |
| `بينس_ميتا_افتراضي_API_فيرسيون` | `pins.meta.DEFAULT_API_VERSION` | ثابت |
