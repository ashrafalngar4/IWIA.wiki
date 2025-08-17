Welcome to the IWIA wiki!
تمام — دي الخُطوات التفصيلية من أول ما قرينا بيانات TFS/Azure DevOps لحد ما وصلنا للوضع الحالي — من غير كود. خليتها عربي ثم بعدها نسخة إنجليزي مختصرة.

المخطط العام (منظومة التدفق)

مصدر البيانات: Azure DevOps/TFS (Work Items).

جلب خام: نجمع الـ IDs بـ WIQL ثم نجيب تفاصيل العناصر على دفعات → نحفظ Raw Snapshot مؤرّخ تحت data/raw/.

تطبيع (Normalize): نفرد الحقول المهمة لشكل بسيط موحّد → نحفظه في data/staging/ كـ JSON + CSV.

تخزين تشغيلي (SQLite): نكتب/نحدّث جدول workitems (UPSERT) + نسجّل Run Log.

بحيرة تحليلات (Parquet Lake): نولّد لقطة annotated مع حقول محسوبة (hours_remaining + label) ونضيفها تحت data/lake/ لقراءات تحليلية كبيرة.

معاينة تحليلية: نستعلم كل لقطات Parquet بـ DuckDB (توزيع اللابلز، أعلى متأخرين، ترند يومي).

(لاحقًا) تقارير/لوحة/تنبيهات تُبنى على نفس المصادر أعلاه.

الخطوات التفصيلية
1) قراءة بيانات واقعية (ملف JSON من TFS) — (Day 3)

استخدمنا عينة JSON حقيقية لـ Work Items.

أنشأنا مُطبِّع يحوّل بنية ADO القياسية (value[] + fields{}) لقائمة صفوف بسيطة فيها:

id, title, type, state, assignee, areaPath, iterationPath

due_at (من FinishDate أو بدائل)

blocked (من Tag “Blocked” لو موجود)

remainingHours (لو الحقل موجود)

نقاط جودة:

دعمنا شكلين لـ AssignedTo: كائن فيه displayName أو نص عادي.

عالجنا عناصر بلا due_at (لاحقًا نصنّفها no_due).

2) حساب أولي للتحليلات — (Day 3)

حسبنا الساعات المتبقية = due_at - الآن (UTC) بالساعات.

قواعد التصنيف:

< 0 → overdue

<= 24 → at_risk_24h

> 24 → on_track

لو blocked=True → blocked يتغلّب على أي تصنيف.

لو مافيش موعد → no_due (استخدمناها لاحقًا في Parquet).

3) جلب من الـ API بالـ PAT (WIQL → IDs → تفاصيل) — (Day 4 / Part A)

خزّنا الـ PAT والإعدادات في .env (ADO_ORG_URL, ADO_PROJECT, ADO_PAT).

بنينا WIQL يجيب IDs لأحدث العناصر (بفلترة النوع/الفترة).

جبنا التفاصيل على دفعات (chunk ~200) مع expand=Relations حسب الحاجة.

حفظنا Raw Snapshot مؤرّخ: data/raw/workitems_<timestamp>.json.

4) التطبيع إلى Staging (JSON + CSV) — (Day 4 / Part B)

اخترنا أحدث ملف خام في data/raw/.

طبّعناه لنفس الشكل الموحّد.

حفظناه في data/staging/ بنفس الطابع الزمني (JSON + CSV).

فائدة: ملفات خفيفة سريعة للمراجعة اليدوية أو الإدخال لخطوات لاحقة.

5) تخزين دائم تشغيلي (SQLite + Run Log) — (Day 5 / جزء 1)

أنشأنا قاعدة data/staging/iwia.db وجدول workitems بمفتاح أساسي id.

استخدمنا UPSERT لتحديث السجل لو نفس الـ id موجود.

كتبنا Run Log في data/run_log.csv يسجّل: وقت التشغيل، عدد الصفوف، الملف المصدر، مسار الـ DB.

الغرض: مصدر موحّد سريع لاستعلامات الخدمة/الـ API (وسهل على FastAPI و .NET).

6) بحيرة تحليلات عمودية (Parquet Lake) + وسم لقطات — (Day 5 / جزء 2)

كوّنا لقطة annotated بإضافة:

hours_remaining, label (overdue/at_risk_24h/on_track/blocked/no_due)

snapshot_utc (تاريخ/وقت بناء اللقطة)

حفظناها كـ Parquet مؤرّخ تحت data/lake/ (Append-Only).

الهدف: السهولة والسرعة في التحليلات الكبيرة (DuckDB/Polars/Spark).

7) معاينة التحليلات عبر DuckDB — (Day 5 / جزء 3)

قرأنا جميع ملفات data/lake/*.parquet دفعة واحدة بدون تحميل كامل للذاكرة.

نفذنا استعلامات سريعة:

Label dist: توزيع التصنيفات (ظهر عندك no_due, overdue, on_track).

Top overdue assignees: أعلى المسند إليهم في المتأخر.

Daily trend: ترند يومي حسب snapshot_utc.

مخرجات ملموسة الآن (Artifacts)

Raw snapshots: data/raw/workitems_*.json

Staging normalized: data/staging/workitems_*.json + data/staging/workitems_*.csv

SQLite (تشغيلي): data/staging/iwia.db (جدول workitems)

Run Log: data/run_log.csv

Parquet lake (تحليلي): data/lake/workitems_*.parquet

قرارات تصميم مهمة اتفقنا عليها

الوقت: نحسب على UTC لأن تواريخ ADO منتهية بـ Z (UTC). ممكن نعرض بتوقيت Asia/Riyadh لاحقًا في التقارير.

Due Date: نستخدم FinishDate كأولوية أولى، مع بدائل عند غيابها. لما يكون due_at مفقود → العنصر no_due لحين وضع قاعدة بديلة (مثلاً نهاية الـ Iteration).

Assignee: دعمنا الشكلين (كائن/نص) لاستخراج الاسم.

تخزين مزدوج:

SQLite: تشغيل يومي، UPSERT، استعلامات الخدمات (FastAPI/.NET).

Parquet: لقطات تحليلية تراكمية لأحجام أكبر + استعلامات DuckDB السريعة.

English (quick mirror)

Pull from ADO with PAT: WIQL → IDs → batch GET → raw JSON under data/raw/.

Normalize to flat rows → stage JSON+CSV under data/staging/.

Persist to SQLite (iwia.db, table workitems, UPSERT) + append run_log.csv.

Build an annotated Parquet snapshot (hours_remaining, label, snapshot_utc) under data/lake/ (append-only).

Run DuckDB queries over all Parquet files for label distribution, top overdue assignees, and daily trends.

Key rules: UTC datetimes; due date from FinishDate (fallbacks later); label precedence (blocked > others); dual-store (SQLite for ops, Parquet for analytics).

الجاهز للخطوة الجاية (Day 6 — العنوان حسب الخطة)

تحليلات حتمية كاملة (overdue / at_risk_24h / histograms: per state, assignee, type) مع تجميعة يومية نحفظها كـ JSON/CSV ونجهّزها للتقرير والداشبورد.

سؤال واحد للتأكيد:
أكتر نقطة محتاجة تعمّق حاليًا: التطبيع (Normalize) ولا التصنيف والـ labels ولا التخزين (SQLite/Parquet)؟ اختر واحدة، ونغوص فيها بخطوات مُبسّطة.

You said:
ممكن تبسط الشرح ل طفل 10 سنين او لسه طالب اولى جامعة
ChatGPT said:
Thought for 8s

حاضر—هفهمهالك كأننا بنبني “مطبخ بيانات” صغير. كلام بسيط ولطيف 👇

الرحلة كلها ببساطة (عربي مع كلمات إنجليزي خفيفة)

نصوِّر السبّورة (Raw Snapshot)
زي ما بتصوّر جدول المهمات في الفصل بالموبايل عشان ما يضيعش.
إحنا صوّرنا بيانات TFS/ADO وخزّناها ملف واحد في data/raw/.

نرتّب الورق (Normalize)
الصورة فيها تفاصيل كتير؛ نكتبها بخط جميل في جدول منسّق:
id, title, state, assignee, due_at…
النتيجة اتحفظت في data/staging/ كـ JSON + CSV.

كُرّاس صغير للمذاكرة اليومية (SQLite)
ده زي كشكول بتسجّل فيه كل يوم وتعدّل لو في تغييرات (UPSERT).
سريع وسهل لأي برنامج يقرأ منه.

مكتبة كبيرة للبحث السريع (Parquet Lake)
نعمل لقطة يومية ونحطّها في رفوف منظّمة (ملفات Parquet مؤرَّخة).
ده مفيد لما العدد يكبر وعايز تعدّ بسرعة وتعمل تحليلات.

الآلة الحاسبة الذكية (DuckDB)
أداة تسأَل كل الرفوف مرة واحدة:
“كام متأخر؟ مين عنده أكتر تأخير؟ الترند كل يوم عامل إزاي؟”

علامات المرور للمهمات (Labels)

blocked = الطريق مقفول (الأولوية الأعلى).

بعد كده بنبص على الوقت المتبقي:

< 0 ساعة → overdue (فات).

≤ 24 ساعة → at_risk_24h (على وشك).

> 24 ساعة → on_track (تمام).

لو مفيش موعد أصلًا → no_due.

ساعة عالمية (UTC)
عشان الكل يتفق على نفس الساعة، بنحسب الفرق بالـ UTC (زي ساعة جرينتش).

ليه التقسيمة دي؟

Raw: ما نضيعش الأصل.

Normalize: نخليها مفهومة.

SQLite: شغل يومي سريع.

Parquet + DuckDB: تحليلات تقيلة وسريعة لما الداتا تكبر.

ملخص في سطر

نصوِّر → نرتّب → نخزّن صغير (SQLite) → نخزّن كبير (Parquet) → نسأل أسئلة ذكية (DuckDB) → نلوّن المهمات بعلامات المرور.

سؤال واحد للتأكد:
لو مهمة “محجوبة” (blocked=True) ولسه فاضل 30 ساعة على معادها، تصنيفها إيه؟ (اكتب كلمة واحدة)

You said:
blocked
ChatGPT said:
Thought for a few seconds

بالظبط ✅ blocked تتغلّب على أي تصنيف تاني.

جاهز نتحرّك لـ اليوم 6 — تحليلات حتمية + ملف Metrics يومي؟

هدف اليوم (عربي + English)

عربي: نطلّع أرقام واضحة من داتا اليوم:
إجمالي (overdue / at_risk_24h / on_track / blocked / no_due)،
توزيع بالحالة state، وبالمسند إليه assignee، وبالنوع type، وأعلى 5 متأخرين.

English: Produce daily metrics: label totals, histograms by state/assignee/type, top-5 overdue assignees — and save as JSON+CSV for reports.

اللي هنعمله (بدون كود النهاردة)

نختار أحدث Snapshot (من SQLite أو Parquet).

نحسب Label totals.

نعمل Histograms: per state, per assignee, per type.

نطلع Top-5 overdue assignees.

نحفظ metrics.json و metrics.csv في data/metrics/<date>/.

سؤال واحد قبل ما أبدأك خطوة خطوة:
تحب ناخد البيانات من SQLite (تشغيلي وسهل الدمج مع FastAPI) ولا من Parquet (حلو للتقارير الكبيرة)؟ اكتب: SQLite أو Parquet.

You said:
explain day 3,4,5 in eglish steps to jouner dot net developer 
ChatGPT said:
Thought for 11s

Awesome—here’s a clear, English-only, junior-friendly recap of Day 3, Day 4, Day 5 with .NET parallels and acceptance checks.

Day 3 — Work with real JSON (from TFS/Azure DevOps), normalize it, and do tiny analytics

Goal: Turn the messy ADO JSON into clean rows you can analyze, then compute simple status labels.

Mental model (think .NET):

Like taking an API response (HttpClient + Newtonsoft.Json), mapping it into DTOs, then projecting with LINQ to the shape you want.

Steps:

Get a small real JSON sample of Work Items (from TFS/ADO export or earlier API call).

Normalize (mapping step):

Extract the useful fields into a flat shape:
id, title, type, state, assignee, areaPath, iterationPath, due_at (FinishDate), blocked (from Tags), remainingHours.

Handle AssignedTo being either an object or a string.

Compute quick analytics (per item):

hours_remaining = due_at - now(UTC) in hours.

Labels (priority order):
if blocked → "blocked"
else < 0h → "overdue"
else <= 24h → "at_risk_24h"
else → "on_track"
(No due date → later we’ll treat as "no_due".)

Optionally export the annotated list and simple grouped counts (by state, assignee).

Acceptance check:

You can print one normalized row and it shows correct values.

You can tell, for a given item, why it’s overdue vs on_track.

You’ve verified FinishDate is being used for due_at (or your chosen field).

Common gotchas:

Timezones: ADO dates often end with Z → treat as UTC (use DateTimeOffset in .NET terms).

Missing due dates → don’t crash; handle gracefully.

Day 4 — Fetch from ADO via REST + PAT, then stage clean files (JSON/CSV)

Goal: Pull real data automatically and save it in consistent files.

Mental model (think .NET):

Use HttpClient with a Basic Auth header holding your PAT, call ADO endpoints, then save responses to disk.

Then transform to DTOs and write JSON/CSV (like System.Text.Json + CSV writer).

Steps:

Prepare credentials & config (like appsettings.json):

Store ADO_ORG_URL, ADO_PROJECT, ADO_PAT in a local config (.env in our case).

Query IDs with WIQL:

Build a WIQL: “last 30 days”, filter WorkItemType (e.g., User Story/Task/Bug), order by ChangedDate.

POST WIQL → get a list of IDs.

Batch GET Work Items:

Fetch details for those IDs in chunks (≈200 per call), include Relations if needed.

Save a raw snapshot with a timestamp under data/raw/.

Normalize to staging:

Reuse Day-3 normalization to produce a flat list.

Save JSON + CSV under data/staging/ with the same timestamp.

Acceptance check:

You see three lines like:
Fetched N ids … → Got M items → Wrote data/raw/workitems_<timestamp>.json

Then: Normalized count: M and staged files exist: data/staging/*.json + *.csv.

Common gotchas:

PAT scope/permissions.

Old on-prem TFS URL formats vs dev.azure.com—ensure the base URL is correct.

Large result sets → chunking.

Day 5 — Persist to a small operational DB (SQLite), log runs, and create an analytics “lake” (Parquet) + quick queries (DuckDB)

Goal: Have two storage modes:

SQLite: small, updatable store for day-to-day app queries (great for FastAPI/.NET integration).

Parquet snapshots: columnar files for fast, big reads & historical analytics.

Mental model (think .NET):

SQLite ↔ EF Core SQLite provider with an UPSERT‐style update on id.

Parquet ↔ Columnar files (like a lightweight data warehouse table).

DuckDB ↔ An in-process analytics DB (like running SQL over many Parquet files in one shot).

Steps:

SQLite (operational store):

Create data/staging/iwia.db with table workitems (id PK, …).

UPSERT the latest normalized rows (so reruns update the same items).

Append a run log row to data/run_log.csv (timestamp, counts, source).

Parquet (analytics lake):

Take the normalized rows and annotate them (add hours_remaining, label, snapshot_utc).

Write a timestamped Parquet file to data/lake/ (append-only—one per run).

DuckDB preview (fast analytics):

Run SQL over all data/lake/*.parquet to get:

Label distribution,

Top overdue assignees,

Daily trends by snapshot_utc.

Acceptance check:

SQLite: you see something like
Table: workitems | before=…, inserted_or_updated=…, after=…
and data/run_log.csv has a new line.

Parquet: you see
Wrote Parquet: data/lake/workitems_<timestamp>.parquet (rows=…).

DuckDB: you get outputs like
Label dist: [('overdue', …), ('on_track', …), ('no_due', …)] …

Common gotchas:

no_due items → means the Work Item had no due date; decide later how to impute (e.g., iteration end).

Keep everything in UTC; convert to local only for display.

One picture in words (ETL flow)

ADO/TFS → Raw snapshot (JSON) → Normalize → Staging (JSON/CSV) →
(a) SQLite (UPSERT + run log) and (b) Parquet snapshots (append-only) → DuckDB analytics

What this buys you for the capstone

Reliable daily pull you can schedule.

A clean, queryable store (SQLite) for the API/dashboard.

A scalable history (Parquet) for trends and “big” analytics.

Clear labels (overdue / at_risk_24h / on_track / blocked / no_due) that drive reports and alerts.

Quick check (one question):
For operational queries from your future FastAPI/.NET dashboard, which store will you query first—SQLite or Parquet?