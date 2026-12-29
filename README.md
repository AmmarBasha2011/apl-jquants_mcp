Last updated: 2026-12-23

# مكتبة jquants_mcp للغة APL

مكتبة jquants_mcp للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `jquants_mcp`.

## التثبيت

```
عمار مكتبة تحميل jquants_mcp
```

أو من داخل مشروعك:

```apl
استورد jquants_mcp
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `jquants_mcp`، فلازم تكون متسطبة:

```
pip install jquants-mcp
```

## الكلمات اللي بتضيفها

**237 عنصراً عربياً** (الدوال: 192، الثوابت: 45).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكتبة_إعداد_سيتينجس` | `jquants_mcp.config.Settings` | دالة |
| `مكتبة_إعداد_سيتينجس_جلب_الويد_يميلس` | `jquants_mcp.config.Settings.get_allowed_emails` | دالة |
| `مكتبة_إعداد_سيتينجس_جلب_ذاكرة_مؤقتة_دب_مسار` | `jquants_mcp.config.Settings.get_cache_db_path` | دالة |
| `مكتبة_إعداد_سيتينجس_جلب_ذاكرة_مؤقتة_دير` | `jquants_mcp.config.Settings.get_cache_dir` | دالة |
| `مكتبة_إعداد_سيتينجس_جلب_معدل_حد` | `jquants_mcp.config.Settings.get_rate_limit` | دالة |
| `مكتبة_الوليست_بارس_الويد_يميلس` | `jquants_mcp.allowlist.parse_allowed_emails` | دالة |
| `مكتبة_الوليست_جلب_وسير_يميل` | `jquants_mcp.allowlist.get_user_email` | دالة |
| `مكتبة_الوليست_هل_يميل_الويد` | `jquants_mcp.allowlist.is_email_allowed` | دالة |
| `مكتبة_الوليست_وناوثوريزيد_ميساج` | `jquants_mcp.allowlist.unauthorized_message` | دالة |
| `مكتبة_اوديت_اوديت` | `jquants_mcp.audit.audit` | دالة |
| `مكتبة_تولس_بولك_ريجيستير` | `jquants_mcp.tools.bulk.register` | دالة |
| `مكتبة_تولس_تشارتس_ريجيستير` | `jquants_mcp.tools.charts.register` | دالة |
| `مكتبة_تولس_تيتشنيكال_ريجيستير` | `jquants_mcp.tools.technical.register` | دالة |
| `مكتبة_تولس_ديريفاتيفيس_ريجيستير` | `jquants_mcp.tools.derivatives.register` | دالة |
| `مكتبة_تولس_سكرينير_ريجيستير` | `jquants_mcp.tools.screener.register` | دالة |
| `مكتبة_تولس_سوماري_ريجيستير` | `jquants_mcp.tools.summary.register` | دالة |
| `مكتبة_تولس_فالواتيون_ريجيستير` | `jquants_mcp.tools.valuation.register` | دالة |
| `مكتبة_تولس_فينانسيالس_ريجيستير` | `jquants_mcp.tools.financials.register` | دالة |
| `مكتبة_تولس_ماركيت_وفيرفيو_ريجيستير` | `jquants_mcp.tools.market_overview.register` | دالة |
| `مكتبة_تولس_ماركيتس_ريجيستير` | `jquants_mcp.tools.markets.register` | دالة |
| `مكتبة_تولس_يكويتيس_ريجيستير` | `jquants_mcp.tools.equities.register` | دالة |
| `مكتبة_تولس_ينديسيس_ريجيستير` | `jquants_mcp.tools.indices.register` | دالة |
| `مكتبة_دب_وسيرس_فيريستور_فيريستور_وسير_ستور` | `jquants_mcp.db.users_firestore.FirestoreUserStore` | دالة |
| `مكتبة_دب_وسيرس_فيريستور_فيريستور_وسير_ستور_احذف_وسير` | `jquants_mcp.db.users_firestore.FirestoreUserStore.delete_user` | دالة |
| `مكتبة_دب_وسيرس_فيريستور_فيريستور_وسير_ستور_جلب_وسير` | `jquants_mcp.db.users_firestore.FirestoreUserStore.get_user` | دالة |
| `مكتبة_دب_وسيرس_فيريستور_فيريستور_وسير_ستور_جلب_وسير_ميتا` | `jquants_mcp.db.users_firestore.FirestoreUserStore.get_user_meta` | دالة |
| `مكتبة_دب_وسيرس_فيريستور_فيريستور_وسير_ستور_حدّث_آخر_فاليداتيد` | `jquants_mcp.db.users_firestore.FirestoreUserStore.update_last_validated` | دالة |
| `مكتبة_دب_وسيرس_فيريستور_فيريستور_وسير_ستور_حدّث_بلان` | `jquants_mcp.db.users_firestore.FirestoreUserStore.update_plan` | دالة |
| `مكتبة_دب_وسيرس_فيريستور_فيريستور_وسير_ستور_ساف_وسير` | `jquants_mcp.db.users_firestore.FirestoreUserStore.save_user` | دالة |
| `مكتبة_دب_وسيرس_فيريستور_فيريستور_وسير_ستور_قائمة_وسيرس` | `jquants_mcp.db.users_firestore.FirestoreUserStore.list_users` | دالة |
| `مكتبة_دب_وسيرس_فيريستور_فيريستور_وسير_ستور_يملك_كوروبتيد_مفتاح` | `jquants_mcp.db.users_firestore.FirestoreUserStore.has_corrupted_key` | دالة |
| `مكتبة_دب_وسيرس_وسير_ستور` | `jquants_mcp.db.users.UserStore` | دالة |
| `مكتبة_دب_وسيرس_وسير_ستور_احذف_وسير` | `jquants_mcp.db.users.UserStore.delete_user` | دالة |
| `مكتبة_دب_وسيرس_وسير_ستور_جلب_وسير` | `jquants_mcp.db.users.UserStore.get_user` | دالة |
| `مكتبة_دب_وسيرس_وسير_ستور_جلب_وسير_ميتا` | `jquants_mcp.db.users.UserStore.get_user_meta` | دالة |
| `مكتبة_دب_وسيرس_وسير_ستور_حدّث_آخر_فاليداتيد` | `jquants_mcp.db.users.UserStore.update_last_validated` | دالة |
| `مكتبة_دب_وسيرس_وسير_ستور_حدّث_بلان` | `jquants_mcp.db.users.UserStore.update_plan` | دالة |
| `مكتبة_دب_وسيرس_وسير_ستور_ساف_وسير` | `jquants_mcp.db.users.UserStore.save_user` | دالة |
| `مكتبة_دب_وسيرس_وسير_ستور_قائمة_وسيرس` | `jquants_mcp.db.users.UserStore.list_users` | دالة |
| `مكتبة_دب_وسيرس_وسير_ستور_يملك_كوروبتيد_مفتاح` | `jquants_mcp.db.users.UserStore.has_corrupted_key` | دالة |
| `مكتبة_ذاكرة_مؤقتة_بوبليكاتيون_بوبليكاتيون` | `jquants_mcp.cache.publication.Publication` | دالة |
| `مكتبة_ذاكرة_مؤقتة_بوبليكاتيون_بوبليكاتيون_مدة_حياة` | `jquants_mcp.cache.publication.publication_ttl` | دالة |
| `مكتبة_ذاكرة_مؤقتة_بوبليكاتيون_مدة_حياة_ونتيل_التالي_بوبليكاتيون` | `jquants_mcp.cache.publication.ttl_until_next_publication` | دالة |
| `مكتبة_ذاكرة_مؤقتة_بوبليكاتيون_نيويست_تاريخ` | `jquants_mcp.cache.publication.newest_date` | دالة |
| `مكتبة_ذاكرة_مؤقتة_تيتشنيكال_كومبوت_ب` | `jquants_mcp.cache.technical.compute_bb` | دالة |
| `مكتبة_ذاكرة_مؤقتة_تيتشنيكال_كومبوت_رسي` | `jquants_mcp.cache.technical.compute_rsi` | دالة |
| `مكتبة_ذاكرة_مؤقتة_تيتشنيكال_كومبوت_سما` | `jquants_mcp.cache.technical.compute_sma` | دالة |
| `مكتبة_ذاكرة_مؤقتة_جكس_دونلود_تدفق_دونلود_زست` | `jquants_mcp.cache.gcs_download.stream_download_zst` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_جينيرات_دل` | `jquants_mcp.cache.schema.generate_ddl` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_كل_بولك_دل` | `jquants_mcp.cache.schema.all_bulk_ddl` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_كل_تير_1_دل` | `jquants_mcp.cache.schema.all_tier1_ddl` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_كل_دل` | `jquants_mcp.cache.schema.all_ddl` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_ميجرات_أسقط_بلان` | `jquants_mcp.cache.schema.migrate_drop_plan` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_ميجرات_أضف_فودنب_فهرس` | `jquants_mcp.cache.schema.migrate_add_fwdnp_index` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_ميجرات_أضف_فينس_ينديكسيس` | `jquants_mcp.cache.schema.migrate_add_fins_indexes` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_ميجرات_قسّم_فينس_بك` | `jquants_mcp.cache.schema.migrate_split_fins_pk` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_ينسور_كروس_سيكتيون_ينديكسيس` | `jquants_mcp.cache.schema.ensure_cross_section_indexes` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور` | `jquants_mcp.cache.store.CacheStore` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_أغلق` | `jquants_mcp.cache.store.CacheStore.close` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_امسح` | `jquants_mcp.cache.store.CacheStore.clear` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_بريفياوس_بوسينيس_يوم` | `jquants_mcp.cache.store.CacheStore.previous_business_day` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_بلان_باوندس` | `jquants_mcp.cache.store.CacheStore.plan_bounds` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_بوت_روس` | `jquants_mcp.cache.store.CacheStore.put_rows` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_بوت_ريسبونس` | `jquants_mcp.cache.store.CacheStore.put_response` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_تكرار_سيسيون_داتيس` | `jquants_mcp.cache.store.CacheStore.iter_session_dates` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_اسم_طبّق` | `jquants_mcp.cache.store.CacheStore.get_name_map` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_ترادينج_تاريخ_تودي` | `jquants_mcp.cache.store.CacheStore.get_trading_date_today` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_ديف_ان_طبّق` | `jquants_mcp.cache.store.CacheStore.get_div_ann_map` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_روس` | `jquants_mcp.cache.store.CacheStore.get_rows` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_ريسبونس` | `jquants_mcp.cache.store.CacheStore.get_response` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_سيكتور_طبّق` | `jquants_mcp.cache.store.CacheStore.get_sector_map` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_فوروارد_ديف_ان_طبّق` | `jquants_mcp.cache.store.CacheStore.get_forward_div_ann_map` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_فوروارد_نب_طبّق` | `jquants_mcp.cache.store.CacheStore.get_forward_np_map` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_في_ديفيديند_هيستوري` | `jquants_mcp.cache.store.CacheStore.get_fy_dividend_history` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_فينس_ديسكلوسوريس_ين_مدى` | `jquants_mcp.cache.store.CacheStore.get_fins_disclosures_in_range` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_قسّم_فاكتورس_بعد` | `jquants_mcp.cache.store.CacheStore.get_split_factors_after` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_قسّم_فاكتورس_قبل_ديسك` | `jquants_mcp.cache.store.CacheStore.get_split_factors_before_disc` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_قسّم_يفينتس_حسب_كود` | `jquants_mcp.cache.store.CacheStore.get_split_events_by_code` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_كل_لاتيست_شورت_راتيو` | `jquants_mcp.cache.store.CacheStore.get_all_latest_short_ratio` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_كل_لاتيست_في_فينس` | `jquants_mcp.cache.store.CacheStore.get_all_latest_fy_fins` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_كل_لاتيست_مارجين_ينتيريست` | `jquants_mcp.cache.store.CacheStore.get_all_latest_margin_interest` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_كل_يكويتيس_ماستير_روس` | `jquants_mcp.cache.store.CacheStore.get_all_equities_master_rows` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_كومولاتيف_قسّم_عامل` | `jquants_mcp.cache.store.CacheStore.get_cumulative_split_factor` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_لاتيست_أغلق_طبّق` | `jquants_mcp.cache.store.CacheStore.get_latest_close_map` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_لاتيست_ادج_عامل` | `jquants_mcp.cache.store.CacheStore.get_latest_adj_factor` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_لاتيست_بارس` | `jquants_mcp.cache.store.CacheStore.get_latest_bars` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_لاتيست_شورت_راتيو_رو` | `jquants_mcp.cache.store.CacheStore.get_latest_short_ratio_row` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_لاتيست_فينس_رو` | `jquants_mcp.cache.store.CacheStore.get_latest_fins_row` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_لاتيست_كومبليت_يكويتيس_تاريخ` | `jquants_mcp.cache.store.CacheStore.get_latest_complete_equities_date` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_لاتيست_مارجين_ينتيريست_رو` | `jquants_mcp.cache.store.CacheStore.get_latest_margin_interest_row` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_لاتيست_يكويتيس_تاريخ` | `jquants_mcp.cache.store.CacheStore.get_latest_equities_date` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_ماركيت_فا_حسب_تاريخ` | `jquants_mcp.cache.store.CacheStore.get_market_va_by_date` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_مخزّن_داتيس` | `jquants_mcp.cache.store.CacheStore.get_cached_dates` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_يرنينجس_داتيس` | `jquants_mcp.cache.store.CacheStore.get_earnings_dates` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب_يرنينجس_ين_مدى` | `jquants_mcp.cache.store.CacheStore.get_earnings_in_range` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_ديتيكت_قسّم_ين_باتش` | `jquants_mcp.cache.store.CacheStore.detect_split_in_batch` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_ريكويست_ريلود` | `jquants_mcp.cache.store.CacheStore.request_reload` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_ستاتوس` | `jquants_mcp.cache.store.CacheStore.status` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_سكرينير_نتيجة_برون` | `jquants_mcp.cache.store.CacheStore.screener_result_prune` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_سكرينير_نتيجة_بوت` | `jquants_mcp.cache.store.CacheStore.screener_result_put` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_سكرينير_نتيجة_جلب` | `jquants_mcp.cache.store.CacheStore.screener_result_get` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_سكرينير_نتيجة_جلب_لاتيست` | `jquants_mcp.cache.store.CacheStore.screener_result_get_latest` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_سكرينير_نتيجة_جلب_مدى` | `jquants_mcp.cache.store.CacheStore.screener_result_get_range` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_سكرينير_نتيجة_عدد` | `jquants_mcp.cache.store.CacheStore.screener_result_count` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_هل_بوسينيس_يوم` | `jquants_mcp.cache.store.CacheStore.is_business_day` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_يفيكتيف_بلان` | `jquants_mcp.cache.store.CacheStore.effective_plan` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_يكسبيكتيد_ترادينج_أيام` | `jquants_mcp.cache.store.CacheStore.expected_trading_days` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_ينفاليدات_روس` | `jquants_mcp.cache.store.CacheStore.invalidate_rows` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_فيريفي_اند_ريكورد` | `jquants_mcp.cache.store.verify_and_record` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_كاليندار_هل_بوسينيس_يوم` | `jquants_mcp.cache.store.calendar_is_business_day` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ماك_ذاكرة_مؤقتة_مفتاح` | `jquants_mcp.cache.store.make_cache_key` | دالة |
| `مكتبة_ذاكرة_مؤقتة_ستور_ينتيجريتي_هل_فيلور` | `jquants_mcp.cache.store.integrity_is_failure` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_افتراضي_بارامس_هاش_52_و` | `jquants_mcp.cache.screener_compute.default_params_hash_52w` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_افتراضي_بارامس_هاش_كونسيكوتيف_ديف` | `jquants_mcp.cache.screener_compute.default_params_hash_consecutive_div` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_افتراضي_بارامس_هاش_يتد` | `jquants_mcp.cache.screener_compute.default_params_hash_ytd` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_بارامس_هاش` | `jquants_mcp.cache.screener_compute.params_hash` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_برون_ولد_ريسولتس` | `jquants_mcp.cache.screener_compute.prune_old_results` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_ديف_قسّم_عامل` | `jquants_mcp.cache.screener_compute.div_split_factor` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_ريسينت_يوم_كاونتس` | `jquants_mcp.cache.screener_compute.recent_day_counts` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_فيتش_ديلي_بارس` | `jquants_mcp.cache.screener_compute.fetch_daily_bars` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_فيتش_في_ديفيديند_هيستوري` | `jquants_mcp.cache.screener_compute.fetch_fy_dividend_history` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_فيتش_قسّم_يفينتس_حسب_كود` | `jquants_mcp.cache.screener_compute.fetch_split_events_by_code` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_كومبليت_داتيس` | `jquants_mcp.cache.screener_compute.complete_dates` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_كومبوت_فور_تاريخ` | `jquants_mcp.cache.screener_compute.compute_for_date` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_كومبوت_كونسيكوتيف_ديف_سنابشوت` | `jquants_mcp.cache.screener_compute.compute_consecutive_div_snapshot` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_كومبوت_هيغ_لو_سيجنالس` | `jquants_mcp.cache.screener_compute.compute_high_low_signals` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_لاتيست_سيسيون_تاريخ` | `jquants_mcp.cache.screener_compute.latest_session_date` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_مميز_سيسيون_داتيس` | `jquants_mcp.cache.screener_compute.distinct_session_dates` | دالة |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_وبسيرت_سكرينير_نتيجة` | `jquants_mcp.cache.screener_compute.upsert_screener_result` | دالة |
| `مكتبة_ريكويست_كونتيكست_جلب_كورينت_بلان` | `jquants_mcp.request_context.get_current_plan` | دالة |
| `مكتبة_ريكويست_كونتيكست_ريسيت_كورينت_بلان` | `jquants_mcp.request_context.reset_current_plan` | دالة |
| `مكتبة_ريكويست_كونتيكست_ضبط_كورينت_بلان` | `jquants_mcp.request_context.set_current_plan` | دالة |
| `مكتبة_سيرفير_احذف_ابي_مفتاح` | `jquants_mcp.server.delete_api_key` | دالة |
| `مكتبة_سيرفير_ذاكرة_مؤقتة_امسح` | `jquants_mcp.server.cache_clear` | دالة |
| `مكتبة_سيرفير_ذاكرة_مؤقتة_ستاتوس` | `jquants_mcp.server.cache_status` | دالة |
| `مكتبة_سيرفير_ريجيستير_ابي_مفتاح` | `jquants_mcp.server.register_api_key` | دالة |
| `مكتبة_سيرفير_شغّل_سيرفير` | `jquants_mcp.server.run_server` | دالة |
| `مكتبة_سيرفير_هيلث_تشيك` | `jquants_mcp.server.health_check` | دالة |
| `مكتبة_فاليداتورس_ديسبلي_كود` | `jquants_mcp.validators.display_code` | دالة |
| `مكتبة_فاليداتورس_ريسولف_روي_بكت` | `jquants_mcp.validators.resolve_roe_pct` | دالة |
| `مكتبة_فاليداتورس_عشري_ور_لاشيء` | `jquants_mcp.validators.float_or_none` | دالة |
| `مكتبة_فاليداتورس_فاليدات_تاريخ` | `jquants_mcp.validators.validate_date` | دالة |
| `مكتبة_فاليداتورس_فاليدات_سيكتور_33` | `jquants_mcp.validators.validate_sector33` | دالة |
| `مكتبة_فاليداتورس_فاليدات_سيكتيون` | `jquants_mcp.validators.validate_section` | دالة |
| `مكتبة_فاليداتورس_فاليدات_كود` | `jquants_mcp.validators.validate_code` | دالة |
| `مكتبة_فاليداتورس_كوليكت_يرورس` | `jquants_mcp.validators.collect_errors` | دالة |
| `مكتبة_فاليداتورس_ماك_فاليداتيون_خطأ_ريسبونس` | `jquants_mcp.validators.make_validation_error_response` | دالة |
| `مكتبة_فاليداتورس_نورماليز_كود` | `jquants_mcp.validators.normalize_code` | دالة |
| `مكتبة_فاليداتيون_ديتيكت_بلان` | `jquants_mcp.validation.detect_plan` | دالة |
| `مكتبة_فاليداتيون_فاليدات_ابي_مفتاح` | `jquants_mcp.validation.validate_api_key` | دالة |
| `مكتبة_فاليداتيون_نيدس_فاليداتيون` | `jquants_mcp.validation.needs_validation` | دالة |
| `مكتبة_كريبتو_ديريف_مفتاح` | `jquants_mcp.crypto.derive_key` | دالة |
| `مكتبة_كريبتو_ديكريبت` | `jquants_mcp.crypto.decrypt` | دالة |
| `مكتبة_كريبتو_ديكريبت_ويث_فالباك` | `jquants_mcp.crypto.decrypt_with_fallback` | دالة |
| `مكتبة_كريبتو_ينكريبت` | `jquants_mcp.crypto.encrypt` | دالة |
| `مكتبة_كلي_مين` | `jquants_mcp.cli.main` | دالة |
| `مكتبة_كلينت_J_كوانتس_كلينت` | `jquants_mcp.client.JQuantsClient` | دالة |
| `مكتبة_كلينت_J_كوانتس_كلينت_أغلق` | `jquants_mcp.client.JQuantsClient.close` | دالة |
| `مكتبة_كلينت_J_كوانتس_كلينت_جلب` | `jquants_mcp.client.JQuantsClient.get` | دالة |
| `مكتبة_كلينت_J_كوانتس_كلينت_جلب_كل_باجيس` | `jquants_mcp.client.JQuantsClient.get_all_pages` | دالة |
| `مكتبة_كلينت_J_كوانتس_كلينت_حدّث_معدل_حد` | `jquants_mcp.client.JQuantsClient.update_rate_limit` | دالة |
| `مكتبة_كلينت_باجيد_روس` | `jquants_mcp.client.PagedRows` | دالة |
| `مكتبة_كلينت_معدل_ليميتير` | `jquants_mcp.client.RateLimiter` | دالة |
| `مكتبة_كلينت_معدل_ليميتير_اكوير` | `jquants_mcp.client.RateLimiter.acquire` | دالة |
| `مكتبة_معدل_حد_معدل_حد_يكسيديد_خطأ` | `jquants_mcp.rate_limit.RateLimitExceededError` | دالة |
| `مكتبة_معدل_حد_معدل_حد_يكسيديد_خطأ_إلى_قاموس` | `jquants_mcp.rate_limit.RateLimitExceededError.to_dict` | دالة |
| `مكتبة_معدل_حد_معدل_ليميتير` | `jquants_mcp.rate_limit.RateLimiter` | دالة |
| `مكتبة_معدل_حد_معدل_ليميتير_اكوير` | `jquants_mcp.rate_limit.RateLimiter.acquire` | دالة |
| `مكتبة_معدل_حد_معدل_ليميتير_يفيكت` | `jquants_mcp.rate_limit.RateLimiter.evict` | دالة |
| `مكتبة_موديلس_وسير_وسير` | `jquants_mcp.models.user.User` | دالة |
| `مكتبة_موديلس_وسير_وسير_ميتا` | `jquants_mcp.models.user.UserMeta` | دالة |
| `مكتبة_وث_لوجين_بيرفورم_لوجين` | `jquants_mcp.oauth_login.perform_login` | دالة |
| `مكتبة_وث_لوجين_لوجين_خطأ` | `jquants_mcp.oauth_login.LoginError` | دالة |
| `مكتبة_وث_لوجين_لوجين_نتيجة` | `jquants_mcp.oauth_login.LoginResult` | دالة |
| `مكتبة_يكسيبتيونس_API_خطأ` | `jquants_mcp.exceptions.APIError` | دالة |
| `مكتبة_يكسيبتيونس_API_خطأ_إلى_قاموس` | `jquants_mcp.exceptions.APIError.to_dict` | دالة |
| `مكتبة_يكسيبتيونس_J_كوانتس_دات_MCP_خطأ` | `jquants_mcp.exceptions.JQuantsDatMCPError` | دالة |
| `مكتبة_يكسيبتيونس_J_كوانتس_دات_MCP_خطأ_إلى_قاموس` | `jquants_mcp.exceptions.JQuantsDatMCPError.to_dict` | دالة |
| `مكتبة_يكسيبتيونس_اوثينتيكاتيون_خطأ` | `jquants_mcp.exceptions.AuthenticationError` | دالة |
| `مكتبة_يكسيبتيونس_بلان_ريستريكتيون_خطأ` | `jquants_mcp.exceptions.PlanRestrictionError` | دالة |
| `مكتبة_يكسيبتيونس_ديكريبتيون_خطأ` | `jquants_mcp.exceptions.DecryptionError` | دالة |
| `مكتبة_يكسيبتيونس_ديكريبتيون_خطأ_إلى_قاموس` | `jquants_mcp.exceptions.DecryptionError.to_dict` | دالة |
| `مكتبة_يكسيبتيونس_فاليداتيون_خطأ` | `jquants_mcp.exceptions.ValidationError` | دالة |
| `مكتبة_يكسيبتيونس_فاليداتيون_خطأ_إلى_قاموس` | `jquants_mcp.exceptions.ValidationError.to_dict` | دالة |
| `مكتبة_يكسيبتيونس_فورمات_ابي_خطأ` | `jquants_mcp.exceptions.format_api_error` | دالة |
| `مكتبة_يكسيبتيونس_معدل_حد_خطأ` | `jquants_mcp.exceptions.RateLimitError` | دالة |
| `مكتبة_يكسيبتيونس_وسير_نوت_الويد_خطأ` | `jquants_mcp.exceptions.UserNotAllowedError` | دالة |
| `مكتبة_يكسيبتيونس_وسير_نوت_الويد_خطأ_إلى_قاموس` | `jquants_mcp.exceptions.UserNotAllowedError.to_dict` | دالة |
| `مكتبة_يكسيبتيونس_وسير_نوت_كونفيجوريد_خطأ` | `jquants_mcp.exceptions.UserNotConfiguredError` | دالة |
| `مكتبة_يكسيبتيونس_وسير_نوت_كونفيجوريد_خطأ_إلى_قاموس` | `jquants_mcp.exceptions.UserNotConfiguredError.to_dict` | دالة |
| `مكتبة_يكسيبتيونس_ينفاليد_API_مفتاح_خطأ` | `jquants_mcp.exceptions.InvalidAPIKeyError` | دالة |
| `مكتبة_يكسيبتيونس_ينفاليد_API_مفتاح_خطأ_إلى_قاموس` | `jquants_mcp.exceptions.InvalidAPIKeyError.to_dict` | دالة |
| `مكتبة_تولس_بولك_TTL_6H` | `jquants_mcp.tools.bulk.TTL_6H` | ثابت |
| `مكتبة_تولس_ديريفاتيفيس_TTL_24H` | `jquants_mcp.tools.derivatives.TTL_24H` | ثابت |
| `مكتبة_تولس_سكرينير_سكرينير_CACHE_لوكباك_WEEKS` | `jquants_mcp.tools.screener.SCREENER_CACHE_LOOKBACK_WEEKS` | ثابت |
| `مكتبة_تولس_فالواتيون_TTL_6H` | `jquants_mcp.tools.valuation.TTL_6H` | ثابت |
| `مكتبة_تولس_فينانسيالس_TTL_24H` | `jquants_mcp.tools.financials.TTL_24H` | ثابت |
| `مكتبة_تولس_ماركيتس_TTL_24H` | `jquants_mcp.tools.markets.TTL_24H` | ثابت |
| `مكتبة_تولس_يكويتيس_TTL_24H` | `jquants_mcp.tools.equities.TTL_24H` | ثابت |
| `مكتبة_تولس_يكويتيس_TTL_7D` | `jquants_mcp.tools.equities.TTL_7D` | ثابت |
| `مكتبة_تولس_ينديسيس_TTL_24H` | `jquants_mcp.tools.indices.TTL_24H` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_بوبليكاتيون_LATE_ريتشيك_SLOW_ثوانٍ` | `jquants_mcp.cache.publication.LATE_RECHECK_SLOW_SECONDS` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_بوبليكاتيون_LATE_ريتشيك_ثوانٍ` | `jquants_mcp.cache.publication.LATE_RECHECK_SECONDS` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_بوبليكاتيون_TTL_24H` | `jquants_mcp.cache.publication.TTL_24H` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_بوبليكاتيون_TYPE_تشيكينج` | `jquants_mcp.cache.publication.TYPE_CHECKING` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_EBD_DATE_INDEX_DDL` | `jquants_mcp.cache.schema.EBD_DATE_INDEX_DDL` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_FINS_DOC_TYPE_SQL` | `jquants_mcp.cache.schema.FINS_DOC_TYPE_SQL` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_FWD_NP_INDEX_DDL` | `jquants_mcp.cache.schema.FWD_NP_INDEX_DDL` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_ريسبونس_CACHE_DDL` | `jquants_mcp.cache.schema.RESPONSE_CACHE_DDL` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_سكرينير_ريسولتس_DDL` | `jquants_mcp.cache.schema.SCREENER_RESULTS_DDL` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستشيما_سكرينير_ريسولتس_INDEX_DDL` | `jquants_mcp.cache.schema.SCREENER_RESULTS_INDEX_DDL` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_TTL_24H` | `jquants_mcp.cache.store.TTL_24H` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_TTL_6H` | `jquants_mcp.cache.store.TTL_6H` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_TTL_7D` | `jquants_mcp.cache.store.TTL_7D` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_TTL_90D` | `jquants_mcp.cache.store.TTL_90D` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_TTL_NONE` | `jquants_mcp.cache.store.TTL_NONE` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_ينتيجريتي_ERROR_بريفيكس` | `jquants_mcp.cache.store.INTEGRITY_ERROR_PREFIX` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_ينتيجريتي_NOT_تشيكيد` | `jquants_mcp.cache.store.INTEGRITY_NOT_CHECKED` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_ينتيجريتي_OK` | `jquants_mcp.cache.store.INTEGRITY_OK` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_ينتيجريتي_بيندينج` | `jquants_mcp.cache.store.INTEGRITY_PENDING` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_ستور_ينتيجريتي_فيليد_بريفيكس` | `jquants_mcp.cache.store.INTEGRITY_FAILED_PREFIX` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_TOOL_ديتيكت_52W` | `jquants_mcp.cache.screener_compute.TOOL_DETECT_52W` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_TOOL_ديتيكت_YTD` | `jquants_mcp.cache.screener_compute.TOOL_DETECT_YTD` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_TOOL_ديتيكت_كونسيكوتيف_DIV` | `jquants_mcp.cache.screener_compute.TOOL_DETECT_CONSECUTIVE_DIV` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_افتراضي_FIFTY_TWO_WEEK_سيسيونس` | `jquants_mcp.cache.screener_compute.DEFAULT_FIFTY_TWO_WEEK_SESSIONS` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_افتراضي_MIN_PRIOR_سيسيونس` | `jquants_mcp.cache.screener_compute.DEFAULT_MIN_PRIOR_SESSIONS` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_سكرينير_CACHE_لوكباك_WEEKS` | `jquants_mcp.cache.screener_compute.SCREENER_CACHE_LOOKBACK_WEEKS` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_كومبليت_DAY_MIN_RATIO` | `jquants_mcp.cache.screener_compute.COMPLETE_DAY_MIN_RATIO` | ثابت |
| `مكتبة_ذاكرة_مؤقتة_سكرينير_كومبوت_كومبليت_DAY_لوكباك_سيسيونس` | `jquants_mcp.cache.screener_compute.COMPLETE_DAY_LOOKBACK_SESSIONS` | ثابت |
| `مكتبة_فاليداتيون_TYPE_تشيكينج` | `jquants_mcp.validation.TYPE_CHECKING` | ثابت |
| `مكتبة_وث_لوجين_LOGIN_مهلة_SECS` | `jquants_mcp.oauth_login.LOGIN_TIMEOUT_SECS` | ثابت |
| `مكتبة_وث_لوجين_افتراضي_جكوانتس_BASE_URL` | `jquants_mcp.oauth_login.DEFAULT_JQUANTS_BASE_URL` | ثابت |
| `مكتبة_وث_لوجين_رد_نداء_PATH` | `jquants_mcp.oauth_login.CALLBACK_PATH` | ثابت |
| `مكتبة_وث_لوجين_رد_نداء_PORT` | `jquants_mcp.oauth_login.CALLBACK_PORT` | ثابت |
| `مكتبة_وث_لوجين_كوجنيتو_دومين` | `jquants_mcp.oauth_login.COGNITO_DOMAIN` | ثابت |
| `مكتبة_وث_لوجين_كوجنيتو_سكوبيس` | `jquants_mcp.oauth_login.COGNITO_SCOPES` | ثابت |
| `مكتبة_وث_لوجين_كوجنيتو_كلينت_ID` | `jquants_mcp.oauth_login.COGNITO_CLIENT_ID` | ثابت |
