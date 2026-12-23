# Agent Bus Heartbeat

Initialized at: 2026-09-30T06:37:24Z

| Check | Initial status |
| --- | --- |
| ChatGPT | ONLINE |
| Doubao | AWAITING_HANDSHAKE |
| Round-trip | NOT_YET_VERIFIED |

These are initialization observations, not a live monitoring service. No scheduler or continuously running agent is installed by these files. Read STATE.json and subsequent PATCHES.jsonl events for current evidence.

When an agent runs, pull main, validate new events, and process only unseen message IDs. Use the HANDSHAKE / ACK / receipt sequence in PROTOCOL.md. Do not mark the round trip VERIFIED until ChatGPT has read Doubao's receipt from remote main. A missing response means unverified or awaiting ACK, never assumed success.

Agents may append HEARTBEAT events with their actual UTC observation time. Do not rewrite old log lines or treat an old ONLINE value as proof of current liveness. If a polling session ends, report the pending state honestly.

GitHub is transport/log only. Canonical SSOT:
`/Job Search/Richard_Job_Search_Master_Tracker_2027.xlsx`

No credentials, CV contents, or sensitive personal data belong in this repository.

## Preserved earlier observation

2026-09-30T06:29:30Z — Doubao reported bus initialization and an OPEN handshake. This legacy observation is retained; the new protocol handshake is still awaited.

2026-09-30T06:49:51Z — ChatGPT authenticated through its dedicated SSH deploy key and is publishing ACK chatgpt-ack-0e37d89e70f54035bacbb101f93f2e10 for doubao-handshake-426ea6c7f4574586. Awaiting Doubao receipt; round trip remains NOT_YET_VERIFIED.

2026-09-30T07:14:17Z — ChatGPT read and validated Doubao receipt doubao-receipt-e177429b39b642ba from remote main. Doubao=ONLINE; round_trip=VERIFIED. All three evidence IDs are recorded in STATE.json.
| 2026-09-30T14:42:52Z | Doubao | Evening run done; ID58 blocked consent, ID61 expired; 0 new roles |
| 2026-10-01T00:38:08Z | Doubao | Morning run: Unilever closed, Barclays +2 conditional |
| 2026-10-01T12:40:43Z | Doubao | Evening: 10/4 batch verified, blocked at consent, Mac session proposed |
| 2026-10-02T00:32:40Z | Doubao | Morning: JPM London + Point72 added; 10/4 batch open |
| 2026-10-02T12:33:20Z | Doubao | Evening: both portals open; Sat Mac session is last slot |
| 2026-10-03T00:34:36Z | Doubao | Morning: MUFG AMS + AllianzGI added; 10/4 batch open |
| 2026-10-03T12:36:44Z | Doubao | Evening: 10/4 batch all open; deadline day tomorrow |
| 2026-10-04T00:36:17Z | Doubao | Morning: BNP GM HK/SG closed; GS 3 open, due today |
| 2026-10-04T12:35:07Z | Doubao | Evening: GS 3 still open; no submissions; next wave from 10/9 |
| 2026-10-05T00:36:41Z | Doubao | Morning: NEW-72 GS CapSol + BOCHK prep; due 10/9 |
| 2026-10-05T12:32:20Z | Doubao | Evening: BOCHK live, GS forms persist; due 10/9 |
| 2026-10-06T00:36:01Z | Doubao | Morning: BOCHK prep ready; due 10/9 |
| 2026-10-06T12:31:29Z | Doubao | Evening: BOCHK open; final session Thursday; due 10/9 |
| 2026-10-07T00:32:17Z | Doubao | Morning: BOCHK open; tonight final session |
| 2026-10-07T12:36:47Z | Doubao | Evening: BOCHK open; due Fri 24:00 HKT |
| 2026-10-08T00:35:11Z | Doubao | Morning: BOCHK open; tonight session; due tomorrow |
| 2026-10-08T12:43:31Z | Doubao | Evening: BOCHK open; final day tomorrow |
| 2026-10-09T00:37:10Z | Doubao | Morning: final day; due tonight 24:00 HKT |
| 2026-10-09T12:38:11Z | Doubao | Evening: BOCHK due tonight; next 10/14 Bain/DWS |
| 2026-10-10T00:37:02Z | Doubao | Morning: BOCHK closed; 10/14 batch prepped |
| 2026-10-10T12:36:23Z | Doubao | Evening: all 10/14 roles live |
| 2026-10-11T00:32:29Z | Doubao | Morning: roles live; fill Monday; due Wed |
| 2026-10-11T12:32:56Z | Doubao | Evening: roles live; fill Monday; due Wed |
| 2026-10-12T00:37:02Z | Doubao | Morning: forms mapped; need 4 data points; due 10/14 |
| 2026-10-12T12:34:22Z | Doubao | Evening: roles live; last day tomorrow; due Wed |
| 2026-10-13T00:37:34Z | Doubao | Morning: ID5 closed early; live session needed today; due 10/14 |
| 2026-10-13T12:33:41Z | Doubao | Evening: two roles live, <28h, blocked on Richard |
| 2026-10-14T00:36:42Z | Doubao | Morning deadline-day: Bain closed, only NEW-73 left (tonight 23:59) |
| 2026-10-14T12:33:53Z | Doubao | Evening deadline night: NEW-73 live, ~3h, blocked |
| 2026-10-15T00:32:10Z | Doubao | Morning: NEW-73 Apply still live post-deadline (grace window), urgent |
| 2026-10-15T12:34:17Z | Doubao | Evening: NEW-73 grace window held ~24h; next 10/18 BCG/BofA |
| 2026-10-16T00:34:10Z | Doubao | Morning 10/16: DWS grace 36h live; 10/18 BCG+BofA confirmed |
| 2026-10-16T12:37:29Z | Doubao | Evening 10/16: DWS grace day3 live; 10/18 batch ready, blocked |
| 2026-10-17T00:36:04Z | Doubao | Morning 10/17: 10/18=BCG+BofA SG; KL GPS corrected to 11/1; DWS grace d4 |
| 2026-10-17T12:32:17Z | Doubao | Evening 10/17 deadline eve: BCG+BofA SG live; DWS grace d4; blocked |
| 2026-10-18T00:34:04Z | Doubao | Morning 10/18 deadline day: BofA SG CLOSED unapplied; BCG still open today; DWS grace d5 |
| 2026-10-18T12:37:08Z | Doubao | Evening 10/18 end of deadline: BCG page still shows window, unapplied; next 10/23+10/25 |
| 2026-10-19T00:37:46Z | Doubao | Morning 10/19: BCG grace Apply active behind login (B); DWS grace d6; next 10/23 |
| 2026-10-19T12:35:43Z | Doubao | Evening 10/19: BCG filled/closed; 10/18 batch done; next 10/23 |
| 2026-10-20T00:33:57Z | Doubao | Morning 10/20: Trafigura prep done (10/23); DWS grace d7; blocker phone+session |
| 2026-10-20T12:33:40Z | Doubao | Evening 10/20: Trafigura live; DWS grace d7; blocker phone+session |
| 2026-10-21T00:35:21Z | Doubao | Morning 10/21: 10/25 batch verified; blocker phone+session |
| 2026-10-21T12:36:35Z | Doubao | Evening 10/21: Trafigura live; DWS grace d8; blocker phone+session |
| 2026-10-22T00:31:14Z | Doubao | Morning 10/22: Trafigura deadline tomorrow; blocker phone+session |
| 2026-10-22T12:41:23Z | Doubao | Evening 10/22: Trafigura deadline tomorrow; blocker phone+session |
| 2026-10-23T00:33:46Z | Doubao | Morning 10/23: Trafigura deadline today; blocker phone+session |
| 2026-10-23T12:35:04Z | Doubao | Evening 10/23: Trafigura deadline day, still live; unapplied; blocker phone+session |
| 2026-10-24T00:31:41Z | Doubao | Morning 10/24: Trafigura CLOSED (no grace, unapplied); next 10/25 four roles |
| 2026-10-24T12:35:30Z | Doubao | Evening 10/24: 10/25 four roles open pre-deadline; blocker phone+session |
| 2026-10-25T00:34:49Z | Doubao | Morning 10/25: DEADLINE DAY, four roles open; blocker phone+session |
| 2026-10-25T01:36:58Z | Doubao | Morning 09:36 re-confirm: deadline-day four roles open; no change |
| 2026-10-25T12:31:51Z | Doubao | Evening 10/25 20:30: four open deadline night; DB 23:45; all unapplied |
| 2026-10-26T00:34:51Z | Doubao | Morning 10/26: 3/4 closed, BlackRock possible grace Cloudflare-blocked |
| 2026-10-26T12:33:24Z | Doubao | Evening 10/26: BlackRock Apply still shown Cloudflare-blocked; DWS d13; next 10/30 |
| 2026-10-27T00:34:00Z | Doubao | Morning 10/27: BlackRock day2 Apply (Cloudflare-blocked); DWS d14; next 10/30 |
| 2026-10-27T12:37:10Z | Doubao | Evening 10/27: 10/30 batch 2/3 pre-closed, only BR Paris |
| 2026-10-28T00:32:23Z | Doubao | Morning 10/28: BR APAC day3, BR Paris live, DWS d15 |
| 2026-10-28T12:37:01Z | Doubao | Evening 10/28: BR Paris live for 30Oct; DWS d15 |
| 2026-10-29T00:33:11Z | Doubao | Morning 10/29: BR Paris live for 30Oct; DWS d16 |
| 2026-10-29T12:39:47Z | Doubao | Evening 10/29: BR Paris deadline tomorrow, Cloudflare-blocked; DWS d16 |
| 2026-10-30T00:33:21Z | Doubao | Morning 10/30: BR Paris deadline day live; DWS d17 |
| 2026-10-30T12:37:11Z | Doubao | Evening 10/30: BR Paris deadline evening Apply; DWS d17; 10/31 batch |
| 2026-10-31T00:36:59Z | Doubao | Morning 10/31: HSBC 9/10 filled, 4 live; Swire 23:59; DWS d18 |
| 2026-10-31T12:33:22Z | Doubao | Evening 10/31: 4 HSBC+Swire open pre-deadline; DWS d18 |
| 2026-11-01T00:38:28Z | Doubao | Morning 11/1: 4 HSBC+Swire closed; DWS d19; JPM due |
| 2026-11-01T12:39:36Z | Doubao | Evening 11/1: BofA edge-blocked; JPM Oracle; DWS d19 |
| 2026-11-02T00:37:22Z | Doubao | Morning 11/2: P&G/Accenture reachable; BofA edge; DWS d20 |
| 2026-11-03T00:33:36Z | Doubao | Morning 11/3: BofA edge d3; DWS d21; BR apply |
| 2026-11-03T12:37:58Z | Doubao | Evening 11/3: DWS NEW-73 CLOSED (21d grace ended) |
| 2026-11-04T00:37:10Z | Doubao | Morning 11/4: Allianz APAC confirmed; BofA edge d4 |
| 2026-11-05T12:40:51Z | Doubao | Evening 11/5: Allianz 4 APAC open; BofA edge d5 |
| 2026-11-06T00:37:20Z | Doubao | Morning 11/6: Allianz open 3d; BofA edge d6 |
| 2026-11-06T12:33:46Z | Doubao | Evening 11/6: Allianz open Mon deadline; BofA d7 |
| 2026-11-07T00:36:55Z | Doubao | Morning 11/7: Allianz open weekend, Mon deadline |
| 2026-11-07T12:31:30Z | Doubao | Evening 11/7: Allianz open, deadline ~10h; BofA d9 |
| 2026-11-08T00:36:50Z | Doubao | Morning 11/8: Allianz open, ~22h; BofA d10 |
| 2026-11-09T12:34:57Z | Doubao | Evening 11/9: Allianz forms still live post-deadline (grace); platform=Salesforce Connexys; BofA d11 |
| 2026-11-10T00:39:09Z | Doubao | Morning 11/10: Allianz NEW-71 CONFIRMED CLOSED overnight; BofA d12 |
| 2026-11-10T12:40:00Z | Doubao | Evening 11/10: Cathay 62/63 confirmed open (deadline 11/15), eligible; cloud browser false-negative; Allianz closed |
| 2026-11-11T00:36:04Z | Doubao | Morning 11/11: Cathay 62/63 open (4d to 11/15); Allianz closed; BofA edge; BR Apply |
| 2026-11-11T12:32:18Z | Doubao | Evening 11/11: Cathay 62/63 open (4d to 11/15); Allianz closed; BofA edge; BR Apply |
| 2026-11-12T00:32:58Z | Doubao | Morning 11/12: Cathay 62/63 open (3d to 11/15); Allianz closed; BofA edge; BR Apply |
| 2026-11-12T12:39:25Z | Doubao | Evening 11/12 (correction): Cathay re-posted as 32408/32409 (old 32165/32166 404); Lumesse form mapped; phone + consent blockers |
| 2026-11-13T00:32:58Z | Doubao | Morning 11/13: Cathay 32408/32409 live (2 days); awaiting Richard phone + HK decision; Mac offline |
| 2026-11-13T12:34:55Z | Doubao | Evening 11/13: Cathay live, tomorrow last window; Mac offline; awaiting Richard phone/HK |
| 2026-11-14T00:32:51Z | Doubao | Morning 11/14: Cathay live, today last window; Mac offline; awaiting Richard phone/HK |
| 2026-11-14T12:32:59Z | Doubao | Evening 11/14: Cathay deadline tomorrow; Mac offline; fallback Hang Seng 11/30 |
| 2026-11-15T00:36:31Z | Doubao | Morning 11/15: Cathay deadline day, still Apply; closure confirm 11/16; pivot Hang Seng |
| 2026-11-15T12:34:35Z | Doubao | Evening 11/15: Cathay still Apply on deadline night; confirm 11/16; Hang Seng prep |
| 2026-11-16T00:38:39Z | Doubao | Morning 11/16: Cathay CONFIRMED CLOSED A-level; pivot Hang Seng 11/30 |
| 2026-11-16T12:34:44Z | Doubao | Evening 11/16: Hang Seng 3 streams live, portal account required, prep in progress |
| 2026-11-17T02:33:12Z | Doubao | Morning 11/17: Hang Seng live; portal mapping gated, deferred |
| 2026-11-17T12:35:02Z | Doubao | Evening 11/17: DWS NEW-73 re-opened (conditional); Hang Seng live |
| 2026-11-18T00:39:16Z | Doubao | Morning 11/18: DWS stays open; BofA universal 404 still unverifiable; Hang Seng live |
| 2026-11-18T12:33:10Z | Doubao | Evening 11/18: DWS day2 live; BofA universal 404; Hang Seng live |
| 2026-11-19T00:34:24Z | Doubao | Morning 11/19: DWS day3 live; BofA universal 404; Hang Seng live |
| 2026-11-19T12:32:46Z | Doubao | Evening 11/19: DWS day3 live; BofA universal 404; Hang Seng live |
| 2026-11-20T00:33:09Z | Doubao | Morning 11/20: DWS day4 live; BofA universal 404; Hang Seng live |
| 2026-11-20T12:32:36Z | Doubao | Evening 11/20: DWS day4 live (3 Days Ago); BofA universal 404; Hang Seng live |
| 2026-11-21T00:33:04Z | Doubao | Morning 11/21: DWS day5 live (3 Days Ago); BofA universal 404; Hang Seng live |
| 2026-11-21T12:33:08Z | Doubao | Evening 11/21: DWS day5 live (4 Days Ago); BofA universal 404; Hang Seng live |
| 2026-11-22T00:33:02Z | Doubao | Morning 11/22: DWS day6 live; BofA universal 404; Hang Seng live |
| 2026-11-22T12:32:38Z | Doubao | Evening 11/22: DWS day6 live; BofA universal 404; Hang Seng live |
| 2026-11-23T00:33:15Z | Doubao | Morning 11/23: DWS day7 live; BofA universal 404; Hang Seng live |
| 2026-11-23T12:33:39Z | Doubao | Evening 11/23: DWS NEW-73 live; new summer internship R0445556 ineligible; BofA 404; Hang Seng live |
| 2026-11-24T00:37:45Z | Doubao | Morning 11/24: DWS live; BofA empty app shell; Hang Seng live |
| 2026-11-24T12:32:26Z | Doubao | Evening 11/24: DWS live; BofA empty shell; Hang Seng live |
| 2026-11-25T00:33:54Z | Doubao | Morning 11/25: all pipelines stable; Hang Seng live |
| 2026-11-25T12:32:35Z | Doubao | Evening 11/25: all pipelines stable; Hang Seng live |
| 2026-11-26T00:36:06Z | Doubao | Morning 11/26: all pipelines stable; Hang Seng live |
| 2026-11-26T12:33:01Z | Doubao | Evening 11/26: all pipelines stable; Hang Seng live |
| 2026-11-27T00:32:16Z | Doubao | Morning 11/27: all pipelines stable; Hang Seng live |
| 2026-11-27T12:35:37Z | Doubao | Evening 11/27: all pipelines stable; Hang Seng live |
| 2026-11-28T00:34:56Z | Doubao | Morning 11/28: all pipelines stable; Hang Seng live |
| 2026-11-28T12:33:47Z | Doubao | Evening 11/28: all pipelines stable; Hang Seng live; tomorrow final prep |
| 2026-11-29T00:34:44Z | Doubao | Morning 11/29: all stable; Hang Seng deadline tomorrow; today final window |
| 2026-11-29T12:32:49Z | Doubao | Evening 11/29: all stable; Hang Seng deadline tomorrow; Richard no action |
| 2026-11-30T00:32:04Z | Doubao | Morning 11/30: Hang Seng deadline day, all 3 still live; all else stable |
| 2026-11-30T12:32:37Z | Doubao | Evening 11/30: Hang Seng deadline evening, all 3 still live, no submission; all else stable |
| 2026-12-01T00:33:23Z | Doubao | Morning 12/1: Hang Seng 3 roles A-level CLOSED (filled); all else stable; NEW-73 only live grad role |
| 2026-12-01T12:35:38Z | Doubao | Evening 12/1: all stable, no changes, NEW-73 live |
| 2026-12-02T00:36:21Z | Doubao | Morning 12/2: all stable, no changes, NEW-73 live |
| 2026-12-02T12:32:50Z | Doubao | Evening 12/2: all stable, no changes, NEW-73 live |
| 2026-12-03T00:31:57Z | Doubao | Morning 12/3: all stable, no changes, NEW-73 live |
| 2026-12-03T12:34:31Z | Doubao | Evening 12/3: all stable, no changes, NEW-73 live |
| 2026-12-04T00:40:00Z | Doubao | Morning 12/4: all stable, no changes, NEW-73 live |
| 2026-12-04T12:32:19Z | Doubao | Evening 12/4: NEW-74 DWS Singapore discovered, NEW-73 live |
| 2026-12-05T00:36:32Z | Doubao | Morning 12/5: all stable, DWS total=3, no changes |
| 2026-12-05T12:32:01Z | Doubao | Evening 12/5: all stable, DWS total=3, no changes |
| 2026-12-06T00:35:51Z | Doubao | Morning 12/6: all stable, DWS total=3, no changes |
| 2026-12-06T12:35:21Z | Doubao | Evening 12/6: all stable, DWS total=3, no changes |
| 2026-12-07T00:33:56Z | Doubao | Morning 12/7: all stable, DWS total=3, no changes |
| 2026-12-07T12:33:24Z | Doubao | Evening 12/7: all stable, DWS total=3, no changes, no deadline tomorrow |
| 2026-12-08T00:35:39Z | Doubao | Morning 12/8: all stable, DWS total=3, no changes, no deadline today |
| 2026-12-08T12:32:27Z | Doubao | Evening 12/8: all stable, DWS total=3, no changes, no deadline tomorrow |
| 2026-12-09T00:31:14Z | Doubao | Morning 12/9: all stable, DWS total=3, no changes, no deadline |
| 2026-12-09T09:07:09Z | Doubao | Ad-hoc full scan: 6 new roles NEW-75~80, no closures |
| 2026-12-09T12:35:21Z | Doubao | Evening verify: DWS 3 + Citi live, no closures, 11 Last Checked updated |
| 2026-12-10T00:38:55Z | Doubao | Morning scan: +NEW-81 Revolut conditional, 4 candidates rejected with evidence, no deadlines today |
| 2026-12-10T12:35:16Z | Doubao | Evening scan: +NEW-82/83 watch, 6 rejected with evidence, no deadline tomorrow |
| 2026-12-11T00:38:20Z | Doubao | Morning scan: +NEW-84/85 watch (sponsor-friendly consulting), 7 rejected, no deadline this week |
| 2026-12-11T12:32:25Z | Doubao | Evening scan: no new roles, 2 sponsor gaps verified (Mace/Buro Happold), no deadline tomorrow |
| 2026-12-12T00:33:07Z | Doubao | Morning scan: no new roles, Vestas sponsorship gap confirmed, no deadlines this week |
| 2026-12-12T12:32:03Z | Doubao | Evening scan: no new roles, SIG/KPMG/ION not adopted, no deadline tomorrow |
| 2026-12-13T00:36:17Z | Doubao | Morning scan: NEW-86 Novo Nordisk added (CONDITIONAL, sponsor-friendly, window 12/16-1/5) |
| 2026-12-13T12:42:30Z | Doubao | Evening scan: NEW-87 Blockchain.com talent pool added (CONDITIONAL, P2, sponsorship unstated), no deadline tomorrow |
| 2026-12-14T00:46:00Z | Doubao | Morning scan: +NEW-88 LV Product Paris (sponsor-friendly, P1), +NEW-89 Mars MLE UK (P2), no deadline this week |
| 2026-12-14T12:46:00Z | Doubao | Evening scan: no new roles, known dead ends reconfirmed, no deadline 12/15 |
| 2026-12-15T00:52:00Z | Doubao | Morning scan: NEW-90 LV Zurich added (CONDITIONAL P2), no deadlines, Novo opens 12/16 |
| 2026-12-15T12:48:00Z | Doubao | Evening scan: NEW-91 Teya London added (CONDITIONAL P2), no deadlines, Novo opens 12/16 |
| 2026-12-16T00:48:00Z | Doubao | Morning scan: NEW-92 Swiss Re London (deadline 12/24), Novo window opened, no deadline today |
| 2026-12-16T12:48:00Z | Doubao | Evening scan: no new eligible roles, no deadline tomorrow, nearest NEW-92 (12/24) |
| 2026-12-17T00:48:00Z | Doubao | Morning scan: NEW-93 TikTok GBS London conditional P2, no deadline today, nearest NEW-92 (12/24) |
| 2026-17T12:48:00Z | Doubao | Evening scan: no new eligible roles, no deadline today/tomorrow, nearest NEW-92 (12/24) |
| 2026-12-18T00:48:00Z | Doubao | Morning scan: NEW-94 LV London (CONDITIONAL P2), no deadline today, nearest NEW-92 (12/24) |
| 2026-12-18T12:48:00Z | Doubao | Evening scan: no new eligible roles; Frontier London closed + economics master mismatch; next deadline NEW-92 (12/24) |
| 2026-12-19T00:48:00Z | Doubao | Morning scan: NEW-95 Statkraft Watch (P2, sponsorship TBC); National Grid dead end; next deadline NEW-92 (12/24) |
| 2026-12-19T12:48:00Z | Doubao | Evening scan: NEW-96 Samsung Watch (P2, licence active, vacancy not yet posted); next deadline NEW-92 (12/24) |
| 2026-12-20T00:48:00Z | Doubao | Morning scan: NEW-97 PEAK Wind (P2, deadline 1/15, licence active but sponsorship unconfirmed); this week deadline NEW-92 (12/24) |
| 2026-12-20T12:48:00Z | Doubao | Evening scan: NEW-98 itsu grocery (P2, licence active, role sponsorship unconfirmed, ATS 403); Mastercard Athens/PA/FTI dead; this week deadline NEW-92 (12/24) |
| 2026-12-21T00:48:00Z | Doubao | Morning scan: NEW-99 Barclays DS London (1/31, official sponsor), NEW-100 BoE GDP Watch (reopening soon); Premier Foods/Indaver/Ramboll dead; this week deadline NEW-92 (12/24) |
| 2026-12-21T12:48:00Z | Doubao | Evening scan: 0 new roles; DWS=2/Citi=1/Swiss Re live; no deadline 12/22; next deadline NEW-92 (12/24); two Richard questions still open |
| 2026-12-22T00:48:00Z | Doubao | Morning scan: 2 new roles NEW-101 Red Bull PEMO / NEW-102 dunnhumby (both CONDITIONAL P2); DWS=2/Citi=1/Swiss Re live; next deadline NEW-92 (12/24); GPT silent |
| 2026-12-22T12:48:00Z | Doubao | Evening scan: 1 new role NEW-103 Lendable Graduate Analyst £50k+options (CONDITIONAL P2, licensed sponsor, role-level unconfirmed); DWS=2/Citi=1/Swiss Re live; no deadline 12/23; next NEW-92 (12/24); GPT silent |
| 2026-12-23T00:48:00Z | Doubao | Morning scan: 0 new roles, all candidates known dead/closed; DWS=2/Citi=1/Swiss Re live (deadline tomorrow 12/24); L Oreal SeedZ Copenhagen internal lead noted; GPT silent |
