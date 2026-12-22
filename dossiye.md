# Tahdid aktori dossiyesi: Lazarus Group (G0032)

**TLP:CLEAR** · Muallif: Javohir · Sana: 2026-12-08 · ATT&CK v20

## 1. Qisqacha
Lazarus Group — Shimoliy Koreya bilan bog‘langan, kamida 2009-yildan faol guruh. Ochiq hisobotlarda josuslik, moliyaviy daromad va vayronkor operatsiyalar qayd etilgan [1][4][6]. NavoiyTech fishing, zararli fayl va ma’lumot chiqarish usullarini kuzatishi kerak [2][6].

## 2. Identifikatsiya

| Maydon | Qiymat | Manba |
|---|---|---|
| Nom/ID | Lazarus Group (G0032) | [1] |
| Tur/faollik | Shimoliy Koreya bilan bog‘liq; kamida 2009-yildan | [1][4] |

| Alias | Vendor/tashkilot | Manba |
|---|---|---|
| HIDDEN COBRA | AQSh hukumati | [1][4] |
| ZINC | Microsoft | [1][5] |
| Diamond Sleet | Microsoft | [1][5] |

Aliaslar vendor klasterlari bo‘lib, har doim aynan teng emas [1][5].

## 3. Motivatsiya
Josuslik, moliyaviy daromad va vayronkor operatsiyalar [1][4][6].

## 4. Nishonlar
Nishonlar: mudofaa, aerokosmik, hukumat, moliya va kripto; AQSh, Isroil, Avstraliya, Rossiya, Hindiston va Yevropa [2][3][4][6]. NavoiyTech yoki Markaziy Osiyo bevosita tasdiqlanmagan.

## 5. TTP jadvali

| Taktika | ID | Protsedura: aktor nima qilgan | Manba |
|---|---|---|---|
| Initial Access | T1566.003 | LinkedIn’da soxta ish taklifi bilan xodimga murojaat qilgan | [2][6] |
| Initial Access | T1566.002 | Zararli fayl/ISO joylangan bulut havolasini yuborgan | [2][6] |
| Initial Access | T1566.001 | Zararli Word hujjatli email yuborgan | [1][2] |
| Execution | T1059.005 | DOTM ichidagi VBA makros bilan kodlangan DLL’ni ajratgan | [2] |
| Persistence | T1547.001 | LNK faylini Startup papkasiga joylagan | [2] |
| Discovery | T1087.002 | Active Directory’dan xodim va administratorlar ro‘yxatini olgan | [2] |
| Command and Control | T1071.001 | HTTP/HTTPS orqali C2 bilan aloqa qilgan | [1][2][6] |
| Exfiltration | T1567.002 | Moslashtirilgan dbxcli orqali fayllarni Dropbox’ga uzatgan | [2][3] |
| Defense Evasion | T1574.002 | Qonuniy dastur orqali zararli DLL’ni yonma-yon yuklagan | [6] |
| Defense Evasion | T1480 | Payload ochilishini qurilma/ota-jarayon qiymatlari bilan cheklagan | [6] |

## 6. Vositalar

| S-ID | Nomi | Turi | Manba |
|---|---|---|---|
| S0694 | DRATzarus | malware | [2] |
| S0678 | Torisma | malware | [2] |
| S0174 | Responder | tool | [1] |

## 7. Kampaniyalar

| Kampaniya | Davr | Tavsif | Manba |
|---|---|---|---|
| Operation Dream Job | 2019–2020 | Soxta ish takliflari, zararli havola/hujjatlar va josuslik | [2] |
| Operation In(ter)ception | 2019–2020 | LinkedIn fishingi, ko‘p bosqichli zararli dastur va ma’lumot chiqarish | [3] |

## 8. Atribusiya
MITRE Operation Dream Job’ni Lazarus amalga oshirgan bo‘lishi ehtimoliy kampaniya deb ko‘rsatadi [2]. ESET 2023-yil Ispaniya hujumini Lazarus/DreamJob bilan yuqori ishonchda bog‘lagan; dalillar LinkedIn lures, zararli dastur o‘xshashligi va infratuzilma aloqalarini o‘z ichiga oladi [6].

**Ishonch:** Ispaniya hodisasi uchun yuqori; barcha Lazarus klasterlarini bitta operator deb tenglashtirishda o‘rta. MITRE bu nom bir nechta operatorlar uchun soyabon bo‘lishi mumkinligini qayd etadi [1].

**Muqobil gipoteza:** o‘xshashlik boshqa Shimoliy Koreya operatori, vosita almashgan klaster yoki Lazarusni taqlid qiluvchi aktor bilan izohlanishi mumkin; TTP o‘xshashligi yakka o‘zi atribusiya uchun yetarli emas [1].

## 9. Relevantlik

| Mezon | Baho | Asos |
|---|---|---|
| Niyat | Yuqori | Josuslik va moliyaviy maqsadlar [1][4][6] |
| Imkoniyat | Yuqori | Fishing, zararli fayl, ichki discovery va exfiltration [2][6] |
| Fursat | O‘rta | Email, ijtimoiy tarmoq va bulut xizmatlari hujum imkonini beradi; mahalliy dalil yo‘q |
| Umumiy | O‘rta | NavoiyTech’da Lazarus faolligi tasdiqlanmagan; loglar tekshirilsin |

## 10. Detection ustuvorliklari

| # / ID | Nega birinchi | Kuzatiladigan belgi | Ma’lumot manbasi | Ustma-ustmi* |
|---|---|---|---|---|
| 1 · T1566.002 | Dastlabki kirish vektori | Shubhali havola/domen, ommaviy bir xil xabar | Email gateway, proxy, DNS | ha |
| 2 · T1059.005 | Makros keyingi kodni ishga tushirishi mumkin | Office’dan noodatiy child-process/skript | EDR, Sysmon, process tree | yo‘q |
| 3 · T1087.002 | Hisoblarni sanash imtiyozli akkauntlarni aniqlashga yordam beradi | Kutilmagan LDAP/AD enumeration | Domain Controller Security/Directory Service loglari | yo‘q |

*Ustma-ustlik avvalgi tahlildagi qiymatlar; Sandbagg3r qatlami bilan yakuniy tekshirish shart.

## 11. Ochiq savollar
NavoiyTech’da shunga o‘xshash fishing, makros bajarilishi yoki noodatiy AD so‘rovlari bormi? Email, proxy, EDR va Domain Controller loglari qamrovi yetarlimi?

## 12. Manbalar
[1] MITRE ATT&CK — Lazarus Group, 2026-07-31, https://attack.mitre.org/groups/G0032/ · katalog · B
[2] MITRE ATT&CK — Operation Dream Job, 2026-07-31, https://attack.mitre.org/campaigns/C0022/ · katalog · B
[3] ESET — Operation In(ter)ception, 2020-06-17, https://www.eset.com/us/about/newsroom/press-releases/operation-interception-starting-with-a-linkedin-message-threat-actors-went-after-both-secret-inf-4/ · vendor · B
[4] FBI/CISA/U.S. Treasury — TraderTraitor, 2022-04-18, https://www.ic3.gov/CSA/2022/220418.pdf · hukumat ogohlantirishi · A
[5] Microsoft — Threat actor naming, 2026-11-12, https://learn.microsoft.com/en-us/defender-xdr/microsoft-threat-actor-naming · vendor · B
[6] ESET — Lazarus luring employees with trojanized coding challenges, 2023-09-29, https://www.eset.com/blog/en/research/lazarus-luring-employees-trojanized-coding-challenges-case-spanish-aerospace-company/ · vendor · B


Eslatma: `Sandbagg3r` — `NavoiyTech` kabi lab/o‘quv muhiti uchun o‘ylab topilgan fiktiv guruh/qavat nomi; bu yerda haqiqiy APT guruhga ishora qilinmaydi.