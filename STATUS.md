# 📈 बँक ठेव दर — स्थिती (bankdar)

शेवटची धाव: 2026-12-09T19:56:22Z (UTC). स्तंभ: शेवटचे यशस्वी वाचन · बँकेचा लागू दि. · ओळी · स्थिती.

dar.json: 1341 ओळी, 75 बँका, 185482 bytes (gzip 20407).

| बँक | प्रकार | शेवटचे यशस्वी वाचन | लागू दि. | ओळी | स्थिती | टीप |
|---|---|---|---|---|---|---|
| भारतीय स्टेट बँक (sbi) | psu | 2026-12-07T09:50 | 2025-12-15 | 16 | 🟡 जुना दर (1 दिवस अपयश) | fetch failed: HTTP 404 |
| बँक ऑफ महाराष्ट्र (bom) | psu | 2026-12-04T21:35 | 2026-09-14 | 14 | 🟡 जुना दर (4 दिवस अपयश) · तपासणी रांगेत | रोखलेले: 1 दिवस · स्वीकारायचे तर banks.yaml «accept: 3408b52ce00d6814» · Above 2 years to 3 years (general): big change 5.25 → 6.35; Above 3 years to 5 years (general): big change 5.0 → 6.25; Above 5 years (general): big change 5.0 → |
| बँक ऑफ बडोदा (bob) | psu | 2026-12-09T19:56 | 2026-11-12 | 45 | 🟢 ठीक |  |
| बँक ऑफ इंडिया (boi) | psu | — | — | 0 | ✋ हाताने तपासा | HTTP 403 to the datacenter IP (04-12-2026, also robots.txt 403) and HTTP 403 from the GitHub runner too (probe 09-12-2026) — read by hand until the bank opens t |
| कॅनरा बँक (canara) | psu | 2026-12-09T19:56 | 2026-12-09 | 24 | 🟢 ठीक |  |
| सेंट्रल बँक ऑफ इंडिया (cent) | psu | 2026-12-09T19:56 | 2026-11-10 | 30 | 🟢 ठीक |  |
| इंडियन बँक (indian) | psu | 2026-12-09T19:56 | 2026-10-23 | 18 | 🟢 ठीक |  |
| इंडियन ओव्हरसीज बँक (iob) | psu | 2026-12-09T19:56 | 2026-11-10 | 14 | 🟢 ठीक |  |
| पंजाब नॅशनल बँक (pnb) | psu | 2026-12-09T19:56 | 2026-11-05 | 57 | 🟢 ठीक |  |
| पंजाब अँड सिंध बँक (psb) | psu | 2026-12-09T12:45 | 2026-11-14 | 39 | 🟡 जुना दर (0 दिवस अपयश) | table 1: not found on the page (match «Maturity Fixed Deposit Less than Rs\.3 Cr»); no rate rows read from the page |
| युको बँक (uco) | psu | 2026-12-09T19:56 | 2026-12-07 | 24 | 🟢 ठीक |  |
| युनियन बँक ऑफ इंडिया (union) | psu | 2026-12-09T19:56 | 2026-11-21 | 21 | 🟢 ठीक |  |
| महाराष्ट्र राज्य सहकारी बँक (msc) | stcb | 2026-12-09T12:45 | 2026-11-01 | 18 | 🟡 जुना दर (0 दिवस अपयश) | fetch failed: robots.txt unreachable: ConnectTimeout |
| नागपूर जिल्हा मध्यवर्ती सहकारी बँक (nagpur_dccb) | dccb | 2026-12-09T19:56 | — | 8 | 🟢 ठीक | The page prints no effective date — rows carry only our «तपासले दि.» (fetched_at). |
| कोल्हापूर जिल्हा मध्यवर्ती सहकारी बँक (kolhapur_dccb) | dccb | 2026-12-09T19:56 | — | 23 | 🟢 ठीक | The page prints no effective date — rows carry only our «तपासले दि.» (fetched_at). |
| मुंबई जिल्हा मध्यवर्ती सहकारी बँक (mumbai_dccb) | dccb | 2026-12-09T19:56 | 2026-11-04 | 27 | 🟢 ठीक | Read by colspan (BD-26): «Callable Deposit Upto Rs 15.00 Lakhs» spans 4 cells = rate, yield, «Rate Per Annum for Staff / Ex-Staff / Senior Citizen», yield; «abo |
| पुणे जिल्हा मध्यवर्ती सहकारी बँक (pune_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Site resets the connection from the datacenter IP (also HTTP 503 via web fetch, 04-12-2026); the GitHub runner also could not reach robots.txt (connect timeout, |
| नाशिक जिल्हा मध्यवर्ती सहकारी बँक (nashik_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Official website not found (searched 04-12-2026; ndccbank.bank.in / ndccbank.com do not resolve through the runner). |
| नागपूर नागरिक सहकारी बँक (nnsb) | ucb | 2026-12-09T19:56 | — | 6 | 🟢 ठीक | general: no rate printed for 1096–1124 days |
| शिक्षक सहकारी बँक, नागपूर (shikshak_ngp) | ucb | 2026-12-09T19:56 | 2024-10-03 | 24 | 🟢 ठीक | The bank prints one senior-citizen column without an amount limit; read with the below-₹1-crore card (bulk ₹1 crore+ is its own column). Retired-staff columns n |
| श्रीराम अर्बन को-ऑप. बँक, नागपूर (shriram_ngp) | ucb | 2026-12-09T19:56 | 2026-12-01 | 18 | 🟢 ठीक |  |
| दि चिटणवीसपुरा सहकारी बँक, नागपूर (chitnavispura_ngp) | ucb | 2026-12-09T19:56 | — | 6 | 🟢 ठीक | The page prints no effective date. Its slabs share their end days («12 Month To 3 Year», «3 Year To 5 Year») — the shared day is read with the earlier slab (BD- |
| निर्मल अर्बन को-ऑप. बँक, नागपूर (nirmal_ngp) | ucb | 2026-12-09T19:56 | — | 13 | 🟢 ठीक | The page prints no effective date. Two amount columns: below ₹2 crore / above ₹2 crore. |
| तिरुपती अर्बन को-ऑप. बँक, नागपूर (tirupati_ngp) | ucb | 2026-12-09T19:56 | 2026-06-01 | 11 | 🟢 ठीक | Above 3 years the page prints one rate for individuals and another for «other than individual» depositors (societies) — the latter is category institution. ₹5 c |
| साधना सहकारी बँक, नागपूर (sadhana_ngp) | ucb | — | — | 0 | ✋ हाताने तपासा | Rate page is an HTML table (w.e.f. 01/02/2026) but robots.txt answered HTTP 500 (05-12-2026) and timed out from the GitHub runner (probe 09-12-2026) — by RFC 93 |
| अरविंद सहकारी बँक, काटोल (arvind_katol) | ucb | — | — | 0 | ✋ हाताने तपासा | Site resets the connection from the datacenter IP (also HTTP 503 via web fetch, 05-12-2026); the GitHub runner could not reach robots.txt either (connect timeou |
| गांधीबाग सहकारी बँक, नागपूर (gandhibag_ngp) | ucb | — | — | 0 | ✋ हाताने तपासा | gandhibag.bank.in answers «Access to this page is restricted» (https: TLS error) — ownership not confirmed; no rate page found (05-12-2026). A web search (09-12 |
| उमिया अर्बन को-ऑप. बँक, नागपूर (umiya_ngp) | ucb | — | — | 0 | ✋ हाताने तपासा | umiya.bank.in exists but resets the connection (web fetch HTTP 503) — not confirmed as this bank; rate page not found (05-12-2026). |
| समृद्धी को-ऑप. बँक, नागपूर (samruddhi_ngp) | ucb | — | — | 0 | ✋ हाताने तपासा | samruddhi.bank.in exists but resets the connection (web fetch HTTP 503) — not confirmed as this bank; rate page not found (05-12-2026). |
| जनसेवा अर्बन को-ऑप. बँक, नागपूर (jansewa_ngp) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not found (searched 05-12-2026; only IFSC directories). |
| रवी कमर्शियल अर्बन को-ऑप. बँक, नागपूर (ravi_commercial_ngp) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not found (searched 05-12-2026). |
| डॉ. बाबासाहेब आंबेडकर अर्बन को-ऑप. बँक, नागपूर (ambedkar_ucb_ngp) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not found (searched 05-12-2026). |
| नागपूर महानगरपालिका कर्मचारी सहकारी बँक (nmc_karmachari_ngp) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not found (searched 05-12-2026). |
| श्रीकृष्ण को-ऑप. बँक, उमरेड (shrikrishna_umrer) | ucb | — | — | 0 | ✋ हाताने तपासा | Domain shrikrishna.bank.in seen in a web search (09-12-2026); from this container robots.txt gives a TLS error (09-12-2026) — rate page not located; on the runn |
| वर्धमान अर्बन को-ऑप. बँक, नागपूर (wardhaman_ngp) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not found (searched 05-12-2026). |
| टीजेएसबी सहकारी बँक (tjsb) | ucb | 2026-12-09T19:56 | 2026-10-21 | 16 | 🟢 ठीक | Card column = «General / Co-operative Societies / Banks / Trusts / NRO» — the rate a credit society gets. |
| एनकेजीएसबी को-ऑप. बँक (nkgsb) | ucb | 2026-12-09T19:56 | 2026-12-03 | 24 | 🟢 ठीक | general: no rate printed for 731–759 days; senior: no rate printed for 731–759 days |
| एसव्हीसी को-ऑप. बँक (svc) | ucb | 2026-12-09T19:56 | 2026-11-01 | 32 | 🟢 ठीक | Card column includes «Co-op. Societies / Non Scheduled UCBs / Regd. Trusts». Bulk ₹1 crore+ table (changes daily) not read (BD-3). |
| भारत को-ऑप. बँक (मुंबई) (bharat_coop) | ucb | 2026-12-09T19:56 | 2026-09-29 | 20 | 🟢 ठीक |  |
| दि कल्याण जनता सहकारी बँक (kalyan_janata) | ucb | 2026-12-09T19:56 | 2026-09-26 | 22 | 🟢 ठीक | Card for deposits up to ₹100 lakh; bulk ₹100–500 lakh is «50 bps lower» (text only, not computed — BD-6). Tax-saving schemes not read. |
| जीपी पारसिक सहकारी बँक (gp_parsik) | ucb | 2026-12-09T19:56 | 2026-01-20 | 16 | 🟢 ठीक | Card for deposits below ₹100 lakh; NRE column and the 80C tax-saving scheme not read. |
| वसई विकास सहकारी बँक (vasai_vikas) | ucb | 2026-12-09T19:56 | 2025-12-18 | 20 | 🟢 ठीक | general: no rate printed for 548–548 days; senior: no rate printed for 548–548 days |
| देवगिरी नागरी सहकारी बँक (deogiri) | ucb | 2026-12-09T19:56 | 2026-08-17 | 24 | 🟢 ठीक | Senior column is «Senior Citizen (Widow, Handicapped, Blind)»; bulk column «Above 1 Cr». |
| दि अकोला जनता कमर्शियल को-ऑप. बँक (akola_janata) | ucb | 2026-12-09T19:56 | 2026-09-11 | 14 | 🟢 ठीक | general: no rate printed for 181–182 days; senior: no rate printed for 181–182 days |
| सारस्वत को-ऑप. बँक (saraswat) | ucb | 2026-12-09T19:56 | 2026-07-01 | 34 | 🟢 ठीक · दुसऱ्या संकेतस्थळावरून (BankBazaar (bankbazaar.com)) | Bank's own site: robots.txt redirects to a broken address (https://www..saraswat.bank.in/500.aspx) — not read (BD-2). Rates from a third-party page (BD-20): its |
| दि कॉसमॉस को-ऑप. बँक (cosmos) | ucb | 2026-12-09T19:56 | 2026-12-09 | 29 | 🟢 ठीक | www.cosmos.bank.in answers 403; the bank's own rate page at cosmos.bank.in opens (robots allows, 05-12-2026). Card column = «General, Institutional, Co-op Credi |
| डोंबिवली नागरी सहकारी बँक (dombivli_nagari) | ucb | 2026-12-09T19:56 | 2026-10-22 | 20 | 🟢 ठीक | The home page answered 403 (05-12-2026); this deposit page opens (robots allows, 09-12-2026). Card column = «Gen. Public, Regd. Co-op Societies / Hsg. Societies |
| अपना सहकारी बँक (apna) | ucb | 2026-12-09T19:56 | 2025-08-27 | 12 | 🟢 ठीक | general: no rate printed for 731–759 days; general: no rate printed for 1096–1124 days |
| अभ्युदय को-ऑप. बँक (abhyudaya) | ucb | 2026-12-09T00:00 | 2026-09-01 | 16 | 🟢 ठीक · ✍ बँकेच्या दस्तऐवजातून हाताने वाचलेले | The page's HTML tables (w.e.f. 25-08-2025 / 23-04-2025) are inside an HTML comment — not shown to visitors, so not read. What the page shows is the image pdf/En |
| राजारामबापू सहकारी बँक (rajarambapu) | ucb | — | — | 0 | ✋ हाताने तपासा | robots.txt disallows our reader (05-12-2026) — not read. |
| जनता सहकारी बँक, अमरावती (janata_amravati) | ucb | 2026-12-05T00:00 | 2025-05-01 | 21 | 🟢 ठीक · ✍ बँकेच्या दस्तऐवजातून हाताने वाचलेले | general: no rate printed for 366–394 days; general: no rate printed for 731–759 days; general: no rate printed for 1096–1124 days; general: no rate printed for  |
| दि अकोला अर्बन को-ऑप. बँक (akola_urban) | ucb | 2026-12-09T19:56 | 2026-03-01 | 12 | 🟢 ठीक | Bulk ₹100–200 lakh / ₹200 lakh+ cells are printed as text («General - 6.65% Senior Citizen - 7.15%») — not read (BD-3). Tax-benefit scheme not read. |
| खामगाव शहरी सहकारी बँक (khamgaon_urban) | ucb | 2026-12-09T19:56 | 2026-01-05 | 15 | 🟢 ठीक | The page heads the columns «प्रस्तावित व्याजदर ०५/०१/२०२६ पासून» (deposits up to ₹1 crore / above ₹1 crore); read as the bank's rate from that date. Tax-saving  |
| जीएस महानगर को-ऑप. बँक (gs_mahanagar) | ucb | 2026-12-09T19:56 | — | 20 | 🟢 ठीक | The deposit table prints no effective date (the page's «w.e.f. 02/12/2024» belongs to its loan table). Card column = «Individual, Co-op. Institutions and Trust  |
| दि नाशिक मर्चंट्स को-ऑप. बँक (नामको) (nasik_merchants) | ucb | 2026-12-09T19:56 | — | 26 | 🟢 ठीक | The page prints no effective date. Card column «General (For All)». 15 / 37 / 49-month table = special schemes. ₹1 crore+ bulk offer (30/11–11/12/2026) and 80C  |
| मॉडेल को-ऑप. बँक (model_coop) | ucb | 2026-12-09T19:56 | 2026-09-01 | 14 | 🟢 ठीक | Columns «Existing» and «w.e.f. 01.09.2026» — the newer one is read. «12 Months to 18 Months» and «18 Months to 5 years» share 548 days — read with the earlier s |
| जळगाव जनता सहकारी बँक (jalgaon_janata) | ucb | 2026-12-09T19:56 | — | 10 | 🟢 ठीक | general: no rate printed for 427–455 days; general: no rate printed for 457–486 days; general: no rate printed for 549–577 days; general: no rate printed for 11 |
| दि बसीन कॅथॉलिक को-ऑप. बँक (bassein_catholic) | ucb | — | — | 0 | ✋ हाताने तपासा | Home page opens (also from the runner, probe 09-12-2026) but no rate figures are in it — a script-drawn site with no deposit-rate page linked (05-12 / 09-12-202 |
| भारती सहकारी बँक (bharati_pune) | ucb | 2026-12-09T19:56 | 2026-02-01 | 10 | 🟢 ठीक | general: no rate printed for 366–394 days; senior: no rate printed for 366–394 days |
| बॉम्बे मर्कंटाइल को-ऑप. बँक (bombay_mercantile) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not located (05-12-2026). |
| सिटिझन क्रेडिट को-ऑप. बँक (citizen_credit) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not located (05-12-2026). |
| ग्रेटर बॉम्बे को-ऑप. बँक (greater_bombay) | ucb | — | — | 0 | ✋ हाताने तपासा | Home page opens (also from the runner, probe 09-12-2026); its deposit pages print no term-deposit rate table. |
| जळगाव पीपल्स को-ऑप. बँक (jalgaon_peoples) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not located (05-12-2026). |
| जनकल्याण सहकारी बँक (jankalyan) | ucb | 2026-12-09T19:56 | 2026-12-05 | 27 | 🟢 ठीक | Page heads the table «Interest Rate Structure effective from 05.12.2026 to 31.12.2026» — the start date is kept. Bulk column = a single receipt of ₹1 crore and  |
| दि जनलक्ष्मी को-ऑप. बँक, नाशिक (janalaxmi_nashik) | ucb | 2026-12-09T00:00 | 2025-08-01 | 12 | 🟢 ठीक · ✍ बँकेच्या दस्तऐवजातून हाताने वाचलेले | The rate page shows images only (assets/uploads/gallery/gallery_248.jpg «Fixed Deposit & Savings Interest Rates : 01-08-2025»; gallery_247 = loan rates) — hand- |
| जनता सहकारी बँक, पुणे (janata_pune) | ucb | — | — | 0 | ✋ हाताने तपासा | Own website not located; a third-party page (bankbazaar) prints a table but no effective date of the bank — not accepted (BD-20). |
| कल्लाप्पाण्णा आवाडे इचलकरंजी जनता सहकारी बँक (awade_ichalkaranji) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not located (05-12-2026). |
| कराड अर्बन को-ऑप. बँक (karad_urban) | ucb | 2026-12-09T19:56 | 2026-11-01 | 10 | 🟢 ठीक | The «Plain» column of the main table is read (below ₹1 crore — the bulk table has its own date). C.T.D. / pension and R.I.S. columns, tax-saving and Dam Didpat  |
| प्रवरा सहकारी बँक (pravara) | ucb | — | — | 0 | ✋ हाताने तपासा | Official website not located (05-12-2026). |
| सांगली अर्बन को-ऑप. बँक (sangli_urban) | ucb | 2026-12-09T19:56 | 2026-11-02 | 19 | 🟢 ठीक | Below ₹1 crore: «Under 60 / Above 60 years» columns; ₹1 crore and above: one column for all depositors (same effective date). The bank prints cumulative and non |
| सोलापूर जनता सहकारी बँक (solapur_janata) | ucb | 2026-12-09T19:56 | 2025-12-15 | 16 | 🟢 ठीक | «More than 18 months up to 24 months» and «2 years and above …» share 2 years — read with the earlier slab (BD-15). 80C deposit and the separate bulk page not r |
| ठाणे भारत सहकारी बँक (thane_bharat) | ucb | 2026-12-09T19:56 | 2026-01-01 | 14 | 🟢 ठीक | Card column = «General Public & Registered CHS»; senior column = «Senior Citizen, Staff & Ex-Staff Member». 444 days = special. Tax-benefit scheme not read. |
| दि विश्वेश्वर सहकारी बँक, पुणे (vishweshwar_pune) | ucb | 2026-12-09T19:56 | 2026-11-03 | 27 | 🟢 ठीक | general: no rate printed for 366–394 days; general: no rate printed for 731–759 days; general: no rate printed for 1522–1550 days; institution: no rate printed  |
| श्री वीरशैव को-ऑप. बँक, कोल्हापूर (veershaiv_kolhapur) | ucb | — | — | 0 | ✋ हाताने तपासा | The bank's own site calls it «Multi - State Scheduled Bank» (09-12-2026) — not read (BD-44, BD-22). |
| जनसेवा सहकारी बँक, बोरिवली (janaseva_borivali) | ucb | 2026-12-09T19:56 | 2026-05-03 | 8 | 🟢 ठीक | One rate column. Page notes (text only, not computed — BD-6): bulk ₹15 lakh–₹1 crore +0.15%, over ₹1 crore +0.20%; «No other additional rate of interest on term |
| महेश सहकारी बँक, पुणे (mahesh_pune) | ucb | 2026-12-09T19:56 | 2026-05-01 | 18 | 🟢 ठीक | Columns «For Individual», «Senior Citizen (above 60)», «For Single FD Receipt of Rs. 50 Lakhs and Above» (read as general ₹50 lakh+). |
| जिजामाता महिला सहकारी बँक, पुणे (jijamata_pune) | ucb | 2026-12-09T19:56 | — | 21 | 🟢 ठीक | general: no rate printed for 1825–1825 days; institution: no rate printed for 1825–1825 days; senior: no rate printed for 1825–1825 days |
| छ. राजर्षी शाहू सहकारी बँक, पुणे (shahu_pune) | ucb | 2026-12-09T19:56 | 2026-07-16 | 21 | 🟢 ठीक | Columns General / Senior citizen / Co-operative Society (category institution). Bulk ₹1 crore+ rows (12–36 months) not read (BD-3). |
| विश्वास को-ऑप. बँक, नाशिक (vishwas_nashik) | ucb | 2026-12-09T19:56 | 2026-04-20 | 27 | 🟢 ठीक | Second column = «Senior citizen's / Employees / ₹15 lakh+» → read as senior and as general ₹15 lakh+. «18 months + 1 day» = from 549 days, no upper limit printe |
| दि बिझनेस को-ऑप. बँक, नाशिक (business_nashik) | ucb | 2026-12-09T19:56 | 2025-12-26 | 12 | 🟢 ठीक | general: no rate printed for 366–394 days; general: no rate printed for 1096–1124 days; senior: no rate printed for 366–394 days; senior: no rate printed for 10 |
| अहमदनगर मर्चंट्स को-ऑप. बँक (ahmednagar_merchants) | ucb | 2026-12-09T00:00 | 2025-11-19 | 16 | 🟢 ठीक · ✍ बँकेच्या दस्तऐवजातून हाताने वाचलेले | The deposit page shows one image (assets/images/deposite (1).jpg, alt «दिनांक १९/११/२०२५ पासून मुदत ठेवींवरील व्याजदर») — hand-read into bankdar/truth/ahmednaga |
| झोरोस्ट्रियन को-ऑप. बँक (zoroastrian) | ucb | — | — | 0 | ✋ हाताने तपासा | Site opens (robots allows); the home page and personal-banking.aspx (opened 09-12-2026) print loan rates only — no term-deposit rate table found. |
| वर्धा जिल्हा मध्यवर्ती सहकारी बँक (wardha_dccb) | dccb | 2026-12-09T19:56 | 2025-10-01 | 7 | 🟢 ठीक | general: no rate printed for 365–365 days |
| गडचिरोली जिल्हा मध्यवर्ती सहकारी बँक (gadchiroli_dccb) | dccb | 2026-12-09T19:56 | — | 8 | 🟢 ठीक | The page prints no effective date. Its slabs share end days (1 year, 2 years) — the shared day is read with the earlier slab (BD-15). |
| सिंधुदुर्ग जिल्हा मध्यवर्ती सहकारी बँक (sindhudurg_dccb) | dccb | 2026-12-09T19:56 | 2025-07-01 | 30 | 🟢 ठीक | Senior column is «Senior Citizens / Members». Staff column not read. |
| सांगली जिल्हा मध्यवर्ती सहकारी बँक (sangli_dccb) | dccb | 2026-12-09T19:56 | 2023-12-08 | 9 | 🟢 ठीक | Two columns: «सध्याचे व्याजदर» and «दि.०८/१२/२०२३ पासून अंमलात येणारे» — the newer one is read. Same rate for all individual and institution depositors. |
| दि जालना जिल्हा मध्यवर्ती सहकारी बँक (jalna_dccb) | dccb | 2026-12-09T19:56 | 2025-04-02 | 9 | 🟢 ठीक |  |
| दि जळगाव जिल्हा मध्यवर्ती सहकारी बँक (jalgaon_dccb) | dccb | 2026-12-09T19:56 | — | 8 | 🟢 ठीक | The page prints no effective date. «1 year to 3 years» follows «181 days to one year» — the shared day 365 is read with the earlier slab (BD-15). |
| अमरावती जिल्हा मध्यवर्ती सहकारी बँक (amravati_dccb) | dccb | 2026-12-09T19:56 | — | 8 | 🟢 ठीक | regular/general: tenor ranges overlap (271, 730) and (457, 730) |
| भंडारा जिल्हा मध्यवर्ती सहकारी बँक (bhandara_dccb) | dccb | 2026-12-05T00:00 | 2024-07-03 | 24 | 🟢 ठीक · ✍ बँकेच्या दस्तऐवजातून हाताने वाचलेले | The bank's own rate PDF (board meeting 02-07-2024, rates from 03-07-2024; uploaded 15-05-2026) — Marathi font extracts as broken glyphs and merged cells, so han |
| ठाणे जिल्हा मध्यवर्ती सहकारी बँक (thane_dccb) | dccb | 2026-12-05T00:00 | 2026-04-01 | 22 | 🟢 ठीक · ✍ बँकेच्या दस्तऐवजातून हाताने वाचलेले | The bank's own circular (30-03-2026, rates from 01-04-2026) is a scanned image — hand-read into bankdar/truth/thane_dccb.json (BD-21). Columns: revised rate (up |
| चंद्रपूर जिल्हा मध्यवर्ती सहकारी बँक (chandrapur_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Deposits page answers HTTP 404 to the reader (robots.txt 403, 05-12-2026) and HTTP 404 from the GitHub runner too (probe 09-12-2026); no dated rate table found. |
| यवतमाळ जिल्हा मध्यवर्ती सहकारी बँक (yavatmal_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Site resets the connection from the datacenter IP (05-12-2026). The GitHub runner could not reach robots.txt either (connect timeout, probe 09-12-2026); a web s |
| गोंदिया जिल्हा मध्यवर्ती सहकारी बँक (gondia_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Site resets the connection from the datacenter IP (05-12-2026). The GitHub runner could not reach robots.txt either (connect timeout, probe 09-12-2026); a web s |
| अकोला-वाशीम जिल्हा मध्यवर्ती सहकारी बँक (akola_washim_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | TLS error from the datacenter IP (05-12-2026); rate page not located. The GitHub runner also got a TLS error on robots.txt (probe 09-12-2026). |
| सातारा जिल्हा मध्यवर्ती सहकारी बँक (satara_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Site resets the connection from the datacenter IP (05-12-2026). The GitHub runner could not connect either (probe 09-12-2026). |
| सोलापूर जिल्हा मध्यवर्ती सहकारी बँक (solapur_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | The «Interest Rate» page opens (runner probe 09-12-2026) but its rates are loaded later by a script POST call (product_other_ajax.php) — not in the page; our re |
| दि नांदेड जिल्हा मध्यवर्ती सहकारी बँक (nanded_dccb) | dccb | 2026-12-09T19:56 | 2025-01-01 | 6 | 🟢 ठीक | Two columns: «दि 31.12.2024 पासून» and «दि 01.01.2025 पासून अंमलात येणारे» — the newer one is read. «1 वर्ष ते 5 वर्षापर्यंत» and «5 ते 10 वर्षापर्यंत» share 5  |
| रत्नागिरी जिल्हा मध्यवर्ती सहकारी बँक (ratnagiri_dccb) | dccb | 2026-12-09T19:56 | 2025-07-01 | 7 | 🟢 ठीक | The same table prints «Institutions' Reserve, Bad Debt & Risk Fund Investments 7.00%» without a period — not a tenor row, shown here only. ₹1 crore+ bulk table  |
| लातूर जिल्हा मध्यवर्ती सहकारी बँक (latur_dccb) | dccb | 2026-12-09T19:56 | 2023-02-01 | 12 | 🟢 ठीक | Card column = «Individual Depositors / Institutions / Primary Co-ops / Banks» (effective 01.02.2023 as printed). A second, shorter undated table on the same pag |
| अहिल्यानगर (अहमदनगर) जिल्हा मध्यवर्ती सहकारी बँक (ahmednagar_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Site answers HTTP 403 to the reader (05-12-2026) and to the GitHub runner (probe 09-12-2026) — not retried (BD-2). |
| छत्रपती संभाजीनगर जिल्हा मध्यवर्ती सहकारी बँक (sambhajinagar_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Official website not located (05-12-2026). |
| बीड जिल्हा मध्यवर्ती सहकारी बँक (beed_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | beeddccb.bank.in gives a TLS error — ownership not confirmed; no rate page found (05-12-2026). |
| बुलढाणा जिल्हा मध्यवर्ती सहकारी बँक (buldhana_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Official website not located (05-12-2026). |
| धुळे-नंदुरबार जिल्हा मध्यवर्ती सहकारी बँक (dhule_nandurbar_dccb) | dccb | 2026-12-09T19:56 | — | 14 | 🟢 ठीक | general: no rate printed for 731–760 days; senior: no rate printed for 731–760 days |
| धाराशिव जिल्हा मध्यवर्ती सहकारी बँक (dharashiv_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | dharashivdcc.bank.in gives a TLS error — ownership not confirmed; no rate page found (05-12-2026). |
| परभणी जिल्हा मध्यवर्ती सहकारी बँक (parbhani_dccb) | dccb | — | — | 0 | ✋ हाताने तपासा | Home page opens (also from the runner, probe 09-12-2026) but has no deposit-rate page. Its recruitment lists name «Parbhani_Hingoli» — no separate Hingoli DCCB  |
| रायगड जिल्हा मध्यवर्ती सहकारी बँक (raigad_dccb) | dccb | 2026-12-09T19:56 | — | 11 | 🟢 ठीक | www.rdcc.bank.in opens (the bare host gives a TLS error). The page prints no effective date. «Below 1 crore» column read; the «Above 1 Crore» column (mostly non |
| दि भंडारा अर्बन को-ऑप. बँक (bhandara_ucb) | ucb | 2026-12-09T19:56 | — | 7 | 🟢 ठीक | Not the Bhandara DCCB. No effective date on the page. «1 to 2 Years», «2 to 3 Years» … share the end year → the later slab from the next day (BD-15). Saving 2.7 |
| श्री आनंद नागरी सहकारी बँक, चंद्रपूर (anand_chandrapur) | ucb | 2026-12-09T19:56 | 2024-01-01 | 5 | 🟢 ठीक | Rates «W.E.F. 01.01.2024» — the page still shows this date (09-12-2026). The «extra» rows (senior / women / societies ₹25 lakh+ / super senior) are additions, k |
| श्री कन्यका नागरी सहकारी बँक, चंद्रपूर (kanyaka_chandrapur) | ucb | 2026-12-09T00:00 | 2026-08-01 | 7 | 🟢 ठीक · ✍ बँकेच्या दस्तऐवजातून हाताने वाचलेले | general: no rate printed for 366–455 days; general: no rate printed for 1096–1185 days |
| दि यवतमाळ अर्बन को-ऑप. बँक (yavatmal_urban) | ucb | 2026-12-09T00:00 | 2025-08-15 | 16 | 🟢 ठीक · ✍ बँकेच्या दस्तऐवजातून हाताने वाचलेले | The page prints «Rate of Interest W.E.F. 15 August 2025» and the rates only as an image (wp-content/uploads/2026/02/Fixed-Deposit-Chart.jpg) — hand-read into ba |
| दि वाशीम अर्बन को-ऑप. बँक (washim_urban) | ucb | — | — | 0 | ✋ हाताने तपासा | robots.txt unreachable from this container (TLS error, 09-12-2026; HTTP 503 via web fetch) — by BD-2 not read; on the runner probe list. |
| समर्थ अर्बन को-ऑप. बँक, धाराशिव (उस्मानाबाद) (samarth_dharashiv) | ucb | — | — | 0 | ⛔ RBI निर्बंध (2025-10-06 पासून) — वाचत नाही | Under RBI Directions from 2025-10-06, extended to 2027-01-07 (RBI press release) — not read; shown only in «निर्बंध असलेल्या बँका». |
| दि पुसद अर्बन को-ऑप. बँक (pusad_urban) | ucb | — | — | 0 | ⛔ RBI निर्बंध (2025-11-06 पासून) — वाचत नाही | Under RBI Directions from 2025-11-06, extended to 2027-02-07 (RBI press release) — not read; shown only in «निर्बंध असलेल्या बँका». |
| दि कोणार्क अर्बन को-ऑप. बँक, उल्हासनगर (konark_ulhasnagar) | ucb | — | — | 0 | ⛔ RBI निर्बंध (2024-04-23 पासून) — वाचत नाही | Under RBI Directions from 2024-04-23, extended to 2027-01-23 (RBI press release) — not read; shown only in «निर्बंध असलेल्या बँका». |
