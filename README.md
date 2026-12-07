# مكتبة dd للغة APL

مكتبة dd للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `dd`.

## التثبيت

```
عمار مكتبة تحميل dd
```

أو من داخل مشروعك:

```apl
استورد dd
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `dd`، فلازم تكون متسطبة:

```
pip install dd
```

## الكلمات اللي بتضيفها

**228 عنصراً عربياً** (الدوال: 217، الثوابت: 11).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `د_اوتوريف_BDD` | `dd.autoref.BDD` | دالة |
| `د_اوتوريف_BDD_أضف_فار` | `dd.autoref.BDD.add_var` | دالة |
| `د_اوتوريف_BDD_أضف_يكسبر` | `dd.autoref.BDD.add_expr` | دالة |
| `د_اوتوريف_BDD_إلى_يكسبر` | `dd.autoref.BDD.to_expr` | دالة |
| `د_اوتوريف_BDD_ابلي` | `dd.autoref.BDD.apply` | دالة |
| `د_اوتوريف_BDD_اسيرت_كونسيستينت` | `dd.autoref.BDD.assert_consistent` | دالة |
| `د_اوتوريف_BDD_انسخ` | `dd.autoref.BDD.copy` | دالة |
| `د_اوتوريف_BDD_بيك_تكرار` | `dd.autoref.BDD.pick_iter` | دالة |
| `د_اوتوريف_BDD_جد_ور_أضف` | `dd.autoref.BDD.find_or_add` | دالة |
| `د_اوتوريف_BDD_حمّل` | `dd.autoref.BDD.load` | دالة |
| `د_اوتوريف_BDD_ديكريف` | `dd.autoref.BDD.decref` | دالة |
| `د_اوتوريف_BDD_ديكلار` | `dd.autoref.BDD.declare` | دالة |
| `د_اوتوريف_BDD_ريوردير` | `dd.autoref.BDD.reorder` | دالة |
| `د_اوتوريف_BDD_سوبورت` | `dd.autoref.BDD.support` | دالة |
| `د_اوتوريف_BDD_سوك` | `dd.autoref.BDD.succ` | دالة |
| `د_اوتوريف_BDD_عدد` | `dd.autoref.BDD.count` | دالة |
| `د_اوتوريف_BDD_فار` | `dd.autoref.BDD.var` | دالة |
| `د_اوتوريف_BDD_فار_عند_ليفيل` | `dd.autoref.BDD.var_at_level` | دالة |
| `د_اوتوريف_BDD_فرّغ` | `dd.autoref.BDD.dump` | دالة |
| `د_اوتوريف_BDD_فورال` | `dd.autoref.BDD.forall` | دالة |
| `د_اوتوريف_BDD_قدّر` | `dd.autoref.BDD.quantify` | دالة |
| `د_اوتوريف_BDD_كوب` | `dd.autoref.BDD.cube` | دالة |
| `د_اوتوريف_BDD_كوليكت_جارباج` | `dd.autoref.BDD.collect_garbage` | دالة |
| `د_اوتوريف_BDD_كونفيجور` | `dd.autoref.BDD.configure` | دالة |
| `د_اوتوريف_BDD_ليت` | `dd.autoref.BDD.let` | دالة |
| `د_اوتوريف_BDD_ليفيل_من_فار` | `dd.autoref.BDD.level_of_var` | دالة |
| `د_اوتوريف_BDD_يت` | `dd.autoref.BDD.ite` | دالة |
| `د_اوتوريف_BDD_يكسيست` | `dd.autoref.BDD.exist` | دالة |
| `د_اوتوريف_BDD_ينكريف` | `dd.autoref.BDD.incref` | دالة |
| `د_اوتوريف_انسخ_بد` | `dd.autoref.copy_bdd` | دالة |
| `د_اوتوريف_انسخ_فارس` | `dd.autoref.copy_vars` | دالة |
| `د_اوتوريف_بريماج` | `dd.autoref.preimage` | دالة |
| `د_اوتوريف_ريوردير` | `dd.autoref.reorder` | دالة |
| `د_اوتوريف_فونكتيون` | `dd.autoref.Function` | دالة |
| `د_اوتوريف_فونكتيون_إلى_يكسبر` | `dd.autoref.Function.to_expr` | دالة |
| `د_اوتوريف_فونكتيون_يكويف` | `dd.autoref.Function.equiv` | دالة |
| `د_اوتوريف_فونكتيون_يمبليس` | `dd.autoref.Function.implies` | دالة |
| `د_اوتوريف_يماج` | `dd.autoref.image` | دالة |
| `د_بد_BDD` | `dd.bdd.BDD` | دالة |
| `د_بد_BDD_أضف_فار` | `dd.bdd.BDD.add_var` | دالة |
| `د_بد_BDD_أضف_يكسبر` | `dd.bdd.BDD.add_expr` | دالة |
| `د_بد_BDD_إلى_يكسبر` | `dd.bdd.BDD.to_expr` | دالة |
| `د_بد_BDD_ابلي` | `dd.bdd.BDD.apply` | دالة |
| `د_بد_BDD_اسيرت_كونسيستينت` | `dd.bdd.BDD.assert_consistent` | دالة |
| `د_بد_BDD_انسخ` | `dd.bdd.BDD.copy` | دالة |
| `د_بد_BDD_بيك_تكرار` | `dd.bdd.BDD.pick_iter` | دالة |
| `د_بد_BDD_جد_ور_أضف` | `dd.bdd.BDD.find_or_add` | دالة |
| `د_بد_BDD_حدّث_بريديسيسورس` | `dd.bdd.BDD.update_predecessors` | دالة |
| `د_بد_BDD_حمّل` | `dd.bdd.BDD.load` | دالة |
| `د_بد_BDD_ديسيندانتس` | `dd.bdd.BDD.descendants` | دالة |
| `د_بد_BDD_ديكريف` | `dd.bdd.BDD.decref` | دالة |
| `د_بد_BDD_ديكلار` | `dd.bdd.BDD.declare` | دالة |
| `د_بد_BDD_ريدوكتيون` | `dd.bdd.BDD.reduction` | دالة |
| `د_بد_BDD_ريف` | `dd.bdd.BDD.ref` | دالة |
| `د_بد_BDD_رينام` | `dd.bdd.BDD.rename` | دالة |
| `د_بد_BDD_سواب` | `dd.bdd.BDD.swap` | دالة |
| `د_بد_BDD_سوبورت` | `dd.bdd.BDD.support` | دالة |
| `د_بد_BDD_سوك` | `dd.bdd.BDD.succ` | دالة |
| `د_بد_BDD_عدد` | `dd.bdd.BDD.count` | دالة |
| `د_بد_BDD_فار` | `dd.bdd.BDD.var` | دالة |
| `د_بد_BDD_فار_عند_ليفيل` | `dd.bdd.BDD.var_at_level` | دالة |
| `د_بد_BDD_فرّغ` | `dd.bdd.BDD.dump` | دالة |
| `د_بد_BDD_فورال` | `dd.bdd.BDD.forall` | دالة |
| `د_بد_BDD_قدّر` | `dd.bdd.BDD.quantify` | دالة |
| `د_بد_BDD_كوب` | `dd.bdd.BDD.cube` | دالة |
| `د_بد_BDD_كوفاكتور` | `dd.bdd.BDD.cofactor` | دالة |
| `د_بد_BDD_كوليكت_جارباج` | `dd.bdd.BDD.collect_garbage` | دالة |
| `د_بد_BDD_كومبوس` | `dd.bdd.BDD.compose` | دالة |
| `د_بد_BDD_كونفيجور` | `dd.bdd.BDD.configure` | دالة |
| `د_بد_BDD_ليت` | `dd.bdd.BDD.let` | دالة |
| `د_بد_BDD_ليفيل_من_فار` | `dd.bdd.BDD.level_of_var` | دالة |
| `د_بد_BDD_ليفيلس` | `dd.bdd.BDD.levels` | دالة |
| `د_بد_BDD_هل_يسينتيال` | `dd.bdd.BDD.is_essential` | دالة |
| `د_بد_BDD_ونديكلار_فارس` | `dd.bdd.BDD.undeclare_vars` | دالة |
| `د_بد_BDD_يت` | `dd.bdd.BDD.ite` | دالة |
| `د_بد_BDD_يكسيست` | `dd.bdd.BDD.exist` | دالة |
| `د_بد_BDD_ينكريف` | `dd.bdd.BDD.incref` | دالة |
| `د_بد_إلى_نكس` | `dd.bdd.to_nx` | دالة |
| `د_بد_انسخ_بد` | `dd.bdd.copy_bdd` | دالة |
| `د_بد_بريماج` | `dd.bdd.preimage` | دالة |
| `د_بد_رينام` | `dd.bdd.rename` | دالة |
| `د_بد_ريوردير` | `dd.bdd.reorder` | دالة |
| `د_بد_ريوردير_إلى_أزواج` | `dd.bdd.reorder_to_pairs` | دالة |
| `د_بد_يماج` | `dd.bdd.image` | دالة |
| `د_دمب_بارسير` | `dd.dddmp.Parser` | دالة |
| `د_دمب_بارسير_ب_أسطر_تكرار` | `dd.dddmp.Parser.p_lines_iter` | دالة |
| `د_دمب_بارسير_ب_أسطر_نهاية` | `dd.dddmp.Parser.p_lines_end` | دالة |
| `د_دمب_بارسير_ب_الجيبريك_د` | `dd.dddmp.Parser.p_algebraic_dd` | دالة |
| `د_دمب_بارسير_ب_اوكس_يدس` | `dd.dddmp.Parser.p_aux_ids` | دالة |
| `د_دمب_بارسير_ب_بيرموتيد_يدس` | `dd.dddmp.Parser.p_permuted_ids` | دالة |
| `د_دمب_بارسير_ب_خطأ` | `dd.dddmp.Parser.p_error` | دالة |
| `د_دمب_بارسير_ب_د_اسم` | `dd.dddmp.Parser.p_dd_name` | دالة |
| `د_دمب_بارسير_ب_رقم` | `dd.dddmp.Parser.p_number` | دالة |
| `د_دمب_بارسير_ب_روت_ناميس` | `dd.dddmp.Parser.p_root_names` | دالة |
| `د_دمب_بارسير_ب_روت_يدس` | `dd.dddmp.Parser.p_root_ids` | دالة |
| `د_دمب_بارسير_ب_سطر` | `dd.dddmp.Parser.p_line` | دالة |
| `د_دمب_بارسير_ب_سوبورت_فارناميس` | `dd.dddmp.Parser.p_support_varnames` | دالة |
| `د_دمب_بارسير_ب_فار_يدس` | `dd.dddmp.Parser.p_var_ids` | دالة |
| `د_دمب_بارسير_ب_فارنام` | `dd.dddmp.Parser.p_varname` | دالة |
| `د_دمب_بارسير_ب_فارناميس_تكرار` | `dd.dddmp.Parser.p_varnames_iter` | دالة |
| `د_دمب_بارسير_ب_فارناميس_نهاية` | `dd.dddmp.Parser.p_varnames_end` | دالة |
| `د_دمب_بارسير_ب_فارينفو` | `dd.dddmp.Parser.p_varinfo` | دالة |
| `د_دمب_بارسير_ب_فيرسيون` | `dd.dddmp.Parser.p_version` | دالة |
| `د_دمب_بارسير_ب_ملف` | `dd.dddmp.Parser.p_file` | دالة |
| `د_دمب_بارسير_ب_نسوبورت_فارس` | `dd.dddmp.Parser.p_nsupport_vars` | دالة |
| `د_دمب_بارسير_ب_نص_نمط` | `dd.dddmp.Parser.p_text_mode` | دالة |
| `د_دمب_بارسير_ب_نوم_روتس` | `dd.dddmp.Parser.p_num_roots` | دالة |
| `د_دمب_بارسير_ب_نوم_فارس` | `dd.dddmp.Parser.p_num_vars` | دالة |
| `د_دمب_بارسير_ب_نوم_نوديس` | `dd.dddmp.Parser.p_num_nodes` | دالة |
| `د_دمب_بارسير_ب_نيج_رقم` | `dd.dddmp.Parser.p_neg_number` | دالة |
| `د_دمب_بارسير_ب_ورديريد_فارناميس` | `dd.dddmp.Parser.p_ordered_varnames` | دالة |
| `د_دمب_بارسير_ب_يكسبريسيون_اسم` | `dd.dddmp.Parser.p_expression_name` | دالة |
| `د_دمب_بارسير_ب_ينتيجيرس_تكرار` | `dd.dddmp.Parser.p_integers_iter` | دالة |
| `د_دمب_بارسير_ب_ينتيجيرس_نهاية` | `dd.dddmp.Parser.p_integers_end` | دالة |
| `د_دمب_بارسير_بارس` | `dd.dddmp.Parser.parse` | دالة |
| `د_دمب_بارسير_بويلد` | `dd.dddmp.Parser.build` | دالة |
| `د_دمب_بارسير_ريسيت` | `dd.dddmp.Parser.reset` | دالة |
| `د_دمب_حمّل` | `dd.dddmp.load` | دالة |
| `د_دمب_ليكسير` | `dd.dddmp.Lexer` | دالة |
| `د_دمب_ليكسير_بويلد` | `dd.dddmp.Lexer.build` | دالة |
| `د_دمب_ليكسير_ت_NAME` | `dd.dddmp.Lexer.t_NAME` | دالة |
| `د_دمب_ليكسير_ت_خطأ` | `dd.dddmp.Lexer.t_error` | دالة |
| `د_دمب_ليكسير_ت_كومينت` | `dd.dddmp.Lexer.t_comment` | دالة |
| `د_دمب_ليكسير_ت_كيورد` | `dd.dddmp.Lexer.t_KEYWORD` | دالة |
| `د_دمب_ليكسير_ت_نيولين` | `dd.dddmp.Lexer.t_newline` | دالة |
| `د_كود_BDD` | `dd.cudd.BDD` | دالة |
| `د_كود_BDD_أدرج_فار` | `dd.cudd.BDD.insert_var` | دالة |
| `د_كود_BDD_أضف_فار` | `dd.cudd.BDD.add_var` | دالة |
| `د_كود_BDD_أضف_يكسبر` | `dd.cudd.BDD.add_expr` | دالة |
| `د_كود_BDD_إحصاءات` | `dd.cudd.BDD.statistics` | دالة |
| `د_كود_BDD_إلى_يكسبر` | `dd.cudd.BDD.to_expr` | دالة |
| `د_كود_BDD_ابلي` | `dd.cudd.BDD.apply` | دالة |
| `د_كود_BDD_اسيرت_كونسيستينت` | `dd.cudd.BDD.assert_consistent` | دالة |
| `د_كود_BDD_انسخ` | `dd.cudd.BDD.copy` | دالة |
| `د_كود_BDD_بيك` | `dd.cudd.BDD.pick` | دالة |
| `د_كود_BDD_بيك_تكرار` | `dd.cudd.BDD.pick_iter` | دالة |
| `د_كود_BDD_جد_ور_أضف` | `dd.cudd.BDD.find_or_add` | دالة |
| `د_كود_BDD_جمّع` | `dd.cudd.BDD.group` | دالة |
| `د_كود_BDD_حمّل` | `dd.cudd.BDD.load` | دالة |
| `د_كود_BDD_ديكريف` | `dd.cudd.BDD.decref` | دالة |
| `د_كود_BDD_ديكلار` | `dd.cudd.BDD.declare` | دالة |
| `د_كود_BDD_ريوردير` | `dd.cudd.BDD.reorder` | دالة |
| `د_كود_BDD_سوبورت` | `dd.cudd.BDD.support` | دالة |
| `د_كود_BDD_سوك` | `dd.cudd.BDD.succ` | دالة |
| `د_كود_BDD_عدد` | `dd.cudd.BDD.count` | دالة |
| `د_كود_BDD_فار` | `dd.cudd.BDD.var` | دالة |
| `د_كود_BDD_فار_عند_ليفيل` | `dd.cudd.BDD.var_at_level` | دالة |
| `د_كود_BDD_فرّغ` | `dd.cudd.BDD.dump` | دالة |
| `د_كود_BDD_فورال` | `dd.cudd.BDD.forall` | دالة |
| `د_كود_BDD_قدّر` | `dd.cudd.BDD.quantify` | دالة |
| `د_كود_BDD_كوب` | `dd.cudd.BDD.cube` | دالة |
| `د_كود_BDD_كونفيجور` | `dd.cudd.BDD.configure` | دالة |
| `د_كود_BDD_ليت` | `dd.cudd.BDD.let` | دالة |
| `د_كود_BDD_ليفيل_من_فار` | `dd.cudd.BDD.level_of_var` | دالة |
| `د_كود_BDD_يت` | `dd.cudd.BDD.ite` | دالة |
| `د_كود_BDD_يكسيست` | `dd.cudd.BDD.exist` | دالة |
| `د_كود_BDD_ينكريف` | `dd.cudd.BDD.incref` | دالة |
| `د_كود_زد_ZDD` | `dd.cudd_zdd.ZDD` | دالة |
| `د_كود_زد_ZDD_أضف_فار` | `dd.cudd_zdd.ZDD.add_var` | دالة |
| `د_كود_زد_ZDD_أضف_يكسبر` | `dd.cudd_zdd.ZDD.add_expr` | دالة |
| `د_كود_زد_ZDD_إحصاءات` | `dd.cudd_zdd.ZDD.statistics` | دالة |
| `د_كود_زد_ZDD_إلى_يكسبر` | `dd.cudd_zdd.ZDD.to_expr` | دالة |
| `د_كود_زد_ZDD_ابلي` | `dd.cudd_zdd.ZDD.apply` | دالة |
| `د_كود_زد_ZDD_اسيرت_كونسيستينت` | `dd.cudd_zdd.ZDD.assert_consistent` | دالة |
| `د_كود_زد_ZDD_انسخ` | `dd.cudd_zdd.ZDD.copy` | دالة |
| `د_كود_زد_ZDD_بيك` | `dd.cudd_zdd.ZDD.pick` | دالة |
| `د_كود_زد_ZDD_بيك_تكرار` | `dd.cudd_zdd.ZDD.pick_iter` | دالة |
| `د_كود_زد_ZDD_جد_ور_أضف` | `dd.cudd_zdd.ZDD.find_or_add` | دالة |
| `د_كود_زد_ZDD_حمّل` | `dd.cudd_zdd.ZDD.load` | دالة |
| `د_كود_زد_ZDD_ديكريف` | `dd.cudd_zdd.ZDD.decref` | دالة |
| `د_كود_زد_ZDD_ديكلار` | `dd.cudd_zdd.ZDD.declare` | دالة |
| `د_كود_زد_ZDD_ريوردير` | `dd.cudd_zdd.ZDD.reorder` | دالة |
| `د_كود_زد_ZDD_سوبورت` | `dd.cudd_zdd.ZDD.support` | دالة |
| `د_كود_زد_ZDD_سوك` | `dd.cudd_zdd.ZDD.succ` | دالة |
| `د_كود_زد_ZDD_عدد` | `dd.cudd_zdd.ZDD.count` | دالة |
| `د_كود_زد_ZDD_فار` | `dd.cudd_zdd.ZDD.var` | دالة |
| `د_كود_زد_ZDD_فار_عند_ليفيل` | `dd.cudd_zdd.ZDD.var_at_level` | دالة |
| `د_كود_زد_ZDD_فرّغ` | `dd.cudd_zdd.ZDD.dump` | دالة |
| `د_كود_زد_ZDD_فورال` | `dd.cudd_zdd.ZDD.forall` | دالة |
| `د_كود_زد_ZDD_قدّر` | `dd.cudd_zdd.ZDD.quantify` | دالة |
| `د_كود_زد_ZDD_كوب` | `dd.cudd_zdd.ZDD.cube` | دالة |
| `د_كود_زد_ZDD_كونفيجور` | `dd.cudd_zdd.ZDD.configure` | دالة |
| `د_كود_زد_ZDD_ليت` | `dd.cudd_zdd.ZDD.let` | دالة |
| `د_كود_زد_ZDD_ليفيل_من_فار` | `dd.cudd_zdd.ZDD.level_of_var` | دالة |
| `د_كود_زد_ZDD_يت` | `dd.cudd_zdd.ZDD.ite` | دالة |
| `د_كود_زد_ZDD_يكسيست` | `dd.cudd_zdd.ZDD.exist` | دالة |
| `د_كود_زد_ZDD_ينكريف` | `dd.cudd_zdd.ZDD.incref` | دالة |
| `د_كود_زد_فونكتيون` | `dd.cudd_zdd.Function` | دالة |
| `د_كود_زد_فونكتيون_بيك` | `dd.cudd_zdd.Function.pick` | دالة |
| `د_كود_زد_فونكتيون_عدد` | `dd.cudd_zdd.Function.count` | دالة |
| `د_كود_زد_فونكتيون_فورال` | `dd.cudd_zdd.Function.forall` | دالة |
| `د_كود_زد_فونكتيون_ليت` | `dd.cudd_zdd.Function.let` | دالة |
| `د_كود_زد_فونكتيون_يكسيست` | `dd.cudd_zdd.Function.exist` | دالة |
| `د_كود_زد_فونكتيون_يكويف` | `dd.cudd_zdd.Function.equiv` | دالة |
| `د_كود_زد_فونكتيون_يمبليس` | `dd.cudd_zdd.Function.implies` | دالة |
| `د_كود_زد_كاولد_نوت_إنشاء_نود` | `dd.cudd_zdd.CouldNotCreateNode` | دالة |
| `د_كود_فونكتيون` | `dd.cudd.Function` | دالة |
| `د_كود_فونكتيون_بيك` | `dd.cudd.Function.pick` | دالة |
| `د_كود_فونكتيون_عدد` | `dd.cudd.Function.count` | دالة |
| `د_كود_فونكتيون_فورال` | `dd.cudd.Function.forall` | دالة |
| `د_كود_فونكتيون_ليت` | `dd.cudd.Function.let` | دالة |
| `د_كود_فونكتيون_يكسيست` | `dd.cudd.Function.exist` | دالة |
| `د_كود_فونكتيون_يكويف` | `dd.cudd.Function.equiv` | دالة |
| `د_كود_فونكتيون_يمبليس` | `dd.cudd.Function.implies` | دالة |
| `د_مد_MDD` | `dd.mdd.MDD` | دالة |
| `د_مد_MDD_إلى_يكسبر` | `dd.mdd.MDD.to_expr` | دالة |
| `د_مد_MDD_ابلي` | `dd.mdd.MDD.apply` | دالة |
| `د_مد_MDD_جد_ور_أضف` | `dd.mdd.MDD.find_or_add` | دالة |
| `د_مد_MDD_ديكريف` | `dd.mdd.MDD.decref` | دالة |
| `د_مد_MDD_ريف` | `dd.mdd.MDD.ref` | دالة |
| `د_مد_MDD_فار_عند_ليفيل` | `dd.mdd.MDD.var_at_level` | دالة |
| `د_مد_MDD_فرّغ` | `dd.mdd.MDD.dump` | دالة |
| `د_مد_MDD_كوليكت_جارباج` | `dd.mdd.MDD.collect_garbage` | دالة |
| `د_مد_MDD_ليفيل_من_فار` | `dd.mdd.MDD.level_of_var` | دالة |
| `د_مد_MDD_يت` | `dd.mdd.MDD.ite` | دالة |
| `د_مد_MDD_ينكريف` | `dd.mdd.MDD.incref` | دالة |
| `د_مد_بد_إلى_مد` | `dd.mdd.bdd_to_mdd` | دالة |
| `د_بد_جروث_عامل` | `dd.bdd.GROWTH_FACTOR` | ثابت |
| `د_بد_ريوردير_ستارتس` | `dd.bdd.REORDER_STARTS` | ثابت |
| `د_بد_ريوردير_عامل` | `dd.bdd.REORDER_FACTOR` | ثابت |
| `د_دمب_LEX_LOG` | `dd.dddmp.LEX_LOG` | ثابت |
| `د_دمب_YACC_LOG` | `dd.dddmp.YACC_LOG` | ثابت |
| `د_دمب_بارسير_LOG` | `dd.dddmp.PARSER_LOG` | ثابت |
| `د_دمب_تابمودول` | `dd.dddmp.TABMODULE` | ثابت |
| `د_كود_افتراضي_ميموري` | `dd.cudd.DEFAULT_MEMORY` | ثابت |
| `د_كود_زد_افتراضي_ميموري` | `dd.cudd_zdd.DEFAULT_MEMORY` | ثابت |
| `د_مد_PLY_LOG` | `dd.mdd.PLY_LOG` | ثابت |
| `د_مد_تابمودول` | `dd.mdd.TABMODULE` | ثابت |
