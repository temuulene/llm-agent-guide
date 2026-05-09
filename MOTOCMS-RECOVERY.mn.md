# MotoCMS unsafe site сэргээх playbook

Энэ playbook нь MotoCMS сайт Google Safe Browsing эсвэл Search Console дээр unsafe гэж гарсан үед, ялангуяа visitors-ийг harmful website руу явуулж байна гэж анхааруулсан үед ашиглагдана.

Ийм үед энэ нь зүгээр нэг эвдэрсэн page биш.
Ихэнхдээ compromise болсон гэсэн үг.

## Энэ warning ихэвчлэн юу гэсэн үг вэ

Safe Browsing дээр harmful website руу явуулж байна гэж гарвал нийтлэг шалтгаанууд нь:

- malicious redirect
- injected external JavaScript
- iframe эсвэл embedded resource нь муу domain-оос ачаалж байгаа
- server file-ууд hack болсон
- admin эсвэл hosting credential алдагдсан

Чухал:
Google өөрөө browser warning нь context-оос хамаарч өөр байж болно гэж тайлбарладаг.
Тиймээс Search Console-ийн Security Issues report-ийг source of truth гэж үзэж шалга.

## Эхний 2 цагт хийх зүйлс

### 1. Үүнийг security incident гэж үз

- Байгууллагадаа шууд мэдэгд.
- Энгийн website edit гэж бүү хар.
- Цаг, үйлдэл, үр дүнтэй incident log хөтөл.

### 2. Хэрэгтэй бүх access-аа баталгаажуул

Хэн дараах зүйлийг хянаж байгааг тодорхой болго:

- MotoCMS admin
- hosting control panel
- SFTP эсвэл FTP
- database access
- domain registrar
- DNS
- Google Search Console
- analytics, tag manager

Хэрэв ах чинь зөвхөн MotoCMS admin access-тэй бол энэ нь хэрэгтэй ч бүрэн цэвэрлэхэд хангалтгүй байж болно.

Хэрэв Safe Browsing warning нь MotoCMS admin login page дээр өөр дээр нь гарч байвал password-аа сольж, hosting-level investigation эхлүүлэхээс өмнө credential оруулахыг эрсдэлтэй гэж үз.

### 3. Өөрчлөлт хийхээс өмнө backup ав

- full site backup эсвэл hosting snapshot ав
- боломжтой бол database export хий
- сэжигтэй page, script-ийн хуулбарыг investigation-д хадгал

Анхаар:
Backup бол safety copy болохоос clean state-ийн баталгаа биш.

### 4. Нууц үгүүдээ соль

Яаралтай соль:

- MotoCMS admin user-ууд
- hosting account
- SFTP эсвэл FTP user
- database user
- registrar account
- recovery flow-т холбоотой admin email account

Хэрэв боломжтой бол two-factor authentication асаа.

## Google тал дээр эхэлж шалгах зүйлс

### 1. Search Console Security Issues

Эндээс тэмдэглэ:

- issue category
- sample URL-ууд
- илэрсэн огноо
- нэгээс олон issue байгаа эсэх

Ганц browser, ганц улсаас warning харагдсан эсэх дээр бүү найд.

### 2. URL Inspection

Дараах URL дээр шалга:

- homepage
- шаардлагатай бол admin login page
- Security Issues дээр гарсан URL-ууд

### 3. Safe Browsing status page

Public status checker нь хурдан signal өгнө.
Гэхдээ owner-level шалгалтад Search Console илүү чухал.

## MotoCMS дотор эхэлж шалгах зүйлс

MotoCMS admin бол хурдан triage хийх сайн эхлэл.
Сүүлд нэмэгдсэн, танихгүй, шаардлагагүй зүйлсийг шалга.

Эхэлж шалгах хэсгүүд:

- танихгүй admin user болон role change
- header, footer custom code
- external script ачаалдаг analytics snippet
- HTML widget, embed, popup, third-party block
- SEO field доторх сэжигтэй script эсвэл redirect
- uploaded file, media asset доторх сэжигтэй нэртэй файл

Хэрэв redirect зөвхөн зарим улс, төхөөрөмж, browser дээр гарч байвал conditional redirect эсвэл third-party script сэжиглэ.

## Hosting эсвэл file level дээр шалгах зүйлс

Ихэнхдээ хамгийн чухал хэсэг нь энэ.
Hosting эсвэл SFTP access-тэй хүнээр дараахыг шалгуул:

- сүүлд өөрчлөгдсөн PHP, JS, HTML, template file
- hidden iframe эсвэл obfuscated JavaScript
- танихгүй redirect rule
- scheduled job эсвэл cron
- upload folder доторх танихгүй файл
- common include эсвэл shared template file доторх injected code

Hosting provider-оос дараахыг хүс:

- account malware scan
- changed-file list
- ижил account дээр өөр site-ууд affected болсон эсэх

## Цэвэрлэх стратеги

Хамгийн бага эрсдэлтэй, хамгийн баталгаатай аргыг сонго.

### Option A: Гараар цэвэрлэх

Зөвхөн malicious code хаана байгааг тодорхой мэдэж, scope-ийг ойлгож байвал ашигла.

- malicious script, redirect-ийг устга
- suspicious admin user-ийг устга
- harmful upload, injected widget-ийг устга
- MotoCMS core, theme, extension update байвал update хий

### Option B: Known-clean backup-оос restore хийх

Compromise-оос өмнөх цэвэр backup байгаа, түүндээ итгэж байвал ашигла.

- clean point-оос file, database restore хий
- дараа нь credential-ээ сольж, software update хий
- entry point-ийг ойлгохын тулд одоогийн suspicious file-уудтай харьцуул

### Option C: Critical file-уудаа дахин босгох

Одоогийн file ч итгэлгүй, backup ч итгэлгүй бол хэрэглэ.

- clean MotoCMS file-уудаа дахин тавь
- зөвхөн clean content-оо migrate хий
- integration-уудаа нэг нэгээр нь буцааж нэм

## Review request өгөхөөс өмнө

Хэт эрт Request Review дарж болохгүй.

Дараахыг баталгаажуул:

- бүх listed security issue fixed болсон
- harmful redirect алга болсон
- suspicious user устсан
- password-ууд солигдсон
- software, integration-ууд update болсон
- hosting-level malicious file-ууд устсан
- affected URL-уудаа дахин шалгасан

Google review request дээрээ дараахыг тодорхой тайлбарлахыг хүсдэг:

- юу болсон байсан
- юуг яаж зассан
- эцсийн үр дүн ямар болсон

## 24 цагийн бодит төлөвлөгөө

### Эхний 4 цаг

- байгууллагадаа мэдэгд
- access-уудаа цуглуул
- snapshot, backup ав
- password-уудаа соль
- Search Console issue, sample URL-уудаа шалга

### 4-12 дахь цаг

- MotoCMS admin дотор injected code, unknown user шалга
- hosting file, recent modification шалга
- provider-оос malware scan, changed-file list ав
- malicious code path-ийг арилга эсвэл isolate хий

### 12-24 дахь цаг

- сайтаа дахин тест хий
- Search Console-оо дахин шалга
- cleanup-аа баримтжуул
- үнэхээр цэвэр болсон бол review request өг

## AI юунд аюулгүй тус болж чадах вэ

AI хэрэгтэй, гэхдээ secrets-д биш.

Аюулгүй хэрэглээ:

- cleanup checklist болгох
- manager update draft хийх
- technical finding-ийг plain English болгох
- hosting provider-д бичих message бэлдэх
- raw incident note-уудаас timeline гаргах

Бүү paste хий:

- credential
- full sensitive log
- confidential config file
- personal data

## Manager update template

Ингэж хэлж болно:

> We identified that the website is currently flagged by Google Safe Browsing because it appears to redirect visitors to harmful content. We are treating this as a security incident, not a normal content issue. We are currently reviewing Search Console findings, rotating credentials, checking MotoCMS admin and hosting files, and working to remove the malicious code path before requesting a Google review.

## Хамгийн чухал reality check

Хамгийн чухал санаа нь энэ:

MotoCMS admin access хэрэгтэй.
Гэхдээ халдвар hosting file, server rule, editor-оос гадуур injected script дотор байвал admin access ганцаараа бүрэн шийдэхгүй.

Шаардлагатай бол ах чинь cleanup-ийн хамгийн зохион байгуулалттай coordinator нь байж чадна. Hosting provider эсвэл file-level access-тэй хүн remediation-ийн нэг хэсгийг хийсэн ч гэсэн энэ нь үнэ цэнэтэй үүрэг хэвээр байна.