# دليل شرح المشروع في الانترفيو — AdventureWorks2022 Analysis

> الهدف من الملف ده: تقدر تشرح المشروع من الألف للياء في انترفيو — من غير ما ترجع تقرأ الكود.
> اتكتب بناءً على الكود والملفات الفعلية في الريبو (مش تخمين)، فالأرقام هنا هي نفسها اللي في الداشبورد.

## فهرس سريع
1. [Elevator Pitch (30 ثانية / 2 دقيقة)](#pitch)
2. [نظرة عامة على المشروع](#overview)
3. [خطوات المشروع End-to-End](#steps)
4. [شرح قاعدة البيانات بالتفصيل](#database)
5. [أهم تقنيات SQL المستخدمة](#sql-tech)
6. [مرحلة Python بالتفصيل](#python)
7. [مرحلة Power BI بالتفصيل](#powerbi)
8. [أهم النتائج (Key Findings) — جاهزة للعرض](#findings)
9. [خريطة الـ 17 سؤال business ← الملف اللي جاوبها](#question-map)
10. [أسئلة متوقعة في الانترفيو + إجابات جاهزة](#qa)
11. [قاموس مصطلحات سريع](#glossary)
12. [Checklist قبل ما تدخل الانترفيو](#checklist)

---

<a id="pitch"></a>
## 1. Elevator Pitch

### نسخة 30 ثانية
> "عملت end-to-end analysis على AdventureWorks2022 — دي standard sample database بتاعة Microsoft
> لشركة تصنيع دراجات، فيها **72 جدول** OLTP حقيقي. أخدت السؤال المحوري: **$110M إيراد على 3 سنين
> — منين بييجي، فين بيتسرب، وإيه أكبر 3 فرص نمو؟** استخدمت **SQL** (window functions, CTEs, views)
> عشان أستكشف الداتا وأجاوب 13 سؤال، **Python** (pandas, scikit-learn) عشان أعمل حاجات SQL مش
> مريحة فيها زي RFM segmentation بالـ KMeans وanalysis الـ cohort retention، وبعدين بنيت
> **star schema** في SQL نفسه استهلكه **Power BI** في dashboard تفاعلي بـ 4-6 صفحات و24 DAX measure.
> النتيجة: لقيت إن الـ Touring product line بتخسر فلوس، إن 10% من العملاء بيعملوا 81.6% من
> الإيراد، وإن أوروبا هي قصة النمو الحقيقية مش أمريكا."

### نسخة 2 دقيقة (لو طلبوا تفصيل أكتر)
أضف على الكلام اللي فوق:
- **ليه المشروع مهم كمنهجية:** مش مجرد تقارير — كل رقم اتأكد منه قبل ما يتبني عليه حاجة
  (data profiling الأول: نصوص، NULLs، تكرار، تطابق header/detail)، والـ profit اتحسب بـ
  **historical cost** مش الـ cost الحالي (عشان الرقم يبقى صح تاريخياً مش retroactive).
- **الـ single source of truth:** SQL وPython وPower BI الثلاثة بيقروا من نفس الداتا الحية —
  الـ segments اللي Python بيحسبها بترجع تتكتب في SQL (`dbo.CustomerSegments`) وPower BI بيسحبها
  من هناك. مفيش Excel exports منفصلة تتفرق عن بعض وتبقى out of sync.
- **القرار الأهم في المشروع:** لقيت إن "النمو" اللي شكله كويس (عدد الأوردرات ×2.4 بعد يوليو 2013)
  هو في الحقيقة **mix-shift** لأوردرات صغيرة أونلاين — AOV نزل من $3,217 لـ $752. رقم واحد يقدر
  يضلل قرار استراتيجي كامل لو اتقرا من غير سياق.

---

<a id="overview"></a>
## 2. نظرة عامة على المشروع

| البند | التفاصيل |
|---|---|
| **الداتا** | AdventureWorks2022 — SQL Server sample OLTP DB (بيانات شركة تصنيع وبيع دراجات) |
| **الفترة الزمنية** | مايو 2011 → يونيو 2014 (يونيو 2014 شهر ناقص، مُستبعد من كل الترندات الزمنية) |
| **الحجم** | 72 جدول، 31,465 أوردر، 19,119 عميل، 121K سطر مبيعات (fact grain) |
| **الإيراد الرسمي للمشروع** | **$110M** (الرقم اللي في README والداشبورد — فيه ملاحظة تفصيلية في [قسم 8](#findings)) |
| **الربح / الهامش** | Total Profit ≈ **$12.5M** → Profit Margin ≈ **11.4%** |
| **الـ Stack** | SQL Server 2022 (T-SQL) → Python (pandas, scikit-learn, matplotlib/seaborn, pyodbc) → Power BI (PBIP format, DAX) |
| **السؤال المحوري** | فين الفلوس بتيجي، فين بتتسرب (خصومات/منتجات خاسرة/عملاء بيهربوا)، وإيه أكبر 3 فرص نمو؟ |
| **الناتج النهائي** | Dashboard تفاعلي (رابط لايف في README) + Executive Summary (docx صفحتين) + 17 سؤال business متجاوب عليهم |

**ليه المشروع مبني بالترتيب ده (SQL → Python → Power BI)؟**
كل أداة اتستخدمت في المكان اللي هي أقوى فيه:
- **SQL**: أقرب للداتا، أسرع للـ aggregation الكبيرة، وبيتم فيه بناء الـ views اللي كل حاجة تانية
  بتعتمد عليها (خصوصاً حساب الربح الصحيح).
- **Python**: للحاجات اللي SQL تقيلة فيها — clustering (KMeans)، matrix pivoting (cohort)،
  وcombinatorics (market basket pairs).
- **Power BI**: للـ storytelling التفاعلي — مش تحليل جديد، لكن عرض للتحليل اللي خلص فعلاً بشكل
  drillable وسهل للمدير يفهمه في 10 ثواني.

---

<a id="steps"></a>
## 3. خطوات المشروع End-to-End

### المرحلة 1 — SQL: استكشاف + تحليل (7 ملفات في `sql/`)

| # | الملف | الهدف | أهم تقنية |
|---|---|---|---|
| 1 | `01_schema_exploration.sql` | خريطة الـ 72 جدول: row counts، foreign keys حوالين الـ sales core، أعمدة الـ fact tables | `sys.tables`/`sys.partitions` لعدد الصفوف بسرعة من غير `COUNT(*)` على كل جدول |
| 2 | `02_data_profiling.sql` | فحص جودة الداتا **قبل** الثقة في أي رقم: مدى التواريخ، NULLs المتوقعة، تكرار SalesOrderNumber، تطابق SubTotal مع مجموع line items، منطقية التواريخ (Ship قبل Order؟) | Revenue reconciliation query — لو فيه mismatch يبقى فيه مشكلة قبل ما تكمل |
| 3 | `03_sales_analysis.sql` | الترند الشهري، YoY الحقيقي، channel mix (Online/Store)، نمو من عملاء جدد ولا حاليين | `LAG(x, 12)` — يقارن كل شهر بنفس الشهر السنة اللي فاتت عشان الـ seasonality متضحكش عليك |
| 4 | `04_product_profitability.sql` | بناء `Sales.vw_LineProfit` (الفيو الأهم في المشروع)، هامش الربح بالفئة، منتجات خسرانة، أثر الخصومات، dead stock | View واحدة بتتحسب مرة وتتستخدم في كل حاجة بعدها |
| 5 | `05_customer_analysis.sql` | تركيز الإيراد (Pareto)، معدل تكرار الشراء، الوقت للأوردر التاني، سلوك القنوات | `NTILE(10)` للـ deciles، self-join بـ `ROW_NUMBER()` لحساب الفجوة بين أول وتاني أوردر |
| 6 | `06_geo_team_operations.sql` | تكلفة الـ scrap، نمو الـ territories، تأخير الشحن، تحقيق الـ quota، الـ commission مقابل الأداء | `PERCENTILE_CONT` للـ median، pivot بـ `CASE WHEN` جوه aggregate |
| 7 | `07_powerbi_views.sql` + `08_powerbi_views_v2.sql` | بناء الـ star schema (schema اسمه `pbi`) اللي Power BI هيسحب منه مباشرة | `CREATE OR ALTER VIEW` — قابلة لإعادة التشغيل من غير أخطاء |

**ترتيب مهم:** لازم `04` يتشغل قبل `07` لأن `pbi.FactSales` بيعتمد على `Sales.vw_LineProfit`.
ولازم Python notebook 1 يتشغل قبل ما تفتح Power BI لأن `pbi.DimCustomer` بيقرا من
`dbo.CustomerSegments` اللي الـ notebook هو اللي بيكتبها.

### المرحلة 2 — Python: تحليلات متقدمة (2 notebook في `notebooks/`)

| # | الـ Notebook | الهدف | الناتج المكتوب في SQL |
|---|---|---|---|
| 1 | `01_customer_segmentation.ipynb` | RFM (Recency/Frequency/Monetary) لكل عميل + KMeans (k=4) لتقسيمهم لـ segments بأسماء business (VIP / At Risk / Hibernating / New-Promising) | `dbo.CustomerSegments` (19,119 صف) |
| 2 | `02_cohorts_market_basket.ipynb` | Cohort retention heatmap (شهر أول أوردر × نسبة رجوعهم كل شهر بعد كده) + Market basket (support/confidence/lift) بين الـ subcategories | `dbo.CohortRetentionSummary` (45 صف) + `dbo.BasketAffinity` (15 صف) |

تفاصيل المنهجية الكاملة في [قسم 6](#python).

### المرحلة 3 — Power BI: الـ Dashboard (`powerbi/`)

- استيراد 13 view/table من schema `pbi` (مش أي جدول OLTP خام مباشرة).
- بناء star schema: fact واحدة + dimensions متصلة + جداول مستقلة (تفاصيل في [قسم 7](#powerbi)).
- 24 DAX measure (KPIs أساسية + time intelligence + dynamic titles).
- 4-6 صفحات تفاعلية: Executive Overview, Product Profitability, Customer Segments,
  Territory & Team, Customer Behavior, Discounts & Operations.
- الملف بصيغة **PBIP** (project format نصي/JSON) مش **PBIX** التقليدي — قرار متعمد عشان يبقى
  diff-friendly ومتوافق مع git (نقطة كويسة تتقال في انترفيو عن الـ DevOps awareness).

### تسلسل التشغيل الكامل (لو سألوك "إزاي تبني المشروع من الصفر؟")
```
1. Restore AdventureWorks2022.bak على SQL Server محلي
2. تشغيل sql/01 → 02 → 03 → 04 → 05 → 06 بالترتيب (استكشاف + تحليل)
3. تشغيل sql/07 (star schema views — يعتمد على 04)
4. تشغيل notebooks/01 (يكتب CustomerSegments) ثم notebooks/02 (يكتب Cohort + Basket)
5. تشغيل sql/08 (views إضافية تعتمد على نواتج notebook 01)
6. فتح powerbi/AdventureWorksDashboard.pbip في Power BI Desktop → Refresh
```

---

<a id="database"></a>
## 4. شرح قاعدة البيانات بالتفصيل

ده الجزء اللي غالباً هيتسأل فيه أكتر حاجة، فخليه واضح في دماغك: **فيه قاعدتين مفهوميًا هنا**،
مبنيين فوق نفس الـ SQL Server instance:

1. **الـ OLTP الأصلية** (AdventureWorks2022 نفسها) — مصمَّمة عشان تسجّل عمليات (transactional)،
   مُطبَّعة (normalized) جداً، 72 جدول.
2. **الـ star schema** اللي انت بنيته فوقها كـ **views** (schema `pbi`) — مصمَّمة عشان القراءة
   والتحليل السريع (analytical)، مش مطبَّعة، الغرض منها إن Power BI يفهمها بسهولة.

الفرق ده نفسه سؤال كلاسيكي في انترفيوهات الـ data/BI — إنك تقدر تشرحه معناه إنك فاهم OLTP vs OLAP.

### 4.1 قاعدة البيانات الأصلية (OLTP) — الجداول المحورية

AdventureWorks مقسّمة لـ schemas حسب الوظيفة (مش كل الجداول اتلمست، بس دول اللي المشروع اشتغل عليهم):

| Schema | مسؤوليته | أهم الجداول المستخدمة هنا |
|---|---|---|
| `Sales` | كل حاجة بتخص البيع | `SalesOrderHeader`, `SalesOrderDetail`, `Customer`, `Store`, `SalesTerritory`, `SalesPerson`, `SalesPersonQuotaHistory`, `SpecialOffer` |
| `Production` | المنتج والتصنيع | `Product`, `ProductSubcategory`, `ProductCategory`, `ProductCostHistory`, `ProductInventory`, `WorkOrder`, `ScrapReason` |
| `Person` | بيانات الأفراد (مشتركة بين موظفين وعملاء) | `Person` |
| `dbo` | جداول عامة + الجداول الجديدة اللي المشروع أضافها | `CustomerSegments`, `CohortRetentionSummary`, `BasketAffinity` (كتبهم Python) |

### 4.2 العلاقات المحورية (مبسّطة على اللي المشروع استخدمه فعلاً)

```
Sales.Customer ──< Sales.SalesOrderHeader ──< Sales.SalesOrderDetail >── Production.Product
     │                     │  │                                              │
     │ (StoreID/PersonID   │  └──> Sales.SalesTerritory                      ├──> Production.ProductSubcategory ──> Production.ProductCategory
     │  اختياريين -        │  └──> Sales.SalesPerson ──> Person.Person       ├──> Production.ProductCostHistory   (تاريخي: StartDate/EndDate)
     │  عميل فرد أو محل)    │                            │                    ├──> Production.ProductInventory     (كمية موجودة)
     │                     │                            └──> SalesPersonQuotaHistory   └──> Production.WorkOrder ──> Production.ScrapReason
     └──> Sales.Store                     Sales.SalesOrderDetail >── Sales.SpecialOffer
```

**النقط اللي لازم تعرف تشرحها:**
- **`Customer` مش شخص بس:** عنده `PersonID` أو `StoreID` (واحد منهم NULL دايماً) — يعني عميل
  ممكن يكون فرد أو محل (B2B). ده اللي بنى عليه تحليل "Individual vs Store behavior".
- **`SalesOrderHeader` (order) مقابل `SalesOrderDetail` (order line):** الـ header فيه حاجة واحدة
  لكل أوردر (تاريخ، عميل، territory)، والـ detail فيه سطر لكل منتج جوه الأوردر (ممكن أوردر واحد
  فيه أكتر من منتج). **الـ grain الأساسي لكل تحليل الربحية هو الـ detail (line level)** مش الـ header.
- **`ProductCostHistory` هي مفتاح دقة تحليل الربحية:** فيها أكتر من صف لكل منتج، كل صف بتكلفته
  في فترة زمنية (`StartDate`/`EndDate`). ده معناه سعر التكلفة اتغير مع الوقت، ولازم تربط كل عملية
  بيع بالتكلفة اللي كانت سارية **وقت البيع** مش تكلفة النهاردة.
- **`SalesPersonID` بيبقى NULL في أوردرات الأونلاين** — ده NULL متوقع مش خطأ في الداتا (اتفحص في
  الـ profiling الأول).

### 4.3 الـ View المحورية: `Sales.vw_LineProfit`

دي أهم حاجة تقدر تشرحها بالتفصيل لأنها الأساس اللي كل حاجة تانية بُنيت فوقه:

```sql
CREATE OR ALTER VIEW Sales.vw_LineProfit AS
SELECT
    d.SalesOrderID,
    d.ProductID,
    h.OrderDate,
    d.OrderQty,
    d.UnitPriceDiscount,
    d.SpecialOfferID,
    d.LineTotal                                          AS Revenue,
    d.OrderQty * COALESCE(ch.StandardCost, p.StandardCost) AS Cost,
    d.LineTotal - d.OrderQty * COALESCE(ch.StandardCost, p.StandardCost) AS Profit
FROM Sales.SalesOrderDetail d
JOIN Sales.SalesOrderHeader h ON d.SalesOrderID = h.SalesOrderID
JOIN Production.Product p     ON d.ProductID = p.ProductID
LEFT JOIN Production.ProductCostHistory ch
       ON ch.ProductID = d.ProductID
      AND h.OrderDate >= ch.StartDate
      AND h.OrderDate <= COALESCE(ch.EndDate, '9999-12-31');
```

**ليه اتبنت كده بالظبط:**
- الـ `LEFT JOIN` مع شرط التاريخ بين `StartDate`/`EndDate` هو اللي بيمسك التكلفة **الصحيحة وقت
  البيع**. لو مفيش صف مطابق في `ProductCostHistory` (منتج قديم مفيهوش تاريخ تكلفة) بيرجع
  `COALESCE` للـ `Product.StandardCost` الحالي كـ fallback.
- اتعملت **view** مش query متكرر، عشان أي تحليل بعد كده (SQL أو Power BI) يستخدم نفس تعريف
  الربح بالظبط — لو غيّرت طريقة الحساب، بتغيرها في مكان واحد.
- `CREATE OR ALTER` بدل `CREATE` عشان الملف يبقى قابل لإعادة التشغيل (idempotent) من غير ما
  يرمي error لو الـ view موجودة.

### 4.4 الـ Star Schema (`pbi` schema) — اللي Power BI بيستهلكه

ده الجزء التاني من قاعدة البيانات — مبني بمنطق **Kimball star schema** الكلاسيكي:
fact واحدة في النص، وdimensions حواليها.

```
                              pbi.DimDate
                                   │
   pbi.DimProduct ─────────  pbi.FactSales  ───────── pbi.DimCustomer
   (Product→Subcat→Cat)     (grain: سطر بيع واحد)     (Individual/Store + Segment من Python)
                             121K صف                        │
                              │        │                    │
                   pbi.DimTerritory  pbi.DimSalesPerson      │
                                                              │
              pbi.DimOrderType (New/Returning per order) ────┤
              pbi.DimOffer (تفاصيل الخصم/العرض) ─────────────┘
```

**جداول مستقلة (Disconnected / Island Tables)** — مش متربطة بعلاقة مع الـ fact، بتتغذى مباشرة
في measures أو visuals محددة:
`pbi.DeadStock`, `pbi.QuotaAttainment`, `pbi.RepeatPurchaseSegments`, `pbi.RepeatPurchaseStats`,
`dbo.CohortRetentionSummary`, `dbo.BasketAffinity`.

> **نقطة تستاهل تتقال في الانترفيو:** مش كل جدول لازم يبقى جزء من الـ star schema. الجداول دي
> عبارة عن نتيجة تحليل جاهزة (summary/pre-aggregated) بتتعرض لوحدها في جدول أو كارت، مفيهاش
> فايدة إنها تتربط بعلاقات لأن مفيش تفاعل (slicing) مطلوب منها مع باقي الموديل.

**تفاصيل الـ grain والعلاقات (من ملفات الموديل الفعلية):**

| من (FactSales) | إلى | النوع |
|---|---|---|
| `OrderDate` | `DimDate[Date]` | Many-to-One |
| `ProductID` | `DimProduct[ProductID]` | Many-to-One |
| `CustomerID` | `DimCustomer[CustomerID]` | Many-to-One |
| `TerritoryID` | `DimTerritory[TerritoryID]` | Many-to-One |
| `SalesPersonID` | `DimSalesPerson[SalesPersonID]` | Many-to-One |
| `SalesOrderID` | `DimOrderType[SalesOrderID]` | Many-to-One |
| `SpecialOfferID` | `DimOffer[SpecialOfferID]` | Many-to-One |

- **الـ grain الرسمي لـ `FactSales`**: **سطر واحد في الأوردر (order line)** — نفس الـ grain بتاع
  `Sales.vw_LineProfit`. مش أوردر، مش يوم، مش منتج مجمّع.
  كل الـ ID columns (SalesOrderID, ProductID, CustomerID...) متعمولها **Hide** في الموديل —
  القراءة والفلترة بتتم من الـ Dimensions بس، مش من الـ Fact مباشرة (best practice قياسية).
- **`DimDate` معمول Mark as Date Table** (عشان `SAMEPERIODLASTYEAR`/`TOTALYTD` يشتغلوا صح) —
  مبني بجدول تواريخ متولّد بـ `ROW_NUMBER()` جوه SQL (تقنية "tally table"/"numbers table")
  مش جدول تقويم حقيقي متخزن.
- **`DimCustomer` هو نقطة الالتقاء بين SQL وPython:** بيعمل `LEFT JOIN` على `dbo.CustomerSegments`
  اللي كتبتها Python. ده معناه عمود الـ `Segment` في الموديل مصدره نموذج ML مش SQL rule.
- **مهم:** `DimProduct` بيسحب `ListPrice`/`StandardCost` **الحاليين** (current-state، SCD Type 1) —
  لكن ده منفصل تماماً عن حساب الربح، لأن `FactSales.Cost`/`Profit` جايين أصلاً محسوبين مسبقاً من
  `vw_LineProfit` بالتكلفة التاريخية الصحيحة. يعني لو حد سألك "الموديل بتاعك بيتعامل مع Slowly
  Changing Dimensions إزاي؟" — الإجابة الصادقة: **الـ dimension نفسها Type 1 (مفيهاش تاريخ)،
  لكن الحقيقة التاريخية (fact) محفوظة بالفعل جواها من مرحلة SQL قبل ما توصل للموديل.**

### 4.5 الجداول اللي أضافتها Python (Reverse ETL بسيط)

| الجدول | مين كتبه | المحتوى |
|---|---|---|
| `dbo.CustomerSegments` | `notebooks/01` | RFM values + Segment name لكل عميل (19,119 صف) |
| `dbo.CohortRetentionSummary` | `notebooks/02` | متوسط % الاحتفاظ بالعملاء لكل شهر، مقسّم قبل/بعد يوليو 2013 |
| `dbo.BasketAffinity` | `notebooks/02` | أقوى 15 زوج subcategories بيتباعوا مع بعض (lift) |

القرار المعماري هنا: بدل ما Python يبقى "جزيرة" منفصلة (تحليل في notebook وخلاص)، النتائج بترجع
تتكتب في نفس الـ SQL Server، فـ Power BI (وأي أداة تانية) تقدر تقراها كأنها أي جدول عادي. ده
بيحل مشكلة كلاسيكية في مشاريع الداتا: تلات مصادر حقيقة مختلفة (SQL report / Python notebook /
Excel export) بتفترق عن بعضها بمرور الوقت.

---

<a id="sql-tech"></a>
## 5. أهم تقنيات SQL المستخدمة

| التقنية | استخدمتها فين | ليه بالظبط |
|---|---|---|
| `LAG(x, 12) OVER (ORDER BY Yr, Mo)` | `03_sales_analysis.sql` (YoY) | تجيب نفس الشهر من 12 شهر اللي فات في نفس الصف — تقارن Yoy حقيقي بيتحكم في الـ seasonality |
| `NTILE(10) OVER (ORDER BY Revenue DESC)` | `05_customer_analysis.sql` (Pareto) | تقسم العملاء لـ 10 مجموعات متساوية العدد بالترتيب — أسهل من `PERCENT_RANK` لما محتاج مجموعات ثابتة العدد (deciles) |
| `ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY OrderDate)` + self-join | `05_customer_analysis.sql` (time to 2nd order) | ترقيم أوردرات كل عميل، وبعدين self-join بين rn=1 وrn=2 عشان تحسب الفرق بالأيام بين أول وتاني أوردر |
| `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY ...)` | `05`, `08` (median days to 2nd order) | الـ **median** أدق من الـ average هنا لأن التوزيع بيبقى فيه outliers (عملاء رجعوا بعد سنين) |
| `SUM(...) OVER ()` / `SUM(SUM(...)) OVER (ORDER BY Decile)` | `05_customer_analysis.sql` (cumulative %) | window function فوق aggregate عادي — تجيب %من الإجمالي والـ running total في نفس الاستعلام من غير subquery إضافي |
| CTEs متعددة الطبقات (`WITH x AS (...)`) | كل الملفات تقريباً | تفكيك منطق معقد (زي حساب أول أوردر، ثم مقارنته بالسنة الحالية) لخطوات مقروءة بدل query واحد متشابك |
| `CREATE OR ALTER VIEW` | `04`, `07`, `08` | views قابلة لإعادة التشغيل، وبتخلي تعريف الربح/الـ star schema في مكان واحد يتستخدم من كذا جهة |
| `CASE WHEN` جوه `GROUP BY`/pivot يدوي | `06` (quota 2012 vs 2013 columns) | تحويل صفوف لأعمدة (pivot بسيط) من غير `PIVOT` operator |

---

<a id="python"></a>
## 6. مرحلة Python بالتفصيل

### 6.1 RFM Segmentation + KMeans (`notebooks/01_customer_segmentation.ipynb`)

**الخطوات بالترتيب:**
1. **سحب RFM من SQL مباشرة** (مش من Excel) لكل عميل: `Recency` (أيام من آخر أوردر لـ snapshot
   date `2014-06-30`)، `Frequency` (عدد الأوردرات)، `Monetary` (إجمالي الإنفاق).
2. **Log-transform لـ Frequency وMonetary** (`np.log1p`) — لأن التوزيع كان **skewed جداً لليمين**
   (بعض حسابات المحلات بتنفق 100 ضعف الباقي؛ الـ max في Monetary كان $877K مقابل median $549).
   من غير الـ log transform، الـ KMeans كان هيشوف الـ "whales" بس ويهمل باقي التوزيع.
3. **Standardization** (`StandardScaler`) — عشان الـ 3 features تبقى بنفس المقياس قبل الـ clustering
   (KMeans بيعتمد على المسافة الإقليدية، فلو feature واحد بمقياس أكبر هيسيطر على النتيجة).
4. **اختيار k بالـ Elbow Method** — جرّبت k من 2 لـ 8، رسمت الـ inertia، واستقرت على **k=4**.
5. **KMeans مع `random_state=42`** — عشان النتيجة تبقى **قابلة لإعادة الإنتاج** (reproducible)،
   نفس الكلسترة هتطلع كل مرة تشغّل فيها الكود.
6. **تسمية الـ clusters بالـ business logic مش hardcoded thresholds:** رتّبت الـ centroids
   (Recency الأقل أحسن، Frequency/Monetary الأعلى أحسن) واستنتجت الاسم من الترتيب:
   - **VIP** (6,032 عميل، 89.4% من الإيراد، متوسط إنفاق $16,280)
   - **At Risk** (471 عميل، كانوا بينفقوا $12,602 في المتوسط، غايبين ~849 يوم)
   - **Hibernating** (3,750 عميل، قيمة منخفضة وقديمة)
   - **New / Promising** (8,866 عميل، أحدث recency بس إنفاق منخفض $57 — دول عملاء الأونلاين
     بعد يوليو 2013)
7. **الكتابة في SQL:** `dbo.CustomerSegments` (DROP + CREATE + `fast_executemany` insert).

### 6.2 Cohort Retention (`notebooks/02`, الجزء الأول)

- Cohort = شهر أول أوردر لكل عميل. لكل cohort بتتبع أي % منهم عمل أوردر تاني في كل شهر بعد كده
  (`MonthIndex` = الفرق بالشهور بين `OrderMonth` و`CohortMonth`).
- الناتج: **retention heatmap** (شهور × cohorts).
- قارنت متوسط منحنى الاحتفاظ لـ cohorts **قبل** يوليو 2013 مقابل **بعد** — عشان تحدد كمياً إزاي
  جودة العميل اتغيرت مع انفجار الأونلاين.
- الناتج بيتكتب في `dbo.CohortRetentionSummary` (متوسط retention % لكل مجموعة، لكل شهر).

### 6.3 Market Basket Analysis (`notebooks/02`, الجزء التاني)

- الشغل على مستوى **Subcategory** مش Product (لأن الـ Product فيه تنويعات مقاس/لون كتير جداً
  هتفرق العينة).
- 3 مقاييس لكل زوج subcategories ظهروا في نفس الأوردر:
  - **Support** = % الأوردرات اللي فيها الزوج مع بعض
  - **Confidence (A→B)** = احتمال شراء B لو اشتريت A بالفعل
  - **Lift** = هل احتمال شراء الزوج مع بعض أعلى من الصدفة؟ (`Lift > 1` = فيه علاقة حقيقية،
    مش عشوائية)
- أعلى نتيجة: **Forks + Headsets** بـ **Lift = 208.95** (يعني احتمال شراءهم مع بعض أعلى من
  العشوائي بـ 209 ضعف) — ده bundle جاهز لقطع الدرايفترين.
- كمان اتحسب **attach rate**: العملاء اللي اشتروا bike، إيه أكتر حاجة كمان بيضيفوها للسلة
  (helmets, jerseys, bottles) — ده مختلف عن الـ lift لأنه بيجاوب سؤال عملي أكتر: "أعرضله إيه
  عند الـ checkout؟" مش مجرد "إيه المرتبط إحصائياً؟".

---

<a id="powerbi"></a>
## 7. مرحلة Power BI بالتفصيل

### 7.1 الاستيراد والموديل
- **Import mode** (مش DirectQuery) — الداتا صغيرة بما يكفي (121K صف fact) إن الأداء
  والـ time intelligence في DAX يبقوا أسرع وأسهل في Import.
- استيراد **13 view/table بس** من schema `pbi` + `dbo` — الموديل **ميتلمسش أي جدول OLTP خام**
  مباشرة، كل حاجة بتعدي من الـ views الأول.
- كل عمود ID في الـ Fact متعمولّه Hide (best practice: الفلترة من الـ Dimension مش الـ Fact).

### 7.2 الـ DAX Measures (24 measure في جدول `_Measures`)

| المجموعة | Measures |
|---|---|
| **KPIs أساسية** | `Total Revenue`, `Total Profit`, `Profit Margin %`, `Total Orders`, `AOV`, `Customer Count` |
| **Time Intelligence** | `Revenue LY` (`SAMEPERIODLASTYEAR`), `Revenue YoY %`, `Revenue YTD` (`TOTALYTD`), `Running Revenue` (cumulative via `FILTER(ALL(...))`), `Orders LY` |
| **القنوات** | `Online Revenue`, `Store Revenue` |
| **عناوين ديناميكية** | `Selected Year Label`, `Trend Title`, `Profitability Title` (بتتغير مع الـ slicer) |
| **عملاء/عمليات** | `Dead Stock Value`, `One-and-Done %`, `New Customer Revenue`, `Returning Customer Revenue`, `Retention % (Pre/Post-2013)`, `Median Days to 2nd Order`, `Returning Customers (Repeat)` |

**أمثلة DAX تستاهل تتفهم مش تتحفظ:**
```dax
Profit Margin % = DIVIDE([Total Profit], [Total Revenue])      -- DIVIDE بيتفادى القسمة على صفر تلقائياً
Revenue LY      = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
Running Revenue =
CALCULATE(
    [Total Revenue],
    FILTER(ALL(DimDate[Date]), DimDate[Date] <= MAX(DimDate[Date]))
)   -- بيشيل فلتر التاريخ الحالي (ALL) وبعدين يحط فلتر خاص "كل تاريخ لحد أقصى تاريخ متفلتر عليه النهاردة"
```

### 7.3 صفحات الداشبورد

| الصفحة | الهدف | أهم الـ visuals |
|---|---|---|
| Executive Overview | فهم الوضع في 10 ثواني | KPI cards، line chart بالترند + مقارنة بالسنة اللي فاتت، خريطة، donut Online/Store |
| Product Profitability | "الإيراد العالي مش معناه ربح" | Bar drill-down (Category→Subcategory→Product)، scatter Revenue vs Margin، جدول أسوأ 15 منتج |
| Customer Segments | القيمة في قلة، الفرصة في At Risk | بارين متقابلين (فلوس بالـ segment / عدد بالـ segment) |
| Territory & Team | فين ننمو ومين بيبيع فعلاً | خريطة، bar نمو YoY بالـ territory، جدول أداء المندوبين |
| Customer Behavior | جديد مقابل عائد، cohort retention | one-and-done %، منحنى retention قبل/بعد 2013 |
| Discounts & Operations | أثر العروض، dead stock، quota | bar هامش بالعرض، جدول dead stock، جدول quota attainment |

### 7.4 قرار التنسيق: PBIP مش PBIX
المشروع محفوظ بصيغة **PBIP** (الموديل والتقرير كملفات نصية/JSON منفصلة) بدل الـ PBIX الثنائي
التقليدي. الفايدة: **diff-friendly** و**source-controllable** (تقدر تعمل `git diff` وتشوف
بالظبط أي measure اتغيرت) — حاجة تتقال في انترفيو كدليل على وعي بـ DevOps/version control
حتى في أدوات الـ BI اللي مش كل الناس بتفكر فيها كده.

---

<a id="findings"></a>
## 8. أهم النتائج (Key Findings) — جاهزة للعرض

> ⚠️ **ملاحظة مهمة عن الأرقام:** فيه ملف تخطيط مبكر (`docs/business_questions.md`) مكتوب فيه
> إجمالي إيراد **$123.2M**، لكن الرقم **الرسمي والنهائي** في الـ README والداشبورد هو **$110M**.
> الأرقام التانية (Total Profit $12.5M ÷ Total Revenue $110M = 11.36% ≈ الـ margin المذكور
> 11.4%) بتتأكد مع بعضها حسابياً على أساس $110M، فده الرقم اللي تتأكد منه وتستخدمه في العرض.
> الـ $123.2M غالباً رقم أولي من مرحلة الـ profiling الأول قبل ما يتحدد التعريف النهائي
> للإيراد. **قبل الانترفيو، افتح الداشبورد اللايف وتأكد إن كارت Total Revenue فعلاً بيطلع $110M.**

1. **النمو "جزء منه وهمي":** عدد الأوردرات اتضاعف ~2.4x بعد يوليو 2013، لكن الـ AOV أونلاين
   انهار من $3,217 لـ $752 في نفس الفترة. القناة الأونلاين نفسها 88% من عدد الأوردرات بس، لكن
   قناة الـ Store (12% بس من الأوردرات) بتجيب **73% من الإيراد**. العملاء الجدد بعد منتصف 2013
   قيمتهم أقل بـ ~74% ($485 مقابل $1,860 كمتوسط إنفاق السنة الأولى).
2. **خط Touring Bikes بينزف فلوس:** هامش ربح **1.5%** بس (متوسط الشركة 11.4%). كل عرض ترويجي
   عليه خسّر 59-88% هامش. ~$350K مخزون راكد. تكلفة الـ scrap في الإنتاج مركّزة عليه برضه —
   كل الأدلة (مبيعات، عروض، مخزون، تصنيع) بتقول نفس الحاجة: يحتاج إعادة تسعير أو خروج من السوق.
3. **تركيز الإيراد شديد:** أعلى 10% من العملاء = **81.6%** من الإيراد (أقرب لقاعدة 80/10 مش
   80/20 المعتادة). 471 عميل "At Risk" (RFM segmentation) كانوا بينفقوا $12.6K في المتوسط
   وغايبين ~849 يوم — أعلى فرصة إعادة تنشيط بالـ ROI، متزامنة مع نافذة الـ 345 يوم median
   لإعادة الشراء (اتأكدت في SQL وPython الاتنين بشكل مستقل).
4. **الخصومات بتاكل الهامش غالباً:** الشريحة الوحيدة اللي حسّنت الهامش هي خصم الكميات الكبيرة
   (11-14 وحدة، إعادة طلب شبه جملة، +16.2% مقابل 13.2% baseline). كل عرض ترويجي/تصفية خسّر،
   بعضها بشكل كارثي (Mountain-500 clearance: -354.6% هامش).
5. **أوروبا هي قصة النمو، مش أمريكا:** نمو 2012→2013: ألمانيا **+366%**، فرنسا +145%،
   بريطانيا +130%، بينما شمال شرق وجنوب شرق أمريكا **انكمشوا** (-9%، -19%). الـ quotas ماكنتش
   بتعكس ده — تاني أعلى مندوب مبيعات بالإيراد المطلق (بريطانيا) عنده **أسوأ** نسبة تحقيق quota
   في الشركة، لأن الهدف بتاعه ماتغيرش مع نمو منطقته الحقيقي.

---

<a id="question-map"></a>
## 9. خريطة الـ 17 سؤال Business ← الملف اللي جاوبها

### 1. المبيعات والنمو (`sql/03_sales_analysis.sql`)
- الترند الشهري/السنوي والـ seasonality → Q1
- تسارع/تباطؤ الـ YoY → Q2
- النمو من عملاء جدد ولا حاليين → Q4
- تغير الـ AOV (Online/Store) → Q1 + Q3

### 2. المنتجات والربحية (`sql/04_product_profitability.sql` + Python notebook 2)
- أعلى المنتجات ربحاً لا إيراداً → Q1
- الخصومات بتزود الكمية ولا بتاكل الهامش → Q3
- منتجات بتتباع مع بعض (cross-sell) → **Python notebook 02** (market basket)
- منتجات راكدة / فلوس محبوسة → Q4
- منتجات بترجع/بتتعطل → `sql/06` Q1 (scrap — ملحوظة: مفيش جدول "Returns" رسمي في
  AdventureWorks، فاستخدمنا الـ **production scrap** كـ proxy لتكلفة الجودة)

### 3. العملاء (`sql/05_customer_analysis.sql` + Python notebook 1)
- Pareto: أفضل 20% عملاء وحصتهم → Q1
- RFM: VIP / At Risk / Hibernating → **Python notebook 01**
- الـ retention والوقت للرجوع → Q2 + Q3، ومؤكَّد بصرياً في **Python notebook 02** (cohort)
- سلوك Online مقابل Store → Q4

### 4. الجغرافيا والقنوات (`sql/06_geo_team_operations.sql`)
- أقوى/أضعف territories → Q2
- مناطق صغيرة بنمو عالي → Q3
- تأخير الشحن → Q4

### 5. فريق المبيعات (`sql/06_geo_team_operations.sql`)
- تحقيق الـ quota وعدالتها → Q5
- Commission مقابل الأداء → Q6
- SalesPerson (B2B) مقابل Online — أنهي قناة تستاهل استثمار → `sql/03` Q3 + `sql/05` Q4 مجتمعين

---

<a id="qa"></a>
## 10. أسئلة متوقعة في الانترفيو + إجابات جاهزة

**س: إيه الـ grain بتاع الـ fact table بتاعك؟**
> سطر واحد في تفاصيل الأوردر (order line) — نفس مستوى `Sales.SalesOrderDetail`، مش الأوردر
> ولا اليوم ولا المنتج مجمّع. اخترته عشان يدعم أي مستوى تجميع أعلى (يوم/شهر/عميل/منتج) من غير
> فقدان تفاصيل.

**س: ليه بنيت star schema بدل ما توصل Power BI بالجداول الخام مباشرة؟**
> عشان (1) الأداء — الـ joins المعقدة (زي حساب الربح بالتكلفة التاريخية) بتتحسب مرة واحدة في
> SQL مش كل مرة الموديل يعمل refresh، (2) البساطة — المستخدم بيشوف "Product/Customer/Date"
> بدل ما يتوه في 72 جدول normalized، (3) فصل الاهتمامات — لو الـ OLTP schema اتغيرت، بس الـ
> view اللي بتتغير مش كل تقرير Power BI.

**س: إزاي حسبت الربح بدقة؟ ليه معتمدتش على `Product.StandardCost` بس؟**
> لأن `StandardCost` بيمثل التكلفة **الحالية** بس، والمنتج ممكن تكلفته تكون اتغيرت من وقت
> البيع لحد النهاردة. استخدمت `ProductCostHistory` مع شرط `OrderDate BETWEEN StartDate AND
> EndDate` عشان أمسك التكلفة اللي كانت سارية **وقت** البيع بالظبط، مع fallback للـ
> `StandardCost` الحالي لو مفيش سجل تاريخي للمنتج ده.

**س: ليه عملت log-transform قبل الـ KMeans؟**
> لأن Frequency وMonetary كانوا skewed جداً لليمين (بعض حسابات المحلات تنفق 100 ضعف الباقي).
> KMeans بيعتمد على مسافة إقليدية، فمن غير الـ log transform الـ outliers (الـ whales) كانوا
> هيسيطروا على موقع الـ centroids ويشوّهوا التقسيم بالنسبة للغالبية.

**س: إزاي اخترت k=4 في الـ KMeans؟**
> بالـ Elbow Method — جربت k من 2 لـ 8 ورسمت الـ inertia (مجموع مربعات المسافات جوه كل
> cluster)، ولقيت إن التحسن بيقل بشكل واضح بعد k=4 (diminishing returns). كمان k=4 عملياً
> بيديني تقسيم قابل للتفسير business-wise (VIP/At Risk/Hibernating/New).

**س: الفرق بين Support وConfidence وLift في الـ market basket؟**
> Support = % الأوردرات اللي فيها المنتجين مع بعض (شيوع الزوج). Confidence(A→B) = احتمال شراء
> B **بشرط** إنك اشتريت A. Lift = هل ده احتمال أعلى من الصدفة العشوائية؟ Lift=1 يبقى مفيش علاقة
> حقيقية، Lift>1 يبقى فيه ارتباط فعلي. Lift هو المقياس اللي بيفرق بين "بيتباعوا مع بعض لأنهم
> منتشرين أصلاً" و"بيتباعوا مع بعض لأن فيه علاقة حقيقية".

**س: ليه استبعدت يونيو 2014 من التحليل الزمني؟**
> لأنه شهر ناقص (الداتا بتوقف نص الشهر)، ولو سبته في مقارنات شهرية هيبان وكأنه انهيار مفاجئ في
> الطلب، وده مش حقيقي — مجرد نقص بيانات. استبعدته من الـ trend visuals والفلاتر، لكن سبته
> موجود في الجداول الخام للشفافية.

**س: ليه استخدمت 2012 vs 2013 لمقارنة نمو territories مش 2013 vs 2014؟**
> لأنهم أول سنتين **كاملتين** في الداتا. 2011 غير كامل (الداتا بتبدأ مايو)، و2014 غير كامل
> (بتنتهي يونيو). مقارنة سنة كاملة بسنة كاملة بس هي اللي بتدي رقم نمو موثوق.

**س: إيه الفرق بين الـ OLTP الأصلية والـ star schema اللي بنيته؟**
> الـ OLTP (72 جدول) مطبَّعة بشدة (normalized) عشان تمنع تكرار الداتا وتحمي التكامل وقت الكتابة
> (insert/update) — كويسة للعمليات اليومية بس بطيئة/معقدة للتحليل. الـ star schema (schema
> `pbi`) العكس: fact مركزية + dimensions مسطّحة (denormalized)، مبنية للقراءة السريعة
> والتجميع، مش للكتابة. أنا بنيتها كـ **views** فوق الـ OLTP (مش نسخة منفصلة من الداتا) عشان
> تفضل متزامنة مع أي تحديث في المصدر.

**س: ليه استخدمت views بدل ما تعمل ETL كامل ينقل الداتا لجداول مادية (materialized)؟**
> لحجم الداتا ده (121K صف fact) الأداء كويس جداً من غير الحاجة لتعقيد إضافي. لو الداتا كانت
> بمليارات الصفوف، كنت هفكر في: تحويل الـ views لجداول فعلية بعملية ETL/orchestration (زي
> Azure Data Factory أو Airflow)، Incremental refresh في Power BI بدل full import، وindexing
> على الـ views أو indexed views في SQL Server نفسه.

**س: هل الموديل بتاعك بيتعامل مع Slowly Changing Dimensions؟**
> الـ dimensions نفسها (زي `DimProduct`) بتجيب القيم **الحالية** بس (SCD Type 1، مفيش تاريخ).
> لكن التاريخ الصحيح فعلاً محفوظ من قبل — لأن `FactSales.Cost`/`Profit` محسوبين مسبقاً في
> مرحلة SQL بالتكلفة التاريخية الصحيحة عن طريق `ProductCostHistory` قبل ما يوصلوا للـ fact
> table أصلاً. يعني الأرقام المالية دقيقة تاريخياً حتى لو وصف المنتج نفسه (زي السعر المعروض
> النهاردة) مش متتبَّع تاريخياً.

**س: ليه في جداول متعملة Hide في الموديل؟**
> كل عمود ID في `FactSales` (SalesOrderID, ProductID, CustomerID...) متعمول Hide عشان
> المستخدم يفلتر ويحلل من خلال الـ Dimensions (اللي فيها أسماء مفهومة) مش من الـ Fact مباشرة —
> دي best practice قياسية في star schema modeling، بتمنع لخبطة وبتضمن الفلترة تحصل من مكان
> واحد متسق.

**س: لو الداتا كبرت آلاف المرات، هتغيّر إيه في التصميم؟**
> على مستوى SQL: partitioning للجداول الكبيرة (زي SalesOrderDetail) بالتاريخ، indexed views
> بدل plain views. على مستوى Python: الـ KMeans وmarket basket هيحتاجوا batch processing أو
> إعادة كتابة بـ Spark/Dask بدل pandas في الميموري. على مستوى Power BI: Incremental refresh
> (يجيب بس الداتا الجديدة) بدل full import، وربما DirectQuery/Composite mode لجزء من الموديل.

**س: أكبر تحدي واجهته في المشروع؟**
> التأكد إن رقم الربح صحيح تاريخياً مش رقم retroactive — سهل جداً تحسب الهامش بالتكلفة الحالية
> وتطلع بأرقام مضلِّلة. كمان تفسير النمو الظاهري (زيادة الأوردرات) واكتشاف إنه mix-shift مش نمو
> حقيقي — محتاج تربط أكتر من مقياس مع بعض (عدد الأوردرات + AOV + القناة) عشان توصل للقصة
> الصح، مش الاكتفاء برقم واحد.

**س: إيه حدود المشروع (limitations)؟**
> (1) تشغيل الخطوات يدوي بالترتيب (مفيش orchestration زي Airflow)، (2) الـ views بتتحسب live
> على الـ OLTP كل refresh — مقبول بالحجم ده بس مش scalable لحجم أكبر بكتير، (3) مفيش automated
> tests على جودة الداتا (الفحص كله يدوي في `02_data_profiling.sql`)، (4) الـ Returns غير
> متتبعة رسمياً في AdventureWorks فاستخدمت production scrap كـ proxy تقريبي مش مطابق تماماً.

---

<a id="glossary"></a>
## 11. قاموس مصطلحات سريع

| المصطلح | يعني إيه هنا |
|---|---|
| **OLTP** | Online Transaction Processing — قاعدة بيانات مصممة للعمليات اليومية (الأصل، AdventureWorks) |
| **Star Schema** | تصميم تحليلي: fact table في النص + dimension tables حواليها (الـ `pbi` schema) |
| **Grain** | أصغر وحدة تمثلها صف واحد في الجدول (هنا: سطر بيع واحد) |
| **CTE** | Common Table Expression — `WITH x AS (...)`، جدول مؤقت جوه الاستعلام لتفكيك المنطق |
| **Window Function** | دالة بتحسب عبر مجموعة صفوف (زي `LAG`, `NTILE`, `ROW_NUMBER`) من غير ما تدمج الصفوف زي `GROUP BY` |
| **RFM** | Recency / Frequency / Monetary — طريقة تقسيم عملاء حسب آخر شراء، عدد مرات الشراء، وقيمته |
| **KMeans** | خوارزمية clustering بتقسم البيانات لـ k مجموعات حسب التشابه |
| **Elbow Method** | طريقة بصرية لاختيار عدد الـ clusters (k) الأمثل |
| **Support / Confidence / Lift** | مقاييس market basket analysis لقياس ارتباط شراء منتجين مع بعض |
| **SCD** | Slowly Changing Dimension — إزاي الـ dimension بتتعامل مع تغيّر القيم بمرور الوقت |
| **DAX** | لغة الحسابات في Power BI (زي `SAMEPERIODLASTYEAR`, `CALCULATE`) |
| **PBIP vs PBIX** | صيغتين لحفظ ملف Power BI — PBIP نصية (git-friendly)، PBIX ثنائية مضغوطة |

---

<a id="checklist"></a>
## 12. Checklist قبل ما تدخل الانترفيو

- [ ] افتح الداشبورد اللايف (الرابط في README) وتأكد إن الأرقام لسه زي ما هي متوقعة ($110M،
      11.4% margin، 31,465 أوردر)
- [ ] احفظ في دماغك الـ 5 findings في [قسم 8](#findings) بالأرقام بالظبط
- [ ] جهّز نفسك تشرح `Sales.vw_LineProfit` على الوايت بورد لو طلبوا منك تكتب SQL
- [ ] جهّز نفسك ترسم الـ star schema (fact + dimensions) من الذاكرة
- [ ] راجع الفرق بين Support/Confidence/Lift — سؤال كلاسيكي
- [ ] راجع ليه استخدمت `NTILE` و`LAG` بالظبط (مش بس إيه هما)
- [ ] لو المُقابِل تقني، جهّز نفسك تكتب query فيه window function على الوايت بورد من الصفر
      (زي: "احسب أعلى 10% عملاء بالإيراد")
