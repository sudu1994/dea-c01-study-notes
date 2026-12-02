# Data Basics for Beginners

> <b>N</b>ew <b>t</b>o <b>da</b>ta <b>engine</b>ering? <b>Re</b>ad <b>th</b>is <b>fir</b>st. <b>I</b>t <b>expl</b>ains, <b>i</b>n <b>pla</b>in <b>Engl</b>ish, <b>eve</b>ry <b>to</b>ol, <b>fi</b>le <b>for</b>mat <b>a</b>nd <b>id</b>ea <b>t</b>he <b>oth</b>er <b>not</b>es <b>ass</b>ume <b>y</b>ou <b>alre</b>ady <b>kn</b>ow. <b>Ea</b>ch <b>ent</b>ry <b>foll</b>ows <b>t</b>he <b>sa</b>me <b>patt</b>ern: **what it is**, **an example**, <b>a</b>nd **where it shows up in AWS**. <b>T</b>he <b>dom</b>ain <b>not</b>es <b>a</b>re <b>se</b>lf-<b>conta</b>ined, <b>s</b>o <b>y</b>ou <b>c</b>an <b>al</b>so <b>ju</b>mp <b>stra</b>ight <b>t</b>o <b>th</b>em <b>a</b>nd <b>u</b>se <b>th</b>is <b>pa</b>ge <b>a</b>s <b>a</b> <b>dicti</b>onary. <b>F</b>or <b>abbrevi</b>ations (JDBC, CDC, ETL…), <b>s</b>ee [00-<b>abbrevi</b>ations-<b>glos</b>sary.<b>m</b>d](00-abbreviations-glossary.md).

## The big picture

<b>A</b> <b>da</b>ta <b>engi</b>neer <b>bui</b>lds **pipelines**: <b>autom</b>ated <b>pat</b>hs <b>th</b>at <b>mo</b>ve <b>da</b>ta <b>fr</b>om <b>whe</b>re <b>i</b>t <b>i</b>s <b>crea</b>ted <b>t</b>o <b>whe</b>re <b>peo</b>ple <b>u</b>se <b>i</b>t. <b>Thi</b>nk <b>o</b>f <b>a</b> <b>ci</b>ty's <b>wat</b>er <b>sys</b>tem: <b>sour</b>ces (<b>reser</b>voirs), <b>pip</b>es <b>a</b>nd <b>pum</b>ps (<b>inges</b>tion), <b>treat</b>ment <b>pla</b>nts (<b>transfo</b>rmation), <b>stor</b>age <b>tan</b>ks (<b>la</b>ke <b>a</b>nd <b>wareh</b>ouse) <b>a</b>nd <b>ta</b>ps (<b>dashb</b>oards, SQL, AI). <b>Some</b>one <b>h</b>as <b>t</b>o <b>ke</b>ep <b>i</b>t <b>runn</b>ing, <b>cle</b>an <b>a</b>nd <b>sec</b>ure, <b>a</b>nd <b>th</b>at <b>i</b>s <b>t</b>he <b>j</b>ob.

```
 SOURCES                 INGEST              STORE                 TRANSFORM            USE
 apps, databases,  →  stream or batch  →  data lake (S3)    →  clean, join,     →  dashboards, SQL,
 sensors, SaaS,       (Kinesis, Kafka,     warehouse          reshape            ML / AI models,
 files, APIs          DMS, AppFlow…)       (Redshift)         (Glue, Spark, SQL)  other apps
                 └──────────── orchestrated (Step Functions, Airflow) + secured + monitored ────────────┘
```

<b>Mo</b>st <b>ex</b>am <b>quest</b>ions <b>a</b>sk: *<b>whi</b>ch <b>serv</b>ice <b>fi</b>ts <b>th</b>is <b>st</b>ep, <b>wi</b>th <b>t</b>he <b>lea</b>st <b>wo</b>rk, <b>co</b>st <b>o</b>r <b>ri</b>sk?*

---

## Core ideas

### Data pipeline
**What it is.** <b>A</b> <b>repea</b>table, <b>autom</b>ated <b>ser</b>ies <b>o</b>f <b>ste</b>ps <b>th</b>at <b>mov</b>es <b>a</b>nd <b>chan</b>ges <b>da</b>ta. <b>Li</b>ke <b>a</b> <b>fact</b>ory <b>asse</b>mbly <b>li</b>ne: <b>r</b>aw <b>mate</b>rial <b>go</b>es <b>i</b>n <b>o</b>ne <b>e</b>nd, <b>a</b> <b>fini</b>shed <b>prod</b>uct <b>com</b>es <b>o</b>ut <b>t</b>he <b>oth</b>er, <b>a</b>nd <b>nob</b>ody <b>carr</b>ies <b>box</b>es <b>b</b>y <b>ha</b>nd.

**Example.** "<b>Eve</b>ry <b>nig</b>ht, <b>co</b>py <b>yeste</b>rday's <b>ord</b>ers <b>fr</b>om <b>t</b>he <b>data</b>base, <b>cle</b>an <b>th</b>em, <b>a</b>nd <b>lo</b>ad <b>th</b>em <b>in</b>to <b>t</b>he <b>wareh</b>ouse."

**In AWS.** <b>Bui</b>lt <b>fr</b>om <b>serv</b>ices <b>su</b>ch <b>a</b>s <b>Kine</b>sis <b>o</b>r DMS (<b>mo</b>ve), <b>Gl</b>ue <b>o</b>r EMR (<b>trans</b>form), S3 <b>o</b>r <b>Reds</b>hift (<b>sto</b>re), <b>a</b>nd <b>St</b>ep <b>Funct</b>ions <b>o</b>r <b>Airf</b>low (<b>r</b>un <b>i</b>t <b>a</b>ll <b>i</b>n <b>ord</b>er). <b>Dom</b>ain 1 <b>o</b>f <b>t</b>he <b>ex</b>am <b>i</b>s <b>abo</b>ut <b>buil</b>ding <b>the</b>se.

### Batch vs streaming
**What it is.** <b>T</b>wo <b>tim</b>ing <b>sty</b>les. **Batch** <b>coll</b>ects <b>da</b>ta <b>a</b>nd <b>proce</b>sses <b>t</b>he <b>pi</b>le <b>o</b>n <b>a</b> <b>sche</b>dule (<b>eve</b>ry <b>ho</b>ur, <b>eve</b>ry <b>nig</b>ht): <b>sim</b>ple <b>a</b>nd <b>che</b>ap, <b>li</b>ke <b>doi</b>ng <b>laun</b>dry <b>on</b>ce <b>a</b> <b>we</b>ek. **Streaming** <b>proce</b>sses <b>ea</b>ch <b>rec</b>ord <b>seco</b>nds <b>aft</b>er <b>i</b>t <b>i</b>s <b>crea</b>ted: <b>nee</b>ded <b>f</b>or "<b>re</b>al <b>ti</b>me" <b>requir</b>ements, <b>li</b>ke <b>a</b> <b>smo</b>ke <b>ala</b>rm <b>th</b>at <b>can</b>not <b>wa</b>it <b>unt</b>il <b>Fri</b>day. **Near real time** <b>usua</b>lly <b>mea</b>ns "<b>wit</b>hin <b>a</b> <b>min</b>ute <b>o</b>r <b>s</b>o".

**Example.** <b>A</b> <b>nigh</b>tly <b>sal</b>es <b>rep</b>ort <b>i</b>s <b>bat</b>ch. <b>A</b> <b>fra</b>ud <b>ale</b>rt <b>o</b>n <b>a</b> <b>ca</b>rd <b>paym</b>ent <b>i</b>s <b>strea</b>ming. <b>Fire</b>hose <b>buffe</b>ring <b>f</b>or 60 <b>seco</b>nds <b>bef</b>ore <b>writ</b>ing <b>t</b>o S3 <b>i</b>s <b>ne</b>ar <b>re</b>al <b>ti</b>me.

**In AWS.** <b>Bat</b>ch: <b>Gl</b>ue <b>jo</b>bs, EMR, DMS <b>fu</b>ll <b>lo</b>ad, AppFlow, S3 + <b>Ath</b>ena. <b>Strea</b>ming: <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams, MSK, <b>Mana</b>ged <b>Serv</b>ice <b>f</b>or <b>Apa</b>che <b>Fli</b>nk, <b>Lam</b>bda <b>o</b>n <b>a</b> <b>str</b>eam.

### ETL and ELT
**What it is.** <b>T</b>wo <b>ord</b>ers <b>o</b>f <b>t</b>he <b>sa</b>me <b>thr</b>ee <b>ste</b>ps. **ETL (Extract, Transform, Load)** <b>pul</b>ls <b>da</b>ta <b>o</b>ut <b>o</b>f <b>a</b> <b>sou</b>rce, <b>cle</b>ans <b>a</b>nd <b>resh</b>apes <b>i</b>t <b>o</b>n <b>t</b>he <b>w</b>ay, <b>th</b>en <b>loa</b>ds <b>t</b>he <b>fini</b>shed <b>res</b>ult. **ELT (Extract, Load, Transform)** <b>loa</b>ds <b>t</b>he <b>r</b>aw <b>da</b>ta <b>fir</b>st <b>a</b>nd <b>trans</b>forms <b>i</b>t *<b>ins</b>ide* <b>t</b>he <b>destin</b>ation, <b>usua</b>lly <b>wi</b>th SQL <b>i</b>n <b>a</b> <b>powe</b>rful <b>wareh</b>ouse.

**Example.** ETL: <b>a</b> <b>Gl</b>ue <b>j</b>ob <b>rea</b>ds CSVs, <b>fix</b>es <b>dat</b>es, <b>wri</b>tes <b>Parq</b>uet <b>t</b>o S3. ELT: <b>lo</b>ad <b>r</b>aw <b>fil</b>es <b>in</b>to <b>Reds</b>hift <b>wi</b>th `COPY`, <b>th</b>en <b>r</b>un SQL <b>t</b>o <b>bui</b>ld <b>cle</b>an <b>tab</b>les.

**In AWS.** ETL: <b>Gl</b>ue, EMR, <b>Lam</b>bda. ELT: <b>Reds</b>hift SQL, <b>Ath</b>ena CTAS (<b>cre</b>ate <b>tab</b>le <b>a</b>s <b>sel</b>ect). <b>Ma</b>ny <b>pipel</b>ines <b>m</b>ix <b>bo</b>th.

### Data lake
**What it is.** <b>A</b> <b>b</b>ig, <b>che</b>ap <b>stor</b>age <b>ar</b>ea <b>hold</b>ing <b>r</b>aw <b>a</b>nd <b>proce</b>ssed <b>fil</b>es <b>o</b>f <b>a</b>ny <b>ty</b>pe: CSV, JSON, <b>Parq</b>uet, <b>ima</b>ges, <b>lo</b>gs. <b>Y</b>ou <b>dec</b>ide <b>t</b>he <b>struc</b>ture <b>wh</b>en <b>y</b>ou *<b>re</b>ad* <b>t</b>he <b>da</b>ta (*<b>sch</b>ema-<b>o</b>n-<b>re</b>ad*), <b>li</b>ke <b>a</b> <b>gar</b>age <b>whe</b>re <b>y</b>ou <b>thr</b>ow <b>every</b>thing <b>i</b>n <b>a</b>nd <b>so</b>rt <b>i</b>t <b>o</b>ut <b>wh</b>en <b>y</b>ou <b>ne</b>ed <b>i</b>t.

**Example.** `s3://company-lake/raw/orders/` <b>hol</b>ds <b>expo</b>rted <b>fil</b>es; `s3://company-lake/curated/orders/` <b>hol</b>ds <b>clea</b>ned <b>Parq</b>uet.

**In AWS.** <b>Ama</b>zon S3 <b>i</b>s <b>t</b>he <b>stor</b>age; <b>t</b>he <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log <b>descr</b>ibes <b>t</b>he <b>fil</b>es; <b>Ath</b>ena, <b>Reds</b>hift <b>Spec</b>trum, EMR <b>a</b>nd <b>Gl</b>ue <b>que</b>ry <b>th</b>em; <b>La</b>ke <b>Forma</b>tion <b>cont</b>rols <b>acc</b>ess.

### Data warehouse
**What it is.** <b>A</b> <b>data</b>base <b>bui</b>lt <b>f</b>or **analytics**: <b>fa</b>st SQL <b>ov</b>er <b>bill</b>ions <b>o</b>f <b>ro</b>ws, <b>f</b>or <b>repo</b>rts <b>a</b>nd <b>dashb</b>oards. <b>Da</b>ta <b>i</b>s <b>clea</b>ned <b>a</b>nd <b>giv</b>en <b>a</b> <b>fix</b>ed <b>struc</b>ture *<b>bef</b>ore* <b>load</b>ing (*<b>sch</b>ema-<b>o</b>n-<b>wri</b>te*), <b>li</b>ke <b>a</b> <b>we</b>ll-<b>organ</b>ised <b>libr</b>ary <b>whe</b>re <b>eve</b>ry <b>bo</b>ok <b>h</b>as <b>a</b> <b>she</b>lf.

**Example.** <b>A</b> <b>fina</b>nce <b>te</b>am's "<b>reve</b>nue <b>b</b>y <b>reg</b>ion <b>b</b>y <b>mon</b>th" <b>dashb</b>oard <b>quer</b>ies <b>a</b> <b>wareh</b>ouse.

**In AWS.** <b>Ama</b>zon <b>Reds</b>hift (<b>provis</b>ioned <b>o</b>r <b>Serve</b>rless).

### Lakehouse
**What it is.** <b>Da</b>ta <b>la</b>ke <b>fil</b>es <b>pl</b>us <b>a</b> **table format** (<b>Iceb</b>erg, <b>Hu</b>di, <b>Del</b>ta <b>La</b>ke) <b>th</b>at <b>ad</b>ds <b>wareh</b>ouse <b>feat</b>ures: <b>upda</b>tes, <b>dele</b>tes, <b>transa</b>ctions, <b>ti</b>me <b>tra</b>vel. <b>Y</b>ou <b>g</b>et <b>wareh</b>ouse-<b>li</b>ke <b>tab</b>les <b>whi</b>le <b>t</b>he <b>da</b>ta <b>sta</b>ys <b>i</b>n <b>che</b>ap, <b>op</b>en S3 <b>fil</b>es.

**Example.** <b>A</b> <b>cust</b>omer <b>as</b>ks <b>y</b>ou <b>t</b>o <b>del</b>ete <b>the</b>ir <b>da</b>ta; <b>wi</b>th <b>a</b>n <b>Iceb</b>erg <b>tab</b>le <b>y</b>ou <b>r</b>un `DELETE FROM customers WHERE id = 42` <b>inst</b>ead <b>o</b>f <b>rewri</b>ting <b>fold</b>ers <b>o</b>f <b>fil</b>es.

**In AWS.** <b>Apa</b>che <b>Iceb</b>erg <b>tab</b>les <b>o</b>n S3 <b>o</b>r <b>i</b>n <b>Ama</b>zon S3 <b>Tab</b>les, <b>quer</b>ied <b>b</b>y <b>Ath</b>ena, <b>Reds</b>hift, EMR <b>a</b>nd <b>Gl</b>ue.

### OLTP vs OLAP
**What it is.** <b>T</b>wo <b>kin</b>ds <b>o</b>f <b>data</b>base <b>workl</b>oads. **OLTP (Online Transaction Processing)** <b>i</b>s <b>t</b>he <b>a</b>pp's <b>data</b>base: <b>ma</b>ny <b>sma</b>ll, <b>fa</b>st <b>rea</b>ds/<b>wri</b>tes ("<b>ins</b>ert <b>th</b>is <b>ord</b>er", "<b>upd</b>ate <b>th</b>is <b>bala</b>nce"). **OLAP (Online Analytical Processing)** <b>i</b>s <b>f</b>or <b>b</b>ig <b>analy</b>tical <b>quer</b>ies <b>th</b>at <b>sc</b>an <b>lo</b>ts <b>o</b>f <b>ro</b>ws ("<b>tot</b>al <b>sal</b>es <b>p</b>er <b>reg</b>ion <b>f</b>or 5 <b>yea</b>rs"). <b>Y</b>ou <b>d</b>on't <b>r</b>un <b>hea</b>vy <b>analy</b>tics <b>o</b>n <b>t</b>he OLTP <b>data</b>base <b>beca</b>use <b>i</b>t <b>slo</b>ws <b>t</b>he <b>a</b>pp <b>do</b>wn; <b>y</b>ou <b>co</b>py <b>t</b>he <b>da</b>ta <b>o</b>ut <b>inst</b>ead.

**Example.** <b>A</b> <b>sh</b>op's <b>chec</b>kout <b>wri</b>tes <b>t</b>o <b>a</b>n OLTP <b>data</b>base; <b>t</b>he <b>nigh</b>tly <b>sal</b>es <b>anal</b>ysis <b>ru</b>ns <b>i</b>n <b>a</b>n OLAP <b>wareh</b>ouse.

**In AWS.** OLTP: RDS, <b>Aur</b>ora, DynamoDB. OLAP: <b>Reds</b>hift, <b>Ath</b>ena.

### SQL
**What it is.** <b>Struc</b>tured <b>Que</b>ry <b>Lang</b>uage, <b>t</b>he <b>stan</b>dard <b>w</b>ay <b>t</b>o <b>a</b>sk <b>quest</b>ions <b>o</b>f <b>tabu</b>lar <b>da</b>ta. <b>Y</b>ou <b>desc</b>ribe *<b>wh</b>at* <b>y</b>ou <b>wa</b>nt, <b>a</b>nd <b>t</b>he <b>data</b>base <b>figu</b>res <b>o</b>ut *<b>h</b>ow*.

**Example.** `SELECT region, SUM(sales) FROM orders GROUP BY region` <b>retu</b>rns <b>tot</b>al <b>sal</b>es <b>p</b>er <b>reg</b>ion.

**In AWS.** <b>Ath</b>ena, <b>Reds</b>hift, RDS/<b>Aur</b>ora, <b>Spa</b>rk SQL <b>i</b>n <b>Gl</b>ue/EMR, <b>Reds</b>hift <b>Da</b>ta API, CloudTrail <b>La</b>ke, DynamoDB's PartiQL, <b>a</b>nd <b>ma</b>ny <b>mo</b>re. SQL <b>i</b>s <b>t</b>he <b>mo</b>st-<b>tes</b>ted <b>lang</b>uage <b>ski</b>ll <b>o</b>n <b>t</b>he <b>ex</b>am.

### API
**What it is.** <b>A</b>n **Application Programming Interface** <b>i</b>s <b>a</b> <b>defi</b>ned <b>w</b>ay <b>f</b>or <b>o</b>ne <b>prog</b>ram <b>t</b>o <b>a</b>sk <b>anot</b>her <b>f</b>or <b>da</b>ta <b>o</b>r <b>acti</b>ons, <b>usua</b>lly <b>ov</b>er <b>t</b>he <b>w</b>eb (HTTP). <b>Li</b>ke <b>a</b> <b>resta</b>urant <b>me</b>nu <b>a</b>nd <b>wai</b>ter: <b>y</b>ou <b>ord</b>er <b>fr</b>om <b>t</b>he <b>me</b>nu, <b>y</b>ou <b>d</b>o <b>n</b>ot <b>wa</b>lk <b>in</b>to <b>t</b>he <b>kitc</b>hen.

**Example.** <b>Ca</b>ll `GET /orders?date=today` <b>a</b>nd <b>rece</b>ive JSON <b>ba</b>ck.

**In AWS.** <b>Eve</b>ry AWS <b>feat</b>ure <b>i</b>s <b>a</b>n API (<b>us</b>ed <b>thro</b>ugh SDKs/CLI). <b>Ama</b>zon API <b>Gate</b>way <b>le</b>ts <b>y</b>ou <b>publ</b>ish <b>yo</b>ur <b>o</b>wn. <b>Ma</b>ny <b>da</b>ta <b>sour</b>ces (SaaS <b>ap</b>ps, <b>part</b>ners) <b>a</b>re <b>re</b>ad <b>thro</b>ugh <b>the</b>ir APIs, <b>whi</b>ch <b>i</b>s <b>wh</b>at AppFlow <b>a</b>nd <b>cus</b>tom <b>Lam</b>bda <b>pul</b>ls <b>d</b>o.

### JDBC and ODBC
**What it is.** <b>Stan</b>dard "<b>plu</b>gs" (<b>driv</b>ers) <b>th</b>at <b>l</b>et <b>a</b> <b>prog</b>ram <b>ta</b>lk <b>t</b>o <b>alm</b>ost <b>a</b>ny SQL <b>data</b>base <b>t</b>he <b>sa</b>me <b>w</b>ay. **JDBC (Java Database Connectivity)** <b>i</b>s <b>us</b>ed <b>b</b>y <b>Ja</b>va-<b>bas</b>ed <b>too</b>ls <b>su</b>ch <b>a</b>s <b>Spa</b>rk, <b>Gl</b>ue <b>a</b>nd EMR. **ODBC (Open Database Connectivity)** <b>i</b>s <b>us</b>ed <b>b</b>y <b>ma</b>ny <b>oth</b>er <b>too</b>ls, <b>su</b>ch <b>a</b>s <b>Exc</b>el, <b>Tabl</b>eau <b>a</b>nd <b>Pow</b>er BI. <b>A</b> JDBC/ODBC *<b>conne</b>ction* = <b>data</b>base <b>addr</b>ess (URL) + <b>po</b>rt + <b>user</b>name/<b>pass</b>word.

**Example.** `jdbc:postgresql://mydb.example.com:5432/sales` <b>tel</b>ls <b>a</b> <b>Gl</b>ue <b>j</b>ob <b>whe</b>re <b>a</b>nd <b>h</b>ow <b>t</b>o <b>conn</b>ect.

**In AWS.** <b>Gl</b>ue <b>connec</b>tions, <b>Ath</b>ena <b>a</b>nd <b>Reds</b>hift <b>driv</b>ers <b>f</b>or BI <b>too</b>ls, EMR/<b>Spa</b>rk <b>read</b>ing <b>fr</b>om RDS. <b>T</b>he <b>Reds</b>hift <b>Da</b>ta API <b>a</b>nd <b>Ath</b>ena API <b>avo</b>id <b>driv</b>ers <b>enti</b>rely <b>b</b>y <b>usi</b>ng HTTPS <b>cal</b>ls.

### NoSQL and key/value stores
**What it is.** <b>Datab</b>ases <b>th</b>at <b>d</b>on't <b>u</b>se <b>fix</b>ed <b>tab</b>les <b>a</b>nd SQL <b>joi</b>ns. <b>A</b> **key/value store** (DynamoDB, <b>Red</b>is) <b>loo</b>ks <b>u</b>p <b>a</b>n <b>it</b>em <b>b</b>y <b>i</b>ts <b>k</b>ey <b>extre</b>mely <b>fa</b>st, <b>li</b>ke <b>a</b> <b>gia</b>nt <b>dicti</b>onary <b>o</b>r <b>a</b> <b>co</b>at-<b>che</b>ck <b>de</b>sk: <b>ha</b>nd <b>ov</b>er <b>t</b>he <b>tic</b>ket, <b>g</b>et <b>t</b>he <b>co</b>at. <b>Gre</b>at <b>f</b>or <b>ap</b>ps, <b>po</b>or <b>f</b>or <b>a</b>d-<b>h</b>oc <b>analy</b>tics.

**Example.** <b>Fet</b>ch <b>sess</b>ion `abc123` <b>o</b>r <b>shop</b>ping <b>ca</b>rt <b>f</b>or <b>us</b>er 42 <b>i</b>n <b>a</b> <b>f</b>ew <b>millis</b>econds.

**In AWS.** DynamoDB (<b>k</b>ey/<b>val</b>ue + <b>docu</b>ment), ElastiCache <b>a</b>nd MemoryDB (<b>i</b>n-<b>mem</b>ory), DocumentDB (<b>docum</b>ents), <b>Nept</b>une (<b>gra</b>ph).

### Schema
**What it is.** <b>T</b>he <b>struc</b>ture <b>o</b>f <b>da</b>ta: <b>col</b>umn <b>nam</b>es <b>a</b>nd <b>the</b>ir <b>typ</b>es, <b>li</b>ke <b>t</b>he <b>hea</b>der <b>r</b>ow <b>a</b>nd <b>col</b>umn <b>form</b>ats <b>o</b>f <b>a</b> <b>spread</b>sheet. **Schema evolution** = <b>t</b>he <b>struc</b>ture <b>chan</b>ges <b>ov</b>er <b>ti</b>me (<b>a</b> <b>n</b>ew <b>col</b>umn <b>appe</b>ars) <b>a</b>nd <b>t</b>he <b>pipe</b>line <b>mu</b>st <b>co</b>pe.

**Example.** `order_id: int, amount: decimal, created_at: timestamp`; <b>ne</b>xt <b>mon</b>th <b>t</b>he <b>sou</b>rce <b>ad</b>ds `coupon_code`.

**In AWS.** <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log <b>sto</b>res <b>tab</b>le <b>sche</b>mas; <b>Gl</b>ue <b>craw</b>lers <b>disc</b>over <b>th</b>em; <b>Gl</b>ue <b>Sch</b>ema <b>Regi</b>stry <b>gua</b>rds <b>strea</b>ming <b>sche</b>mas; <b>Iceb</b>erg <b>supp</b>orts <b>sa</b>fe <b>sch</b>ema <b>evolu</b>tion.

### Metadata and data catalog
**What it is.** **Metadata** = <b>da</b>ta <b>abo</b>ut <b>da</b>ta (<b>whe</b>re <b>fil</b>es <b>a</b>re, <b>the</b>ir <b>colu</b>mns <b>a</b>nd <b>typ</b>es, <b>parti</b>tions). <b>A</b> **data catalog** <b>sto</b>res <b>th</b>is <b>s</b>o <b>que</b>ry <b>engi</b>nes <b>c</b>an <b>tre</b>at <b>a</b> <b>fol</b>der <b>o</b>f <b>fil</b>es <b>a</b>s <b>a</b> <b>tab</b>le, <b>li</b>ke <b>t</b>he <b>ca</b>rd <b>ind</b>ex <b>i</b>n <b>a</b> <b>libr</b>ary <b>th</b>at <b>tel</b>ls <b>y</b>ou <b>whi</b>ch <b>she</b>lf <b>a</b> <b>bo</b>ok <b>i</b>s <b>o</b>n.

**Example.** <b>T</b>he <b>cata</b>log <b>sa</b>ys "<b>tab</b>le `sales.orders` = <b>Parq</b>uet <b>fil</b>es <b>i</b>n `s3://lake/orders/`, <b>colu</b>mns `order_id`, `amount`".

**In AWS.** <b>T</b>he <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log (<b>techn</b>ical); SageMaker <b>Cata</b>log (<b>busi</b>ness <b>glos</b>sary, <b>owner</b>ship, <b>acc</b>ess <b>requ</b>ests).

### Partitioning
**What it is.** <b>Split</b>ting <b>da</b>ta <b>in</b>to <b>fold</b>ers <b>b</b>y <b>a</b> <b>col</b>umn, <b>usua</b>lly <b>da</b>te, <b>s</b>o <b>a</b> <b>que</b>ry <b>th</b>at <b>filt</b>ers <b>o</b>n <b>th</b>at <b>col</b>umn <b>rea</b>ds <b>on</b>ly <b>t</b>he <b>rele</b>vant <b>fol</b>der <b>inst</b>ead <b>o</b>f <b>every</b>thing. <b>Li</b>ke <b>fil</b>ing <b>docum</b>ents <b>i</b>n <b>o</b>ne <b>dra</b>wer <b>p</b>er <b>mon</b>th.

**Example.** `s3://lake/orders/year=2026/month=11/day=19/`. <b>A</b> <b>que</b>ry <b>f</b>or <b>o</b>ne <b>d</b>ay <b>touc</b>hes <b>on</b>ly <b>th</b>at <b>fol</b>der, <b>whi</b>ch <b>i</b>s <b>fas</b>ter <b>a</b>nd <b>chea</b>per.

**In AWS.** S3 <b>pref</b>ixes <b>wi</b>th <b>Gl</b>ue/<b>Ath</b>ena <b>parti</b>tions; <b>Fire</b>hose <b>dyna</b>mic <b>partit</b>ioning; <b>Reds</b>hift <b>Spec</b>trum; <b>Iceb</b>erg <b>hid</b>den <b>partit</b>ioning. DynamoDB <b>a</b>nd <b>Kine</b>sis <b>al</b>so "<b>parti</b>tion", <b>b</b>ut <b>the</b>re <b>i</b>t <b>mea</b>ns <b>sprea</b>ding <b>da</b>ta <b>b</b>y <b>k</b>ey <b>acr</b>oss <b>serv</b>ers.

### Row vs columnar storage
**What it is.** **Row format** (CSV, JSON): <b>ea</b>ch <b>li</b>ne <b>hol</b>ds <b>o</b>ne <b>who</b>le <b>rec</b>ord; <b>go</b>od <b>f</b>or <b>writ</b>ing <b>reco</b>rds <b>o</b>ne <b>b</b>y <b>o</b>ne. **Columnar format** (<b>Parq</b>uet, ORC): <b>val</b>ues <b>o</b>f <b>ea</b>ch <b>col</b>umn <b>a</b>re <b>sto</b>red <b>toge</b>ther. <b>A</b> <b>que</b>ry <b>read</b>ing 3 <b>o</b>f 50 <b>colu</b>mns <b>on</b>ly <b>rea</b>ds <b>tho</b>se 3, <b>a</b>nd <b>simi</b>lar <b>val</b>ues <b>comp</b>ress <b>ve</b>ry <b>we</b>ll. <b>Th</b>is <b>i</b>s <b>t</b>he <b>defa</b>ult <b>cho</b>ice <b>f</b>or <b>analy</b>tics.

**Example.** <b>Summ</b>ing <b>t</b>he `amount` <b>col</b>umn <b>i</b>n <b>a</b> 50-<b>col</b>umn <b>Parq</b>uet <b>fi</b>le <b>rea</b>ds <b>abo</b>ut 2% <b>o</b>f <b>t</b>he <b>byt</b>es <b>a</b> CSV <b>wou</b>ld <b>ne</b>ed.

**In AWS.** <b>Ath</b>ena (<b>bil</b>led <b>b</b>y <b>da</b>ta <b>scan</b>ned), <b>Reds</b>hift (<b>colu</b>mnar <b>inter</b>nally), <b>Spec</b>trum, <b>Gl</b>ue <b>a</b>nd EMR <b>a</b>ll <b>lo</b>ve <b>Parq</b>uet/ORC.

### Compression and "splittable"
**What it is.** <b>Compre</b>ssion (<b>Sna</b>ppy, GZIP, ZSTD) <b>shri</b>nks <b>fil</b>es <b>t</b>o <b>sa</b>ve <b>stor</b>age <b>a</b>nd <b>read</b>ing <b>ti</b>me. <b>A</b> <b>fi</b>le <b>i</b>s **splittable** <b>i</b>f <b>seve</b>ral <b>work</b>ers <b>c</b>an <b>ea</b>ch <b>re</b>ad <b>a</b> <b>pa</b>rt <b>o</b>f <b>i</b>t <b>i</b>n <b>para</b>llel. <b>A</b> <b>b</b>ig `.csv.gz` <b>fi</b>le <b>i</b>s **not** <b>split</b>table (<b>o</b>ne <b>wor</b>ker <b>mu</b>st <b>re</b>ad <b>i</b>t <b>a</b>ll); <b>Parq</b>uet <b>i</b>s, <b>ev</b>en <b>wh</b>en <b>compr</b>essed.

**Example.** <b>O</b>ne 10 GB `.csv.gz` <b>us</b>es <b>o</b>ne <b>wor</b>ker; <b>t</b>he <b>sa</b>me <b>da</b>ta <b>a</b>s <b>Parq</b>uet <b>us</b>es <b>doz</b>ens <b>i</b>n <b>para</b>llel.

**In AWS.** <b>Fire</b>hose <b>compre</b>ssion <b>sett</b>ings, <b>Gl</b>ue/<b>Spa</b>rk <b>wri</b>te <b>opti</b>ons, <b>Ath</b>ena CTAS `format='PARQUET'`, <b>Reds</b>hift COPY (GZIP, ZSTD...).

### Small files problem
**What it is.** <b>Mill</b>ions <b>o</b>f <b>ti</b>ny <b>fil</b>es (<b>a</b> <b>f</b>ew KB <b>ea</b>ch) <b>ma</b>ke <b>quer</b>ies <b>sl</b>ow <b>beca</b>use <b>t</b>he <b>eng</b>ine <b>spe</b>nds <b>mo</b>re <b>ti</b>me <b>open</b>ing <b>fil</b>es <b>th</b>an <b>read</b>ing <b>da</b>ta, <b>li</b>ke <b>a</b> <b>libr</b>ary <b>whe</b>re <b>eve</b>ry <b>pa</b>ge <b>i</b>s <b>a</b> <b>sepa</b>rate <b>she</b>et. <b>F</b>ix: <b>comb</b>ine <b>th</b>em <b>in</b>to <b>few</b>er <b>fil</b>es <b>o</b>f <b>roug</b>hly 128 MB–1 GB (<b>cal</b>led **compaction**).

**Example.** <b>A</b> <b>str</b>eam <b>wri</b>tes <b>o</b>ne <b>fi</b>le <b>p</b>er <b>sec</b>ond <b>t</b>o S3; <b>aft</b>er <b>a</b> <b>mon</b>th <b>the</b>re <b>a</b>re 2.6 <b>mill</b>ion <b>fil</b>es <b>a</b>nd <b>Ath</b>ena <b>cra</b>wls.

**In AWS.** <b>Fire</b>hose <b>buf</b>fer <b>si</b>ze, <b>Gl</b>ue `groupFiles`, <b>Iceb</b>erg `OPTIMIZE` <b>compa</b>ction, S3 <b>Tab</b>les <b>autom</b>atic <b>compa</b>ction.

### Change Data Capture (CDC)
**What it is.** <b>Inst</b>ead <b>o</b>f <b>copy</b>ing <b>a</b> <b>who</b>le <b>data</b>base <b>eve</b>ry <b>nig</b>ht, <b>re</b>ad <b>i</b>ts **change log** <b>a</b>nd <b>co</b>py <b>on</b>ly <b>t</b>he <b>inse</b>rts, <b>upda</b>tes <b>a</b>nd <b>dele</b>tes <b>a</b>s <b>th</b>ey <b>hap</b>pen. <b>Li</b>ke <b>a</b> <b>newsp</b>aper <b>th</b>at <b>pri</b>nts <b>on</b>ly <b>wh</b>at <b>chan</b>ged <b>sin</b>ce <b>yeste</b>rday <b>inst</b>ead <b>o</b>f <b>t</b>he <b>fu</b>ll <b>encycl</b>opedia.

**Example.** <b>A</b>n <b>ord</b>er's <b>sta</b>tus <b>chan</b>ges <b>fr</b>om `PAID` <b>t</b>o `SHIPPED`; CDC <b>sen</b>ds <b>ju</b>st <b>th</b>at <b>upd</b>ate <b>t</b>o <b>t</b>he <b>wareh</b>ouse.

**In AWS.** AWS DMS (<b>fu</b>ll <b>lo</b>ad + CDC), DynamoDB <b>Stre</b>ams, <b>ze</b>ro-ETL <b>integr</b>ations, MSK <b>Conn</b>ect <b>wi</b>th <b>Debe</b>zium.

### Upsert and MERGE
**What it is.** **Upsert** = "<b>upd</b>ate <b>t</b>he <b>r</b>ow <b>i</b>f <b>i</b>t <b>exi</b>sts, <b>ins</b>ert <b>i</b>t <b>i</b>f <b>i</b>t <b>doe</b>sn't." <b>I</b>n SQL <b>th</b>is <b>i</b>s <b>t</b>he `MERGE` <b>state</b>ment. <b>Nee</b>ded <b>wh</b>en <b>appl</b>ying CDC <b>chan</b>ges <b>t</b>o <b>a</b> <b>tab</b>le.

**Example.** <b>A</b> <b>chan</b>ged <b>cust</b>omer <b>rec</b>ord <b>upda</b>tes <b>t</b>he <b>exis</b>ting <b>r</b>ow; <b>a</b> <b>n</b>ew <b>cust</b>omer <b>i</b>s <b>inse</b>rted, <b>a</b>ll <b>i</b>n <b>o</b>ne <b>comm</b>and.

**In AWS.** <b>Reds</b>hift `MERGE`, <b>Iceb</b>erg `MERGE INTO` <b>i</b>n <b>Ath</b>ena/<b>Gl</b>ue/EMR, DynamoDB `PutItem` (<b>overw</b>rites <b>b</b>y <b>k</b>ey).

### Shard / partition (in streams)
**What it is.** <b>A</b> <b>str</b>eam <b>i</b>s <b>spl</b>it <b>in</b>to <b>para</b>llel <b>lan</b>es <b>cal</b>led **shards** (<b>Kine</b>sis) <b>o</b>r **partitions** (<b>Kaf</b>ka). <b>Mo</b>re <b>lan</b>es = <b>mo</b>re <b>throu</b>ghput, <b>li</b>ke <b>mo</b>re <b>chec</b>kout <b>lan</b>es <b>i</b>n <b>a</b> <b>superm</b>arket. <b>A</b> **partition key** <b>deci</b>des <b>whi</b>ch <b>la</b>ne <b>ea</b>ch <b>rec</b>ord <b>go</b>es <b>t</b>o; <b>reco</b>rds <b>wi</b>th <b>t</b>he <b>sa</b>me <b>k</b>ey <b>st</b>ay <b>i</b>n <b>ord</b>er.

**Example.** <b>Usi</b>ng `user_id` <b>a</b>s <b>t</b>he <b>parti</b>tion <b>k</b>ey <b>kee</b>ps <b>ea</b>ch <b>us</b>er's <b>eve</b>nts <b>i</b>n <b>ord</b>er <b>ins</b>ide <b>o</b>ne <b>sha</b>rd.

**In AWS.** <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams <b>sha</b>rds, MSK <b>parti</b>tions, DynamoDB <b>parti</b>tions (<b>b</b>y <b>parti</b>tion <b>k</b>ey).

### Producer and consumer
**What it is.** <b>A</b> **producer** <b>wri</b>tes <b>reco</b>rds <b>in</b>to <b>a</b> <b>str</b>eam <b>o</b>r <b>que</b>ue; <b>a</b> **consumer** <b>rea</b>ds <b>th</b>em. <b>Stre</b>ams <b>l</b>et <b>ma</b>ny <b>consu</b>mers <b>re</b>ad <b>t</b>he <b>sa</b>me <b>da</b>ta <b>indepen</b>dently <b>a</b>nd **replay** <b>i</b>t <b>lat</b>er; <b>que</b>ues <b>usua</b>lly <b>ha</b>nd <b>ea</b>ch <b>mess</b>age <b>t</b>o <b>o</b>ne <b>cons</b>umer <b>a</b>nd <b>del</b>ete <b>i</b>t.

**Example.** <b>A</b> <b>mob</b>ile <b>a</b>pp (<b>prod</b>ucer) <b>sen</b>ds <b>cli</b>ck <b>eve</b>nts; <b>a</b> <b>Lam</b>bda <b>func</b>tion (<b>cons</b>umer) <b>cou</b>nts <b>th</b>em <b>a</b>nd <b>anot</b>her <b>sto</b>res <b>th</b>em <b>i</b>n S3.

**In AWS.** <b>Kine</b>sis (KPL/KCL), MSK, SQS, SNS, <b>Lam</b>bda <b>eve</b>nt <b>sou</b>rce <b>mapp</b>ings.

### Orchestration and DAG
**What it is.** **Orchestration** = <b>runn</b>ing <b>pipe</b>line <b>ste</b>ps <b>i</b>n <b>t</b>he <b>rig</b>ht <b>ord</b>er, <b>wi</b>th <b>retr</b>ies <b>a</b>nd <b>ale</b>rts ("<b>r</b>un <b>j</b>ob <b>B</b> <b>on</b>ly <b>aft</b>er <b>j</b>ob <b>A</b> <b>succ</b>eeds"), <b>li</b>ke <b>a</b> <b>condu</b>ctor. <b>A</b> **DAG (Directed Acyclic Graph)** <b>i</b>s <b>a</b> <b>diag</b>ram <b>o</b>f <b>ste</b>ps <b>wi</b>th <b>arr</b>ows <b>show</b>ing <b>wh</b>at <b>depe</b>nds <b>o</b>n <b>wh</b>at, <b>wi</b>th <b>n</b>o <b>loo</b>ps. <b>Airf</b>low <b>pipel</b>ines <b>a</b>re <b>writ</b>ten <b>a</b>s DAGs.

**Example.** <b>cra</b>wl <b>fil</b>es → <b>r</b>un <b>Gl</b>ue <b>j</b>ob → <b>che</b>ck <b>qual</b>ity → <b>lo</b>ad <b>wareh</b>ouse → <b>not</b>ify.

**In AWS.** <b>St</b>ep <b>Funct</b>ions, MWAA (<b>Airf</b>low), <b>Gl</b>ue <b>workf</b>lows, EventBridge (<b>t</b>o <b>sta</b>rt <b>thi</b>ngs).

### Idempotent
**What it is.** <b>Runn</b>ing <b>a</b> <b>st</b>ep <b>twi</b>ce <b>giv</b>es <b>t</b>he <b>sa</b>me <b>res</b>ult <b>a</b>s <b>runn</b>ing <b>i</b>t <b>on</b>ce (<b>n</b>o <b>dupli</b>cate <b>ro</b>ws). <b>Li</b>ke <b>pres</b>sing <b>a</b> <b>li</b>ft's "<b>u</b>p" <b>but</b>ton <b>twi</b>ce: <b>t</b>he <b>li</b>ft <b>sti</b>ll <b>com</b>es <b>on</b>ce. <b>Impor</b>tant <b>beca</b>use <b>fai</b>led <b>ste</b>ps <b>g</b>et <b>retr</b>ied.

**Example.** <b>Writ</b>ing <b>resu</b>lts <b>t</b>o <b>a</b> <b>fix</b>ed S3 <b>pa</b>th (<b>overw</b>rite) <b>i</b>s <b>idemp</b>otent; <b>appen</b>ding <b>ro</b>ws <b>t</b>o <b>a</b> <b>tab</b>le <b>o</b>n <b>eve</b>ry <b>ret</b>ry <b>i</b>s <b>n</b>ot.

**In AWS.** <b>Overw</b>rite <b>parti</b>tions, `MERGE`/<b>upse</b>rts, <b>determi</b>nistic S3 <b>ke</b>ys, <b>Lam</b>bda <b>a</b>nd SQS (<b>whi</b>ch <b>c</b>an <b>deli</b>ver <b>a</b> <b>mess</b>age <b>mo</b>re <b>th</b>an <b>on</b>ce).

### Data skew
**What it is.** <b>O</b>ne <b>wor</b>ker <b>ge</b>ts <b>f</b>ar <b>mo</b>re <b>da</b>ta <b>th</b>an <b>t</b>he <b>oth</b>ers (<b>e</b>.<b>g</b>., 70% <b>o</b>f <b>ro</b>ws <b>ha</b>ve `country = 'US'`), <b>s</b>o <b>t</b>he <b>who</b>le <b>j</b>ob <b>wai</b>ts <b>f</b>or <b>th</b>at <b>sin</b>gle <b>sl</b>ow <b>wor</b>ker, <b>li</b>ke <b>o</b>ne <b>superm</b>arket <b>la</b>ne <b>wi</b>th <b>a</b> <b>hu</b>ge <b>que</b>ue <b>whi</b>le <b>oth</b>ers <b>a</b>re <b>emp</b>ty. <b>Fix</b>es <b>incl</b>ude **salting** (<b>add</b>ing <b>a</b> <b>ran</b>dom <b>num</b>ber <b>t</b>o <b>t</b>he <b>h</b>ot <b>k</b>ey <b>t</b>o <b>spr</b>ead <b>i</b>t <b>o</b>ut) <b>a</b>nd **broadcast joins**.

**Example.** <b>A</b> <b>Spa</b>rk <b>j</b>ob <b>ru</b>ns 10 <b>minu</b>tes <b>b</b>ut <b>o</b>ne <b>ta</b>sk <b>tak</b>es 3 <b>hou</b>rs <b>beca</b>use <b>i</b>t <b>hol</b>ds <b>a</b>ll <b>t</b>he `NULL` <b>cust</b>omer IDs.

**In AWS.** <b>Gl</b>ue/EMR <b>Spa</b>rk <b>jo</b>bs, <b>Reds</b>hift <b>distri</b>bution <b>ke</b>ys, <b>Kine</b>sis/DynamoDB <b>h</b>ot <b>parti</b>tions.

### Distributed computing
**What it is.** <b>Split</b>ting <b>o</b>ne <b>b</b>ig <b>j</b>ob <b>acr</b>oss <b>ma</b>ny <b>mach</b>ines (<b>a</b> **cluster**) <b>th</b>at <b>wo</b>rk <b>i</b>n <b>para</b>llel, <b>th</b>en <b>combi</b>ning <b>t</b>he <b>resu</b>lts, <b>li</b>ke <b>ma</b>ny <b>cle</b>rks <b>ea</b>ch <b>coun</b>ting <b>o</b>ne <b>dist</b>rict's <b>ball</b>ots. <b>Spa</b>rk, <b>Had</b>oop <b>a</b>nd <b>Reds</b>hift <b>a</b>ll <b>wo</b>rk <b>th</b>is <b>w</b>ay.

**Example.** <b>A</b> 5 TB <b>aggreg</b>ation <b>fini</b>shes <b>i</b>n <b>minu</b>tes <b>o</b>n 50 <b>work</b>ers <b>inst</b>ead <b>o</b>f <b>da</b>ys <b>o</b>n <b>o</b>ne <b>mach</b>ine.

**In AWS.** <b>Gl</b>ue, EMR, <b>Reds</b>hift, <b>Ath</b>ena, <b>Fli</b>nk.

### Star schema: fact and dimension tables
**What it is.** <b>A</b> <b>com</b>mon <b>wareh</b>ouse <b>des</b>ign. <b>A</b> <b>cent</b>ral **fact table** <b>hol</b>ds <b>eve</b>nts <b>wi</b>th <b>numb</b>ers (<b>ea</b>ch <b>sa</b>le: <b>amo</b>unt, <b>quan</b>tity), <b>lin</b>ked <b>t</b>o **dimension tables** <b>th</b>at <b>desc</b>ribe <b>th</b>em (<b>cust</b>omer, <b>prod</b>uct, <b>da</b>te). <b>Dra</b>wn <b>o</b>ut, <b>i</b>t <b>loo</b>ks <b>li</b>ke <b>a</b> <b>st</b>ar.

**Example.** `fact_sales(customer_id, product_id, date_id, amount)` <b>joi</b>ned <b>t</b>o `dim_customer`, `dim_product`, `dim_date`.

**In AWS.** <b>Reds</b>hift <b>tab</b>le <b>des</b>ign (DISTKEY <b>o</b>n <b>t</b>he <b>b</b>ig <b>jo</b>in <b>col</b>umn, <b>sma</b>ll <b>dimen</b>sions `DISTSTYLE ALL`); QuickSight <b>dashb</b>oards <b>o</b>n <b>t</b>op.

### Slowly Changing Dimension (SCD)
**What it is.** <b>H</b>ow <b>t</b>o <b>han</b>dle <b>dimen</b>sion <b>da</b>ta <b>th</b>at <b>chan</b>ges, <b>e</b>.<b>g</b>., <b>a</b> <b>cust</b>omer <b>mov</b>es <b>ci</b>ty. **Type 1** <b>overw</b>rite <b>t</b>he <b>o</b>ld <b>val</b>ue (<b>n</b>o <b>hist</b>ory); **Type 2** <b>ke</b>ep <b>hist</b>ory <b>b</b>y <b>add</b>ing <b>a</b> <b>n</b>ew <b>r</b>ow <b>wi</b>th <b>sta</b>rt/<b>e</b>nd <b>dat</b>es; **Type 3** <b>ke</b>ep <b>t</b>he <b>prev</b>ious <b>val</b>ue <b>i</b>n <b>a</b>n <b>ext</b>ra <b>col</b>umn.

**Example.** <b>A</b> <b>cust</b>omer <b>mov</b>es <b>fr</b>om <b>Tok</b>yo <b>t</b>o <b>Osa</b>ka: <b>Ty</b>pe 2 <b>kee</b>ps <b>bo</b>th <b>ro</b>ws <b>s</b>o <b>la</b>st <b>ye</b>ar's <b>sal</b>es <b>sti</b>ll <b>sh</b>ow <b>Tok</b>yo.

**In AWS.** <b>Implem</b>ented <b>wi</b>th SQL/`MERGE` <b>i</b>n <b>Reds</b>hift <b>o</b>r <b>Iceb</b>erg <b>tab</b>les, <b>o</b>r <b>Gl</b>ue <b>jo</b>bs.

### Serverless vs provisioned
**What it is.** **Provisioned**: <b>y</b>ou <b>cho</b>ose <b>a</b>nd <b>p</b>ay <b>f</b>or <b>serv</b>ers/<b>capa</b>city <b>whet</b>her <b>bu</b>sy <b>o</b>r <b>id</b>le, <b>li</b>ke <b>own</b>ing <b>a</b> <b>c</b>ar. **Serverless**: AWS <b>hand</b>les <b>t</b>he <b>serv</b>ers <b>a</b>nd <b>scal</b>ing <b>a</b>nd <b>y</b>ou <b>p</b>ay <b>p</b>er <b>u</b>se, <b>li</b>ke <b>a</b> <b>ta</b>xi. <b>T</b>he <b>ex</b>am <b>oft</b>en <b>pref</b>ers <b>serve</b>rless <b>f</b>or "<b>lea</b>st <b>operat</b>ional <b>over</b>head".

**Example.** <b>Reds</b>hift <b>Serve</b>rless <b>f</b>or <b>a</b>n <b>occas</b>ional <b>rep</b>ort; <b>a</b> <b>provis</b>ioned RA3 <b>clus</b>ter <b>f</b>or <b>a</b> 24/7 <b>wareh</b>ouse.

**In AWS.** <b>Serve</b>rless: <b>Lam</b>bda, <b>Gl</b>ue, <b>Ath</b>ena, EMR <b>Serve</b>rless, <b>Reds</b>hift <b>Serve</b>rless, DynamoDB <b>o</b>n-<b>dem</b>and, KDS <b>o</b>n-<b>dem</b>and. <b>Provis</b>ioned: EMR <b>o</b>n EC2, <b>Reds</b>hift <b>clus</b>ters, MSK <b>provis</b>ioned.

### Data quality
**What it is.** <b>Autom</b>ated <b>che</b>cks <b>th</b>at <b>da</b>ta <b>i</b>s <b>corr</b>ect <b>bef</b>ore <b>i</b>t's <b>us</b>ed: <b>n</b>o <b>miss</b>ing IDs, <b>val</b>ues <b>i</b>n <b>ran</b>ge, <b>n</b>o <b>dupli</b>cates. <b>Li</b>ke <b>qual</b>ity <b>cont</b>rol <b>o</b>n <b>a</b> <b>produ</b>ction <b>li</b>ne.

**Example.** "`customer_id` <b>mu</b>st <b>nev</b>er <b>b</b>e <b>nu</b>ll; `age` <b>mu</b>st <b>b</b>e <b>betw</b>een 0 <b>a</b>nd 120."

**In AWS.** <b>Gl</b>ue <b>Da</b>ta <b>Qual</b>ity (DQDL <b>rul</b>es), DataBrew <b>rule</b>sets, <b>cus</b>tom <b>Lam</b>bda/<b>Ath</b>ena <b>che</b>cks.

### Data lineage
**What it is.** <b>A</b> <b>rec</b>ord <b>o</b>f <b>whe</b>re <b>da</b>ta <b>ca</b>me <b>fr</b>om <b>a</b>nd <b>whi</b>ch <b>ste</b>ps <b>chan</b>ged <b>i</b>t, <b>li</b>ke <b>t</b>he <b>prove</b>nance <b>o</b>f <b>a</b> <b>pain</b>ting. <b>I</b>t <b>hel</b>ps <b>wi</b>th <b>debug</b>ging <b>a</b>nd <b>aud</b>its.

**Example.** "<b>Th</b>is <b>dashb</b>oard <b>num</b>ber <b>ca</b>me <b>fr</b>om <b>tab</b>le <b>X</b>, <b>bui</b>lt <b>b</b>y <b>j</b>ob <b>Y</b> <b>fr</b>om <b>sou</b>rce <b>Z</b>."

**In AWS.** SageMaker <b>Cata</b>log <b>line</b>age, SageMaker ML <b>Line</b>age <b>Trac</b>king, <b>Gl</b>ue <b>j</b>ob <b>meta</b>data, CloudTrail.

### Data governance
**What it is.** <b>T</b>he <b>rul</b>es <b>a</b>nd <b>too</b>ls <b>f</b>or <b>w</b>ho <b>m</b>ay <b>s</b>ee <b>wh</b>at <b>da</b>ta, <b>h</b>ow <b>sensi</b>tive <b>da</b>ta <b>i</b>s <b>prote</b>cted, <b>h</b>ow <b>da</b>ta <b>i</b>s <b>docum</b>ented <b>a</b>nd <b>audi</b>ted. <b>T</b>he "<b>hou</b>se <b>rul</b>es" <b>o</b>f <b>t</b>he <b>da</b>ta <b>plat</b>form.

**Example.** <b>On</b>ly <b>t</b>he <b>fina</b>nce <b>gro</b>up <b>m</b>ay <b>que</b>ry <b>t</b>he `salary` <b>col</b>umn; <b>eve</b>ry <b>acc</b>ess <b>i</b>s <b>log</b>ged.

**In AWS.** IAM, <b>La</b>ke <b>Forma</b>tion, <b>Mac</b>ie, KMS, CloudTrail, <b>Con</b>fig, SageMaker <b>Cata</b>log.

### PII, masking and encryption
**What it is.** **PII (Personally Identifiable Information)** <b>i</b>s <b>da</b>ta <b>th</b>at <b>ident</b>ifies <b>a</b> <b>per</b>son: <b>na</b>me, <b>ema</b>il, <b>pho</b>ne, ID <b>num</b>ber. **Masking** <b>hid</b>es <b>pa</b>rt <b>o</b>f <b>a</b> <b>val</b>ue (`****-1234`) <b>fr</b>om <b>peo</b>ple <b>w</b>ho <b>d</b>on't <b>ne</b>ed <b>i</b>t. **Encryption at rest** <b>scram</b>bles <b>da</b>ta <b>whi</b>le <b>sto</b>red <b>o</b>n <b>di</b>sk; **in transit** <b>whi</b>le <b>mov</b>ing <b>ov</b>er <b>t</b>he <b>netw</b>ork (TLS/HTTPS). <b>On</b>ly <b>hold</b>ers <b>o</b>f <b>t</b>he <b>k</b>ey <b>c</b>an <b>re</b>ad <b>i</b>t.

**Example.** <b>Supp</b>ort <b>sta</b>ff <b>s</b>ee `***-**-1234`; <b>t</b>he <b>di</b>sk <b>cont</b>ents <b>a</b>re <b>ciphe</b>rtext.

**In AWS.** KMS <b>ke</b>ys, S3 SSE, <b>Reds</b>hift <b>dyna</b>mic <b>da</b>ta <b>mask</b>ing, <b>Mac</b>ie (<b>fin</b>ds PII), <b>La</b>ke <b>Forma</b>tion <b>col</b>umn <b>cont</b>rols, <b>Gl</b>ue <b>sensi</b>tive <b>da</b>ta <b>detec</b>tion.

### Vectors and embeddings
**What it is.** <b>A</b>n **embedding** <b>i</b>s <b>a</b> <b>li</b>st <b>o</b>f <b>numb</b>ers <b>repres</b>enting <b>t</b>he *<b>mean</b>ing* <b>o</b>f <b>te</b>xt <b>o</b>r <b>a</b>n <b>ima</b>ge, <b>prod</b>uced <b>b</b>y <b>a</b>n AI <b>mod</b>el. <b>Simi</b>lar <b>mean</b>ings <b>gi</b>ve <b>nea</b>rby <b>vect</b>ors, <b>li</b>ke <b>pla</b>ces <b>th</b>at <b>a</b>re <b>clo</b>se <b>o</b>n <b>a</b> <b>m</b>ap. <b>A</b> **vector database/index** <b>fin</b>ds <b>t</b>he <b>mo</b>st <b>simi</b>lar <b>ite</b>ms <b>quic</b>kly. <b>Th</b>is <b>i</b>s <b>us</b>ed <b>i</b>n RAG (<b>retri</b>eval-<b>augme</b>nted <b>gener</b>ation), <b>whe</b>re <b>a</b>n AI <b>loo</b>ks <b>u</b>p <b>rele</b>vant <b>docum</b>ents <b>bef</b>ore <b>answe</b>ring.

**Example.** "<b>H</b>ow <b>d</b>o <b>I</b> <b>g</b>et <b>a</b> <b>ref</b>und?" <b>lan</b>ds <b>ne</b>ar <b>t</b>he <b>parag</b>raph <b>tit</b>led "<b>Ret</b>urn <b>pol</b>icy" <b>ev</b>en <b>tho</b>ugh <b>th</b>ey <b>sha</b>re <b>n</b>o <b>wor</b>ds.

**In AWS.** <b>Bedr</b>ock (<b>embed</b>ding <b>mod</b>els, <b>Knowl</b>edge <b>Bas</b>es), OpenSearch <b>k</b>-NN, <b>Aur</b>ora PostgreSQL <b>pgve</b>ctor, MemoryDB, <b>Nept</b>une <b>Analy</b>tics.

---

## File formats

### CSV
**What it is.** <b>Pla</b>in <b>te</b>xt, <b>o</b>ne <b>r</b>ow <b>p</b>er <b>li</b>ne, <b>com</b>mas <b>betw</b>een <b>val</b>ues. <b>Hum</b>an-<b>read</b>able <b>a</b>nd <b>unive</b>rsal, <b>b</b>ut <b>sl</b>ow <b>a</b>nd <b>b</b>ig <b>f</b>or <b>analy</b>tics, <b>wi</b>th <b>n</b>o <b>typ</b>es.

**Example.** `order_id,amount\n1001,25.50`.

**In AWS.** <b>Com</b>mon <b>a</b>s <b>inp</b>ut <b>t</b>o <b>Gl</b>ue <b>craw</b>lers/COPY <b>a</b>nd <b>i</b>n <b>expo</b>rts; <b>conv</b>ert <b>t</b>o <b>Parq</b>uet <b>f</b>or <b>analy</b>tics.

### JSON
**What it is.** <b>Te</b>xt <b>for</b>mat <b>o</b>f <b>nes</b>ted `{"key": "value"}` <b>obje</b>cts. <b>Ve</b>ry <b>com</b>mon <b>f</b>or APIs <b>a</b>nd <b>eve</b>nts. **JSON Lines (JSONL)** = <b>o</b>ne JSON <b>obj</b>ect <b>p</b>er <b>li</b>ne, <b>whi</b>ch <b>mak</b>es <b>b</b>ig <b>fil</b>es <b>split</b>table <b>a</b>nd <b>strea</b>mable.

**Example.** `{"user": 42, "event": "click", "tags": ["a", "b"]}`.

**In AWS.** API <b>respo</b>nses, <b>Kine</b>sis/<b>Fire</b>hose <b>reco</b>rds, DynamoDB <b>ite</b>ms, <b>Bedr</b>ock <b>bat</b>ch <b>infer</b>ence <b>inp</b>ut/<b>out</b>put (JSONL), <b>Reds</b>hift `SUPER` <b>ty</b>pe.

### Parquet
**What it is.** <b>Colu</b>mnar, <b>compr</b>essed, <b>wi</b>th <b>a</b> <b>sch</b>ema <b>sto</b>red <b>i</b>n <b>t</b>he <b>fi</b>le. **The default analytics format** <b>o</b>n AWS: <b>smal</b>ler <b>a</b>nd <b>mu</b>ch <b>fas</b>ter <b>t</b>o <b>que</b>ry <b>th</b>an CSV/JSON.

**Example.** <b>Conve</b>rting 100 GB <b>o</b>f CSV <b>t</b>o <b>Parq</b>uet <b>typic</b>ally <b>yie</b>lds <b>abo</b>ut 10-30 GB <b>a</b>nd <b>quer</b>ies <b>th</b>at <b>sc</b>an <b>a</b> <b>frac</b>tion <b>o</b>f <b>i</b>t.

**In AWS.** <b>Ath</b>ena, <b>Spec</b>trum, <b>Gl</b>ue, EMR, <b>Fire</b>hose <b>rec</b>ord <b>for</b>mat <b>conve</b>rsion, DMS S3 <b>tar</b>get, <b>Iceb</b>erg <b>da</b>ta <b>fil</b>es.

### ORC
**What it is.** <b>Anot</b>her <b>colu</b>mnar <b>for</b>mat (<b>fr</b>om <b>t</b>he <b>Hi</b>ve <b>wor</b>ld), <b>simi</b>lar <b>t</b>o <b>Parq</b>uet.

**Example.** <b>Hi</b>ve <b>tab</b>les <b>o</b>n EMR <b>a</b>re <b>oft</b>en <b>sto</b>red <b>a</b>s ORC.

**In AWS.** <b>Suppo</b>rted <b>b</b>y <b>Ath</b>ena, <b>Gl</b>ue, EMR, <b>Reds</b>hift <b>Spec</b>trum <b>a</b>nd <b>Fire</b>hose <b>conve</b>rsion.

### Avro
**What it is.** <b>R</b>ow-<b>bas</b>ed <b>bin</b>ary <b>for</b>mat <b>wi</b>th <b>a</b> <b>sch</b>ema <b>sto</b>red <b>along</b>side. <b>Com</b>mon <b>i</b>n <b>Kaf</b>ka <b>strea</b>ming <b>beca</b>use <b>ea</b>ch <b>rec</b>ord <b>i</b>s <b>comp</b>act <b>a</b>nd <b>t</b>he <b>sch</b>ema <b>c</b>an <b>evo</b>lve.

**Example.** <b>A</b> <b>Kaf</b>ka <b>top</b>ic <b>o</b>f <b>ord</b>er <b>eve</b>nts <b>enco</b>ded <b>a</b>s <b>Av</b>ro, <b>wi</b>th <b>t</b>he <b>sch</b>ema <b>ke</b>pt <b>i</b>n <b>a</b> <b>regi</b>stry.

**In AWS.** MSK, <b>Gl</b>ue <b>Sch</b>ema <b>Regi</b>stry, <b>Gl</b>ue/EMR <b>read</b>ing <b>Av</b>ro <b>fil</b>es.

---

## Open-source tools

### Apache Hadoop
**What it is.** <b>T</b>he <b>orig</b>inal <b>op</b>en-<b>sou</b>rce <b>sys</b>tem (<b>aro</b>und 2006) <b>f</b>or <b>stor</b>ing <b>a</b>nd <b>proce</b>ssing <b>hu</b>ge <b>da</b>ta <b>acr</b>oss <b>ma</b>ny <b>che</b>ap <b>mach</b>ines. <b>Mos</b>tly <b>repl</b>aced <b>b</b>y <b>Spa</b>rk + S3, <b>b</b>ut <b>t</b>he <b>ecosy</b>stem <b>liv</b>es <b>o</b>n.

**Example.** <b>A</b> MapReduce <b>j</b>ob <b>coun</b>ting <b>wor</b>ds <b>acr</b>oss <b>terab</b>ytes <b>o</b>f <b>te</b>xt.

**In AWS.** <b>Ama</b>zon EMR <b>sti</b>ll <b>ru</b>ns <b>Had</b>oop <b>a</b>nd <b>i</b>ts <b>ecosy</b>stem.

### HDFS
**What it is.** **Hadoop Distributed File System**: <b>Had</b>oop's <b>stor</b>age, <b>spr</b>ead <b>acr</b>oss <b>t</b>he <b>dis</b>ks <b>o</b>f <b>t</b>he <b>clus</b>ter's <b>mach</b>ines. <b>Da</b>ta <b>disap</b>pears <b>wi</b>th <b>t</b>he <b>clus</b>ter, <b>whi</b>ch <b>i</b>s <b>w</b>hy AWS <b>desi</b>gns <b>sto</b>re <b>da</b>ta <b>i</b>n S3 <b>inst</b>ead.

**Example.** <b>A</b>n EMR <b>co</b>re <b>no</b>de <b>sto</b>res HDFS <b>blo</b>cks <b>o</b>n <b>i</b>ts <b>loc</b>al <b>dis</b>ks.

**In AWS.** EMR <b>co</b>re <b>nod</b>es <b>ho</b>ld HDFS; <b>be</b>st <b>prac</b>tice <b>i</b>s <b>t</b>o <b>ke</b>ep <b>dura</b>ble <b>da</b>ta <b>i</b>n S3 <b>v</b>ia EMRFS.

### YARN
**What it is.** <b>Had</b>oop's <b>reso</b>urce <b>mana</b>ger: <b>deci</b>des <b>whi</b>ch <b>j</b>ob <b>ge</b>ts <b>whi</b>ch CPU <b>a</b>nd <b>mem</b>ory <b>o</b>n <b>t</b>he <b>clus</b>ter, <b>li</b>ke <b>a</b> <b>sched</b>uler <b>assig</b>ning <b>meet</b>ing <b>roo</b>ms.

**Example.** <b>Spa</b>rk <b>as</b>ks YARN <b>f</b>or 10 <b>conta</b>iners <b>o</b>f 4 GB <b>ea</b>ch.

**In AWS.** EMR (YARN <b>metr</b>ics <b>su</b>ch <b>a</b>s `YARNMemoryAvailablePercentage` <b>app</b>ear <b>i</b>n CloudWatch).

### Apache Hive
**What it is.** <b>Le</b>ts <b>y</b>ou <b>que</b>ry <b>fil</b>es <b>i</b>n <b>Had</b>oop/S3 <b>wi</b>th SQL <b>a</b>s <b>i</b>f <b>th</b>ey <b>we</b>re <b>tab</b>les. <b>I</b>ts **Hive Metastore** (<b>t</b>he <b>li</b>st <b>o</b>f <b>tab</b>les, <b>colu</b>mns <b>a</b>nd <b>parti</b>tions) <b>i</b>s <b>t</b>he <b>id</b>ea <b>t</b>he <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log <b>cop</b>ies.

**Example.** `SELECT * FROM web_logs WHERE dt='2026-11-19'` <b>ov</b>er <b>fil</b>es <b>i</b>n S3.

**In AWS.** EMR <b>Hi</b>ve; <b>t</b>he <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log <b>i</b>s <b>Hi</b>ve-<b>metas</b>tore <b>compa</b>tible; <b>Ath</b>ena DDL <b>i</b>s <b>Hi</b>ve-<b>sty</b>le.

### Apache Spark
**What it is.** <b>T</b>he <b>mo</b>st <b>popu</b>lar <b>eng</b>ine <b>f</b>or <b>proce</b>ssing <b>b</b>ig <b>da</b>ta, <b>i</b>n <b>mem</b>ory, <b>acr</b>oss <b>a</b> <b>clus</b>ter. <b>Y</b>ou <b>wri</b>te <b>co</b>de <b>i</b>n <b>Pyt</b>hon (**PySpark**), <b>Sca</b>la, <b>Ja</b>va <b>o</b>r SQL. <b>K</b>ey <b>par</b>ts: <b>a</b> **driver** (<b>pla</b>ns <b>t</b>he <b>wo</b>rk) <b>a</b>nd **executors** (<b>d</b>o <b>t</b>he <b>wo</b>rk).

**Example.** `df.groupBy("country").sum("sales")` <b>ru</b>ns <b>i</b>n <b>para</b>llel <b>ov</b>er <b>parti</b>tions <b>o</b>f <b>t</b>he <b>da</b>ta.

**In AWS.** <b>Gl</b>ue ETL, EMR, EMR <b>Serve</b>rless, <b>Ath</b>ena <b>f</b>or <b>Apa</b>che <b>Spa</b>rk.

### Apache Kafka
**What it is.** <b>A</b>n <b>op</b>en-<b>sou</b>rce **event streaming platform**: <b>produ</b>cers <b>wri</b>te <b>mess</b>ages <b>t</b>o **topics** (<b>spl</b>it <b>in</b>to <b>parti</b>tions); <b>consu</b>mers <b>re</b>ad <b>th</b>em; <b>mess</b>ages <b>a</b>re <b>ke</b>pt <b>f</b>or <b>da</b>ys <b>s</b>o <b>th</b>ey <b>c</b>an <b>b</b>e <b>repl</b>ayed. <b>Us</b>ed <b>a</b>s <b>t</b>he <b>cent</b>ral "<b>pi</b>pe" <b>betw</b>een <b>syst</b>ems. **Kafka Connect** <b>i</b>s <b>i</b>ts <b>a</b>dd-<b>o</b>n <b>f</b>or <b>mov</b>ing <b>da</b>ta <b>betw</b>een <b>Kaf</b>ka <b>a</b>nd <b>oth</b>er <b>syst</b>ems <b>with</b>out <b>co</b>de.

**Example.** <b>A</b>n <b>ord</b>er <b>serv</b>ice <b>publi</b>shes <b>t</b>o <b>t</b>he `orders` <b>top</b>ic; <b>bill</b>ing, <b>analy</b>tics <b>a</b>nd <b>ema</b>il <b>serv</b>ices <b>ea</b>ch <b>cons</b>ume <b>i</b>t <b>indepen</b>dently.

**In AWS.** <b>Ama</b>zon MSK (<b>a</b>nd MSK <b>Conn</b>ect, MSK <b>Serve</b>rless).

### Apache Flink
**What it is.** <b>A</b> <b>str</b>eam-<b>proce</b>ssing <b>eng</b>ine <b>f</b>or **stateful** <b>wo</b>rk <b>o</b>n <b>li</b>ve <b>da</b>ta: <b>wind</b>owed <b>aggreg</b>ations ("<b>cou</b>nt <b>cli</b>cks <b>p</b>er <b>us</b>er <b>eve</b>ry 5 <b>minu</b>tes"), <b>joi</b>ns <b>o</b>f <b>stre</b>ams, <b>detec</b>ting <b>patt</b>erns.

**Example.** <b>Ale</b>rt <b>wh</b>en <b>a</b> <b>ca</b>rd <b>i</b>s <b>us</b>ed <b>i</b>n <b>t</b>wo <b>count</b>ries <b>wit</b>hin 10 <b>minu</b>tes.

**In AWS.** <b>Mana</b>ged <b>Serv</b>ice <b>f</b>or <b>Apa</b>che <b>Fli</b>nk.

### Apache Airflow
**What it is.** <b>A</b> <b>to</b>ol <b>t</b>o <b>sche</b>dule <b>a</b>nd <b>orches</b>trate <b>pipel</b>ines <b>writ</b>ten <b>a</b>s <b>Pyt</b>hon **DAGs**, <b>wi</b>th <b>a</b> <b>w</b>eb UI <b>show</b>ing <b>ru</b>ns, <b>fail</b>ures <b>a</b>nd <b>retr</b>ies.

**Example.** <b>A</b> DAG <b>wi</b>th <b>tas</b>ks `extract >> transform >> load` <b>sched</b>uled <b>dai</b>ly.

**In AWS.** <b>Ama</b>zon MWAA (<b>Mana</b>ged <b>Workf</b>lows <b>f</b>or <b>Apa</b>che <b>Airf</b>low).

### Apache Iceberg
**What it is.** <b>A</b>n <b>op</b>en **table format** <b>th</b>at <b>tur</b>ns <b>a</b> <b>fol</b>der <b>o</b>f <b>Parq</b>uet <b>fil</b>es <b>i</b>n S3 <b>in</b>to <b>a</b> <b>re</b>al <b>tab</b>le <b>suppo</b>rting <b>upda</b>tes, <b>dele</b>tes, `MERGE`, <b>sch</b>ema <b>chan</b>ges <b>a</b>nd **time travel** (<b>que</b>ry <b>t</b>he <b>tab</b>le <b>a</b>s <b>i</b>t <b>w</b>as <b>yeste</b>rday). AWS's <b>ma</b>in <b>lakeh</b>ouse <b>tab</b>le <b>for</b>mat.

**Example.** `SELECT * FROM orders FOR TIMESTAMP AS OF (current_timestamp - interval '1' day)`.

**In AWS.** <b>Ath</b>ena, <b>Gl</b>ue, EMR, <b>Reds</b>hift (<b>re</b>ad), <b>Fire</b>hose (<b>wri</b>te), <b>Ama</b>zon S3 <b>Tab</b>les (<b>mana</b>ged <b>Iceb</b>erg), <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log <b>tab</b>le <b>optim</b>izers.

### Apache Hudi
**What it is.** <b>Anot</b>her <b>tab</b>le <b>for</b>mat <b>li</b>ke <b>Iceb</b>erg, <b>focu</b>sed <b>o</b>n <b>fa</b>st <b>upse</b>rts <b>a</b>nd <b>increm</b>ental <b>proce</b>ssing (<b>read</b>ing <b>on</b>ly <b>wh</b>at <b>chan</b>ged).

**Example.** <b>Strea</b>ming CDC <b>upda</b>tes <b>in</b>to <b>a</b> <b>la</b>ke <b>tab</b>le <b>o</b>n EMR.

**In AWS.** <b>Suppo</b>rted <b>o</b>n EMR, <b>Gl</b>ue <b>a</b>nd <b>Ath</b>ena; <b>a</b> <b>distr</b>actor <b>opt</b>ion <b>ne</b>xt <b>t</b>o <b>Iceb</b>erg.

### Delta Lake
**What it is.** <b>A</b> <b>thi</b>rd <b>tab</b>le <b>for</b>mat <b>li</b>ke <b>Iceb</b>erg, <b>crea</b>ted <b>b</b>y <b>Datab</b>ricks.

**Example.** <b>A</b> <b>tab</b>le <b>a</b> <b>part</b>ner <b>crea</b>ted <b>wi</b>th <b>Datab</b>ricks <b>th</b>at <b>y</b>ou <b>re</b>ad <b>i</b>n AWS.

**In AWS.** <b>Read</b>able <b>b</b>y <b>Gl</b>ue, EMR, <b>Ath</b>ena <b>a</b>nd <b>Reds</b>hift <b>Spec</b>trum.

### Presto and Trino
**What it is.** <b>Fa</b>st <b>distri</b>buted SQL <b>engi</b>nes <b>th</b>at <b>que</b>ry <b>da</b>ta <b>whe</b>re <b>i</b>t <b>si</b>ts (S3, <b>datab</b>ases) <b>with</b>out <b>load</b>ing <b>i</b>t <b>fir</b>st.

**Example.** <b>O</b>ne SQL <b>join</b>ing <b>a</b> <b>tab</b>le <b>i</b>n S3 <b>wi</b>th <b>a</b> <b>tab</b>le <b>i</b>n MySQL.

**In AWS.** <b>Ath</b>ena <b>i</b>s <b>bui</b>lt <b>o</b>n <b>Tri</b>no/<b>Pre</b>sto; EMR <b>c</b>an <b>r</b>un <b>Pre</b>sto/<b>Tri</b>no.

### Apache HBase
**What it is.** <b>A</b> NoSQL <b>data</b>base <b>o</b>n <b>t</b>op <b>o</b>f <b>Had</b>oop <b>f</b>or <b>fa</b>st <b>ran</b>dom <b>rea</b>ds/<b>wri</b>tes <b>o</b>n <b>hu</b>ge <b>tab</b>les.

**Example.** <b>Look</b>ing <b>u</b>p <b>o</b>ne <b>dev</b>ice's <b>lat</b>est <b>read</b>ing <b>amo</b>ng <b>bill</b>ions.

**In AWS.** <b>Ru</b>ns <b>o</b>n EMR (<b>da</b>ta <b>o</b>n HDFS <b>o</b>r S3).

### Redis and Valkey
**What it is.** <b>I</b>n-<b>mem</b>ory <b>k</b>ey/<b>val</b>ue <b>sto</b>res: <b>extre</b>mely <b>fa</b>st (<b>micros</b>econds), <b>oft</b>en <b>us</b>ed <b>a</b>s <b>a</b> <b>cac</b>he. <b>Val</b>key <b>i</b>s <b>t</b>he <b>op</b>en-<b>sou</b>rce <b>fo</b>rk <b>o</b>f <b>Red</b>is.

**Example.** <b>Cac</b>he <b>a</b> <b>prod</b>uct <b>pa</b>ge's <b>da</b>ta <b>s</b>o <b>t</b>he <b>data</b>base <b>i</b>s <b>n</b>ot <b>h</b>it <b>o</b>n <b>eve</b>ry <b>vi</b>ew.

**In AWS.** ElastiCache (<b>cac</b>he) <b>a</b>nd MemoryDB (<b>dura</b>ble, <b>usa</b>ble <b>a</b>s <b>a</b> <b>prim</b>ary <b>data</b>base).

### Kubernetes
**What it is.** <b>Soft</b>ware <b>th</b>at <b>ru</b>ns <b>a</b>nd <b>mana</b>ges **containers** (<b>pack</b>aged <b>ap</b>ps) <b>acr</b>oss <b>ma</b>ny <b>mach</b>ines: <b>sta</b>rts <b>th</b>em, <b>rest</b>arts <b>fai</b>led <b>on</b>es, <b>sca</b>les <b>th</b>em.

**Example.** <b>R</b>un 20 <b>cop</b>ies <b>o</b>f <b>a</b> <b>proce</b>ssing <b>conta</b>iner <b>a</b>nd <b>repl</b>ace <b>a</b>ny <b>th</b>at <b>cra</b>sh.

**In AWS.** <b>Ama</b>zon EKS; EMR <b>o</b>n EKS <b>ru</b>ns <b>Spa</b>rk <b>o</b>n <b>i</b>t.

### Docker and containers
**What it is.** <b>A</b> **container** <b>pack</b>ages <b>a</b>n <b>a</b>pp <b>wi</b>th <b>every</b>thing <b>i</b>t <b>nee</b>ds <b>s</b>o <b>i</b>t <b>ru</b>ns <b>t</b>he <b>sa</b>me <b>every</b>where, <b>li</b>ke <b>a</b> <b>ship</b>ping <b>conta</b>iner <b>f</b>or <b>soft</b>ware. <b>Doc</b>ker <b>i</b>s <b>t</b>he <b>com</b>mon <b>to</b>ol <b>f</b>or <b>buil</b>ding <b>th</b>em.

**Example.** <b>A</b> <b>Pyt</b>hon ETL <b>scr</b>ipt <b>pl</b>us <b>i</b>ts <b>libra</b>ries <b>bui</b>lt <b>in</b>to <b>o</b>ne <b>ima</b>ge.

**In AWS.** ECS, EKS, <b>Farg</b>ate, AWS <b>Bat</b>ch, <b>Lam</b>bda <b>conta</b>iner <b>ima</b>ges, <b>t</b>he <b>Gl</b>ue <b>loc</b>al-<b>develo</b>pment <b>Doc</b>ker <b>ima</b>ge.

### PostgreSQL, MySQL, Oracle and SQL Server
**What it is.** <b>Popu</b>lar **relational databases** (<b>tab</b>les, SQL, <b>transa</b>ctions). PostgreSQL <b>a</b>nd MySQL <b>a</b>re <b>op</b>en <b>sou</b>rce; <b>Ora</b>cle <b>a</b>nd SQL <b>Ser</b>ver <b>a</b>re <b>comme</b>rcial. **pgvector** <b>i</b>s <b>a</b> PostgreSQL <b>exten</b>sion <b>f</b>or <b>stor</b>ing <b>a</b>nd <b>searc</b>hing <b>vect</b>ors.

**Example.** <b>A</b>n <b>e</b>-<b>comm</b>erce <b>a</b>pp's <b>ord</b>ers <b>tab</b>le <b>i</b>n PostgreSQL.

**In AWS.** RDS <b>a</b>nd <b>Aur</b>ora <b>r</b>un <b>th</b>em <b>f</b>or <b>y</b>ou; DMS <b>migr</b>ates <b>betw</b>een <b>th</b>em; <b>t</b>he DMS CDC <b>prerequ</b>isites <b>dif</b>fer <b>p</b>er <b>eng</b>ine (MySQL <b>bin</b>log `ROW`, <b>Ora</b>cle <b>supple</b>mental <b>logg</b>ing, PostgreSQL <b>logi</b>cal <b>replic</b>ation).

### MongoDB
**What it is.** <b>A</b> <b>popu</b>lar NoSQL **document database** <b>stor</b>ing JSON-<b>li</b>ke <b>docum</b>ents.

**Example.** <b>A</b> <b>prod</b>uct <b>catal</b>ogue <b>whe</b>re <b>ea</b>ch <b>prod</b>uct <b>h</b>as <b>diffe</b>rent <b>attri</b>butes.

**In AWS.** <b>Ama</b>zon DocumentDB <b>i</b>s <b>t</b>he <b>compa</b>tible <b>serv</b>ice; <b>Gl</b>ue <b>a</b>nd DMS <b>c</b>an <b>conn</b>ect <b>t</b>o MongoDB.

### Jupyter
**What it is.** <b>Noteb</b>ooks <b>i</b>n <b>t</b>he <b>brow</b>ser <b>whe</b>re <b>y</b>ou <b>m</b>ix <b>co</b>de, <b>resu</b>lts <b>a</b>nd <b>not</b>es, <b>ce</b>ll <b>b</b>y <b>ce</b>ll. <b>Com</b>mon <b>f</b>or <b>da</b>ta <b>explor</b>ation.

**Example.** <b>Lo</b>ad <b>a</b> <b>sam</b>ple, <b>pl</b>ot <b>a</b> <b>cha</b>rt, <b>wri</b>te <b>a</b> <b>no</b>te, <b>a</b>ll <b>i</b>n <b>o</b>ne <b>docu</b>ment.

**In AWS.** <b>Ath</b>ena <b>f</b>or <b>Apa</b>che <b>Spa</b>rk, SageMaker, EMR <b>Stu</b>dio, SageMaker <b>Unif</b>ied <b>Stu</b>dio, <b>Gl</b>ue <b>noteb</b>ooks.

### Snowflake, Splunk and Salesforce
**What it is.** <b>Thi</b>rd-<b>par</b>ty <b>prod</b>ucts <b>th</b>at <b>app</b>ear <b>a</b>s <b>sour</b>ces <b>o</b>r <b>destin</b>ations: **Snowflake** <b>i</b>s <b>a</b> <b>clo</b>ud <b>da</b>ta <b>wareh</b>ouse, **Splunk** <b>a</b> <b>l</b>og <b>sea</b>rch/<b>analy</b>tics <b>to</b>ol, **Salesforce** <b>a</b> <b>cust</b>omer-<b>relati</b>onship (CRM) SaaS <b>a</b>pp.

**Example.** <b>Exp</b>ort <b>Sales</b>force <b>acco</b>unts <b>nigh</b>tly; <b>se</b>nd <b>lo</b>gs <b>t</b>o <b>Spl</b>unk.

**In AWS.** AppFlow <b>conn</b>ects <b>t</b>o <b>Sales</b>force <b>a</b>nd <b>Snowf</b>lake; <b>Fire</b>hose <b>deli</b>vers <b>t</b>o <b>Spl</b>unk <b>a</b>nd <b>Snowf</b>lake; <b>Gl</b>ue <b>a</b>nd <b>Reds</b>hift <b>c</b>an <b>conn</b>ect <b>t</b>o <b>Snowf</b>lake.

---

## AWS services in one line each

<b>Ea</b>ch <b>serv</b>ice <b>bel</b>ow <b>foll</b>ows <b>t</b>he <b>sa</b>me <b>patt</b>ern: <b>wh</b>at <b>i</b>t <b>i</b>s, <b>a</b> <b>conc</b>rete <b>exam</b>ple, <b>a</b>nd <b>whe</b>re <b>i</b>t <b>sho</b>ws <b>u</b>p <b>i</b>n <b>t</b>he <b>ex</b>am.

### Storage and databases

#### Amazon S3
**What it is.** <b>Obj</b>ect <b>stor</b>age: <b>unlim</b>ited <b>fil</b>es ("<b>obje</b>cts") <b>i</b>n "<b>buck</b>ets," <b>ve</b>ry <b>che</b>ap <b>a</b>nd <b>dura</b>ble (<b>desi</b>gned <b>f</b>or 11 <b>nin</b>es). <b>T</b>he <b>ba</b>se <b>o</b>f <b>eve</b>ry AWS <b>da</b>ta <b>la</b>ke. <b>H</b>as **storage classes** (<b>Stan</b>dard, <b>Infre</b>quent <b>Acc</b>ess, <b>Glac</b>ier) <b>th</b>at <b>tra</b>de <b>retri</b>eval <b>spe</b>ed <b>f</b>or <b>low</b>er <b>pri</b>ce.

**Example.** `s3://my-lake/raw/orders/2026/11/19/part-0001.parquet`.

**In AWS.** <b>Land</b>ing <b>zo</b>ne <b>f</b>or <b>inges</b>tion (<b>Fire</b>hose, DMS, DataSync), <b>sou</b>rce <b>a</b>nd <b>tar</b>get <b>f</b>or <b>Gl</b>ue/EMR/<b>Ath</b>ena, <b>Reds</b>hift COPY/UNLOAD/<b>Spec</b>trum, <b>lifec</b>ycle <b>rul</b>es, <b>versi</b>oning, <b>Obj</b>ect <b>Lo</b>ck, <b>eve</b>nt <b>notific</b>ations.

#### Amazon S3 Tables
**What it is.** S3 <b>buck</b>ets <b>bui</b>lt <b>specif</b>ically <b>f</b>or <b>Iceb</b>erg <b>tab</b>les, <b>wi</b>th <b>autom</b>atic <b>mainte</b>nance (<b>compa</b>ction, <b>snap</b>shot <b>manag</b>ement, <b>clea</b>nup <b>o</b>f <b>unrefe</b>renced <b>fil</b>es), <b>s</b>o <b>y</b>ou <b>g</b>et <b>a</b> <b>mana</b>ged <b>lakeh</b>ouse <b>tab</b>le <b>wi</b>th <b>le</b>ss <b>operat</b>ional <b>wo</b>rk.

**Example.** <b>Cre</b>ate <b>a</b> <b>tab</b>le <b>buc</b>ket, <b>def</b>ine <b>a</b>n `orders` <b>tab</b>le, <b>a</b>nd <b>Fire</b>hose <b>o</b>r <b>Ath</b>ena <b>wri</b>tes <b>in</b>to <b>i</b>t.

**In AWS.** "<b>Mana</b>ged <b>Iceb</b>erg <b>wi</b>th <b>lea</b>st <b>mainte</b>nance" <b>ans</b>wer; <b>quer</b>ied <b>b</b>y <b>Ath</b>ena, <b>Reds</b>hift, EMR, <b>Gl</b>ue.

#### Amazon Redshift
**What it is.** AWS's <b>da</b>ta <b>wareh</b>ouse <b>f</b>or <b>fa</b>st SQL <b>analy</b>tics <b>a</b>t <b>peta</b>byte <b>sca</b>le: <b>a</b> <b>lea</b>der <b>no</b>de <b>pla</b>ns <b>quer</b>ies <b>a</b>nd <b>comp</b>ute <b>nod</b>es <b>r</b>un <b>th</b>em <b>i</b>n <b>para</b>llel <b>o</b>n <b>colu</b>mnar <b>da</b>ta. **Redshift Spectrum** <b>le</b>ts <b>i</b>t <b>que</b>ry <b>fil</b>es <b>i</b>n S3 <b>dire</b>ctly; **Redshift Serverless** <b>remo</b>ves <b>clus</b>ter <b>manag</b>ement.

**Example.** <b>A</b> BI <b>dashb</b>oard <b>join</b>ing <b>a</b> 5-<b>bill</b>ion-<b>r</b>ow <b>sal</b>es <b>fa</b>ct <b>tab</b>le <b>t</b>o <b>cust</b>omer <b>a</b>nd <b>prod</b>uct <b>dimen</b>sions.

**In AWS.** <b>Distri</b>bution <b>a</b>nd <b>so</b>rt <b>ke</b>ys, COPY/UNLOAD, <b>da</b>ta <b>shar</b>ing, <b>feder</b>ated <b>que</b>ry, <b>ze</b>ro-ETL <b>targ</b>ets, <b>strea</b>ming <b>inges</b>tion, <b>work</b>load <b>manag</b>ement.

#### Amazon RDS
**What it is.** <b>Mana</b>ged <b>relat</b>ional <b>datab</b>ases (PostgreSQL, MySQL, <b>Ora</b>cle, SQL <b>Ser</b>ver…): AWS <b>hand</b>les <b>back</b>ups, <b>patc</b>hing <b>a</b>nd <b>fail</b>over, <b>whi</b>le <b>y</b>ou <b>des</b>ign <b>tab</b>les <b>a</b>nd <b>quer</b>ies.

**Example.** <b>T</b>he <b>ord</b>er-<b>manag</b>ement <b>applic</b>ation's <b>prim</b>ary <b>data</b>base.

**In AWS.** <b>A</b>n OLTP <b>sou</b>rce <b>f</b>or DMS, <b>ze</b>ro-ETL <b>a</b>nd <b>feder</b>ated <b>quer</b>ies; <b>conne</b>ction <b>lim</b>its <b>sol</b>ved <b>wi</b>th RDS <b>Pro</b>xy; <b>Mul</b>ti-AZ <b>a</b>nd <b>re</b>ad <b>repl</b>icas <b>f</b>or <b>resil</b>ience.

#### Amazon Aurora
**What it is.** AWS's <b>o</b>wn <b>hi</b>gh-<b>perfor</b>mance MySQL/PostgreSQL-<b>compa</b>tible <b>data</b>base, <b>pa</b>rt <b>o</b>f RDS, <b>wi</b>th <b>stor</b>age <b>th</b>at <b>repli</b>cates <b>s</b>ix <b>wa</b>ys <b>acr</b>oss <b>thr</b>ee <b>Availa</b>bility <b>Zon</b>es.

**Example.** <b>A</b> <b>hi</b>gh-<b>traf</b>fic <b>applic</b>ation <b>data</b>base; <b>Aur</b>ora PostgreSQL <b>wi</b>th <b>pgve</b>ctor <b>f</b>or <b>vec</b>tor <b>sea</b>rch.

**In AWS.** <b>Ze</b>ro-ETL <b>t</b>o <b>Reds</b>hift, <b>Aur</b>ora <b>Glo</b>bal <b>Data</b>base <b>f</b>or <b>cro</b>ss-<b>Reg</b>ion DR, <b>Reds</b>hift <b>feder</b>ated <b>quer</b>ies.

#### Amazon DynamoDB
**What it is.** <b>Serve</b>rless NoSQL <b>k</b>ey/<b>val</b>ue <b>data</b>base <b>wi</b>th <b>sin</b>gle-<b>dig</b>it-<b>millis</b>econd <b>spe</b>ed <b>a</b>t <b>a</b>ny <b>sca</b>le. <b>Desi</b>gned <b>aro</b>und <b>kno</b>wn <b>acc</b>ess <b>patt</b>erns (<b>y</b>ou <b>des</b>ign <b>ke</b>ys <b>fr</b>om <b>yo</b>ur <b>quer</b>ies), <b>n</b>ot <b>a</b>d-<b>h</b>oc <b>quer</b>ies.

**Example.** <b>Fet</b>ch <b>ca</b>rt `user#42`, <b>o</b>r <b>t</b>he <b>lat</b>est 10 <b>ord</b>ers <b>f</b>or <b>a</b> <b>cust</b>omer <b>usi</b>ng <b>a</b> <b>so</b>rt <b>k</b>ey.

**In AWS.** DynamoDB <b>Stre</b>ams/KDS <b>f</b>or CDC, TTL, PITR, <b>glo</b>bal <b>tab</b>les, DAX <b>cach</b>ing, <b>exp</b>ort <b>t</b>o S3, <b>throt</b>tling <b>a</b>nd <b>h</b>ot-<b>k</b>ey <b>quest</b>ions.

#### Amazon OpenSearch Service
**What it is.** <b>Sea</b>rch <b>a</b>nd <b>l</b>og-<b>analy</b>tics <b>eng</b>ine (<b>op</b>en-<b>sou</b>rce <b>fo</b>rk <b>o</b>f <b>Elastic</b>search): <b>a</b>n <b>inve</b>rted <b>ind</b>ex <b>mak</b>es <b>fu</b>ll-<b>te</b>xt <b>sea</b>rch <b>a</b>nd <b>l</b>og <b>dashb</b>oards <b>fa</b>st, <b>a</b>nd <b>a</b> <b>k</b>-NN <b>eng</b>ine <b>ad</b>ds <b>vec</b>tor <b>sea</b>rch.

**Example.** <b>Sea</b>rch <b>err</b>or <b>mess</b>ages <b>acr</b>oss <b>mill</b>ions <b>o</b>f <b>l</b>og <b>lin</b>es; <b>hyb</b>rid <b>keyw</b>ord + <b>vec</b>tor <b>sea</b>rch <b>f</b>or <b>docum</b>ents.

**In AWS.** <b>Fire</b>hose <b>a</b>nd CloudWatch <b>subscr</b>iption <b>destin</b>ation; <b>l</b>og <b>analy</b>tics; <b>vec</b>tor <b>sto</b>re <b>f</b>or <b>Bedr</b>ock <b>Knowl</b>edge <b>Bas</b>es.

#### Amazon Neptune
**What it is.** <b>Gra</b>ph <b>data</b>base <b>f</b>or <b>hig</b>hly <b>conne</b>cted <b>da</b>ta (<b>soc</b>ial <b>netw</b>orks, <b>fra</b>ud <b>rin</b>gs): <b>y</b>ou <b>sto</b>re <b>nod</b>es <b>a</b>nd <b>relatio</b>nships <b>a</b>nd <b>que</b>ry <b>b</b>y <b>walk</b>ing <b>connec</b>tions.

**Example.** "<b>Whi</b>ch <b>acco</b>unts <b>sha</b>re <b>a</b> <b>pho</b>ne <b>num</b>ber <b>wi</b>th <b>a</b> <b>kno</b>wn <b>fraud</b>ster?"

**In AWS.** <b>Recomme</b>ndation, <b>fra</b>ud <b>a</b>nd <b>line</b>age-<b>gra</b>ph <b>scena</b>rios (<b>Grem</b>lin, openCypher, SPARQL).

#### Amazon MemoryDB and ElastiCache
**What it is.** <b>I</b>n-<b>mem</b>ory <b>Red</b>is/<b>Val</b>key-<b>compa</b>tible <b>sto</b>res. **ElastiCache** <b>i</b>s <b>a</b> <b>cac</b>he (<b>da</b>ta <b>c</b>an <b>b</b>e <b>rebu</b>ilt); **MemoryDB** <b>i</b>s <b>dura</b>ble <b>eno</b>ugh <b>t</b>o <b>b</b>e <b>a</b> <b>prim</b>ary <b>data</b>base <b>beca</b>use <b>i</b>t <b>lo</b>gs <b>wri</b>tes <b>acr</b>oss <b>Availa</b>bility <b>Zon</b>es.

**Example.** ElastiCache <b>i</b>n <b>fro</b>nt <b>o</b>f <b>a</b> <b>sl</b>ow <b>que</b>ry; MemoryDB <b>a</b>s <b>t</b>he <b>prim</b>ary <b>sto</b>re <b>f</b>or <b>a</b> <b>leader</b>board <b>th</b>at <b>mu</b>st <b>nev</b>er <b>lo</b>se <b>da</b>ta.

**In AWS.** "<b>Micros</b>econd <b>late</b>ncy" <b>a</b>nd "<b>dura</b>ble <b>i</b>n-<b>mem</b>ory <b>prim</b>ary <b>data</b>base" <b>quest</b>ions (MemoryDB), <b>vec</b>tor <b>sea</b>rch <b>i</b>n <b>mem</b>ory.

### Moving data in (ingestion)

#### Amazon Kinesis Data Streams
**What it is.** AWS's <b>strea</b>ming <b>serv</b>ice, <b>li</b>ke <b>Kaf</b>ka: <b>produ</b>cers <b>wri</b>te <b>reco</b>rds <b>in</b>to <b>sha</b>rds, <b>ma</b>ny <b>consu</b>mers <b>re</b>ad <b>th</b>em, <b>a</b>nd <b>da</b>ta <b>i</b>s <b>ke</b>pt (24 <b>h</b> <b>t</b>o 365 <b>da</b>ys) <b>f</b>or <b>rep</b>lay.

**Example.** 50,000 IoT <b>devi</b>ces <b>se</b>nd <b>read</b>ings; <b>o</b>ne <b>Lam</b>bda <b>rai</b>ses <b>ale</b>rts, <b>anot</b>her <b>loa</b>ds S3.

**In AWS.** <b>Sha</b>rd <b>lim</b>its (1 MB/<b>s</b> <b>i</b>n, 2 MB/<b>s</b> <b>o</b>ut), <b>enha</b>nced <b>f</b>an-<b>o</b>ut, <b>Lam</b>bda <b>eve</b>nt <b>sou</b>rce <b>mapp</b>ing, <b>Fire</b>hose <b>o</b>r <b>Fli</b>nk <b>a</b>s <b>consu</b>mers, <b>o</b>n-<b>dem</b>and <b>mo</b>de.

#### Amazon Data Firehose
**What it is.** <b>T</b>he <b>easi</b>est <b>w</b>ay <b>t</b>o *<b>deli</b>ver* <b>strea</b>ming <b>da</b>ta: <b>i</b>t <b>buff</b>ers <b>reco</b>rds <b>a</b>nd <b>wri</b>tes <b>th</b>em <b>t</b>o S3, <b>Reds</b>hift, OpenSearch, <b>Spl</b>unk <b>a</b>nd <b>oth</b>ers, <b>wi</b>th <b>n</b>o <b>co</b>de. <b>C</b>an <b>conv</b>ert JSON <b>t</b>o <b>Parq</b>uet <b>o</b>n <b>t</b>he <b>w</b>ay. (<b>Form</b>erly "<b>Kine</b>sis <b>Da</b>ta <b>Fire</b>hose".)

**Example.** <b>A</b>pp <b>lo</b>gs → <b>Fire</b>hose → S3 <b>a</b>s <b>partit</b>ioned <b>Parq</b>uet <b>eve</b>ry 60 <b>seco</b>nds.

**In AWS.** "<b>Ne</b>ar <b>re</b>al <b>ti</b>me + <b>n</b>o <b>co</b>de + <b>lea</b>st <b>o</b>ps" <b>answ</b>ers; <b>n</b>o <b>rep</b>lay; <b>o</b>ne <b>destin</b>ation <b>p</b>er <b>str</b>eam.

#### Amazon MSK
**What it is.** <b>Mana</b>ged <b>Apa</b>che <b>Kaf</b>ka: AWS <b>ru</b>ns <b>t</b>he <b>brok</b>ers; <b>y</b>ou <b>ke</b>ep <b>usi</b>ng <b>Kaf</b>ka APIs <b>a</b>nd <b>too</b>ls. <b>Cho</b>ose <b>i</b>t <b>wh</b>en <b>t</b>he <b>te</b>am <b>alre</b>ady <b>us</b>es <b>Kaf</b>ka.

**Example.** <b>Migra</b>ting <b>a</b>n <b>o</b>n-<b>prem</b>ises <b>Kaf</b>ka <b>clus</b>ter <b>with</b>out <b>rewri</b>ting <b>produ</b>cers.

**In AWS.** MSK <b>provis</b>ioned, MSK <b>Serve</b>rless, MSK <b>Conn</b>ect, MSK <b>Repli</b>cator.

#### Managed Service for Apache Flink
**What it is.** <b>Ru</b>ns <b>Fli</b>nk <b>f</b>or <b>re</b>al-<b>ti</b>me <b>str</b>eam <b>proce</b>ssing (<b>wind</b>owed <b>aggreg</b>ations, <b>joi</b>ns, <b>patt</b>ern <b>detec</b>tion) <b>wi</b>th <b>mana</b>ged <b>sta</b>te <b>a</b>nd <b>checkp</b>oints. (<b>Form</b>erly "<b>Kine</b>sis <b>Da</b>ta <b>Analy</b>tics".)

**Example.** <b>Comp</b>ute <b>p</b>er-<b>min</b>ute <b>err</b>or <b>rat</b>es <b>fr</b>om <b>a</b> <b>str</b>eam <b>a</b>nd <b>wri</b>te <b>th</b>em <b>t</b>o OpenSearch.

**In AWS.** "<b>Stat</b>eful <b>str</b>eam <b>proce</b>ssing" <b>ans</b>wer; <b>rea</b>ds KDS/MSK.

#### AWS DMS
**What it is.** <b>Data</b>base <b>Migra</b>tion <b>Serv</b>ice: <b>cop</b>ies <b>datab</b>ases <b>t</b>o AWS (<b>o</b>ne-<b>ti</b>me **full load**) <b>a</b>nd <b>kee</b>ps <b>copy</b>ing <b>chan</b>ges (**CDC**) <b>b</b>y <b>read</b>ing <b>t</b>he <b>sou</b>rce's <b>transa</b>ction <b>l</b>og.

**Example.** <b>Repli</b>cate <b>a</b>n <b>o</b>n-<b>prem</b>ises <b>Ora</b>cle <b>data</b>base <b>t</b>o <b>Aur</b>ora, <b>o</b>r <b>t</b>o S3 <b>a</b>s <b>Parq</b>uet.

**In AWS.** <b>Replic</b>ation <b>inst</b>ance/DMS <b>Serve</b>rless, <b>endpo</b>ints, <b>tas</b>ks; <b>heterog</b>eneous <b>migra</b>tions <b>u</b>se DMS <b>Sch</b>ema <b>Conve</b>rsion <b>fir</b>st.

#### Zero-ETL integrations
**What it is.** AWS-<b>mana</b>ged <b>autom</b>atic <b>replic</b>ation <b>fr</b>om <b>Aur</b>ora/RDS/DynamoDB <b>in</b>to <b>Reds</b>hift, <b>wi</b>th <b>n</b>o <b>pipe</b>line <b>t</b>o <b>bui</b>ld <b>o</b>r <b>main</b>tain.

**Example.** <b>Ord</b>ers <b>writ</b>ten <b>t</b>o <b>Aur</b>ora MySQL <b>a</b>re <b>query</b>able <b>i</b>n <b>Reds</b>hift <b>wit</b>hin <b>seco</b>nds, <b>with</b>out <b>a</b> <b>Gl</b>ue <b>j</b>ob.

**In AWS.** "<b>Operat</b>ional DB <b>t</b>o <b>wareh</b>ouse <b>wi</b>th <b>lea</b>st <b>eff</b>ort" <b>ans</b>wer.

#### AWS DataSync
**What it is.** <b>A</b> <b>mana</b>ged <b>serv</b>ice <b>th</b>at <b>mov</b>es <b>lar</b>ge <b>amou</b>nts <b>o</b>f <b>fil</b>es <b>fr</b>om <b>o</b>n-<b>prem</b>ises <b>fi</b>le <b>serv</b>ers (NFS/SMB/HDFS) <b>t</b>o S3/EFS <b>onl</b>ine, <b>wi</b>th <b>a</b>n <b>age</b>nt, <b>sched</b>uling, <b>bandw</b>idth <b>cont</b>rol <b>a</b>nd <b>integ</b>rity <b>che</b>cks.

**Example.** <b>Nigh</b>tly <b>co</b>py <b>o</b>f <b>a</b> 20 TB NAS <b>sha</b>re <b>t</b>o S3.

**In AWS.** <b>Fi</b>le <b>migra</b>tion <b>a</b>nd <b>recur</b>ring <b>tran</b>sfer <b>scena</b>rios.

#### AWS Transfer Family
**What it is.** <b>Mana</b>ged SFTP/FTPS/FTP/AS2 <b>serv</b>ers <b>th</b>at <b>sa</b>ve <b>uplo</b>ads <b>stra</b>ight <b>in</b>to S3 <b>o</b>r EFS, <b>s</b>o <b>part</b>ners <b>ke</b>ep <b>the</b>ir <b>exis</b>ting <b>fi</b>le-<b>tran</b>sfer <b>too</b>ls.

**Example.** <b>A</b> <b>supp</b>lier <b>uplo</b>ads <b>dai</b>ly CSVs <b>ov</b>er SFTP <b>a</b>nd <b>th</b>ey <b>la</b>nd <b>i</b>n <b>yo</b>ur <b>buc</b>ket.

**In AWS.** "<b>Part</b>ners <b>pu</b>sh <b>fil</b>es <b>v</b>ia SFTP, <b>n</b>o <b>serv</b>ers" <b>ans</b>wer.

#### Amazon AppFlow
**What it is.** <b>N</b>o-<b>co</b>de <b>trans</b>fers <b>fr</b>om SaaS <b>ap</b>ps (<b>Sales</b>force, <b>Zend</b>esk, ServiceNow…) <b>in</b>to S3/<b>Reds</b>hift, <b>wi</b>th <b>fie</b>ld <b>mapp</b>ing, <b>filte</b>ring <b>a</b>nd <b>mask</b>ing.

**Example.** <b>Co</b>py <b>Sales</b>force <b>opportu</b>nities <b>t</b>o S3 <b>eve</b>ry <b>ho</b>ur.

**In AWS.** "SaaS <b>sou</b>rce, <b>n</b>o <b>co</b>de" <b>ans</b>wer.

#### AWS Snow Family
**What it is.** <b>Phys</b>ical <b>devi</b>ces AWS <b>shi</b>ps <b>t</b>o <b>y</b>ou; <b>y</b>ou <b>lo</b>ad <b>petab</b>ytes <b>on</b>to <b>th</b>em <b>a</b>nd <b>sh</b>ip <b>th</b>em <b>ba</b>ck. <b>Us</b>ed <b>wh</b>en <b>t</b>he <b>netw</b>ork <b>i</b>s <b>t</b>oo <b>sl</b>ow <b>o</b>r <b>t</b>oo <b>cos</b>tly.

**Example.** 500 TB <b>fr</b>om <b>a</b> <b>da</b>ta <b>cen</b>tre <b>wi</b>th <b>a</b> <b>sl</b>ow <b>li</b>nk.

**In AWS.** <b>Offl</b>ine <b>bu</b>lk <b>tran</b>sfer <b>scena</b>rios.

#### AWS Data Exchange
**What it is.** <b>A</b> <b>market</b>place <b>f</b>or <b>buy</b>ing/<b>subscr</b>ibing <b>t</b>o <b>thi</b>rd-<b>par</b>ty <b>data</b>sets <b>th</b>at <b>arr</b>ive <b>dire</b>ctly <b>i</b>n S3 <b>o</b>r <b>Reds</b>hift.

**Example.** <b>Subsc</b>ribe <b>t</b>o <b>a</b> <b>weat</b>her <b>o</b>r <b>mar</b>ket-<b>da</b>ta <b>fe</b>ed.

**In AWS.** <b>Thi</b>rd-<b>par</b>ty <b>a</b>nd <b>lice</b>nsed <b>da</b>ta <b>scena</b>rios; <b>al</b>so <b>a</b> <b>Reds</b>hift <b>da</b>ta-<b>shar</b>ing <b>chan</b>nel.

### Processing and querying

#### AWS Glue
**What it is.** <b>Serve</b>rless <b>da</b>ta <b>integr</b>ation: **Glue jobs** <b>r</b>un <b>Spa</b>rk/<b>Pyt</b>hon ETL <b>with</b>out <b>serv</b>ers; <b>t</b>he **Glue Data Catalog** <b>sto</b>res <b>tab</b>le <b>defini</b>tions; **crawlers** <b>sc</b>an S3 <b>a</b>nd <b>cre</b>ate <b>tho</b>se <b>defini</b>tions <b>automat</b>ically; **job bookmarks** <b>reme</b>mber <b>wh</b>at's <b>alre</b>ady <b>proce</b>ssed.

**Example.** <b>A</b> <b>nigh</b>tly <b>j</b>ob <b>rea</b>ds <b>r</b>aw CSVs, <b>wri</b>tes <b>partit</b>ioned <b>Parq</b>uet <b>a</b>nd <b>regis</b>ters <b>t</b>he <b>tab</b>le.

**In AWS.** <b>T</b>he <b>defa</b>ult ETL <b>ans</b>wer; <b>Fl</b>ex, <b>wor</b>ker <b>typ</b>es, <b>push</b>down <b>predi</b>cates, <b>Pyt</b>hon <b>she</b>ll, <b>strea</b>ming ETL.

#### AWS Glue DataBrew
**What it is.** <b>A</b> <b>vis</b>ual, <b>n</b>o-<b>co</b>de <b>to</b>ol <b>f</b>or <b>clea</b>ning <b>a</b>nd <b>prepa</b>ring <b>da</b>ta (<b>f</b>ix <b>form</b>ats, <b>rem</b>ove <b>dupli</b>cates, <b>ma</b>sk PII) <b>wi</b>th 250+ <b>rea</b>dy-<b>ma</b>de <b>trans</b>forms, <b>sav</b>ed <b>a</b>s <b>reus</b>able <b>reci</b>pes.

**Example.** <b>A</b>n <b>anal</b>yst <b>standa</b>rdises <b>pho</b>ne <b>numb</b>ers <b>a</b>nd <b>remo</b>ves <b>dupli</b>cates <b>b</b>y <b>clic</b>king.

**In AWS.** "<b>N</b>o-<b>co</b>de <b>da</b>ta <b>pr</b>ep" <b>ans</b>wer; <b>prof</b>ile <b>jo</b>bs <b>a</b>nd <b>da</b>ta <b>qual</b>ity <b>rule</b>sets.

#### AWS Glue Data Quality
**What it is.** <b>Da</b>ta-<b>qual</b>ity <b>rul</b>es (<b>writ</b>ten <b>i</b>n DQDL) <b>th</b>at <b>r</b>un <b>ins</b>ide <b>Gl</b>ue <b>jo</b>bs <b>o</b>r <b>agai</b>nst <b>cata</b>log <b>tab</b>les <b>a</b>nd <b>prod</b>uce <b>a</b> <b>sco</b>re, <b>wi</b>th <b>opti</b>ons <b>t</b>o <b>fa</b>il <b>o</b>r <b>quara</b>ntine <b>b</b>ad <b>reco</b>rds.

**Example.** `IsComplete "customer_id"`, `ColumnValues "age" between 0 and 120`.

**In AWS.** <b>Eval</b>uate <b>Da</b>ta <b>Qual</b>ity <b>trans</b>form, CloudWatch/EventBridge <b>resu</b>lts, <b>anom</b>aly <b>detec</b>tion.

#### Amazon EMR
**What it is.** <b>Mana</b>ged <b>b</b>ig-<b>da</b>ta <b>clus</b>ters <b>runn</b>ing <b>Spa</b>rk, <b>Had</b>oop, <b>Hi</b>ve, <b>Pre</b>sto, HBase, <b>Fli</b>nk… <b>Mo</b>re <b>cont</b>rol <b>a</b>nd <b>tun</b>ing <b>th</b>an <b>Gl</b>ue; <b>chea</b>pest <b>a</b>t <b>ve</b>ry <b>lar</b>ge <b>sca</b>le (<b>espec</b>ially <b>wi</b>th **Spot** <b>insta</b>nces, <b>disco</b>unted <b>spa</b>re <b>capa</b>city <b>th</b>at <b>c</b>an <b>b</b>e <b>tak</b>en <b>ba</b>ck).

**Example.** <b>A</b> 4-<b>ho</b>ur <b>Spa</b>rk <b>j</b>ob <b>o</b>n 100 <b>nod</b>es <b>wi</b>th <b>ta</b>sk <b>nod</b>es <b>o</b>n <b>Sp</b>ot.

**In AWS.** <b>Prim</b>ary/<b>co</b>re/<b>ta</b>sk <b>nod</b>es, EMRFS, <b>mana</b>ged <b>scal</b>ing, EMR <b>Serve</b>rless, EMR <b>o</b>n EKS.

#### Amazon Athena
**What it is.** <b>Serve</b>rless SQL <b>dire</b>ctly <b>o</b>n <b>fil</b>es <b>i</b>n S3. <b>N</b>o <b>serv</b>ers <b>o</b>r <b>load</b>ing; <b>y</b>ou <b>p</b>ay <b>p</b>er <b>da</b>ta <b>scan</b>ned. <b>Th</b>is <b>i</b>s <b>w</b>hy <b>Parq</b>uet <b>a</b>nd <b>partit</b>ioning <b>sa</b>ve <b>mon</b>ey.

**Example.** `SELECT count(*) FROM logs WHERE dt = '2026-11-19'` <b>ov</b>er <b>a</b> <b>partit</b>ioned <b>tab</b>le.

**In AWS.** <b>Workg</b>roups, CTAS, <b>feder</b>ated <b>que</b>ry, <b>parti</b>tion <b>proje</b>ction, <b>Iceb</b>erg, <b>Ath</b>ena <b>f</b>or <b>Apa</b>che <b>Spa</b>rk.

#### AWS Lambda
**What it is.** <b>Ru</b>ns <b>sma</b>ll <b>pie</b>ces <b>o</b>f <b>co</b>de <b>i</b>n <b>resp</b>onse <b>t</b>o <b>eve</b>nts (<b>a</b> <b>fi</b>le <b>arri</b>ves, <b>a</b>n API <b>i</b>s <b>cal</b>led), <b>u</b>p <b>t</b>o 15 <b>minu</b>tes, <b>n</b>o <b>serv</b>ers. <b>P</b>ay <b>p</b>er <b>r</b>un.

**Example.** <b>Wh</b>en <b>a</b> <b>fi</b>le <b>lan</b>ds <b>i</b>n S3, <b>vali</b>date <b>i</b>t <b>a</b>nd <b>sta</b>rt <b>a</b> <b>Gl</b>ue <b>j</b>ob.

**In AWS.** <b>Eve</b>nt <b>sou</b>rce <b>mapp</b>ings <b>f</b>or <b>Kine</b>sis/SQS/DynamoDB <b>Stre</b>ams, <b>Fire</b>hose <b>trans</b>forms, <b>concur</b>rency <b>sett</b>ings, VPC <b>a</b>nd EFS <b>acc</b>ess.

#### Amazon ECS, EKS and Fargate
**What it is.** <b>Wa</b>ys <b>t</b>o <b>r</b>un <b>conta</b>iners: **ECS** <b>i</b>s AWS's <b>o</b>wn <b>conta</b>iner <b>serv</b>ice, **EKS** <b>i</b>s <b>mana</b>ged <b>Kuber</b>netes, <b>a</b>nd **Fargate** <b>ru</b>ns <b>conta</b>iners <b>f</b>or <b>eit</b>her <b>with</b>out <b>mana</b>ging <b>serv</b>ers.

**Example.** <b>A</b> <b>contain</b>erised ETL <b>st</b>ep <b>th</b>at <b>tak</b>es 2 <b>hou</b>rs (<b>t</b>oo <b>lo</b>ng <b>f</b>or <b>Lam</b>bda).

**In AWS.** <b>Lo</b>ng-<b>runn</b>ing <b>o</b>r <b>cus</b>tom-<b>runt</b>ime <b>proce</b>ssing; <b>Farg</b>ate <b>Sp</b>ot; EMR <b>o</b>n EKS.

#### AWS Batch
**What it is.** <b>Ru</b>ns <b>lar</b>ge <b>numb</b>ers <b>o</b>f <b>bat</b>ch <b>compu</b>ting <b>jo</b>bs (<b>conta</b>iners) <b>a</b>nd <b>mana</b>ges <b>t</b>he <b>comp</b>ute <b>f</b>or <b>y</b>ou: <b>que</b>ues, <b>depend</b>encies, <b>Sp</b>ot <b>capa</b>city.

**Example.** 10,000 <b>indepe</b>ndent <b>ima</b>ge-<b>proce</b>ssing <b>jo</b>bs <b>overn</b>ight.

**In AWS.** "<b>Ma</b>ny <b>indepe</b>ndent <b>bat</b>ch <b>jo</b>bs" <b>ans</b>wer.

### Orchestration and events

#### AWS Step Functions
**What it is.** <b>Serve</b>rless <b>workf</b>lows <b>dra</b>wn <b>a</b>s **state machines**: <b>r</b>un <b>Gl</b>ue → <b>Lam</b>bda → <b>Ath</b>ena <b>i</b>n <b>ord</b>er, <b>wi</b>th <b>retr</b>ies, <b>err</b>or <b>hand</b>ling, <b>para</b>llel <b>bran</b>ches <b>a</b>nd <b>wai</b>ts.

**Example.** <b>Sta</b>rt <b>a</b> <b>Gl</b>ue <b>j</b>ob, <b>wa</b>it <b>f</b>or <b>i</b>t, <b>r</b>un <b>a</b> <b>qual</b>ity <b>che</b>ck, <b>th</b>en <b>publ</b>ish <b>t</b>o SNS <b>o</b>n <b>fail</b>ure.

**In AWS.** `.sync` <b>integr</b>ations, <b>Stan</b>dard <b>v</b>s <b>Expr</b>ess, <b>Distri</b>buted <b>M</b>ap, <b>Ret</b>ry/<b>Cat</b>ch.

#### Amazon MWAA
**What it is.** <b>Mana</b>ged <b>Workf</b>lows <b>f</b>or <b>Apa</b>che <b>Airf</b>low: AWS <b>ru</b>ns <b>Airf</b>low <b>f</b>or <b>y</b>ou; <b>y</b>ou <b>upl</b>oad DAG <b>fil</b>es <b>t</b>o S3.

**Example.** <b>A</b> <b>te</b>am <b>migr</b>ates <b>i</b>ts <b>exis</b>ting <b>Airf</b>low DAGs <b>with</b>out <b>rewri</b>ting <b>th</b>em.

**In AWS.** "<b>Exis</b>ting <b>Airf</b>low" <b>ans</b>wer; <b>p</b>er-<b>compo</b>nent CloudWatch <b>lo</b>gs.

#### Amazon EventBridge
**What it is.** <b>A</b>n <b>eve</b>nt <b>b</b>us: <b>rou</b>tes <b>eve</b>nts ("<b>Gl</b>ue <b>j</b>ob <b>fai</b>led," "<b>fi</b>le <b>uplo</b>aded") <b>t</b>o <b>targ</b>ets (<b>Lam</b>bda, <b>St</b>ep <b>Funct</b>ions, SNS) <b>bas</b>ed <b>o</b>n <b>rul</b>es. **EventBridge Scheduler** <b>ru</b>ns <b>thi</b>ngs <b>o</b>n <b>a</b> <b>sche</b>dule (<b>cr</b>on).

**Example.** <b>A</b> <b>ru</b>le <b>o</b>n "<b>Gl</b>ue <b>J</b>ob <b>Sta</b>te <b>Cha</b>nge = FAILED" <b>noti</b>fies <b>a</b>n SNS <b>top</b>ic.

**In AWS.** <b>Eve</b>nt <b>trig</b>gers, <b>sched</b>ules, <b>arch</b>ive/<b>rep</b>lay, S3 <b>eve</b>nts <b>wi</b>th <b>ri</b>ch <b>filte</b>ring.

#### Amazon SNS
**What it is.** <b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice: **push** <b>a</b> <b>mess</b>age <b>t</b>o <b>ma</b>ny <b>subscr</b>ibers <b>a</b>t <b>on</b>ce (<b>ema</b>il, SMS, <b>Lam</b>bda, SQS). <b>Li</b>ke <b>a</b> <b>loudsp</b>eaker. <b>Us</b>ed <b>f</b>or <b>ale</b>rts <b>a</b>nd <b>f</b>an-<b>o</b>ut.

**Example.** <b>Pipe</b>line <b>fail</b>ure → SNS <b>top</b>ic → <b>o</b>n-<b>ca</b>ll <b>ema</b>il <b>a</b>nd <b>ch</b>at.

**In AWS.** <b>Ale</b>rts <b>fr</b>om CloudWatch/EventBridge/<b>St</b>ep <b>Funct</b>ions; SNS → SQS <b>f</b>an-<b>o</b>ut.

#### Amazon SQS
**What it is.** <b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice: <b>a</b> **queue** <b>th</b>at <b>hol</b>ds <b>mess</b>ages <b>unt</b>il <b>a</b> <b>wor</b>ker <b>pul</b>ls <b>a</b>nd <b>proce</b>sses <b>th</b>em, <b>li</b>ke <b>a</b> <b>mail</b>box. <b>Decou</b>ples <b>fa</b>st <b>produ</b>cers <b>fr</b>om <b>slo</b>wer <b>consu</b>mers. <b>A</b> **dead-letter queue (DLQ)** <b>catc</b>hes <b>mess</b>ages <b>th</b>at <b>ke</b>ep <b>fail</b>ing.

**Example.** <b>Buf</b>fer API <b>requ</b>ests <b>s</b>o <b>a</b> <b>data</b>base <b>i</b>s <b>n</b>ot <b>overwh</b>elmed.

**In AWS.** <b>Throt</b>tling <b>rel</b>ief, DLQs, <b>Lam</b>bda <b>sour</b>ces, S3 <b>eve</b>nt-<b>mo</b>de <b>craw</b>lers.

### Analytics, BI and AI

#### Amazon QuickSight
**What it is.** AWS's BI (<b>busi</b>ness <b>intell</b>igence) <b>dashb</b>oard <b>to</b>ol. **SPICE** <b>i</b>s <b>i</b>ts <b>i</b>n-<b>mem</b>ory <b>eng</b>ine <b>f</b>or <b>fa</b>st <b>dashb</b>oards, <b>refre</b>shed <b>o</b>n <b>a</b> <b>sche</b>dule.

**Example.** <b>A</b> <b>sal</b>es <b>dashb</b>oard <b>read</b>ing <b>Ath</b>ena <b>da</b>ta <b>cac</b>hed <b>i</b>n SPICE.

**In AWS.** <b>R</b>ow-<b>lev</b>el <b>secu</b>rity, <b>embe</b>dded <b>dashb</b>oards, <b>dir</b>ect <b>que</b>ry <b>v</b>s SPICE, <b>Ama</b>zon <b>Q</b> <b>i</b>n QuickSight.

#### Amazon SageMaker Unified Studio and SageMaker Catalog
**What it is.** <b>O</b>ne <b>works</b>pace <b>f</b>or <b>da</b>ta <b>a</b>nd AI <b>wo</b>rk (SQL, <b>noteb</b>ooks, ETL, <b>mod</b>els). **SageMaker Catalog** <b>i</b>s <b>whe</b>re <b>peo</b>ple <b>sea</b>rch <b>f</b>or <b>data</b>sets, <b>requ</b>est <b>acc</b>ess <b>a</b>nd <b>s</b>ee <b>line</b>age (<b>bui</b>lt <b>o</b>n <b>Ama</b>zon DataZone).

**Example.** <b>A</b>n <b>anal</b>yst <b>fin</b>ds <b>a</b> <b>tab</b>le, <b>requ</b>ests <b>acc</b>ess <b>f</b>or <b>the</b>ir <b>proj</b>ect, <b>a</b>nd <b>t</b>he <b>own</b>er <b>appr</b>oves.

**In AWS.** <b>Doma</b>ins, <b>dom</b>ain <b>uni</b>ts, <b>proj</b>ects, <b>subscr</b>iption <b>work</b>flow, <b>busi</b>ness <b>glos</b>sary.

#### Amazon Bedrock
**What it is.** <b>Acc</b>ess <b>t</b>o <b>gener</b>ative-AI <b>mod</b>els (LLMs) <b>thro</b>ugh <b>a</b>n API; <b>y</b>ou <b>se</b>nd <b>a</b> <b>pro</b>mpt <b>a</b>nd <b>g</b>et <b>te</b>xt <b>ba</b>ck <b>with</b>out <b>host</b>ing <b>a</b> <b>mod</b>el. **Knowledge Bases** <b>han</b>dle RAG; **batch inference** <b>ru</b>ns <b>a</b> <b>mod</b>el <b>ov</b>er <b>ma</b>ny <b>reco</b>rds <b>chea</b>ply.

**Example.** <b>Clas</b>sify 5 <b>mill</b>ion <b>supp</b>ort <b>tick</b>ets <b>wi</b>th <b>a</b> <b>mod</b>el <b>a</b>nd <b>sto</b>re <b>t</b>he <b>lab</b>els <b>i</b>n S3.

**In AWS.** LLM <b>integr</b>ation <b>i</b>n <b>pipel</b>ines (<b>Lam</b>bda, <b>Gl</b>ue, <b>St</b>ep <b>Funct</b>ions, <b>Reds</b>hift ML), <b>vectori</b>zation <b>a</b>nd <b>Knowl</b>edge <b>Bas</b>es.

#### Amazon Comprehend
**What it is.** <b>Rea</b>dy-<b>ma</b>de <b>lang</b>uage AI: <b>senti</b>ment, <b>enti</b>ties, PII <b>detec</b>tion, <b>lang</b>uage <b>detec</b>tion, <b>with</b>out <b>writ</b>ing <b>prom</b>pts.

**Example.** <b>Det</b>ect <b>a</b>nd <b>red</b>act <b>nam</b>es <b>a</b>nd <b>pho</b>ne <b>numb</b>ers <b>i</b>n <b>ca</b>ll <b>transc</b>ripts.

**In AWS.** "<b>Stan</b>dard NLP, <b>n</b>o <b>prom</b>pts" <b>a</b>nd PII-<b>i</b>n-<b>te</b>xt <b>answ</b>ers.

### Security and governance

#### AWS IAM
**What it is.** <b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement: <b>use</b>rs, **roles** <b>a</b>nd **policies** (JSON <b>docum</b>ents) <b>contro</b>lling <b>w</b>ho <b>c</b>an <b>d</b>o <b>wh</b>at <b>o</b>n <b>whi</b>ch <b>reso</b>urce. **IAM Identity Center** <b>giv</b>es <b>peo</b>ple <b>sin</b>gle <b>si</b>gn-<b>o</b>n.

**Example.** <b>A</b> <b>Gl</b>ue <b>j</b>ob <b>ro</b>le <b>allo</b>wed <b>t</b>o <b>re</b>ad `s3://lake/raw/*` <b>a</b>nd <b>wri</b>te `s3://lake/curated/*`.

**In AWS.** <b>Execu</b>tion/<b>serv</b>ice <b>rol</b>es, `iam:PassRole`, <b>lea</b>st <b>privi</b>lege, SCPs, ABAC, <b>Acc</b>ess <b>Anal</b>yzer.

#### AWS Lake Formation
**What it is.** <b>Cent</b>ral <b>permis</b>sions <b>f</b>or <b>a</b> <b>da</b>ta <b>la</b>ke: <b>gra</b>nt <b>acc</b>ess <b>t</b>o <b>datab</b>ases, <b>tab</b>les, <b>colu</b>mns <b>a</b>nd <b>ro</b>ws (<b>a</b>nd <b>v</b>ia **LF-tags**) <b>on</b>ce, <b>a</b>nd <b>Ath</b>ena, <b>Reds</b>hift <b>Spec</b>trum, EMR <b>a</b>nd <b>Gl</b>ue <b>a</b>ll <b>enfo</b>rce <b>i</b>t.

**Example.** <b>Anal</b>ysts <b>m</b>ay `SELECT` <b>t</b>he <b>ord</b>ers <b>tab</b>le <b>exc</b>ept <b>t</b>he `credit_card` <b>col</b>umn.

**In AWS.** <b>Da</b>ta <b>filt</b>ers, LF-TBAC, <b>cro</b>ss-<b>acco</b>unt <b>shar</b>ing <b>thro</b>ugh RAM.

#### AWS KMS
**What it is.** <b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice: <b>crea</b>tes <b>a</b>nd <b>cont</b>rols <b>t</b>he <b>encry</b>ption <b>ke</b>ys <b>us</b>ed <b>b</b>y S3, <b>Reds</b>hift, <b>e</b>tc., <b>a</b>nd <b>lo</b>gs <b>eve</b>ry <b>k</b>ey <b>u</b>se.

**Example.** <b>A</b>n S3 <b>buc</b>ket <b>encry</b>pted <b>wi</b>th <b>a</b> <b>cust</b>omer <b>mana</b>ged <b>k</b>ey <b>th</b>at <b>on</b>ly <b>t</b>he <b>da</b>ta <b>te</b>am <b>m</b>ay <b>u</b>se.

**In AWS.** SSE-KMS, <b>k</b>ey <b>poli</b>cies, <b>cro</b>ss-<b>acco</b>unt <b>ke</b>ys, <b>Buc</b>ket <b>Ke</b>ys, <b>enve</b>lope <b>encry</b>ption.

#### AWS Secrets Manager
**What it is.** <b>Sto</b>res <b>passw</b>ords <b>a</b>nd API <b>ke</b>ys <b>secu</b>rely, <b>a</b>nd <b>c</b>an <b>rot</b>ate <b>th</b>em <b>automat</b>ically, <b>s</b>o <b>th</b>ey <b>nev</b>er <b>s</b>it <b>i</b>n <b>co</b>de.

**Example.** <b>A</b> <b>Gl</b>ue <b>conne</b>ction <b>fetc</b>hing <b>t</b>he <b>data</b>base <b>pass</b>word <b>a</b>t <b>r</b>un <b>ti</b>me.

**In AWS.** "<b>Rot</b>ate <b>automat</b>ically" <b>ans</b>wer; <b>cro</b>ss-<b>acco</b>unt <b>reso</b>urce <b>poli</b>cies.

#### Amazon Macie
**What it is.** <b>Sca</b>ns S3 <b>a</b>nd <b>fin</b>ds <b>sensi</b>tive <b>da</b>ta (PII, <b>cre</b>dit <b>car</b>ds, <b>creden</b>tials) <b>automat</b>ically <b>usi</b>ng <b>patt</b>ern <b>matc</b>hing <b>a</b>nd <b>mach</b>ine <b>lear</b>ning. <b>I</b>t <b>dete</b>cts; <b>i</b>t <b>do</b>es <b>n</b>ot <b>ma</b>sk.

**Example.** <b>A</b> <b>find</b>ing: "<b>cust</b>omer <b>ema</b>ils <b>i</b>n `s3://lake/logs/`".

**In AWS.** PII <b>disco</b>very, <b>find</b>ings <b>t</b>o EventBridge, <b>tagg</b>ing <b>wi</b>th <b>La</b>ke <b>Forma</b>tion.

#### AWS CloudTrail
**What it is.** <b>Lo</b>gs <b>eve</b>ry API <b>ca</b>ll <b>ma</b>de <b>i</b>n <b>yo</b>ur <b>acco</b>unt (<b>w</b>ho <b>d</b>id <b>wh</b>at, <b>wh</b>en, <b>fr</b>om <b>whe</b>re). <b>T</b>he <b>aud</b>it <b>tra</b>il. **CloudTrail Lake** <b>le</b>ts <b>y</b>ou <b>que</b>ry <b>tho</b>se <b>lo</b>gs <b>wi</b>th SQL.

**Example.** "<b>W</b>ho <b>dele</b>ted <b>th</b>is <b>tab</b>le <b>la</b>st <b>Tues</b>day?"

**In AWS.** <b>Manag</b>ement <b>v</b>s <b>da</b>ta <b>eve</b>nts, <b>tra</b>ils, <b>organi</b>zation <b>tra</b>ils, <b>integ</b>rity <b>valid</b>ation.

#### Amazon CloudWatch
**What it is.** <b>Monit</b>oring: **metrics** (<b>numb</b>ers <b>ov</b>er <b>ti</b>me), **alarms** (<b>ale</b>rt <b>wh</b>en <b>a</b> <b>met</b>ric <b>cros</b>ses <b>a</b> <b>li</b>ne) <b>a</b>nd **Logs** (<b>applic</b>ation/<b>serv</b>ice <b>lo</b>gs, <b>searc</b>hable <b>wi</b>th <b>Lo</b>gs <b>Insi</b>ghts).

**Example.** <b>Ala</b>rm <b>wh</b>en <b>Kine</b>sis `IteratorAgeMilliseconds` <b>sta</b>ys <b>hi</b>gh.

**In AWS.** <b>Met</b>ric <b>filt</b>ers, <b>subscr</b>iption <b>filt</b>ers, <b>Lo</b>gs <b>Insi</b>ghts, <b>ala</b>rms <b>t</b>o SNS.

#### AWS Config
**What it is.** <b>Reco</b>rds <b>h</b>ow <b>yo</b>ur <b>resou</b>rces <b>a</b>re <b>confi</b>gured <b>ov</b>er <b>ti</b>me <b>a</b>nd <b>che</b>cks <b>th</b>em <b>agai</b>nst <b>rul</b>es (<b>e</b>.<b>g</b>., "<b>a</b>ll <b>buck</b>ets <b>mu</b>st <b>b</b>e <b>encry</b>pted"), <b>keep</b>ing <b>a</b> <b>hist</b>ory <b>o</b>f <b>chan</b>ges.

**Example.** <b>S</b>ee <b>wh</b>en <b>a</b> <b>buc</b>ket <b>bec</b>ame <b>pub</b>lic <b>a</b>nd <b>whi</b>ch <b>ru</b>le <b>flag</b>ged <b>i</b>t.

**In AWS.** <b>Con</b>fig <b>rul</b>es, <b>confor</b>mance <b>pac</b>ks, <b>aggreg</b>ators, <b>remedi</b>ation.

#### Amazon VPC
**What it is.** <b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud: <b>yo</b>ur <b>o</b>wn <b>priv</b>ate <b>netw</b>ork <b>ins</b>ide AWS. **Security groups** <b>a</b>re <b>firew</b>alls <b>aro</b>und <b>resou</b>rces; **subnets** <b>div</b>ide <b>t</b>he <b>netw</b>ork; <b>a</b> **NAT gateway** <b>le</b>ts <b>priv</b>ate <b>resou</b>rces <b>rea</b>ch <b>t</b>he <b>inte</b>rnet; **VPC endpoints** <b>rea</b>ch AWS <b>serv</b>ices <b>with</b>out <b>t</b>he <b>inte</b>rnet.

**Example.** <b>A</b> <b>Gl</b>ue <b>j</b>ob <b>i</b>n <b>a</b> <b>priv</b>ate <b>sub</b>net <b>reac</b>hing RDS <b>a</b>nd S3 (<b>v</b>ia <b>a</b> <b>gate</b>way <b>endp</b>oint).

**In AWS.** <b>Se</b>lf-<b>refere</b>ncing <b>secu</b>rity <b>gro</b>ups <b>f</b>or <b>Gl</b>ue, NAT <b>Elas</b>tic IP <b>allowl</b>isting, <b>gate</b>way <b>v</b>s <b>inter</b>face <b>endpo</b>ints.

### Building and deploying

#### AWS CloudFormation, CDK and SAM
**What it is.** <b>Infrast</b>ructure <b>a</b>s <b>Co</b>de: <b>desc</b>ribe <b>yo</b>ur <b>resou</b>rces <b>i</b>n <b>fil</b>es, <b>a</b>nd AWS <b>crea</b>tes <b>th</b>em <b>t</b>he <b>sa</b>me <b>w</b>ay <b>eve</b>ry <b>ti</b>me. **CloudFormation** <b>us</b>es YAML/JSON <b>templ</b>ates; **CDK** <b>le</b>ts <b>y</b>ou <b>wri</b>te <b>th</b>em <b>i</b>n <b>Pyt</b>hon/TypeScript; **SAM** <b>i</b>s <b>a</b> <b>shor</b>tcut <b>f</b>or <b>serve</b>rless <b>ap</b>ps (<b>Lam</b>bda, <b>St</b>ep <b>Funct</b>ions).

**Example.** <b>O</b>ne <b>temp</b>late <b>crea</b>tes <b>t</b>he <b>buc</b>ket, <b>Gl</b>ue <b>j</b>ob, <b>sta</b>te <b>mach</b>ine <b>a</b>nd <b>rol</b>es <b>f</b>or <b>d</b>ev, <b>te</b>st <b>a</b>nd <b>pr</b>od.

**In AWS.** <b>Repea</b>table <b>deploy</b>ments, StackSets, `sam build/deploy/local invoke`, CI/CD <b>wi</b>th CodePipeline.
