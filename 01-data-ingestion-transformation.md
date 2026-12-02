# Domain 1: Data Ingestion and Transformation (34%)

> 🔰 <b>N</b>ew <b>t</b>o <b>da</b>ta? <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined: <b>eve</b>ry <b>serv</b>ice <b>i</b>s <b>expla</b>ined <b>fr</b>om <b>scra</b>tch <b>bef</b>ore <b>t</b>he <b>compa</b>rison <b>tab</b>les <b>a</b>nd <b>ex</b>am <b>tra</b>ps. <b>Lin</b>ks <b>t</b>o [<b>Da</b>ta <b>Bas</b>ics <b>f</b>or <b>Begin</b>ners](00-data-basics-for-beginners.md) <b>a</b>re <b>opti</b>onal <b>ext</b>ras, <b>a</b>nd <b>abbrevi</b>ations <b>a</b>re <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **The largest domain. Roughly 17 of the 50 scored questions.**
>
> <b>Th</b>is <b>dom</b>ain <b>tes</b>ts <b>h</b>ow <b>da</b>ta <b>ge</b>ts *<b>in</b>to* <b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices [AWS] (<b>strea</b>ming <b>a</b>nd <b>bat</b>ch), <b>h</b>ow <b>i</b>t <b>ge</b>ts *<b>resh</b>aped* ([<b>Gl</b>ue](00-data-basics-for-beginners.md#aws-glue), [<b>Elas</b>tic MapReduce [EMR]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>e</b>mr), [<b>Lam</b>bda](00-data-basics-for-beginners.md#aws-lambda), [<b>Reds</b>hift](00-data-basics-for-beginners.md#amazon-redshift), <b>conta</b>iners, <b>Lar</b>ge <b>Lang</b>uage <b>Mod</b>els [LLMs]), <b>h</b>ow <b>t</b>he <b>ste</b>ps <b>a</b>re *<b>orches</b>trated* ([<b>St</b>ep <b>Funct</b>ions](00-data-basics-for-beginners.md#aws-step-functions), [<b>Mana</b>ged <b>Workf</b>lows <b>f</b>or <b>Apa</b>che <b>Airf</b>low [MWAA]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>mw</b>aa), <b>Gl</b>ue <b>workf</b>lows, [EventBridge](00-data-basics-for-beginners.md#amazon-eventbridge)), <b>a</b>nd <b>t</b>he *<b>progra</b>mming <b>pract</b>ices* <b>beh</b>ind <b>i</b>t (<b>Lam</b>bda <b>tun</b>ing, <b>Infrast</b>ructure <b>a</b>s <b>Co</b>de [IaC], [<b>Serve</b>rless <b>Applic</b>ation <b>Mod</b>el [SAM]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>a</b>ws-<b>cloudfo</b>rmation-<b>c</b>dk-<b>a</b>nd-<b>s</b>am), <b>Conti</b>nuous <b>Integr</b>ation / <b>Conti</b>nuous <b>Deli</b>very [CI/CD], <b>distri</b>buted <b>compu</b>ting). <b>Mo</b>st <b>quest</b>ions <b>a</b>re "<b>pi</b>ck <b>t</b>he <b>rig</b>ht <b>serv</b>ice/<b>configu</b>ration <b>wi</b>th <b>t</b>he <b>lea</b>st <b>operat</b>ional <b>over</b>head."

## Table of contents

- [<b>Ex</b>am <b>tas</b>ks <b>a</b>nd <b>ski</b>lls](#exam-tasks-and-skills)
- [<b>Ta</b>sk 1.1: <b>Perf</b>orm <b>da</b>ta <b>inges</b>tion](#task-11-perform-data-ingestion)
- [<b>Ta</b>sk 1.2: <b>Trans</b>form <b>a</b>nd <b>proc</b>ess <b>da</b>ta](#task-12-transform-and-process-data)
- [<b>Ta</b>sk 1.3: <b>Orches</b>trate <b>da</b>ta <b>pipel</b>ines](#task-13-orchestrate-data-pipelines)
- [<b>Ta</b>sk 1.4: <b>App</b>ly <b>progra</b>mming <b>conc</b>epts](#task-14-apply-programming-concepts)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam tasks and skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial AWS <b>Certi</b>fied <b>Da</b>ta <b>Engi</b>neer – <b>Assoc</b>iate (DEA-C01) <b>ex</b>am <b>gui</b>de (v1.1). <b>Re</b>ad <b>t</b>he <b>exa</b>ct <b>word</b>ing <b>a</b>t https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01-domain1.html

### Task 1.1: Perform data ingestion
- **1.1.1** <b>Re</b>ad <b>fr</b>om <b>strea</b>ming <b>sour</b>ces ([<b>Kine</b>sis](00-data-basics-for-beginners.md#amazon-kinesis-data-streams), [<b>Mana</b>ged <b>Strea</b>ming <b>f</b>or <b>Apa</b>che <b>Kaf</b>ka [MSK]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>m</b>sk), [DynamoDB](00-data-basics-for-beginners.md#amazon-dynamodb) <b>Stre</b>ams, [<b>Data</b>base <b>Migra</b>tion <b>Serv</b>ice [DMS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>a</b>ws-<b>d</b>ms), <b>Gl</b>ue, <b>Reds</b>hift).
- **1.1.2** <b>Re</b>ad <b>fr</b>om <b>bat</b>ch <b>sour</b>ces ([<b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice [S3]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-s3), <b>Gl</b>ue, EMR, DMS, <b>Reds</b>hift, <b>Lam</b>bda, [AppFlow](00-data-basics-for-beginners.md#amazon-appflow)).
- **1.1.3** <b>Confi</b>gure <b>bat</b>ch <b>inges</b>tion <b>appropr</b>iately.
- **1.1.4** <b>Cons</b>ume <b>da</b>ta [<b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>faces [APIs]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>a</b>pi).
- **1.1.5** <b>S</b>et <b>u</b>p <b>sched</b>ulers (EventBridge, [<b>Airf</b>low](00-data-basics-for-beginners.md#apache-airflow), <b>ti</b>me-<b>bas</b>ed <b>sched</b>ules <b>f</b>or <b>jo</b>bs <b>a</b>nd <b>craw</b>lers).
- **1.1.6** <b>S</b>et <b>u</b>p <b>eve</b>nt <b>trig</b>gers (S3 <b>Eve</b>nt <b>Notific</b>ations, EventBridge).
- **1.1.7** <b>Inv</b>oke <b>Lam</b>bda <b>fr</b>om <b>Kine</b>sis.
- **1.1.8** <b>Cre</b>ate <b>Inte</b>rnet <b>Prot</b>ocol (IP) <b>allow</b>lists <b>s</b>o <b>connec</b>tions <b>t</b>o <b>da</b>ta <b>sour</b>ces <b>a</b>re <b>permi</b>tted.
- **1.1.9** <b>Han</b>dle <b>throt</b>tling <b>a</b>nd <b>ra</b>te <b>lim</b>its (DynamoDB, [<b>Relat</b>ional <b>Data</b>base <b>Serv</b>ice [RDS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>r</b>ds), <b>Kine</b>sis).
- **1.1.10** <b>Man</b>age <b>f</b>an-<b>i</b>n <b>a</b>nd <b>f</b>an-<b>o</b>ut <b>f</b>or <b>strea</b>ming <b>distri</b>bution.
- **1.1.11** <b>Desc</b>ribe <b>replaya</b>bility <b>o</b>f <b>inges</b>tion <b>pipel</b>ines.
- **1.1.12** <b>Def</b>ine <b>stat</b>eful <b>v</b>s <b>state</b>less <b>da</b>ta <b>transa</b>ctions.

### Task 1.2: Transform and process data
- **1.2.1** <b>Opti</b>mize <b>conta</b>iner <b>usa</b>ge <b>f</b>or <b>perfor</b>mance (<b>Elas</b>tic <b>Kuber</b>netes <b>Serv</b>ice [EKS], [<b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice [ECS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>e</b>cs-<b>e</b>ks-<b>a</b>nd-<b>farg</b>ate)).
- **1.2.2** <b>Conn</b>ect <b>t</b>o <b>da</b>ta <b>sour</b>ces (<b>Ja</b>va <b>Data</b>base <b>Connec</b>tivity [JDBC], [<b>Op</b>en <b>Data</b>base <b>Connec</b>tivity [ODBC]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>jd</b>bc-<b>a</b>nd-<b>od</b>bc)).
- **1.2.3** <b>Integ</b>rate <b>da</b>ta <b>fr</b>om <b>mult</b>iple <b>sour</b>ces.
- **1.2.4** <b>Opti</b>mize <b>proce</b>ssing <b>cos</b>ts.
- **1.2.5** <b>Cho</b>ose <b>transfo</b>rmation <b>serv</b>ices <b>b</b>y <b>requir</b>ement (EMR, <b>Gl</b>ue, <b>Lam</b>bda, <b>Reds</b>hift).
- **1.2.6** <b>Conv</b>ert <b>betw</b>een <b>form</b>ats (<b>e</b>.<b>g</b>., [<b>Com</b>ma-<b>Separ</b>ated <b>Val</b>ues [CSV]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>c</b>sv) → [<b>Parq</b>uet](00-data-basics-for-beginners.md#parquet)).
- **1.2.7** <b>Troubl</b>eshoot <b>transfo</b>rmation <b>fail</b>ures <b>a</b>nd <b>perfor</b>mance <b>iss</b>ues.
- **1.2.8** <b>Cre</b>ate <b>da</b>ta APIs <b>th</b>at <b>exp</b>ose <b>da</b>ta <b>t</b>o <b>oth</b>er <b>syst</b>ems.
- **1.2.9** <b>Def</b>ine <b>vol</b>ume, <b>velo</b>city, <b>a</b>nd <b>vari</b>ety (<b>struc</b>tured <b>v</b>s <b>unstru</b>ctured).
- **1.2.10** 🆕 <b>Integ</b>rate LLMs <b>f</b>or <b>da</b>ta <b>proce</b>ssing.

### Task 1.3: Orchestrate data pipelines
- **1.3.1** <b>Bui</b>ld <b>Extr</b>act, <b>Trans</b>form, <b>Lo</b>ad (ETL) <b>workf</b>lows <b>wi</b>th <b>orchest</b>ration <b>serv</b>ices (<b>Lam</b>bda, EventBridge, MWAA, <b>St</b>ep <b>Funct</b>ions, <b>Gl</b>ue <b>workf</b>lows).
- **1.3.2** <b>Bui</b>ld <b>pipel</b>ines <b>f</b>or <b>perfor</b>mance, <b>availa</b>bility, <b>scalab</b>ility, <b>resil</b>iency, <b>fau</b>lt <b>toler</b>ance.
- **1.3.3** <b>Imple</b>ment <b>a</b>nd <b>main</b>tain <b>serve</b>rless <b>workf</b>lows.
- **1.3.4** <b>Se</b>nd <b>ale</b>rts <b>wi</b>th <b>notifi</b>cation <b>serv</b>ices ([<b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice [SNS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>s</b>ns), [<b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice [SQS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>s</b>qs)).

### Task 1.4: Apply programming concepts
- **1.4.1** <b>Opti</b>mize <b>co</b>de <b>t</b>o <b>red</b>uce <b>inges</b>tion/<b>transfo</b>rmation <b>runt</b>ime.
- **1.4.2** <b>Confi</b>gure <b>Lam</b>bda <b>f</b>or <b>concur</b>rency <b>a</b>nd <b>perfor</b>mance.
- **1.4.3** <b>U</b>se <b>da</b>ta <b>engine</b>ering <b>langu</b>ages <b>a</b>nd <b>frame</b>works (<b>Pyt</b>hon, [<b>Struc</b>tured <b>Que</b>ry <b>Lang</b>uage [SQL]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>s</b>ql), <b>Sca</b>la, <b>R</b>, <b>Ja</b>va, <b>Ba</b>sh, PowerShell).
- **1.4.4** <b>App</b>ly <b>soft</b>ware <b>engine</b>ering <b>pract</b>ices (<b>vers</b>ion <b>cont</b>rol, <b>test</b>ing, <b>logg</b>ing, <b>monit</b>oring).
- **1.4.5** <b>Dep</b>loy <b>da</b>ta <b>engine</b>ering <b>solut</b>ions <b>wi</b>th IaC.
- **1.4.6** <b>Pack</b>age <b>a</b>nd <b>dep</b>loy <b>serve</b>rless <b>pipel</b>ines <b>wi</b>th AWS SAM.
- **1.4.7** <b>U</b>se <b>a</b>nd <b>mou</b>nt <b>stor</b>age <b>volu</b>mes <b>i</b>n <b>Lam</b>bda.
- **1.4.8** <b>U</b>se IaC (CloudFormation, <b>Clo</b>ud <b>Develo</b>pment <b>K</b>it [CDK]) <b>f</b>or <b>repea</b>table <b>deploy</b>ments.
- **1.4.9** <b>Desc</b>ribe CI/CD <b>f</b>or <b>da</b>ta <b>pipel</b>ines.
- **1.4.10** <b>Def</b>ine <b>distri</b>buted <b>compu</b>ting.
- **1.4.11** <b>Desc</b>ribe <b>da</b>ta <b>struc</b>tures <b>a</b>nd <b>algor</b>ithms (<b>gra</b>phs, <b>tre</b>es).

---

## Task 1.1: Perform data ingestion

**What ingestion is.** <b>Da</b>ta <b>i</b>s <b>crea</b>ted <b>i</b>n <b>ma</b>ny <b>pla</b>ces: <b>ap</b>ps <b>wri</b>te <b>lo</b>gs, <b>pho</b>nes <b>se</b>nd <b>cli</b>cks, <b>sens</b>ors <b>se</b>nd <b>read</b>ings, <b>datab</b>ases <b>rec</b>ord <b>ord</b>ers, <b>part</b>ners <b>ema</b>il <b>spread</b>sheets. *<b>Inges</b>tion* <b>i</b>s <b>t</b>he <b>j</b>ob <b>o</b>f <b>gett</b>ing <b>th</b>at <b>da</b>ta <b>o</b>ut <b>o</b>f <b>tho</b>se <b>pla</b>ces <b>a</b>nd <b>in</b>to <b>somew</b>here <b>cent</b>ral (<b>alm</b>ost <b>alw</b>ays <b>Ama</b>zon S3, <b>t</b>he "<b>da</b>ta <b>la</b>ke") <b>s</b>o <b>i</b>t <b>c</b>an <b>b</b>e <b>clea</b>ned <b>a</b>nd <b>anal</b>ysed. <b>Thi</b>nk <b>o</b>f <b>i</b>t <b>a</b>s <b>t</b>he <b>load</b>ing <b>do</b>ck <b>o</b>f <b>a</b> <b>wareh</b>ouse: <b>tru</b>cks (<b>sour</b>ces) <b>arr</b>ive <b>i</b>n <b>diffe</b>rent <b>sha</b>pes <b>a</b>nd <b>a</b>t <b>diffe</b>rent <b>tim</b>es, <b>a</b>nd <b>t</b>he <b>do</b>ck <b>h</b>as <b>t</b>o <b>rece</b>ive <b>th</b>em <b>a</b>ll <b>with</b>out <b>los</b>ing <b>a</b> <b>b</b>ox.

**Two timing styles decide almost every choice:**
- **Streaming** <b>mea</b>ns <b>reco</b>rds <b>fl</b>ow <b>contin</b>uously <b>a</b>nd <b>a</b>re <b>hand</b>led <b>seco</b>nds <b>aft</b>er <b>th</b>ey <b>a</b>re <b>crea</b>ted (<b>fra</b>ud <b>ale</b>rts, <b>li</b>ve <b>dashb</b>oards). <b>T</b>he <b>da</b>ta <b>i</b>s <b>a</b>n <b>endl</b>ess <b>riv</b>er.
- **Batch** <b>mea</b>ns <b>da</b>ta <b>pil</b>es <b>u</b>p <b>a</b>nd <b>i</b>s <b>mov</b>ed <b>o</b>n <b>a</b> <b>sche</b>dule <b>o</b>r <b>wh</b>en <b>a</b> <b>fi</b>le <b>lan</b>ds (<b>a</b> <b>nigh</b>tly <b>exp</b>ort <b>o</b>f <b>yeste</b>rday's <b>ord</b>ers). <b>T</b>he <b>da</b>ta <b>i</b>s <b>a</b> <b>deli</b>very <b>tru</b>ck.

**Why there are so many services.** <b>Ea</b>ch <b>o</b>ne <b>i</b>s <b>bui</b>lt <b>f</b>or <b>a</b> <b>diffe</b>rent <b>sou</b>rce <b>ty</b>pe (<b>a</b> <b>data</b>base, <b>a</b> SaaS <b>a</b>pp, <b>a</b> <b>fi</b>le <b>sha</b>re, <b>a</b> <b>sen</b>sor <b>fle</b>et) <b>a</b>nd <b>a</b> <b>diffe</b>rent <b>deli</b>very <b>prom</b>ise (<b>a</b>s-<b>i</b>t-<b>happ</b>ens <b>v</b>s. <b>eve</b>ry <b>nig</b>ht, <b>wi</b>th <b>o</b>r <b>with</b>out <b>rep</b>lay). <b>T</b>he <b>ex</b>am <b>i</b>s <b>mos</b>tly "<b>whi</b>ch <b>load</b>ing-<b>do</b>ck <b>to</b>ol <b>fi</b>ts <b>th</b>is <b>tru</b>ck?" <b>T</b>he <b>deci</b>sion <b>tr</b>ee <b>bel</b>ow <b>i</b>s <b>t</b>he <b>shor</b>tcut.

### Core concepts

**The ingestion decision tree** (<b>men</b>tal <b>mod</b>el <b>f</b>or "<b>whi</b>ch <b>serv</b>ice" <b>quest</b>ions):

1. **Is the data arriving continuously (events, clicks, IoT, logs)?** → <b>Strea</b>ming. <b>Other</b>wise <b>bat</b>ch.
2. **Streaming: do you need custom consumers, multiple consumers, ordering, or replay?** → **Kinesis Data Streams**. <b>D</b>o <b>y</b>ou <b>ju</b>st <b>ne</b>ed <b>t</b>o <b>la</b>nd <b>i</b>t <b>somew</b>here <b>wi</b>th <b>n</b>o <b>co</b>de? → **[Amazon Data Firehose](00-data-basics-for-beginners.md#amazon-data-firehose)**. <b>D</b>o <b>y</b>ou <b>ne</b>ed [<b>Kaf</b>ka](00-data-basics-for-beginners.md#apache-kafka) APIs <b>o</b>r <b>exis</b>ting <b>Kaf</b>ka <b>clie</b>nts? → **Amazon MSK**.
3. **Batch: where is the source?**
   - <b>Relat</b>ional/NoSQL <b>data</b>base → **AWS DMS** (<b>o</b>r **zero-ETL** <b>t</b>o <b>Reds</b>hift <b>i</b>f <b>suppo</b>rted)
   - <b>Soft</b>ware <b>a</b>s <b>a</b> <b>Serv</b>ice (SaaS) <b>a</b>pp ([<b>Sales</b>force](00-data-basics-for-beginners.md#snowflake-splunk-and-salesforce), ServiceNow, <b>Zend</b>esk…) → **Amazon AppFlow**
   - <b>O</b>n-<b>pr</b>em <b>fi</b>le <b>sha</b>res (NFS/<b>Ser</b>ver <b>Mess</b>age <b>Blo</b>ck [SMB]/HDFS) → **[AWS DataSync](00-data-basics-for-beginners.md#aws-datasync)**
   - <b>Part</b>ners <b>push</b>ing <b>fil</b>es <b>ov</b>er SSH <b>Fi</b>le <b>Tran</b>sfer <b>Prot</b>ocol (SFTP) → **[AWS Transfer Family](00-data-basics-for-beginners.md#aws-transfer-family)**
   - <b>Petab</b>ytes, <b>lit</b>tle <b>bandw</b>idth → **[AWS Snow Family](00-data-basics-for-beginners.md#aws-snow-family)**
   - <b>Thi</b>rd-<b>par</b>ty/<b>comme</b>rcial <b>data</b>sets → **[AWS Data Exchange](00-data-basics-for-beginners.md#aws-data-exchange)**
4. **How is the job started?** <b>Sche</b>dule → EventBridge <b>Sched</b>uler / MWAA / <b>Gl</b>ue <b>trig</b>ger. <b>Eve</b>nt → S3 <b>Eve</b>nt <b>Notific</b>ations / EventBridge <b>ru</b>le.
5. **Must it be reprocessable?** → <b>ke</b>ep <b>r</b>aw <b>da</b>ta <b>i</b>n S3 <b>a</b>nd/<b>o</b>r <b>u</b>se <b>a</b> <b>reta</b>ined <b>str</b>eam (<b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams [KDS], MSK).

### Streaming sources (skill 1.1.1)

**What a streaming source is.** <b>A</b> <b>strea</b>ming <b>sou</b>rce <b>prod</b>uces <b>a</b>n <b>unbou</b>nded <b>ser</b>ies <b>o</b>f <b>sma</b>ll <b>reco</b>rds (<b>o</b>ne <b>cli</b>ck, <b>o</b>ne <b>sen</b>sor <b>read</b>ing, <b>o</b>ne <b>data</b>base <b>r</b>ow <b>cha</b>nge). <b>Y</b>ou <b>can</b>not "<b>wa</b>it <b>unt</b>il <b>t</b>he <b>fi</b>le <b>i</b>s <b>comp</b>lete" <b>beca</b>use <b>i</b>t <b>i</b>s <b>nev</b>er <b>comp</b>lete, <b>s</b>o <b>y</b>ou <b>ne</b>ed <b>a</b> **buffer** <b>th</b>at <b>acce</b>pts <b>reco</b>rds <b>t</b>he <b>mom</b>ent <b>th</b>ey <b>arr</b>ive <b>a</b>nd <b>le</b>ts <b>oth</b>er <b>prog</b>rams <b>re</b>ad <b>th</b>em <b>a</b>t <b>the</b>ir <b>o</b>wn <b>spe</b>ed. <b>Th</b>at <b>buf</b>fer, <b>pl</b>us <b>rul</b>es <b>abo</b>ut <b>orde</b>ring, <b>reten</b>tion <b>a</b>nd <b>h</b>ow <b>ma</b>ny <b>read</b>ers <b>c</b>an <b>att</b>ach, <b>i</b>s <b>wh</b>at <b>t</b>he <b>serv</b>ices <b>bel</b>ow <b>dif</b>fer <b>o</b>n.

**Plain-English summary of each option:**
- **Kinesis Data Streams (KDS)** <b>i</b>s <b>a</b> <b>dura</b>ble, <b>orde</b>red <b>l</b>og <b>y</b>ou <b>wri</b>te <b>consu</b>mers <b>f</b>or. <b>Li</b>ke <b>a</b> <b>conv</b>eyor <b>be</b>lt <b>th</b>at <b>kee</b>ps <b>eve</b>ry <b>b</b>ox <b>f</b>or <b>a</b> <b>whi</b>le <b>s</b>o <b>seve</b>ral <b>work</b>ers <b>c</b>an <b>ea</b>ch <b>lo</b>ok <b>a</b>t <b>t</b>he <b>who</b>le <b>be</b>lt, <b>a</b>nd <b>y</b>ou <b>c</b>an <b>rew</b>ind.
- **Amazon Data Firehose** <b>i</b>s <b>a</b> <b>deli</b>very <b>tru</b>ck: <b>y</b>ou <b>poi</b>nt <b>i</b>t <b>a</b>t <b>a</b> <b>destin</b>ation (S3, <b>Reds</b>hift...) <b>a</b>nd <b>i</b>t <b>batc</b>hes <b>a</b>nd <b>dro</b>ps <b>reco</b>rds <b>the</b>re <b>f</b>or <b>y</b>ou. <b>N</b>o <b>consu</b>mers <b>t</b>o <b>wri</b>te, <b>b</b>ut <b>n</b>o <b>rew</b>ind.
- **Amazon MSK** <b>i</b>s <b>t</b>he <b>op</b>en-<b>sou</b>rce <b>Apa</b>che <b>Kaf</b>ka <b>l</b>og, <b>r</b>un <b>f</b>or <b>y</b>ou <b>b</b>y AWS. <b>Sa</b>me <b>id</b>ea <b>a</b>s KDS <b>b</b>ut <b>wi</b>th <b>Kaf</b>ka's APIs, <b>s</b>o <b>exis</b>ting <b>Kaf</b>ka <b>ap</b>ps <b>wo</b>rk <b>uncha</b>nged.
- **DynamoDB Streams** <b>i</b>s <b>a</b> <b>bui</b>lt-<b>i</b>n <b>cha</b>nge <b>fe</b>ed <b>f</b>or <b>o</b>ne DynamoDB <b>tab</b>le: <b>eve</b>ry <b>ins</b>ert, <b>upd</b>ate <b>o</b>r <b>del</b>ete <b>i</b>s <b>writ</b>ten (<b>i</b>n <b>ord</b>er, <b>p</b>er <b>it</b>em) <b>t</b>o <b>a</b> <b>str</b>eam <b>y</b>ou <b>c</b>an <b>re</b>ad <b>f</b>or 24 <b>hou</b>rs. <b>Li</b>ke <b>a</b> CCTV <b>recor</b>ding <b>o</b>f <b>t</b>he <b>tab</b>le.
- **Kinesis Data Streams for DynamoDB** <b>sen</b>ds <b>t</b>he <b>sa</b>me <b>cha</b>nge <b>fe</b>ed <b>in</b>to <b>a</b> KDS <b>str</b>eam <b>inst</b>ead, <b>s</b>o <b>y</b>ou <b>g</b>et KDS's <b>lon</b>ger <b>reten</b>tion <b>a</b>nd <b>mult</b>iple <b>consu</b>mers.
- **AWS DMS with CDC** (<b>Cha</b>nge <b>Da</b>ta <b>Capt</b>ure) <b>rea</b>ds <b>a</b> <b>relat</b>ional <b>data</b>base's <b>o</b>wn <b>transa</b>ction <b>l</b>og (<b>t</b>he <b>dia</b>ry <b>whe</b>re <b>t</b>he <b>data</b>base <b>reco</b>rds <b>eve</b>ry <b>cha</b>nge <b>bef</b>ore <b>appl</b>ying <b>i</b>t) <b>a</b>nd <b>repl</b>ays <b>tho</b>se <b>chan</b>ges <b>t</b>o <b>a</b> <b>tar</b>get, <b>s</b>o <b>t</b>he <b>tar</b>get <b>sta</b>ys <b>i</b>n <b>sy</b>nc <b>with</b>out <b>quer</b>ying <b>t</b>he <b>sou</b>rce <b>tab</b>les.
- **Glue streaming ETL** <b>i</b>s <b>a</b> <b>Gl</b>ue <b>j</b>ob <b>th</b>at <b>ru</b>ns <b>Spa</b>rk <b>Struc</b>tured <b>Strea</b>ming: <b>i</b>t <b>rea</b>ds <b>sma</b>ll <b>mic</b>ro-<b>batc</b>hes <b>fr</b>om KDS <b>o</b>r MSK <b>eve</b>ry <b>f</b>ew <b>seco</b>nds, <b>trans</b>forms <b>th</b>em <b>a</b>nd <b>wri</b>tes <b>t</b>o S3 <b>o</b>r <b>Iceb</b>erg.
- **Redshift streaming ingestion** <b>le</b>ts <b>a</b> <b>Reds</b>hift *<b>materi</b>alized <b>vi</b>ew* (<b>a</b> <b>sto</b>red, <b>refres</b>hable <b>que</b>ry <b>res</b>ult) <b>re</b>ad <b>dire</b>ctly <b>fr</b>om KDS <b>o</b>r MSK, <b>s</b>o <b>str</b>eam <b>da</b>ta <b>lan</b>ds <b>i</b>n <b>t</b>he <b>wareh</b>ouse <b>wi</b>th <b>n</b>o S3 <b>stag</b>ing <b>st</b>ep.

**How to choose in one line:** <b>cus</b>tom/<b>mult</b>iple <b>consu</b>mers, <b>orde</b>ring, <b>rep</b>lay → KDS. <b>Ju</b>st <b>la</b>nd <b>i</b>t, <b>n</b>o <b>co</b>de → <b>Fire</b>hose. "<b>Kaf</b>ka" <b>i</b>n <b>t</b>he <b>ques</b>tion → MSK. <b>Rea</b>ct <b>t</b>o <b>tab</b>le <b>chan</b>ges → DynamoDB <b>Stre</b>ams (<b>o</b>r KDS <b>f</b>or DynamoDB <b>i</b>f <b>y</b>ou <b>ne</b>ed <b>mo</b>re <b>th</b>an 24 <b>h</b> <b>o</b>r <b>mo</b>re <b>consu</b>mers). <b>Repli</b>cate <b>a</b> <b>relat</b>ional DB → DMS. <b>Str</b>eam <b>stra</b>ight <b>in</b>to <b>t</b>he <b>wareh</b>ouse → <b>Reds</b>hift <b>strea</b>ming <b>inges</b>tion.

| <b>Serv</b>ice | <b>Mod</b>el | <b>Late</b>ncy | <b>Scal</b>ing | <b>Rep</b>lay | <b>Cho</b>ose <b>wh</b>en |
|---|---|---|---|---|---|
| **Kinesis Data Streams (KDS)** | <b>Orde</b>red <b>sha</b>rds; <b>y</b>ou <b>wri</b>te <b>consu</b>mers | ~200 <b>m</b>s (~70 <b>m</b>s <b>wi</b>th <b>enha</b>nced <b>f</b>an-<b>o</b>ut) | <b>Sha</b>rds (<b>provis</b>ioned) <b>o</b>r **on-demand** | ✅ 24 <b>h</b> <b>defa</b>ult, <b>u</b>p <b>t</b>o 365 <b>da</b>ys | <b>Re</b>al <b>ti</b>me, <b>mult</b>iple <b>consu</b>mers, <b>cus</b>tom <b>proce</b>ssing, <b>orde</b>ring <b>p</b>er <b>k</b>ey |
| **Amazon Data Firehose** | <b>Mana</b>ged <b>deli</b>very, <b>buff</b>ered | <b>Ne</b>ar <b>re</b>al <b>ti</b>me (<b>buf</b>fer <b>b</b>y <b>si</b>ze/<b>ti</b>me; <b>ze</b>ro <b>buffe</b>ring <b>opt</b>ion) | <b>Autom</b>atic | ❌ | <b>La</b>nd <b>da</b>ta <b>i</b>n S3, <b>Reds</b>hift, [OpenSearch](00-data-basics-for-beginners.md#amazon-opensearch-service), <b>Spl</b>unk, <b>Snowf</b>lake, <b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol (HTTP), **[Iceberg](00-data-basics-for-beginners.md#apache-iceberg) tables** <b>wi</b>th <b>n</b>o <b>co</b>de |
| **Amazon MSK** (<b>provis</b>ioned / <b>Serve</b>rless) | <b>Kaf</b>ka <b>top</b>ics & <b>parti</b>tions | <b>Re</b>al <b>ti</b>me | <b>Brok</b>ers/<b>parti</b>tions <b>o</b>r <b>serve</b>rless | ✅ <b>top</b>ic <b>reten</b>tion | <b>Kaf</b>ka <b>compati</b>bility, <b>exis</b>ting <b>Kaf</b>ka <b>ap</b>ps, <b>Kaf</b>ka <b>Conn</b>ect (**MSK Connect**) |
| **DynamoDB Streams** | <b>It</b>em-<b>lev</b>el <b>cha</b>nge <b>l</b>og | <b>Ne</b>ar <b>re</b>al <b>ti</b>me | <b>Autom</b>atic | ❌ <b>on</b>ly 24 <b>h</b> | <b>Rea</b>ct <b>t</b>o DynamoDB <b>inse</b>rts/<b>upda</b>tes/<b>dele</b>tes (<b>Cha</b>nge <b>Da</b>ta <b>Capt</b>ure [CDC] <b>fr</b>om DynamoDB) |
| **Kinesis Data Streams for DynamoDB** | DynamoDB <b>chan</b>ges <b>in</b>to <b>a</b> KDS <b>str</b>eam | <b>Ne</b>ar <b>re</b>al <b>ti</b>me | KDS | ✅ (KDS <b>reten</b>tion) | DynamoDB CDC <b>wi</b>th <b>lon</b>ger <b>reten</b>tion <b>o</b>r <b>mo</b>re <b>consu</b>mers |
| **AWS DMS (CDC)** | <b>Rea</b>ds <b>data</b>base (DB) <b>transa</b>ction <b>lo</b>gs | <b>Seco</b>nds | <b>Replic</b>ation <b>inst</b>ance <b>o</b>r DMS <b>Serve</b>rless | ❌ (<b>r</b>e-<b>r</b>un <b>ta</b>sk) | <b>Ongo</b>ing <b>replic</b>ation <b>fr</b>om RDS/<b>Aur</b>ora/<b>Ora</b>cle/SQL <b>Ser</b>ver/<b>o</b>n-<b>pr</b>em |
| **AWS Glue streaming ETL** | [<b>Spa</b>rk](00-data-basics-for-beginners.md#apache-spark) <b>Struc</b>tured <b>Strea</b>ming <b>mic</b>ro-<b>batc</b>hes <b>fr</b>om KDS/MSK | <b>Seco</b>nds | <b>Work</b>ers (<b>G</b>.025X <b>f</b>or <b>l</b>ow <b>vol</b>ume) | <b>v</b>ia <b>sou</b>rce | <b>Trans</b>form <b>stre</b>ams <b>wi</b>th <b>Spa</b>rk, <b>wri</b>te <b>t</b>o S3/<b>Iceb</b>erg |
| **Redshift streaming ingestion** | <b>Materi</b>alized <b>vi</b>ew <b>ov</b>er KDS/MSK | <b>Seco</b>nds | <b>Reds</b>hift | <b>v</b>ia <b>sou</b>rce | <b>G</b>et <b>str</b>eam <b>da</b>ta <b>in</b>to <b>Reds</b>hift **without staging in S3** |

#### Kinesis Data Streams deep dive

**What it is.** <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams <b>i</b>s <b>a</b> <b>mana</b>ged, <b>dura</b>ble, <b>orde</b>red <b>l</b>og <b>o</b>f <b>reco</b>rds. <b>Produ</b>cers <b>app</b>end <b>reco</b>rds; <b>a</b>ny <b>num</b>ber <b>o</b>f <b>consu</b>mers <b>re</b>ad <b>th</b>em <b>lat</b>er, <b>ea</b>ch <b>trac</b>king <b>i</b>ts <b>o</b>wn <b>posi</b>tion. <b>T</b>he <b>reco</b>rds <b>st</b>ay <b>i</b>n <b>t</b>he <b>str</b>eam <b>f</b>or <b>a</b> <b>reten</b>tion <b>per</b>iod (<b>defa</b>ult 24 <b>h</b>, <b>u</b>p <b>t</b>o 365 <b>da</b>ys) <b>whet</b>her <b>o</b>r <b>n</b>ot <b>any</b>one <b>h</b>as <b>re</b>ad <b>th</b>em, <b>whi</b>ch <b>i</b>s <b>wh</b>at <b>mak</b>es <b>rep</b>lay <b>poss</b>ible. <b>Anal</b>ogy: <b>a</b> <b>secu</b>rity-<b>cam</b>era <b>recor</b>ding <b>th</b>at <b>kee</b>ps <b>t</b>he <b>la</b>st <b>N</b> <b>hou</b>rs; <b>seve</b>ral <b>peo</b>ple <b>c</b>an <b>wat</b>ch <b>fr</b>om <b>diffe</b>rent <b>times</b>tamps <b>a</b>nd <b>watc</b>hing <b>nev</b>er <b>era</b>ses <b>anyt</b>hing.

**How it works inside.**
- <b>A</b> <b>str</b>eam <b>i</b>s <b>spl</b>it <b>in</b>to **shards**, <b>t</b>he <b>un</b>it <b>o</b>f <b>capa</b>city. <b>Ea</b>ch <b>sha</b>rd <b>i</b>s <b>i</b>ts <b>o</b>wn <b>orde</b>red <b>la</b>ne <b>wi</b>th <b>fix</b>ed <b>throu</b>ghput: <b>i</b>t <b>acce</b>pts <b>u</b>p <b>t</b>o 1 MB/<b>s</b> <b>o</b>r 1,000 <b>reco</b>rds/<b>s</b> <b>o</b>f <b>wri</b>tes <b>a</b>nd <b>ser</b>ves <b>u</b>p <b>t</b>o 2 MB/<b>s</b> <b>o</b>f <b>rea</b>ds (<b>lim</b>its <b>lis</b>ted <b>ne</b>xt).
- <b>A</b> <b>prod</b>ucer <b>sen</b>ds <b>ea</b>ch <b>rec</b>ord <b>wi</b>th <b>a</b> **partition key** (<b>f</b>or <b>exam</b>ple <b>a</b> <b>dev</b>ice ID). <b>Kine</b>sis <b>has</b>hes <b>t</b>he <b>k</b>ey <b>t</b>o <b>cho</b>ose <b>t</b>he <b>sha</b>rd, <b>s</b>o <b>a</b>ll <b>reco</b>rds <b>wi</b>th <b>t</b>he <b>sa</b>me <b>k</b>ey <b>g</b>o <b>t</b>o <b>t</b>he <b>sa</b>me <b>sha</b>rd <b>a</b>nd <b>st</b>ay **in order**. <b>Orde</b>ring <b>i</b>s <b>guara</b>nteed <b>p</b>er <b>sha</b>rd, <b>n</b>ot <b>acr</b>oss <b>t</b>he <b>who</b>le <b>str</b>eam.
- <b>Ea</b>ch <b>rec</b>ord <b>ge</b>ts <b>a</b> **sequence number**. <b>Consu</b>mers (<b>Lam</b>bda, <b>Fli</b>nk, <b>a</b> KCL <b>a</b>pp) <b>re</b>ad <b>a</b> <b>sha</b>rd <b>fr</b>om <b>a</b> <b>posi</b>tion <b>a</b>nd <b>sa</b>ve <b>a</b> **checkpoint** <b>s</b>o <b>th</b>ey <b>c</b>an <b>res</b>ume <b>aft</b>er <b>a</b> <b>cra</b>sh.
- <b>T</b>o <b>sca</b>le <b>a</b> <b>provis</b>ioned <b>str</b>eam <b>y</b>ou **split** <b>a</b> <b>h</b>ot <b>sha</b>rd <b>i</b>n <b>t</b>wo <b>o</b>r **merge** <b>t</b>wo <b>qui</b>et <b>on</b>es (<b>resha</b>rding). <b>O</b>n-<b>dem</b>and <b>mo</b>de <b>do</b>es <b>th</b>is <b>f</b>or <b>y</b>ou.

**Shard limits (memorize):**
- **Write:** 1 MB/<b>s</b> **or** 1,000 <b>reco</b>rds/<b>s</b> <b>p</b>er <b>sha</b>rd (<b>which</b>ever <b>com</b>es <b>fir</b>st)
- **Read (shared):** 2 MB/<b>s</b> <b>p</b>er <b>sha</b>rd, <b>spl</b>it <b>acr</b>oss <b>a</b>ll <b>stan</b>dard <b>consu</b>mers, <b>m</b>ax 5 `GetRecords` <b>cal</b>ls/<b>s</b> <b>p</b>er <b>sha</b>rd
- **Read (enhanced fan-out):** 2 MB/<b>s</b> **per consumer** <b>p</b>er <b>sha</b>rd, <b>pus</b>hed <b>v</b>ia HTTP/2

**Shard calculation example:**
> 3,000 <b>reco</b>rds/<b>s</b> × 2 KB = 6 MB/<b>s</b> <b>ing</b>est; 3 <b>consu</b>mers <b>ea</b>ch <b>read</b>ing <b>every</b>thing.
> - <b>Wri</b>te: <b>m</b>ax(6 MB ÷ 1, 3,000 ÷ 1,000) = **6 shards**
> - <b>Re</b>ad (<b>sha</b>red): 3 <b>consu</b>mers × 6 MB/<b>s</b> = 18 MB/<b>s</b> ÷ 2 = **9 shards**, <b>o</b>r <b>ke</b>ep 6 <b>sha</b>rds <b>a</b>nd <b>u</b>se **enhanced fan-out**.

**Partition keys:** <b>t</b>he <b>k</b>ey <b>i</b>s <b>has</b>hed <b>t</b>o <b>pi</b>ck <b>a</b> <b>sha</b>rd. <b>A</b> **low-cardinality key** (<b>e</b>.<b>g</b>., `country`) <b>crea</b>tes <b>a</b> **hot shard** → `ProvisionedThroughputExceededException` <b>ev</b>en <b>wh</b>en <b>tot</b>al <b>capa</b>city <b>loo</b>ks <b>fi</b>ne. <b>F</b>ix <b>wi</b>th <b>a</b> <b>hi</b>gh-<b>cardin</b>ality <b>k</b>ey (<b>dev</b>ice ID, <b>us</b>er ID) <b>o</b>r <b>a</b> <b>ran</b>dom <b>suf</b>fix.

**Capacity modes:**
- **Provisioned**: <b>y</b>ou <b>s</b>et <b>sha</b>rd <b>cou</b>nt; <b>spl</b>it/<b>mer</b>ge <b>sha</b>rds (<b>resha</b>rding) <b>t</b>o <b>sca</b>le. <b>Chea</b>per <b>f</b>or <b>ste</b>ady, <b>predic</b>table <b>traf</b>fic.
- **On-demand**: <b>sca</b>les <b>automat</b>ically. <b>Be</b>st <b>f</b>or <b>unpredi</b>ctable <b>o</b>r <b>spi</b>ky <b>traf</b>fic, <b>n</b>o <b>capa</b>city <b>plan</b>ning.

**Producers and consumers:**
- **KPL (Kinesis Producer Library):** <b>aggreg</b>ation + <b>batc</b>hing + <b>retr</b>ies → <b>hi</b>gh <b>throu</b>ghput, <b>ad</b>ds <b>a</b> <b>lit</b>tle <b>late</b>ncy.
- **KCL (Kinesis Client Library):** <b>distri</b>butes <b>sha</b>rds <b>acr</b>oss <b>work</b>ers, <b>checkp</b>oints <b>prog</b>ress <b>i</b>n <b>a</b> **DynamoDB lease table**. <b>I</b>f <b>t</b>he KCL <b>a</b>pp <b>i</b>s <b>throt</b>tled <b>o</b>n DynamoDB, <b>incr</b>ease <b>th</b>at <b>tab</b>le's <b>capa</b>city.
- **`IteratorAgeMilliseconds`** (`GetRecords.IteratorAgeMilliseconds`): <b>h</b>ow <b>f</b>ar <b>beh</b>ind <b>consu</b>mers <b>a</b>re. <b>Ris</b>ing <b>iter</b>ator <b>a</b>ge = <b>consu</b>mers <b>c</b>an't <b>ke</b>ep <b>u</b>p.

#### Amazon Data Firehose deep dive

**What it is.** <b>Fire</b>hose <b>i</b>s <b>a</b> <b>ful</b>ly <b>mana</b>ged "<b>lo</b>ad <b>i</b>t <b>f</b>or <b>m</b>e" <b>pi</b>pe. <b>Y</b>ou <b>d</b>o <b>n</b>ot <b>cre</b>ate <b>sha</b>rds <b>o</b>r <b>wri</b>te <b>consu</b>mers: <b>y</b>ou <b>pi</b>ck <b>a</b> <b>sou</b>rce <b>a</b>nd <b>a</b> <b>destin</b>ation, <b>a</b>nd <b>Fire</b>hose <b>buff</b>ers <b>inco</b>ming <b>reco</b>rds, <b>optio</b>nally <b>trans</b>forms <b>th</b>em, <b>a</b>nd <b>wri</b>tes <b>th</b>em <b>o</b>ut <b>i</b>n <b>batc</b>hes. <b>Anal</b>ogy: <b>a</b> <b>deli</b>very <b>tru</b>ck <b>th</b>at <b>lea</b>ves <b>t</b>he <b>dep</b>ot <b>wh</b>en <b>i</b>t <b>i</b>s <b>fu</b>ll *<b>o</b>r* <b>wh</b>en <b>t</b>he <b>clo</b>ck <b>sa</b>ys <b>ti</b>me <b>i</b>s <b>u</b>p, <b>which</b>ever <b>com</b>es <b>fir</b>st.

**Why it exists.** <b>Land</b>ing <b>strea</b>ming <b>da</b>ta <b>i</b>n S3/<b>Reds</b>hift/OpenSearch <b>i</b>s <b>a</b> <b>ve</b>ry <b>com</b>mon, <b>ve</b>ry <b>bor</b>ing <b>j</b>ob. <b>With</b>out <b>Fire</b>hose <b>y</b>ou <b>wou</b>ld <b>wri</b>te <b>a</b>nd <b>oper</b>ate <b>a</b> KDS <b>cons</b>umer <b>th</b>at <b>batc</b>hes, <b>retr</b>ies, <b>compr</b>esses <b>a</b>nd <b>hand</b>les <b>fail</b>ures. <b>Fire</b>hose <b>do</b>es <b>a</b>ll <b>o</b>f <b>th</b>at, <b>whi</b>ch <b>i</b>s <b>w</b>hy <b>i</b>t <b>i</b>s <b>t</b>he "<b>lea</b>st <b>operat</b>ional <b>over</b>head" <b>ans</b>wer.

**Key trade-offs.** <b>Beca</b>use <b>i</b>t <b>buff</b>ers, <b>i</b>t <b>i</b>s *<b>ne</b>ar* <b>re</b>al <b>ti</b>me (<b>seco</b>nds <b>t</b>o <b>minu</b>tes), <b>n</b>ot <b>re</b>al <b>ti</b>me. <b>I</b>t <b>h</b>as **no replay** <b>a</b>nd **one destination per stream**. <b>Deta</b>ils <b>bel</b>ow.

- **Buffering:** <b>deli</b>vers <b>wh</b>en <b>eit</b>her <b>t</b>he <b>si</b>ze (1–128 MiB) <b>o</b>r <b>inte</b>rval <b>thres</b>hold <b>i</b>s <b>h</b>it. <b>Big</b>ger <b>buff</b>ers → <b>few</b>er, <b>lar</b>ger S3 <b>fil</b>es (<b>bet</b>ter <b>f</b>or [<b>Ath</b>ena](00-data-basics-for-beginners.md#amazon-athena)). <b>Smal</b>ler → <b>low</b>er <b>late</b>ncy.
- **Record format conversion:** [JavaScript <b>Obj</b>ect <b>Nota</b>tion [JSON]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>js</b>on) → **Parquet or [Optimized Row Columnar [ORC]](00-data-basics-for-beginners.md#orc)** <b>usi</b>ng <b>a</b> <b>sch</b>ema <b>fr</b>om <b>a</b> **Glue Data Catalog table**. <b>Mo</b>st <b>com</b>mon "<b>lea</b>st <b>operat</b>ional <b>eff</b>ort" <b>ans</b>wer <b>f</b>or "<b>conv</b>ert <b>strea</b>ming JSON <b>t</b>o <b>Parq</b>uet".
- **Lambda transformation:** <b>enr</b>ich/<b>cle</b>an <b>reco</b>rds <b>i</b>n <b>fli</b>ght (<b>bluep</b>rints <b>avail</b>able).
- **Dynamic partitioning:** <b>wri</b>tes <b>in</b>to S3 <b>pref</b>ixes <b>bas</b>ed <b>o</b>n <b>rec</b>ord <b>fie</b>lds (<b>e</b>.<b>g</b>., `customer_id=…/year=…/`) → <b>Ath</b>ena-<b>frie</b>ndly <b>parti</b>tions.
- **Redshift destination:** <b>Fire</b>hose <b>wri</b>tes <b>t</b>o S3, <b>th</b>en <b>iss</b>ues <b>a</b> `COPY` <b>in</b>to <b>Reds</b>hift.
- **Failed records** <b>g</b>o <b>t</b>o <b>a</b>n S3 <b>err</b>or <b>pre</b>fix. <b>Fire</b>hose <b>h</b>as **no replay**. <b>I</b>f <b>y</b>ou <b>ne</b>ed <b>reproc</b>essing, <b>p</b>ut KDS <b>i</b>n <b>fro</b>nt (KDS → <b>Fire</b>hose) <b>o</b>r <b>ke</b>ep <b>t</b>he <b>r</b>aw <b>co</b>py.
- **Source** <b>c</b>an <b>b</b>e <b>dir</b>ect PUT, KDS, MSK, [CloudWatch](00-data-basics-for-beginners.md#amazon-cloudwatch) <b>Lo</b>gs <b>subscri</b>ptions, <b>a</b>nd <b>oth</b>ers.

#### Amazon MSK deep dive

**What it is.** <b>Apa</b>che <b>Kaf</b>ka <b>i</b>s <b>a</b> <b>ve</b>ry <b>popu</b>lar <b>op</b>en-<b>sou</b>rce <b>strea</b>ming <b>l</b>og (<b>top</b>ics <b>spl</b>it <b>in</b>to <b>parti</b>tions, <b>cons</b>umer <b>gro</b>ups <b>trac</b>king <b>offs</b>ets). <b>I</b>t <b>i</b>s <b>concep</b>tually <b>t</b>he <b>sa</b>me <b>a</b>s KDS (<b>top</b>ic = <b>str</b>eam, <b>parti</b>tion = <b>sha</b>rd, <b>off</b>set = <b>sequ</b>ence <b>num</b>ber). <b>Ama</b>zon MSK (<b>Mana</b>ged <b>Strea</b>ming <b>f</b>or <b>Apa</b>che <b>Kaf</b>ka) <b>ru</b>ns <b>t</b>he <b>Kaf</b>ka <b>brok</b>ers (<b>t</b>he <b>serv</b>ers) <b>f</b>or <b>y</b>ou: <b>patc</b>hing, <b>repla</b>cing <b>fai</b>led <b>brok</b>ers, <b>sprea</b>ding <b>th</b>em <b>acr</b>oss <b>Availa</b>bility <b>Zon</b>es.

**Why choose it.** <b>Compa</b>nies <b>th</b>at <b>alre</b>ady <b>u</b>se <b>Kaf</b>ka <b>ha</b>ve <b>produ</b>cers, <b>consu</b>mers <b>a</b>nd <b>too</b>ls <b>writ</b>ten <b>agai</b>nst <b>t</b>he <b>Kaf</b>ka API. MSK <b>le</b>ts <b>th</b>em <b>mo</b>ve <b>t</b>o AWS <b>with</b>out <b>rewri</b>ting <b>a</b>ny <b>o</b>f <b>i</b>t, <b>a</b>nd <b>kee</b>ps <b>t</b>he <b>opt</b>ion <b>t</b>o <b>mo</b>ve <b>aw</b>ay <b>aga</b>in (<b>op</b>en-<b>sou</b>rce <b>portab</b>ility).

- **Provisioned**: <b>y</b>ou <b>cho</b>ose <b>bro</b>ker <b>ty</b>pe/<b>cou</b>nt <b>a</b>nd <b>stor</b>age; <b>fu</b>ll <b>Kaf</b>ka <b>con</b>fig <b>cont</b>rol.
- **MSK Serverless**: <b>n</b>o <b>bro</b>ker <b>siz</b>ing; <b>go</b>od <b>wh</b>en <b>y</b>ou <b>wa</b>nt <b>Kaf</b>ka APIs <b>with</b>out <b>capa</b>city <b>manag</b>ement.
- **MSK Connect**: <b>mana</b>ged <b>Kaf</b>ka <b>Conn</b>ect <b>work</b>ers (<b>e</b>.<b>g</b>., S3 <b>si</b>nk <b>conne</b>ctor, <b>Debe</b>zium CDC <b>sou</b>rce).
- <b>Cho</b>ose MSK <b>ov</b>er KDS <b>wh</b>en <b>t</b>he <b>scen</b>ario <b>sa</b>ys **"Kafka"**, "<b>exis</b>ting <b>Kaf</b>ka <b>produ</b>cers/<b>consu</b>mers", "<b>op</b>en-<b>sou</b>rce <b>portab</b>ility", <b>o</b>r <b>nee</b>ds <b>ve</b>ry <b>lo</b>ng <b>reten</b>tion <b>o</b>r <b>lar</b>ge <b>mess</b>ages.

**Exam traps (streaming sources).**
- "<b>Re</b>al <b>ti</b>me, <b>seve</b>ral <b>indepe</b>ndent <b>consu</b>mers, <b>rep</b>lay, <b>orde</b>ring <b>p</b>er <b>k</b>ey" → **KDS**. "<b>La</b>nd <b>i</b>n S3/<b>Reds</b>hift/OpenSearch <b>wi</b>th <b>n</b>o <b>co</b>de" → **Firehose**. "<b>Kaf</b>ka" / "<b>exis</b>ting <b>Kaf</b>ka <b>clie</b>nts" → **MSK**.
- "<b>Rea</b>ct <b>t</b>o DynamoDB <b>it</b>em <b>chan</b>ges" → **DynamoDB Streams**; "<b>ke</b>ep <b>chan</b>ges <b>lon</b>ger <b>th</b>an 24 <b>h</b> / <b>mo</b>re <b>consu</b>mers" → **Kinesis Data Streams for DynamoDB**.
- "<b>Ke</b>ep <b>a</b>n <b>o</b>n-<b>pr</b>em <b>o</b>r RDS <b>data</b>base <b>contin</b>uously <b>i</b>n <b>sy</b>nc" → **DMS CDC** (<b>n</b>ot <b>Fire</b>hose, <b>n</b>ot <b>Lam</b>bda <b>poll</b>ing).
- "<b>Str</b>eam <b>in</b>to <b>Reds</b>hift <b>with</b>out S3 <b>stag</b>ing" → **Redshift streaming ingestion** (<b>materi</b>alized <b>vi</b>ew <b>o</b>n KDS/MSK).
- <b>Throt</b>tled <b>o</b>n <b>wri</b>tes <b>whi</b>le <b>tot</b>al <b>vol</b>ume <b>i</b>s <b>l</b>ow → **hot shard** (<b>b</b>ad <b>parti</b>tion <b>k</b>ey), <b>n</b>ot "<b>t</b>oo <b>f</b>ew <b>sha</b>rds".

### Batch sources (skills 1.1.2, 1.1.3)

**What batch ingestion is.** <b>Inst</b>ead <b>o</b>f <b>a</b> <b>riv</b>er <b>o</b>f <b>sin</b>gle <b>reco</b>rds, <b>bat</b>ch <b>inges</b>tion <b>mov</b>es <b>a</b> <b>boun</b>ded <b>chu</b>nk <b>o</b>f <b>da</b>ta (<b>a</b> <b>fi</b>le, <b>a</b> <b>tab</b>le <b>snap</b>shot, <b>a</b> <b>d</b>ay <b>o</b>f <b>chan</b>ges) <b>i</b>n <b>o</b>ne <b>g</b>o. "<b>Confi</b>gure <b>bat</b>ch <b>inges</b>tion <b>appropr</b>iately" (<b>ski</b>ll 1.1.3) <b>mea</b>ns <b>choo</b>sing <b>t</b>he <b>rig</b>ht <b>to</b>ol <b>f</b>or <b>t</b>he <b>sou</b>rce <b>a</b>nd <b>sett</b>ing <b>t</b>he <b>opti</b>ons <b>th</b>at <b>cont</b>rol *<b>wh</b>at* <b>i</b>s <b>cop</b>ied (<b>fu</b>ll <b>v</b>s. <b>chan</b>ges <b>on</b>ly), *<b>wh</b>en* (<b>sche</b>dule <b>o</b>r <b>trig</b>ger), *<b>h</b>ow* (<b>fi</b>le <b>siz</b>es, <b>compre</b>ssion, <b>partit</b>ioning) <b>a</b>nd *<b>h</b>ow <b>saf</b>ely* (<b>integ</b>rity <b>che</b>cks, <b>retr</b>ies).

**Plain-English summary of each tool:**
- **S3 files via Glue / Athena CTAS / Redshift COPY.** <b>Da</b>ta <b>i</b>s <b>alre</b>ady <b>i</b>n S3 <b>a</b>nd <b>y</b>ou <b>lo</b>ad <b>i</b>t <b>somew</b>here <b>el</b>se. <b>Gl</b>ue <b>craw</b>lers <b>disc</b>over <b>t</b>he <b>sch</b>ema; <b>Ath</b>ena CTAS ("<b>cre</b>ate <b>tab</b>le <b>a</b>s <b>sel</b>ect") <b>ru</b>ns SQL <b>a</b>nd <b>wri</b>tes <b>t</b>he <b>res</b>ult <b>ba</b>ck <b>t</b>o S3 <b>a</b>s <b>a</b> <b>n</b>ew <b>tab</b>le; <b>Reds</b>hift COPY <b>bu</b>lk-<b>loa</b>ds <b>fil</b>es <b>fr</b>om S3 <b>in</b>to <b>t</b>he <b>wareh</b>ouse <b>i</b>n <b>para</b>llel. <b>A</b> *<b>mani</b>fest <b>fi</b>le* <b>i</b>s <b>a</b> <b>li</b>st <b>o</b>f <b>exac</b>tly <b>whi</b>ch <b>fil</b>es <b>t</b>o <b>lo</b>ad.
- **AWS DMS (Database Migration Service).** <b>Cop</b>ies <b>a</b> <b>relat</b>ional <b>data</b>base <b>in</b>to AWS (<b>a</b> "<b>fu</b>ll <b>lo</b>ad"), <b>th</b>en <b>kee</b>ps <b>copy</b>ing <b>chan</b>ges (CDC). <b>Li</b>ke <b>mov</b>ing <b>hou</b>se <b>wi</b>th <b>a</b> <b>cour</b>ier <b>w</b>ho <b>fir</b>st <b>carr</b>ies <b>a</b>ll <b>yo</b>ur <b>box</b>es, <b>th</b>en <b>forw</b>ards <b>yo</b>ur <b>ma</b>il.
- **Zero-ETL integrations.** AWS <b>its</b>elf <b>contin</b>uously <b>repli</b>cates <b>a</b>n <b>operat</b>ional <b>data</b>base (<b>Aur</b>ora, RDS MySQL, DynamoDB) <b>in</b>to <b>Reds</b>hift. <b>Y</b>ou <b>bui</b>ld <b>n</b>o <b>pipe</b>line <b>a</b>t <b>a</b>ll: <b>i</b>t <b>i</b>s <b>confi</b>gured, <b>n</b>ot <b>cod</b>ed.
- **Amazon AppFlow.** <b>A</b> <b>n</b>o-<b>co</b>de <b>conne</b>ctor <b>betw</b>een SaaS <b>ap</b>ps (<b>Sales</b>force, ServiceNow, <b>Zend</b>esk, <b>Sla</b>ck...) <b>a</b>nd AWS. <b>Y</b>ou <b>dr</b>aw "<b>fr</b>om <b>he</b>re <b>t</b>o <b>the</b>re", <b>cho</b>ose <b>a</b> <b>trig</b>ger, <b>m</b>ap <b>fie</b>lds, <b>a</b>nd <b>i</b>t <b>hand</b>les <b>t</b>he API <b>cal</b>ls, <b>pagin</b>ation <b>a</b>nd <b>authent</b>ication.
- **AWS DataSync.** <b>A</b> <b>fa</b>st, <b>mana</b>ged <b>fi</b>le <b>mov</b>er <b>f</b>or <b>o</b>n-<b>prem</b>ises <b>fi</b>le <b>sha</b>res (NFS, SMB, HDFS) <b>a</b>nd <b>oth</b>er <b>stor</b>age <b>in</b>to S3/EFS/FSx. <b>Y</b>ou <b>inst</b>all <b>a</b> <b>sma</b>ll *<b>age</b>nt* <b>i</b>n <b>yo</b>ur <b>da</b>ta <b>cen</b>tre; <b>i</b>t <b>compr</b>esses, <b>parall</b>elises <b>a</b>nd <b>veri</b>fies <b>integ</b>rity, <b>a</b>nd <b>y</b>ou <b>c</b>an <b>thro</b>ttle <b>i</b>ts <b>bandw</b>idth.
- **Amazon EMR.** <b>A</b> <b>mana</b>ged <b>clus</b>ter <b>f</b>or <b>b</b>ig <b>Had</b>oop/<b>Spa</b>rk <b>jo</b>bs <b>th</b>at <b>re</b>ad <b>lar</b>ge <b>data</b>sets <b>fr</b>om S3, HDFS (<b>t</b>he <b>clus</b>ter's <b>o</b>wn <b>distri</b>buted <b>di</b>sk) <b>o</b>r HBase.
- **AWS Lambda.** <b>A</b> <b>sma</b>ll <b>pie</b>ce <b>o</b>f <b>co</b>de <b>y</b>ou <b>r</b>un <b>o</b>n <b>a</b> <b>sche</b>dule <b>f</b>or <b>ti</b>ny <b>cus</b>tom <b>pul</b>ls; <b>limi</b>ted <b>t</b>o 15 <b>minu</b>tes.
- **Redshift UNLOAD.** <b>T</b>he <b>reve</b>rse <b>direc</b>tion: <b>exp</b>ort <b>wareh</b>ouse <b>que</b>ry <b>resu</b>lts <b>t</b>o S3 (<b>oft</b>en <b>a</b>s <b>Parq</b>uet, <b>partit</b>ioned) <b>i</b>n <b>para</b>llel.

| <b>Sou</b>rce / <b>ne</b>ed | <b>Serv</b>ice | <b>K</b>ey <b>configu</b>ration <b>opti</b>ons |
|---|---|---|
| <b>Fil</b>es <b>alre</b>ady <b>i</b>n S3 | **Glue jobs / crawlers**, **Athena CREATE TABLE AS SELECT (CTAS)**, **Redshift COPY** | <b>Partit</b>ioned <b>pref</b>ixes, <b>fi</b>le <b>siz</b>ing, <b>compre</b>ssion, <b>mani</b>fest <b>fil</b>es |
| <b>Relat</b>ional DB <b>snap</b>shot + <b>ongo</b>ing <b>chan</b>ges | **AWS DMS** | <b>Ta</b>sk <b>ty</b>pe (**full load**, **full load + CDC**, **CDC only**), <b>tab</b>le <b>mapp</b>ings, <b>transfo</b>rmation <b>rul</b>es, <b>Lar</b>ge <b>Obj</b>ect (LOB) <b>sett</b>ings, <b>da</b>ta <b>valid</b>ation |
| <b>Operat</b>ional DB → <b>Reds</b>hift <b>wi</b>th <b>n</b>o <b>pipe</b>line | **[Zero-ETL](00-data-basics-for-beginners.md#zero-etl-integrations) integrations** | [<b>Aur</b>ora](00-data-basics-for-beginners.md#amazon-aurora) [MySQL](00-data-basics-for-beginners.md#postgresql-mysql-oracle-and-sql-server)/PostgreSQL, RDS MySQL, DynamoDB → <b>Reds</b>hift |
| SaaS <b>ap</b>ps | **Amazon AppFlow** | <b>Trig</b>ger: <b>o</b>n <b>dem</b>and / <b>sched</b>uled / <b>eve</b>nt; <b>fie</b>ld <b>mapp</b>ing, <b>filte</b>ring, <b>mask</b>ing, <b>valid</b>ation; <b>destin</b>ations S3, <b>Reds</b>hift, <b>Snowf</b>lake |
| <b>O</b>n-<b>pr</b>em <b>fi</b>le <b>syst</b>ems | **AWS DataSync** | <b>Age</b>nt <b>o</b>n-<b>pr</b>em, <b>sched</b>uled <b>tas</b>ks, <b>bandw</b>idth <b>throt</b>tling, <b>integ</b>rity <b>verifi</b>cation, <b>filt</b>ers |
| [<b>Had</b>oop](00-data-basics-for-beginners.md#apache-hadoop)/<b>Spa</b>rk <b>o</b>n <b>lar</b>ge <b>data</b>sets | **Amazon EMR** | <b>Rea</b>ds <b>fr</b>om S3 (EMR <b>Fi</b>le <b>Sys</b>tem [EMRFS]), [<b>Had</b>oop <b>Distri</b>buted <b>Fi</b>le <b>Sys</b>tem [HDFS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>hd</b>fs), [HBase](00-data-basics-for-beginners.md#apache-hbase) |
| <b>Sma</b>ll <b>cus</b>tom <b>pul</b>ls | **AWS Lambda** | <b>Sched</b>uled <b>wi</b>th EventBridge, ≤15 <b>m</b>in <b>runt</b>ime |
| <b>Da</b>ta <b>wareh</b>ouse <b>expo</b>rts | **Redshift `UNLOAD`** | <b>T</b>o S3 <b>i</b>n <b>Parq</b>uet, <b>partit</b>ioned, <b>para</b>llel |

**What DMS is.** DMS <b>i</b>s <b>a</b> <b>mana</b>ged <b>serv</b>ice <b>th</b>at <b>cop</b>ies <b>da</b>ta <b>betw</b>een <b>datab</b>ases (<b>a</b>nd <b>fr</b>om <b>datab</b>ases <b>in</b>to S3, <b>Kine</b>sis, <b>e</b>tc.), <b>ev</b>en <b>betw</b>een *<b>diffe</b>rent* <b>engi</b>nes (<b>Ora</b>cle → PostgreSQL). <b>I</b>t <b>h</b>as <b>thr</b>ee <b>mov</b>ing <b>par</b>ts: <b>a</b> **replication instance** (<b>t</b>he <b>ser</b>ver <b>th</b>at <b>do</b>es <b>t</b>he <b>copy</b>ing; <b>o</b>r DMS <b>Serve</b>rless, <b>whi</b>ch <b>siz</b>es <b>its</b>elf), **endpoints** (<b>conne</b>ction <b>sett</b>ings <b>f</b>or <b>sou</b>rce <b>a</b>nd <b>tar</b>get) <b>a</b>nd <b>a</b> **replication task** (<b>wh</b>at <b>t</b>o <b>co</b>py <b>a</b>nd <b>h</b>ow). <b>Ta</b>sk <b>typ</b>es: **full load** (<b>co</b>py <b>every</b>thing <b>on</b>ce), **CDC only** (<b>co</b>py <b>on</b>ly <b>chan</b>ges <b>fr</b>om <b>n</b>ow <b>o</b>n) <b>o</b>r **full load + CDC** (<b>co</b>py <b>every</b>thing, <b>th</b>en <b>ke</b>ep <b>i</b>n <b>sy</b>nc). CDC <b>wor</b>ks <b>b</b>y <b>read</b>ing <b>t</b>he <b>sou</b>rce <b>data</b>base's <b>transa</b>ction <b>l</b>og, <b>whi</b>ch <b>i</b>s <b>w</b>hy <b>t</b>he <b>l</b>og <b>mu</b>st <b>b</b>e <b>swit</b>ched <b>o</b>n (<b>s</b>ee <b>prerequ</b>isites <b>bel</b>ow).

**DMS details the exam likes:**
- **Components:** <b>replic</b>ation <b>inst</b>ance (<b>o</b>r DMS <b>Serve</b>rless), <b>sou</b>rce/<b>tar</b>get **endpoints**, **replication task**.
- **CDC prerequisites:** <b>t</b>he <b>sou</b>rce <b>mu</b>st <b>exp</b>ose <b>cha</b>nge <b>lo</b>gs. MySQL <b>nee</b>ds **binary logging with `binlog_format=ROW`**. <b>Ora</b>cle <b>nee</b>ds **supplemental logging**. PostgreSQL <b>nee</b>ds **logical replication**. SQL <b>Ser</b>ver <b>nee</b>ds <b>Micro</b>soft SQL <b>Ser</b>ver <b>Cha</b>nge <b>Da</b>ta <b>Capt</b>ure (MS-CDC)/MS-<b>Replic</b>ation.
- **DMS does light transforms only** (<b>ren</b>ame, <b>a</b>dd/<b>dr</b>op <b>colu</b>mns, <b>fil</b>ter <b>ro</b>ws). <b>Hea</b>vy <b>log</b>ic <b>go</b>es <b>downs</b>tream <b>i</b>n <b>Gl</b>ue/EMR.
- **S3 target**: <b>c</b>an <b>wri</b>te CSV <b>o</b>r **Parquet**; CDC <b>fil</b>es <b>la</b>nd <b>wi</b>th <b>a</b>n <b>opera</b>tion <b>col</b>umn (`I`/`U`/`D`), <b>whi</b>ch <b>y</b>ou <b>lat</b>er <b>mer</b>ge (<b>Iceb</b>erg `MERGE` <b>i</b>s <b>a</b> <b>gre</b>at <b>f</b>it).
- **DMS Schema Conversion** (<b>ins</b>ide DMS) <b>conv</b>erts <b>sche</b>mas <b>f</b>or <b>heterog</b>eneous <b>migra</b>tions. <b>T</b>he <b>stand</b>alone AWS <b>Sch</b>ema <b>Conve</b>rsion <b>To</b>ol (SCT) <b>i</b>s <b>n</b>o <b>lon</b>ger <b>i</b>n <b>sco</b>pe.

**Exam traps (batch ingestion).**
- SaaS <b>sou</b>rce (<b>Sales</b>force, ServiceNow, <b>Zend</b>esk), <b>n</b>o <b>co</b>de → **AppFlow**. <b>O</b>n-<b>pr</b>em NFS/SMB <b>fil</b>es → **DataSync**. <b>Part</b>ners <b>upl</b>oad <b>ov</b>er SFTP → **Transfer Family**. <b>Data</b>base <b>snap</b>shot + <b>chan</b>ges → **DMS**. <b>Operat</b>ional DB <b>t</b>o <b>Reds</b>hift <b>wi</b>th <b>n</b>o <b>pipe</b>line → **zero-ETL**.
- "CDC <b>fr</b>om MySQL <b>capt</b>ures <b>noth</b>ing" → <b>bin</b>ary <b>logg</b>ing <b>n</b>ot <b>s</b>et <b>t</b>o `ROW`. "CDC <b>fr</b>om <b>Ora</b>cle" → <b>supple</b>mental <b>logg</b>ing. DMS <b>on</b>ly <b>do</b>es <b>lig</b>ht <b>trans</b>forms; <b>hea</b>vy <b>log</b>ic → <b>Gl</b>ue/EMR.
- DMS CDC <b>fil</b>es <b>i</b>n S3 <b>car</b>ry `I`/`U`/`D` <b>opera</b>tion <b>cod</b>es; <b>app</b>ly <b>th</b>em <b>wi</b>th `MERGE` (<b>Iceb</b>erg) <b>rat</b>her <b>th</b>an <b>appen</b>ding <b>blin</b>dly.

### Consuming data APIs (skill 1.1.4)

**What it is.** <b>Ma</b>ny <b>da</b>ta <b>sour</b>ces <b>a</b>re <b>n</b>ot <b>fil</b>es <b>o</b>r <b>datab</b>ases <b>b</b>ut <b>w</b>eb APIs: <b>y</b>ou <b>se</b>nd <b>a</b>n HTTP <b>requ</b>est (`GET /orders?page=2`) <b>a</b>nd <b>g</b>et JSON <b>ba</b>ck. "<b>Consu</b>ming" <b>a</b>n API <b>i</b>n <b>a</b> <b>pipe</b>line <b>mea</b>ns <b>call</b>ing <b>i</b>t <b>repea</b>tedly <b>a</b>nd <b>saf</b>ely, <b>colle</b>cting <b>t</b>he <b>respo</b>nses <b>a</b>nd <b>stor</b>ing <b>th</b>em. <b>Anal</b>ogy: <b>a</b> <b>libra</b>rian <b>w</b>ho <b>on</b>ly <b>han</b>ds <b>o</b>ut <b>t</b>en <b>boo</b>ks <b>p</b>er <b>vis</b>it; <b>y</b>ou <b>mu</b>st <b>ke</b>ep <b>com</b>ing <b>ba</b>ck, <b>sh</b>ow <b>yo</b>ur <b>libr</b>ary <b>ca</b>rd, <b>a</b>nd <b>n</b>ot <b>b</b>e <b>ru</b>de <b>wh</b>en <b>to</b>ld <b>t</b>o <b>sl</b>ow <b>do</b>wn.

**What can go wrong, and why the list below exists.** <b>T</b>he API <b>nee</b>ds <b>creden</b>tials (<b>ke</b>ep <b>th</b>em <b>i</b>n <b>Secr</b>ets <b>Mana</b>ger). <b>Resu</b>lts <b>a</b>re <b>spl</b>it <b>in</b>to <b>pag</b>es (<b>y</b>ou <b>mu</b>st <b>lo</b>op). <b>T</b>he <b>ser</b>ver <b>lim</b>its <b>h</b>ow <b>fa</b>st <b>y</b>ou <b>c</b>an <b>ca</b>ll (<b>ra</b>te <b>lim</b>its, HTTP 429 "<b>t</b>oo <b>ma</b>ny <b>requ</b>ests"). <b>Yo</b>ur <b>j</b>ob <b>m</b>ay <b>fa</b>il <b>half</b>way <b>a</b>nd <b>b</b>e <b>retr</b>ied (<b>s</b>o <b>repe</b>ated <b>wri</b>tes <b>mu</b>st <b>n</b>ot <b>cre</b>ate <b>dupli</b>cates, <b>whi</b>ch <b>i</b>s *<b>idempo</b>tency*).

<b>Patt</b>ern: **EventBridge Scheduler → Lambda (or Glue Python shell) → call REST Application Programming Interface (API) → write raw JSON to S3 → crawler/Glue job.**

<b>Thi</b>ngs <b>t</b>o <b>han</b>dle:
- **Authentication:** <b>sto</b>re API <b>ke</b>ys/OAuth <b>secr</b>ets <b>i</b>n **[AWS Secrets Manager](00-data-basics-for-beginners.md#aws-secrets-manager)**, <b>nev</b>er <b>i</b>n <b>co</b>de <b>o</b>r <b>pla</b>in <b>enviro</b>nment <b>varia</b>bles.
- **Pagination:** <b>lo</b>op <b>thro</b>ugh <b>pag</b>es/<b>curs</b>ors. <b>I</b>f <b>i</b>t <b>m</b>ay <b>exc</b>eed 15 <b>minu</b>tes, <b>u</b>se <b>St</b>ep <b>Funct</b>ions (<b>lo</b>op <b>o</b>r <b>M</b>ap) <b>o</b>r <b>a</b> <b>Gl</b>ue <b>Pyt</b>hon <b>she</b>ll <b>j</b>ob.
- **Rate limits:** <b>expone</b>ntial <b>back</b>off <b>wi</b>th <b>jit</b>ter, <b>resp</b>ect `Retry-After`, <b>thro</b>ttle <b>wi</b>th SQS.
- **Idempotency:** <b>wri</b>te <b>ea</b>ch <b>pa</b>ge <b>t</b>o <b>a</b> <b>determi</b>nistic S3 <b>k</b>ey <b>s</b>o <b>retr</b>ies <b>d</b>on't <b>dupli</b>cate <b>da</b>ta.
- **SaaS with a built-in connector?** <b>Pre</b>fer **AppFlow**. <b>N</b>o <b>co</b>de <b>mea</b>ns <b>le</b>ss <b>operat</b>ional <b>over</b>head.

**Exam traps (APIs).** <b>Ke</b>ys <b>i</b>n <b>co</b>de <b>o</b>r <b>pla</b>in <b>enviro</b>nment <b>varia</b>bles → <b>wro</b>ng; <b>u</b>se **Secrets Manager**. API <b>ca</b>ll <b>m</b>ay <b>exc</b>eed 15 <b>m</b>in → <b>St</b>ep <b>Funct</b>ions <b>o</b>r <b>Gl</b>ue <b>Pyt</b>hon <b>she</b>ll, <b>n</b>ot <b>a</b> <b>sin</b>gle <b>Lam</b>bda. <b>Retr</b>ies <b>crea</b>ting <b>dupli</b>cates → <b>wri</b>te <b>t</b>o <b>a</b> <b>determi</b>nistic S3 <b>k</b>ey (<b>idemp</b>otent). SaaS <b>h</b>as <b>a</b> <b>bui</b>lt-<b>i</b>n <b>conne</b>ctor → **AppFlow**.

### Schedulers and event triggers (skills 1.1.5, 1.1.6)

**What they are.** <b>Somet</b>hing <b>h</b>as <b>t</b>o *<b>sta</b>rt* <b>ea</b>ch <b>pipe</b>line <b>r</b>un. <b>A</b> **scheduler** <b>sta</b>rts <b>i</b>t <b>a</b>t <b>a</b> <b>ti</b>me (<b>cr</b>on: "<b>eve</b>ry <b>d</b>ay <b>a</b>t 02:00"; <b>ra</b>te: "<b>eve</b>ry 5 <b>minu</b>tes"). <b>A</b>n **event trigger** <b>sta</b>rts <b>i</b>t <b>beca</b>use <b>somet</b>hing <b>happ</b>ened (<b>a</b> <b>fi</b>le <b>lan</b>ded <b>i</b>n S3). <b>Sched</b>ules <b>su</b>it <b>predic</b>table <b>batc</b>hes; <b>eve</b>nts <b>su</b>it "<b>proc</b>ess <b>i</b>t <b>a</b>s <b>so</b>on <b>a</b>s <b>i</b>t <b>arri</b>ves" <b>a</b>nd <b>avo</b>id <b>was</b>ted <b>emp</b>ty <b>ru</b>ns.

**How the options differ:**
- **EventBridge Scheduler** <b>i</b>s <b>t</b>he <b>mod</b>ern <b>sched</b>uler: <b>supp</b>orts <b>ti</b>me <b>zon</b>es, <b>o</b>ne-<b>ti</b>me <b>sched</b>ules, <b>flex</b>ible <b>wind</b>ows, <b>retr</b>ies <b>a</b>nd <b>a</b> <b>de</b>ad-<b>let</b>ter <b>que</b>ue, <b>a</b>nd <b>c</b>an <b>ca</b>ll <b>alm</b>ost <b>a</b>ny AWS API <b>dire</b>ctly.
- **Glue triggers** <b>sta</b>rt <b>Gl</b>ue <b>jo</b>bs/<b>craw</b>lers <b>o</b>n <b>a</b> <b>sche</b>dule, <b>o</b>n <b>dem</b>and, <b>o</b>r *<b>conditi</b>onally* ("<b>sta</b>rt <b>j</b>ob <b>B</b> <b>wh</b>en <b>j</b>ob <b>A</b> <b>succ</b>eeds"). **Crawler schedules** <b>ju</b>st <b>p</b>ut <b>a</b> <b>cr</b>on <b>o</b>n <b>t</b>he <b>craw</b>ler.
- **MWAA** <b>sched</b>ules <b>Airf</b>low DAGs (<b>a</b> DAG <b>i</b>s <b>a</b> <b>gra</b>ph <b>o</b>f <b>tas</b>ks <b>wi</b>th <b>depend</b>encies, <b>writ</b>ten <b>i</b>n <b>Pyt</b>hon).
- **Redshift scheduled queries** <b>r</b>un SQL <b>i</b>n <b>t</b>he <b>wareh</b>ouse <b>o</b>n <b>a</b> <b>sche</b>dule.

| <b>Mecha</b>nism | <b>U</b>se |
|---|---|
| **EventBridge Scheduler** | <b>Cr</b>on/<b>ra</b>te <b>sched</b>ules <b>wi</b>th <b>ti</b>me <b>zon</b>es, <b>o</b>ne-<b>ti</b>me <b>sched</b>ules, <b>retr</b>ies + <b>De</b>ad-<b>Let</b>ter <b>Que</b>ue (DLQ); <b>c</b>an <b>tar</b>get <b>alm</b>ost <b>a</b>ny AWS API |
| **EventBridge rules (schedule)** | <b>Old</b>er <b>w</b>ay <b>t</b>o <b>sche</b>dule; <b>sti</b>ll <b>val</b>id |
| **Glue triggers** | <b>Sched</b>uled, <b>o</b>n-<b>dem</b>and, <b>o</b>r <b>condit</b>ional (<b>sta</b>rt <b>j</b>ob <b>B</b> <b>wh</b>en <b>j</b>ob <b>A</b> <b>succ</b>eeds) |
| **Crawler schedules** | <b>Cr</b>on <b>sche</b>dule <b>o</b>n <b>t</b>he <b>craw</b>ler <b>its</b>elf |
| **MWAA (Airflow)** | `schedule` <b>o</b>n <b>a</b> <b>Dire</b>cted <b>Acyc</b>lic <b>Gra</b>ph (DAG); <b>be</b>st <b>wh</b>en <b>t</b>he <b>pipe</b>line <b>i</b>s <b>alre</b>ady <b>Airf</b>low |
| **Redshift scheduled queries** | <b>R</b>un SQL <b>o</b>n <b>a</b> <b>sche</b>dule (<b>Reds</b>hift <b>Da</b>ta API <b>und</b>er <b>t</b>he <b>ho</b>od) |

**S3 Event Notifications vs EventBridge:**

<b>Bo</b>th <b>te</b>ll <b>y</b>ou "<b>a</b>n <b>obj</b>ect <b>w</b>as <b>crea</b>ted/<b>dele</b>ted <b>i</b>n <b>th</b>is <b>buc</b>ket". S3 <b>Eve</b>nt <b>Notific</b>ations <b>i</b>s <b>t</b>he <b>orig</b>inal, <b>sim</b>ple <b>mecha</b>nism: S3 <b>pus</b>hes <b>a</b> <b>mess</b>age <b>stra</b>ight <b>t</b>o <b>o</b>ne <b>Lam</b>bda <b>func</b>tion, SQS <b>que</b>ue <b>o</b>r SNS <b>top</b>ic. <b>Send</b>ing S3 <b>eve</b>nts <b>t</b>o EventBridge <b>inst</b>ead <b>pu</b>ts <b>th</b>em <b>o</b>n <b>a</b>n <b>eve</b>nt <b>b</b>us <b>whe</b>re <b>rul</b>es <b>c</b>an <b>fil</b>ter <b>o</b>n <b>ri</b>ch <b>cont</b>ent <b>a</b>nd <b>f</b>an <b>o</b>ut <b>t</b>o <b>ma</b>ny <b>targ</b>ets, <b>a</b>nd <b>eve</b>nts <b>c</b>an <b>b</b>e <b>arch</b>ived <b>a</b>nd <b>repl</b>ayed. <b>Pi</b>ck <b>t</b>he <b>sim</b>ple <b>opt</b>ion <b>wh</b>en <b>o</b>ne <b>tar</b>get <b>a</b>nd <b>pre</b>fix/<b>suf</b>fix <b>filte</b>ring <b>i</b>s <b>eno</b>ugh.

| | S3 <b>Eve</b>nt <b>Notific</b>ations | S3 → EventBridge |
|---|---|---|
| <b>Targ</b>ets | <b>Lam</b>bda, SQS, SNS | 20+ <b>targ</b>ets (<b>St</b>ep <b>Funct</b>ions, <b>Gl</b>ue <b>workf</b>lows <b>v</b>ia API, <b>Kine</b>sis, <b>e</b>tc.) |
| <b>Filte</b>ring | <b>Pre</b>fix/<b>suf</b>fix <b>on</b>ly | <b>Ri</b>ch <b>cont</b>ent <b>filte</b>ring (<b>obj</b>ect <b>si</b>ze, <b>k</b>ey <b>patt</b>erns, <b>meta</b>data) |
| <b>Mult</b>iple <b>targ</b>ets <b>f</b>or <b>sa</b>me <b>eve</b>nt | <b>Limi</b>ted (<b>overla</b>pping <b>pref</b>ixes <b>n</b>ot <b>allo</b>wed) | <b>Ma</b>ny <b>rul</b>es <b>o</b>n <b>t</b>he <b>sa</b>me <b>eve</b>nt |
| <b>Arch</b>ive & <b>rep</b>lay | ❌ | ✅ |

> <b>Ru</b>le <b>o</b>f <b>thu</b>mb: <b>o</b>ne <b>sim</b>ple <b>tar</b>get → S3 <b>Eve</b>nt <b>Notifi</b>cation. <b>Comp</b>lex <b>filte</b>ring, <b>mult</b>iple <b>consu</b>mers, <b>o</b>r <b>star</b>ting <b>St</b>ep <b>Funct</b>ions <b>dire</b>ctly → **EventBridge**.

**Crawler-specific trick:** <b>inst</b>ead <b>o</b>f <b>r</b>e-<b>craw</b>ling <b>a</b> <b>hu</b>ge <b>buc</b>ket <b>o</b>n <b>a</b> <b>sche</b>dule, <b>u</b>se **S3 event-mode crawlers** (S3 <b>eve</b>nts → SQS → <b>craw</b>ler <b>cra</b>wls <b>on</b>ly <b>chan</b>ged <b>pref</b>ixes).

**Exam traps (schedulers and triggers).** "<b>O</b>ne <b>sim</b>ple <b>tar</b>get, <b>pre</b>fix/<b>suf</b>fix <b>fil</b>ter" → S3 <b>Eve</b>nt <b>Notifi</b>cation. "<b>Fil</b>ter <b>o</b>n <b>meta</b>data, <b>ma</b>ny <b>targ</b>ets, <b>sta</b>rt <b>St</b>ep <b>Funct</b>ions, <b>arch</b>ive/<b>rep</b>lay" → **EventBridge**. "<b>R</b>e-<b>cra</b>wl <b>a</b> <b>hu</b>ge <b>buc</b>ket <b>chea</b>ply" → **S3 event-mode crawler**. "<b>Sta</b>rt <b>j</b>ob <b>B</b> <b>on</b>ly <b>wh</b>en <b>j</b>ob <b>A</b> <b>succ</b>eeds" → **Glue conditional trigger** (<b>o</b>r <b>a</b> <b>work</b>flow).

### Calling Lambda from Kinesis (skill 1.1.7)

**What it is.** AWS <b>Lam</b>bda <b>ru</b>ns <b>yo</b>ur <b>co</b>de <b>with</b>out <b>serv</b>ers. <b>T</b>o <b>proc</b>ess <b>a</b> <b>Kine</b>sis <b>str</b>eam <b>wi</b>th <b>Lam</b>bda <b>y</b>ou <b>cre</b>ate <b>a</b>n **event source mapping**: <b>a</b> <b>sma</b>ll AWS-<b>mana</b>ged <b>pol</b>ler <b>th</b>at <b>rea</b>ds <b>batc</b>hes <b>o</b>f <b>reco</b>rds <b>fr</b>om <b>ea</b>ch <b>sha</b>rd <b>a</b>nd <b>invo</b>kes <b>yo</b>ur <b>func</b>tion <b>wi</b>th <b>th</b>em. <b>Y</b>ou <b>wri</b>te <b>on</b>ly <b>t</b>he <b>hand</b>ler; AWS <b>do</b>es <b>t</b>he <b>poll</b>ing, <b>checkpo</b>inting <b>a</b>nd <b>scal</b>ing.

**Why the settings matter.** <b>A</b> <b>sha</b>rd <b>i</b>s <b>a</b>n <b>orde</b>red <b>la</b>ne, <b>s</b>o <b>Lam</b>bda <b>proce</b>sses <b>o</b>ne <b>bat</b>ch <b>p</b>er <b>sha</b>rd <b>a</b>t <b>a</b> <b>ti</b>me (<b>unl</b>ess <b>y</b>ou <b>rai</b>se <b>t</b>he <b>parallel</b>ization <b>fac</b>tor). <b>I</b>f <b>yo</b>ur <b>func</b>tion <b>thr</b>ows <b>a</b>n <b>err</b>or <b>o</b>n <b>a</b> <b>bat</b>ch, <b>Lam</b>bda <b>retr</b>ies *<b>t</b>he <b>sa</b>me <b>bat</b>ch* <b>t</b>o <b>pres</b>erve <b>ord</b>er, <b>s</b>o <b>a</b> <b>sin</b>gle <b>malfo</b>rmed "<b>poi</b>son" <b>rec</b>ord <b>c</b>an <b>sta</b>ll <b>t</b>he <b>who</b>le <b>sha</b>rd <b>unt</b>il <b>t</b>he <b>da</b>ta <b>expi</b>res. <b>Mo</b>st <b>o</b>f <b>t</b>he <b>sett</b>ings <b>bel</b>ow <b>exi</b>st <b>t</b>o <b>bat</b>ch <b>effici</b>ently, <b>sca</b>le, <b>a</b>nd <b>cont</b>ain <b>th</b>at <b>fail</b>ure <b>mo</b>de.

<b>Lam</b>bda <b>rea</b>ds KDS <b>thro</b>ugh <b>a</b>n **event source mapping** (<b>Lam</b>bda <b>pol</b>ls <b>t</b>he <b>str</b>eam; <b>y</b>ou <b>d</b>on't <b>wri</b>te <b>poll</b>ing <b>co</b>de).

| <b>Sett</b>ing | <b>Wh</b>at <b>i</b>t <b>do</b>es | <b>Ex</b>am <b>u</b>se |
|---|---|---|
| **Batch size** | <b>Reco</b>rds <b>p</b>er <b>invoc</b>ation (<b>u</b>p <b>t</b>o 10,000) | <b>Big</b>ger = <b>few</b>er <b>invoca</b>tions, <b>mo</b>re <b>effic</b>ient |
| **Batch window** | <b>Wa</b>it <b>u</b>p <b>t</b>o <b>N</b> <b>seco</b>nds (≤300) <b>t</b>o <b>fi</b>ll <b>a</b> <b>bat</b>ch | <b>Red</b>uce <b>invoca</b>tions <b>f</b>or <b>l</b>ow-<b>traf</b>fic <b>stre</b>ams |
| **Parallelization factor** | 1–10 <b>concu</b>rrent <b>batc</b>hes **per shard** | <b>Incr</b>ease <b>throu</b>ghput **without adding shards** (<b>orde</b>ring <b>ke</b>pt <b>p</b>er <b>parti</b>tion <b>k</b>ey) |
| **Starting position** | `TRIM_HORIZON` (<b>old</b>est), `LATEST`, `AT_TIMESTAMP` | <b>Repro</b>cess <b>fr</b>om <b>t</b>he <b>begin</b>ning <b>wi</b>th `TRIM_HORIZON` |
| **Bisect batch on function error** | <b>Spl</b>its <b>a</b> <b>fail</b>ing <b>bat</b>ch <b>i</b>n <b>ha</b>lf <b>t</b>o <b>isol</b>ate <b>a</b> <b>b</b>ad <b>rec</b>ord | "<b>O</b>ne <b>poi</b>son <b>rec</b>ord <b>blo</b>cks <b>t</b>he <b>sha</b>rd" |
| **Maximum retry attempts / maximum record age** | <b>St</b>op <b>retr</b>ying <b>o</b>ld/<b>fail</b>ing <b>reco</b>rds | <b>Prev</b>ent <b>a</b> <b>sha</b>rd <b>fr</b>om <b>bei</b>ng <b>stu</b>ck <b>fore</b>ver |
| **On-failure destination** | <b>Se</b>nd <b>meta</b>data <b>o</b>f <b>fai</b>led <b>batc</b>hes <b>t</b>o SQS/SNS | <b>Ke</b>ep <b>proce</b>ssing, <b>insp</b>ect <b>fail</b>ures <b>lat</b>er |
| **Tumbling windows** | <b>Aggre</b>gate <b>sta</b>te <b>acr</b>oss <b>invoca</b>tions (<b>u</b>p <b>t</b>o 15 <b>m</b>in) | <b>Sim</b>ple **stateful** <b>aggreg</b>ations <b>i</b>n <b>Lam</b>bda |
| **Enhanced fan-out consumer** | <b>Dedic</b>ated <b>throu</b>ghput <b>f</b>or <b>th</b>is <b>Lam</b>bda | <b>Lam</b>bda <b>i</b>s <b>o</b>ne <b>o</b>f <b>seve</b>ral <b>consu</b>mers |

> ⚠️ <b>B</b>y <b>defa</b>ult, <b>a</b> <b>fai</b>led <b>bat</b>ch <b>i</b>s **retried until it succeeds or the data expires**, <b>a</b>nd <b>t</b>he <b>sha</b>rd <b>i</b>s **blocked** <b>meanw</b>hile. <b>Exp</b>ect <b>a</b> <b>ques</b>tion <b>whe</b>re <b>t</b>he <b>f</b>ix <b>i</b>s <b>bis</b>ect-<b>o</b>n-<b>err</b>or + <b>m</b>ax <b>retr</b>ies + <b>o</b>n-<b>fail</b>ure <b>destin</b>ation.

**Exam traps (Lambda and Kinesis).** <b>Ne</b>ed <b>mo</b>re <b>throu</b>ghput <b>with</b>out <b>resha</b>rding → **parallelization factor** (≤10, <b>orde</b>ring <b>ke</b>pt <b>p</b>er <b>parti</b>tion <b>k</b>ey). <b>O</b>ne <b>b</b>ad <b>rec</b>ord <b>blo</b>cks <b>t</b>he <b>sha</b>rd → **bisect batch on error + maximum retry attempts / record age + on-failure destination**. <b>Repro</b>cess <b>every</b>thing → <b>star</b>ting <b>posi</b>tion `TRIM_HORIZON`. <b>Sim</b>ple <b>p</b>er-<b>win</b>dow <b>cou</b>nts <b>i</b>n <b>Lam</b>bda → **tumbling windows**. <b>Lam</b>bda <b>i</b>s <b>o</b>ne <b>o</b>f <b>seve</b>ral <b>consu</b>mers <b>a</b>nd <b>th</b>ey <b>sl</b>ow <b>ea</b>ch <b>oth</b>er → **enhanced fan-out consumer**.

### IP allowlists for data sources (skill 1.1.8)

**What it is.** <b>Ma</b>ny <b>exte</b>rnal <b>syst</b>ems (<b>a</b> <b>part</b>ner's <b>data</b>base, <b>a</b> SaaS API, <b>a</b>n <b>o</b>n-<b>pr</b>em <b>fire</b>wall) <b>on</b>ly <b>acc</b>ept <b>connec</b>tions <b>fr</b>om <b>a</b> <b>sho</b>rt <b>li</b>st <b>o</b>f <b>appr</b>oved IP <b>addre</b>sses, <b>li</b>ke <b>a</b> <b>boun</b>cer <b>wi</b>th <b>a</b> <b>gue</b>st <b>li</b>st. <b>T</b>he <b>prob</b>lem <b>i</b>n AWS <b>i</b>s <b>th</b>at <b>Lam</b>bda <b>a</b>nd <b>Gl</b>ue <b>norm</b>ally <b>ca</b>ll <b>o</b>ut <b>fr</b>om *<b>ran</b>dom* AWS <b>addre</b>sses <b>th</b>at <b>cha</b>nge, <b>s</b>o <b>y</b>ou <b>can</b>not <b>p</b>ut <b>th</b>em <b>o</b>n <b>a</b> <b>gue</b>st <b>li</b>st. <b>T</b>he <b>f</b>ix <b>i</b>s <b>t</b>o <b>for</b>ce <b>traf</b>fic <b>o</b>ut <b>thro</b>ugh <b>o</b>ne <b>fix</b>ed <b>addr</b>ess <b>y</b>ou <b>cont</b>rol.

**How it works.** <b>P</b>ut <b>t</b>he <b>j</b>ob <b>i</b>n <b>a</b> <b>priv</b>ate <b>sub</b>net <b>o</b>f <b>yo</b>ur VPC (<b>yo</b>ur <b>o</b>wn <b>priv</b>ate <b>netw</b>ork <b>ins</b>ide AWS). <b>Rou</b>te <b>i</b>ts <b>inte</b>rnet <b>traf</b>fic <b>thro</b>ugh <b>a</b> **NAT gateway**, <b>a</b> <b>mana</b>ged <b>dev</b>ice <b>th</b>at <b>rewr</b>ites <b>t</b>he <b>sou</b>rce <b>addr</b>ess <b>t</b>o <b>i</b>ts <b>o</b>wn <b>fix</b>ed **Elastic IP**. <b>Gi</b>ve <b>th</b>at <b>sin</b>gle <b>Elas</b>tic IP <b>t</b>o <b>t</b>he <b>part</b>ner.

<b>Com</b>mon <b>scen</b>ario: <b>a</b>n **external** <b>data</b>base <b>o</b>r API <b>on</b>ly <b>acce</b>pts <b>connec</b>tions <b>fr</b>om <b>appr</b>oved IP <b>addre</b>sses.

- AWS <b>serv</b>ices <b>i</b>n <b>a</b> [<b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud [VPC]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>v</b>pc) (<b>Gl</b>ue <b>jo</b>bs, <b>Lam</b>bda, EMR, ECS) <b>rea</b>ch <b>t</b>he <b>inte</b>rnet <b>thro</b>ugh <b>a</b> **Network Address Translation (NAT) gateway**. <b>Gi</b>ve <b>t</b>he <b>part</b>ner <b>t</b>he **NAT gateway's Elastic IP** <b>t</b>o <b>allow</b>list. <b>Th</b>is <b>giv</b>es <b>a</b> <b>fix</b>ed, <b>kno</b>wn IP.
- <b>Lam</b>bda/<b>Gl</b>ue **without** <b>a</b> VPC <b>us</b>es <b>ran</b>dom AWS <b>Inte</b>rnet <b>Prot</b>ocol <b>addre</b>sses (IPs), <b>whi</b>ch <b>c</b>an't <b>b</b>e <b>reli</b>ably <b>allowl</b>isted.
- <b>Inbo</b>und <b>allowl</b>isting <b>t</b>o *<b>yo</b>ur* <b>resou</b>rces: <b>secu</b>rity <b>gro</b>ups (<b>stat</b>eful) <b>o</b>r <b>netw</b>ork <b>Acc</b>ess <b>Cont</b>rol <b>Lis</b>ts [ACLs] (<b>state</b>less). <b>F</b>or AWS <b>serv</b>ices <b>th</b>at <b>conn</b>ect *<b>t</b>o* <b>yo</b>ur <b>resou</b>rces (<b>e</b>.<b>g</b>., <b>Fire</b>hose → <b>Reds</b>hift/<b>Spl</b>unk, [QuickSight](00-data-basics-for-beginners.md#amazon-quicksight) → RDS), <b>all</b>ow <b>th</b>at <b>serv</b>ice's **published IP ranges / Classless Inter-Domain Routing (CIDR) for the Region**.
- **Glue JDBC connections** <b>r</b>un <b>i</b>n <b>yo</b>ur VPC <b>sub</b>net. <b>T</b>he <b>secu</b>rity <b>gro</b>up <b>nee</b>ds <b>a</b> **self-referencing inbound rule (all Transmission Control Protocol [TCP])** <b>s</b>o <b>Gl</b>ue <b>work</b>ers <b>c</b>an <b>ta</b>lk <b>t</b>o <b>ea</b>ch <b>oth</b>er, <b>a</b>nd <b>t</b>he <b>sub</b>net <b>nee</b>ds <b>a</b> <b>rou</b>te <b>t</b>o <b>t</b>he <b>da</b>ta <b>sou</b>rce (<b>o</b>r <b>a</b> NAT <b>gate</b>way / VPC <b>endp</b>oint <b>f</b>or S3).

**Exam traps (IP allowlists).** "<b>Exte</b>rnal <b>sys</b>tem <b>on</b>ly <b>all</b>ows <b>kno</b>wn IPs" → <b>j</b>ob <b>i</b>n VPC <b>priv</b>ate <b>sub</b>net + **NAT gateway Elastic IP**. <b>Lam</b>bda/<b>Gl</b>ue *<b>with</b>out* <b>a</b> VPC <b>can</b>not <b>b</b>e <b>reli</b>ably <b>allowl</b>isted. <b>Gl</b>ue JDBC <b>can</b>not <b>rea</b>ch <b>t</b>he <b>data</b>base → <b>che</b>ck <b>t</b>he **self-referencing security group rule** <b>a</b>nd <b>t</b>he <b>rou</b>te.

### Throttling and rate limits (skill 1.1.9)

**What it is.** <b>Eve</b>ry <b>serv</b>ice <b>ca</b>ps <b>h</b>ow <b>fa</b>st <b>y</b>ou <b>c</b>an <b>ca</b>ll <b>i</b>t, <b>t</b>o <b>prot</b>ect <b>its</b>elf <b>a</b>nd <b>oth</b>er <b>custo</b>mers. <b>Wh</b>en <b>y</b>ou <b>exc</b>eed <b>t</b>he <b>c</b>ap <b>y</b>ou <b>g</b>et <b>a</b> *<b>throt</b>tling* <b>err</b>or (`ProvisionedThroughputExceededException`, `ThrottlingException`, HTTP 429). <b>I</b>t <b>i</b>s <b>n</b>ot <b>a</b> <b>fail</b>ure <b>o</b>f <b>t</b>he <b>serv</b>ice; <b>i</b>t <b>i</b>s <b>t</b>he <b>serv</b>ice <b>say</b>ing "<b>sl</b>ow <b>do</b>wn." <b>Anal</b>ogy: <b>a</b> <b>turns</b>tile <b>th</b>at <b>le</b>ts <b>N</b> <b>peo</b>ple <b>p</b>er <b>sec</b>ond <b>thro</b>ugh.

**The standard medicine** <b>i</b>s <b>t</b>he <b>sa</b>me <b>every</b>where: <b>ret</b>ry <b>wi</b>th **exponential backoff** (<b>wa</b>it 1 <b>s</b>, <b>th</b>en 2, 4, 8...) <b>pl</b>us **jitter** (<b>a</b> <b>ran</b>dom <b>ext</b>ra <b>del</b>ay <b>s</b>o <b>thous</b>ands <b>o</b>f <b>clie</b>nts <b>d</b>o <b>n</b>ot <b>a</b>ll <b>ret</b>ry <b>a</b>t <b>t</b>he <b>sa</b>me <b>inst</b>ant), <b>se</b>nd <b>requ</b>ests <b>i</b>n **batches**, <b>a</b>dd <b>a</b> **queue** (SQS) <b>t</b>o <b>smo</b>oth <b>spi</b>kes, <b>a</b>nd <b>rai</b>se <b>capa</b>city <b>o</b>r <b>quo</b>tas. <b>T</b>he <b>tab</b>le <b>lis</b>ts <b>wh</b>at <b>i</b>s <b>spec</b>ific <b>t</b>o <b>ea</b>ch <b>serv</b>ice.

| <b>Sou</b>rce | <b>Symp</b>tom | <b>Fix</b>es |
|---|---|---|
| **DynamoDB** | `ProvisionedThroughputExceededException`, `ThrottlingException` | <b>O</b>n-<b>dem</b>and <b>mo</b>de <b>o</b>r <b>au</b>to <b>scal</b>ing, <b>bet</b>ter <b>parti</b>tion <b>k</b>ey (<b>avo</b>id <b>h</b>ot <b>ke</b>ys), `BatchWriteItem` <b>wi</b>th <b>retr</b>ies <b>o</b>f `UnprocessedItems`, <b>expone</b>ntial <b>back</b>off, SQS <b>buf</b>fer <b>i</b>n <b>fro</b>nt, DynamoDB <b>Accele</b>rator (DAX) <b>f</b>or <b>re</b>ad-<b>hea</b>vy <b>traf</b>fic |
| **RDS / Aurora** | "<b>T</b>oo <b>ma</b>ny <b>connec</b>tions" <b>fr</b>om <b>ma</b>ny <b>Lamb</b>das | **RDS Proxy** (<b>conne</b>ction <b>pool</b>ing), <b>rese</b>rved <b>concur</b>rency <b>t</b>o <b>c</b>ap <b>Lam</b>bda, <b>re</b>ad <b>repl</b>icas <b>f</b>or <b>rea</b>ds |
| **Kinesis** | `ProvisionedThroughputExceededException` <b>o</b>n <b>p</b>ut <b>o</b>r <b>g</b>et | <b>Mo</b>re <b>sha</b>rds / <b>o</b>n-<b>dem</b>and, <b>hi</b>gh-<b>cardin</b>ality <b>parti</b>tion <b>k</b>ey, `PutRecords` <b>batc</b>hing, KPL <b>aggreg</b>ation, <b>enha</b>nced <b>f</b>an-<b>o</b>ut <b>f</b>or <b>read</b>ers |
| **Any AWS API** | `ThrottlingException`, `Rate exceeded` | <b>Soft</b>ware <b>Develo</b>pment <b>K</b>it (SDK) <b>retr</b>ies <b>wi</b>th **exponential backoff and jitter**, <b>requ</b>est <b>quo</b>ta <b>incr</b>ease |
| **External APIs** | HTTP 429 | <b>Back</b>off, <b>hon</b>or `Retry-After`, <b>que</b>ue <b>requ</b>ests <b>i</b>n SQS, <b>lim</b>it <b>concur</b>rency |

**Exam traps (throttling).** <b>Ma</b>ny <b>Lamb</b>das <b>exha</b>ust RDS <b>connec</b>tions → **RDS Proxy** (<b>pool</b>ing) <b>a</b>nd/<b>o</b>r <b>rese</b>rved <b>concur</b>rency. DynamoDB <b>throt</b>tled <b>wi</b>th <b>spi</b>ky <b>traf</b>fic → **on-demand mode**, <b>bet</b>ter <b>k</b>ey, SQS <b>buf</b>fer, DAX <b>f</b>or <b>rea</b>ds. "<b>Ra</b>te <b>exce</b>eded" <b>fr</b>om <b>a</b>ny AWS API → SDK <b>retr</b>ies <b>wi</b>th <b>back</b>off + <b>jit</b>ter, <b>requ</b>est <b>a</b> <b>quo</b>ta <b>incr</b>ease.

### Fan-in and fan-out (skill 1.1.10)

**What they are.** **Fan-in** <b>i</b>s <b>ma</b>ny <b>send</b>ers <b>feed</b>ing <b>o</b>ne <b>pi</b>pe (<b>thous</b>ands <b>o</b>f IoT <b>devi</b>ces → <b>o</b>ne <b>str</b>eam). **Fan-out** <b>i</b>s <b>o</b>ne <b>str</b>eam <b>feed</b>ing <b>ma</b>ny <b>indepe</b>ndent <b>recei</b>vers (<b>t</b>he <b>sa</b>me <b>cli</b>ck <b>str</b>eam <b>go</b>es <b>t</b>o <b>a</b>n <b>aler</b>ting <b>a</b>pp, <b>a</b> <b>da</b>ta <b>la</b>ke <b>loa</b>der <b>a</b>nd <b>a</b> <b>sea</b>rch <b>ind</b>ex). <b>F</b>an-<b>o</b>ut <b>i</b>s <b>ha</b>rd <b>beca</b>use <b>recei</b>vers <b>sha</b>re <b>t</b>he <b>pi</b>pe's <b>re</b>ad <b>capa</b>city <b>unl</b>ess <b>t</b>he <b>serv</b>ice <b>giv</b>es <b>ea</b>ch <b>i</b>ts <b>o</b>wn <b>la</b>ne.

- **Fan-in:** <b>ma</b>ny <b>produ</b>cers → <b>o</b>ne <b>str</b>eam (<b>thous</b>ands <b>o</b>f <b>devi</b>ces → <b>o</b>ne KDS <b>str</b>eam <b>o</b>r <b>Fire</b>hose <b>str</b>eam). <b>Al</b>so <b>ma</b>ny <b>stre</b>ams → <b>o</b>ne <b>destin</b>ation (<b>seve</b>ral <b>Fire</b>hose <b>stre</b>ams <b>in</b>to <b>o</b>ne <b>buc</b>ket <b>wi</b>th <b>diffe</b>rent <b>pref</b>ixes).
- **Fan-out:** <b>o</b>ne <b>str</b>eam → <b>ma</b>ny <b>consu</b>mers:
  - **KDS enhanced fan-out**: <b>ea</b>ch <b>cons</b>umer <b>ge</b>ts <b>dedic</b>ated 2 MB/<b>s</b> <b>p</b>er <b>sha</b>rd.
  - **SNS → multiple SQS queues** (<b>clas</b>sic <b>p</b>ub/<b>s</b>ub <b>f</b>an-<b>o</b>ut <b>wi</b>th <b>buffe</b>ring <b>p</b>er <b>cons</b>umer).
  - **EventBridge** <b>ru</b>le <b>wi</b>th <b>seve</b>ral <b>targ</b>ets, <b>o</b>r <b>seve</b>ral <b>rul</b>es <b>o</b>n <b>t</b>he <b>sa</b>me <b>eve</b>nt.
  - **MSK consumer groups**: <b>ea</b>ch <b>gro</b>up <b>rea</b>ds <b>t</b>he <b>fu</b>ll <b>top</b>ic <b>indepen</b>dently.
- **Firehose** <b>deli</b>vers <b>t</b>o **one destination per stream**. <b>T</b>o <b>f</b>an <b>o</b>ut, <b>p</b>ut KDS <b>fir</b>st <b>a</b>nd <b>att</b>ach <b>mult</b>iple <b>Fire</b>hose <b>stre</b>ams.

```
              ┌──► Lambda (real-time alerts)          [enhanced fan-out]
Producers ──► KDS ──► Firehose ──► S3 (Parquet) ──► Athena
              └──► Managed Service for Apache Flink ──► OpenSearch dashboards
```

**Exam traps (fan-out).** <b>Fire</b>hose <b>h</b>as <b>o</b>ne <b>destin</b>ation <b>p</b>er <b>str</b>eam → <b>t</b>o <b>fe</b>ed <b>seve</b>ral, <b>p</b>ut **KDS in front** <b>a</b>nd <b>att</b>ach <b>seve</b>ral <b>Fire</b>hose <b>stre</b>ams. <b>Seve</b>ral SQS <b>que</b>ues <b>ea</b>ch <b>need</b>ing <b>eve</b>ry <b>mess</b>age → **SNS → SQS** <b>f</b>an-<b>o</b>ut. <b>Consu</b>mers <b>slow</b>ing <b>ea</b>ch <b>oth</b>er <b>o</b>n <b>o</b>ne <b>sha</b>rd → **enhanced fan-out**.

### Replayability (skill 1.1.11)

**Why it matters.** <b>Pipel</b>ines <b>ha</b>ve <b>bu</b>gs. <b>I</b>f <b>y</b>ou <b>fi</b>nd <b>a</b> <b>transfo</b>rmation <b>b</b>ug <b>aft</b>er <b>a</b> <b>we</b>ek, <b>y</b>ou <b>ne</b>ed <b>t</b>o <b>r</b>e-<b>r</b>un <b>th</b>at <b>we</b>ek <b>wi</b>th <b>t</b>he <b>fix</b>ed <b>co</b>de, <b>a</b>nd <b>th</b>at <b>i</b>s <b>on</b>ly <b>poss</b>ible <b>i</b>f <b>t</b>he <b>orig</b>inal <b>inp</b>ut <b>sti</b>ll <b>exi</b>sts <b>somew</b>here. <b>Replaya</b>bility <b>i</b>s "<b>c</b>an <b>I</b> <b>rew</b>ind <b>a</b>nd <b>proc</b>ess <b>t</b>he <b>pa</b>st <b>aga</b>in?" <b>Anal</b>ogy: <b>a</b> <b>reco</b>rded TV <b>sh</b>ow <b>y</b>ou <b>c</b>an <b>r</b>e-<b>wat</b>ch <b>ver</b>sus <b>a</b> <b>li</b>ve <b>broad</b>cast <b>th</b>at <b>i</b>s <b>go</b>ne <b>on</b>ce <b>air</b>ed.

<b>Replaya</b>bility = <b>t</b>he <b>abil</b>ity <b>t</b>o **re-run ingestion/processing over past data** <b>aft</b>er <b>a</b> <b>b</b>ug <b>f</b>ix, <b>a</b> <b>sch</b>ema <b>cha</b>nge, <b>o</b>r <b>a</b> <b>n</b>ew <b>cons</b>umer.

| <b>Mecha</b>nism | <b>Rep</b>lay <b>win</b>dow |
|---|---|
| **KDS** | <b>Reten</b>tion <b>u</b>p <b>t</b>o 365 <b>da</b>ys. <b>N</b>ew <b>cons</b>umer <b>c</b>an <b>sta</b>rt <b>a</b>t `TRIM_HORIZON` <b>o</b>r `AT_TIMESTAMP`. |
| **MSK** | <b>Top</b>ic <b>reten</b>tion (<b>ti</b>me <b>o</b>r <b>si</b>ze <b>bas</b>ed); <b>res</b>et <b>cons</b>umer <b>gro</b>up <b>offs</b>ets |
| **S3 raw/bronze zone** | <b>Indef</b>inite. **Keep the immutable raw copy** <b>a</b>nd <b>rebu</b>ild <b>downs</b>tream <b>tab</b>les. |
| **EventBridge archive** | <b>Arch</b>ive <b>eve</b>nts, <b>th</b>en <b>rep</b>lay <b>t</b>o <b>a</b> <b>b</b>us |
| **Glue job bookmarks** | <b>Res</b>et <b>t</b>he <b>book</b>mark <b>t</b>o <b>repro</b>cess <b>every</b>thing |
| **DynamoDB Streams** | 24 <b>h</b> <b>on</b>ly (<b>u</b>se KDS <b>f</b>or DynamoDB <b>f</b>or <b>lon</b>ger) |
| **Firehose / SQS** | ❌ <b>n</b>o <b>rep</b>lay <b>on</b>ce <b>deliv</b>ered/<b>dele</b>ted |

> <b>Des</b>ign <b>princ</b>iple: **land raw data unchanged first, then transform.** <b>I</b>t's <b>t</b>he <b>saf</b>est <b>rep</b>lay <b>stra</b>tegy <b>a</b>nd <b>a</b> <b>com</b>mon <b>corr</b>ect <b>ans</b>wer.

**Exam traps (replay).** "<b>Repro</b>cess <b>la</b>st <b>mon</b>th <b>aft</b>er <b>a</b> <b>b</b>ug <b>f</b>ix" → <b>r</b>aw <b>co</b>py <b>i</b>n S3 <b>o</b>r KDS/MSK <b>reten</b>tion (<b>nev</b>er <b>Fire</b>hose <b>o</b>r SQS <b>alo</b>ne). "<b>Rep</b>lay <b>eve</b>nts <b>t</b>o <b>a</b> <b>n</b>ew <b>tar</b>get" → **EventBridge archive and replay**. DynamoDB <b>Stre</b>ams <b>on</b>ly <b>kee</b>ps **24 h**.

### Stateful vs stateless (skill 1.1.12)

**What it means.** <b>A</b> *<b>state</b>less* <b>st</b>ep <b>loo</b>ks <b>a</b>t <b>o</b>ne <b>rec</b>ord <b>a</b>nd <b>deci</b>des <b>alo</b>ne (<b>upper</b>case <b>th</b>is <b>na</b>me, <b>dr</b>op <b>t</b>he <b>fie</b>ld). <b>A</b> *<b>stat</b>eful* <b>st</b>ep <b>mu</b>st **remember** <b>somet</b>hing <b>betw</b>een <b>reco</b>rds: "<b>h</b>ow <b>ma</b>ny <b>cli</b>cks <b>h</b>as <b>th</b>is <b>us</b>er <b>ma</b>de <b>i</b>n <b>t</b>he <b>la</b>st 5 <b>minu</b>tes?" <b>nee</b>ds <b>a</b> <b>runn</b>ing <b>cou</b>nt; "<b>i</b>s <b>th</b>is <b>a</b> <b>dupli</b>cate?" <b>nee</b>ds <b>a</b> <b>mem</b>ory <b>o</b>f <b>wh</b>at <b>w</b>as <b>alre</b>ady <b>se</b>en. <b>Sta</b>te <b>i</b>s <b>ha</b>rd <b>beca</b>use <b>i</b>t <b>mu</b>st <b>surv</b>ive <b>cras</b>hes (<b>s</b>o <b>i</b>t <b>i</b>s <b>sav</b>ed <b>a</b>s <b>checkp</b>oints) <b>a</b>nd <b>beca</b>use <b>rela</b>ted <b>reco</b>rds <b>mu</b>st <b>rea</b>ch <b>t</b>he <b>sa</b>me <b>wor</b>ker (<b>s</b>o <b>t</b>he <b>str</b>eam <b>i</b>s <b>partit</b>ioned <b>b</b>y <b>k</b>ey).

| | <b>State</b>less | <b>Stat</b>eful |
|---|---|---|
| <b>Mean</b>ing | <b>Ea</b>ch <b>rec</b>ord <b>i</b>s <b>proce</b>ssed <b>indepen</b>dently | <b>Proce</b>ssing <b>depe</b>nds <b>o</b>n <b>prev</b>ious <b>reco</b>rds <b>o</b>r <b>sto</b>red <b>sta</b>te |
| <b>Exam</b>ples | <b>Fil</b>ter, <b>for</b>mat <b>conve</b>rsion, <b>fie</b>ld <b>mask</b>ing, <b>p</b>er-<b>rec</b>ord <b>enric</b>hment | <b>Wind</b>owed <b>aggreg</b>ations (<b>cou</b>nt <b>p</b>er 5 <b>m</b>in), <b>dedupli</b>cation, <b>session</b>ization, <b>str</b>eam <b>joi</b>ns, <b>runn</b>ing <b>tot</b>als |
| AWS <b>too</b>ls | <b>Lam</b>bda <b>p</b>er <b>rec</b>ord, <b>Fire</b>hose <b>Lam</b>bda <b>trans</b>form | **[Managed Service for Apache Flink](00-data-basics-for-beginners.md#managed-service-for-apache-flink)** (<b>checkp</b>oints, <b>savep</b>oints), <b>Gl</b>ue <b>strea</b>ming <b>wi</b>th <b>checkp</b>oints, **Lambda tumbling windows**, KCL <b>wi</b>th DynamoDB <b>checkp</b>oints |
| <b>Scal</b>ing | <b>Ea</b>sy, <b>a</b>ny <b>wor</b>ker <b>c</b>an <b>proc</b>ess <b>a</b>ny <b>rec</b>ord | <b>Mu</b>st <b>pres</b>erve <b>sta</b>te; <b>parti</b>tion <b>b</b>y <b>k</b>ey <b>s</b>o <b>rela</b>ted <b>reco</b>rds <b>h</b>it <b>t</b>he <b>sa</b>me <b>wor</b>ker |

**Transactions:** "<b>stat</b>eful/<b>transac</b>tional" <b>m</b>ay <b>al</b>so <b>me</b>an **Atomicity, Consistency, Isolation, Durability (ACID) guarantees**: <b>a</b>ll-<b>o</b>r-<b>noth</b>ing <b>wri</b>tes (<b>Reds</b>hift, <b>Aur</b>ora, **Apache Iceberg** <b>comm</b>its) <b>v</b>s <b>event</b>ually <b>consi</b>stent, <b>app</b>end-<b>on</b>ly <b>wri</b>tes (<b>pla</b>in S3 <b>fil</b>es).

**Exam traps (state).** "<b>Wind</b>owed <b>cou</b>nts, <b>joi</b>ns <b>o</b>r <b>dedupli</b>cation <b>o</b>n <b>a</b> <b>str</b>eam" → **Managed Service for Apache Flink** (<b>o</b>r <b>Gl</b>ue <b>strea</b>ming <b>wi</b>th <b>checkp</b>oints). <b>P</b>er-<b>rec</b>ord <b>mask</b>ing <b>o</b>r <b>for</b>mat <b>conve</b>rsion → <b>state</b>less, <b>s</b>o <b>a</b> <b>Lam</b>bda/<b>Fire</b>hose <b>trans</b>form <b>i</b>s <b>eno</b>ugh. "<b>A</b>ll-<b>o</b>r-<b>noth</b>ing <b>tab</b>le <b>comm</b>its" → <b>Iceb</b>erg/<b>Reds</b>hift/<b>Aur</b>ora, <b>n</b>ot <b>pla</b>in S3 <b>fil</b>es.

---

## Task 1.2: Transform and process data

**What transformation is.** <b>R</b>aw <b>da</b>ta <b>i</b>s <b>rar</b>ely <b>usa</b>ble: <b>dat</b>es <b>i</b>n <b>fi</b>ve <b>form</b>ats, <b>dupli</b>cate <b>ro</b>ws, <b>nes</b>ted JSON, <b>cust</b>omer IDs <b>th</b>at <b>d</b>o <b>n</b>ot <b>mat</b>ch <b>acr</b>oss <b>syst</b>ems. *<b>Transf</b>orming* (<b>t</b>he "<b>T</b>" <b>i</b>n ETL: <b>Extr</b>act, <b>Trans</b>form, <b>Lo</b>ad) <b>cle</b>ans, <b>resh</b>apes, <b>joi</b>ns <b>a</b>nd <b>aggre</b>gates <b>i</b>t <b>in</b>to <b>trustw</b>orthy <b>tab</b>les. <b>T</b>he <b>t</b>wo <b>b</b>ig <b>sty</b>les <b>a</b>re **ETL** (<b>trans</b>form <b>bef</b>ore <b>load</b>ing <b>in</b>to <b>t</b>he <b>fin</b>al <b>sto</b>re) <b>a</b>nd **ELT** (<b>lo</b>ad <b>r</b>aw <b>da</b>ta <b>fir</b>st, <b>th</b>en <b>trans</b>form <b>wi</b>th SQL <b>ins</b>ide <b>t</b>he <b>wareh</b>ouse, <b>whi</b>ch <b>i</b>s <b>simp</b>ler <b>wh</b>en <b>t</b>he <b>wareh</b>ouse <b>i</b>s <b>powe</b>rful).

**Why distributed engines.** <b>O</b>ne <b>comp</b>uter <b>can</b>not <b>ch</b>ew <b>thro</b>ugh <b>terab</b>ytes <b>quic</b>kly. <b>Engi</b>nes <b>su</b>ch <b>a</b>s **Apache Spark** <b>spl</b>it <b>a</b> <b>data</b>set <b>in</b>to *<b>parti</b>tions* <b>a</b>nd <b>proc</b>ess <b>th</b>em <b>i</b>n <b>para</b>llel <b>o</b>n <b>ma</b>ny <b>mach</b>ines (<b>work</b>ers). <b>Gl</b>ue, EMR <b>a</b>nd <b>Ath</b>ena <b>a</b>re <b>diffe</b>rent <b>wa</b>ys <b>t</b>o <b>re</b>nt <b>th</b>at <b>parall</b>elism <b>with</b>out <b>own</b>ing <b>t</b>he <b>mach</b>ines.

### Choosing a transformation service (skill 1.2.5)

**How to think about it.** <b>A</b>sk <b>thr</b>ee <b>quest</b>ions: (1) <b>H</b>ow <b>b</b>ig <b>a</b>nd <b>h</b>ow <b>comp</b>lex <b>i</b>s <b>t</b>he <b>wo</b>rk? <b>Ti</b>ny <b>a</b>nd <b>p</b>er-<b>eve</b>nt → <b>Lam</b>bda; <b>b</b>ig <b>joi</b>ns/<b>aggreg</b>ations → <b>Spa</b>rk (<b>Gl</b>ue <b>o</b>r EMR); SQL <b>on</b>ly → <b>Ath</b>ena <b>o</b>r <b>Reds</b>hift. (2) <b>H</b>ow <b>mu</b>ch <b>d</b>o <b>y</b>ou <b>wa</b>nt <b>t</b>o <b>man</b>age? <b>Noth</b>ing → <b>serve</b>rless (<b>Gl</b>ue, EMR <b>Serve</b>rless, <b>Ath</b>ena, <b>Lam</b>bda); <b>fu</b>ll <b>cont</b>rol → EMR <b>o</b>n EC2. (3) <b>Bat</b>ch <b>o</b>r <b>strea</b>ming? <b>Strea</b>ming <b>wi</b>th <b>sta</b>te → <b>Fli</b>nk.

**In plain English:** *<b>Gl</b>ue* <b>i</b>s "<b>serve</b>rless <b>Spa</b>rk <b>pl</b>us <b>a</b> <b>cata</b>log": <b>y</b>ou <b>wri</b>te <b>a</b> <b>scr</b>ipt, AWS <b>ru</b>ns <b>i</b>t <b>o</b>n <b>work</b>ers <b>i</b>t <b>mana</b>ges. *DataBrew* <b>i</b>s <b>poi</b>nt-<b>a</b>nd-<b>cli</b>ck <b>da</b>ta <b>clea</b>ning <b>f</b>or <b>anal</b>ysts. *EMR* <b>i</b>s <b>a</b> <b>clus</b>ter <b>o</b>f <b>serv</b>ers <b>p</b>re-<b>insta</b>lled <b>wi</b>th <b>t</b>he <b>b</b>ig-<b>da</b>ta <b>ecosy</b>stem <b>th</b>at <b>y</b>ou <b>confi</b>gure <b>a</b>nd <b>tu</b>ne; <b>i</b>t <b>i</b>s <b>t</b>he <b>mo</b>st <b>flex</b>ible <b>a</b>nd, <b>a</b>t <b>lar</b>ge <b>ste</b>ady <b>sca</b>le <b>wi</b>th <b>Sp</b>ot <b>insta</b>nces, <b>t</b>he <b>chea</b>pest. *EMR <b>Serve</b>rless* <b>giv</b>es <b>y</b>ou EMR's <b>Spa</b>rk <b>with</b>out <b>t</b>he <b>clus</b>ter. *EMR <b>o</b>n EKS* <b>ru</b>ns <b>Spa</b>rk <b>jo</b>bs <b>o</b>n <b>a</b> <b>Kuber</b>netes <b>clus</b>ter <b>yo</b>ur <b>comp</b>any <b>alre</b>ady <b>oper</b>ates. *<b>Lam</b>bda* <b>i</b>s <b>f</b>or <b>sma</b>ll <b>eve</b>nt-<b>dri</b>ven <b>co</b>de. *<b>Ath</b>ena* <b>ru</b>ns SQL <b>dire</b>ctly <b>o</b>n <b>fil</b>es <b>i</b>n S3 <b>a</b>nd <b>char</b>ges <b>p</b>er <b>da</b>ta <b>scan</b>ned. *<b>Reds</b>hift* <b>i</b>s <b>a</b> <b>da</b>ta <b>wareh</b>ouse <b>whe</b>re <b>y</b>ou <b>trans</b>form <b>wi</b>th SQL <b>aft</b>er <b>load</b>ing. *<b>Fli</b>nk* <b>hand</b>les <b>conti</b>nuous <b>stat</b>eful <b>str</b>eam <b>proce</b>ssing. *<b>Farg</b>ate/<b>Bat</b>ch* <b>r</b>un <b>a</b>ny <b>conta</b>iner <b>f</b>or <b>a</b>s <b>lo</b>ng <b>a</b>s <b>nee</b>ded.

| <b>Requir</b>ement | <b>Be</b>st <b>f</b>it | <b>W</b>hy |
|---|---|---|
| <b>Serve</b>rless <b>Spa</b>rk ETL <b>integ</b>rated <b>wi</b>th <b>t</b>he <b>Da</b>ta <b>Cata</b>log, <b>mini</b>mal <b>o</b>ps | **AWS Glue** | <b>N</b>o <b>clus</b>ters; <b>bookm</b>arks, <b>craw</b>lers, <b>Da</b>ta <b>Qual</b>ity <b>bui</b>lt <b>i</b>n |
| <b>Vis</b>ual / <b>n</b>o-<b>co</b>de <b>clea</b>ning <b>a</b>nd <b>profi</b>ling <b>f</b>or <b>anal</b>ysts | **[Glue DataBrew](00-data-basics-for-beginners.md#aws-glue-databrew)** | 250+ <b>poi</b>nt-<b>a</b>nd-<b>cli</b>ck <b>trans</b>forms, <b>prof</b>ile <b>jo</b>bs |
| <b>Fu</b>ll <b>Had</b>oop <b>ecosy</b>stem (<b>Spa</b>rk, [<b>Hi</b>ve](00-data-basics-for-beginners.md#apache-hive), [<b>Pre</b>sto](00-data-basics-for-beginners.md#presto-and-trino)/<b>Tri</b>no, HBase, [<b>Hu</b>di](00-data-basics-for-beginners.md#apache-hudi)), <b>cus</b>tom <b>vers</b>ions, <b>tun</b>ing, <b>Sp</b>ot | **Amazon EMR** (<b>o</b>n <b>Elas</b>tic <b>Comp</b>ute <b>Clo</b>ud [EC2]) | <b>Fu</b>ll <b>cont</b>rol; <b>chea</b>pest <b>a</b>t <b>lar</b>ge <b>sca</b>le <b>wi</b>th <b>Sp</b>ot <b>ta</b>sk <b>nod</b>es |
| <b>Spa</b>rk <b>with</b>out <b>mana</b>ging <b>clus</b>ters, <b>b</b>ut EMR <b>runt</b>ime | **EMR Serverless** | <b>P</b>ay <b>p</b>er vCPU/GB-<b>sec</b>ond, <b>au</b>to <b>sca</b>le |
| <b>Spa</b>rk <b>o</b>n <b>exis</b>ting [<b>Kuber</b>netes](00-data-basics-for-beginners.md#kubernetes) | **EMR on EKS** | <b>Sha</b>res EKS <b>clus</b>ter <b>wi</b>th <b>oth</b>er <b>ap</b>ps |
| <b>Lightw</b>eight <b>p</b>er-<b>eve</b>nt <b>trans</b>forms (< 15 <b>m</b>in) | **AWS Lambda** | <b>Eve</b>nt-<b>dri</b>ven, <b>n</b>o <b>serv</b>ers |
| SQL <b>trans</b>forms <b>o</b>n S3 <b>da</b>ta | **Athena CTAS / INSERT INTO** | <b>Serve</b>rless SQL, <b>n</b>o ETL <b>co</b>de |
| SQL <b>trans</b>forms <b>ins</b>ide <b>t</b>he <b>wareh</b>ouse (<b>Extr</b>act, <b>Lo</b>ad, <b>Trans</b>form [ELT]) | **Amazon Redshift** | <b>Sto</b>red <b>proce</b>dures, <b>materi</b>alized <b>vie</b>ws, `MERGE` |
| <b>Re</b>al-<b>ti</b>me, <b>stat</b>eful <b>str</b>eam <b>proce</b>ssing | **Managed Service for [Apache Flink](00-data-basics-for-beginners.md#apache-flink)** | <b>Wind</b>ows, <b>joi</b>ns, <b>exac</b>tly-<b>on</b>ce <b>sta</b>te |
| <b>Lo</b>ng-<b>runn</b>ing <b>contain</b>erized <b>jo</b>bs <b>bey</b>ond <b>Lam</b>bda <b>lim</b>its | **ECS/EKS on Fargate**, **[AWS Batch](00-data-basics-for-beginners.md#aws-batch)** | <b>A</b>ny <b>runt</b>ime, <b>a</b>ny <b>dura</b>tion |

**Exam traps (choosing a service).** "<b>Serve</b>rless <b>Spa</b>rk, <b>mini</b>mal <b>o</b>ps, <b>Da</b>ta <b>Cata</b>log" → **Glue**. "<b>N</b>o-<b>co</b>de <b>clea</b>ning <b>b</b>y <b>anal</b>ysts" → **DataBrew**. "<b>Cus</b>tom <b>Had</b>oop <b>vers</b>ions, <b>Sp</b>ot, <b>fu</b>ll <b>cont</b>rol" → **EMR on EC2**. "<b>Spa</b>rk <b>b</b>ut <b>n</b>o <b>clus</b>ter" → **EMR Serverless**. "<b>Spa</b>rk <b>o</b>n <b>t</b>he <b>comp</b>any's <b>exis</b>ting <b>Kuber</b>netes" → **EMR on EKS**. "<b>R</b>un <b>lon</b>ger <b>th</b>an 15 <b>minu</b>tes <b>i</b>n <b>a</b> <b>conta</b>iner" → **Fargate / Batch**. "<b>Sim</b>ple SQL <b>trans</b>form <b>o</b>f S3 <b>da</b>ta" → **Athena CTAS**.

#### AWS Glue essentials

**What Glue is.** AWS <b>Gl</b>ue <b>i</b>s <b>a</b> <b>serve</b>rless <b>da</b>ta-<b>integr</b>ation <b>serv</b>ice <b>ma</b>de <b>o</b>f <b>thr</b>ee <b>par</b>ts: (1) <b>t</b>he **Data Catalog**, <b>a</b> <b>cent</b>ral "<b>pho</b>ne <b>bo</b>ok" <b>o</b>f <b>tab</b>le <b>defini</b>tions (<b>col</b>umn <b>nam</b>es, <b>typ</b>es, S3 <b>loca</b>tion) <b>th</b>at <b>Ath</b>ena, <b>Reds</b>hift <b>Spec</b>trum <b>a</b>nd EMR <b>a</b>ll <b>sha</b>re; (2) **crawlers**, <b>prog</b>rams <b>th</b>at <b>sc</b>an <b>da</b>ta <b>i</b>n S3 <b>o</b>r <b>a</b> <b>data</b>base, <b>inf</b>er <b>t</b>he <b>sch</b>ema <b>a</b>nd <b>regi</b>ster <b>tab</b>les <b>i</b>n <b>t</b>he <b>cata</b>log; <b>a</b>nd (3) **ETL jobs**, <b>scri</b>pts (<b>Pyt</b>hon <b>o</b>r <b>Sca</b>la <b>o</b>n <b>Spa</b>rk, <b>o</b>r <b>pla</b>in <b>Pyt</b>hon) <b>th</b>at <b>Gl</b>ue <b>ru</b>ns <b>o</b>n <b>mana</b>ged <b>work</b>ers. <b>Y</b>ou <b>a</b>re <b>bil</b>led <b>p</b>er <b>sec</b>ond <b>o</b>f <b>wor</b>ker <b>ti</b>me (DPU-<b>hou</b>rs; <b>a</b> DPU <b>i</b>s <b>a</b> <b>un</b>it <b>o</b>f <b>comp</b>ute) <b>a</b>nd <b>nev</b>er <b>man</b>age <b>serv</b>ers.

**How a typical Glue job runs.** <b>Re</b>ad <b>fr</b>om <b>a</b> <b>cata</b>log <b>tab</b>le <b>o</b>r <b>sou</b>rce → <b>trans</b>form <b>wi</b>th <b>a</b> **DynamicFrame** (<b>Gl</b>ue's <b>flex</b>ible <b>tab</b>le <b>obj</b>ect) → <b>wri</b>te <b>t</b>o S3 <b>a</b>s <b>Parq</b>uet (<b>usua</b>lly <b>partit</b>ioned) → <b>upd</b>ate <b>t</b>he <b>cata</b>log. <b>T</b>he <b>feat</b>ures <b>bel</b>ow <b>tu</b>ne <b>ea</b>ch <b>st</b>ep: <b>bookm</b>arks <b>avo</b>id <b>reproc</b>essing, <b>push</b>down <b>predi</b>cates <b>avo</b>id <b>read</b>ing <b>unne</b>eded <b>parti</b>tions, <b>wor</b>ker <b>typ</b>es <b>a</b>nd <b>Au</b>to <b>Scal</b>ing <b>cont</b>rol <b>co</b>st <b>a</b>nd <b>spe</b>ed.

| <b>Feat</b>ure | <b>Explan</b>ation |
|---|---|
| **Job types** | **Spark** (<b>lar</b>ge ETL), **Spark Streaming**, **Python shell** (<b>sma</b>ll <b>jo</b>bs, <b>pan</b>das-<b>sca</b>le, <b>che</b>ap), **Ray** (<b>distri</b>buted <b>Pyt</b>hon) |
| **DynamicFrame** | <b>Gl</b>ue's DataFrame <b>th</b>at <b>toler</b>ates <b>incons</b>istent <b>sche</b>mas. `ResolveChoice` <b>fix</b>es <b>mix</b>ed <b>typ</b>es (<b>e</b>.<b>g</b>., <b>a</b> <b>col</b>umn <b>th</b>at <b>i</b>s <b>somet</b>imes <b>str</b>ing, <b>somet</b>imes <b>i</b>nt). `Relationalize` <b>flat</b>tens <b>nes</b>ted JSON <b>in</b>to <b>tab</b>les. <b>Conv</b>ert <b>t</b>o <b>Spa</b>rk DataFrame <b>wi</b>th `toDF()` <b>wh</b>en <b>y</b>ou <b>ne</b>ed <b>Spa</b>rk APIs. |
| **Job bookmarks** | <b>Reme</b>mber <b>wh</b>at <b>w</b>as <b>alre</b>ady <b>proce</b>ssed → <b>increm</b>ental <b>loa</b>ds. <b>Nee</b>ds `job.init()`/`job.commit()` <b>a</b>nd <b>a</b> `transformation_ctx`. |
| **Pushdown predicates** | `push_down_predicate="year='2026'"` <b>filt</b>ers **partitions before listing/reading S3** → <b>mu</b>ch <b>fas</b>ter <b>o</b>n <b>partit</b>ioned <b>da</b>ta |
| **Worker types** | **G.1X / G.2X** <b>stan</b>dard; <b>lar</b>ger (<b>G</b>.4X, <b>G</b>.8X) <b>f</b>or <b>mem</b>ory-<b>hea</b>vy <b>jo</b>bs; **G.025X** <b>f</b>or <b>l</b>ow-<b>vol</b>ume <b>strea</b>ming |
| **Auto Scaling** | <b>Ad</b>ds/<b>remo</b>ves <b>work</b>ers <b>dur</b>ing <b>t</b>he <b>r</b>un; <b>p</b>ay <b>on</b>ly <b>f</b>or <b>wh</b>at's <b>us</b>ed |
| **Flex execution** | <b>Ru</b>ns <b>o</b>n <b>spa</b>re <b>capa</b>city <b>a</b>t <b>a</b> <b>low</b>er <b>pri</b>ce; <b>sta</b>rt <b>ti</b>me <b>n</b>ot <b>guara</b>nteed → **non-urgent jobs only** |
| **Glue Studio** | <b>Vis</b>ual <b>j</b>ob <b>autho</b>ring <b>th</b>at <b>gener</b>ates <b>co</b>de |
| **Glue connections** | JDBC (RDS, <b>Reds</b>hift, <b>o</b>n-<b>pr</b>em <b>datab</b>ases [DBs]), [MongoDB](00-data-basics-for-beginners.md#mongodb), <b>Kaf</b>ka, <b>pl</b>us <b>market</b>place/<b>cus</b>tom <b>conne</b>ctors |
| **[Glue Data Quality](00-data-basics-for-beginners.md#aws-glue-data-quality)** | <b>Rul</b>es <b>i</b>n <b>Da</b>ta <b>Qual</b>ity <b>Defin</b>ition <b>Lang</b>uage [DQDL] (<b>s</b>ee <b>Dom</b>ain 3) |

#### Amazon EMR essentials

**What EMR is.** <b>Ama</b>zon EMR (<b>origi</b>nally <b>Elas</b>tic MapReduce) <b>laun</b>ches <b>a</b> *<b>clus</b>ter* <b>o</b>f EC2 <b>serv</b>ers <b>p</b>re-<b>loa</b>ded <b>wi</b>th <b>op</b>en-<b>sou</b>rce <b>b</b>ig-<b>da</b>ta <b>too</b>ls (<b>Spa</b>rk, <b>Hi</b>ve, <b>Pre</b>sto/<b>Tri</b>no, HBase, <b>Hu</b>di, <b>Fli</b>nk). <b>Y</b>ou <b>cho</b>ose <b>t</b>he <b>soft</b>ware <b>vers</b>ions <b>a</b>nd <b>inst</b>ance <b>typ</b>es, <b>sub</b>mit <b>ste</b>ps <b>o</b>r <b>jo</b>bs, <b>a</b>nd <b>p</b>ay <b>f</b>or <b>t</b>he <b>serv</b>ers <b>whi</b>le <b>th</b>ey <b>r</b>un. <b>I</b>t <b>exi</b>sts <b>f</b>or <b>tea</b>ms <b>th</b>at <b>ne</b>ed <b>cont</b>rol <b>Gl</b>ue <b>do</b>es <b>n</b>ot <b>gi</b>ve (<b>cus</b>tom <b>libra</b>ries, <b>tun</b>ing, <b>lo</b>ng-<b>runn</b>ing <b>clus</b>ters, <b>Sp</b>ot-<b>hea</b>vy <b>co</b>st <b>optimi</b>sation). <b>Da</b>ta <b>norm</b>ally <b>liv</b>es <b>i</b>n S3 <b>a</b>nd <b>i</b>s <b>acce</b>ssed <b>thro</b>ugh **EMRFS** (EMR's S3 <b>fi</b>le-<b>sys</b>tem <b>lay</b>er), <b>s</b>o <b>t</b>he <b>clus</b>ter <b>c</b>an <b>b</b>e <b>thr</b>own <b>aw</b>ay <b>with</b>out <b>los</b>ing <b>da</b>ta.

**Node roles:** <b>t</b>he **primary** <b>no</b>de <b>i</b>s <b>t</b>he <b>bo</b>ss <b>th</b>at <b>sched</b>ules <b>wo</b>rk; **core** <b>nod</b>es <b>r</b>un <b>tas</b>ks *<b>a</b>nd* <b>ho</b>ld HDFS <b>blo</b>cks (HDFS = <b>t</b>he <b>clus</b>ter's <b>o</b>wn <b>distri</b>buted <b>di</b>sk), <b>s</b>o <b>remo</b>ving <b>th</b>em <b>ris</b>ks <b>da</b>ta; **task** <b>nod</b>es <b>on</b>ly <b>comp</b>ute, <b>s</b>o <b>los</b>ing <b>o</b>ne <b>cos</b>ts <b>noth</b>ing, <b>whi</b>ch <b>mak</b>es <b>th</b>em <b>ide</b>al <b>f</b>or <b>che</b>ap <b>Sp</b>ot <b>insta</b>nces. <b>Deta</b>ils <b>fol</b>low.

- **Node types:** **Primary** (<b>coordi</b>nates; <b>o</b>ne <b>p</b>er <b>clus</b>ter, <b>o</b>r 3 <b>f</b>or <b>Hi</b>gh <b>Availa</b>bility [HA]), **Core** (<b>ru</b>ns <b>tas</b>ks **and stores HDFS data**), **Task** (<b>comp</b>ute <b>on</b>ly, **no HDFS** → <b>perf</b>ect <b>f</b>or **Spot**).
- **Persistent vs transient:** <b>trans</b>ient <b>clus</b>ters <b>sp</b>in <b>u</b>p <b>f</b>or <b>a</b> <b>j</b>ob <b>a</b>nd <b>termi</b>nate → <b>ke</b>ep <b>da</b>ta <b>i</b>n **S3 via EMRFS**, <b>n</b>ot HDFS.
- **Instance fleets** <b>l</b>et <b>y</b>ou <b>m</b>ix <b>inst</b>ance <b>typ</b>es <b>a</b>nd <b>O</b>n-<b>Dem</b>and/<b>Sp</b>ot <b>wi</b>th <b>alloc</b>ation <b>strat</b>egies.
- **Managed scaling** <b>resi</b>zes <b>t</b>he <b>clus</b>ter <b>automat</b>ically.
- **Graviton** <b>insta</b>nces <b>gi</b>ve <b>bet</b>ter <b>pri</b>ce/<b>perfor</b>mance.

**Exam traps (Glue and EMR).** <b>Increm</b>ental <b>loa</b>ds → **job bookmarks**. <b>Re</b>ad <b>on</b>ly <b>cert</b>ain <b>parti</b>tions → **pushdown predicate**. <b>N</b>on-<b>urg</b>ent <b>nigh</b>tly <b>j</b>ob, <b>c</b>ut <b>co</b>st → **Flex**. <b>Sma</b>ll <b>da</b>ta → **Python shell**, <b>n</b>ot <b>Spa</b>rk. <b>Mix</b>ed-<b>ty</b>pe <b>col</b>umn → `ResolveChoice`; <b>nes</b>ted JSON → `Relationalize`. EMR: <b>p</b>ut **task nodes on Spot**, <b>ke</b>ep <b>da</b>ta <b>i</b>n S3 (EMRFS) <b>s</b>o <b>trans</b>ient <b>clus</b>ters <b>c</b>an <b>termi</b>nate, <b>nev</b>er <b>sto</b>re <b>t</b>he <b>on</b>ly <b>co</b>py <b>o</b>n <b>co</b>re-<b>no</b>de HDFS.

### Containers for data processing (skill 1.2.1)

**What a container is.** <b>A</b> <b>conta</b>iner <b>pack</b>ages <b>yo</b>ur <b>co</b>de <b>pl</b>us <b>eve</b>ry <b>libr</b>ary <b>a</b>nd <b>sett</b>ing <b>i</b>t <b>nee</b>ds <b>in</b>to <b>o</b>ne <b>ima</b>ge <b>th</b>at <b>ru</b>ns <b>identi</b>cally <b>anyw</b>here (<b>li</b>ke <b>a</b> <b>ship</b>ping <b>conta</b>iner <b>f</b>or <b>soft</b>ware). <b>F</b>or <b>da</b>ta <b>wo</b>rk <b>y</b>ou <b>u</b>se <b>conta</b>iners <b>wh</b>en <b>Lam</b>bda's 15-<b>min</b>ute / 10 GB <b>lim</b>its <b>a</b>re <b>t</b>oo <b>sma</b>ll <b>o</b>r <b>y</b>ou <b>ne</b>ed <b>a</b> <b>cus</b>tom <b>runt</b>ime. **ECS** <b>a</b>nd **EKS** <b>a</b>re <b>t</b>he <b>t</b>wo AWS <b>conta</b>iner <b>orchest</b>rators (ECS <b>i</b>s AWS-<b>nat</b>ive <b>a</b>nd <b>simp</b>ler; EKS <b>ru</b>ns <b>Kuber</b>netes, <b>t</b>he <b>op</b>en-<b>sou</b>rce <b>stan</b>dard); **Fargate** <b>i</b>s <b>t</b>he <b>serve</b>rless <b>eng</b>ine <b>und</b>er <b>eit</b>her, <b>s</b>o <b>y</b>ou <b>d</b>o <b>n</b>ot <b>man</b>age <b>t</b>he <b>serv</b>ers. **AWS Batch** <b>ad</b>ds <b>j</b>ob <b>que</b>ues, <b>depend</b>encies <b>a</b>nd <b>Sp</b>ot <b>hand</b>ling <b>f</b>or <b>lar</b>ge <b>numb</b>ers <b>o</b>f <b>indepe</b>ndent <b>jo</b>bs.

| <b>Opt</b>ion | <b>Wh</b>en |
|---|---|
| **ECS on Fargate** | <b>Contain</b>erized ETL <b>lon</b>ger <b>th</b>an 15 <b>m</b>in, <b>n</b>o <b>serv</b>ers <b>t</b>o <b>man</b>age |
| **EKS** | <b>Organi</b>zation <b>stan</b>dard <b>i</b>s <b>Kuber</b>netes; <b>Spa</b>rk <b>oper</b>ator; **EMR on EKS** |
| **AWS Batch** | <b>Ma</b>ny <b>indepe</b>ndent <b>bat</b>ch <b>jo</b>bs, <b>que</b>ues, <b>j</b>ob <b>depend</b>encies, <b>Sp</b>ot |

<b>Optimi</b>zation <b>lev</b>ers:
- <b>Rig</b>ht-<b>si</b>ze <b>ta</b>sk CPU/<b>mem</b>ory (CloudWatch <b>Conta</b>iner <b>Insi</b>ghts <b>sho</b>ws <b>act</b>ual <b>usa</b>ge).
- **Fargate Spot** / EC2 <b>Sp</b>ot <b>f</b>or <b>interru</b>ptible <b>bat</b>ch <b>wo</b>rk.
- <b>Grav</b>iton (<b>Adva</b>nced RISC <b>Mach</b>ine [ARM]) <b>ima</b>ges <b>f</b>or <b>chea</b>per <b>comp</b>ute.
- <b>Horiz</b>ontal <b>scal</b>ing (<b>mo</b>re <b>tas</b>ks/<b>po</b>ds) <b>f</b>or <b>paralle</b>lizable <b>wo</b>rk; <b>clus</b>ter <b>autos</b>caler <b>o</b>r <b>Karpe</b>nter <b>f</b>or EKS <b>nod</b>es.
- <b>Ke</b>ep <b>ima</b>ges <b>sma</b>ll <b>f</b>or <b>fas</b>ter <b>star</b>tup.

**Exam traps (containers).** "<b>Contain</b>erised ETL, <b>n</b>o <b>serv</b>ers, <b>lon</b>ger <b>th</b>an 15 <b>m</b>in" → **ECS on Fargate**. "<b>Comp</b>any <b>stan</b>dard <b>i</b>s <b>Kuber</b>netes" → **EKS / EMR on EKS**. "<b>Ma</b>ny <b>indepe</b>ndent <b>jo</b>bs, <b>que</b>ues, <b>Sp</b>ot" → **AWS Batch**. <b>Chea</b>per <b>comp</b>ute → <b>Grav</b>iton (ARM) <b>ima</b>ges, <b>Farg</b>ate <b>Sp</b>ot, <b>rig</b>ht-<b>siz</b>ed CPU/<b>mem</b>ory.

### Connecting to data sources (skill 1.2.2)

**What JDBC/ODBC are.** <b>Datab</b>ases <b>spe</b>ak <b>diffe</b>rent <b>netw</b>ork <b>proto</b>cols. JDBC (<b>f</b>or <b>Ja</b>va-<b>bas</b>ed <b>too</b>ls <b>su</b>ch <b>a</b>s <b>Spa</b>rk <b>a</b>nd <b>Gl</b>ue) <b>a</b>nd ODBC (<b>f</b>or <b>desk</b>top <b>too</b>ls <b>su</b>ch <b>a</b>s <b>Exc</b>el, <b>Tabl</b>eau <b>a</b>nd <b>Pow</b>er BI) <b>a</b>re <b>stan</b>dard "<b>dri</b>ver" <b>inter</b>faces: <b>inst</b>all <b>t</b>he <b>dri</b>ver, <b>gi</b>ve <b>a</b> <b>conne</b>ction <b>str</b>ing <b>a</b>nd <b>creden</b>tials, <b>a</b>nd <b>t</b>he <b>to</b>ol <b>c</b>an <b>r</b>un SQL <b>agai</b>nst <b>a</b>ny <b>data</b>base <b>th</b>at <b>h</b>as <b>a</b> <b>dri</b>ver. <b>A</b> JDBC URL <b>loo</b>ks <b>li</b>ke `jdbc:postgresql://host:5432/dbname`.

- **JDBC** (<b>Ja</b>va <b>Data</b>base <b>Connec</b>tivity) <b>a</b>nd **ODBC** (<b>Op</b>en <b>Data</b>base <b>Connec</b>tivity) <b>a</b>re <b>stan</b>dard <b>data</b>base <b>dri</b>ver APIs. <b>Gl</b>ue, EMR/<b>Spa</b>rk, <b>a</b>nd <b>Ath</b>ena <b>feder</b>ated <b>conne</b>ctors <b>u</b>se JDBC. <b>Busi</b>ness <b>Intell</b>igence (BI) <b>too</b>ls (<b>Exc</b>el, <b>Tabl</b>eau, <b>Pow</b>er BI) <b>oft</b>en <b>u</b>se ODBC.
- **Glue connection** = JDBC <b>Unif</b>orm <b>Reso</b>urce <b>Loca</b>tor (URL) + <b>creden</b>tials (<b>Secr</b>ets <b>Mana</b>ger) + VPC <b>sub</b>net + <b>secu</b>rity <b>gro</b>up.
- <b>Cus</b>tom/<b>new</b>er <b>driv</b>ers: <b>upl</b>oad <b>t</b>he JDBC <b>dri</b>ver JAR <b>t</b>o S3 <b>a</b>nd <b>refer</b>ence <b>i</b>t <b>i</b>n <b>t</b>he <b>j</b>ob.
- **Redshift** <b>a</b>nd **Athena** <b>prov</b>ide JDBC/ODBC <b>driv</b>ers <b>f</b>or <b>cli</b>ent <b>too</b>ls.
- **Redshift Data API** <b>a</b>nd **Athena API** <b>avo</b>id <b>driv</b>ers <b>enti</b>rely (<b>Hyper</b>text <b>Tran</b>sfer <b>Prot</b>ocol <b>Sec</b>ure [HTTPS] <b>cal</b>ls, <b>go</b>od <b>f</b>or <b>Lam</b>bda).

**Exam traps (connections).** <b>Gl</b>ue JDBC <b>conne</b>ction = URL + <b>Secr</b>ets <b>Mana</b>ger <b>creden</b>tials + VPC <b>sub</b>net + <b>secu</b>rity <b>gro</b>up. <b>New</b>er <b>dri</b>ver <b>nee</b>ded → <b>upl</b>oad <b>t</b>he JAR <b>t</b>o S3 <b>a</b>nd <b>refer</b>ence <b>i</b>t. <b>Lam</b>bda <b>hitt</b>ing <b>t</b>he <b>wareh</b>ouse <b>with</b>out <b>driv</b>ers → **Redshift Data API** / <b>Ath</b>ena API (HTTPS).

### Integrating multiple sources (skill 1.2.3)

**The problem.** <b>Use</b>ful <b>quest</b>ions <b>sp</b>an <b>syst</b>ems: "<b>reve</b>nue <b>p</b>er <b>cust</b>omer" <b>nee</b>ds <b>ord</b>ers (<b>i</b>n RDS) <b>joi</b>ned <b>t</b>o <b>clicks</b>tream (<b>i</b>n S3) <b>a</b>nd CRM <b>da</b>ta (<b>i</b>n <b>Sales</b>force). <b>The</b>re <b>a</b>re <b>t</b>wo <b>philos</b>ophies: **move then join** (<b>co</b>py <b>every</b>thing <b>in</b>to <b>o</b>ne <b>pla</b>ce, <b>su</b>ch <b>a</b>s <b>a</b>n S3 <b>la</b>ke <b>o</b>r <b>Reds</b>hift, <b>th</b>en <b>que</b>ry) <b>o</b>r **query in place** (<b>feder</b>ated <b>que</b>ry <b>reac</b>hes <b>in</b>to <b>ea</b>ch <b>sys</b>tem <b>li</b>ve). <b>Mov</b>ing <b>i</b>s <b>fas</b>ter <b>f</b>or <b>repe</b>ated <b>quer</b>ies; <b>feder</b>ating <b>avo</b>ids <b>cop</b>ies <b>a</b>nd <b>i</b>s <b>go</b>od <b>f</b>or <b>occas</b>ional <b>look</b>ups.

| <b>Patt</b>ern | <b>Serv</b>ice |
|---|---|
| <b>Jo</b>in <b>da</b>ta <b>fr</b>om S3 + JDBC <b>sour</b>ces <b>i</b>n <b>o</b>ne ETL | **Glue job** <b>wi</b>th <b>mult</b>iple <b>sour</b>ces |
| <b>Que</b>ry <b>acr</b>oss S3, DynamoDB, RDS, CloudWatch <b>Lo</b>gs <b>i</b>n <b>o</b>ne SQL <b>state</b>ment | **Athena Federated Query** (<b>Lam</b>bda-<b>bas</b>ed <b>conne</b>ctors) |
| <b>Jo</b>in <b>wareh</b>ouse <b>tab</b>les <b>wi</b>th <b>li</b>ve <b>Aur</b>ora/RDS PostgreSQL <b>o</b>r MySQL <b>da</b>ta | **Redshift federated query** |
| <b>Jo</b>in <b>wareh</b>ouse <b>tab</b>les <b>wi</b>th S3 [<b>da</b>ta <b>la</b>ke](00-data-basics-for-beginners.md#data-lake) | **Redshift Spectrum** |
| <b>Repli</b>cate <b>operat</b>ional DBs <b>in</b>to <b>t</b>he <b>wareh</b>ouse <b>contin</b>uously | **Zero-ETL** <b>integr</b>ations |
| <b>Centr</b>alize <b>every</b>thing <b>fir</b>st | <b>La</b>nd <b>a</b>ll <b>sour</b>ces <b>i</b>n <b>a</b>n S3 <b>da</b>ta <b>la</b>ke (<b>r</b>aw → <b>cura</b>ted) |

**Exam traps (multiple sources).** "<b>O</b>ne SQL <b>acr</b>oss S3, DynamoDB, RDS, CloudWatch <b>Lo</b>gs" → **Athena Federated Query**. "<b>Wareh</b>ouse <b>joi</b>ned <b>t</b>o <b>li</b>ve <b>Aur</b>ora/RDS" → **Redshift federated query**. "<b>Wareh</b>ouse <b>joi</b>ned <b>t</b>o <b>la</b>ke <b>fil</b>es" → **Redshift Spectrum**. "<b>Contin</b>uously <b>repli</b>cate <b>operat</b>ional DB <b>t</b>o <b>Reds</b>hift" → **zero-ETL**.

### Optimizing processing cost (skill 1.2.4)

**The idea.** <b>Co</b>st <b>i</b>n <b>da</b>ta <b>engine</b>ering <b>i</b>s <b>nea</b>rly <b>alw</b>ays (<b>a</b>) <b>comp</b>ute <b>ti</b>me <b>y</b>ou <b>p</b>ay <b>f</b>or, (<b>b</b>) <b>da</b>ta <b>scan</b>ned <b>o</b>r <b>mov</b>ed, <b>a</b>nd (<b>c</b>) <b>stor</b>age. <b>S</b>o <b>opti</b>mise <b>b</b>y <b>doi</b>ng <b>le</b>ss <b>wo</b>rk (<b>d</b>o <b>n</b>ot <b>repro</b>cess <b>o</b>ld <b>da</b>ta, <b>re</b>ad <b>few</b>er <b>byt</b>es), <b>usi</b>ng <b>chea</b>per <b>capa</b>city (<b>Sp</b>ot, <b>Fl</b>ex, <b>Grav</b>iton, <b>serve</b>rless <b>th</b>at <b>sca</b>les <b>t</b>o <b>ze</b>ro) <b>a</b>nd <b>stor</b>ing <b>da</b>ta <b>i</b>n <b>effic</b>ient <b>layo</b>uts. <b>T</b>he <b>bull</b>ets <b>bel</b>ow <b>gro</b>up <b>t</b>he <b>lev</b>ers <b>b</b>y <b>serv</b>ice.

- **Glue:** <b>Fl</b>ex <b>f</b>or <b>n</b>on-<b>urg</b>ent <b>jo</b>bs, <b>Au</b>to <b>Scal</b>ing, <b>rig</b>ht <b>wor</b>ker <b>ty</b>pe, <b>Pyt</b>hon <b>she</b>ll <b>inst</b>ead <b>o</b>f <b>Spa</b>rk <b>f</b>or <b>sma</b>ll <b>da</b>ta, <b>j</b>ob <b>bookm</b>arks (<b>d</b>on't <b>repro</b>cess), <b>push</b>down <b>predi</b>cates.
- **EMR:** <b>trans</b>ient <b>clus</b>ters, **Spot for task nodes**, <b>Grav</b>iton, <b>mana</b>ged <b>scal</b>ing, EMR <b>Serve</b>rless <b>f</b>or <b>interm</b>ittent <b>jo</b>bs.
- **Lambda:** <b>rig</b>ht-<b>si</b>ze <b>mem</b>ory (<b>mo</b>re <b>mem</b>ory <b>c</b>an <b>b</b>e *<b>chea</b>per* <b>i</b>f <b>i</b>t <b>shor</b>tens <b>runt</b>ime), <b>Grav</b>iton (arm64), <b>bat</b>ch <b>reco</b>rds.
- **Athena:** <b>colu</b>mnar <b>form</b>ats + <b>compre</b>ssion + <b>parti</b>tions = <b>le</b>ss <b>da</b>ta <b>scan</b>ned = <b>low</b>er <b>co</b>st.
- **Redshift:** <b>Serve</b>rless <b>f</b>or <b>interm</b>ittent <b>u</b>se, <b>pau</b>se/<b>res</b>ume <b>provis</b>ioned <b>clus</b>ters, <b>Rese</b>rved <b>Insta</b>nces <b>f</b>or <b>ste</b>ady <b>u</b>se, <b>Spec</b>trum <b>f</b>or <b>co</b>ld <b>da</b>ta.
- **Data layout:** <b>conv</b>ert <b>t</b>o <b>Parq</b>uet, <b>comp</b>act [<b>sma</b>ll <b>fil</b>es](00-data-basics-for-beginners.md#small-files-problem), <b>lifec</b>ycle <b>o</b>ld <b>da</b>ta <b>t</b>o <b>chea</b>per S3 <b>clas</b>ses.

**Exam traps (cost).** <b>Ath</b>ena <b>bi</b>ll <b>t</b>oo <b>hi</b>gh → <b>Parq</b>uet + <b>compre</b>ssion + <b>parti</b>tions. <b>Spa</b>rk <b>j</b>ob <b>read</b>ing <b>ma</b>ny <b>ti</b>ny <b>fil</b>es → <b>comp</b>act <b>t</b>o 128 MB–1 GB. <b>Interm</b>ittent <b>Reds</b>hift <b>u</b>se → <b>Serve</b>rless <b>o</b>r <b>pau</b>se/<b>res</b>ume. <b>Lam</b>bda <b>sl</b>ow <b>a</b>nd CPU-<b>bou</b>nd → <b>rai</b>se <b>mem</b>ory (CPU <b>sca</b>les <b>wi</b>th <b>i</b>t), <b>whi</b>ch <b>c</b>an <b>ev</b>en <b>low</b>er <b>co</b>st.

### Format conversion (skill 1.2.6)

**Row vs. columnar, in plain English.** <b>A</b> CSV <b>fi</b>le <b>sto</b>res <b>da</b>ta **row by row**: <b>t</b>o <b>s</b>um <b>o</b>ne <b>col</b>umn <b>y</b>ou <b>mu</b>st <b>re</b>ad <b>eve</b>ry <b>r</b>ow <b>i</b>n <b>fu</b>ll. <b>A</b> **columnar** <b>for</b>mat (<b>Parq</b>uet, ORC) <b>sto</b>res **each column together**, <b>wi</b>th <b>ty</b>pe <b>inform</b>ation <b>a</b>nd <b>compre</b>ssion. <b>A</b> <b>que</b>ry <b>th</b>at <b>nee</b>ds 2 <b>o</b>f 50 <b>colu</b>mns <b>rea</b>ds <b>on</b>ly <b>tho</b>se 2, <b>a</b>nd <b>simi</b>lar <b>val</b>ues <b>ne</b>xt <b>t</b>o <b>ea</b>ch <b>oth</b>er <b>comp</b>ress <b>extre</b>mely <b>we</b>ll. <b>Sin</b>ce <b>Ath</b>ena <b>bil</b>ls <b>p</b>er <b>by</b>te <b>scan</b>ned, <b>conve</b>rting CSV → <b>Parq</b>uet <b>comm</b>only <b>cu</b>ts <b>co</b>st <b>a</b>nd <b>ti</b>me <b>b</b>y 90% <b>o</b>r <b>mo</b>re. **Avro** <b>i</b>s <b>r</b>ow-<b>bas</b>ed <b>b</b>ut <b>sto</b>res <b>i</b>ts <b>sch</b>ema <b>ins</b>ide <b>t</b>he <b>fi</b>le <b>a</b>nd <b>hand</b>les <b>sch</b>ema <b>chan</b>ges <b>grace</b>fully, <b>s</b>o <b>i</b>t <b>sui</b>ts <b>strea</b>ming <b>a</b>nd <b>Kaf</b>ka <b>whe</b>re <b>reco</b>rds <b>a</b>re <b>writ</b>ten <b>o</b>ne <b>a</b>t <b>a</b> <b>ti</b>me.

**Splittable** <b>mea</b>ns <b>a</b> <b>b</b>ig <b>fi</b>le <b>c</b>an <b>b</b>e <b>c</b>ut <b>in</b>to <b>pie</b>ces <b>th</b>at <b>diffe</b>rent <b>work</b>ers <b>re</b>ad <b>i</b>n <b>para</b>llel. <b>Gz</b>ip-<b>compr</b>essed <b>te</b>xt <b>i</b>s *<b>n</b>ot* <b>split</b>table: <b>o</b>ne <b>wor</b>ker <b>mu</b>st <b>re</b>ad <b>t</b>he <b>ent</b>ire <b>fi</b>le <b>alo</b>ne, <b>s</b>o <b>a</b> <b>f</b>ew <b>hu</b>ge .<b>g</b>z <b>fil</b>es <b>ma</b>ke <b>Spa</b>rk <b>sl</b>ow.

| <b>For</b>mat | <b>Lay</b>out | <b>Split</b>table | <b>Be</b>st <b>f</b>or |
|---|---|---|---|
| CSV | <b>R</b>ow, <b>te</b>xt | <b>Y</b>es (<b>uncomp</b>ressed <b>o</b>r <b>wi</b>th [<b>split</b>table](00-data-basics-for-beginners.md#compression-and-splittable) <b>cod</b>ec) | <b>Inges</b>tion, <b>interc</b>hange |
| JSON | <b>R</b>ow, <b>te</b>xt, <b>nes</b>ted | <b>Y</b>es, <b>li</b>ne-<b>delim</b>ited | APIs, <b>lo</b>gs |
| **Parquet** | **Columnar**, <b>typ</b>ed, <b>compr</b>essed | ✅ | **Analytics (Athena, Spectrum, Spark)**: <b>re</b>ad <b>on</b>ly <b>nee</b>ded <b>colu</b>mns |
| **ORC** | <b>Colu</b>mnar | ✅ | <b>Hi</b>ve-<b>bas</b>ed <b>analy</b>tics |
| **[Avro](00-data-basics-for-beginners.md#avro)** | <b>R</b>ow, <b>sch</b>ema <b>i</b>n <b>fi</b>le | ✅ | <b>Strea</b>ming, <b>Kaf</b>ka, <b>sch</b>ema <b>evolu</b>tion, <b>wri</b>te-<b>hea</b>vy |

**Compression codecs:** **Snappy** (<b>fa</b>st, <b>defa</b>ult <b>f</b>or <b>Parq</b>uet), **GZIP** (<b>hi</b>gh <b>compre</b>ssion; <b>a</b> <b>gzip</b>ped CSV/JSON <b>fi</b>le <b>i</b>s **not splittable**, <b>s</b>o <b>o</b>ne <b>wor</b>ker <b>p</b>er <b>fi</b>le), **Zstandard [ZSTD]** (<b>go</b>od <b>bala</b>nce), **BZIP2** (<b>split</b>table <b>b</b>ut <b>sl</b>ow), **LZO** (<b>split</b>table <b>wi</b>th <b>ind</b>ex).

**Ways to convert CSV/JSON → Parquet:**
1. **Firehose record format conversion** (<b>strea</b>ming, <b>n</b>o <b>co</b>de)
2. **Glue job** (`write_dynamic_frame` <b>wi</b>th `format="parquet"`)
3. **Athena CTAS** (`CREATE TABLE … WITH (format='PARQUET', partitioned_by=…) AS SELECT …`)
4. **EMR/Spark** <b>a</b>t <b>ve</b>ry <b>lar</b>ge <b>sca</b>le
5. **DMS** <b>wi</b>th <b>a</b>n S3 <b>tar</b>get <b>i</b>n <b>Parq</b>uet <b>for</b>mat

**Exam traps (formats).** "<b>Analy</b>tics <b>o</b>n S3 <b>wi</b>th <b>Ath</b>ena/<b>Spec</b>trum" → **Parquet**. "<b>Strea</b>ming/<b>Kaf</b>ka, <b>sch</b>ema <b>evolu</b>tion" → **Avro**. "<b>Gz</b>ip CSV, <b>j</b>ob <b>i</b>s <b>sl</b>ow" → <b>n</b>ot <b>split</b>table, <b>conv</b>ert <b>t</b>o <b>Parq</b>uet. "<b>Conv</b>ert <b>strea</b>ming JSON → <b>Parq</b>uet, <b>n</b>o <b>co</b>de" → **Firehose record format conversion**. "<b>Conv</b>ert <b>exis</b>ting S3 <b>tab</b>le <b>t</b>o <b>Parq</b>uet <b>wi</b>th SQL" → **Athena CTAS**.

### Troubleshooting transformations (skill 1.2.7)

**Spark vocabulary you need for the table.** <b>A</b> <b>Spa</b>rk <b>j</b>ob <b>h</b>as <b>o</b>ne **driver** (<b>t</b>he <b>plan</b>ner, <b>hol</b>ds <b>t</b>he <b>fin</b>al <b>resu</b>lts) <b>a</b>nd <b>ma</b>ny **executors** (<b>work</b>ers <b>th</b>at <b>proc</b>ess <b>parti</b>tions). <b>Wo</b>rk <b>i</b>s <b>spl</b>it <b>in</b>to *<b>tas</b>ks*, <b>o</b>ne <b>p</b>er <b>da</b>ta <b>parti</b>tion. <b>A</b> **shuffle** <b>i</b>s <b>wh</b>en <b>da</b>ta <b>mu</b>st <b>b</b>e <b>redistr</b>ibuted <b>betw</b>een <b>work</b>ers (<b>f</b>or <b>joi</b>ns <b>a</b>nd <b>gro</b>up-<b>b</b>ys), <b>whi</b>ch <b>i</b>s <b>sl</b>ow. **Data skew** <b>mea</b>ns <b>o</b>ne <b>k</b>ey (<b>s</b>ay `customer_id = NULL`) <b>h</b>as <b>mo</b>st <b>o</b>f <b>t</b>he <b>ro</b>ws, <b>s</b>o <b>o</b>ne <b>ta</b>sk <b>ge</b>ts <b>hu</b>ge <b>whi</b>le <b>oth</b>ers <b>fin</b>ish <b>ear</b>ly: <b>t</b>he <b>j</b>ob <b>appe</b>ars <b>t</b>o <b>ha</b>ng <b>o</b>n <b>i</b>ts <b>la</b>st <b>ta</b>sk. **Small-file problem**: <b>thous</b>ands <b>o</b>f <b>ti</b>ny <b>fil</b>es <b>me</b>an <b>t</b>he <b>dri</b>ver <b>spe</b>nds <b>a</b>ll <b>i</b>ts <b>ti</b>me <b>list</b>ing/<b>open</b>ing <b>fil</b>es <b>inst</b>ead <b>o</b>f <b>proce</b>ssing.

| <b>Symp</b>tom | <b>Lik</b>ely <b>cau</b>se | <b>F</b>ix |
|---|---|---|
| <b>Gl</b>ue/<b>Spa</b>rk **driver** <b>O</b>ut <b>O</b>f <b>Mem</b>ory (OOM) | `collect()` <b>t</b>o <b>dri</b>ver, <b>o</b>r <b>mill</b>ions <b>o</b>f <b>sma</b>ll <b>fil</b>es <b>trac</b>ked <b>b</b>y <b>dri</b>ver | <b>Avo</b>id `collect`, <b>u</b>se `groupFiles`/`groupSize` <b>t</b>o <b>gro</b>up <b>sma</b>ll <b>fil</b>es, <b>big</b>ger <b>wor</b>ker <b>ty</b>pe |
| **Executor** OOM / <b>o</b>ne <b>ta</b>sk <b>ru</b>ns <b>fore</b>ver | **Data skew**: <b>o</b>ne <b>k</b>ey <b>h</b>as <b>mo</b>st <b>ro</b>ws | <b>Sa</b>lt <b>t</b>he <b>k</b>ey, <b>repart</b>ition, <b>broad</b>cast <b>jo</b>in <b>t</b>he <b>sma</b>ll <b>tab</b>le, <b>lar</b>ger <b>work</b>ers |
| <b>J</b>ob <b>sl</b>ow <b>read</b>ing S3 | <b>Ma</b>ny <b>ti</b>ny <b>fil</b>es, <b>n</b>o <b>parti</b>tion <b>prun</b>ing, GZIP CSV | <b>Comp</b>act <b>fil</b>es (128 MB–1 GB), <b>push</b>down <b>predi</b>cates, <b>Parq</b>uet |
| <b>Gl</b>ue <b>j</b>ob <b>c</b>an't <b>rea</b>ch RDS | <b>Netwo</b>rking | <b>Gl</b>ue <b>conne</b>ction <b>i</b>n <b>corr</b>ect VPC/<b>sub</b>net, <b>se</b>lf-<b>refere</b>ncing <b>Secu</b>rity <b>Gro</b>up (SG) <b>ru</b>le, <b>rou</b>te/NAT, DB SG <b>all</b>ows <b>Gl</b>ue SG |
| <b>Ath</b>ena `HIVE_PARTITION_SCHEMA_MISMATCH` | <b>Parti</b>tion <b>sch</b>ema <b>diff</b>ers <b>fr</b>om <b>tab</b>le <b>sch</b>ema | <b>Upd</b>ate <b>parti</b>tions / <b>recr</b>awl <b>wi</b>th "<b>upd</b>ate <b>a</b>ll <b>parti</b>tions <b>fr</b>om <b>tab</b>le" |
| <b>Ath</b>ena <b>doe</b>sn't <b>s</b>ee <b>n</b>ew <b>parti</b>tions | <b>Parti</b>tions <b>n</b>ot <b>regis</b>tered | `MSCK REPAIR TABLE`, `ALTER TABLE ADD PARTITION`, **partition projection**, <b>o</b>r <b>rer</b>un <b>craw</b>ler |
| <b>Reds</b>hift `COPY` <b>fai</b>ls | <b>B</b>ad <b>ro</b>ws, <b>ty</b>pe <b>mism</b>atch, <b>wro</b>ng <b>delim</b>iter | <b>Che</b>ck `STL_LOAD_ERRORS` / `SYS_LOAD_ERROR_DETAIL`; <b>u</b>se `MAXERROR` <b>caref</b>ully |
| <b>Craw</b>ler <b>crea</b>tes <b>ma</b>ny <b>tab</b>les <b>inst</b>ead <b>o</b>f <b>o</b>ne | <b>Incons</b>istent <b>sche</b>mas <b>o</b>r <b>fol</b>der <b>struc</b>ture | "<b>Cre</b>ate <b>a</b> <b>sin</b>gle <b>sch</b>ema <b>f</b>or <b>ea</b>ch S3 <b>pa</b>th" <b>opt</b>ion, <b>consi</b>stent <b>form</b>ats, <b>s</b>et <b>tab</b>le <b>lev</b>el |

**Where to look:** CloudWatch <b>Lo</b>gs (<b>dri</b>ver <b>a</b>nd <b>exec</b>utor <b>lo</b>gs), **Glue job metrics / job run insights**, **Spark User Interface [UI]** (<b>Gl</b>ue <b>a</b>nd EMR) <b>f</b>or <b>sta</b>ges, <b>sk</b>ew, <b>shuf</b>fle <b>si</b>ze, EMR <b>st</b>ep <b>lo</b>gs <b>i</b>n S3.

**Exam traps (troubleshooting).** <b>Dri</b>ver OOM → <b>avo</b>id `collect()`, <b>gro</b>up <b>sma</b>ll <b>fil</b>es, <b>lar</b>ger <b>work</b>ers. <b>O</b>ne <b>ta</b>sk <b>ru</b>ns <b>fore</b>ver → **data skew** → <b>sa</b>lt <b>ke</b>ys / <b>broad</b>cast <b>t</b>he <b>sma</b>ll <b>tab</b>le. <b>N</b>ew <b>parti</b>tions <b>invis</b>ible <b>i</b>n <b>Ath</b>ena → `MSCK REPAIR TABLE`, `ALTER TABLE ADD PARTITION`, **partition projection** <b>o</b>r <b>r</b>e-<b>r</b>un <b>craw</b>ler. <b>Gl</b>ue <b>can</b>not <b>rea</b>ch RDS → VPC, SG <b>se</b>lf-<b>refer</b>ence, <b>rou</b>te. COPY <b>fai</b>ls → `STL_LOAD_ERRORS`.

### Creating data APIs (skill 1.2.8)

**What it is.** <b>Somet</b>imes <b>t</b>he <b>cons</b>umer <b>i</b>s <b>a</b>n <b>applic</b>ation, <b>n</b>ot <b>a</b>n <b>anal</b>yst: <b>a</b> <b>w</b>eb <b>pa</b>ge <b>nee</b>ds "<b>t</b>he <b>la</b>st 10 <b>ord</b>ers <b>f</b>or <b>cust</b>omer 42" <b>ov</b>er HTTP. <b>A</b> <b>da</b>ta API <b>expo</b>ses <b>yo</b>ur <b>da</b>ta <b>thro</b>ugh <b>a</b> <b>sta</b>ble URL <b>s</b>o <b>oth</b>ers <b>d</b>o <b>n</b>ot <b>ne</b>ed <b>data</b>base <b>creden</b>tials. **API Gateway** <b>i</b>s <b>t</b>he <b>mana</b>ged <b>fro</b>nt <b>do</b>or (<b>authent</b>ication, <b>throt</b>tling, <b>cach</b>ing); <b>beh</b>ind <b>i</b>t <b>a</b> <b>Lam</b>bda <b>o</b>r <b>dir</b>ect <b>integr</b>ation <b>fetc</b>hes <b>t</b>he <b>da</b>ta. <b>Pi</b>ck <b>t</b>he <b>ba</b>ck <b>e</b>nd <b>b</b>y <b>acc</b>ess <b>patt</b>ern: <b>k</b>ey <b>look</b>ups <b>i</b>n <b>millis</b>econds → DynamoDB; <b>analy</b>tical SQL → <b>Reds</b>hift <b>o</b>r <b>Ath</b>ena (<b>the</b>se <b>a</b>re <b>asynch</b>ronous: <b>sub</b>mit <b>t</b>he <b>que</b>ry, <b>po</b>ll <b>f</b>or <b>sta</b>tus, <b>fet</b>ch <b>resu</b>lts). **AppSync** <b>ser</b>ves GraphQL, <b>whe</b>re <b>t</b>he <b>cli</b>ent <b>choo</b>ses <b>exac</b>tly <b>whi</b>ch <b>fie</b>lds <b>i</b>t <b>wan</b>ts.

| <b>Patt</b>ern | <b>U</b>se |
|---|---|
| **API Gateway → Lambda → DynamoDB** | <b>L</b>ow-<b>late</b>ncy <b>k</b>ey <b>look</b>ups |
| **API Gateway → Lambda → Redshift Data API** | <b>Exp</b>ose <b>wareh</b>ouse <b>quer</b>ies <b>with</b>out <b>mana</b>ging JDBC <b>connec</b>tions (<b>asy</b>nc: <b>sub</b>mit, <b>po</b>ll, <b>fet</b>ch) |
| **API Gateway → Lambda → Athena** | <b>A</b>d-<b>h</b>oc <b>quer</b>ies <b>ov</b>er <b>t</b>he <b>la</b>ke (<b>asy</b>nc, <b>resu</b>lts <b>i</b>n S3) |
| **AWS AppSync** (GraphQL) | <b>Flex</b>ible <b>cli</b>ent-<b>defi</b>ned <b>quer</b>ies <b>acr</b>oss <b>mult</b>iple <b>da</b>ta <b>sour</b>ces |
| **Redshift data sharing / Data Exchange** | <b>Sha</b>re <b>da</b>ta <b>wi</b>th <b>oth</b>er <b>tea</b>ms/<b>custo</b>mers <b>with</b>out <b>buil</b>ding <b>a</b>n API |

<b>A</b>dd: API <b>ke</b>ys/<b>usa</b>ge <b>pla</b>ns <b>o</b>r <b>Cogn</b>ito/[<b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement [IAM]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>a</b>ws-<b>i</b>am) <b>au</b>th, <b>cach</b>ing <b>i</b>n API <b>Gate</b>way, <b>throt</b>tling <b>lim</b>its.

**Exam traps (data APIs).** "<b>Millis</b>econd <b>k</b>ey <b>look</b>ups <b>f</b>or <b>a</b>n <b>a</b>pp" → API <b>Gate</b>way + <b>Lam</b>bda + DynamoDB. "<b>Exp</b>ose <b>wareh</b>ouse SQL, <b>n</b>o JDBC <b>t</b>o <b>man</b>age" → **Redshift Data API** (<b>asy</b>nc). "<b>Cli</b>ent <b>choo</b>ses <b>fie</b>lds / GraphQL" → **AppSync**. "<b>Sha</b>re <b>da</b>ta <b>wi</b>th <b>anot</b>her <b>te</b>am <b>o</b>r <b>cust</b>omer <b>with</b>out <b>a</b>n API" → <b>Reds</b>hift <b>da</b>ta <b>shar</b>ing / <b>Da</b>ta <b>Exch</b>ange.

### Volume, velocity, variety (skill 1.2.9)

**What they are.** <b>T</b>he "3 <b>V</b>s" <b>a</b>re <b>a</b> <b>qui</b>ck <b>w</b>ay <b>t</b>o <b>desc</b>ribe <b>a</b> <b>da</b>ta <b>prob</b>lem <b>a</b>nd <b>pi</b>ck <b>too</b>ls. *<b>Vol</b>ume* = <b>h</b>ow <b>mu</b>ch (<b>a</b> <b>lap</b>top <b>c</b>an <b>d</b>o <b>megab</b>ytes; <b>petab</b>ytes <b>ne</b>ed <b>distri</b>buted <b>syst</b>ems). *<b>Velo</b>city* = <b>h</b>ow <b>quic</b>kly <b>n</b>ew <b>da</b>ta <b>arri</b>ves <b>a</b>nd <b>h</b>ow <b>quic</b>kly <b>y</b>ou <b>mu</b>st <b>a</b>ct <b>o</b>n <b>i</b>t. *<b>Vari</b>ety* = <b>h</b>ow <b>ma</b>ny <b>sha</b>pes: **structured** (<b>ro</b>ws <b>a</b>nd <b>colu</b>mns <b>wi</b>th <b>a</b> <b>fix</b>ed <b>sch</b>ema, <b>li</b>ke <b>a</b>n RDS <b>tab</b>le), **semi-structured** (<b>se</b>lf-<b>descr</b>ibing <b>b</b>ut <b>flex</b>ible, <b>li</b>ke JSON <b>o</b>r XML) <b>a</b>nd **unstructured** (<b>n</b>o <b>sch</b>ema: <b>ima</b>ges, <b>aud</b>io, PDFs, <b>fr</b>ee <b>te</b>xt).

| <b>V</b> | <b>Mean</b>ing | <b>Des</b>ign <b>imp</b>act |
|---|---|---|
| **Volume** | <b>H</b>ow <b>mu</b>ch <b>da</b>ta (GB → PB) | <b>Distri</b>buted <b>proce</b>ssing (<b>Spa</b>rk/EMR/<b>Gl</b>ue), <b>colu</b>mnar <b>stor</b>age, <b>partit</b>ioning |
| **Velocity** | <b>H</b>ow <b>fa</b>st <b>i</b>t <b>arri</b>ves (<b>bat</b>ch → <b>re</b>al <b>ti</b>me) | <b>Bat</b>ch <b>jo</b>bs <b>v</b>s <b>strea</b>ming (KDS/MSK/<b>Fli</b>nk) |
| **Variety** | <b>Typ</b>es <b>o</b>f <b>da</b>ta | **Structured** (<b>tab</b>les, <b>fix</b>ed <b>sch</b>ema: RDS/<b>Reds</b>hift), **semi-structured** (JSON, <b>Exten</b>sible <b>Mar</b>kup <b>Lang</b>uage [XML], <b>Av</b>ro: S3 + <b>Gl</b>ue, <b>Reds</b>hift `SUPER`), **unstructured** (<b>ima</b>ges, <b>Port</b>able <b>Docu</b>ment <b>For</b>mat <b>fil</b>es [PDFs], <b>aud</b>io, <b>fr</b>ee <b>te</b>xt: S3 + <b>Artif</b>icial <b>Intell</b>igence [AI] <b>serv</b>ices/LLMs) |

### 🆕 Integrating LLMs for data processing (skill 1.2.10)

**What an LLM is, for a data engineer.** <b>A</b> <b>Lar</b>ge <b>Lang</b>uage <b>Mod</b>el <b>i</b>s <b>a</b>n AI <b>mod</b>el <b>th</b>at <b>rea</b>ds <b>te</b>xt <b>a</b>nd <b>wri</b>tes <b>te</b>xt. **Amazon Bedrock** <b>i</b>s <b>t</b>he AWS <b>serv</b>ice <b>th</b>at <b>giv</b>es <b>y</b>ou API <b>acc</b>ess <b>t</b>o <b>seve</b>ral LLMs (<b>y</b>ou <b>se</b>nd <b>a</b> <b>pro</b>mpt, <b>y</b>ou <b>g</b>et <b>a</b> <b>rep</b>ly) <b>with</b>out <b>host</b>ing <b>a</b>ny <b>mod</b>el. <b>I</b>n <b>a</b> <b>pipe</b>line, <b>t</b>he "<b>pro</b>mpt" <b>i</b>s <b>a</b> <b>rec</b>ord <b>pl</b>us <b>a</b>n <b>instru</b>ction ("<b>Ret</b>urn JSON <b>wi</b>th <b>fie</b>lds <b>cate</b>gory <b>a</b>nd <b>senti</b>ment <b>f</b>or <b>th</b>is <b>tic</b>ket") <b>a</b>nd <b>t</b>he <b>rep</b>ly <b>beco</b>mes <b>a</b> <b>n</b>ew <b>col</b>umn. LLM <b>cal</b>ls <b>a</b>re <b>sl</b>ow, <b>co</b>st <b>mon</b>ey <b>p</b>er <b>tok</b>en (<b>a</b> <b>tok</b>en <b>i</b>s <b>roug</b>hly <b>a</b> <b>wo</b>rd-<b>frag</b>ment), <b>a</b>nd <b>c</b>an <b>b</b>e <b>ra</b>te-<b>limi</b>ted, <b>whi</b>ch <b>dri</b>ves <b>t</b>he <b>des</b>ign <b>choi</b>ces <b>bel</b>ow.

**Why:** LLMs <b>tu</b>rn <b>unstru</b>ctured <b>te</b>xt <b>in</b>to <b>struc</b>tured <b>da</b>ta <b>ins</b>ide <b>a</b> <b>pipe</b>line: <b>clas</b>sify <b>supp</b>ort <b>tick</b>ets, <b>extr</b>act <b>enti</b>ties <b>fr</b>om <b>contr</b>acts, <b>summa</b>rize <b>ca</b>ll <b>transc</b>ripts, <b>standa</b>rdize <b>mes</b>sy <b>addre</b>sses, <b>trans</b>late, <b>o</b>r <b>det</b>ect <b>senti</b>ment.

**Reference architecture (batch):**

```
S3 raw documents ──► Glue / Lambda (chunk & clean, mask PII)
                         │
                         ├─ small volume / near real time ──► Bedrock InvokeModel / Converse API
                         └─ large volume / offline ─────────► Bedrock batch inference (JSONL in S3 → JSONL out)
                                                                   │
                                                  S3 curated (Parquet) ◄─ parse model output
                                                                   │
                                                     Glue Data Catalog ──► Athena / Redshift
```

**Integration options:**

| <b>Opt</b>ion | <b>Wh</b>en |
|---|---|
| **Lambda or Glue calling [Amazon Bedrock](00-data-basics-for-beginners.md#amazon-bedrock)** | <b>P</b>er-<b>rec</b>ord <b>enric</b>hment <b>i</b>n <b>a</b>n <b>exis</b>ting <b>pipe</b>line |
| **Step Functions optimized Bedrock integration** | <b>Orches</b>trated <b>work</b>flow; <b>ca</b>ll <b>a</b> <b>mod</b>el <b>dire</b>ctly <b>fr</b>om <b>a</b> <b>sta</b>te, <b>n</b>o <b>Lam</b>bda <b>nee</b>ded |
| **Bedrock batch inference** | <b>Lar</b>ge <b>data</b>sets, <b>n</b>ot <b>late</b>ncy-<b>sensi</b>tive → **lower cost than on-demand**, <b>avo</b>ids <b>throt</b>tling |
| **Redshift Machine Learning (ML) + Bedrock** (`CREATE EXTERNAL MODEL`) | <b>Anal</b>ysts <b>ca</b>ll <b>a</b> <b>Lar</b>ge <b>Lang</b>uage <b>Mod</b>el (LLM) <b>fr</b>om SQL <b>ins</b>ide <b>Reds</b>hift |
| **[Amazon Comprehend](00-data-basics-for-beginners.md#amazon-comprehend)** | <b>Stan</b>dard <b>Natu</b>ral <b>Lang</b>uage <b>Proce</b>ssing [NLP] (<b>senti</b>ment, <b>enti</b>ties, <b>Perso</b>nally <b>Identi</b>fiable <b>Inform</b>ation [PII], <b>lang</b>uage) <b>with</b>out <b>prom</b>pts. <b>Oft</b>en <b>simp</b>ler <b>a</b>nd <b>chea</b>per <b>f</b>or <b>tho</b>se <b>spec</b>ific <b>tas</b>ks. |
| **Amazon Q** (<b>i</b>n QuickSight / <b>Reds</b>hift <b>que</b>ry <b>edi</b>tor) | <b>Natu</b>ral <b>lang</b>uage → SQL <b>o</b>r <b>insi</b>ghts <b>f</b>or <b>peo</b>ple, <b>n</b>ot <b>pipe</b>line <b>proce</b>ssing |

**Design considerations:**
- **Throttling/quotas:** <b>back</b>off + <b>retr</b>ies, SQS <b>buffe</b>ring, <b>o</b>r <b>bat</b>ch <b>infer</b>ence.
- **Cost:** <b>tok</b>ens <b>i</b>n + <b>o</b>ut × <b>reco</b>rds. <b>U</b>se <b>t</b>he <b>smal</b>lest <b>mod</b>el <b>th</b>at <b>mee</b>ts <b>qual</b>ity; <b>bat</b>ch <b>f</b>or <b>bu</b>lk.
- **Determinism:** <b>l</b>ow <b>temper</b>ature, <b>a</b>sk <b>f</b>or **structured JSON output**, <b>vali</b>date <b>t</b>he <b>sch</b>ema, <b>se</b>nd <b>inva</b>lid <b>outp</b>uts <b>t</b>o <b>a</b> <b>ret</b>ry/DLQ <b>pa</b>th.
- **Privacy:** <b>ma</b>sk PII <b>bef</b>ore <b>send</b>ing (<b>Gl</b>ue <b>sensi</b>tive <b>da</b>ta <b>detec</b>tion / <b>Compr</b>ehend), <b>u</b>se **Bedrock Guardrails**, <b>u</b>se VPC <b>endpo</b>ints (PrivateLink). <b>Bedr</b>ock <b>doe</b>sn't <b>u</b>se <b>yo</b>ur <b>prom</b>pts <b>t</b>o <b>tra</b>in <b>ba</b>se <b>mod</b>els.

**Exam traps (3 Vs and LLMs).** <b>Unstru</b>ctured <b>da</b>ta (<b>ima</b>ges, PDFs, <b>aud</b>io) → <b>sto</b>re <b>i</b>n S3 <b>a</b>nd <b>u</b>se AI <b>serv</b>ices/LLMs; <b>se</b>mi-<b>struc</b>tured JSON → <b>Gl</b>ue + <b>Reds</b>hift `SUPER`. "<b>Lar</b>ge <b>vol</b>ume <b>o</b>f <b>te</b>xt <b>t</b>o <b>clas</b>sify <b>o</b>r <b>summa</b>rise, <b>co</b>st-<b>sensi</b>tive, <b>n</b>ot <b>late</b>ncy-<b>sensi</b>tive" → **Bedrock batch inference**. "<b>Anal</b>ysts <b>ca</b>ll <b>a</b>n LLM <b>fr</b>om SQL" → **Redshift ML `CREATE EXTERNAL MODEL`**. "<b>Stan</b>dard <b>senti</b>ment/<b>enti</b>ties/PII, <b>n</b>o <b>prom</b>pts" → **Comprehend**. "<b>Ca</b>ll <b>a</b> <b>mod</b>el <b>fr</b>om <b>a</b> <b>work</b>flow <b>wi</b>th <b>n</b>o <b>Lam</b>bda" → **Step Functions Bedrock integration**. <b>Alw</b>ays <b>ma</b>sk PII <b>bef</b>ore <b>send</b>ing <b>te</b>xt <b>t</b>o <b>a</b> <b>mod</b>el.

---

## Task 1.3: Orchestrate data pipelines

**What orchestration is.** <b>A</b> <b>re</b>al <b>pipe</b>line <b>i</b>s <b>ma</b>ny <b>ste</b>ps: <b>cra</b>wl <b>t</b>he <b>n</b>ew <b>fil</b>es, <b>r</b>un <b>a</b> <b>Gl</b>ue <b>j</b>ob, <b>che</b>ck <b>da</b>ta <b>qual</b>ity, <b>lo</b>ad <b>Reds</b>hift, <b>not</b>ify <b>some</b>one. *<b>Orchest</b>ration* <b>i</b>s <b>t</b>he <b>condu</b>ctor: <b>i</b>t <b>ru</b>ns <b>t</b>he <b>ste</b>ps <b>i</b>n <b>t</b>he <b>rig</b>ht <b>ord</b>er, <b>i</b>n <b>para</b>llel <b>whe</b>re <b>poss</b>ible, <b>retr</b>ies <b>fail</b>ures, <b>wai</b>ts <b>f</b>or <b>sl</b>ow <b>jo</b>bs, <b>bran</b>ches <b>o</b>n <b>resu</b>lts <b>a</b>nd <b>rai</b>ses <b>ale</b>rts. <b>With</b>out <b>i</b>t <b>y</b>ou <b>ha</b>ve <b>a</b> <b>pi</b>le <b>o</b>f <b>scri</b>pts <b>a</b>nd <b>n</b>o <b>id</b>ea <b>whi</b>ch <b>o</b>ne <b>fai</b>led. <b>Ea</b>ch <b>st</b>ep <b>sta</b>ys <b>sma</b>ll; <b>t</b>he <b>work</b>flow <b>defin</b>ition <b>i</b>s <b>t</b>he <b>sin</b>gle <b>pla</b>ce <b>th</b>at <b>sho</b>ws <b>t</b>he <b>who</b>le <b>pipe</b>line.

### Orchestration services (skill 1.3.1)

**How each works.**
- **AWS Step Functions** <b>le</b>ts <b>y</b>ou <b>dr</b>aw (<b>o</b>r <b>wri</b>te <b>i</b>n <b>Ama</b>zon <b>Sta</b>tes <b>Lang</b>uage, JSON) <b>a</b> **state machine**: <b>box</b>es (<b>sta</b>tes) <b>joi</b>ned <b>b</b>y <b>arr</b>ows. <b>A</b> <b>sta</b>te <b>c</b>an <b>ca</b>ll <b>a</b>n AWS <b>serv</b>ice <b>dire</b>ctly (<b>sta</b>rt <b>a</b> <b>Gl</b>ue <b>j</b>ob, <b>r</b>un <b>a</b>n <b>Ath</b>ena <b>que</b>ry, <b>publ</b>ish <b>t</b>o SNS), <b>ma</b>ke <b>a</b> <b>deci</b>sion (**Choice**), <b>r</b>un <b>bran</b>ches <b>a</b>t <b>t</b>he <b>sa</b>me <b>ti</b>me (**Parallel**), <b>lo</b>op <b>ov</b>er <b>a</b> <b>li</b>st (**Map**), <b>pau</b>se (**Wait**), <b>a</b>nd <b>eve</b>ry <b>sta</b>te <b>c</b>an <b>ha</b>ve **Retry** (<b>wi</b>th <b>back</b>off) <b>a</b>nd **Catch** (<b>g</b>o <b>t</b>o <b>a</b>n <b>err</b>or <b>pa</b>th). <b>Add</b>ing `.sync` <b>t</b>o <b>a</b>n <b>integr</b>ation <b>mak</b>es <b>t</b>he <b>work</b>flow *<b>wa</b>it* <b>unt</b>il <b>t</b>he <b>Gl</b>ue/EMR/<b>Bat</b>ch <b>j</b>ob <b>actu</b>ally <b>fini</b>shes, <b>inst</b>ead <b>o</b>f <b>ju</b>st <b>star</b>ting <b>i</b>t. **Standard** <b>workf</b>lows <b>a</b>re <b>dura</b>ble, <b>c</b>an <b>r</b>un <b>u</b>p <b>t</b>o <b>a</b> <b>ye</b>ar <b>a</b>nd <b>rec</b>ord <b>fu</b>ll <b>hist</b>ory; **Express** <b>workf</b>lows <b>a</b>re <b>f</b>or <b>ve</b>ry <b>hi</b>gh-<b>vol</b>ume, <b>sho</b>rt (≤5 <b>m</b>in) <b>wo</b>rk. **Distributed Map** <b>fa</b>ns <b>o</b>ut <b>ov</b>er <b>mill</b>ions <b>o</b>f S3 <b>obje</b>cts.
- **Amazon MWAA** <b>i</b>s <b>Apa</b>che <b>Airf</b>low <b>r</b>un <b>f</b>or <b>y</b>ou. <b>I</b>n <b>Airf</b>low <b>y</b>ou <b>wri</b>te <b>a</b> **DAG** (<b>Dire</b>cted <b>Acyc</b>lic <b>Gra</b>ph: <b>tas</b>ks <b>wi</b>th <b>o</b>ne-<b>w</b>ay <b>depend</b>encies <b>a</b>nd <b>n</b>o <b>loo</b>ps) <b>i</b>n <b>Pyt</b>hon, <b>usi</b>ng <b>hund</b>reds <b>o</b>f <b>rea</b>dy-<b>ma</b>de *<b>opera</b>tors* <b>f</b>or AWS <b>a</b>nd <b>thi</b>rd-<b>par</b>ty <b>syst</b>ems. <b>I</b>t <b>i</b>s <b>a</b> <b>big</b>ger, <b>alw</b>ays-<b>o</b>n <b>enviro</b>nment <b>th</b>an <b>St</b>ep <b>Funct</b>ions, <b>cho</b>sen <b>mai</b>nly <b>beca</b>use <b>a</b> <b>te</b>am <b>alre</b>ady <b>h</b>as <b>Airf</b>low <b>ski</b>lls <b>o</b>r DAGs.
- **Glue workflows** <b>cha</b>in <b>Gl</b>ue <b>craw</b>lers <b>a</b>nd <b>jo</b>bs <b>usi</b>ng <b>trig</b>gers; <b>sim</b>ple <b>a</b>nd <b>fr</b>ee <b>o</b>f <b>ext</b>ra <b>serv</b>ices, <b>b</b>ut <b>th</b>ey <b>on</b>ly <b>orches</b>trate <b>Gl</b>ue.
- **EventBridge** <b>do</b>es <b>n</b>ot <b>r</b>un <b>a</b> <b>mul</b>ti-<b>st</b>ep <b>proc</b>ess <b>b</b>y <b>its</b>elf; <b>i</b>t *<b>sta</b>rts* <b>thi</b>ngs <b>fr</b>om <b>sched</b>ules <b>a</b>nd <b>eve</b>nts.
- **Lambda** <b>ru</b>ns <b>co</b>de <b>f</b>or <b>o</b>ne <b>st</b>ep; <b>i</b>t <b>i</b>s <b>n</b>ot <b>a</b>n <b>orches</b>trator (15-<b>min</b>ute <b>lim</b>it, <b>n</b>o <b>mem</b>ory <b>betw</b>een <b>invoca</b>tions).

| <b>Serv</b>ice | <b>Be</b>st <b>f</b>or | <b>K</b>ey <b>fac</b>ts |
|---|---|---|
| **AWS Step Functions** | <b>Serve</b>rless <b>workf</b>lows <b>call</b>ing <b>ma</b>ny AWS <b>serv</b>ices | <b>Vis</b>ual <b>sta</b>te <b>mach</b>ines (<b>Ama</b>zon <b>Sta</b>tes <b>Lang</b>uage [ASL] JSON); **Standard** (<b>u</b>p <b>t</b>o 1 <b>ye</b>ar, <b>exac</b>tly-<b>on</b>ce, <b>fu</b>ll <b>hist</b>ory) <b>v</b>s **Express** (<b>u</b>p <b>t</b>o 5 <b>m</b>in, <b>ve</b>ry <b>hi</b>gh <b>vol</b>ume, <b>a</b>t-<b>lea</b>st-<b>on</b>ce, <b>chea</b>per); `.sync` <b>wai</b>ts <b>f</b>or <b>Gl</b>ue/EMR/<b>Ath</b>ena/<b>Bat</b>ch <b>jo</b>bs <b>t</b>o <b>fin</b>ish; **Retry**/**Catch** <b>p</b>er <b>sta</b>te; **Parallel**, **Choice**, **Wait**, **Map**; **Distributed Map** <b>proce</b>sses <b>mill</b>ions <b>o</b>f S3 <b>obje</b>cts <b>i</b>n <b>para</b>llel |
| **Amazon MWAA** | <b>Apa</b>che <b>Airf</b>low <b>Dire</b>cted <b>Acyc</b>lic <b>Gra</b>phs (DAGs) <b>writ</b>ten <b>i</b>n <b>Pyt</b>hon | <b>Pi</b>ck <b>wh</b>en <b>t</b>he <b>te</b>am <b>alre</b>ady <b>us</b>es <b>Airf</b>low, <b>nee</b>ds <b>ma</b>ny <b>thi</b>rd-<b>par</b>ty/<b>op</b>en-<b>sou</b>rce <b>opera</b>tors, <b>o</b>r <b>comp</b>lex <b>depen</b>dency <b>sched</b>uling. DAGs <b>a</b>nd <b>plug</b>ins/<b>requir</b>ements <b>li</b>ve <b>i</b>n <b>a</b>n S3 <b>buc</b>ket. |
| **AWS Glue workflows** | <b>Cha</b>ins <b>o</b>f <b>Gl</b>ue <b>craw</b>lers <b>a</b>nd <b>jo</b>bs <b>on</b>ly | <b>Trig</b>gers (<b>sched</b>uled, <b>o</b>n-<b>dem</b>and, <b>condit</b>ional <b>o</b>n <b>succ</b>ess/<b>fail</b>ure/<b>compl</b>etion); <b>simp</b>lest <b>f</b>or <b>Gl</b>ue-<b>on</b>ly <b>pipel</b>ines |
| **Amazon EventBridge** | <b>Eve</b>nt-<b>dri</b>ven <b>sta</b>rts <b>a</b>nd <b>sched</b>ules | <b>Sta</b>rts <b>a</b>ny <b>o</b>f <b>t</b>he <b>abo</b>ve <b>o</b>n S3 <b>eve</b>nts, <b>sched</b>ules, <b>o</b>r <b>cus</b>tom <b>eve</b>nts |
| **AWS Lambda** | <b>Gl</b>ue <b>co</b>de <b>betw</b>een <b>ste</b>ps | <b>N</b>ot <b>a</b>n <b>orches</b>trator <b>b</b>y <b>its</b>elf (15 <b>m</b>in <b>lim</b>it, <b>n</b>o <b>sta</b>te) |

**Choosing:**
- <b>On</b>ly <b>Gl</b>ue <b>jo</b>bs <b>a</b>nd <b>craw</b>lers → **Glue workflows**
- <b>Mix</b>ed AWS <b>serv</b>ices, <b>serve</b>rless, <b>lea</b>st <b>o</b>ps → **Step Functions**
- <b>Exis</b>ting <b>Airf</b>low / <b>Pyt</b>hon DAGs / <b>op</b>en-<b>sou</b>rce <b>portab</b>ility → **MWAA**
- "<b>Sta</b>rt <b>t</b>he <b>pipe</b>line <b>wh</b>en <b>a</b> <b>fi</b>le <b>lan</b>ds" → **EventBridge rule → Step Functions**

**Reference architecture (daily batch pipeline):**

```
EventBridge (cron 02:00) ──► Step Functions (Standard)
      1. Glue crawler (raw)              [.sync]
      2. Glue job: raw → curated Parquet [.sync, Retry x3 with backoff]
      3. Glue Data Quality evaluation    [Choice: pass/fail]
      4. Parallel:
           a. Redshift COPY via Data API
           b. Athena CTAS for aggregates
      Catch (any failure) ──► SNS topic ──► email / Slack / on-call
```

**Exam traps (orchestration).** <b>On</b>ly <b>Gl</b>ue <b>jo</b>bs/<b>craw</b>lers → **Glue workflows**. <b>Mix</b>ed AWS <b>serv</b>ices, <b>serve</b>rless, <b>lea</b>st <b>o</b>ps → **Step Functions**. <b>Exis</b>ting <b>Airf</b>low DAGs / <b>op</b>en-<b>sou</b>rce <b>portab</b>ility → **MWAA**. <b>Sta</b>rt <b>wh</b>en <b>a</b> <b>fi</b>le <b>lan</b>ds → **EventBridge rule → Step Functions**. <b>Wa</b>it <b>f</b>or <b>a</b> <b>Gl</b>ue <b>j</b>ob <b>t</b>o <b>fin</b>ish <b>ins</b>ide <b>a</b> <b>work</b>flow → **`.sync` integration**. ETL <b>lon</b>ger <b>th</b>an 5 <b>minu</b>tes → **Standard**, <b>n</b>ot <b>Expr</b>ess. <b>Mill</b>ions <b>o</b>f S3 <b>obje</b>cts <b>i</b>n <b>para</b>llel → **Distributed Map**.

### Building resilient, scalable pipelines (skill 1.3.2)

**What the words mean.** *<b>Fau</b>lt <b>toler</b>ance*: <b>a</b> <b>fail</b>ure <b>i</b>n <b>o</b>ne <b>pa</b>rt <b>do</b>es <b>n</b>ot <b>lo</b>se <b>da</b>ta <b>o</b>r <b>st</b>op <b>every</b>thing. *<b>Resil</b>ience*: <b>i</b>t <b>reco</b>vers <b>b</b>y <b>its</b>elf (<b>retr</b>ies, <b>fallb</b>acks). *<b>Idempo</b>tency*: <b>runn</b>ing <b>t</b>he <b>sa</b>me <b>st</b>ep <b>twi</b>ce <b>giv</b>es <b>t</b>he <b>sa</b>me <b>res</b>ult, <b>s</b>o <b>retr</b>ies <b>a</b>re <b>sa</b>fe (<b>overw</b>rite <b>a</b> <b>parti</b>tion, <b>rat</b>her <b>th</b>an <b>app</b>end <b>dupli</b>cates). *<b>Decou</b>pling*: <b>p</b>ut <b>a</b> <b>que</b>ue <b>o</b>r <b>str</b>eam <b>betw</b>een <b>sta</b>ges <b>s</b>o <b>a</b> <b>sl</b>ow <b>o</b>r <b>bro</b>ken <b>sta</b>ge <b>do</b>es <b>n</b>ot <b>ta</b>ke <b>do</b>wn <b>t</b>he <b>o</b>ne <b>bef</b>ore <b>i</b>t. *<b>Checkpo</b>inting*: <b>sa</b>ve <b>prog</b>ress <b>s</b>o <b>a</b> <b>rest</b>art <b>resu</b>mes <b>inst</b>ead <b>o</b>f <b>star</b>ting <b>ov</b>er. <b>T</b>he <b>tab</b>le <b>ma</b>ps <b>ea</b>ch <b>qual</b>ity <b>t</b>o <b>t</b>he AWS <b>techn</b>ique.

| <b>Qual</b>ity | <b>Techn</b>ique |
|---|---|
| **Fault tolerance** | <b>Retr</b>ies <b>wi</b>th <b>expone</b>ntial <b>back</b>off, <b>Cat</b>ch → <b>fall</b>back/<b>ale</b>rt, **dead-letter queues** (SQS DLQ, <b>Lam</b>bda <b>o</b>n-<b>fail</b>ure <b>destin</b>ations), <b>checkpo</b>inting (<b>bookm</b>arks, KCL, <b>Fli</b>nk) |
| **Idempotency** | <b>R</b>e-<b>runn</b>ing <b>a</b> <b>st</b>ep <b>giv</b>es <b>t</b>he <b>sa</b>me <b>res</b>ult: <b>overw</b>rite <b>parti</b>tions <b>inst</b>ead <b>o</b>f <b>appen</b>ding, <b>u</b>se `MERGE`/<b>upse</b>rts, <b>determi</b>nistic <b>out</b>put <b>pat</b>hs |
| **Availability** | <b>Mul</b>ti-AZ <b>mana</b>ged <b>serv</b>ices, <b>deco</b>uple <b>sta</b>ges <b>wi</b>th SQS/KDS <b>s</b>o <b>o</b>ne <b>sl</b>ow <b>sta</b>ge <b>doe</b>sn't <b>bre</b>ak <b>oth</b>ers |
| **Scalability** | <b>Serve</b>rless/<b>au</b>to-<b>scal</b>ing <b>serv</b>ices (<b>Gl</b>ue <b>Au</b>to <b>Scal</b>ing, KDS <b>o</b>n-<b>dem</b>and, <b>Lam</b>bda, EMR <b>mana</b>ged <b>scal</b>ing), <b>parti</b>tion <b>da</b>ta <b>f</b>or <b>parall</b>elism |
| **Performance** | <b>Para</b>llel <b>sta</b>tes, <b>Distri</b>buted <b>M</b>ap, <b>colu</b>mnar <b>form</b>ats, <b>rig</b>ht-<b>siz</b>ed <b>comp</b>ute |

**Exam traps (resilience).** <b>Trans</b>ient <b>fail</b>ure → **Retry with exponential backoff**. <b>Perma</b>nent <b>fail</b>ure → **Catch → fallback / SNS alert**. <b>Mess</b>ages <b>th</b>at <b>ke</b>ep <b>fail</b>ing → **DLQ**. <b>Dupli</b>cates <b>aft</b>er <b>a</b> <b>ret</b>ry → <b>ma</b>ke <b>wri</b>tes **idempotent** (<b>overw</b>rite <b>parti</b>tions, `MERGE`). <b>Sl</b>ow <b>sta</b>ge <b>blo</b>cks <b>t</b>he <b>prev</b>ious <b>sta</b>ge → <b>deco</b>uple <b>wi</b>th SQS/KDS.

### Serverless workflows (skill 1.3.3)

**What it means.** "<b>Serve</b>rless" <b>serv</b>ices <b>ha</b>ve <b>n</b>o <b>serv</b>ers <b>f</b>or <b>y</b>ou <b>t</b>o <b>si</b>ze, <b>pat</b>ch <b>o</b>r <b>p</b>ay <b>f</b>or <b>whi</b>le <b>id</b>le. <b>Th</b>ey <b>sca</b>le <b>o</b>n <b>dem</b>and <b>a</b>nd <b>bi</b>ll <b>p</b>er <b>requ</b>est <b>o</b>r <b>p</b>er <b>sec</b>ond. <b>A</b> <b>serve</b>rless <b>work</b>flow <b>stit</b>ches <b>su</b>ch <b>serv</b>ices <b>toge</b>ther <b>wi</b>th <b>eve</b>nts, <b>s</b>o <b>t</b>he <b>pipe</b>line <b>cos</b>ts <b>noth</b>ing <b>betw</b>een <b>ru</b>ns.

<b>A</b> <b>ful</b>ly <b>serve</b>rless <b>pipe</b>line: **S3 → EventBridge → Step Functions → Lambda / Glue / Athena / Redshift Serverless → SNS**. <b>The</b>re <b>a</b>re <b>n</b>o <b>serv</b>ers <b>t</b>o <b>pat</b>ch <b>a</b>nd <b>every</b>thing <b>sca</b>les <b>automat</b>ically, <b>s</b>o <b>i</b>t's <b>usua</b>lly <b>t</b>he <b>ans</b>wer <b>f</b>or "<b>lea</b>st <b>operat</b>ional <b>over</b>head."

<b>Mainte</b>nance <b>poi</b>nts: <b>vers</b>ion <b>t</b>he <b>sta</b>te <b>mach</b>ine <b>defin</b>ition <b>i</b>n <b>G</b>it <b>a</b>nd <b>dep</b>loy <b>wi</b>th IaC/SAM; <b>u</b>se CloudWatch <b>metr</b>ics (`ExecutionsFailed`, `ExecutionsTimedOut`) <b>a</b>nd <b>X</b>-<b>R</b>ay <b>trac</b>ing; <b>u</b>se <b>St</b>ep <b>Funct</b>ions <b>vers</b>ions <b>a</b>nd <b>alia</b>ses <b>f</b>or <b>sa</b>fe <b>roll</b>out.

**Exam traps (serverless).** "<b>Lea</b>st <b>operat</b>ional <b>over</b>head <b>pipe</b>line" → S3 → EventBridge → <b>St</b>ep <b>Funct</b>ions → <b>Lam</b>bda/<b>Gl</b>ue/<b>Ath</b>ena → SNS. <b>Moni</b>tor <b>wi</b>th `ExecutionsFailed` / `ExecutionsTimedOut` <b>a</b>nd <b>X</b>-<b>R</b>ay; <b>dep</b>loy <b>sta</b>te <b>mach</b>ines <b>wi</b>th SAM/IaC.

### Notifications and alerts (skill 1.3.4)

**What they are.** **SNS (Simple Notification Service)** <b>i</b>s <b>a</b> <b>loudsp</b>eaker: <b>y</b>ou <b>publ</b>ish <b>o</b>ne <b>mess</b>age <b>t</b>o <b>a</b> *<b>top</b>ic* <b>a</b>nd SNS <b>pus</b>hes <b>cop</b>ies <b>t</b>o <b>eve</b>ry <b>subsc</b>riber (<b>ema</b>il, SMS, HTTP <b>endp</b>oint, <b>Lam</b>bda, SQS <b>que</b>ue). **SQS (Simple Queue Service)** <b>i</b>s <b>a</b> <b>mail</b>box: <b>produ</b>cers <b>dr</b>op <b>mess</b>ages <b>i</b>n, <b>consu</b>mers *<b>pu</b>ll* <b>th</b>em <b>wh</b>en <b>rea</b>dy; <b>a</b> <b>mess</b>age <b>sta</b>ys <b>unt</b>il <b>a</b> <b>cons</b>umer <b>proce</b>sses <b>a</b>nd <b>dele</b>tes <b>i</b>t, <b>a</b>nd <b>mess</b>ages <b>th</b>at <b>ke</b>ep <b>fail</b>ing <b>mo</b>ve <b>t</b>o <b>a</b> **dead-letter queue (DLQ)** <b>f</b>or <b>inspe</b>ction. <b>U</b>se SNS <b>t</b>o <b>te</b>ll <b>peo</b>ple <b>o</b>r <b>ma</b>ny <b>syst</b>ems <b>somet</b>hing <b>happ</b>ened; <b>u</b>se SQS <b>t</b>o <b>ho</b>ld <b>wo</b>rk <b>s</b>o <b>a</b> <b>sl</b>ow <b>cons</b>umer <b>i</b>s <b>n</b>ot <b>overwh</b>elmed. <b>Combi</b>ning <b>th</b>em (SNS → <b>seve</b>ral SQS <b>que</b>ues) <b>giv</b>es <b>f</b>an-<b>o</b>ut <b>wi</b>th <b>buffe</b>ring.

| | <b>Ama</b>zon SNS | <b>Ama</b>zon SQS |
|---|---|---|
| <b>Mod</b>el | **Push**, <b>p</b>ub/<b>s</b>ub | **Pull**, <b>que</b>ue |
| <b>U</b>se | <b>Ale</b>rts <b>t</b>o <b>ema</b>il/<b>Sho</b>rt <b>Mess</b>age <b>Serv</b>ice (SMS)/HTTP/<b>Lam</b>bda; <b>f</b>an-<b>o</b>ut <b>t</b>o <b>ma</b>ny <b>subscr</b>ibers | <b>Buf</b>fer <b>wo</b>rk, <b>deco</b>uple <b>produ</b>cers/<b>consu</b>mers, DLQ <b>f</b>or <b>fail</b>ures |
| <b>Typi</b>cal <b>ex</b>am <b>u</b>se | "<b>Not</b>ify <b>t</b>he <b>te</b>am <b>wh</b>en <b>t</b>he <b>Gl</b>ue <b>j</b>ob <b>fai</b>ls" | "<b>Ho</b>ld <b>fai</b>led <b>mess</b>ages <b>f</b>or <b>lat</b>er <b>reproc</b>essing", "<b>smo</b>oth <b>spi</b>kes <b>in</b>to <b>a</b> <b>data</b>base" |

<b>Com</b>mon <b>ale</b>rt <b>wir</b>ing: **Glue job state change → EventBridge rule → SNS**; **CloudWatch alarm → SNS**; **Step Functions Catch → SNS publish**. <b>U</b>se **SNS First-In, First-Out (FIFO) + SQS FIFO** <b>wh</b>en <b>ord</b>er <b>a</b>nd <b>exac</b>tly-<b>on</b>ce <b>deli</b>very <b>mat</b>ter.

**Exam traps (alerts).** "<b>Not</b>ify <b>t</b>he <b>te</b>am <b>wh</b>en <b>a</b> <b>Gl</b>ue <b>j</b>ob <b>fai</b>ls" → **EventBridge rule on Glue job state change → SNS**. "<b>Ho</b>ld <b>fai</b>led <b>mess</b>ages <b>f</b>or <b>reproc</b>essing / <b>smo</b>oth <b>spi</b>kes" → **SQS (+ DLQ)**. "<b>Sa</b>me <b>eve</b>nt <b>t</b>o <b>seve</b>ral <b>indepe</b>ndent <b>proce</b>ssors" → **SNS → multiple SQS queues**. "<b>Ord</b>er <b>a</b>nd <b>exac</b>tly-<b>on</b>ce <b>mat</b>ter" → **FIFO** <b>top</b>ic/<b>que</b>ue.

---

## Task 1.4: Apply programming concepts

**What this task covers.** <b>Pipel</b>ines <b>a</b>re <b>soft</b>ware. <b>Th</b>is <b>ta</b>sk <b>che</b>cks <b>th</b>at <b>y</b>ou <b>c</b>an <b>wri</b>te <b>th</b>em <b>effici</b>ently (<b>s</b>o <b>th</b>ey <b>r</b>un <b>fas</b>ter <b>a</b>nd <b>co</b>st <b>le</b>ss), <b>confi</b>gure <b>Lam</b>bda <b>prop</b>erly, <b>u</b>se <b>t</b>he <b>rig</b>ht <b>langu</b>ages, <b>a</b>nd <b>app</b>ly <b>ordi</b>nary <b>soft</b>ware-<b>engine</b>ering <b>disci</b>pline: <b>vers</b>ion <b>cont</b>rol, <b>test</b>ing, <b>infrast</b>ructure <b>a</b>s <b>co</b>de <b>a</b>nd <b>autom</b>ated <b>deplo</b>yment. <b>Thi</b>nk "<b>da</b>ta <b>engine</b>ering = <b>engine</b>ering".

### Optimizing code (skill 1.4.1)

**The principle.** <b>T</b>he <b>chea</b>pest <b>da</b>ta <b>t</b>o <b>proc</b>ess <b>i</b>s <b>t</b>he <b>da</b>ta <b>y</b>ou <b>nev</b>er <b>re</b>ad, <b>a</b>nd <b>t</b>he <b>chea</b>pest <b>ca</b>ll <b>i</b>s <b>t</b>he <b>o</b>ne <b>y</b>ou <b>nev</b>er <b>ma</b>ke. <b>S</b>o: <b>re</b>ad <b>le</b>ss (<b>pru</b>ne <b>parti</b>tions <b>a</b>nd <b>colu</b>mns, <b>pu</b>sh <b>filt</b>ers <b>do</b>wn <b>t</b>o <b>t</b>he <b>sou</b>rce), <b>mo</b>ve <b>le</b>ss (<b>avo</b>id <b>shuf</b>fles), <b>ma</b>ke <b>few</b>er, <b>big</b>ger <b>cal</b>ls (<b>batc</b>hing), <b>a</b>nd <b>d</b>o <b>expen</b>sive <b>s</b>et-<b>u</b>p <b>on</b>ce (<b>conne</b>ction <b>reu</b>se). <b>A</b> *UDF* <b>i</b>s <b>a</b> <b>cus</b>tom <b>func</b>tion <b>y</b>ou <b>pl</b>ug <b>in</b>to <b>Spa</b>rk; <b>i</b>t <b>ru</b>ns <b>i</b>n <b>sl</b>ow <b>Pyt</b>hon <b>outs</b>ide <b>Spa</b>rk's <b>optim</b>izer, <b>s</b>o <b>pre</b>fer <b>bui</b>lt-<b>i</b>n <b>funct</b>ions. `broadcast` <b>mea</b>ns <b>send</b>ing <b>a</b> <b>sma</b>ll <b>tab</b>le <b>t</b>o <b>eve</b>ry <b>wor</b>ker <b>s</b>o <b>a</b> <b>jo</b>in <b>nee</b>ds <b>n</b>o <b>shuf</b>fle.

- **Read less:** <b>parti</b>tion <b>prun</b>ing, <b>col</b>umn <b>prun</b>ing (`SELECT` <b>on</b>ly <b>nee</b>ded <b>colu</b>mns), <b>predi</b>cate <b>push</b>down, <b>colu</b>mnar <b>form</b>ats.
- **Spark specifics:** <b>pre</b>fer <b>bui</b>lt-<b>i</b>n <b>funct</b>ions <b>ov</b>er <b>Pyt</b>hon <b>Us</b>er-<b>Defi</b>ned <b>Funct</b>ions [UDFs] (UDFs <b>a</b>re <b>sl</b>ow <b>a</b>nd <b>blo</b>ck <b>optimi</b>zation); <b>broad</b>cast <b>sma</b>ll <b>tab</b>les <b>i</b>n <b>joi</b>ns; `repartition`/`coalesce` <b>t</b>o <b>cont</b>rol <b>fi</b>le <b>cou</b>nts; <b>cac</b>he <b>on</b>ly <b>reu</b>sed DataFrames; <b>avo</b>id `collect()`.
- **Batching:** <b>bat</b>ch API <b>cal</b>ls (`PutRecords`, `BatchWriteItem`) <b>inst</b>ead <b>o</b>f <b>o</b>ne <b>ca</b>ll <b>p</b>er <b>rec</b>ord.
- **Connection reuse:** <b>i</b>n <b>Lam</b>bda, <b>cre</b>ate SDK <b>clie</b>nts <b>a</b>nd DB <b>connec</b>tions **outside the handler** <b>s</b>o <b>wa</b>rm <b>invoca</b>tions <b>reu</b>se <b>th</b>em.
- **SQL:** <b>fil</b>ter <b>ear</b>ly, <b>avo</b>id `SELECT *`, <b>u</b>se <b>win</b>dow <b>funct</b>ions <b>inst</b>ead <b>o</b>f <b>se</b>lf-<b>joi</b>ns, <b>u</b>se `UNION ALL` <b>inst</b>ead <b>o</b>f `UNION` <b>wh</b>en <b>dupli</b>cates <b>a</b>re <b>impos</b>sible.

**Exam traps (code).** <b>Sl</b>ow <b>Spa</b>rk <b>j</b>ob → <b>bui</b>lt-<b>i</b>n <b>funct</b>ions <b>inst</b>ead <b>o</b>f <b>Pyt</b>hon UDFs, <b>broad</b>cast <b>sma</b>ll <b>tab</b>les, <b>avo</b>id `collect()`. <b>Lam</b>bda <b>r</b>e-<b>crea</b>ting DB/SDK <b>clie</b>nts <b>eve</b>ry <b>ca</b>ll → <b>mo</b>ve <b>th</b>em **outside the handler**. <b>O</b>ne API <b>ca</b>ll <b>p</b>er <b>rec</b>ord → `PutRecords` / `BatchWriteItem`.

### Configuring Lambda (skill 1.4.2)

**How Lambda works.** <b>Lam</b>bda <b>ru</b>ns <b>yo</b>ur <b>func</b>tion <b>i</b>n <b>a</b> <b>sho</b>rt-<b>liv</b>ed <b>sand</b>box <b>cal</b>led <b>a</b>n *<b>execu</b>tion <b>enviro</b>nment*. <b>T</b>he <b>fir</b>st <b>ca</b>ll <b>t</b>o <b>a</b> <b>n</b>ew <b>enviro</b>nment <b>pa</b>ys <b>a</b> **cold start** (<b>down</b>load <b>co</b>de, <b>sta</b>rt <b>t</b>he <b>runt</b>ime, <b>r</b>un <b>yo</b>ur <b>in</b>it <b>co</b>de); <b>lat</b>er <b>cal</b>ls <b>reu</b>se <b>t</b>he <b>wa</b>rm <b>enviro</b>nment. <b>Ea</b>ch <b>concu</b>rrent <b>requ</b>est <b>nee</b>ds <b>i</b>ts <b>o</b>wn <b>enviro</b>nment, <b>s</b>o **concurrency** = <b>num</b>ber <b>o</b>f <b>enviro</b>nments <b>runn</b>ing <b>a</b>t <b>on</b>ce. <b>Y</b>ou <b>p</b>ay <b>p</b>er <b>millis</b>econd <b>multi</b>plied <b>b</b>y <b>t</b>he <b>confi</b>gured <b>mem</b>ory, <b>a</b>nd CPU <b>pow</b>er <b>i</b>s <b>alloc</b>ated <b>i</b>n <b>propo</b>rtion <b>t</b>o <b>mem</b>ory, <b>s</b>o "<b>mo</b>re <b>mem</b>ory" <b>mea</b>ns "<b>mo</b>re CPU" <b>a</b>nd <b>oft</b>en <b>fas</b>ter *<b>a</b>nd* <b>simil</b>arly <b>pri</b>ced.

| <b>Sett</b>ing | <b>Ran</b>ge / <b>beha</b>vior | <b>Ex</b>am <b>ang</b>le |
|---|---|---|
| **Memory** | 128 MB – 10,240 MB; **Central Processing Unit (CPU) scales with memory** | CPU-<b>bou</b>nd <b>j</b>ob <b>sl</b>ow → <b>incr</b>ease <b>mem</b>ory |
| **Timeout** | <b>U</b>p <b>t</b>o **15 minutes** | <b>Lon</b>ger <b>wo</b>rk → <b>Gl</b>ue, ECS/<b>Farg</b>ate, <b>St</b>ep <b>Funct</b>ions |
| **Ephemeral storage (/tmp)** | 512 MB – 10 GB | <b>Tempo</b>rary <b>lar</b>ge <b>fil</b>es |
| **Reserved concurrency** | <b>Guara</b>ntees **and caps** <b>concur</b>rency <b>f</b>or <b>a</b> <b>func</b>tion | <b>Prot</b>ect <b>a</b> <b>downs</b>tream DB <b>fr</b>om <b>t</b>oo <b>ma</b>ny <b>connec</b>tions; <b>ens</b>ure <b>crit</b>ical <b>func</b>tion <b>alw</b>ays <b>h</b>as <b>capa</b>city |
| **Provisioned concurrency** | <b>P</b>re-<b>initia</b>lized <b>enviro</b>nments | <b>Elimi</b>nate **cold starts** <b>f</b>or <b>late</b>ncy-<b>sensi</b>tive APIs |
| **Account concurrency** | <b>Regi</b>onal <b>quo</b>ta (1,000 <b>defa</b>ult, <b>c</b>an <b>b</b>e <b>rai</b>sed) | <b>Throt</b>tling <b>acr</b>oss <b>a</b>ll <b>funct</b>ions |
| **Layers** | <b>Sha</b>red <b>libra</b>ries/<b>depend</b>encies | <b>Reu</b>se <b>pan</b>das/<b>pyar</b>row <b>acr</b>oss <b>funct</b>ions |
| **Architecture** | x86_64 <b>o</b>r **arm64 (Graviton)** | <b>Bet</b>ter <b>pri</b>ce/<b>perfor</b>mance |
| **VPC** | <b>Nee</b>ded <b>t</b>o <b>rea</b>ch <b>priv</b>ate <b>resou</b>rces (RDS, <b>Elas</b>tic <b>Fi</b>le <b>Sys</b>tem [EFS]) | <b>Inte</b>rnet <b>acc</b>ess <b>th</b>en <b>requ</b>ires <b>a</b> NAT <b>gate</b>way (<b>o</b>r VPC <b>endpo</b>ints <b>f</b>or AWS <b>serv</b>ices) |

**Exam traps (Lambda).** CPU-<b>bou</b>nd <b>a</b>nd <b>sl</b>ow → **more memory**. <b>Co</b>ld <b>sta</b>rts <b>hurt</b>ing <b>a</b> <b>late</b>ncy-<b>sensi</b>tive API → **provisioned concurrency**. <b>Prot</b>ect <b>a</b> <b>data</b>base <b>fr</b>om <b>t</b>oo <b>ma</b>ny <b>connec</b>tions → **reserved concurrency** (<b>i</b>t <b>al</b>so <b>ca</b>ps). <b>Wo</b>rk <b>lon</b>ger <b>th</b>an 15 <b>minu</b>tes → <b>Gl</b>ue/<b>Farg</b>ate/<b>St</b>ep <b>Funct</b>ions. <b>Priv</b>ate <b>resou</b>rces (RDS, EFS) → <b>func</b>tion <b>i</b>n <b>t</b>he **VPC**, <b>whi</b>ch <b>th</b>en <b>nee</b>ds <b>a</b> NAT <b>gate</b>way <b>o</b>r VPC <b>endpo</b>ints <b>f</b>or <b>inte</b>rnet/AWS <b>serv</b>ices. <b>Sha</b>red <b>libra</b>ries → **layers**.

### Languages and frameworks (skill 1.4.3)

**Why these languages.** **Python** <b>i</b>s <b>t</b>he <b>defa</b>ult <b>gl</b>ue <b>lang</b>uage (PySpark <b>f</b>or <b>Spa</b>rk, <b>pan</b>das <b>f</b>or <b>sma</b>ll <b>da</b>ta, boto3 <b>f</b>or AWS APIs). **SQL** <b>i</b>s <b>t</b>he <b>com</b>mon <b>ton</b>gue <b>o</b>f <b>eve</b>ry <b>analy</b>tics <b>eng</b>ine (<b>Ath</b>ena, <b>Reds</b>hift, <b>Spa</b>rk SQL) <b>a</b>nd <b>t</b>he <b>mo</b>st <b>heav</b>ily <b>tes</b>ted. **Scala/Java** <b>a</b>re <b>wh</b>at <b>Spa</b>rk, <b>Fli</b>nk <b>a</b>nd <b>Kaf</b>ka <b>a</b>re <b>writ</b>ten <b>i</b>n (<b>nee</b>ded <b>f</b>or <b>perfor</b>mance-<b>crit</b>ical <b>o</b>r <b>cus</b>tom <b>conne</b>ctors). **R** <b>i</b>s <b>f</b>or <b>stati</b>stics; **Bash/PowerShell** <b>auto</b>mate <b>scri</b>pts <b>a</b>nd CLI <b>wo</b>rk.

<b>Y</b>ou <b>ne</b>ed **concepts, not exact syntax**: <b>Pyt</b>hon (PySpark, <b>pan</b>das, boto3), **SQL** (<b>mo</b>st <b>impor</b>tant), <b>Sca</b>la/<b>Ja</b>va (<b>Spa</b>rk, <b>Fli</b>nk, <b>Kaf</b>ka), <b>R</b> (<b>stati</b>stics), <b>Ba</b>sh/PowerShell (<b>autom</b>ation <b>a</b>nd <b>scri</b>pts).

**SQL you should be fluent in:** `JOIN` <b>typ</b>es, `GROUP BY`/`HAVING`, <b>win</b>dow <b>funct</b>ions (`ROW_NUMBER() OVER (PARTITION BY … ORDER BY …)` <b>f</b>or <b>dedupli</b>cation, `LAG`/`LEAD`, <b>runn</b>ing <b>tot</b>als), <b>Com</b>mon <b>Tab</b>le <b>Expres</b>sions [CTEs] (`WITH`), `CASE`, `MERGE`/<b>ups</b>ert, `CREATE VIEW`/<b>materi</b>alized <b>vie</b>ws.

### Software engineering best practices (skill 1.4.4)

**Why it matters for data.** <b>A</b> <b>pipe</b>line <b>th</b>at <b>on</b>ly <b>wor</b>ks <b>o</b>n <b>o</b>ne <b>per</b>son's <b>lap</b>top, <b>wi</b>th <b>n</b>o <b>tes</b>ts <b>a</b>nd <b>n</b>o <b>hist</b>ory <b>o</b>f <b>chan</b>ges, <b>i</b>s <b>a</b> <b>liabi</b>lity. <b>The</b>se <b>pract</b>ices <b>ma</b>ke <b>pipel</b>ines <b>revie</b>wable, <b>repea</b>table <b>a</b>nd <b>debug</b>gable. *<b>Vers</b>ion <b>cont</b>rol* (<b>G</b>it) <b>reco</b>rds <b>eve</b>ry <b>cha</b>nge <b>a</b>nd <b>w</b>ho <b>ma</b>de <b>i</b>t; *<b>test</b>ing* <b>catc</b>hes <b>bu</b>gs <b>bef</b>ore <b>produ</b>ction; *<b>logg</b>ing* <b>a</b>nd *<b>monit</b>oring* <b>te</b>ll <b>y</b>ou <b>wh</b>at <b>a</b> <b>pipe</b>line <b>d</b>id <b>a</b>nd <b>wh</b>en <b>i</b>t <b>bre</b>aks.

- **Version control:** <b>G</b>it <b>f</b>or <b>a</b>ll ETL <b>co</b>de, SQL, DAGs, IaC. <b>Bran</b>ches + <b>pu</b>ll <b>requ</b>ests + <b>co</b>de <b>rev</b>iew. <b>Kn</b>ow `clone`, `commit`, `push`, `pull`, `branch`, `merge`, `rebase` <b>a</b>t <b>a</b> <b>conc</b>ept <b>lev</b>el.
- **Testing:** <b>un</b>it <b>tes</b>ts <b>f</b>or <b>trans</b>form <b>funct</b>ions (<b>pyt</b>est; <b>Gl</b>ue <b>off</b>ers <b>a</b> <b>loc</b>al [<b>Doc</b>ker](00-data-basics-for-beginners.md#docker-and-containers) <b>ima</b>ge <b>f</b>or <b>test</b>ing <b>jo</b>bs), <b>integr</b>ation <b>tes</b>ts <b>o</b>n <b>sam</b>ple <b>da</b>ta, **data quality tests** <b>a</b>s <b>pipe</b>line <b>gat</b>es.
- **Logging:** <b>struc</b>tured <b>lo</b>gs <b>t</b>o CloudWatch <b>Lo</b>gs; <b>Gl</b>ue <b>conti</b>nuous <b>logg</b>ing; <b>Spa</b>rk <b>eve</b>nt <b>lo</b>gs <b>f</b>or <b>t</b>he <b>Spa</b>rk UI.
- **Monitoring:** CloudWatch <b>metr</b>ics <b>a</b>nd <b>ala</b>rms, <b>j</b>ob <b>r</b>un <b>insi</b>ghts, <b>dashb</b>oards (<b>deta</b>ils <b>i</b>n <b>Dom</b>ain 3).

**Exam traps (practices).** <b>Dupli</b>cate-<b>remo</b>val <b>i</b>n SQL → `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`. <b>Te</b>st <b>Gl</b>ue <b>loca</b>lly → <b>Gl</b>ue <b>Doc</b>ker <b>ima</b>ge. <b>Enviro</b>nment-<b>spec</b>ific <b>val</b>ues → <b>Param</b>eter <b>Sto</b>re, <b>n</b>ot <b>co</b>de.

### IaC: CloudFormation, CDK, SAM (skills 1.4.5, 1.4.6, 1.4.8)

**What Infrastructure as Code is.** <b>Inst</b>ead <b>o</b>f <b>clic</b>king <b>i</b>n <b>t</b>he <b>cons</b>ole, <b>y</b>ou <b>desc</b>ribe <b>yo</b>ur <b>infrast</b>ructure (<b>buck</b>ets, <b>Gl</b>ue <b>jo</b>bs, <b>sta</b>te <b>mach</b>ines, IAM <b>rol</b>es) <b>i</b>n <b>te</b>xt <b>fil</b>es <b>ke</b>pt <b>i</b>n <b>G</b>it. <b>T</b>he <b>to</b>ol <b>rea</b>ds <b>t</b>he <b>fil</b>es <b>a</b>nd <b>crea</b>tes <b>o</b>r <b>upda</b>tes <b>t</b>he <b>re</b>al <b>resou</b>rces. <b>Bene</b>fits: <b>ident</b>ical <b>d</b>ev/<b>te</b>st/<b>pr</b>od <b>enviro</b>nments, <b>revie</b>wable <b>chan</b>ges, <b>ea</b>sy <b>roll</b>back <b>a</b>nd <b>disa</b>ster <b>reco</b>very (<b>r</b>e-<b>dep</b>loy <b>elsew</b>here). **CloudFormation** <b>i</b>s AWS's <b>eng</b>ine: <b>a</b> *<b>temp</b>late* <b>descr</b>ibes <b>resou</b>rces, <b>a</b>nd <b>deplo</b>ying <b>i</b>t <b>crea</b>tes <b>a</b> *<b>sta</b>ck*; <b>a</b> *<b>cha</b>nge <b>s</b>et* <b>prev</b>iews <b>wh</b>at <b>wi</b>ll <b>cha</b>nge; *<b>dri</b>ft <b>detec</b>tion* <b>fin</b>ds <b>man</b>ual <b>edi</b>ts. **CDK** <b>le</b>ts <b>y</b>ou <b>wri</b>te <b>t</b>he <b>sa</b>me <b>thi</b>ng <b>i</b>n <b>Pyt</b>hon/TypeScript <b>a</b>nd <b>gener</b>ates <b>t</b>he CloudFormation <b>f</b>or <b>y</b>ou. **SAM** <b>ad</b>ds <b>sho</b>rt-<b>ha</b>nd <b>reso</b>urce <b>typ</b>es <b>f</b>or <b>serve</b>rless <b>ap</b>ps <b>a</b>nd <b>a</b> CLI <b>t</b>o <b>bui</b>ld, <b>te</b>st <b>loca</b>lly <b>a</b>nd <b>dep</b>loy.

| <b>To</b>ol | <b>Wh</b>at <b>i</b>t <b>i</b>s | <b>Cho</b>ose <b>wh</b>en |
|---|---|---|
| **AWS CloudFormation** | <b>Declar</b>ative YAML <b>A</b>in't <b>Mar</b>kup <b>Lang</b>uage (YAML)/JSON <b>templ</b>ates → <b>sta</b>cks; <b>cha</b>nge <b>se</b>ts <b>prev</b>iew <b>chan</b>ges; <b>dri</b>ft <b>detec</b>tion; **StackSets** <b>dep</b>loy <b>acr</b>oss <b>acco</b>unts/<b>Regi</b>ons | <b>Stan</b>dard <b>repea</b>table <b>inf</b>ra <b>f</b>or <b>a</b>ny AWS <b>reso</b>urce |
| **AWS CDK** | <b>Def</b>ine <b>inf</b>ra <b>i</b>n <b>Pyt</b>hon/TypeScript/<b>Ja</b>va/<b>e</b>tc. <b>usi</b>ng <b>const</b>ructs → <b>synthe</b>sizes CloudFormation | <b>Devel</b>opers <b>pre</b>fer <b>re</b>al <b>progra</b>mming <b>langu</b>ages, <b>loo</b>ps, <b>reus</b>able <b>compo</b>nents |
| **AWS SAM** | CloudFormation <b>exten</b>sion <b>f</b>or <b>serve</b>rless (`AWS::Serverless::Function`, `::StateMachine`, `::SimpleTable`, `::Api`); <b>Comm</b>and <b>Li</b>ne <b>Inter</b>face (CLI): `sam build`, `sam deploy`, `sam local invoke` | **Package and deploy serverless pipelines** (<b>Lam</b>bda + <b>St</b>ep <b>Funct</b>ions + DynamoDB), <b>te</b>st <b>Lam</b>bda <b>loca</b>lly |

> <b>Ex</b>am <b>sig</b>nal: "<b>repea</b>table <b>deploy</b>ments <b>acr</b>oss <b>d</b>ev/<b>te</b>st/<b>pr</b>od" → IaC. "<b>Serve</b>rless <b>pipe</b>line, <b>loc</b>al <b>test</b>ing, <b>pack</b>age <b>Lam</b>bda <b>co</b>de" → **SAM**. "<b>Devel</b>opers <b>wa</b>nt TypeScript/<b>Pyt</b>hon <b>f</b>or <b>inf</b>ra" → **CDK**.

**Exam traps (IaC).** "<b>Repea</b>table <b>acr</b>oss <b>d</b>ev/<b>te</b>st/<b>pr</b>od, <b>ma</b>ny <b>acco</b>unts/<b>Regi</b>ons" → CloudFormation (**StackSets**). "<b>Prev</b>iew <b>chan</b>ges" → <b>cha</b>nge <b>s</b>et. "<b>Det</b>ect <b>man</b>ual <b>chan</b>ges" → <b>dri</b>ft <b>detec</b>tion. "<b>Devel</b>opers <b>wa</b>nt <b>Pyt</b>hon/TypeScript <b>f</b>or <b>infrast</b>ructure" → **CDK**. "<b>Pack</b>age <b>serve</b>rless <b>a</b>pp, <b>te</b>st <b>Lam</b>bda <b>loca</b>lly" → **SAM** (`sam build`, `sam deploy`, `sam local invoke`).

### Storage volumes in Lambda (skill 1.4.7)

**The issue.** <b>Lam</b>bda's <b>co</b>de <b>pack</b>age <b>i</b>s <b>sma</b>ll <b>a</b>nd <b>re</b>ad-<b>on</b>ly, <b>a</b>nd <b>i</b>ts <b>di</b>sk <b>i</b>s <b>tempo</b>rary. <b>Somet</b>imes <b>a</b> <b>func</b>tion <b>nee</b>ds <b>mo</b>re <b>ro</b>om <b>o</b>r <b>nee</b>ds <b>fil</b>es <b>t</b>o <b>pers</b>ist <b>betw</b>een <b>cal</b>ls (<b>a</b> <b>lar</b>ge ML <b>mod</b>el, <b>sha</b>red <b>refer</b>ence <b>da</b>ta). <b>Lam</b>bda <b>off</b>ers <b>scra</b>tch <b>di</b>sk (`/tmp`), <b>a</b> <b>moun</b>ted <b>netw</b>ork <b>fi</b>le <b>sys</b>tem (EFS), <b>o</b>r <b>y</b>ou <b>re</b>ad <b>obje</b>cts <b>fr</b>om S3 <b>thro</b>ugh <b>t</b>he API.

| <b>Opt</b>ion | <b>Si</b>ze | <b>Persis</b>tence | <b>U</b>se |
|---|---|---|---|
| **/tmp (ephemeral)** | 512 MB – 10 GB | <b>P</b>er <b>execu</b>tion <b>enviro</b>nment <b>on</b>ly; <b>lo</b>st <b>wh</b>en <b>i</b>t's <b>recy</b>cled | <b>Scra</b>tch <b>spa</b>ce <b>dur</b>ing <b>a</b>n <b>invoc</b>ation |
| **Amazon EFS mount** | <b>Elas</b>tic | **Persistent, shared** <b>acr</b>oss <b>invoca</b>tions <b>a</b>nd <b>funct</b>ions | <b>Lar</b>ge <b>refer</b>ence <b>fil</b>es, ML <b>mod</b>els, <b>sha</b>red <b>sta</b>te, <b>fil</b>es > 10 GB <b>tot</b>al |
| **S3** | <b>Unlim</b>ited | <b>Persi</b>stent | <b>Inp</b>ut/<b>out</b>put <b>obje</b>cts (<b>n</b>ot <b>moun</b>ted, <b>acce</b>ssed <b>b</b>y API) |
| **Layers / container image** | <b>U</b>p <b>t</b>o 250 MB <b>unzi</b>pped / 10 GB <b>ima</b>ge | <b>Re</b>ad-<b>on</b>ly | <b>Libra</b>ries <b>a</b>nd <b>sta</b>tic <b>ass</b>ets |

**EFS requirements:** <b>t</b>he <b>Lam</b>bda <b>mu</b>st <b>b</b>e <b>i</b>n <b>t</b>he **same VPC** (<b>subn</b>ets <b>wi</b>th <b>mou</b>nt <b>targ</b>ets), <b>u</b>se <b>a</b>n **EFS access point**, <b>a</b>nd <b>t</b>he <b>secu</b>rity <b>gro</b>ups <b>mu</b>st <b>all</b>ow <b>Netw</b>ork <b>Fi</b>le <b>Sys</b>tem [NFS] (TCP 2049).

**Exam traps (Lambda storage).** <b>Persi</b>stent <b>sha</b>red <b>fil</b>es, <b>mo</b>re <b>th</b>an 10 GB → **EFS** (<b>sa</b>me VPC, <b>acc</b>ess <b>poi</b>nt, NFS <b>po</b>rt 2049). <b>Scra</b>tch <b>spa</b>ce → `/tmp` (<b>u</b>p <b>t</b>o 10 GB). <b>Libra</b>ries → <b>lay</b>ers (≤250 MB <b>unzi</b>pped) <b>o</b>r <b>conta</b>iner <b>ima</b>ge (≤10 GB). <b>Obje</b>cts → S3 <b>v</b>ia API.

### CI/CD for data pipelines (skill 1.4.9)

**What it is.** *<b>Conti</b>nuous <b>Integr</b>ation* <b>mea</b>ns <b>eve</b>ry <b>co</b>de <b>cha</b>nge <b>i</b>s <b>automat</b>ically <b>bui</b>lt <b>a</b>nd <b>tes</b>ted <b>t</b>he <b>mom</b>ent <b>i</b>t <b>i</b>s <b>pus</b>hed, <b>s</b>o <b>mist</b>akes <b>surf</b>ace <b>i</b>n <b>minu</b>tes. *<b>Conti</b>nuous <b>Deli</b>very* <b>mea</b>ns <b>pass</b>ing <b>bui</b>lds <b>a</b>re <b>automat</b>ically <b>pack</b>aged <b>a</b>nd <b>depl</b>oyed <b>thro</b>ugh <b>enviro</b>nments (<b>d</b>ev → <b>te</b>st → <b>pr</b>od), <b>somet</b>imes <b>wi</b>th <b>a</b> <b>man</b>ual <b>appr</b>oval <b>bef</b>ore <b>produ</b>ction. <b>F</b>or <b>da</b>ta <b>pipel</b>ines <b>th</b>is <b>ad</b>ds *<b>da</b>ta <b>qual</b>ity <b>tes</b>ts* <b>a</b>s <b>a</b> <b>ga</b>te. AWS <b>too</b>ls: **CodePipeline** <b>orches</b>trates <b>t</b>he <b>sta</b>ges, **CodeBuild** <b>ru</b>ns <b>bui</b>lds <b>a</b>nd <b>tes</b>ts, <b>a</b>nd CloudFormation/CDK/SAM <b>do</b>es <b>t</b>he <b>deplo</b>yment.

```
Git push ──► CodePipeline
   ├─ Source: GitHub/GitLab/Bitbucket (via CodeConnections)
   ├─ Build: CodeBuild → lint, unit tests, package (sam build / cdk synth)
   ├─ Deploy to dev: CloudFormation/CDK/SAM
   ├─ Integration + data quality tests on sample data
   ├─ Manual approval
   └─ Deploy to prod
```

- **Continuous integration:** <b>eve</b>ry <b>com</b>mit <b>i</b>s <b>bui</b>lt <b>a</b>nd <b>tes</b>ted <b>automat</b>ically.
- **Continuous delivery/deployment:** <b>tes</b>ted <b>artif</b>acts <b>a</b>re <b>rele</b>ased <b>t</b>o <b>enviro</b>nments <b>automat</b>ically (<b>wi</b>th <b>o</b>r <b>with</b>out <b>a</b> <b>man</b>ual <b>appr</b>oval <b>ga</b>te).
- <b>Ke</b>ep <b>enviro</b>nment-<b>spec</b>ific <b>val</b>ues <b>i</b>n <b>param</b>eters (<b>Syst</b>ems <b>Mana</b>ger [SSM] <b>Param</b>eter <b>Sto</b>re), <b>n</b>ot <b>i</b>n <b>co</b>de.

**Exam traps (CI/CD).** "<b>Autom</b>ated <b>bui</b>ld, <b>te</b>st, <b>dep</b>loy <b>o</b>f <b>a</b> <b>pipe</b>line" → CodePipeline + CodeBuild + IaC. "<b>Hum</b>an <b>si</b>gn-<b>o</b>ff <b>bef</b>ore <b>produ</b>ction" → <b>man</b>ual <b>appr</b>oval <b>sta</b>ge. "<b>Fa</b>il <b>t</b>he <b>rele</b>ase <b>i</b>f <b>da</b>ta <b>i</b>s <b>b</b>ad" → <b>da</b>ta <b>qual</b>ity <b>te</b>st <b>ga</b>te.

### Distributed computing (skill 1.4.10)

**Analogy.** <b>Coun</b>ting <b>vot</b>es <b>f</b>or <b>a</b> <b>who</b>le <b>coun</b>try: <b>inst</b>ead <b>o</b>f <b>o</b>ne <b>cle</b>rk <b>coun</b>ting <b>every</b>thing, <b>ea</b>ch <b>dist</b>rict <b>cou</b>nts <b>i</b>ts <b>o</b>wn <b>ball</b>ots <b>i</b>n <b>para</b>llel (*<b>m</b>ap*), <b>th</b>en <b>tot</b>als <b>a</b>re <b>comb</b>ined (*<b>red</b>uce*). <b>Th</b>at <b>i</b>s <b>t</b>he <b>id</b>ea <b>beh</b>ind <b>Had</b>oop MapReduce <b>a</b>nd <b>Spa</b>rk. <b>T</b>he <b>co</b>st <b>i</b>s <b>coordi</b>nation: <b>mov</b>ing <b>part</b>ial <b>resu</b>lts <b>betw</b>een <b>mach</b>ines (<b>a</b> *<b>shuf</b>fle*) <b>i</b>s <b>sl</b>ow, <b>a</b>nd <b>une</b>ven <b>dist</b>rict <b>siz</b>es (*<b>sk</b>ew*) <b>lea</b>ve <b>mo</b>st <b>cle</b>rks <b>id</b>le <b>whi</b>le <b>o</b>ne <b>fini</b>shes.

- **Definition:** <b>split</b>ting <b>wo</b>rk <b>acr</b>oss <b>ma</b>ny <b>mach</b>ines <b>th</b>at <b>wo</b>rk <b>i</b>n <b>para</b>llel, <b>th</b>en <b>combi</b>ning <b>resu</b>lts.
- **Spark model:** <b>a</b> **driver** <b>pla</b>ns <b>t</b>he <b>j</b>ob <b>a</b>s <b>a</b> DAG <b>o</b>f <b>sta</b>ges; **executors** <b>o</b>n <b>wor</b>ker <b>nod</b>es <b>proc</b>ess **partitions** <b>o</b>f <b>da</b>ta <b>i</b>n <b>para</b>llel; **shuffles** <b>mo</b>ve <b>da</b>ta <b>betw</b>een <b>nod</b>es <b>f</b>or <b>joi</b>ns/<b>aggreg</b>ations <b>a</b>nd <b>a</b>re <b>expen</b>sive; <b>transfor</b>mations <b>a</b>re **lazy** <b>a</b>nd <b>r</b>un <b>wh</b>en <b>a</b>n <b>act</b>ion <b>i</b>s <b>cal</b>led.
- **MapReduce:** <b>m</b>ap (<b>proc</b>ess <b>chu</b>nks <b>i</b>n <b>para</b>llel) → <b>shuf</b>fle/<b>so</b>rt → <b>red</b>uce (<b>aggre</b>gate).
- **Key ideas:** <b>horiz</b>ontal <b>scal</b>ing (<b>a</b>dd <b>nod</b>es), <b>da</b>ta <b>loca</b>lity, <b>partit</b>ioning, <b>fau</b>lt <b>toler</b>ance <b>v</b>ia <b>r</b>e-<b>comput</b>ation <b>o</b>r <b>replic</b>ation, [<b>da</b>ta <b>sk</b>ew](00-data-basics-for-beginners.md#data-skew) <b>a</b>s <b>t</b>he <b>ma</b>in <b>perfor</b>mance <b>kil</b>ler.

**Exam traps (distributed).** <b>J</b>ob <b>sl</b>ow <b>o</b>n <b>o</b>ne <b>ta</b>sk → <b>sk</b>ew (<b>sa</b>lt/<b>broad</b>cast). <b>Shuf</b>fles <b>expen</b>sive → <b>red</b>uce <b>wi</b>de <b>opera</b>tions, <b>fil</b>ter <b>fir</b>st. <b>Noth</b>ing <b>ru</b>ns <b>unt</b>il <b>a</b>n <b>act</b>ion <b>i</b>s <b>cal</b>led → <b>la</b>zy <b>evalu</b>ation.

### Data structures and algorithms (skill 1.4.11)

**What the exam wants.** <b>N</b>ot <b>cod</b>ing <b>puzz</b>les, <b>b</b>ut <b>recogn</b>ising <b>whe</b>re <b>clas</b>sic <b>struc</b>tures <b>app</b>ear <b>i</b>n AWS: <b>a</b> **graph** <b>i</b>s <b>nod</b>es <b>joi</b>ned <b>b</b>y <b>edg</b>es (<b>a</b> <b>work</b>flow DAG, <b>a</b> <b>line</b>age <b>m</b>ap, <b>a</b> <b>soc</b>ial <b>netw</b>ork); <b>a</b> **tree** <b>i</b>s <b>a</b> <b>hiera</b>rchy <b>wi</b>th <b>a</b> <b>ro</b>ot (<b>nes</b>ted JSON, <b>a</b>n <b>ind</b>ex); <b>a</b> **hash table** <b>ma</b>ps <b>a</b> <b>k</b>ey <b>t</b>o <b>a</b> <b>loca</b>tion <b>thro</b>ugh <b>a</b> <b>ha</b>sh <b>func</b>tion (<b>parti</b>tion <b>ke</b>ys); <b>a</b> **queue** <b>i</b>s <b>fir</b>st-<b>i</b>n-<b>fir</b>st-<b>o</b>ut (SQS). *<b>B</b>ig-<b>O</b>* <b>descr</b>ibes <b>h</b>ow <b>wo</b>rk <b>gro</b>ws <b>wi</b>th <b>da</b>ta <b>si</b>ze.

| <b>Struc</b>ture | <b>Whe</b>re <b>i</b>t <b>sho</b>ws <b>u</b>p <b>i</b>n <b>da</b>ta <b>engine</b>ering |
|---|---|
| **Graph** (<b>nod</b>es + <b>edg</b>es) | <b>Work</b>flow DAGs (<b>Airf</b>low, <b>St</b>ep <b>Funct</b>ions, <b>Spa</b>rk), [<b>da</b>ta <b>line</b>age](00-data-basics-for-beginners.md#data-lineage), <b>relati</b>onship <b>da</b>ta <b>i</b>n **[Amazon Neptune](00-data-basics-for-beginners.md#amazon-neptune)** |
| **Tree** | <b>B</b>-<b>tr</b>ee <b>inde</b>xes <b>i</b>n <b>datab</b>ases, <b>nes</b>ted JSON/<b>Parq</b>uet <b>sche</b>mas, <b>deci</b>sion <b>log</b>ic |
| **Hash table** | <b>Ha</b>sh <b>partit</b>ioning (<b>Kine</b>sis <b>parti</b>tion <b>ke</b>ys, <b>Reds</b>hift KEY <b>distri</b>bution), <b>ha</b>sh <b>joi</b>ns, <b>dedupli</b>cation |
| **Queue** | SQS, <b>Kaf</b>ka <b>top</b>ics, <b>buffe</b>ring <b>betw</b>een <b>sta</b>ges |
| **Array/list** | <b>Colu</b>mnar <b>stor</b>age, <b>batc</b>hes |

<b>Kn</b>ow <b>B</b>ig-<b>O</b> <b>bas</b>ics: <b>a</b> <b>loo</b>kup <b>i</b>n <b>a</b> <b>ha</b>sh <b>tab</b>le <b>i</b>s <b>O</b>(1) <b>o</b>n <b>aver</b>age; <b>a</b> <b>so</b>rt <b>i</b>s <b>O</b>(<b>n</b> <b>l</b>og <b>n</b>); <b>nes</b>ted-<b>lo</b>op <b>joi</b>ns <b>a</b>re <b>O</b>(<b>n</b>×<b>m</b>), <b>whi</b>ch <b>i</b>s <b>w</b>hy <b>engi</b>nes <b>pre</b>fer <b>ha</b>sh <b>o</b>r <b>broad</b>cast <b>joi</b>ns.

**Exam traps (structures).** DAG = <b>work</b>flow <b>depend</b>encies (<b>Airf</b>low, <b>St</b>ep <b>Funct</b>ions, <b>Spa</b>rk). <b>Ha</b>sh <b>o</b>f <b>t</b>he <b>k</b>ey <b>pic</b>ks <b>t</b>he <b>sha</b>rd (<b>Kine</b>sis) <b>o</b>r <b>sli</b>ce (<b>Reds</b>hift KEY <b>distri</b>bution). <b>Relati</b>onship-<b>hea</b>vy <b>quer</b>ies → <b>gra</b>ph <b>data</b>base (<b>Nept</b>une).

---

## Gotchas and exam traps

- **"Near real time" + "deliver to S3/Redshift/OpenSearch" + "least operational overhead"** → **Firehose**, <b>n</b>ot KDS + <b>cus</b>tom <b>Lam</b>bda <b>consu</b>mers.
- **"Real time" + "multiple independent consumers" + "replay"** → **KDS** (<b>a</b>dd **enhanced fan-out** <b>i</b>f <b>consu</b>mers <b>sl</b>ow <b>ea</b>ch <b>oth</b>er <b>do</b>wn).
- **"Kafka" anywhere in the question** → **MSK**.
- **Firehose has no replay.** <b>I</b>f <b>reproc</b>essing <b>matt</b>ers, <b>ke</b>ep <b>r</b>aw <b>da</b>ta <b>i</b>n S3 <b>o</b>r <b>p</b>ut KDS <b>i</b>n <b>fro</b>nt.
- **Throttling on one shard while overall throughput is low** → <b>h</b>ot <b>parti</b>tion <b>k</b>ey, <b>n</b>ot "<b>a</b>dd <b>mo</b>re <b>sha</b>rds."
- **Lambda behind KDS needs more throughput without resharding** → <b>rai</b>se **parallelization factor** (<b>u</b>p <b>t</b>o 10).
- **One bad record blocks a Kinesis shard** → **bisect batch on error** + <b>m</b>ax <b>retr</b>ies + <b>o</b>n-<b>fail</b>ure <b>destin</b>ation.
- **"Convert streaming JSON to Parquet with no code"** → **Firehose record format conversion** (<b>us</b>es <b>Gl</b>ue <b>tab</b>le <b>sch</b>ema).
- **"Process only new data since the last run"** → **Glue job bookmarks**.
- **"Non-urgent nightly Glue job, cut cost"** → **Glue Flex**.
- **"Small dataset, simple Python transform"** → **Glue Python shell** <b>o</b>r <b>Lam</b>bda, <b>n</b>ot <b>a</b> <b>Spa</b>rk <b>j</b>ob.
- **"Many Lambdas exhaust RDS connections"** → **RDS Proxy** (<b>a</b>nd/<b>o</b>r <b>rese</b>rved <b>concur</b>rency).
- **"External system only allows known IPs"** → <b>p</b>ut <b>Gl</b>ue/<b>Lam</b>bda <b>i</b>n <b>a</b> VPC <b>beh</b>ind <b>a</b> **NAT gateway** <b>a</b>nd <b>allow</b>list <b>i</b>ts **Elastic IP**.
- **Glue job can't connect to RDS in a VPC** → <b>miss</b>ing **self-referencing security group rule** <b>o</b>r <b>rou</b>te.
- **DMS CDC from MySQL not capturing changes** → <b>ena</b>ble **binary logging with ROW format**.
- **DMS isn't a heavy ETL tool.** <b>La</b>nd <b>da</b>ta <b>i</b>n S3 <b>a</b>nd <b>trans</b>form <b>wi</b>th <b>Gl</b>ue.
- **"SaaS source like Salesforce, no code"** → **AppFlow**, <b>n</b>ot <b>a</b> <b>cus</b>tom <b>Lam</b>bda.
- **GZIP CSV files are not splittable** → <b>o</b>ne <b>ta</b>sk <b>p</b>er <b>fi</b>le; <b>conv</b>ert <b>t</b>o <b>Parq</b>uet <b>f</b>or <b>parall</b>elism.
- **"Only Glue jobs/crawlers in the pipeline"** → **Glue workflows**. **"Existing Airflow DAGs"** → **MWAA**. **"Mixed AWS services, serverless"** → **Step Functions**.
- **Step Functions Express workflows max out at 5 minutes.** <b>Lo</b>ng ETL <b>nee</b>ds **Standard**.
- **"Large volume of text to classify/summarize with an LLM, cost-sensitive"** → **Bedrock batch inference**, <b>n</b>ot <b>p</b>er-<b>rec</b>ord <b>o</b>n-<b>dem</b>and <b>cal</b>ls.
- **"Package and deploy Lambda + Step Functions + DynamoDB, test locally"** → **AWS SAM**.
- **"Shared, persistent file storage for Lambda"** → **EFS mount** (<b>Lam</b>bda <b>i</b>n <b>t</b>he VPC), <b>n</b>ot /<b>t</b>mp.

---

## Quick-recall summary

- <b>Dom</b>ain <b>wei</b>ght **34%**. <b>Fo</b>ur <b>tas</b>ks: <b>inges</b>tion (1.1), <b>transfo</b>rmation (1.2), <b>orchest</b>ration (1.3), <b>progra</b>mming (1.4).
- KDS <b>sha</b>rd: **1 MB/s or 1,000 rec/s in, 2 MB/s out**; <b>reten</b>tion <b>u</b>p <b>t</b>o **365 days**; <b>provis</b>ioned <b>v</b>s **on-demand**; **enhanced fan-out** = 2 MB/<b>s</b> <b>p</b>er <b>cons</b>umer.
- <b>H</b>ot <b>sha</b>rd = <b>b</b>ad <b>parti</b>tion <b>k</b>ey. <b>Ris</b>ing **IteratorAge** = <b>consu</b>mers <b>beh</b>ind.
- **Firehose**: <b>buff</b>ered <b>ne</b>ar <b>re</b>al <b>ti</b>me; <b>Parq</b>uet/ORC <b>conve</b>rsion; <b>Lam</b>bda <b>trans</b>form; <b>dyna</b>mic <b>partit</b>ioning; <b>Reds</b>hift <b>v</b>ia S3 + COPY; <b>Iceb</b>erg <b>destin</b>ation; **no replay**.
- **MSK** <b>f</b>or <b>Kaf</b>ka; **MSK Connect** <b>f</b>or <b>conne</b>ctors; **MSK Serverless** <b>f</b>or <b>n</b>o <b>siz</b>ing.
- **DynamoDB Streams** = 24 <b>h</b> CDC. **KDS for DynamoDB** = <b>lon</b>ger <b>reten</b>tion.
- <b>Bat</b>ch: **DMS** (DB, CDC), **AppFlow** (SaaS), **DataSync** (<b>fi</b>le <b>sha</b>res), **Transfer Family** (SFTP), **Snow** (<b>offl</b>ine), **Data Exchange** (<b>thi</b>rd-<b>par</b>ty <b>da</b>ta), **zero-ETL** (DB → <b>Reds</b>hift).
- <b>Sched</b>ules: **EventBridge Scheduler**, <b>Gl</b>ue <b>trig</b>gers, <b>craw</b>ler <b>sched</b>ules, MWAA. <b>Eve</b>nts: **S3 Event Notifications** (<b>sim</b>ple) <b>v</b>s **EventBridge** (<b>filte</b>ring, <b>ma</b>ny <b>targ</b>ets, <b>rep</b>lay).
- <b>Lam</b>bda + <b>Kine</b>sis: <b>bat</b>ch <b>si</b>ze, <b>bat</b>ch <b>win</b>dow, **parallelization factor (≤10)**, <b>bis</b>ect <b>o</b>n <b>err</b>or, <b>m</b>ax <b>retr</b>ies/<b>a</b>ge, <b>o</b>n-<b>fail</b>ure <b>destin</b>ation, <b>tumb</b>ling <b>wind</b>ows.
- <b>Allow</b>list <b>outb</b>ound IPs <b>wi</b>th <b>a</b> **NAT gateway Elastic IP**.
- <b>Throt</b>tling: <b>back</b>off + <b>jit</b>ter, <b>bet</b>ter <b>ke</b>ys, <b>o</b>n-<b>dem</b>and <b>capa</b>city, <b>batc</b>hing, **RDS Proxy**, SQS <b>buffe</b>ring.
- <b>Rep</b>lay: **KDS/MSK retention, raw S3 zone, EventBridge archive, reset bookmarks**.
- <b>State</b>less = <b>p</b>er <b>rec</b>ord. <b>Stat</b>eful = <b>wind</b>ows/<b>ded</b>up/<b>joi</b>ns → **Flink**, <b>Gl</b>ue <b>strea</b>ming <b>checkp</b>oints, <b>Lam</b>bda <b>tumb</b>ling <b>wind</b>ows.
- <b>Trans</b>form <b>serv</b>ice <b>pic</b>ks: **Glue** (<b>serve</b>rless <b>Spa</b>rk), **DataBrew** (<b>n</b>o <b>co</b>de), **EMR** (<b>fu</b>ll <b>cont</b>rol, <b>Sp</b>ot <b>ta</b>sk <b>nod</b>es), **Lambda** (<b>sma</b>ll, ≤15 <b>m</b>in), **Athena CTAS** (SQL <b>o</b>n S3), **Redshift** (ELT), **Flink** (<b>stre</b>ams), **ECS/EKS/Batch** (<b>conta</b>iners).
- <b>Gl</b>ue: DynamicFrame, **bookmarks**, **pushdown predicates**, <b>wor</b>ker <b>typ</b>es, <b>Au</b>to <b>Scal</b>ing, **Flex**, <b>Pyt</b>hon <b>she</b>ll.
- <b>Form</b>ats: **Parquet** = <b>defa</b>ult <b>analy</b>tics <b>ans</b>wer; <b>Av</b>ro = <b>strea</b>ming/<b>sch</b>ema <b>evolu</b>tion; GZIP <b>te</b>xt = <b>n</b>ot <b>split</b>table.
- <b>Troubl</b>eshoot: <b>sk</b>ew → <b>sa</b>lt/<b>broad</b>cast; <b>sma</b>ll <b>fil</b>es → <b>gro</b>up/<b>comp</b>act; <b>parti</b>tions <b>miss</b>ing → <b>Metas</b>tore <b>Consis</b>tency <b>Che</b>ck (MSCK) REPAIR / <b>proje</b>ction; COPY <b>err</b>ors → `STL_LOAD_ERRORS`.
- <b>Da</b>ta APIs: API <b>Gate</b>way + <b>Lam</b>bda + DynamoDB / **Redshift Data API** / <b>Ath</b>ena; AppSync <b>f</b>or GraphQL.
- 3 <b>V</b>s: <b>vol</b>ume, <b>velo</b>city, <b>vari</b>ety (<b>struc</b>tured, <b>se</b>mi-<b>struc</b>tured, <b>unstru</b>ctured).
- LLMs: **Bedrock** <b>v</b>ia <b>Lam</b>bda/<b>Gl</b>ue/<b>St</b>ep <b>Funct</b>ions; **batch inference** <b>f</b>or <b>bu</b>lk; <b>Reds</b>hift ML <b>f</b>or SQL; <b>Compr</b>ehend <b>f</b>or <b>stan</b>dard NLP; <b>ma</b>sk PII <b>fir</b>st.
- <b>Orchest</b>ration: **Step Functions** (<b>Stan</b>dard ≤1 <b>y</b>r / <b>Expr</b>ess ≤5 <b>m</b>in, <b>Ret</b>ry/<b>Cat</b>ch, <b>Distri</b>buted <b>M</b>ap), **MWAA** (<b>Airf</b>low), **Glue workflows** (<b>Gl</b>ue <b>on</b>ly), **EventBridge** (<b>sta</b>rt).
- <b>Ale</b>rts: **SNS** <b>pu</b>sh; **SQS** <b>buf</b>fer + DLQ.
- <b>Lam</b>bda: <b>mem</b>ory 128 MB–10 GB (CPU <b>sca</b>les), **15 min**, /<b>t</b>mp <b>u</b>p <b>t</b>o 10 GB, **reserved** (<b>c</b>ap) <b>v</b>s **provisioned** (<b>n</b>o <b>co</b>ld <b>sta</b>rt) <b>concur</b>rency, **EFS** <b>f</b>or <b>sha</b>red <b>persi</b>stent <b>stor</b>age.
- IaC: **CloudFormation** (<b>templ</b>ates, StackSets), **CDK** (<b>co</b>de → CloudFormation), **SAM** (<b>serve</b>rless + <b>loc</b>al <b>test</b>ing).
- CI/CD: CodePipeline + CodeBuild + IaC <b>dep</b>loy, <b>tes</b>ts <b>a</b>nd <b>appr</b>oval <b>gat</b>es.
- <b>Distri</b>buted <b>compu</b>ting: <b>dri</b>ver/<b>execu</b>tors, <b>parti</b>tions, <b>shuf</b>fles, <b>la</b>zy <b>evalu</b>ation, <b>sk</b>ew.
- <b>Da</b>ta <b>struc</b>tures: <b>gra</b>phs (DAGs, <b>line</b>age, <b>Nept</b>une), <b>tre</b>es (<b>inde</b>xes, <b>nes</b>ted <b>da</b>ta), <b>ha</b>sh (<b>partit</b>ioning, <b>joi</b>ns).
