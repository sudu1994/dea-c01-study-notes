# Domain 3: Data Operations and Support (22%)

> 🔰 <b>N</b>ew <b>t</b>o <b>da</b>ta? <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined: <b>eve</b>ry <b>serv</b>ice <b>i</b>s <b>expla</b>ined <b>fr</b>om <b>scra</b>tch <b>bef</b>ore <b>t</b>he <b>compa</b>rison <b>tab</b>les <b>a</b>nd <b>ex</b>am <b>tra</b>ps. <b>Lin</b>ks <b>t</b>o [<b>Da</b>ta <b>Bas</b>ics <b>f</b>or <b>Begin</b>ners](00-data-basics-for-beginners.md) <b>a</b>re <b>opti</b>onal <b>ext</b>ras, <b>a</b>nd <b>abbrevi</b>ations <b>a</b>re <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 11 of the 50 scored questions.**
>
> <b>Th</b>is <b>dom</b>ain <b>i</b>s <b>abo</b>ut <b>runn</b>ing <b>pipel</b>ines <b>i</b>n <b>produ</b>ction: <b>autom</b>ating <b>proce</b>ssing <b>wi</b>th <b>Ama</b>zon <b>W</b>eb <b>Serv</b>ices (AWS) <b>serv</b>ices <b>a</b>nd <b>Soft</b>ware <b>Develo</b>pment <b>Ki</b>ts (SDKs), <b>analy</b>zing <b>da</b>ta <b>wi</b>th [<b>Struc</b>tured <b>Que</b>ry <b>Lang</b>uage [SQL]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>s</b>ql) <b>a</b>nd <b>visuali</b>zation <b>too</b>ls, <b>monit</b>oring/<b>logg</b>ing/<b>troubles</b>hooting <b>pipel</b>ines, <b>a</b>nd <b>mak</b>ing <b>su</b>re <b>t</b>he <b>da</b>ta <b>i</b>s <b>corr</b>ect (<b>da</b>ta <b>qual</b>ity, <b>consis</b>tency, <b>samp</b>ling, <b>sk</b>ew).

## Table of contents

- [<b>Ex</b>am <b>tas</b>ks <b>a</b>nd <b>ski</b>lls](#exam-tasks-and-skills)
- [<b>Ta</b>sk 3.1: <b>Auto</b>mate <b>da</b>ta <b>proce</b>ssing <b>b</b>y <b>usi</b>ng AWS <b>serv</b>ices](#task-31-automate-data-processing-by-using-aws-services)
- [<b>Ta</b>sk 3.2: <b>Anal</b>yze <b>da</b>ta <b>b</b>y <b>usi</b>ng AWS <b>serv</b>ices](#task-32-analyze-data-by-using-aws-services)
- [<b>Ta</b>sk 3.3: <b>Main</b>tain <b>a</b>nd <b>moni</b>tor <b>da</b>ta <b>pipel</b>ines](#task-33-maintain-and-monitor-data-pipelines)
- [<b>Ta</b>sk 3.4: <b>Ens</b>ure <b>da</b>ta <b>qual</b>ity](#task-34-ensure-data-quality)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam tasks and skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial AWS <b>Certi</b>fied <b>Da</b>ta <b>Engi</b>neer – <b>Assoc</b>iate (DEA-C01) <b>ex</b>am <b>gui</b>de (v1.1). <b>Exa</b>ct <b>word</b>ing: https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01-domain3.html

### Task 3.1: Automate data processing by using AWS services
- **3.1.1** <b>Orches</b>trate <b>pipel</b>ines ([<b>Mana</b>ged <b>Workf</b>lows <b>f</b>or <b>Apa</b>che <b>Airf</b>low [MWAA]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>mw</b>aa), [<b>St</b>ep <b>Funct</b>ions](00-data-basics-for-beginners.md#aws-step-functions)).
- **3.1.2** <b>Troubl</b>eshoot <b>Ama</b>zon <b>mana</b>ged <b>workf</b>lows.
- **3.1.3** <b>Ca</b>ll SDKs <b>t</b>o <b>u</b>se AWS <b>feat</b>ures <b>fr</b>om <b>co</b>de.
- **3.1.4** <b>U</b>se <b>serv</b>ice <b>feat</b>ures <b>t</b>o <b>proc</b>ess <b>da</b>ta ([<b>Elas</b>tic MapReduce [EMR]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>e</b>mr), [<b>Reds</b>hift](00-data-basics-for-beginners.md#amazon-redshift), [<b>Gl</b>ue](00-data-basics-for-beginners.md#aws-glue)).
- **3.1.5** <b>Cons</b>ume <b>a</b>nd <b>main</b>tain <b>da</b>ta [<b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>faces [APIs]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>a</b>pi).
- **3.1.6** <b>Prep</b>are <b>da</b>ta <b>f</b>or <b>transfo</b>rmation ([<b>Gl</b>ue DataBrew](00-data-basics-for-beginners.md#aws-glue-databrew), 🆕 [SageMaker <b>Unif</b>ied <b>Stu</b>dio](00-data-basics-for-beginners.md#amazon-sagemaker-unified-studio-and-sagemaker-catalog)).
- **3.1.7** <b>Que</b>ry <b>da</b>ta ([<b>Ath</b>ena](00-data-basics-for-beginners.md#amazon-athena)).
- **3.1.8** <b>Auto</b>mate <b>proce</b>ssing <b>wi</b>th [<b>Lam</b>bda](00-data-basics-for-beginners.md#aws-lambda).
- **3.1.9** <b>Man</b>age <b>eve</b>nts <b>a</b>nd <b>sched</b>ulers ([EventBridge](00-data-basics-for-beginners.md#amazon-eventbridge)).

### Task 3.2: Analyze data by using AWS services
- **3.2.1** <b>Visua</b>lize <b>da</b>ta (DataBrew, [QuickSight](00-data-basics-for-beginners.md#amazon-quicksight)).
- **3.2.2** <b>Ver</b>ify <b>a</b>nd <b>cle</b>an <b>da</b>ta (<b>Lam</b>bda, <b>Ath</b>ena, QuickSight, [<b>Jupy</b>ter](00-data-basics-for-beginners.md#jupyter), SageMaker <b>Da</b>ta <b>Wran</b>gler).
- **3.2.3** <b>U</b>se SQL <b>i</b>n **Redshift and Athena** <b>t</b>o <b>que</b>ry <b>a</b>nd <b>cre</b>ate <b>vie</b>ws.
- **3.2.4** <b>Expl</b>ore <b>da</b>ta <b>wi</b>th <b>Ath</b>ena <b>noteb</b>ooks <b>o</b>n [<b>Apa</b>che <b>Spa</b>rk](00-data-basics-for-beginners.md#apache-spark).
- **3.2.5** <b>Desc</b>ribe <b>provis</b>ioned <b>v</b>s <b>serve</b>rless <b>tra</b>de-<b>of</b>fs.
- **3.2.6** <b>Def</b>ine <b>aggreg</b>ation, <b>roll</b>ing <b>aver</b>ages, <b>grou</b>ping, <b>pivo</b>ting.

### Task 3.3: Maintain and monitor data pipelines
- **3.3.1** <b>Extr</b>act <b>lo</b>gs <b>f</b>or <b>aud</b>its.
- **3.3.2** <b>Dep</b>loy <b>logg</b>ing/<b>monit</b>oring <b>f</b>or <b>audi</b>ting <b>a</b>nd <b>tracea</b>bility.
- **3.3.3** <b>Se</b>nd <b>ale</b>rts <b>fr</b>om <b>monit</b>oring.
- **3.3.4** <b>Troubl</b>eshoot <b>perfor</b>mance <b>iss</b>ues.
- **3.3.5** <b>Tra</b>ck <b>Applic</b>ation <b>Progra</b>mming <b>Inter</b>face (API) <b>cal</b>ls <b>wi</b>th [CloudTrail](00-data-basics-for-beginners.md#aws-cloudtrail).
- **3.3.6** <b>Troubl</b>eshoot <b>a</b>nd <b>main</b>tain <b>pipel</b>ines (<b>Gl</b>ue, EMR).
- **3.3.7** <b>L</b>og <b>applic</b>ation <b>da</b>ta <b>wi</b>th [CloudWatch](00-data-basics-for-beginners.md#amazon-cloudwatch) <b>Lo</b>gs (<b>configu</b>ration <b>a</b>nd <b>autom</b>ation).
- **3.3.8** <b>Anal</b>yze <b>lo</b>gs (<b>Ath</b>ena, EMR, [OpenSearch](00-data-basics-for-beginners.md#amazon-opensearch-service), CloudWatch <b>Lo</b>gs <b>Insi</b>ghts, <b>b</b>ig <b>da</b>ta <b>a</b>pp <b>lo</b>gs).

### Task 3.4: Ensure data quality
- **3.4.1** <b>R</b>un <b>qual</b>ity <b>che</b>cks <b>dur</b>ing <b>proce</b>ssing (<b>e</b>.<b>g</b>., <b>emp</b>ty <b>fie</b>lds).
- **3.4.2** <b>Def</b>ine <b>da</b>ta <b>qual</b>ity <b>rul</b>es (DataBrew).
- **3.4.3** <b>Invest</b>igate <b>da</b>ta <b>consis</b>tency (DataBrew).
- **3.4.4** <b>Desc</b>ribe <b>da</b>ta <b>samp</b>ling <b>techn</b>iques.
- **3.4.5** <b>Imple</b>ment <b>mecha</b>nisms <b>f</b>or [<b>da</b>ta <b>sk</b>ew](00-data-basics-for-beginners.md#data-skew).

---

## Task 3.1: Automate data processing by using AWS services

**What this task is about.** <b>Buil</b>ding <b>a</b> <b>pipe</b>line <b>on</b>ce <b>i</b>s <b>t</b>he <b>ea</b>sy <b>pa</b>rt. <b>Ta</b>sk 3.1 <b>i</b>s <b>abo</b>ut <b>mak</b>ing <b>i</b>t <b>r</b>un **by itself, reliably, every day**: <b>orchest</b>rators <b>sta</b>rt <b>a</b>nd <b>coord</b>inate <b>ste</b>ps, <b>co</b>de (<b>v</b>ia SDKs <b>a</b>nd <b>Lam</b>bda) <b>glu</b>es <b>serv</b>ices <b>toge</b>ther, <b>eve</b>nts <b>a</b>nd <b>sched</b>ules <b>trig</b>ger <b>ru</b>ns, <b>a</b>nd <b>da</b>ta-<b>pr</b>ep <b>too</b>ls <b>cle</b>an <b>da</b>ta <b>f</b>or <b>t</b>he <b>ne</b>xt <b>st</b>ep. <b>T</b>he <b>unif</b>ying <b>id</b>ea <b>i</b>s *<b>autom</b>ation <b>wi</b>th <b>t</b>he <b>lea</b>st <b>hum</b>an <b>eff</b>ort*, <b>whi</b>ch <b>i</b>n AWS <b>ex</b>am <b>lang</b>uage <b>mea</b>ns <b>mana</b>ged, <b>eve</b>nt-<b>dri</b>ven, <b>serve</b>rless <b>whe</b>re <b>poss</b>ible.

### Orchestration in operations (skill 3.1.1)

**Recap in plain English.** <b>A</b>n <b>orches</b>trator <b>i</b>s <b>a</b> <b>condu</b>ctor <b>th</b>at <b>ru</b>ns <b>pipe</b>line <b>ste</b>ps <b>i</b>n <b>ord</b>er <b>a</b>nd <b>rea</b>cts <b>t</b>o <b>fail</b>ures. **Step Functions** <b>descr</b>ibes <b>t</b>he <b>work</b>flow <b>a</b>s <b>a</b> <b>sta</b>te <b>mach</b>ine <b>i</b>n JSON <b>a</b>nd <b>i</b>s <b>serve</b>rless: <b>y</b>ou <b>p</b>ay <b>p</b>er <b>st</b>ep <b>a</b>nd <b>r</b>un <b>noth</b>ing. **MWAA** <b>ru</b>ns <b>Apa</b>che <b>Airf</b>low: <b>y</b>ou <b>wri</b>te <b>t</b>he <b>work</b>flow <b>a</b>s <b>Pyt</b>hon <b>co</b>de (<b>a</b> DAG) <b>a</b>nd <b>upl</b>oad <b>i</b>t <b>t</b>o S3; <b>i</b>t <b>ru</b>ns <b>o</b>n <b>work</b>ers AWS <b>mana</b>ges <b>b</b>ut <b>y</b>ou <b>si</b>ze (<b>enviro</b>nment <b>cla</b>ss) <b>a</b>nd <b>p</b>ay <b>f</b>or <b>hou</b>rly. "<b>Runn</b>ing" <b>a</b>n <b>orches</b>trator <b>mea</b>ns <b>know</b>ing <b>h</b>ow <b>i</b>t <b>wai</b>ts <b>f</b>or <b>lo</b>ng <b>jo</b>bs, <b>retr</b>ies <b>fail</b>ures, <b>sca</b>les <b>a</b>nd <b>bil</b>ls, <b>whi</b>ch <b>t</b>he <b>tab</b>le <b>comp</b>ares.

<b>Dom</b>ain 1 <b>cov</b>ers *<b>choo</b>sing* <b>a</b>n <b>orches</b>trator. <b>He</b>re <b>t</b>he <b>foc</b>us <b>i</b>s *<b>runn</b>ing* <b>th</b>em.

| | <b>St</b>ep <b>Funct</b>ions | <b>Ama</b>zon MWAA |
|---|---|---|
| <b>Defin</b>ition | [JavaScript <b>Obj</b>ect <b>Nota</b>tion [JSON]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>js</b>on)/YAML <b>A</b>in't <b>Mar</b>kup <b>Lang</b>uage [YAML] (<b>Ama</b>zon <b>Sta</b>tes <b>Lang</b>uage), <b>vis</b>ual <b>Work</b>flow <b>Stu</b>dio | <b>Pyt</b>hon <b>Dire</b>cted <b>Acyc</b>lic <b>Gra</b>ph (DAG) <b>fil</b>es <b>i</b>n [<b>Sim</b>ple <b>Stor</b>age <b>Serv</b>ice [S3]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-s3) |
| <b>Wait</b>ing <b>f</b>or <b>jo</b>bs | `.sync` <b>integr</b>ation (<b>e</b>.<b>g</b>., `glue:startJobRun.sync`) | <b>Opera</b>tors/<b>sens</b>ors (GlueJobOperator, S3KeySensor) |
| <b>Err</b>or <b>hand</b>ling | `Retry` (<b>inte</b>rval, <b>back</b>off <b>ra</b>te, <b>m</b>ax <b>atte</b>mpts) <b>a</b>nd `Catch` <b>p</b>er <b>sta</b>te | <b>Ta</b>sk `retries`, `retry_delay`, `on_failure_callback` |
| <b>Scal</b>ing | <b>Autom</b>atic | <b>Enviro</b>nment <b>cla</b>ss + <b>m</b>in/<b>m</b>ax <b>work</b>ers (<b>au</b>to <b>sca</b>les <b>work</b>ers) |
| <b>Pric</b>ing | <b>P</b>er <b>sta</b>te <b>trans</b>ition (<b>Stan</b>dard) <b>o</b>r <b>p</b>er <b>requ</b>est/<b>dura</b>tion (<b>Expr</b>ess) | <b>P</b>er <b>enviro</b>nment-<b>ho</b>ur + <b>work</b>ers |
| <b>Pi</b>ck <b>f</b>or | AWS-<b>nat</b>ive, <b>serve</b>rless, <b>l</b>ow <b>o</b>ps | <b>Exis</b>ting [<b>Airf</b>low](00-data-basics-for-beginners.md#apache-airflow) <b>co</b>de, <b>comp</b>lex <b>depend</b>encies, <b>op</b>en-<b>sou</b>rce <b>opera</b>tors |

### Troubleshooting managed workflows (skill 3.1.2)

**How to approach it.** <b>A</b>sk <b>thr</b>ee <b>quest</b>ions <b>i</b>n <b>ord</b>er: *<b>d</b>id <b>i</b>t <b>sta</b>rt?* (<b>trig</b>ger, <b>permis</b>sions), *<b>whe</b>re <b>d</b>id <b>i</b>t <b>st</b>op?* (<b>execu</b>tion <b>hist</b>ory <b>o</b>r <b>ta</b>sk <b>l</b>og) <b>a</b>nd *<b>w</b>hy?* (<b>t</b>he <b>err</b>or <b>te</b>xt, <b>usua</b>lly <b>permis</b>sions, <b>time</b>outs, <b>netwo</b>rking <b>o</b>r <b>b</b>ad <b>inp</b>ut). <b>Bo</b>th <b>serv</b>ices <b>gi</b>ve <b>y</b>ou <b>a</b> <b>p</b>er-<b>st</b>ep <b>rec</b>ord; <b>yo</b>ur <b>j</b>ob <b>i</b>s <b>t</b>o <b>kn</b>ow <b>whe</b>re <b>t</b>o <b>lo</b>ok.

**Step Functions:**
- **Execution history** <b>i</b>n <b>t</b>he <b>cons</b>ole <b>sho</b>ws <b>eve</b>ry <b>sta</b>te's <b>inp</b>ut, <b>out</b>put, <b>a</b>nd <b>err</b>or (<b>e</b>.<b>g</b>., `States.TaskFailed`, `States.Timeout`, `States.Permissions`).
- <b>Ena</b>ble **CloudWatch Logs** <b>f</b>or <b>t</b>he <b>sta</b>te <b>mach</b>ine (`ALL`, `ERROR`, <b>o</b>r `FATAL`). **Express workflows only keep history in CloudWatch Logs**, <b>s</b>o <b>y</b>ou <b>mu</b>st <b>ena</b>ble <b>logg</b>ing <b>t</b>o <b>deb</b>ug <b>th</b>em.
- **X-Ray** <b>trac</b>ing <b>sho</b>ws <b>late</b>ncy <b>acr</b>oss <b>serv</b>ices.
- <b>Com</b>mon <b>fix</b>es: <b>miss</b>ing [<b>Iden</b>tity <b>a</b>nd <b>Acc</b>ess <b>Manag</b>ement [IAM]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>a</b>ws-<b>i</b>am) <b>permis</b>sions <b>o</b>n <b>t</b>he <b>sta</b>te <b>mach</b>ine <b>ro</b>le, `TimeoutSeconds`/`HeartbeatSeconds` <b>t</b>oo <b>l</b>ow, <b>payl</b>oad <b>ov</b>er <b>t</b>he 256 KB <b>lim</b>it (<b>pa</b>ss S3 <b>refer</b>ences <b>inst</b>ead), <b>n</b>o `Retry` <b>f</b>or <b>trans</b>ient <b>err</b>ors.

**MWAA:**
- <b>Lo</b>gs <b>i</b>n CloudWatch: **DAG processing, scheduler, web server, worker, task** <b>lo</b>gs. <b>Tu</b>rn <b>o</b>n <b>t</b>he <b>lev</b>els <b>y</b>ou <b>ne</b>ed.
- **DAG doesn't appear** → <b>Pyt</b>hon <b>imp</b>ort <b>err</b>or (<b>che</b>ck DAG <b>proce</b>ssing <b>lo</b>gs), <b>wro</b>ng S3 <b>pa</b>th, <b>o</b>r <b>a</b> `requirements.txt` <b>depen</b>dency <b>th</b>at <b>fai</b>led <b>t</b>o <b>inst</b>all (<b>che</b>ck <b>t</b>he <b>enviro</b>nment's <b>requir</b>ements <b>inst</b>all <b>l</b>og).
- **Tasks queued but not running** → <b>t</b>oo <b>f</b>ew <b>work</b>ers / <b>enviro</b>nment <b>cla</b>ss <b>t</b>oo <b>sma</b>ll, <b>o</b>r <b>po</b>ol/<b>concur</b>rency <b>lim</b>its.
- **Can't reach AWS services** → <b>execu</b>tion <b>ro</b>le <b>permis</b>sions, <b>o</b>r <b>a</b> <b>priv</b>ate <b>netw</b>ork <b>wi</b>th <b>n</b>o <b>Netw</b>ork <b>Addr</b>ess <b>Transl</b>ation (NAT)/VPC <b>endpo</b>ints.
- <b>Upd</b>ate <b>requir</b>ements/<b>plug</b>ins <b>b</b>y <b>uploa</b>ding <b>n</b>ew <b>vers</b>ions <b>t</b>o S3 <b>a</b>nd <b>upda</b>ting <b>t</b>he <b>enviro</b>nment.

**Exam traps (orchestration).** <b>Expr</b>ess <b>workf</b>lows <b>ke</b>ep <b>n</b>o <b>cons</b>ole <b>hist</b>ory → <b>ena</b>ble CloudWatch <b>Lo</b>gs. <b>Payl</b>oad <b>ov</b>er 256 KB <b>i</b>n <b>St</b>ep <b>Funct</b>ions → <b>pa</b>ss <b>a</b>n S3 <b>refer</b>ence. DAG <b>miss</b>ing <b>i</b>n MWAA → <b>imp</b>ort <b>err</b>or <b>o</b>r <b>fai</b>led `requirements.txt`. <b>Tas</b>ks <b>que</b>ued <b>b</b>ut <b>id</b>le <b>i</b>n MWAA → <b>t</b>oo <b>f</b>ew <b>work</b>ers. <b>Miss</b>ing <b>permi</b>ssion <b>err</b>ors (`States.Permissions`) → <b>sta</b>te <b>mach</b>ine <b>ro</b>le.

### Calling SDKs (skill 3.1.3)

**What an SDK is.** AWS <b>expo</b>ses <b>eve</b>ry <b>feat</b>ure <b>a</b>s <b>a</b>n HTTPS API. <b>A</b>n SDK (<b>Soft</b>ware <b>Develo</b>pment <b>K</b>it) <b>wra</b>ps <b>tho</b>se <b>cal</b>ls <b>i</b>n <b>yo</b>ur <b>lang</b>uage <b>s</b>o `s3.put_object(...)` <b>repl</b>aces <b>ha</b>nd-<b>bui</b>lt, <b>sig</b>ned HTTP <b>requ</b>ests. <b>I</b>n <b>Pyt</b>hon <b>t</b>he SDK <b>i</b>s **boto3**. <b>Ins</b>ide AWS <b>comp</b>ute (<b>Lam</b>bda, <b>Gl</b>ue, ECS) <b>i</b>t <b>automat</b>ically <b>us</b>es <b>t</b>he <b>atta</b>ched IAM <b>ro</b>le's <b>tempo</b>rary <b>creden</b>tials, <b>whi</b>ch <b>i</b>s <b>t</b>he <b>sec</b>ure <b>w</b>ay: <b>n</b>o <b>ke</b>ys <b>i</b>n <b>co</b>de. <b>Ma</b>ny <b>cal</b>ls <b>a</b>re **asynchronous**: <b>y</b>ou <b>sta</b>rt <b>wo</b>rk (<b>a</b>n <b>Ath</b>ena <b>que</b>ry) <b>a</b>nd <b>g</b>et <b>a</b>n ID <b>ba</b>ck, <b>th</b>en *<b>po</b>ll* <b>unt</b>il <b>i</b>t <b>i</b>s <b>do</b>ne.

- **AWS SDKs** (boto3 <b>f</b>or <b>Pyt</b>hon, SDKs <b>f</b>or <b>Ja</b>va, JavaScript, <b>G</b>o…) <b>ca</b>ll AWS APIs <b>fr</b>om <b>co</b>de (<b>Lam</b>bda, <b>Gl</b>ue, <b>conta</b>iners, <b>noteb</b>ooks).
- **Credentials** <b>co</b>me <b>fr</b>om <b>t</b>he **IAM role** <b>o</b>f <b>t</b>he <b>comp</b>ute (<b>Lam</b>bda <b>execu</b>tion <b>ro</b>le, <b>Gl</b>ue <b>j</b>ob <b>ro</b>le, <b>Elas</b>tic <b>Comp</b>ute <b>Clo</b>ud [EC2] <b>inst</b>ance <b>prof</b>ile). <b>Nev</b>er <b>hard</b>code <b>ke</b>ys.
- **Paginators** <b>f</b>or <b>li</b>st <b>opera</b>tions <b>th</b>at <b>ret</b>urn <b>pag</b>es (`list_objects_v2`, `get_query_results`).
- **Waiters** <b>t</b>o <b>wa</b>it <b>f</b>or <b>a</b> <b>sta</b>te (<b>e</b>.<b>g</b>., <b>wa</b>it <b>unt</b>il <b>a</b> <b>Reds</b>hift <b>clus</b>ter <b>i</b>s <b>avail</b>able).
- **Retries**: SDKs <b>ret</b>ry <b>throt</b>tling <b>err</b>ors <b>automat</b>ically. <b>Confi</b>gure `standard` <b>o</b>r `adaptive` <b>ret</b>ry <b>mo</b>de <b>a</b>nd <b>m</b>ax <b>atte</b>mpts.
- **Asynchronous APIs** <b>y</b>ou <b>mu</b>st <b>po</b>ll: <b>Ath</b>ena (`start_query_execution` → `get_query_execution` → `get_query_results`), **Redshift Data API** (`execute_statement` → `describe_statement` → `get_statement_result`), <b>Gl</b>ue (`start_job_run` → `get_job_run`).

**Exam traps (SDKs).** <b>N</b>o <b>hardc</b>oded <b>ke</b>ys → <b>u</b>se <b>t</b>he <b>comp</b>ute's IAM <b>ro</b>le. <b>Lo</b>ng <b>li</b>st <b>resu</b>lts → <b>pagin</b>ator. <b>Wait</b>ing <b>f</b>or <b>a</b> <b>reso</b>urce → <b>wai</b>ter. <b>Throt</b>tling → SDK <b>ret</b>ry <b>mo</b>de (`standard`/`adaptive`). <b>Ath</b>ena / <b>Reds</b>hift <b>Da</b>ta API / <b>Gl</b>ue <b>ru</b>ns <b>a</b>re <b>asynch</b>ronous → <b>sta</b>rt, <b>po</b>ll, <b>fet</b>ch.

### Using service features to process data (skill 3.1.4)

**The point.** <b>Bef</b>ore <b>writ</b>ing <b>cus</b>tom <b>co</b>de, <b>che</b>ck <b>i</b>f <b>t</b>he <b>serv</b>ice <b>alre</b>ady <b>h</b>as <b>a</b> <b>feat</b>ure <b>th</b>at <b>do</b>es <b>t</b>he <b>j</b>ob; <b>i</b>t <b>i</b>s <b>chea</b>per <b>t</b>o <b>main</b>tain. <b>T</b>he <b>tab</b>le <b>lis</b>ts <b>feat</b>ures <b>p</b>er <b>serv</b>ice: **Glue** <b>h</b>as <b>bui</b>lt-<b>i</b>n <b>trans</b>forms <b>a</b>nd <b>a</b>n ML <b>trans</b>form <b>th</b>at <b>fin</b>ds <b>ne</b>ar-<b>dupli</b>cate <b>reco</b>rds ("<b>J</b>on <b>Smi</b>th" <b>v</b>s "<b>Jo</b>hn <b>Smi</b>th") <b>with</b>out <b>need</b>ing <b>a</b> <b>sha</b>red <b>k</b>ey; **EMR** <b>ru</b>ns *<b>ste</b>ps* (<b>a</b> <b>un</b>it <b>o</b>f <b>wo</b>rk <b>su</b>ch <b>a</b>s <b>o</b>ne <b>Spa</b>rk <b>j</b>ob <b>submi</b>tted <b>t</b>o <b>a</b> <b>runn</b>ing <b>clus</b>ter) <b>a</b>nd *<b>boots</b>trap <b>acti</b>ons* (<b>scri</b>pts <b>r</b>un <b>wh</b>en <b>nod</b>es <b>sta</b>rt); **Redshift** <b>c</b>an <b>r</b>un <b>log</b>ic <b>ins</b>ide <b>t</b>he <b>wareh</b>ouse <b>wi</b>th <b>sto</b>red <b>proce</b>dures, <b>sched</b>uled <b>quer</b>ies <b>a</b>nd <b>materi</b>alized <b>vie</b>ws.

| <b>Serv</b>ice | <b>Proce</b>ssing <b>feat</b>ures <b>wor</b>th <b>know</b>ing |
|---|---|
| **Glue** | <b>Bui</b>lt-<b>i</b>n <b>trans</b>forms (ApplyMapping, <b>Fil</b>ter, <b>Jo</b>in, DropNullFields, <b>Relatio</b>nalize), **FindMatches Machine Learning (ML) transform** (<b>fuz</b>zy <b>dedupli</b>cation/<b>rec</b>ord <b>matc</b>hing <b>with</b>out <b>exa</b>ct <b>ke</b>ys), <b>sensi</b>tive <b>da</b>ta <b>detec</b>tion, <b>Da</b>ta <b>Qual</b>ity, <b>j</b>ob <b>bookm</b>arks |
| **EMR** | **Steps** (<b>sub</b>mit <b>Spa</b>rk/<b>Hi</b>ve <b>jo</b>bs <b>t</b>o <b>a</b> <b>clus</b>ter), <b>boots</b>trap <b>acti</b>ons, EMR <b>Serve</b>rless <b>applic</b>ations, EMR <b>Stu</b>dio <b>noteb</b>ooks |
| **Redshift** | <b>Sto</b>red <b>proce</b>dures, <b>materi</b>alized <b>vie</b>ws, `MERGE`, <b>sched</b>uled <b>quer</b>ies, <b>Reds</b>hift ML (`CREATE MODEL`), <b>strea</b>ming <b>inges</b>tion, <b>us</b>er-<b>defi</b>ned <b>funct</b>ions (SQL/<b>Lam</b>bda) |

**Exam traps (service features).** "<b>Fuz</b>zy <b>dupli</b>cates <b>with</b>out <b>a</b> <b>com</b>mon <b>k</b>ey" → <b>Gl</b>ue FindMatches. "<b>R</b>un SQL <b>log</b>ic <b>i</b>n <b>t</b>he <b>wareh</b>ouse <b>o</b>n <b>a</b> <b>sche</b>dule" → <b>Reds</b>hift <b>sto</b>red <b>proce</b>dure + <b>sched</b>uled <b>que</b>ry. "<b>Sub</b>mit <b>a</b> <b>Spa</b>rk <b>j</b>ob <b>t</b>o <b>a</b> <b>runn</b>ing <b>clus</b>ter" → EMR <b>st</b>ep.

### Consuming and maintaining data APIs (skill 3.1.5)

**What changes after launch.** <b>On</b>ce <b>oth</b>er <b>tea</b>ms <b>dep</b>end <b>o</b>n <b>yo</b>ur API, <b>y</b>ou <b>can</b>not <b>bre</b>ak <b>i</b>t. <b>S</b>o <b>y</b>ou <b>vers</b>ion <b>i</b>t, <b>lim</b>it <b>abus</b>ive <b>call</b>ers, <b>cac</b>he <b>repe</b>ated <b>answ</b>ers <b>t</b>o <b>sa</b>ve <b>co</b>st, <b>wat</b>ch <b>err</b>or <b>rat</b>es <b>a</b>nd <b>sec</b>ure <b>acc</b>ess. API <b>Gate</b>way <b>prov</b>ides <b>ea</b>ch <b>o</b>f <b>the</b>se <b>a</b>s <b>a</b> <b>sett</b>ing <b>rat</b>her <b>th</b>an <b>co</b>de.

<b>Mainta</b>ining <b>da</b>ta APIs <b>mea</b>ns <b>opera</b>ting <b>th</b>em, <b>n</b>ot <b>ju</b>st <b>crea</b>ting <b>th</b>em:
- **Versioning** (`/v1/`, `/v2/` <b>pat</b>hs <b>o</b>r API <b>Gate</b>way <b>sta</b>ges) <b>s</b>o <b>chan</b>ges <b>d</b>on't <b>bre</b>ak <b>consu</b>mers.
- **Throttling and quotas** (API <b>Gate</b>way <b>usa</b>ge <b>pla</b>ns <b>a</b>nd API <b>ke</b>ys).
- **Caching** (API <b>Gate</b>way <b>cac</b>he) <b>f</b>or <b>repe</b>ated <b>quer</b>ies.
- **Monitoring**: API <b>Gate</b>way CloudWatch <b>metr</b>ics (`4XXError`, `5XXError`, `Latency`, `Count`), <b>acc</b>ess <b>lo</b>gs, <b>X</b>-<b>R</b>ay.
- **Security**: IAM, <b>Cogn</b>ito, <b>o</b>r <b>Lam</b>bda <b>author</b>izers.
- **Pagination** <b>a</b>nd <b>consi</b>stent <b>resp</b>onse <b>form</b>ats.

**Exam traps (data APIs).** <b>Brea</b>king <b>cha</b>nge → <b>n</b>ew <b>vers</b>ion/<b>sta</b>ge. <b>Abus</b>ive <b>cal</b>ler → <b>usa</b>ge <b>pl</b>an + API <b>k</b>ey <b>throt</b>tling. <b>Repe</b>ated <b>ident</b>ical <b>quer</b>ies → API <b>Gate</b>way <b>cac</b>he. <b>Ris</b>ing `5XXError` → <b>che</b>ck <b>ba</b>ck-<b>e</b>nd <b>Lam</b>bda/DB. <b>Au</b>th → IAM, <b>Cogn</b>ito <b>o</b>r <b>Lam</b>bda <b>autho</b>rizer.

### Preparing data for transformation (skill 3.1.6)

**Why prep is separate.** <b>Bef</b>ore <b>hea</b>vy ETL, <b>some</b>one <b>mu</b>st <b>lo</b>ok <b>a</b>t <b>t</b>he <b>da</b>ta: <b>wh</b>at <b>colu</b>mns <b>exi</b>st, <b>wh</b>at <b>i</b>s <b>miss</b>ing, <b>h</b>ow <b>dir</b>ty <b>i</b>s <b>i</b>t? <b>Co</b>de-<b>fir</b>st <b>tea</b>ms <b>d</b>o <b>th</b>at <b>i</b>n <b>noteb</b>ooks; <b>anal</b>ysts <b>a</b>nd <b>da</b>ta <b>stew</b>ards <b>pre</b>fer <b>clic</b>king. **DataBrew** <b>i</b>s <b>t</b>he <b>poi</b>nt-<b>a</b>nd-<b>cli</b>ck <b>ans</b>wer: <b>y</b>ou <b>wo</b>rk <b>o</b>n <b>a</b> <b>sam</b>ple <b>i</b>n <b>t</b>he <b>brow</b>ser, <b>bui</b>ld <b>a</b> *<b>rec</b>ipe* (<b>a</b> <b>sav</b>ed, <b>reus</b>able <b>li</b>st <b>o</b>f <b>clea</b>ning <b>ste</b>ps), <b>a</b>nd <b>r</b>un <b>i</b>t <b>ov</b>er <b>t</b>he <b>fu</b>ll <b>da</b>ta <b>o</b>n <b>a</b> <b>sche</b>dule. **SageMaker Unified Studio** <b>i</b>s <b>a</b> <b>lar</b>ger, <b>sin</b>gle <b>w</b>eb <b>works</b>pace <b>th</b>at <b>bund</b>les <b>que</b>ry <b>edit</b>ors, <b>noteb</b>ooks, <b>vis</b>ual ETL, AI <b>too</b>ls <b>a</b>nd <b>t</b>he <b>busi</b>ness <b>cata</b>log <b>und</b>er <b>sha</b>red <b>proj</b>ect <b>permis</b>sions.

**AWS Glue DataBrew** (<b>n</b>o-<b>co</b>de <b>da</b>ta <b>pr</b>ep):
- **Datasets** (S3, <b>Gl</b>ue <b>Cata</b>log, <b>Reds</b>hift, [<b>Relat</b>ional <b>Data</b>base <b>Serv</b>ice [RDS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>r</b>ds), [<b>Snowf</b>lake](00-data-basics-for-beginners.md#snowflake-splunk-and-salesforce)…) → **projects** (<b>intera</b>ctive <b>sess</b>ion <b>o</b>n <b>a</b> <b>sam</b>ple) → **recipes** (<b>sav</b>ed <b>li</b>st <b>o</b>f <b>trans</b>form <b>ste</b>ps) → **recipe jobs** (<b>r</b>un <b>t</b>he <b>rec</b>ipe <b>o</b>n <b>t</b>he <b>fu</b>ll <b>data</b>set, <b>out</b>put <b>t</b>o S3) <b>a</b>nd **profile jobs** (<b>stati</b>stics <b>a</b>nd <b>qual</b>ity).
- 250+ <b>trans</b>forms: <b>rem</b>ove <b>dupli</b>cates, <b>fi</b>ll/<b>fl</b>ag <b>miss</b>ing <b>val</b>ues, <b>spl</b>it/<b>mer</b>ge <b>colu</b>mns, <b>standa</b>rdize <b>form</b>ats, <b>piv</b>ot/<b>unpi</b>vot, <b>ma</b>sk/<b>red</b>act/<b>encr</b>ypt <b>Perso</b>nally <b>Identi</b>fiable <b>Inform</b>ation (PII), <b>jo</b>in <b>data</b>sets.
- <b>Be</b>st <b>f</b>or **analysts or data stewards who don't write code**.

🆕 **Amazon SageMaker Unified Studio**:
- <b>A</b> **single web environment** <b>f</b>or <b>da</b>ta <b>a</b>nd <b>Artif</b>icial <b>Intell</b>igence (AI) <b>wo</b>rk: SQL <b>que</b>ry <b>edi</b>tor (<b>Ath</b>ena <b>a</b>nd <b>Reds</b>hift), <b>Jupy</b>ter <b>noteb</b>ooks (<b>Spa</b>rk, <b>Pyt</b>hon), **visual Extract, Transform, Load [ETL]** (<b>Gl</b>ue), <b>da</b>ta <b>pr</b>ep, <b>mod</b>el <b>buil</b>ding, <b>gener</b>ative AI <b>a</b>pp <b>buil</b>ding <b>wi</b>th [<b>Bedr</b>ock](00-data-basics-for-beginners.md#amazon-bedrock), <b>pl</b>us <b>t</b>he **SageMaker Catalog**.
- <b>Organ</b>ized <b>b</b>y **domains → domain units → projects** (<b>Dom</b>ain 4 <b>cov</b>ers <b>th</b>is). <b>A</b> <b>proj</b>ect <b>giv</b>es <b>a</b> <b>te</b>am <b>sha</b>red <b>da</b>ta, <b>comp</b>ute, <b>a</b>nd <b>permis</b>sions.
- <b>Cho</b>ose <b>i</b>t <b>wh</b>en <b>t</b>he <b>scen</b>ario <b>wan</b>ts **one governed workspace** <b>whe</b>re <b>engin</b>eers, <b>anal</b>ysts, <b>a</b>nd <b>da</b>ta <b>scien</b>tists <b>collab</b>orate <b>o</b>n <b>t</b>he <b>sa</b>me <b>da</b>ta.

**Exam traps (data prep).** "<b>N</b>o-<b>co</b>de <b>clea</b>ning/<b>profi</b>ling <b>f</b>or <b>anal</b>ysts" → DataBrew. "<b>O</b>ne <b>gove</b>rned <b>works</b>pace <b>f</b>or <b>engin</b>eers, <b>anal</b>ysts <b>a</b>nd <b>scien</b>tists" → SageMaker <b>Unif</b>ied <b>Stu</b>dio. "<b>Prep</b>are <b>da</b>ta <b>f</b>or ML <b>visu</b>ally" → SageMaker <b>Da</b>ta <b>Wran</b>gler.

### Querying data with Athena (skill 3.1.7)

**How Athena works.** <b>Ath</b>ena <b>h</b>as <b>n</b>o <b>serv</b>ers <b>t</b>o <b>man</b>age: <b>y</b>ou <b>sub</b>mit SQL, <b>i</b>t <b>rea</b>ds <b>t</b>he <b>fil</b>es <b>i</b>n S3 (<b>usi</b>ng <b>t</b>he <b>Gl</b>ue <b>cata</b>log <b>t</b>o <b>kn</b>ow <b>the</b>ir <b>lay</b>out) <b>usi</b>ng <b>t</b>he <b>Tri</b>no <b>eng</b>ine, <b>a</b>nd <b>wri</b>tes <b>t</b>he <b>res</b>ult <b>t</b>o <b>a</b>n S3 <b>loca</b>tion. <b>Y</b>ou <b>p</b>ay <b>f</b>or <b>byt</b>es <b>scan</b>ned, <b>s</b>o <b>partit</b>ioning, <b>Parq</b>uet <b>a</b>nd <b>compre</b>ssion <b>dire</b>ctly <b>low</b>er <b>t</b>he <b>bi</b>ll. <b>A</b> **workgroup** <b>i</b>s <b>a</b> <b>conta</b>iner <b>th</b>at <b>appl</b>ies <b>sett</b>ings <b>a</b>nd <b>lim</b>its <b>t</b>o <b>a</b> <b>te</b>am's <b>quer</b>ies (<b>res</b>ult <b>loca</b>tion, <b>encry</b>ption, <b>a</b> <b>c</b>ap <b>o</b>n <b>da</b>ta <b>scan</b>ned, <b>co</b>st <b>ta</b>gs). <b>Ath</b>ena <b>quer</b>ies <b>a</b>re <b>asynch</b>ronous.

- <b>Stan</b>dard SQL ([<b>Tri</b>no](00-data-basics-for-beginners.md#presto-and-trino) <b>eng</b>ine) <b>ov</b>er <b>t</b>he <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log; <b>resu</b>lts <b>writ</b>ten <b>t</b>o <b>a</b>n S3 <b>loca</b>tion (<b>s</b>et <b>p</b>er **workgroup**).
- **Workgroups**: <b>sepa</b>rate <b>tea</b>ms/<b>ap</b>ps, <b>enfo</b>rce <b>res</b>ult <b>loca</b>tion <b>a</b>nd <b>encry</b>ption, **per-query and per-workgroup data scan limits**, <b>co</b>st <b>trac</b>king <b>wi</b>th <b>ta</b>gs.
- **Saved queries**, **prepared statements** (<b>paramet</b>erized <b>quer</b>ies; <b>al</b>so <b>he</b>lp <b>prev</b>ent SQL <b>injec</b>tion), **views**.
- **CREATE TABLE AS SELECT (CTAS)** <b>a</b>nd `INSERT INTO` <b>t</b>o <b>cre</b>ate <b>transf</b>ormed <b>a</b>nd <b>partit</b>ioned <b>tab</b>les.
- **Query result reuse** <b>avo</b>ids <b>resca</b>nning <b>f</b>or <b>repe</b>ated <b>ident</b>ical <b>quer</b>ies.
- **Provisioned capacity** (<b>rese</b>rved <b>Da</b>ta <b>Proce</b>ssing <b>Uni</b>ts [DPUs]) <b>f</b>or <b>predic</b>table <b>concur</b>rency <b>inst</b>ead <b>o</b>f <b>p</b>er-TB <b>pric</b>ing.

**Exam traps (Athena).** "<b>Lim</b>it <b>wh</b>at <b>a</b> <b>te</b>am <b>c</b>an <b>sc</b>an/<b>spe</b>nd" → <b>workg</b>roup <b>da</b>ta <b>usa</b>ge <b>cont</b>rols. "<b>Enfo</b>rce <b>res</b>ult <b>encry</b>ption/<b>loca</b>tion" → <b>workg</b>roup. "<b>Paramet</b>erised <b>quer</b>ies, <b>avo</b>id <b>injec</b>tion" → <b>prep</b>ared <b>state</b>ments. "<b>Sa</b>me <b>que</b>ry <b>repea</b>tedly" → <b>que</b>ry <b>res</b>ult <b>reu</b>se. "<b>Predic</b>table <b>concur</b>rency" → <b>provis</b>ioned <b>capa</b>city. "<b>Wri</b>te <b>transf</b>ormed <b>partit</b>ioned <b>da</b>ta <b>wi</b>th SQL" → CTAS / `INSERT INTO`.

### Automating with Lambda (skill 3.1.8)

**Why Lambda in pipelines.** <b>Lam</b>bda <b>i</b>s <b>t</b>he "<b>sma</b>ll <b>pie</b>ce <b>o</b>f <b>gl</b>ue <b>co</b>de" <b>th</b>at <b>ru</b>ns <b>wh</b>en <b>somet</b>hing <b>happ</b>ens, <b>with</b>out <b>a</b> <b>ser</b>ver. <b>I</b>t <b>rea</b>cts <b>t</b>o <b>eve</b>nts (<b>a</b> <b>fi</b>le <b>land</b>ing, <b>a</b> <b>str</b>eam <b>rec</b>ord, <b>a</b> <b>sche</b>dule), <b>do</b>es <b>a</b> <b>sho</b>rt <b>j</b>ob (<b>vali</b>date, <b>ca</b>ll <b>a</b>n API, <b>sta</b>rt <b>a</b> <b>big</b>ger <b>j</b>ob) <b>a</b>nd <b>disap</b>pears. <b>I</b>t <b>i</b>s <b>t</b>he <b>ans</b>wer <b>wh</b>en <b>t</b>he <b>ta</b>sk <b>i</b>s <b>sma</b>ll, <b>eve</b>nt-<b>dri</b>ven <b>a</b>nd <b>und</b>er 15 <b>minu</b>tes; <b>hea</b>vy <b>transfo</b>rmation <b>belo</b>ngs <b>t</b>o <b>Gl</b>ue/EMR.

<b>Typi</b>cal <b>autom</b>ation <b>patt</b>erns:
- **S3 object created → Lambda**: <b>vali</b>date <b>t</b>he <b>fi</b>le, <b>conv</b>ert [<b>sma</b>ll <b>fil</b>es](00-data-basics-for-beginners.md#small-files-problem), <b>sta</b>rt <b>a</b> <b>Gl</b>ue <b>j</b>ob / <b>St</b>ep <b>Funct</b>ions <b>execu</b>tion.
- **Scheduled Lambda** (EventBridge <b>Sched</b>uler): <b>ca</b>ll <b>a</b>n API, <b>r</b>un <b>housek</b>eeping (<b>e</b>.<b>g</b>., <b>refr</b>esh <b>a</b> <b>materi</b>alized <b>vi</b>ew <b>thro</b>ugh <b>t</b>he <b>Reds</b>hift <b>Da</b>ta API).
- **Stream processing**: [KDS](00-data-basics-for-beginners.md#amazon-kinesis-data-streams)/DynamoDB <b>Stre</b>ams/SQS → <b>Lam</b>bda (<b>s</b>ee <b>t</b>he <b>eve</b>nt <b>sou</b>rce <b>mapp</b>ing <b>sett</b>ings <b>i</b>n <b>Dom</b>ain 1).
- **Glue between steps** <b>ins</b>ide <b>St</b>ep <b>Funct</b>ions.
- <b>Ke</b>ep <b>funct</b>ions <b>sma</b>ll, [<b>idemp</b>otent](00-data-basics-for-beginners.md#idempotent), <b>wi</b>th <b>De</b>ad-<b>Let</b>ter <b>Que</b>ues (DLQs)/<b>o</b>n-<b>fail</b>ure <b>destin</b>ations <b>a</b>nd <b>struc</b>tured <b>logg</b>ing.

**Exam traps (Lambda).** <b>Wo</b>rk <b>ov</b>er 15 <b>minu</b>tes → <b>n</b>ot <b>Lam</b>bda. <b>Fail</b>ures <b>van</b>ish → DLQ / <b>o</b>n-<b>fail</b>ure <b>destin</b>ation. <b>Retr</b>ied <b>eve</b>nts <b>mu</b>st <b>n</b>ot <b>dupli</b>cate <b>out</b>put → <b>idemp</b>otent <b>des</b>ign. <b>Lam</b>bda <b>call</b>ing <b>Reds</b>hift → <b>Da</b>ta API (<b>n</b>o <b>persi</b>stent <b>conne</b>ction).

### Managing events and schedulers (skill 3.1.9)

**What EventBridge is.** EventBridge <b>i</b>s <b>a</b> <b>serve</b>rless **event router**. AWS <b>serv</b>ices <b>a</b>nd <b>yo</b>ur <b>o</b>wn <b>ap</b>ps <b>publ</b>ish *<b>eve</b>nts* (<b>sma</b>ll JSON <b>docum</b>ents <b>say</b>ing "<b>Gl</b>ue <b>j</b>ob <b>X</b> <b>fai</b>led") <b>t</b>o <b>a</b>n **event bus**; **rules** <b>comp</b>are <b>ea</b>ch <b>eve</b>nt <b>t</b>o <b>a</b> <b>patt</b>ern <b>a</b>nd <b>se</b>nd <b>matc</b>hes <b>t</b>o **targets** (<b>Lam</b>bda, <b>St</b>ep <b>Funct</b>ions, SNS...). <b>Th</b>at <b>le</b>ts <b>serv</b>ices <b>rea</b>ct <b>with</b>out <b>know</b>ing <b>abo</b>ut <b>ea</b>ch <b>oth</b>er (<b>loo</b>se <b>coup</b>ling). <b>I</b>ts <b>Sched</b>uler <b>pa</b>rt <b>sta</b>rts <b>targ</b>ets <b>o</b>n <b>a</b> <b>clo</b>ck. <b>Anal</b>ogy: <b>a</b> <b>po</b>st <b>off</b>ice <b>th</b>at <b>sor</b>ts <b>lett</b>ers <b>b</b>y <b>t</b>he <b>addr</b>ess <b>patt</b>ern <b>y</b>ou <b>ga</b>ve <b>i</b>t <b>a</b>nd <b>deli</b>vers <b>cop</b>ies <b>t</b>o <b>whoe</b>ver <b>regis</b>tered.

**Amazon EventBridge building blocks:**

| <b>Compo</b>nent | <b>Purp</b>ose |
|---|---|
| **Event buses** | <b>Defa</b>ult <b>b</b>us (AWS <b>serv</b>ice <b>eve</b>nts), <b>cus</b>tom <b>bus</b>es (<b>yo</b>ur <b>ap</b>ps), <b>part</b>ner <b>bus</b>es (<b>Soft</b>ware <b>a</b>s <b>a</b> <b>Serv</b>ice [SaaS]) |
| **Rules** | <b>Mat</b>ch <b>eve</b>nts <b>b</b>y **event pattern** (<b>sou</b>rce, <b>det</b>ail-<b>ty</b>pe, <b>fie</b>lds) → <b>u</b>p <b>t</b>o 5 <b>targ</b>ets <b>p</b>er <b>ru</b>le |
| **Targets** | <b>Lam</b>bda, <b>St</b>ep <b>Funct</b>ions, <b>Gl</b>ue <b>workf</b>lows, <b>Kine</b>sis, [<b>Sim</b>ple <b>Que</b>ue <b>Serv</b>ice [SQS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>s</b>qs), [<b>Sim</b>ple <b>Notifi</b>cation <b>Serv</b>ice [SNS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>s</b>ns), [<b>Elas</b>tic <b>Conta</b>iner <b>Serv</b>ice [ECS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>e</b>cs-<b>e</b>ks-<b>a</b>nd-<b>farg</b>ate) <b>tas</b>ks, API <b>destin</b>ations… |
| **Scheduler** | <b>Cr</b>on/<b>ra</b>te/<b>o</b>ne-<b>ti</b>me <b>sched</b>ules <b>a</b>t <b>lar</b>ge <b>sca</b>le, <b>wi</b>th <b>ti</b>me <b>zon</b>es, <b>flex</b>ible <b>wind</b>ows, <b>retr</b>ies, <b>De</b>ad-<b>Let</b>ter <b>Que</b>ue (DLQ) |
| **Archive & replay** | <b>Sto</b>re <b>eve</b>nts <b>a</b>nd <b>rep</b>lay <b>th</b>em <b>lat</b>er |
| **Cross-account** | <b>Se</b>nd <b>eve</b>nts <b>t</b>o <b>a</b> <b>b</b>us <b>i</b>n <b>anot</b>her <b>acco</b>unt (<b>cent</b>ral <b>monit</b>oring) |
| **Input transformer** | <b>Resh</b>ape <b>t</b>he <b>eve</b>nt <b>bef</b>ore <b>send</b>ing <b>i</b>t <b>t</b>o <b>t</b>he <b>tar</b>get |

<b>Da</b>ta-<b>pipe</b>line <b>eve</b>nts <b>y</b>ou'll <b>s</b>ee: **Glue Job State Change**, **Glue Crawler State Change**, **[Glue Data Quality](00-data-basics-for-beginners.md#aws-glue-data-quality) evaluation results**, **EMR step status change**, **Step Functions execution status change**, **S3 Object Created**, **Redshift Data API statement status**.

**Exam traps (EventBridge).** <b>O</b>ne <b>eve</b>nt → <b>ma</b>ny <b>targ</b>ets → EventBridge <b>ru</b>le (<b>u</b>p <b>t</b>o 5 <b>targ</b>ets). "<b>Not</b>ify <b>wh</b>en <b>Gl</b>ue <b>j</b>ob <b>fai</b>ls" → <b>ru</b>le <b>o</b>n <b>Gl</b>ue <b>J</b>ob <b>Sta</b>te <b>Cha</b>nge → SNS. <b>Resh</b>ape <b>eve</b>nt <b>bef</b>ore <b>t</b>he <b>tar</b>get → <b>inp</b>ut <b>transf</b>ormer. <b>Rep</b>lay <b>pa</b>st <b>eve</b>nts → <b>arch</b>ive <b>a</b>nd <b>rep</b>lay. <b>Cent</b>ral <b>monit</b>oring <b>i</b>n <b>o</b>ne <b>acco</b>unt → <b>cro</b>ss-<b>acco</b>unt <b>b</b>us. <b>Lar</b>ge-<b>sca</b>le <b>sched</b>ules <b>wi</b>th <b>ti</b>me <b>zon</b>es/<b>retr</b>ies → <b>Sched</b>uler.

---

## Task 3.2: Analyze data by using AWS services

**What this task is about.** <b>Da</b>ta <b>engin</b>eers <b>d</b>o <b>n</b>ot <b>on</b>ly <b>mo</b>ve <b>da</b>ta; <b>th</b>ey <b>mu</b>st <b>che</b>ck <b>i</b>t, <b>expl</b>ore <b>i</b>t <b>a</b>nd <b>ma</b>ke <b>i</b>t <b>usa</b>ble <b>b</b>y <b>anal</b>ysts. <b>Th</b>is <b>ta</b>sk <b>cov</b>ers <b>visual</b>ising <b>da</b>ta (<b>dashb</b>oards), <b>clea</b>ning <b>a</b>nd <b>verif</b>ying <b>i</b>t, <b>writ</b>ing SQL <b>vie</b>ws <b>a</b>nd <b>aggreg</b>ations, <b>explo</b>ring <b>wi</b>th <b>noteb</b>ooks, <b>a</b>nd <b>deci</b>ding <b>betw</b>een <b>alw</b>ays-<b>o</b>n (<b>provis</b>ioned) <b>a</b>nd <b>p</b>ay-<b>p</b>er-<b>u</b>se (<b>serve</b>rless) <b>serv</b>ices.

### Visualizing data (skill 3.2.1)

**What QuickSight is.** <b>Ama</b>zon QuickSight <b>i</b>s AWS's <b>serve</b>rless <b>busi</b>ness-<b>intell</b>igence (BI) <b>to</b>ol: <b>i</b>t <b>conn</b>ects <b>t</b>o <b>da</b>ta, <b>le</b>ts <b>use</b>rs <b>bui</b>ld <b>cha</b>rts <b>a</b>nd <b>dashb</b>oards <b>i</b>n <b>a</b> <b>brow</b>ser, <b>a</b>nd <b>sha</b>res <b>th</b>em (<b>o</b>r <b>emb</b>eds <b>th</b>em <b>i</b>n <b>yo</b>ur <b>a</b>pp) <b>wi</b>th <b>p</b>er-<b>us</b>er <b>acc</b>ess. <b>I</b>ts <b>spe</b>ed <b>tri</b>ck <b>i</b>s **SPICE**, <b>a</b>n <b>i</b>n-<b>mem</b>ory <b>sto</b>re: <b>y</b>ou *<b>imp</b>ort* <b>a</b> <b>co</b>py <b>o</b>f <b>t</b>he <b>da</b>ta <b>on</b>ce (<b>a</b>nd <b>refr</b>esh <b>i</b>t <b>o</b>n <b>a</b> <b>sche</b>dule), <b>a</b>nd <b>dashb</b>oards <b>th</b>en <b>re</b>ad <b>fr</b>om <b>mem</b>ory <b>inst</b>ead <b>o</b>f <b>hamme</b>ring <b>yo</b>ur <b>data</b>base. **Direct query** <b>ski</b>ps <b>t</b>he <b>co</b>py <b>a</b>nd <b>as</b>ks <b>t</b>he <b>sou</b>rce <b>ea</b>ch <b>ti</b>me: <b>alw</b>ays <b>fre</b>sh, <b>b</b>ut <b>slo</b>wer <b>a</b>nd <b>pu</b>ts <b>lo</b>ad <b>o</b>n <b>t</b>he <b>sou</b>rce.

**Amazon QuickSight:**
- <b>Serve</b>rless <b>Busi</b>ness <b>Intell</b>igence (BI): <b>dashb</b>oards, <b>anal</b>yses, <b>pagin</b>ated <b>repo</b>rts, **embedded dashboards** <b>i</b>n <b>ap</b>ps.
- **Super-fast, Parallel, In-memory Calculation Engine (SPICE)**: <b>i</b>n-<b>mem</b>ory <b>eng</b>ine. <b>Imp</b>ort <b>da</b>ta <b>f</b>or <b>fa</b>st, <b>scal</b>able <b>dashb</b>oards; <b>sche</b>dule <b>fu</b>ll <b>o</b>r **incremental refreshes**. **Direct query** <b>hi</b>ts <b>t</b>he <b>sou</b>rce <b>li</b>ve (<b>alw</b>ays <b>fre</b>sh, <b>slo</b>wer, <b>loa</b>ds <b>t</b>he <b>sou</b>rce).
- <b>Da</b>ta <b>sour</b>ces: <b>Ath</b>ena, <b>Reds</b>hift, RDS/<b>Aur</b>ora, S3, OpenSearch, <b>Snowf</b>lake, SaaS…
- **Row-level security (RLS)** <b>a</b>nd <b>col</b>umn-<b>lev</b>el <b>secu</b>rity <b>p</b>er <b>us</b>er/<b>gro</b>up.
- **Amazon Q in QuickSight**: <b>a</b>sk <b>quest</b>ions <b>i</b>n <b>natu</b>ral <b>lang</b>uage, <b>bui</b>ld <b>visu</b>als <b>a</b>nd <b>da</b>ta <b>stor</b>ies.
- <b>Licen</b>sing <b>b</b>y <b>auth</b>ors <b>a</b>nd <b>read</b>ers.

**DataBrew visuals:** <b>prof</b>ile <b>resu</b>lts <b>sh</b>ow <b>col</b>umn <b>distrib</b>utions, <b>miss</b>ing <b>val</b>ues, <b>outl</b>iers, <b>correl</b>ations, <b>whi</b>ch <b>i</b>s <b>qui</b>ck <b>vis</b>ual <b>da</b>ta <b>explor</b>ation <b>bef</b>ore <b>transfo</b>rmation.

**Exam traps (visualisation).** <b>Sl</b>ow <b>dashb</b>oards <b>load</b>ing <b>t</b>he <b>data</b>base → SPICE <b>wi</b>th <b>sched</b>uled/<b>increm</b>ental <b>refr</b>esh. <b>Alw</b>ays-<b>fre</b>sh <b>numb</b>ers → <b>dir</b>ect <b>que</b>ry. <b>Ea</b>ch <b>us</b>er <b>se</b>es <b>on</b>ly <b>the</b>ir <b>ro</b>ws → <b>r</b>ow-<b>lev</b>el <b>secu</b>rity. <b>Emb</b>ed <b>dashb</b>oards <b>i</b>n <b>a</b>n <b>a</b>pp → <b>embe</b>dded <b>analy</b>tics. <b>Natu</b>ral-<b>lang</b>uage <b>quest</b>ions → <b>Ama</b>zon <b>Q</b> <b>i</b>n QuickSight.

### Verifying and cleaning data (skill 3.2.2)

**The idea.** <b>Bef</b>ore <b>trus</b>ting <b>da</b>ta, <b>y</b>ou <b>te</b>st <b>i</b>t: <b>a</b>re <b>the</b>re <b>nul</b>ls, <b>dupli</b>cates, <b>impos</b>sible <b>val</b>ues, <b>misma</b>tched <b>r</b>ow <b>cou</b>nts? <b>Cho</b>ose <b>t</b>he <b>to</b>ol <b>b</b>y <b>w</b>ho <b>i</b>s <b>doi</b>ng <b>i</b>t <b>a</b>nd <b>h</b>ow <b>mu</b>ch <b>da</b>ta <b>the</b>re <b>i</b>s: SQL <b>f</b>or <b>qui</b>ck <b>che</b>cks, <b>Lam</b>bda <b>f</b>or <b>autom</b>ated <b>p</b>er-<b>fi</b>le <b>gat</b>es, <b>noteb</b>ooks <b>f</b>or <b>intera</b>ctive <b>explor</b>ation, <b>Da</b>ta <b>Wran</b>gler/DataBrew <b>f</b>or <b>poi</b>nt-<b>a</b>nd-<b>cli</b>ck.

| <b>To</b>ol | <b>U</b>se |
|---|---|
| **Athena SQL** | <b>Cou</b>nt <b>nul</b>ls, <b>dupli</b>cates (`GROUP BY … HAVING COUNT(*) > 1`), <b>o</b>ut-<b>o</b>f-<b>ran</b>ge <b>val</b>ues, <b>comp</b>are <b>r</b>ow <b>cou</b>nts |
| **Lambda** | <b>Vali</b>date <b>ea</b>ch <b>inco</b>ming <b>fi</b>le/<b>rec</b>ord (<b>sch</b>ema, <b>requ</b>ired <b>fie</b>lds) <b>a</b>nd <b>quara</b>ntine <b>b</b>ad <b>on</b>es |
| **QuickSight** | <b>Sp</b>ot <b>anoma</b>lies <b>visu</b>ally (<b>spi</b>kes, <b>ga</b>ps) |
| **Jupyter notebooks** (SageMaker, EMR <b>Stu</b>dio, <b>Ath</b>ena <b>Spa</b>rk, <b>Unif</b>ied <b>Stu</b>dio) | <b>Intera</b>ctive <b>explor</b>ation <b>wi</b>th <b>pan</b>das/PySpark |
| **SageMaker Data Wrangler** (<b>i</b>n SageMaker <b>Can</b>vas) | <b>Vis</b>ual <b>da</b>ta <b>pr</b>ep <b>f</b>or ML: 300+ <b>trans</b>forms, <b>da</b>ta <b>qual</b>ity <b>a</b>nd <b>insi</b>ghts <b>rep</b>ort, <b>exp</b>ort <b>t</b>o <b>pipel</b>ines |
| **DataBrew / Glue Data Quality** | <b>Ru</b>le-<b>bas</b>ed <b>profi</b>ling <b>a</b>nd <b>valid</b>ation (<b>Ta</b>sk 3.4) |

**Exam traps (cleaning).** <b>Dupli</b>cates → `GROUP BY ... HAVING COUNT(*) > 1`. <b>P</b>er-<b>fi</b>le <b>valid</b>ation <b>ga</b>te → <b>Lam</b>bda. ML <b>da</b>ta <b>pr</b>ep <b>wi</b>th 300+ <b>trans</b>forms → <b>Da</b>ta <b>Wran</b>gler. <b>Ru</b>le-<b>bas</b>ed <b>valid</b>ation → <b>Gl</b>ue <b>Da</b>ta <b>Qual</b>ity / DataBrew.

### SQL in Redshift and Athena (skill 3.2.3)

**Views in plain English.** <b>A</b> *<b>vi</b>ew* <b>i</b>s <b>a</b> <b>sav</b>ed <b>que</b>ry <b>th</b>at <b>loo</b>ks <b>li</b>ke <b>a</b> <b>tab</b>le; <b>i</b>t <b>sto</b>res <b>n</b>o <b>da</b>ta, <b>s</b>o <b>i</b>t <b>i</b>s <b>alw</b>ays <b>curr</b>ent <b>b</b>ut <b>ru</b>ns <b>t</b>he <b>under</b>lying <b>que</b>ry <b>ea</b>ch <b>ti</b>me. <b>A</b> *<b>materi</b>alized <b>vi</b>ew* <b>sto</b>res <b>t</b>he <b>que</b>ry <b>res</b>ult <b>s</b>o <b>i</b>t <b>i</b>s <b>fa</b>st, <b>a</b>nd <b>mu</b>st <b>b</b>e <b>refre</b>shed. <b>A</b> *<b>la</b>te-<b>bind</b>ing <b>vi</b>ew* <b>i</b>s <b>n</b>ot <b>ti</b>ed <b>t</b>o <b>t</b>he <b>under</b>lying <b>tab</b>les <b>a</b>t <b>crea</b>tion, <b>s</b>o <b>t</b>he <b>tab</b>les <b>c</b>an <b>b</b>e <b>drop</b>ped <b>a</b>nd <b>recre</b>ated (<b>requ</b>ired <b>wh</b>en <b>t</b>he <b>vi</b>ew <b>rea</b>ds <b>Spec</b>trum <b>exte</b>rnal <b>tab</b>les).

- <b>Bo</b>th <b>a</b>re <b>Amer</b>ican <b>Nati</b>onal <b>Stand</b>ards <b>Insti</b>tute (ANSI) SQL <b>engi</b>nes: <b>joi</b>ns, <b>Com</b>mon <b>Tab</b>le <b>Expres</b>sions (CTEs), <b>win</b>dow <b>funct</b>ions, `CASE`, <b>aggre</b>gate <b>funct</b>ions.
- **Views**: <b>sav</b>ed <b>quer</b>ies, <b>n</b>o <b>sto</b>red <b>da</b>ta, <b>alw</b>ays <b>curr</b>ent.
- **Materialized views**: <b>sto</b>re <b>resu</b>lts <b>f</b>or <b>spe</b>ed (<b>Reds</b>hift; <b>Ath</b>ena <b>doe</b>sn't <b>ha</b>ve <b>clas</b>sic <b>materi</b>alized <b>vie</b>ws <b>ov</b>er <b>Gl</b>ue <b>tab</b>les, <b>s</b>o <b>u</b>se CTAS <b>f</b>or <b>th</b>at).
- **Redshift late-binding views** (`CREATE VIEW … WITH NO SCHEMA BINDING`): <b>n</b>ot <b>bou</b>nd <b>t</b>o <b>under</b>lying <b>obje</b>cts, <b>s</b>o <b>y</b>ou <b>c</b>an <b>dr</b>op/<b>recr</b>eate <b>tab</b>les <b>with</b>out <b>brea</b>king <b>t</b>he <b>vi</b>ew. **Required for views that reference Spectrum external tables.**
- **Athena views** <b>a</b>re <b>sto</b>red <b>i</b>n <b>t</b>he <b>Gl</b>ue <b>Da</b>ta <b>Cata</b>log <b>a</b>nd <b>c</b>an <b>b</b>e <b>quer</b>ied <b>b</b>y <b>oth</b>er <b>Ath</b>ena <b>use</b>rs.
- <b>Kn</b>ow `CREATE TABLE AS` <b>i</b>n <b>bo</b>th, `UNLOAD` <b>i</b>n <b>bo</b>th (<b>Ath</b>ena <b>al</b>so <b>h</b>as `UNLOAD` <b>t</b>o <b>wri</b>te <b>que</b>ry <b>resu</b>lts <b>i</b>n [<b>Parq</b>uet](00-data-basics-for-beginners.md#parquet)/[<b>Optim</b>ized <b>R</b>ow <b>Colu</b>mnar [ORC]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>o</b>rc)/JSON).

**Exam traps (SQL).** <b>Vi</b>ew <b>ov</b>er <b>Spec</b>trum <b>tab</b>les → <b>la</b>te-<b>bind</b>ing <b>vi</b>ew (`WITH NO SCHEMA BINDING`). <b>Ath</b>ena <b>lac</b>ks <b>clas</b>sic <b>materi</b>alized <b>vie</b>ws → CTAS <b>f</b>or <b>precom</b>puted <b>resu</b>lts. <b>Ath</b>ena <b>vie</b>ws <b>a</b>re <b>sto</b>red <b>i</b>n <b>t</b>he <b>Gl</b>ue <b>cata</b>log.

### Athena notebooks with Apache Spark (skill 3.2.4)

**What it is.** <b>Somet</b>imes SQL <b>i</b>s <b>n</b>ot <b>eno</b>ugh (<b>cus</b>tom <b>Pyt</b>hon <b>log</b>ic, <b>mach</b>ine-<b>lear</b>ning <b>libra</b>ries, <b>itera</b>tive <b>explor</b>ation). <b>Ath</b>ena <b>f</b>or <b>Apa</b>che <b>Spa</b>rk <b>giv</b>es <b>y</b>ou <b>a</b> <b>note</b>book <b>i</b>n <b>t</b>he <b>Ath</b>ena <b>cons</b>ole <b>whe</b>re <b>y</b>ou <b>wri</b>te PySpark <b>agai</b>nst <b>yo</b>ur <b>la</b>ke <b>da</b>ta; <b>t</b>he <b>Spa</b>rk <b>sess</b>ion <b>i</b>s <b>star</b>ted <b>f</b>or <b>y</b>ou <b>i</b>n <b>abo</b>ut <b>a</b> <b>sec</b>ond <b>a</b>nd <b>y</b>ou <b>p</b>ay <b>on</b>ly <b>whi</b>le <b>co</b>de <b>ru</b>ns. <b>A</b> *<b>Jupy</b>ter <b>note</b>book* <b>i</b>s <b>a</b> <b>docu</b>ment <b>th</b>at <b>mix</b>es <b>co</b>de <b>cel</b>ls, <b>the</b>ir <b>out</b>put <b>a</b>nd <b>not</b>es.

- **Amazon Athena for Apache Spark**: <b>intera</b>ctive **Jupyter-compatible notebooks** <b>i</b>n <b>t</b>he <b>Ath</b>ena <b>cons</b>ole; <b>a</b> <b>Spa</b>rk <b>sess</b>ion <b>sta</b>rts <b>i</b>n <b>abo</b>ut <b>a</b> <b>sec</b>ond, <b>wi</b>th <b>n</b>o <b>clus</b>ters <b>t</b>o <b>confi</b>gure.
- <b>Us</b>es <b>a</b> **Spark-enabled workgroup**; <b>bil</b>led <b>b</b>y **Data Processing Unit hour (DPU-hour)** <b>o</b>f <b>sess</b>ion <b>u</b>se.
- <b>U</b>se <b>f</b>or <b>explor</b>atory PySpark <b>o</b>n <b>la</b>ke <b>da</b>ta (<b>comp</b>lex <b>transfor</b>mations, <b>Pyt</b>hon <b>libra</b>ries) <b>wh</b>en SQL <b>alo</b>ne <b>i</b>sn't <b>eno</b>ugh.

**Exam traps (Spark notebooks).** "<b>Intera</b>ctive PySpark <b>o</b>n <b>la</b>ke <b>da</b>ta, <b>n</b>o <b>clus</b>ter" → <b>Ath</b>ena <b>f</b>or <b>Apa</b>che <b>Spa</b>rk (<b>bil</b>led <b>i</b>n DPU-<b>hou</b>rs, <b>Spa</b>rk-<b>enab</b>led <b>workg</b>roup).

### Provisioned vs serverless trade-offs (skill 3.2.5)

**The trade-off.** **Provisioned** <b>i</b>s <b>li</b>ke <b>own</b>ing <b>a</b> <b>c</b>ar: <b>fix</b>ed <b>co</b>st <b>whet</b>her <b>y</b>ou <b>dri</b>ve <b>o</b>r <b>n</b>ot, <b>chea</b>pest <b>p</b>er <b>mi</b>le <b>i</b>f <b>y</b>ou <b>dri</b>ve <b>const</b>antly, <b>fu</b>ll <b>cont</b>rol. **Serverless** <b>i</b>s <b>li</b>ke <b>a</b> <b>ta</b>xi: <b>y</b>ou <b>p</b>ay <b>p</b>er <b>ri</b>de, <b>noth</b>ing <b>id</b>le, <b>n</b>o <b>mainte</b>nance, <b>b</b>ut <b>expen</b>sive <b>i</b>f <b>y</b>ou <b>ri</b>de <b>a</b>ll <b>d</b>ay. <b>S</b>o <b>t</b>he <b>deci</b>ding <b>fac</b>tor <b>i</b>s *<b>utilis</b>ation*: <b>ste</b>ady <b>a</b>nd <b>hi</b>gh → <b>provis</b>ioned (<b>wi</b>th <b>reserv</b>ations); <b>spi</b>ky, <b>occas</b>ional <b>o</b>r <b>unkn</b>own → <b>serve</b>rless.

| | <b>Provis</b>ioned (<b>Reds</b>hift RA3 <b>clus</b>ter, EMR <b>o</b>n EC2, [<b>Mana</b>ged <b>Strea</b>ming <b>f</b>or <b>Apa</b>che <b>Kaf</b>ka [MSK]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>m</b>sk) <b>provis</b>ioned, [DynamoDB](00-data-basics-for-beginners.md#amazon-dynamodb) <b>provis</b>ioned, <b>Kine</b>sis <b>Da</b>ta <b>Stre</b>ams [KDS] <b>provis</b>ioned) | <b>Serve</b>rless (<b>Reds</b>hift <b>Serve</b>rless, <b>Ath</b>ena, EMR <b>Serve</b>rless, <b>Gl</b>ue, MSK <b>Serve</b>rless, DynamoDB <b>o</b>n-<b>dem</b>and, KDS <b>o</b>n-<b>dem</b>and, <b>Lam</b>bda) |
|---|---|---|
| <b>Co</b>st <b>mod</b>el | <b>P</b>ay <b>f</b>or <b>capa</b>city <b>whet</b>her <b>us</b>ed <b>o</b>r <b>n</b>ot; **cheaper at steady, high utilization** (<b>a</b>nd <b>wi</b>th <b>reserv</b>ations) | <b>P</b>ay <b>p</b>er <b>u</b>se; **cheaper for spiky, intermittent, unpredictable** <b>workl</b>oads |
| <b>Opera</b>tions | <b>Y</b>ou <b>si</b>ze, <b>sca</b>le, <b>somet</b>imes <b>pat</b>ch | <b>N</b>o <b>capa</b>city <b>plan</b>ning |
| <b>Perfor</b>mance <b>cont</b>rol | <b>Fu</b>ll <b>tun</b>ing (<b>inst</b>ance <b>typ</b>es, <b>conf</b>igs) | <b>Few</b>er <b>kno</b>bs; <b>poss</b>ible <b>co</b>ld <b>sta</b>rts / <b>scal</b>ing <b>ra</b>mp |
| <b>Predict</b>ability | <b>Predic</b>table <b>co</b>st <b>a</b>nd <b>perfor</b>mance | <b>Co</b>st <b>var</b>ies <b>wi</b>th <b>usa</b>ge |

> <b>Ru</b>le: **steady 24/7 load** → <b>provis</b>ioned (+ <b>Rese</b>rved <b>Insta</b>nces/<b>Savi</b>ngs <b>Pla</b>ns). **Unpredictable or occasional load, least ops** → <b>serve</b>rless.

**Exam traps (provisioned vs serverless).** "<b>Ste</b>ady 24/7 <b>lo</b>ad" → <b>provis</b>ioned + <b>reserv</b>ations. "<b>Spi</b>ky, <b>unpredi</b>ctable, <b>lea</b>st <b>o</b>ps" → <b>serve</b>rless (<b>Reds</b>hift <b>Serve</b>rless, EMR <b>Serve</b>rless, DynamoDB/KDS <b>o</b>n-<b>dem</b>and).

### Aggregation, rolling averages, grouping, pivoting (skill 3.2.6)

**What these terms mean.** *<b>Aggreg</b>ation* <b>colla</b>pses <b>ma</b>ny <b>ro</b>ws <b>in</b>to <b>o</b>ne <b>num</b>ber (<b>tot</b>al <b>sal</b>es). *<b>Grou</b>ping* <b>do</b>es <b>th</b>at <b>p</b>er <b>cate</b>gory (<b>tot</b>al <b>p</b>er <b>reg</b>ion). <b>A</b> *<b>roll</b>ing (<b>mov</b>ing) <b>aver</b>age* <b>aver</b>ages <b>a</b> <b>slid</b>ing <b>win</b>dow (<b>t</b>he <b>la</b>st 7 <b>da</b>ys) <b>t</b>o <b>smo</b>oth <b>noi</b>se; <b>i</b>t <b>us</b>es <b>a</b> **window function**, <b>whi</b>ch <b>calcu</b>lates <b>acr</b>oss <b>rela</b>ted <b>ro</b>ws *<b>with</b>out <b>colla</b>psing <b>th</b>em*. *<b>Pivo</b>ting* <b>rota</b>tes <b>ro</b>ws <b>in</b>to <b>colu</b>mns (<b>o</b>ne <b>col</b>umn <b>p</b>er <b>quar</b>ter). <b>T</b>he <b>exam</b>ples <b>bel</b>ow <b>sh</b>ow <b>ea</b>ch <b>patt</b>ern; <b>re</b>ad <b>th</b>em <b>a</b>s <b>templ</b>ates.

```sql
-- Aggregation + grouping
SELECT region, product, SUM(sales) AS total_sales, COUNT(*) AS orders
FROM sales
GROUP BY region, product
HAVING SUM(sales) > 10000;

-- Subtotals and grand totals in one query
SELECT region, product, SUM(sales)
FROM sales
GROUP BY ROLLUP (region, product);   -- also CUBE, GROUPING SETS

-- 7-day rolling (moving) average with a window function
SELECT sale_date,
       daily_sales,
       AVG(daily_sales) OVER (ORDER BY sale_date
                              ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS avg_7d
FROM daily_totals;

-- Pivot rows into columns (portable CASE method)
SELECT product,
       SUM(CASE WHEN quarter = 'Q1' THEN sales END) AS q1,
       SUM(CASE WHEN quarter = 'Q2' THEN sales END) AS q2
FROM sales
GROUP BY product;
-- Redshift also supports PIVOT / UNPIVOT syntax.

-- Deduplicate: keep the latest row per key
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY updated_at DESC) AS rn
  FROM orders) t
WHERE rn = 1;
```

| <b>Te</b>rm | <b>Mean</b>ing |
|---|---|
| **Aggregation** | <b>Summar</b>izing <b>ma</b>ny <b>ro</b>ws <b>in</b>to <b>o</b>ne <b>val</b>ue (SUM, AVG, COUNT, MIN, MAX) |
| **Grouping** | <b>Aggreg</b>ating <b>p</b>er <b>cate</b>gory (`GROUP BY`), <b>filte</b>ring <b>gro</b>ups <b>wi</b>th `HAVING` |
| **Rolling average** | <b>Aver</b>age <b>ov</b>er <b>a</b> <b>mov</b>ing <b>win</b>dow <b>o</b>f <b>ro</b>ws/<b>ti</b>me, <b>whi</b>ch <b>smoo</b>ths <b>fluctu</b>ations |
| **Pivoting** | <b>Turn</b>ing <b>r</b>ow <b>val</b>ues <b>in</b>to <b>colu</b>mns (<b>unpi</b>vot <b>do</b>es <b>t</b>he <b>reve</b>rse) |

**Exam traps (SQL patterns).** <b>Roll</b>ing <b>aver</b>age → <b>win</b>dow <b>func</b>tion <b>wi</b>th `ROWS BETWEEN n PRECEDING AND CURRENT ROW`. <b>Subto</b>tals <b>a</b>nd <b>gra</b>nd <b>tot</b>al → `ROLLUP` / `CUBE` / `GROUPING SETS`. <b>Lat</b>est <b>r</b>ow <b>p</b>er <b>k</b>ey → `ROW_NUMBER() ... WHERE rn = 1`. <b>Ro</b>ws <b>t</b>o <b>colu</b>mns → `CASE` <b>piv</b>ot <b>o</b>r <b>Reds</b>hift `PIVOT`.

---

## Task 3.3: Maintain and monitor data pipelines

**What it is about.** <b>A</b> <b>pipe</b>line <b>i</b>n <b>produ</b>ction <b>fai</b>ls <b>i</b>n <b>bor</b>ing <b>wa</b>ys <b>a</b>t <b>inconv</b>enient <b>tim</b>es: <b>a</b> <b>fi</b>le <b>arri</b>ves <b>malfo</b>rmed, <b>a</b> <b>j</b>ob <b>ru</b>ns <b>o</b>ut <b>o</b>f <b>mem</b>ory, <b>a</b> <b>permi</b>ssion <b>chan</b>ges. <b>Ta</b>sk 3.3 <b>as</b>ks <b>h</b>ow <b>y</b>ou *<b>s</b>ee* <b>wh</b>at <b>i</b>s <b>happe</b>ning (<b>lo</b>gs, <b>metr</b>ics), *<b>pro</b>ve* <b>wh</b>at <b>happ</b>ened (<b>aud</b>it <b>tra</b>ils), <b>g</b>et *<b>to</b>ld* <b>wh</b>en <b>somet</b>hing <b>bre</b>aks (<b>ale</b>rts) <b>a</b>nd *<b>f</b>ix* <b>sl</b>ow <b>o</b>r <b>fail</b>ing <b>jo</b>bs. <b>Reme</b>mber <b>t</b>he <b>thr</b>ee <b>pill</b>ars <b>o</b>f <b>observa</b>bility: **logs** (<b>wh</b>at <b>happ</b>ened, <b>a</b>s <b>te</b>xt), **metrics** (<b>numb</b>ers <b>ov</b>er <b>ti</b>me) <b>a</b>nd **traces** (<b>t</b>he <b>pa</b>th <b>o</b>f <b>o</b>ne <b>requ</b>est <b>acr</b>oss <b>serv</b>ices).

### Logging and monitoring building blocks (skills 3.3.1, 3.3.2, 3.3.5, 3.3.7)

**Which service answers which question.** *CloudTrail* <b>answ</b>ers "**who** <b>cal</b>led <b>whi</b>ch AWS API, <b>wh</b>en <b>a</b>nd <b>fr</b>om <b>whe</b>re?" (<b>a</b>n <b>aud</b>it <b>l</b>og <b>o</b>f <b>acti</b>ons <b>o</b>n <b>yo</b>ur <b>acco</b>unt). *CloudWatch <b>Lo</b>gs* <b>answ</b>ers "<b>wh</b>at <b>d</b>id <b>m</b>y <b>applic</b>ation <b>o</b>r <b>j</b>ob <b>pri</b>nt?" *CloudWatch <b>metr</b>ics <b>a</b>nd <b>ala</b>rms* <b>ans</b>wer "<b>h</b>ow <b>i</b>s <b>i</b>t <b>doi</b>ng, <b>a</b>nd <b>te</b>ll <b>m</b>e <b>wh</b>en <b>i</b>t <b>i</b>s <b>b</b>ad". *AWS <b>Con</b>fig* <b>answ</b>ers "<b>wh</b>at <b>d</b>id <b>th</b>is <b>reso</b>urce's <b>configu</b>ration <b>lo</b>ok <b>li</b>ke, <b>a</b>nd <b>do</b>es <b>i</b>t <b>com</b>ply <b>wi</b>th <b>rul</b>es?" <b>D</b>o <b>n</b>ot <b>m</b>ix <b>th</b>em <b>u</b>p: "<b>w</b>ho <b>dele</b>ted <b>t</b>he <b>tab</b>le" <b>i</b>s CloudTrail; "<b>w</b>hy <b>d</b>id <b>t</b>he <b>Gl</b>ue <b>j</b>ob <b>cra</b>sh" <b>i</b>s CloudWatch <b>Lo</b>gs.

**Management events vs data events.** CloudTrail <b>separ</b>ates <b>cont</b>rol-<b>pla</b>ne <b>acti</b>ons (<b>cre</b>ate <b>buc</b>ket, <b>cha</b>nge <b>pol</b>icy, <b>sta</b>rt <b>Gl</b>ue <b>j</b>ob: *<b>manag</b>ement <b>eve</b>nts*, <b>reco</b>rded <b>b</b>y <b>defa</b>ult <b>f</b>or 90 <b>da</b>ys) <b>fr</b>om <b>hi</b>gh-<b>vol</b>ume <b>da</b>ta-<b>pla</b>ne <b>acti</b>ons (<b>re</b>ad <b>a</b>n S3 <b>obj</b>ect, <b>inv</b>oke <b>Lam</b>bda: *<b>da</b>ta <b>eve</b>nts*, <b>o</b>ff <b>b</b>y <b>defa</b>ult <b>a</b>nd <b>ext</b>ra <b>co</b>st). <b>A</b> **trail** <b>deli</b>vers <b>eve</b>nts <b>t</b>o S3 <b>f</b>or <b>lo</b>ng-<b>te</b>rm <b>stor</b>age; <b>a</b>n **organization trail** <b>cov</b>ers <b>eve</b>ry <b>acco</b>unt; **log file integrity validation** <b>mak</b>es <b>tampe</b>ring <b>detec</b>table.

| <b>Serv</b>ice | <b>Wh</b>at <b>i</b>t <b>reco</b>rds | <b>Ex</b>am <b>u</b>se |
|---|---|---|
| **AWS CloudTrail** | **API calls**: <b>w</b>ho, <b>wh</b>at, <b>wh</b>en, <b>fr</b>om <b>whe</b>re. **Management events** <b>o</b>n <b>b</b>y <b>defa</b>ult (90-<b>d</b>ay <b>eve</b>nt <b>hist</b>ory); **data events** (S3 <b>obj</b>ect-<b>lev</b>el, <b>Lam</b>bda <b>invo</b>kes, DynamoDB <b>ite</b>ms…) <b>mu</b>st <b>b</b>e <b>enab</b>led <b>a</b>nd <b>co</b>st <b>ext</b>ra | <b>Aud</b>its: "<b>w</b>ho <b>dele</b>ted <b>t</b>he <b>tab</b>le / <b>chan</b>ged <b>t</b>he <b>buc</b>ket <b>pol</b>icy / <b>r</b>an <b>t</b>he <b>Gl</b>ue <b>j</b>ob?" <b>U</b>se **trails** <b>t</b>o S3 <b>f</b>or <b>lo</b>ng-<b>te</b>rm <b>reten</b>tion, <b>a</b>n **organization trail** <b>f</b>or <b>a</b>ll <b>acco</b>unts, **log file integrity validation** <b>t</b>o <b>pro</b>ve <b>lo</b>gs <b>wer</b>en't <b>alte</b>red |
| **CloudTrail Lake** | <b>Mana</b>ged <b>eve</b>nt <b>da</b>ta <b>sto</b>re <b>wi</b>th SQL <b>quer</b>ies <b>ov</b>er CloudTrail (<b>a</b>nd <b>oth</b>er) <b>eve</b>nts, <b>lo</b>ng <b>reten</b>tion | <b>Centra</b>lized <b>aud</b>it <b>quer</b>ies <b>with</b>out <b>buil</b>ding <b>Ath</b>ena <b>tab</b>les |
| **Amazon CloudWatch Logs** | <b>Applic</b>ation <b>a</b>nd <b>serv</b>ice <b>lo</b>gs (<b>Lam</b>bda, <b>Gl</b>ue, EMR, MWAA, <b>St</b>ep <b>Funct</b>ions, API <b>Gate</b>way, [<b>Virt</b>ual <b>Priv</b>ate <b>Clo</b>ud [VPC]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ama</b>zon-<b>v</b>pc) <b>Fl</b>ow <b>Lo</b>gs) | <b>Debug</b>ging, <b>met</b>ric <b>filt</b>ers, <b>subscri</b>ptions |
| **Amazon CloudWatch metrics + alarms** | <b>Nume</b>ric <b>ti</b>me <b>ser</b>ies (<b>Gl</b>ue <b>j</b>ob <b>metr</b>ics, KDS IteratorAge, <b>Reds</b>hift <b>Cent</b>ral <b>Proce</b>ssing <b>Un</b>it [CPU], DynamoDB <b>throt</b>tles) | <b>Ale</b>rts <b>a</b>nd <b>dashb</b>oards |
| **[AWS Config](00-data-basics-for-beginners.md#aws-config)** | <b>Reso</b>urce <b>configu</b>ration <b>hist</b>ory <b>a</b>nd <b>compl</b>iance | "<b>Wh</b>at <b>chan</b>ged <b>o</b>n <b>th</b>is <b>buc</b>ket/<b>clus</b>ter?" (<b>Dom</b>ain 4) |
| **Redshift audit logging** | **Connection log**, **user log**, **user activity log** (<b>eve</b>ry <b>que</b>ry) <b>t</b>o S3 <b>o</b>r CloudWatch <b>Lo</b>gs | <b>Data</b>base-<b>lev</b>el <b>aud</b>it |
| **S3 server access logs** | <b>Requ</b>ests <b>t</b>o <b>a</b> <b>buc</b>ket (<b>be</b>st <b>eff</b>ort) | <b>Acc</b>ess <b>anal</b>ysis, <b>chea</b>per <b>th</b>an <b>da</b>ta <b>eve</b>nts <b>f</b>or <b>hi</b>gh <b>vol</b>ume |
| **EMR logs** | <b>St</b>ep, <b>applic</b>ation ([<b>Y</b>et <b>Anot</b>her <b>Reso</b>urce <b>Negot</b>iator [YARN]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>ya</b>rn), <b>Spa</b>rk) <b>a</b>nd <b>no</b>de <b>lo</b>gs <b>arch</b>ived <b>t</b>o S3 | <b>Debug</b>ging <b>clus</b>ter <b>jo</b>bs |

**CloudWatch Logs configuration and automation (skill 3.3.7):**
- **Log groups** (<b>p</b>er <b>a</b>pp/<b>j</b>ob) <b>a</b>nd **log streams**; <b>s</b>et **retention** <b>p</b>er <b>l</b>og <b>gro</b>up (<b>nev</b>er <b>exp</b>ire <b>b</b>y <b>defa</b>ult, <b>whi</b>ch <b>cos</b>ts <b>mon</b>ey).
- **Metric filters**: <b>tu</b>rn <b>l</b>og <b>patt</b>erns (<b>e</b>.<b>g</b>., `"ERROR"`) <b>in</b>to <b>metr</b>ics → <b>ala</b>rms.
- **Subscription filters**: <b>str</b>eam <b>lo</b>gs <b>i</b>n <b>re</b>al <b>ti</b>me <b>t</b>o <b>Lam</b>bda, **[Firehose](00-data-basics-for-beginners.md#amazon-data-firehose)** (→ S3/OpenSearch), <b>Kine</b>sis, <b>o</b>r OpenSearch.
- **Export** <b>t</b>o S3 <b>f</b>or <b>arch</b>ive <b>a</b>nd <b>Ath</b>ena <b>anal</b>ysis.
- **CloudWatch agent** <b>f</b>or EC2/<b>o</b>n-<b>pr</b>em <b>l</b>og <b>colle</b>ction; <b>embe</b>dded <b>met</b>ric <b>for</b>mat <b>f</b>or <b>cus</b>tom <b>metr</b>ics <b>fr</b>om <b>lo</b>gs.
- **Glue continuous logging** <b>stre</b>ams <b>dri</b>ver/<b>exec</b>utor <b>lo</b>gs <b>i</b>n <b>re</b>al <b>ti</b>me <b>dur</b>ing <b>a</b> <b>r</b>un.
- <b>Encr</b>ypt <b>l</b>og <b>gro</b>ups <b>wi</b>th [<b>K</b>ey <b>Manag</b>ement <b>Serv</b>ice [KMS]](00-<b>da</b>ta-<b>bas</b>ics-<b>f</b>or-<b>begin</b>ners.<b>m</b>d#<b>a</b>ws-<b>k</b>ms). <b>Auto</b>mate <b>l</b>og <b>gro</b>up <b>crea</b>tion <b>a</b>nd <b>reten</b>tion <b>wi</b>th <b>Infrast</b>ructure <b>a</b>s <b>Co</b>de (IaC).

**Exam traps (logging).** "<b>W</b>ho <b>dele</b>ted/<b>chan</b>ged <b>i</b>t?" → CloudTrail; S3 <b>obj</b>ect-<b>lev</b>el <b>nee</b>ds <b>da</b>ta <b>eve</b>nts. "<b>Pro</b>ve <b>lo</b>gs <b>we</b>re <b>n</b>ot <b>alte</b>red" → <b>integ</b>rity <b>valid</b>ation. "<b>Lo</b>gs <b>fr</b>om <b>a</b>ll <b>acco</b>unts" → <b>organi</b>zation <b>tra</b>il. "SQL <b>ov</b>er CloudTrail, <b>n</b>o <b>tab</b>les" → CloudTrail <b>La</b>ke. "<b>Prev</b>ious <b>configu</b>ration / <b>compl</b>iance" → AWS <b>Con</b>fig. <b>L</b>og <b>gro</b>ups <b>nev</b>er <b>exp</b>ire <b>b</b>y <b>defa</b>ult → <b>s</b>et <b>reten</b>tion. "ERROR <b>lin</b>es → <b>ale</b>rt" → <b>met</b>ric <b>fil</b>ter + <b>ala</b>rm + SNS. "<b>Str</b>eam <b>lo</b>gs <b>t</b>o S3/OpenSearch <b>li</b>ve" → <b>subscr</b>iption <b>fil</b>ter → <b>Fire</b>hose.

### Alerts (skill 3.3.3)

**How alerting is wired.** <b>A</b>n <b>ale</b>rt <b>nee</b>ds <b>a</b> *<b>sig</b>nal* <b>a</b>nd <b>a</b> *<b>destin</b>ation*. <b>Sign</b>als <b>a</b>re CloudWatch <b>ala</b>rms (<b>a</b> <b>met</b>ric <b>cros</b>ses <b>a</b> <b>thres</b>hold), EventBridge <b>rul</b>es (<b>a</b> <b>serv</b>ice <b>sta</b>te-<b>cha</b>nge <b>eve</b>nt) <b>o</b>r <b>met</b>ric <b>filt</b>ers (<b>a</b> <b>l</b>og <b>patt</b>ern <b>beco</b>mes <b>a</b> <b>met</b>ric). <b>T</b>he <b>destin</b>ation <b>i</b>s <b>alm</b>ost <b>alw</b>ays <b>a</b>n **SNS topic** <b>th</b>at <b>fa</b>ns <b>o</b>ut <b>t</b>o <b>ema</b>il, <b>ch</b>at <b>o</b>r <b>a</b>n <b>o</b>n-<b>ca</b>ll <b>to</b>ol. <b>T</b>he <b>diag</b>ram <b>lis</b>ts <b>t</b>he <b>com</b>mon <b>reci</b>pes.

```
Glue job FAILED ──► EventBridge rule (Glue Job State Change, state=FAILED) ──► SNS topic ──► email / chat / on-call
KDS IteratorAge > 60s ──► CloudWatch alarm ──► SNS
Log pattern "OutOfMemoryError" ──► metric filter ──► alarm ──► SNS
Step Functions Catch ──► SNS publish task
Glue Data Quality score < threshold ──► EventBridge ──► SNS / Lambda (quarantine data)
```

### Troubleshooting performance (skills 3.3.4, 3.3.6)

**General method.** (1) <b>Fi</b>nd <b>t</b>he <b>bottl</b>eneck: <b>i</b>s <b>t</b>he <b>j</b>ob <b>wait</b>ing <b>o</b>n <b>I</b>/<b>O</b> (<b>read</b>ing <b>t</b>oo <b>mu</b>ch <b>o</b>r <b>t</b>oo <b>ma</b>ny <b>sma</b>ll <b>fil</b>es), CPU/<b>mem</b>ory, <b>netw</b>ork <b>shuf</b>fles, <b>a</b> <b>lo</b>ck, <b>o</b>r <b>a</b> <b>thro</b>ttle? (2) <b>Lo</b>ok <b>a</b>t <b>t</b>he <b>rig</b>ht <b>evid</b>ence <b>f</b>or <b>t</b>he <b>serv</b>ice: <b>Spa</b>rk UI <b>f</b>or <b>Gl</b>ue/EMR, `EXPLAIN` <b>a</b>nd <b>sys</b>tem <b>tab</b>les <b>f</b>or <b>Reds</b>hift, <b>que</b>ry <b>stati</b>stics <b>f</b>or <b>Ath</b>ena, `IteratorAge` <b>f</b>or <b>Kine</b>sis <b>consu</b>mers. (3) <b>App</b>ly <b>t</b>he <b>stan</b>dard <b>f</b>ix <b>f</b>or <b>th</b>at <b>bottl</b>eneck: <b>big</b>ger <b>o</b>r <b>mo</b>re <b>work</b>ers, <b>bet</b>ter <b>ke</b>ys/<b>parti</b>tions, <b>few</b>er <b>a</b>nd <b>lar</b>ger <b>fil</b>es, <b>colu</b>mnar <b>form</b>ats.

**AWS Glue:**
- **Job run insights**: <b>poi</b>nts <b>t</b>o <b>t</b>he <b>fail</b>ing <b>li</b>ne <b>a</b>nd <b>sugg</b>ests <b>cau</b>ses.
- **Glue metrics / observability metrics** <b>i</b>n CloudWatch: <b>wor</b>ker <b>utiliz</b>ation, <b>mem</b>ory, <b>shuf</b>fle, <b>sk</b>ew. <b>Lo</b>ok <b>f</b>or <b>id</b>le <b>execu</b>tors (<b>ov</b>er-<b>provis</b>ioned) <b>o</b>r <b>mem</b>ory <b>ne</b>ar <b>lim</b>it.
- **Spark User Interface [UI]** (<b>ena</b>ble <b>eve</b>nt <b>lo</b>gs <b>t</b>o S3): <b>sta</b>ges, <b>tas</b>ks, <b>sk</b>ew (<b>o</b>ne <b>ta</b>sk <b>f</b>ar <b>lon</b>ger <b>th</b>an <b>t</b>he <b>re</b>st), <b>shuf</b>fle <b>spi</b>ll.
- <b>Typi</b>cal <b>fix</b>es: <b>big</b>ger <b>wor</b>ker <b>typ</b>es, <b>Au</b>to <b>Scal</b>ing, <b>repart</b>ition/<b>salt</b>ing, <b>push</b>down <b>predi</b>cates, <b>fi</b>le <b>grou</b>ping, <b>bookm</b>arks, <b>few</b>er <b>Us</b>er-<b>Defi</b>ned <b>Funct</b>ions (UDFs).

**Amazon EMR:**
- <b>Lo</b>gs <b>i</b>n S3 (<b>ena</b>ble <b>a</b>t <b>clus</b>ter <b>crea</b>tion), <b>Spa</b>rk <b>Hist</b>ory <b>Ser</b>ver, YARN ResourceManager UI, CloudWatch EMR <b>metr</b>ics (`YARNMemoryAvailablePercentage`, `ContainerPending`, `HDFSUtilization`).
- <b>Fix</b>es: <b>mana</b>ged <b>scal</b>ing, <b>mo</b>re/<b>lar</b>ger <b>ta</b>sk <b>nod</b>es, <b>tu</b>ne <b>execu</b>tors/<b>parti</b>tions, <b>mo</b>ve <b>da</b>ta <b>t</b>o S3 <b>t</b>o <b>deco</b>uple.
- <b>Sp</b>ot <b>interru</b>ptions: <b>u</b>se <b>Sp</b>ot <b>on</b>ly <b>f</b>or <b>ta</b>sk <b>nod</b>es; <b>inst</b>ance <b>fle</b>ets <b>wi</b>th <b>divers</b>ified <b>typ</b>es.

**Amazon Redshift:**
- **`EXPLAIN`** <b>pl</b>an: <b>wat</b>ch <b>f</b>or `DS_BCAST_INNER` / `DS_DIST_BOTH` (<b>da</b>ta <b>redistr</b>ibution → <b>po</b>or <b>di</b>st <b>ke</b>ys), <b>nes</b>ted <b>lo</b>op <b>joi</b>ns (<b>miss</b>ing <b>jo</b>in <b>condi</b>tion).
- <b>Sys</b>tem <b>vie</b>ws: `SYS_QUERY_HISTORY`, `STL_ALERT_EVENT_LOG` (<b>miss</b>ing <b>sta</b>ts, <b>nes</b>ted <b>loo</b>ps), `SVL_QUERY_SUMMARY` (<b>di</b>sk-<b>bas</b>ed <b>ste</b>ps = <b>n</b>ot <b>eno</b>ugh <b>mem</b>ory), `SVV_TABLE_INFO` (<b>sk</b>ew, <b>unso</b>rted %, stats_off).
- <b>Fix</b>es: <b>bet</b>ter <b>di</b>st/<b>so</b>rt <b>ke</b>ys, `ANALYZE` (<b>sta</b>ts), `VACUUM` (<b>so</b>rt/<b>recl</b>aim), <b>Work</b>load <b>Manag</b>ement (WLM) <b>que</b>ues/<b>prior</b>ities, <b>concur</b>rency <b>scal</b>ing, <b>materi</b>alized <b>vie</b>ws, <b>Advi</b>sor <b>recommen</b>dations.

**Amazon Athena:**
- <b>U</b>se <b>que</b>ry <b>sta</b>ts (<b>da</b>ta <b>scan</b>ned, <b>plan</b>ning <b>v</b>s <b>execu</b>tion <b>ti</b>me) <b>a</b>nd `EXPLAIN ANALYZE`.
- <b>Fix</b>es: <b>parti</b>tions/<b>proje</b>ction, <b>Parq</b>uet + <b>compre</b>ssion, <b>few</b>er <b>a</b>nd <b>lar</b>ger <b>fil</b>es, <b>sel</b>ect <b>on</b>ly <b>nee</b>ded <b>colu</b>mns, <b>p</b>ut <b>t</b>he **larger table on the left side of a JOIN**, <b>avo</b>id <b>hu</b>ge `ORDER BY` <b>with</b>out `LIMIT`, <b>u</b>se <b>approx</b>imate <b>funct</b>ions (`approx_distinct`).

**Kinesis / Lambda:** <b>ris</b>ing `IteratorAge` → <b>consu</b>mers <b>sl</b>ow (<b>incr</b>ease <b>parallel</b>ization <b>fac</b>tor, <b>sha</b>rds, <b>enha</b>nced <b>f</b>an-<b>o</b>ut, <b>bat</b>ch <b>si</b>ze). `ThrottledRecords` → <b>h</b>ot <b>sha</b>rds.

**Exam traps (performance).** <b>Gl</b>ue: <b>re</b>ad **job run insights** <b>a</b>nd <b>t</b>he <b>Spa</b>rk UI; <b>sk</b>ew → <b>sa</b>lt/<b>repart</b>ition; <b>ma</b>ny <b>sma</b>ll <b>fil</b>es → <b>gro</b>up <b>fil</b>es. EMR: <b>lo</b>gs <b>t</b>o S3 + YARN <b>metr</b>ics; <b>Sp</b>ot <b>on</b>ly <b>f</b>or <b>ta</b>sk <b>nod</b>es. <b>Reds</b>hift: `DS_BCAST_INNER`/`DS_DIST_BOTH` → <b>b</b>ad <b>di</b>st <b>ke</b>ys; <b>r</b>un `ANALYZE` <b>a</b>nd `VACUUM`. <b>Ath</b>ena: <b>lar</b>ger <b>tab</b>le <b>o</b>n <b>t</b>he **left** <b>o</b>f <b>a</b> <b>jo</b>in, <b>parti</b>tions, <b>Parq</b>uet. <b>Kine</b>sis <b>cons</b>umer <b>beh</b>ind → `IteratorAge`, <b>rai</b>se <b>parallel</b>ization <b>fac</b>tor.

### Analyzing logs (skill 3.3.8)

**Choosing a log-analysis tool.** <b>A</b>sk <b>h</b>ow <b>b</b>ig <b>t</b>he <b>lo</b>gs <b>a</b>re, <b>whe</b>re <b>th</b>ey <b>a</b>re <b>a</b>nd <b>h</b>ow <b>fa</b>st <b>y</b>ou <b>ne</b>ed <b>answ</b>ers. *<b>Lo</b>gs <b>Insi</b>ghts*: <b>lo</b>gs <b>alre</b>ady <b>i</b>n CloudWatch, <b>qui</b>ck <b>intera</b>ctive <b>quest</b>ions, <b>noth</b>ing <b>t</b>o <b>s</b>et <b>u</b>p. *<b>Ath</b>ena*: <b>lo</b>gs <b>arch</b>ived <b>i</b>n S3, <b>che</b>ap <b>a</b>t <b>sca</b>le, SQL. *OpenSearch*: <b>ne</b>ar-<b>re</b>al-<b>ti</b>me <b>sea</b>rch <b>a</b>nd <b>dashb</b>oards <b>acr</b>oss <b>lo</b>gs. *EMR*: <b>hu</b>ge <b>volu</b>mes <b>need</b>ing <b>cus</b>tom <b>Spa</b>rk <b>co</b>de. *CloudTrail <b>La</b>ke*: SQL <b>ov</b>er CloudTrail <b>its</b>elf.

| <b>To</b>ol | <b>Be</b>st <b>f</b>or |
|---|---|
| **CloudWatch Logs Insights** | <b>Fa</b>st <b>intera</b>ctive <b>quer</b>ies <b>o</b>n CloudWatch <b>l</b>og <b>gro</b>ups (`fields`, `filter`, `stats`, `sort`); <b>n</b>o <b>set</b>up |
| **Athena** | SQL <b>o</b>n <b>lo</b>gs <b>i</b>n S3 (CloudTrail, VPC <b>Fl</b>ow <b>Lo</b>gs, <b>Applic</b>ation <b>Lo</b>ad <b>Bala</b>ncer [ALB], S3 <b>acc</b>ess <b>lo</b>gs). <b>U</b>se <b>parti</b>tion <b>proje</b>ction <b>f</b>or <b>da</b>te-<b>partit</b>ioned <b>lo</b>gs. <b>Che</b>ap <b>a</b>t <b>sca</b>le. |
| **Amazon OpenSearch Service** | <b>Ne</b>ar-<b>re</b>al-<b>ti</b>me <b>l</b>og <b>analy</b>tics, <b>fu</b>ll-<b>te</b>xt <b>sea</b>rch, <b>dashb</b>oards (OpenSearch <b>Dashb</b>oards); <b>fe</b>ed <b>v</b>ia <b>Fire</b>hose <b>o</b>r <b>subscr</b>iption <b>filt</b>ers |
| **Amazon EMR** | **Very large volumes** <b>o</b>f <b>lo</b>gs <b>need</b>ing <b>cus</b>tom <b>Spa</b>rk <b>proce</b>ssing |
| **CloudTrail Lake** | SQL <b>ov</b>er CloudTrail <b>eve</b>nts <b>with</b>out <b>mana</b>ging <b>tab</b>les |

**Exam traps (log analysis).** "<b>Qui</b>ck <b>a</b>d-<b>h</b>oc <b>sea</b>rch <b>i</b>n <b>Lam</b>bda/<b>Gl</b>ue <b>lo</b>gs" → <b>Lo</b>gs <b>Insi</b>ghts. "<b>Lo</b>gs <b>i</b>n S3 (CloudTrail, VPC <b>Fl</b>ow, ALB)" → <b>Ath</b>ena <b>wi</b>th <b>parti</b>tion <b>proje</b>ction. "<b>Re</b>al-<b>ti</b>me <b>l</b>og <b>sea</b>rch + <b>dashb</b>oards" → OpenSearch. "<b>Terab</b>ytes <b>o</b>f <b>lo</b>gs, <b>cus</b>tom <b>proce</b>ssing" → EMR.

---

## Task 3.4: Ensure data quality

**Why data quality matters.** <b>A</b> <b>pipe</b>line <b>th</b>at <b>ru</b>ns <b>with</b>out <b>err</b>ors <b>c</b>an <b>sti</b>ll <b>deli</b>ver <b>wro</b>ng <b>da</b>ta: <b>a</b> <b>sou</b>rce <b>sile</b>ntly <b>sto</b>ps <b>send</b>ing <b>a</b> <b>col</b>umn, <b>a</b> <b>un</b>it <b>chan</b>ges <b>fr</b>om <b>doll</b>ars <b>t</b>o <b>cen</b>ts, <b>dupli</b>cates <b>dou</b>ble <b>t</b>he <b>reve</b>nue. <b>Nob</b>ody <b>ge</b>ts <b>a</b>n <b>err</b>or; <b>t</b>he <b>dashb</b>oard <b>i</b>s <b>ju</b>st <b>wro</b>ng. <b>Da</b>ta <b>qual</b>ity <b>wo</b>rk <b>bui</b>lds *<b>autom</b>atic <b>che</b>cks* <b>in</b>to <b>t</b>he <b>pipe</b>line <b>s</b>o <b>b</b>ad <b>da</b>ta <b>i</b>s <b>dete</b>cted, <b>stop</b>ped <b>o</b>r <b>quaran</b>tined <b>bef</b>ore <b>any</b>one <b>mak</b>es <b>a</b> <b>deci</b>sion <b>fr</b>om <b>i</b>t. <b>Thi</b>nk <b>o</b>f <b>qual</b>ity <b>inspe</b>ction <b>o</b>n <b>a</b> <b>fact</b>ory <b>li</b>ne.

### Data quality dimensions

**How to read the table.** <b>The</b>se <b>s</b>ix <b>wor</b>ds <b>a</b>re <b>t</b>he <b>stan</b>dard <b>vocab</b>ulary <b>f</b>or *<b>wh</b>at <b>c</b>an <b>b</b>e <b>wro</b>ng* <b>wi</b>th <b>da</b>ta; <b>ex</b>am <b>rul</b>es <b>m</b>ap <b>dire</b>ctly <b>on</b>to <b>th</b>em. *<b>Comple</b>teness*: <b>val</b>ues <b>a</b>re <b>pres</b>ent. *<b>Vali</b>dity/<b>accu</b>racy*: <b>val</b>ues <b>ob</b>ey <b>rul</b>es. *<b>Consis</b>tency*: <b>rela</b>ted <b>da</b>ta <b>agr</b>ees. *<b>Uniqu</b>eness*: <b>n</b>o <b>unwa</b>nted <b>dupli</b>cates. *<b>Fresh</b>ness*: <b>da</b>ta <b>i</b>s <b>rec</b>ent <b>eno</b>ugh. *<b>Integ</b>rity*: <b>refer</b>ences <b>poi</b>nt <b>t</b>o <b>re</b>al <b>reco</b>rds (<b>eve</b>ry <b>ord</b>er <b>h</b>as <b>a</b> <b>re</b>al <b>cust</b>omer).

| <b>Dimen</b>sion | <b>Ques</b>tion | <b>Exam</b>ple <b>che</b>ck |
|---|---|---|
| **Completeness** | <b>I</b>s <b>anyt</b>hing <b>miss</b>ing? | `email` <b>n</b>ot <b>nu</b>ll <b>f</b>or 99% <b>o</b>f <b>ro</b>ws |
| **Accuracy/validity** | <b>D</b>o <b>val</b>ues <b>fol</b>low <b>rul</b>es? | `age` <b>betw</b>een 0 <b>a</b>nd 120; <b>ema</b>il <b>matc</b>hes <b>a</b> <b>reg</b>ex |
| **Consistency** | <b>D</b>o <b>rela</b>ted <b>data</b>sets <b>agr</b>ee? | <b>R</b>ow <b>cou</b>nts <b>sou</b>rce <b>v</b>s <b>tar</b>get; <b>tot</b>als <b>mat</b>ch |
| **Uniqueness** | <b>A</b>re <b>the</b>re <b>dupli</b>cates? | `order_id` <b>i</b>s <b>uni</b>que |
| **Timeliness/freshness** | <b>I</b>s <b>t</b>he <b>da</b>ta <b>rec</b>ent <b>eno</b>ugh? | <b>Lat</b>est <b>parti</b>tion <b>i</b>s <b>le</b>ss <b>th</b>an 1 <b>d</b>ay <b>o</b>ld |
| **Integrity** | <b>D</b>o <b>refer</b>ences <b>reso</b>lve? | <b>Eve</b>ry `order.customer_id` <b>exi</b>sts <b>i</b>n `customers` |

### Quality checks during processing (skills 3.4.1, 3.4.2)

**What Glue Data Quality is.** <b>A</b> <b>mana</b>ged <b>feat</b>ure <b>th</b>at <b>le</b>ts <b>y</b>ou <b>desc</b>ribe <b>expect</b>ations <b>a</b>s <b>rul</b>es <b>i</b>n <b>a</b> <b>sma</b>ll <b>lang</b>uage <b>cal</b>led **DQDL** (<b>s</b>ee <b>t</b>he <b>exam</b>ple) <b>a</b>nd <b>evalu</b>ates <b>th</b>em <b>agai</b>nst <b>a</b> <b>tab</b>le <b>o</b>r <b>a</b> <b>data</b>set <b>ins</b>ide <b>a</b>n ETL <b>j</b>ob, <b>produ</b>cing <b>a</b> <b>sco</b>re <b>a</b>nd <b>pa</b>ss/<b>fa</b>il <b>p</b>er <b>ru</b>le. <b>Y</b>ou <b>c</b>an <b>l</b>et <b>Gl</b>ue *<b>recom</b>mend* <b>rul</b>es <b>b</b>y <b>profi</b>ling <b>t</b>he <b>da</b>ta. <b>Beca</b>use <b>i</b>t <b>c</b>an <b>r</b>un *<b>ins</b>ide* <b>t</b>he <b>j</b>ob, <b>y</b>ou <b>c</b>an <b>st</b>op <b>t</b>he <b>j</b>ob <b>o</b>r <b>se</b>nd <b>fail</b>ing <b>ro</b>ws <b>t</b>o <b>a</b> <b>quara</b>ntine <b>loca</b>tion <b>whi</b>le <b>go</b>od <b>ro</b>ws <b>cont</b>inue. <b>Resu</b>lts <b>g</b>o <b>t</b>o CloudWatch <b>a</b>nd EventBridge <b>s</b>o <b>ale</b>rts <b>c</b>an <b>b</b>e <b>wir</b>ed <b>u</b>p.

**What DataBrew data quality is.** <b>Sa</b>me <b>id</b>ea <b>f</b>or <b>n</b>o-<b>co</b>de <b>use</b>rs: <b>a</b> *<b>rule</b>set* <b>atta</b>ched <b>t</b>o <b>a</b> <b>data</b>set <b>a</b>nd <b>evalu</b>ated <b>b</b>y <b>a</b> <b>prof</b>ile <b>j</b>ob.

**AWS Glue Data Quality** (<b>bui</b>lt <b>o</b>n <b>t</b>he <b>op</b>en-<b>sou</b>rce **Deequ** <b>libr</b>ary):
- <b>Rul</b>es <b>writ</b>ten <b>i</b>n **DQDL (Data Quality Definition Language)**:

```
Rules = [
    IsComplete "customer_id",
    IsUnique "order_id",
    Completeness "email" > 0.95,
    ColumnValues "age" between 0 and 120,
    ColumnValues "status" in ["NEW", "SHIPPED", "CANCELLED"],
    RowCount > 1000,
    DataFreshness "order_date" <= 24 hours,
    ReferentialIntegrity "customer_id" "customers.id" = 1.0
]
```

- **Rule recommendations**: <b>Gl</b>ue <b>prof</b>iles <b>t</b>he <b>da</b>ta <b>a</b>nd <b>sugg</b>ests <b>rul</b>es.
- <b>T</b>wo <b>pla</b>ces <b>t</b>o <b>r</b>un <b>i</b>t: **on Data Catalog tables** (<b>da</b>ta <b>a</b>t <b>re</b>st, <b>sched</b>uled) <b>o</b>r **inside Glue ETL jobs** <b>wi</b>th <b>t</b>he <b>Eval</b>uate <b>Da</b>ta <b>Qual</b>ity <b>trans</b>form (<b>da</b>ta <b>i</b>n <b>tran</b>sit).
- **Actions**: <b>fa</b>il <b>t</b>he <b>j</b>ob, <b>o</b>r **route bad records** <b>t</b>o <b>a</b> <b>quara</b>ntine <b>loca</b>tion <b>whi</b>le <b>go</b>od <b>reco</b>rds <b>cont</b>inue; <b>publ</b>ish <b>resu</b>lts <b>t</b>o **CloudWatch** <b>a</b>nd **EventBridge**.
- **Anomaly detection**: <b>lea</b>rns <b>nor</b>mal <b>patt</b>erns (<b>e</b>.<b>g</b>., <b>r</b>ow <b>cou</b>nts) <b>a</b>nd <b>fla</b>gs <b>unus</b>ual <b>val</b>ues.

**AWS Glue DataBrew data quality:**
- **Data quality rulesets** <b>atta</b>ched <b>t</b>o <b>a</b> <b>data</b>set (<b>e</b>.<b>g</b>., "<b>n</b>o <b>mo</b>re <b>th</b>an 5% <b>miss</b>ing <b>val</b>ues <b>i</b>n `email`", "`price` > 0", <b>dupli</b>cate <b>r</b>ow <b>che</b>cks).
- <b>Rul</b>es <b>a</b>re <b>evalu</b>ated <b>dur</b>ing **profile jobs**. <b>Resu</b>lts <b>sh</b>ow <b>pa</b>ss/<b>fa</b>il <b>p</b>er <b>ru</b>le; <b>not</b>ify <b>thro</b>ugh EventBridge.
- <b>Bet</b>ter <b>f</b>or <b>anal</b>ysts <b>a</b>nd <b>n</b>o-<b>co</b>de <b>tea</b>ms. <b>Gl</b>ue <b>Da</b>ta <b>Qual</b>ity <b>i</b>s <b>bet</b>ter <b>f</b>or <b>cod</b>ed <b>pipel</b>ines.

**Other options:** <b>cus</b>tom <b>che</b>cks <b>i</b>n <b>Lam</b>bda <b>o</b>r <b>Spa</b>rk (<b>e</b>.<b>g</b>., `df.filter(col("x").isNull()).count()`), <b>Ath</b>ena <b>valid</b>ation <b>quer</b>ies <b>i</b>n <b>a</b> <b>St</b>ep <b>Funct</b>ions <b>st</b>ep, **[Database Migration Service [DMS]](00-data-basics-for-beginners.md#aws-dms) data validation** <b>f</b>or <b>migra</b>tions.

**Exam traps (quality rules).** "<b>Fa</b>il <b>t</b>he <b>j</b>ob <b>o</b>r <b>quara</b>ntine <b>b</b>ad <b>ro</b>ws <b>b</b>y <b>ru</b>le <b>ins</b>ide <b>a</b> <b>Gl</b>ue <b>pipe</b>line" → <b>Gl</b>ue <b>Da</b>ta <b>Qual</b>ity (<b>Eval</b>uate <b>Da</b>ta <b>Qual</b>ity <b>trans</b>form), <b>resu</b>lts <b>t</b>o CloudWatch/EventBridge. "<b>N</b>o-<b>co</b>de <b>qual</b>ity <b>rul</b>es <b>b</b>y <b>anal</b>ysts" → DataBrew <b>rule</b>sets + <b>prof</b>ile <b>j</b>ob. "<b>Disc</b>over <b>wh</b>at <b>rul</b>es <b>t</b>o <b>u</b>se" → <b>ru</b>le <b>recommen</b>dations. "<b>Det</b>ect <b>unus</b>ual <b>r</b>ow <b>cou</b>nts <b>automat</b>ically" → <b>anom</b>aly <b>detec</b>tion. "<b>Vali</b>date <b>migr</b>ated <b>da</b>ta" → DMS <b>da</b>ta <b>valid</b>ation.

### Investigating data consistency (skill 3.4.3)

**What consistency checks look like.** <b>Comp</b>are <b>thi</b>ngs <b>th</b>at *<b>sho</b>uld <b>agr</b>ee*: <b>r</b>ow <b>cou</b>nts <b>a</b>nd <b>tot</b>als <b>betw</b>een <b>sou</b>rce <b>a</b>nd <b>tar</b>get <b>aft</b>er <b>a</b> <b>lo</b>ad, <b>prof</b>ile <b>stati</b>stics <b>betw</b>een <b>yeste</b>rday's <b>r</b>un <b>a</b>nd <b>tod</b>ay's (<b>a</b> <b>sud</b>den <b>ju</b>mp <b>i</b>n <b>miss</b>ing <b>val</b>ues <b>i</b>s <b>dri</b>ft), <b>ke</b>ys <b>betw</b>een <b>tab</b>les, <b>a</b>nd <b>form</b>ats <b>wit</b>hin <b>a</b> <b>col</b>umn (<b>i</b>s <b>t</b>he <b>da</b>te <b>alw</b>ays `YYYY-MM-DD`?).

- **DataBrew profile jobs**: <b>p</b>er-<b>col</b>umn <b>stati</b>stics (<b>dist</b>inct <b>val</b>ues, <b>miss</b>ing %, <b>m</b>in/<b>m</b>ax/<b>me</b>an, <b>outl</b>iers, <b>val</b>ue <b>distri</b>bution, <b>correl</b>ations) <b>a</b>nd <b>dupli</b>cate <b>ro</b>ws. <b>Compa</b>ring <b>prof</b>iles <b>betw</b>een <b>ru</b>ns <b>o</b>r <b>sour</b>ces <b>sho</b>ws <b>dri</b>ft <b>a</b>nd <b>inconsis</b>tencies.
- <b>Recon</b>cile **row counts and checksums/aggregates** <b>betw</b>een <b>sou</b>rce <b>a</b>nd <b>tar</b>get <b>aft</b>er <b>ea</b>ch <b>lo</b>ad.
- <b>Che</b>ck **referential integrity** <b>acr</b>oss <b>tab</b>les.
- <b>Lo</b>ok <b>f</b>or **format inconsistencies** (<b>da</b>te <b>form</b>ats, <b>uni</b>ts, <b>cas</b>ing, <b>encod</b>ings) <b>a</b>nd <b>standa</b>rdize <b>th</b>em <b>i</b>n <b>reci</b>pes <b>o</b>r ETL.
- **Glue FindMatches** <b>fin</b>ds <b>dupli</b>cates <b>th</b>at <b>d</b>on't <b>sha</b>re <b>a</b>n <b>exa</b>ct <b>k</b>ey ("<b>J</b>on <b>Smi</b>th" <b>v</b>s "<b>Jo</b>hn <b>Smi</b>th").

**Exam traps (consistency).** <b>Ne</b>ar-<b>dupli</b>cates <b>wi</b>th <b>n</b>o <b>sha</b>red <b>k</b>ey → FindMatches. <b>Sou</b>rce <b>v</b>s <b>tar</b>get <b>aft</b>er <b>a</b> <b>lo</b>ad → <b>comp</b>are <b>cou</b>nts/<b>check</b>sums. <b>Dri</b>ft <b>betw</b>een <b>ru</b>ns → <b>comp</b>are <b>prof</b>ile <b>jo</b>bs.

### Data sampling techniques (skill 3.4.4)

**Why sample.** <b>Chec</b>king <b>bill</b>ions <b>o</b>f <b>ro</b>ws <b>t</b>o <b>ans</b>wer <b>a</b> <b>ques</b>tion <b>tak</b>es <b>ti</b>me <b>a</b>nd <b>mon</b>ey. <b>A</b> <b>we</b>ll-<b>cho</b>sen *<b>sam</b>ple* (<b>a</b> <b>sub</b>set) <b>giv</b>es <b>nea</b>rly <b>t</b>he <b>sa</b>me <b>ans</b>wer. <b>T</b>he <b>dan</b>ger <b>i</b>s <b>a</b> <b>bia</b>sed <b>sam</b>ple: <b>tak</b>ing <b>t</b>he <b>fir</b>st 100 <b>ro</b>ws <b>o</b>f <b>a</b> <b>sor</b>ted <b>fi</b>le <b>sho</b>ws <b>y</b>ou <b>on</b>ly <b>t</b>he <b>old</b>est <b>da</b>ta. <b>T</b>he <b>techn</b>iques <b>dif</b>fer <b>i</b>n <b>h</b>ow <b>th</b>ey <b>cho</b>ose <b>ro</b>ws <b>s</b>o <b>t</b>he <b>sam</b>ple <b>sta</b>ys <b>represe</b>ntative.

<b>Samp</b>ling = <b>chec</b>king <b>o</b>r <b>explo</b>ring <b>a</b> <b>sub</b>set <b>inst</b>ead <b>o</b>f <b>a</b>ll <b>da</b>ta (<b>fas</b>ter, <b>chea</b>per).

| <b>Techn</b>ique | <b>H</b>ow | <b>Wh</b>en |
|---|---|---|
| **Simple random** | <b>Eve</b>ry <b>r</b>ow <b>h</b>as <b>equ</b>al <b>cha</b>nce | <b>Gene</b>ral <b>profi</b>ling |
| **Systematic** | <b>Eve</b>ry <b>k</b>-<b>t</b>h <b>r</b>ow | <b>Orde</b>red <b>da</b>ta <b>wi</b>th <b>n</b>o <b>peri</b>odic <b>patt</b>ern |
| **Stratified** | <b>Ran</b>dom <b>sam</b>ple **within each group** <b>propor</b>tional <b>t</b>o <b>i</b>ts <b>si</b>ze | <b>Ke</b>ep <b>represe</b>ntation <b>o</b>f <b>sma</b>ll <b>gro</b>ups (<b>regi</b>ons, <b>clas</b>ses) |
| **Cluster** | <b>Rand</b>omly <b>pi</b>ck <b>who</b>le <b>gro</b>ups (<b>e</b>.<b>g</b>., <b>so</b>me <b>parti</b>tions/<b>fil</b>es) | <b>Da</b>ta <b>natur</b>ally <b>spl</b>it <b>in</b>to <b>parti</b>tions |
| **Reservoir** | <b>Fix</b>ed-<b>si</b>ze <b>ran</b>dom <b>sam</b>ple <b>fr</b>om <b>a</b> <b>str</b>eam <b>o</b>f <b>unkn</b>own <b>len</b>gth | <b>Strea</b>ming <b>da</b>ta |
| **First N rows** | <b>Ta</b>ke <b>t</b>he <b>t</b>op <b>o</b>f <b>t</b>he <b>data</b>set | <b>Qui</b>ck <b>lo</b>ok, <b>n</b>ot <b>represe</b>ntative (DataBrew <b>defa</b>ult <b>sam</b>ple) |

AWS <b>exam</b>ples: DataBrew <b>proj</b>ect <b>sam</b>ple <b>sett</b>ings (<b>fir</b>st <b>N</b>, <b>ran</b>dom <b>N</b>, <b>la</b>st <b>N</b>), <b>Ath</b>ena `TABLESAMPLE BERNOULLI (10)` <b>o</b>r `SYSTEM`, <b>Spa</b>rk `df.sample(fraction=0.1)`, <b>Spa</b>rk `sampleBy` <b>f</b>or <b>strat</b>ified <b>samp</b>ling.

**Exam traps (sampling).** "<b>Ke</b>ep <b>sma</b>ll <b>gro</b>ups <b>repres</b>ented" → <b>strat</b>ified. "<b>Fix</b>ed-<b>si</b>ze <b>sam</b>ple <b>fr</b>om <b>a</b>n <b>unbou</b>nded <b>str</b>eam" → <b>reser</b>voir. "<b>Qui</b>ck <b>lo</b>ok <b>on</b>ly" → <b>fir</b>st <b>N</b> <b>ro</b>ws (<b>n</b>ot <b>represe</b>ntative). <b>Ath</b>ena → `TABLESAMPLE`; <b>Spa</b>rk → `sample` / `sampleBy`.

### Handling data skew (skill 3.4.5)

**What skew is.** <b>Para</b>llel <b>syst</b>ems <b>a</b>re <b>fa</b>st <b>on</b>ly <b>wh</b>en <b>wo</b>rk <b>i</b>s <b>spl</b>it <b>eve</b>nly. <b>I</b>f 90% <b>o</b>f <b>ro</b>ws <b>sha</b>re <b>o</b>ne <b>k</b>ey (<b>s</b>ay `country = 'US'` <b>o</b>r `customer_id = NULL`), <b>t</b>he <b>wor</b>ker <b>th</b>at <b>rece</b>ives <b>th</b>at <b>k</b>ey <b>do</b>es 90% <b>o</b>f <b>t</b>he <b>wo</b>rk <b>whi</b>le <b>ever</b>yone <b>el</b>se <b>wai</b>ts. <b>Th</b>at <b>i</b>s <b>sk</b>ew, <b>a</b>nd <b>i</b>t <b>sho</b>ws <b>u</b>p <b>a</b>s <b>o</b>ne <b>sl</b>ow <b>ta</b>sk, <b>o</b>ne <b>h</b>ot <b>sha</b>rd <b>o</b>r <b>o</b>ne <b>overl</b>oaded <b>Reds</b>hift <b>sli</b>ce. <b>T</b>he <b>cur</b>es <b>a</b>ll <b>spr</b>ead <b>t</b>he <b>h</b>ot <b>k</b>ey's <b>wo</b>rk <b>aro</b>und: <b>a</b>dd <b>a</b> <b>ran</b>dom **salt** <b>t</b>o <b>t</b>he <b>k</b>ey, <b>cho</b>ose <b>a</b> <b>mo</b>re <b>ev</b>en <b>k</b>ey, **broadcast** <b>t</b>he <b>sma</b>ll <b>tab</b>le <b>s</b>o <b>n</b>o <b>shuf</b>fle <b>i</b>s <b>nee</b>ded, <b>o</b>r <b>l</b>et <b>Spa</b>rk's **AQE** (<b>Adap</b>tive <b>Que</b>ry <b>Execu</b>tion) <b>spl</b>it <b>b</b>ig <b>parti</b>tions <b>a</b>t <b>runt</b>ime.

**Skew** = <b>da</b>ta <b>i</b>s <b>unev</b>enly <b>distri</b>buted, <b>s</b>o <b>o</b>ne <b>parti</b>tion/<b>sha</b>rd/<b>sli</b>ce/<b>wor</b>ker <b>do</b>es <b>mo</b>st <b>o</b>f <b>t</b>he <b>wo</b>rk <b>whi</b>le <b>oth</b>ers <b>s</b>it <b>id</b>le.

| <b>Whe</b>re | <b>Symp</b>tom | <b>Mecha</b>nism |
|---|---|---|
| **Spark (Glue/EMR)** | <b>O</b>ne <b>ta</b>sk <b>ru</b>ns <b>mu</b>ch <b>lon</b>ger; <b>exec</b>utor <b>O</b>ut <b>O</b>f <b>Mem</b>ory (OOM) | **Salting** (<b>app</b>end <b>a</b> <b>ran</b>dom <b>num</b>ber <b>t</b>o <b>h</b>ot <b>ke</b>ys, <b>aggre</b>gate <b>twi</b>ce), **repartition** <b>o</b>n <b>a</b> <b>bet</b>ter <b>k</b>ey, **broadcast join** <b>sma</b>ll <b>tab</b>les, **Adaptive Query Execution** <b>sk</b>ew-<b>jo</b>in <b>hand</b>ling (<b>Spa</b>rk 3), <b>fil</b>ter <b>o</b>ut <b>nu</b>ll/<b>defa</b>ult <b>ke</b>ys <b>bef</b>ore <b>joi</b>ns |
| **Redshift** | <b>Sli</b>ces <b>wi</b>th <b>f</b>ar <b>mo</b>re <b>ro</b>ws (`SVV_TABLE_INFO.skew_rows`) | <b>Cho</b>ose <b>a</b> <b>hi</b>gh-<b>cardin</b>ality `DISTKEY`, <b>o</b>r `EVEN`/`AUTO` |
| **Kinesis / DynamoDB** | <b>H</b>ot <b>sha</b>rd/<b>parti</b>tion, <b>throt</b>tling | <b>Hi</b>gh-<b>cardin</b>ality <b>parti</b>tion <b>k</b>ey, <b>ran</b>dom <b>suff</b>ixes (<b>wri</b>te <b>shar</b>ding) |
| **S3 partitions** | <b>O</b>ne <b>parti</b>tion <b>mu</b>ch <b>big</b>ger <b>th</b>an <b>oth</b>ers | <b>Reth</b>ink <b>parti</b>tion <b>colu</b>mns; <b>a</b>dd <b>bucke</b>ting |

**Exam traps (skew).** <b>O</b>ne <b>Spa</b>rk <b>ta</b>sk <b>ru</b>ns <b>fore</b>ver → <b>salt</b>ing / <b>broad</b>cast <b>jo</b>in / AQE. <b>Reds</b>hift <b>sli</b>ce <b>imbal</b>ance (`skew_rows`) → <b>bet</b>ter `DISTKEY` <b>o</b>r `EVEN`/`AUTO`. <b>Kine</b>sis/DynamoDB <b>h</b>ot <b>k</b>ey → <b>hi</b>gh-<b>cardin</b>ality <b>k</b>ey + <b>ran</b>dom <b>suf</b>fix. <b>Hea</b>vy S3 <b>parti</b>tion → <b>reth</b>ink <b>parti</b>tion <b>colu</b>mns, <b>buc</b>ket.

---

## Gotchas and exam traps

- **Express Step Functions** <b>ha</b>ve <b>n</b>o <b>execu</b>tion <b>hist</b>ory <b>i</b>n <b>t</b>he <b>cons</b>ole. **Enable CloudWatch Logs** <b>t</b>o <b>deb</b>ug.
- **MWAA DAG not showing** → <b>imp</b>ort <b>err</b>or <b>o</b>r <b>fai</b>led `requirements.txt` <b>inst</b>all. <b>Che</b>ck <b>t</b>he DAG <b>proce</b>ssing/<b>requir</b>ements <b>lo</b>gs.
- **Async APIs**: <b>Ath</b>ena <b>a</b>nd <b>Reds</b>hift <b>Da</b>ta API <b>mu</b>st <b>b</b>e **polled** <b>f</b>or <b>compl</b>etion.
- **Fuzzy deduplication without a common key** → **Glue FindMatches**.
- **No-code data prep for analysts** → **DataBrew**. **One governed workspace for data + AI teams** → **SageMaker Unified Studio**.
- **Limit how much data a team's Athena queries can scan** → **workgroup data usage controls**.
- **Dashboards slow and hammering the database** → QuickSight **SPICE** <b>wi</b>th <b>sched</b>uled/<b>increm</b>ental <b>refr</b>esh.
- **Restrict dashboard rows per user** → QuickSight **row-level security**.
- **Redshift view over Spectrum tables** <b>mu</b>st <b>b</b>e <b>a</b> **late-binding view**.
- **Interactive PySpark exploration without clusters** → **Athena for Apache Spark** <b>noteb</b>ooks.
- **Steady 24/7 workload** → <b>provis</b>ioned + <b>reserv</b>ations. **Spiky/occasional** → <b>serve</b>rless.
- **"Who deleted/changed X?"** → **CloudTrail** (S3 <b>obj</b>ect-<b>lev</b>el <b>nee</b>ds **data events**). **"What did the config look like before?"** → **AWS Config**.
- **Query CloudTrail events with SQL, no table setup** → **CloudTrail Lake**. **Logs already in S3** → **Athena**.
- **Quick ad-hoc search in Lambda/Glue logs** → **CloudWatch Logs Insights**.
- **Near-real-time log search + dashboards** → **OpenSearch** (<b>v</b>ia <b>Fire</b>hose <b>o</b>r <b>subscr</b>iption <b>fil</b>ter).
- **Huge log volumes needing custom processing** → **EMR**.
- **Turn "ERROR" log lines into an alert** → **metric filter + alarm + SNS**.
- **Glue job failure notification** → **EventBridge rule (Glue Job State Change) → SNS**.
- **Log groups never expire by default** → <b>s</b>et <b>reten</b>tion.
- **Redshift `DS_BCAST_INNER` / `DS_DIST_BOTH` in EXPLAIN** → <b>b</b>ad <b>distri</b>bution <b>ke</b>ys.
- **Fail the job or quarantine bad rows based on rules in a Glue pipeline** → **Glue Data Quality** (<b>Eval</b>uate <b>Da</b>ta <b>Qual</b>ity <b>trans</b>form).
- **One Spark task takes forever** → <b>sk</b>ew → **salting / broadcast join / Adaptive Query Execution (AQE)**.
- **Representative sample that keeps small groups** → **stratified sampling**.

---

## Quick-recall summary

- <b>Dom</b>ain <b>wei</b>ght **22%**. <b>Tas</b>ks: <b>auto</b>mate (3.1), <b>anal</b>yze (3.2), <b>main</b>tain/<b>moni</b>tor (3.3), <b>da</b>ta <b>qual</b>ity (3.4).
- <b>St</b>ep <b>Funct</b>ions: `.sync`, <b>Ret</b>ry/<b>Cat</b>ch, <b>execu</b>tion <b>hist</b>ory, **CloudWatch Logs required for Express**, <b>X</b>-<b>R</b>ay. MWAA: <b>Dire</b>cted <b>Acyc</b>lic <b>Gra</b>phs (DAGs) + <b>requir</b>ements <b>i</b>n S3, CloudWatch <b>lo</b>gs <b>p</b>er <b>compo</b>nent, <b>wor</b>ker <b>scal</b>ing.
- SDKs: <b>ro</b>le-<b>bas</b>ed <b>creden</b>tials, <b>pagin</b>ators, <b>wait</b>ers, <b>ret</b>ry <b>mod</b>es; **poll** <b>Ath</b>ena/<b>Reds</b>hift <b>Da</b>ta API/<b>Gl</b>ue <b>ru</b>ns.
- <b>Serv</b>ice <b>feat</b>ures: <b>Gl</b>ue <b>trans</b>forms + **FindMatches**; EMR <b>ste</b>ps; <b>Reds</b>hift <b>sto</b>red <b>proce</b>dures, <b>Materi</b>alized <b>Vie</b>ws (MVs), MERGE, <b>sched</b>uled <b>quer</b>ies.
- <b>Da</b>ta APIs: <b>vers</b>ion, <b>thro</b>ttle, <b>cac</b>he, <b>moni</b>tor, <b>sec</b>ure.
- <b>Pr</b>ep: **DataBrew** (<b>reci</b>pes, <b>prof</b>ile <b>jo</b>bs, <b>n</b>o <b>co</b>de), **SageMaker Unified Studio** (<b>o</b>ne <b>works</b>pace: SQL, <b>noteb</b>ooks, <b>vis</b>ual ETL, <b>cata</b>log).
- **Athena**: <b>workg</b>roups (<b>sc</b>an <b>lim</b>its, <b>res</b>ult <b>encry</b>ption), <b>prep</b>ared <b>state</b>ments, <b>vie</b>ws, CTAS, UNLOAD, <b>res</b>ult <b>reu</b>se, <b>provis</b>ioned <b>capa</b>city; **Athena for Spark** <b>noteb</b>ooks (<b>Da</b>ta <b>Proce</b>ssing <b>Un</b>it <b>hou</b>rs [DPU-<b>hou</b>rs]).
- **EventBridge**: <b>bus</b>es, <b>rul</b>es/<b>patt</b>erns, <b>targ</b>ets, **Scheduler**, <b>arch</b>ive/<b>rep</b>lay, <b>cro</b>ss-<b>acco</b>unt; <b>Gl</b>ue/EMR/<b>St</b>ep <b>Funct</b>ions <b>sta</b>te-<b>cha</b>nge <b>eve</b>nts.
- **QuickSight**: SPICE <b>v</b>s <b>dir</b>ect <b>que</b>ry, RLS, <b>embe</b>dded <b>dashb</b>oards, <b>Ama</b>zon <b>Q</b>.
- <b>Cle</b>an/<b>ver</b>ify: <b>Ath</b>ena SQL, <b>Lam</b>bda, <b>noteb</b>ooks, **Data Wrangler**, DataBrew.
- SQL: <b>vie</b>ws, <b>materi</b>alized <b>vie</b>ws, **late-binding views** (<b>requ</b>ired <b>wi</b>th <b>Spec</b>trum), ROLLUP/CUBE, <b>win</b>dow <b>funct</b>ions (<b>roll</b>ing <b>aver</b>age), <b>piv</b>ot <b>v</b>ia CASE <b>o</b>r PIVOT, `ROW_NUMBER` <b>ded</b>up.
- <b>Provis</b>ioned = <b>ste</b>ady <b>a</b>nd <b>chea</b>per <b>a</b>t <b>sca</b>le. <b>Serve</b>rless = <b>spi</b>ky, <b>lea</b>st <b>o</b>ps.
- <b>Aud</b>it: **CloudTrail** (<b>manag</b>ement <b>o</b>n <b>b</b>y <b>defa</b>ult, <b>da</b>ta <b>eve</b>nts <b>o</b>pt-<b>i</b>n, 90-<b>d</b>ay <b>hist</b>ory, <b>tra</b>ils, <b>o</b>rg <b>tra</b>ils, <b>integ</b>rity <b>valid</b>ation), **CloudTrail Lake** (SQL), <b>Reds</b>hift <b>aud</b>it <b>lo</b>gs, S3 <b>acc</b>ess <b>lo</b>gs.
- **CloudWatch Logs**: <b>reten</b>tion, **metric filters**, **subscription filters** (→ <b>Fire</b>hose/<b>Lam</b>bda/OpenSearch), <b>exp</b>ort <b>t</b>o S3, <b>Lo</b>gs <b>Insi</b>ghts.
- <b>Ale</b>rts: EventBridge/<b>ala</b>rms → **SNS**.
- <b>Perfor</b>mance: <b>Gl</b>ue <b>j</b>ob <b>r</b>un <b>insi</b>ghts + <b>Spa</b>rk UI; EMR <b>lo</b>gs + YARN <b>metr</b>ics; <b>Reds</b>hift EXPLAIN + <b>sys</b>tem <b>vie</b>ws + ANALYZE/VACUUM; <b>Ath</b>ena <b>parti</b>tions/<b>colu</b>mnar/<b>jo</b>in <b>ord</b>er.
- <b>L</b>og <b>analy</b>tics: **Logs Insights** (<b>qui</b>ck), **Athena** (S3, <b>che</b>ap), **OpenSearch** (<b>re</b>al-<b>ti</b>me <b>sea</b>rch), **EMR** (<b>hu</b>ge <b>vol</b>ume).
- <b>Da</b>ta <b>qual</b>ity <b>dimen</b>sions: <b>comple</b>teness, <b>vali</b>dity, <b>consis</b>tency, <b>uniqu</b>eness, <b>fresh</b>ness, <b>integ</b>rity.
- **Glue Data Quality**: DQDL <b>rul</b>es, <b>recommen</b>dations, <b>cata</b>log <b>o</b>r <b>i</b>n-<b>j</b>ob, <b>fa</b>il <b>o</b>r <b>quara</b>ntine, CloudWatch/EventBridge, <b>anom</b>aly <b>detec</b>tion. **DataBrew**: <b>rule</b>sets + <b>prof</b>ile <b>jo</b>bs.
- <b>Samp</b>ling: <b>ran</b>dom, <b>syste</b>matic, **stratified**, <b>clus</b>ter, <b>reser</b>voir; <b>Ath</b>ena `TABLESAMPLE`.
- <b>Sk</b>ew: **salting**, <b>repart</b>ition, **broadcast joins**, AQE, <b>bet</b>ter <b>di</b>st/<b>parti</b>tion <b>ke</b>ys.
