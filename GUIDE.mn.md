# LLM агентуудыг ажилдаа бодитоор ашиглах гарын авлага

Энэ гарын авлага нь дараах хүнд зориулагдсан:

- дундаж түвшний англи хэлтэй
- компьютер дээр ерөнхий ажил сайн хийдэг
- програмист биш
- AI-ийг зугаа биш, бодит ажилд ашиглахыг хүсдэг
- одоохондоо төлбөртэй subscription авах мөнгө байхгүй
- ажил дээрээ ялгарч, илүү сайн боломж руу дөхөхийг хүсдэг

Гол санаа нь энгийн:

Та эхлээд программист болох шаардлагагүй.
Харин тодорхойгүй ажлыг тодорхой зорилт болгож, AI-д зөв даалгавар өгч чаддаг хүн болох хэрэгтэй.

Тэгж байж та бусдаас ялгарна.

## Энэ материалд юу байгаа вэ

- Англи дэлгэрэнгүй гарын авлага: `README.md`
- Монгол гарын авлага: энэ файл
- Англи вэб хувилбар: `index.html`
- Монгол вэб хувилбар: `mn/index.html`

## Энэ гарын авлагыг яаж ашиглах вэ

Бүгдийг нь цээжлэх хэрэггүй.
Ажлын гарын авлага шиг ашигла.

- эхний хэсгийг уншаад ерөнхий стратегиа ойлго
- өөрт хэрэгтэй prompt-уудаа аваад турш
- вэбсайттай холбоотой нэг ажил сонго
- оффис, лабораторийн нэг ажил сонго
- ажилласан зүйлийг хадгал, ажиллаагүйг нь хая

Жишээ prompt-уудын ихэнхийг англиар үлдээсэн. Учир нь олон AI хэрэгсэл англиар өгсөн зааврыг илүү тогтвортой ойлгодог.

Хамгийн том алдаа бол буруу оролдох биш.
Хамгийн том алдаа бол олон хоног уншаад, бодит ажил дээрээ огт туршихгүй байх.

## Онцгой нөхцөл: MotoCMS сайт unsafe болсон бол

Энэ нь энгийн вэбсайтын сайжруулалтын ажил биш болсон гэсэн үг.
Энэ бол аюулгүй байдлын ослын хариу арга хэмжээний ажил.

Хэрэв Google Safe Browsing дээр сайт unsafe гэж гарч, хэрэглэгчдийг хортой сайт руу чиглүүлж байна гэж байвал хамгийн боломжит шалтгаанууд нь:

- malicious redirect
- injected script эсвэл iframe
- админ эсвэл хостингийн нэвтрэх эрх алдагдсан
- page editor-оос гадуур файлд хорт код орсон

Чухал:
Google өөрөө browser warning нь context-оос хамаарч өөр байж болно гэж тайлбарладаг.
Тиймээс яг юу илэрсэн, цэвэрлэгдсэн эсэхийг шалгахдаа Search Console Security Issues-ийг хамгийн найдвартай эх сурвалж гэж үз.

### Юуны түрүүнд хийх зүйлс

1. Байгууллагадаа мэдэгдээд, үүнийг энгийн контент засвар гэж бүү үз.
2. Дараах нэвтрэх эрхүүдийг баталгаажуул: MotoCMS админ, хостингийн самбар, SFTP эсвэл FTP, өгөгдлийн сан, домэйн бүртгэгч, DNS, Search Console, analytics, tag manager.
3. Өөрчлөлт хийхээс өмнө бүтэн нөөц хуулбар эсвэл snapshot ав, гэхдээ тэр хуулбарыг цэвэр гэж бүү үз.
4. MotoCMS admin, hosting, SFTP эсвэл FTP, database, registrar, admin email-уудын нууц үгийг соль.
5. Search Console Security Issues дотроос яг ямар issue, ямар sample URL-ууд гарсныг шалга.
6. Хостингийн үйлчилгээ үзүүлэгчээр дансыг шалгуулж, сүүлд өөрчлөгдсөн файлуудын жагсаалт ав.

### Яагаад зөвхөн админ эрх хангалтгүй байж болох вэ

MotoCMS админ эрх хэрэгтэй.
Гэхдээ ганцаараа хангалтгүй байж болно.

Хэрэв халдвар нь серверийн файл, redirect дүрэм, шургалуулсан script, эсвэл хостингийн түвшний код дотор байвал хостинг болон файл түвшний эрх заавал хэрэгтэй.

Хэрэв ах чинь зөвхөн MotoCMS админ эрхтэй, харин хостинг эсвэл SFTP эрхгүй бол процессыг удирдаж болно. Гэхдээ серверийн эрхтэй хүн эсвэл үйлчилгээ үзүүлэгчийн тусламж хэрэгтэй болно.

Хэрэв browser warning нь MotoCMS-ийн нэвтрэх хуудас дээр өөр дээр нь гарч байвал админ хуудас өөрөө эвдэгдсэн байх магадлалтай гэж үз.
Тиймээс нууц үг солих, хостингийн түвшний шалгалт эхлээгүй байхад энгийн төхөөрөмж, энгийн browser-оос нэвтрэх мэдээллээ бүү оруул.

### MotoCMS орчинд эхэлж шалгах газрууд

Эхэлж шалгах нийтлэг хэсгүүд:

- admin users ба roles
- header, footer custom code
- analytics эсвэл tag manager код
- custom HTML эсвэл script widget
- popup, embed, third-party integration
- оруулсан файл болон сэжигтэй media asset
- хостингийн дансанд сүүлд өөрчлөгдсөн файлууд

Дэлгэрэнгүй ажлын зааврууд:

- `MOTOCMS-RECOVERY.md`
- `MOTOCMS-RECOVERY.mn.md`

Хамгийн хурдан ашиглах шалгах хуудсууд:

- `INCIDENT-CHECKLIST.md`
- `INCIDENT-CHECKLIST.mn.md`
- `MOTOCMS-INSPECTION-CHECKLIST.md`
- `MOTOCMS-INSPECTION-CHECKLIST.mn.md`

## Яагаад одоо эхлэх хэрэгтэй вэ

Олон хүн AI-ийг одоо ч search box шиг ашиглаж байна.
Нэг асуулт асуугаад, нэг хариулт аваад зогсдог.

Агент маягийн ашиглалт өөр.
Та AI-д:

- зорилго
- нөхцөл байдал
- файл
- хязгаарлалт
- гарах хэлбэр

гэдгийг өгөөд, ажлыг эхнээс нь дуустал ахиулдаг.

Энгийнээр хэлбэл:

- энгийн AI хэрэглээ = "энэ асуултад хариул"
- агент маягийн хэрэглээ = "энэ ажлыг дуусгахад тусал"

Таны удирдлагууд AI мэдэхгүй байвал энэ нь сул тал биш.
Энэ бол боломж.

Хэрэв та ажлын байран дээрээ AI-ийг хамгийн зөв ашиглаж чаддаг анхны хүмүүсийн нэг болвол:

- илүү хурдан draft гаргана
- илүү цэвэр summary бэлдэнэ
- илүү сайн website санаа гаргана
- илүү мэргэжлийн харагдах материал бэлдэнэ

## Эхний өдрөөс итгэх ёстой зүйлс

1. Та оройтоогүй.
2. Төгс англи хэрэггүй.
3. Төлбөртэй хэрэгсэлгүйгээр эхэлж болно.
4. Харин тогтмол давталт, нягт шалгалт хэрэгтэй.
5. Чухал ажлын эцсийн хувилбарыг заавал өөрөө шалгах ёстой.

## Үнэгүй хувилбараар эхлэх хамгийн зөв хэрэгслийн багц

### 1. VS Code

Үүнийг өөрийн үндсэн ажлын ширээ гэж бод.
Файл, тэмдэглэл, асуулгын загвар, ноорог, код гээд бүгдийг нэг дор барина.

### 2. GitHub Copilot Free

Үүнийг VS Code дотор ашигла:

- жижиг кодын засвар
- HTML, CSS ойлгох
- файлуудын үүргийг тайлбарлуулах
- вэбсайтын хавтсыг ойлгох
- эхний ноорог код гаргуулах

Тайлбар:
Free tier нь хязгаартай. Тиймээс зорилготой ашигла.

### 3. Claude Free

Үүнийг дараах ажилд сайн ашиглаж болно:

- төлөвлөгөө гаргах
- муу бичвэрийг сайжруулах
- хэцүү английг энгийн болгох
- бүдүүн тойм санаанаас цэвэр ноорог гаргах
- техникийн зүйлийг энгийнээр тайлбарлуулах

Чухал:
Claude Free бол эхлэхэд хэрэгтэй.
Claude Code бол үнэгүй үндсэн зам биш.

### 4. ChatGPT Free

Үүнийг ашигла:

- санаа гаргах
- бичвэр хувилбарлуулах
- сонголт харьцуулах
- бага хэмжээний кодтой холбоотой тусламж
- limited Codex туршилт

Чухал:
Free ChatGPT ашигтай боловч Codex-ийн гүн хэрэглээ хязгаартай.

### 5. Google AI Studio / Gemini

Үнэгүйгээр нэлээд хүчтэй туршилт хийх боломжтой хэрэгсэл.
Ашиглах зүйлс:

- асуулгын загвар турших
- контент боловсруулах
- code generation
- загварын гаргалгаа харьцуулах
- бүтэцтэй ажлын урсгал турших

### 6. Perplexity Free

Энэ нь судалгаанд хамгийн ашигтай.
Ашиглах зүйлс:

- эх сурвалж олох
- fact check хийх
- citation-тай summary авах
- эхний судалгааны ноорог бэлдэх

Тайлбар:
Perplexity Labs нь free-first зам биш.

## Хамгийн энгийн үндсэн ажлын урсгал

Хэрэв олон tool-оос болж толгой эргэж байвал ингэж яв:

1. Судалгаагаа Perplexity дээр хий.
2. Claude эсвэл ChatGPT дээр төлөвлөгөө, ноорог гаргуул.
3. Файл, HTML, CSS, code орж ирвэл VS Code + Copilot ашигла.
4. Google AI Studio дээр output-аа харьцуул.
5. Эцэст нь нэг tool-оор critique хийлгээд, нөгөөгөөр нь цэвэрлүүл.

## Нэг үдээс хойш хийх анхны тохиргоо

### Алхам 1. Суурь зүйлээ суулга

- VS Code
- Git for Windows
- Chrome эсвэл Edge

### Алхам 2. Account-уудаа шалга

Нэвтэрч чаддаг байх ёстой:

- GitHub
- Claude
- ChatGPT
- Google
- Perplexity

### Алхам 3. VS Code-оо тохируул

1. GitHub-аар sign in хий.
2. GitHub Copilot extension суулга.
3. Copilot Free идэвхжүүл.
4. Chat эсвэл agent mode хаана байгааг ол.

### Алхам 4. Ажлын folder-оо цэгцэл

Нэг үндсэн folder хий: `ai-work`

Дотор нь:

- `website-projects`
- `lab-work`
- `reports`
- `prompts`
- `portfolio`

### Алхам 5. Git-ийн ганцхан зуршил сур

Эхэндээ advanced Git хэрэггүй.
Зөвхөн энэ санааг ойлго:

- project нэг folder дотор амьдарна
- Git тэр folder-ийн өөрчлөлтийг хянадаг
- GitHub online backup болон history болдог

Наад зах нь:

- repo үүсгэх
- project-оо GitHub руу оруулах
- том өөрчлөлт бүрийн дараа push хийх

### Алхам 6. Шууд нэг туршилтын project эхлүүл

Анхны тохиргоо хийгээд зогсож болохгүй.
Жижиг бодит ажил шууд хий.

Жишээ project:

- `website-homepage-redraft`
- `lab-sop-cleanup`
- `public-info-note`

## Сайн асуулгын загвар ямар байдаг вэ

Сайн асуулгын загвар ихэвчлэн дараах 5 хэсэгтэй:

1. Goal
2. Context
3. Constraints
4. Output format
5. Quality check

Жишээ:

> Goal: Help me improve the homepage text for my organization's website.
> Context: The audience is citizens, pet owners, and partner organizations. The current tone is too formal and unclear.
> Constraints: Use simple English. Keep it trustworthy and professional. Do not make false medical claims.
> Output format: Give me 3 headline options, 1 short introductory paragraph, and 5 service bullets.
> Quality check: Explain why each option would work for a public website.

Том ажил дээр дараах мөрийг заавал нэм:

> First give me a step-by-step plan before doing the work.

## AI-г яаж бодох ёстой вэ

AI-г ид шид гэж битгий бод.
Хурдан, ядардаггүй, гэхдээ заримдаа өөртөө итгэлтэйгээр буруу ярьдаг junior coworker гэж бод.

Тэгэхээр та:

- хангалттай context өгөх ёстой
- ямар output хэрэгтэйгээ тодорхой хэлэх ёстой
- гарсан ажлыг шалгах ёстой
- муу байвал дахин сайжруулах ёстой

## Эхний 7 хоногт юу хийх вэ

### 1 дэх өдөр

- хэрэгслүүдээ суулга
- Copilot Free идэвхжүүл
- Claude, ChatGPT, Google AI Studio, Perplexity-г нээ
- тус бүрээр нь нэг энгийн ажил тайлбарлуул

### 2 дахь өдөр

Байгууллагынхаа вэбсайтад дүгнэлт хийлгэ.

Асуулгын загвар:

> Review this website as if you are a public user visiting for the first time. Tell me what is unclear, old-fashioned, too formal, or hard to trust. Then give me the top 10 improvements in priority order.

### 3 дахь өдөр

Нэг хуудсыг дахин бичүүл.

- homepage
- about page
- contact page
- service page

### 4 дахь өдөр

Нэг цэвэр prototype хийлгэ.

- шинэ бүтэц
- шинэ section heading
- simple HTML draft
- mobile-friendly layout idea

### 5 дахь өдөр

Лаб эсвэл оффисын нэг ажлыг сайжруул.

- SOP цэвэрлэх
- дотоод имэйл draft хийх
- rough note-оос checklist гаргах
- training document засах

### 6 дахь өдөр

Нэг дахин ашиглах асуулгын сан эхлүүл.

### 7 дахь өдөр

Нэг харагдахуйц үзүүлэн бэлд.

- өмнөх / дараах вэбсайтын текст
- өмнөх / дараах баримт бичгийн бүтэц
- prototype
- хурдтай болсон ажлын урсгал

## Эхний 30 хоногийн зорилго

### 1-р долоо хоног

- хэрэгслүүдээ сур
- жижиг ахиц гарга

### 2-р долоо хоног

- өдөр бүр дор хаяж нэг бодит ажил дээр AI ашигла
- хоёр өөр хэрэгслийг ижил даалгаварт харьцуул

### 3-р долоо хоног

- нэг вэбсайтын ноорог
- нэг цэвэр дотоод баримт бичиг
- нэг тойм эсвэл шалгах хуудас

### 4-р долоо хоног

- өмнөх / дараах жишээнүүдээ цуглуул
- цаг хэмнэсэн тооцоогоо хий
- нэг богино үзүүлэн бэлд

## Вэбсайтын ажлын заавар

Вэбсайт бол нүдэнд харагдах ахиц гаргахад хамгийн амархан талбар.

### Вэбсайтын ажил 1: одоогийн сайтаа дүгнэх

> I want to improve my organization's website. Act like a UX reviewer, content strategist, and public-service communications editor. Review the text, structure, trust signals, clarity, and user journey. Give me: 1) the biggest problems, 2) quick wins, 3) a 30-day improvement plan.

### Вэбсайтын ажил 2: нүүр хуудасны бичвэрээ дахин бичүүлэх

> Rewrite this homepage copy for ordinary citizens. Use simple, trustworthy language. Keep it professional. Make the organization sound modern, capable, and public-service oriented. Give me 3 versions: conservative, modern, and stronger public-facing.

### Вэбсайтын ажил 3: хуудасны бүтцийг сайжруулах

> Here is the current page text. Reorganize it into a better website structure with a hero section, short explanation, key services, trust section, and contact section. Explain why your structure is better.

### Вэбсайтын ажил 4: энгийн загвар гаргах

> Create a simple, clean homepage prototype in HTML and CSS for a public veterinary organization website. The style should feel trustworthy, modern, and easy to read on mobile. Use placeholder text first. Keep the code simple and easy to edit.

### Вэбсайтын ажил 5: одоо байгаа файлуудаа ойлгох

VS Code дээр Copilot-оос ингэж асуу:

> Read this project and explain it to me like I am new. Which file controls the homepage? Which files contain styles? Which files are safe to edit first if I only want to change text and layout?

### Вэбсайт дээр удирдлагад үзүүлэх хамгийн зөв багц

Дараах 4 зүйлийг хамт үзүүлбэл илүү мэргэжлийн харагдана:

1. Одоогийн асуудлын товч дүгнэлт
2. Нэг чухал хуудсын сайжруулсан хувилбар
3. Энгийн mockup эсвэл загвар
4. Дараагийн алхмуудын эрэмбэлсэн жагсаалт

## Лаборатори, мал эмнэлгийн ажлын заавар

Эндээс та хамгийн их ялгарч чадна.
AI зөвхөн программистад хэрэгтэй гэсэн ойлголт буруу.

### Жишээ 1: эмх замбараагүй тэмдэглэлээс SOP гаргах

> Turn these rough notes into a clear step-by-step procedure. Use numbered steps, clear warnings, required materials, and a short final checklist. Keep the wording formal but easy to follow.

### Жишээ 2: журам, зааврыг энгийнээр тайлбарлуулах

> Summarize this regulation in plain English for staff who are busy and not legal specialists. Give me: 1) what it requires, 2) what staff must do, 3) common mistakes to avoid, 4) a short version for training.

### Жишээ 3: дотоод имэйлийн ноорог хурдан гаргах

> Draft a professional internal email based on these points. Keep it respectful, concise, and clear. Give me one normal version and one more diplomatic version.

### Жишээ 4: иргэдэд зориулсан мэдээлэл боловсруулах

> Write a public information note for citizens about this veterinary topic. Use simple language. Avoid jargon. Keep it accurate and calm. Include a short headline, key points, and a clear action section.

### Жишээ 5: сургалтын материал бэлдэх

> Create a short training handout for new staff based on this procedure. Use sections, bullet points, common errors, and 5 quick questions to check understanding.

### Жишээ 6: эх сурвалжтай судалгааны тойм авах

Эхний хувилбараа Perplexity дээр хий.

> Research this topic and give me a concise answer with sources. Separate well-supported facts from uncertain or changing information.

Дараа нь Claude эсвэл ChatGPT дээр:

> Rewrite this research summary into plain English for internal staff. Keep the meaning, but make it easier to understand.

## Өдөр тутмын AI ажлын урсгал

### Өглөө бүр

> Here are my tasks for today. Group them into: 1) deep work, 2) quick wins, 3) tasks that AI can help me draft first.

### Том ажил эхлэхээс өмнө

> Help me plan the fastest good-quality way to finish this task. Tell me what I should do myself, what AI should draft first, and what must be checked manually.

### Ноорог гарсны дараа

> Critique this draft. What is weak, unclear, repetitive, risky, or unprofessional? Then improve it.

### Өдөр дуусахад

Дараах 3 зүйлийг хадгал:

- нэг сайн асуулгын загвар
- нэг сайн гаргалгаа
- нэг сургамж

## Үнэгүй хувилбарыг ухаалгаар ашиглах

- ажлаа жижиг хэсэгт хуваа
- хэрэгсэл бүрийг зөв ажилд нь ашигла
- сайн асуулгын загвараа хадгал
- нэг бүтэц ажилласан бол дахин ашигла

## Нууцлал ба мэргэжлийн хариуцлага

Энэ хэсэг дээр буулт байхгүй.

Нийтийн AI хэрэгсэл рүү дараах зүйлийг бүү оруул:

- нэр
- утас
- хувийн таних мэдээлэл
- дотоод нууц бичиг баримт
- мэдрэмтгий лабораторийн үр дүн
- батлагдаагүй тайлан

Хэрэв AI тусламж хэрэгтэй бол:

- нэрсийг аваад хая
- танигдах мэдээллийг устга
- тоонуудыг орлуулах тэмдэглэгээ болго
- түүхий материалыг хуулж оруулахын оронд тохиолдлоо товчлон өг

## AI мэдэхгүй удирдлагад яаж үнэ цэнээ харуулах вэ

"Би multi-agent workflow ашигласан" гэж хэлэх хэрэггүй.

Харин дараахийг үзүүл:

- homepage-ийн өмнөх ба дараах хувилбар
- илүү ойлгомжтой олон нийтэд зориулсан мэдээллийн хуудас
- илүү хурдан тайлангийн загвар
- нэг хуудасны удирдлагын тойм
- цэвэр шалгах хуудас

Удирдлага ихэвчлэн дараахыг хардаг:

- хурд
- ойлгомжтой байдал
- мэргэжлийн өнгө аяс
- алдаа багассан эсэх
- иргэдэд харагдах чанар сайжирсан эсэх

## 30-60-90 хоногийн карьерын зураг

### 30 хоногт

- хэрэгслүүдээ ойлгосон байна
- хэдэн харагдахуйц ахиц гаргасан байна

### 60 хоногт

- бичих, тоймлох, ноорог гаргахдаа мэдэгдэхүйц хурдтай болно
- дахин ашиглах асуулгын сантай болно
- 3-5 бодит жишээтэй болно

### 90 хоногт

- бусад хүн чамаас асууж эхэлнэ
- вэбсайт эсвэл харилцааны сайжруулалт дээр өөртөө итгэлтэй оролцоно
- AI-ийг ажлын хэв маягтаа оруулсан гэдгээ нотлох материалтай болно

Ийм үед илүү сайн боломжууд ойртож эхэлдэг.

## Энэ сайтыг яаж үнэгүй нийтлэх вэ

Хамгийн амархан үнэгүй арга бол GitHub Pages.

Энэ материал аль хэдийн бэлэн бүтэцтэй:

- `index.html` — англи хувилбар
- `mn/index.html` — монгол хувилбар
- `styles.css` — нийт загвар
- `app.js` — жижиг интеракц

Нийтлэх үндсэн алхам:

1. Энэ folder-оо Git repository болго.
2. GitHub дээр public repository үүсгэ.
3. `main` branch-ийн root-оос GitHub Pages идэвхжүүл.
4. Гарсан URL-аа бусадтай хуваалц.

Локал шалгах бол `index.html`-ээ browser-оор нээ.

## Эцсийн санаа

Хамгийн том алдаа бол "би бэлэн болоогүй" гэж хүлээх.

Та одоо эхлэхэд хангалттай бэлэн байна.

Нэг хуудас.
Нэг тайлан.
Нэг SOP.
Нэг prompt.
Нэг demo.

Ингэж эхэлж байж хүмүүс анзаарч эхэлнэ.
Ингэж эхэлж байж карьер өөрчлөгдөнө.