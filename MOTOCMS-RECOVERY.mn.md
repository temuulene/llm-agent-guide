# MotoCMS unsafe болсон сайтыг сэргээх заавар

Энэ заавар нь MotoCMS сайт Google Safe Browsing эсвэл Search Console дээр unsafe гэж гарсан үед, ялангуяа хэрэглэгчдийг хортой сайт руу чиглүүлж байна гэж анхааруулсан үед ашиглагдана.

Ийм үед энэ нь зүгээр нэг эвдэрсэн хуудас биш.
Ихэнхдээ нэвтрэх эрх алдагдаж, сайт эвдэгдсэн гэсэн үг.

## Энэ анхааруулга ихэвчлэн юу гэсэн үг вэ

Safe Browsing дээр хортой сайт руу чиглүүлж байна гэж гарвал нийтлэг шалтгаанууд нь:

- malicious redirect
- injected external JavaScript
- iframe эсвэл embedded resource нь муу domain-оос ачаалж байгаа
- серверийн файлууд эвдэгдсэн
- админ эсвэл хостингийн нэвтрэх мэдээлэл алдагдсан

Чухал:
Google өөрөө browser warning нь context-оос хамаарч өөр байж болно гэж тайлбарладаг.
Тиймээс Search Console-ийн Security Issues тайланг хамгийн найдвартай эх сурвалж гэж үзэж шалга.

## Эхний 2 цагт хийх зүйлс

### 1. Үүнийг аюулгүй байдлын осол гэж үз

- Байгууллагадаа шууд мэдэгд.
- Энгийн вэбсайт засвар гэж бүү хар.
- Цаг, үйлдэл, үр дүнгээ тэмдэглэсэн ослын журнал хөтөл.

### 2. Хэрэгтэй бүх нэвтрэх эрхээ баталгаажуул

Хэн дараах зүйлийг хянаж байгааг тодорхой болго:

- MotoCMS admin
- hosting control panel
- SFTP эсвэл FTP
- өгөгдлийн сангийн нэвтрэх эрх
- domain registrar
- DNS
- Google Search Console
- analytics, tag manager

Хэрэв ах чинь зөвхөн MotoCMS админ эрхтэй бол энэ нь хэрэгтэй ч бүрэн цэвэрлэхэд хангалтгүй байж болно.

Хэрэв Safe Browsing анхааруулга нь MotoCMS-ийн нэвтрэх хуудсан дээр өөр дээр нь гарч байвал нууц үгээ сольж, хостингийн түвшний шалгалт эхлүүлэхээс өмнө нэвтрэх мэдээллээ оруулахыг эрсдэлтэй гэж үз.

### 3. Өөрчлөлт хийхээс өмнө нөөц хуулбар ав

- бүтэн сайтын backup эсвэл хостингийн snapshot ав
- боломжтой бол өгөгдлийн санг export хий
- сэжигтэй хуудас, script-ийн хуулбарыг шалгалтад хадгал

Анхаар:
Backup бол аюулгүй хадгалсан хуулбар болохоос цэвэр төлөвийн баталгаа биш.

### 4. Нууц үгүүдээ соль

Яаралтай соль:

- MotoCMS admin user-ууд
- hosting account
- SFTP эсвэл FTP user
- database user
- registrar account
- сэргээх үйл явцтай холбоотой админ имэйл

Хэрэв боломжтой бол хоёр шатлалт баталгаажуулалт асаа.

## Google тал дээр эхэлж шалгах зүйлс

### 1. Search Console Security Issues

Эндээс тэмдэглэ:

- issue category
- sample URL-ууд
- илэрсэн огноо
- нэгээс олон issue байгаа эсэх

Ганц browser, ганц улсаас анхааруулга харагдсан эсэх дээр бүү найд.

### 2. URL Inspection

Дараах URL дээр шалга:

- нүүр хуудас
- шаардлагатай бол админ нэвтрэх хуудас
- Security Issues дээр гарсан URL-ууд

### 3. Safe Browsing status page

Нийтийн status checker нь хурдан дохио өгнө.
Гэхдээ эзэмшигчийн түвшний шалгалтад Search Console илүү чухал.

## MotoCMS дотор эхэлж шалгах зүйлс

MotoCMS админ хэсэг бол хурдан анхан шатны шалгалт хийх сайн эхлэл.
Сүүлд нэмэгдсэн, танихгүй, шаардлагагүй зүйлсийг шалга.

Эхэлж шалгах хэсгүүд:

- танихгүй админ хэрэглэгч болон role change
- header, footer custom code
- гаднын script ачаалдаг analytics snippet
- HTML widget, embed, popup, third-party block
- SEO field доторх сэжигтэй script эсвэл redirect
- оруулсан файл, media asset доторх сэжигтэй нэртэй файл

Хэрэв redirect зөвхөн зарим улс, төхөөрөмж, browser дээр гарч байвал conditional redirect эсвэл third-party script сэжиглэ.

## Хостинг эсвэл файл түвшинд шалгах зүйлс

Ихэнхдээ хамгийн чухал хэсэг нь энэ.
Хостинг эсвэл SFTP эрхтэй хүнээр дараахыг шалгуул:

- сүүлд өөрчлөгдсөн PHP, JS, HTML, template file
- hidden iframe эсвэл obfuscated JavaScript
- танихгүй redirect rule
- scheduled job эсвэл cron
- upload folder доторх танихгүй файл
- common include эсвэл shared template file доторх injected code

Хостингийн үйлчилгээ үзүүлэгчээс дараахыг хүс:

- account malware scan
- changed-file list
- ижил account дээр өөр site-ууд affected болсон эсэх

## Цэвэрлэх стратеги

Хамгийн бага эрсдэлтэй, хамгийн баталгаатай аргыг сонго.

### Хувилбар A: Гараар цэвэрлэх

Зөвхөн хорт код хаана байгааг тодорхой мэдэж, хамрах хүрээг нь ойлгож байвал ашигла.

- malicious script, redirect-ийг устга
- suspicious admin user-ийг устга
- harmful upload, injected widget-ийг устга
- MotoCMS core, theme, extension update байвал update хий

### Хувилбар B: Цэвэр backup-оос сэргээх

Эвдрэлээс өмнөх цэвэр backup байгаа, түүндээ итгэж байвал ашигла.

- clean point-оос file, database restore хий
- дараа нь credential-ээ сольж, software update хий
- entry point-ийг ойлгохын тулд одоогийн suspicious file-уудтай харьцуул

### Хувилбар C: Гол файлуудаа шинээр босгох

Одоогийн файл ч итгэлгүй, backup ч итгэлгүй бол хэрэглэ.

- clean MotoCMS file-уудаа дахин тавь
- зөвхөн clean content-оо migrate хий
- integration-уудаа нэг нэгээр нь буцааж нэм

## Дахин шалгуулах хүсэлт өгөхөөс өмнө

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
- нэвтрэх эрхүүдээ цуглуул
- snapshot, backup ав
- password-уудаа соль
- Search Console issue, sample URL-уудаа шалга

### 4-12 дахь цаг

- MotoCMS admin дотор injected code, unknown user шалга
- hosting file, recent modification шалга
- үйлчилгээ үзүүлэгчээс malware scan, changed-file list ав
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
- удирдлагад өгөх тайлбарын ноорог гаргах
- technical finding-ийг энгийн англи хэл рүү хөрвүүлэх
- хостингийн үйлчилгээ үзүүлэгчид илгээх message бэлдэх
- raw incident note-уудаас timeline гаргах

Бүү paste хий:

- credential
- full sensitive log
- confidential config file
- personal data

## Удирдлагад өгөх тайлбарын загвар

Ингэж хэлж болно:

> We identified that the website is currently flagged by Google Safe Browsing because it appears to redirect visitors to harmful content. We are treating this as a security incident, not a normal content issue. We are currently reviewing Search Console findings, rotating credentials, checking MotoCMS admin and hosting files, and working to remove the malicious code path before requesting a Google review.

## Хамгийн чухал reality check

Хамгийн чухал санаа нь энэ:

MotoCMS админ эрх хэрэгтэй.
Гэхдээ халдвар хостингийн файл, серверийн дүрэм, editor-оос гадуур шургалуулсан script дотор байвал админ эрх ганцаараа бүрэн шийдэхгүй.

Шаардлагатай бол ах чинь cleanup-ийн хамгийн зохион байгуулалттай зохицуулагч нь байж чадна. Хостингийн үйлчилгээ үзүүлэгч эсвэл файл түвшний эрхтэй хүн засварын нэг хэсгийг хийсэн ч гэсэн энэ нь үнэ цэнтэй үүрэг хэвээр байна.