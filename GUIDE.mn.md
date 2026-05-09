# LLM агентуудыг ажил дээрээ бодитоор ашиглах гарын авлага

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

## Энэ repo дотор юу байгаа вэ

- Англи дэлгэрэнгүй гарын авлага: `README.md`
- Монгол гарын авлага: энэ файл
- Англи вэб хувилбар: `index.html`
- Монгол вэб хувилбар: `mn/index.html`

## Энэ гарын авлагыг яаж ашиглах вэ

Бүгдийг нь цээжлэх хэрэггүй.
Field manual шиг ашигла.

- эхний хэсгийг уншаад ерөнхий стратегиа ойлго
- өөрт хэрэгтэй prompt-уудаа аваад турш
- вэбсайттай холбоотой нэг ажил сонго
- оффис, лабораторийн нэг ажил сонго
- ажилласан зүйлийг хадгал, ажиллаагүйг нь хая

Хамгийн том алдаа бол буруу оролдох биш.
Хамгийн том алдаа бол олон хоног уншаад, бодит ажил дээрээ огт туршихгүй байх.

## Онцгой нөхцөл: MotoCMS сайт unsafe болсон бол

Энэ нь энгийн website сайжруулах ажил биш болсон гэсэн үг.
Энэ бол incident response ажил.

Хэрэв Google Safe Browsing дээр сайт unsafe гэж гарч, visitors-ийг harmful website руу явуулж байна гэж байвал хамгийн боломжит шалтгаанууд нь:

- malicious redirect
- injected script эсвэл iframe
- admin эсвэл hosting access compromise болсон
- page editor-оос гадуур файлд хорт код орсон

Чухал:
Google өөрөө browser warning нь context-оос хамаарч өөр байж болно гэж тайлбарладаг.
Тиймээс яг юу илэрсэн, цэвэрлэгдсэн эсэхийг шалгахдаа Search Console Security Issues-ийг source of truth гэж үз.

### Юуны түрүүнд хийх зүйлс

1. Байгууллагадаа мэдэгдээд, үүнийг энгийн content edit гэж бүү үз.
2. Дараах access-уудыг баталгаажуул: MotoCMS admin, hosting control panel, SFTP эсвэл FTP, database, domain registrar, DNS, Search Console, analytics, tag manager.
3. Өөрчлөлт хийхээс өмнө full backup эсвэл snapshot ав, гэхдээ тэр backup-ийг цэвэр гэж бүү үз.
4. MotoCMS admin, hosting, SFTP эсвэл FTP, database, registrar, admin email-уудын нууц үгийг соль.
5. Search Console Security Issues дотроос яг ямар issue, ямар sample URL-ууд гарсныг шалга.
6. Hosting provider-оос account scan хийлгээд сүүлд өөрчлөгдсөн файлуудын жагсаалт ав.

### Яагаад зөвхөн admin access хангалтгүй байж болох вэ

MotoCMS admin access хэрэгтэй.
Гэхдээ ганцаараа хангалтгүй байж болно.

Хэрэв халдвар нь server file, redirect rule, injected script, hosting-level code дотор байвал hosting болон file-level access заавал хэрэгтэй.

Хэрэв ах чинь зөвхөн MotoCMS admin access-тэй, hosting эсвэл SFTP access байхгүй бол процессыг удирдаж болно. Гэхдээ server access-тэй хүн эсвэл provider-ийн тусламж хэрэгтэй болно.

Хэрэв browser warning нь MotoCMS admin login URL дээр өөр дээр нь гарч байвал admin page өөрөө compromise болсон байж магадгүй гэж үз.
Тиймээс password rotation, hosting-level inspection эхлээгүй байхад энгийн machine, энгийн browser-оос credential-ээ бүү оруул.

### MotoCMS орчинд эхэлж шалгах газрууд

Эхэлж шалгах нийтлэг хэсгүүд:

- admin users ба roles
- header, footer custom code
- analytics эсвэл tag manager snippet
- custom HTML эсвэл script widget
- popup, embed, third-party integration
- uploaded file болон сэжигтэй media asset
- hosting account дээр сүүлд өөрчлөгдсөн file-ууд

Дэлгэрэнгүй playbook-ууд:

- `MOTOCMS-RECOVERY.md`
- `MOTOCMS-RECOVERY.mn.md`

Хамгийн хурдан ашиглах checklist-ууд:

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

## Чөлөөт хувилбараар эхлэх хамгийн зөв stack

### 1. VS Code

Үүнийг өөрийн үндсэн ажлын ширээ гэж бод.
Файл, note, prompt, draft, code гээд бүгдийг нэг дор барина.

### 2. GitHub Copilot Free

Үүнийг VS Code дотор ашигла:

- жижиг кодын засвар
- HTML, CSS ойлгох
- файлуудын үүргийг тайлбарлуулах
- website folder-ийг ойлгох
- эхний draft code гаргуулах

Тайлбар:
Free tier нь хязгаартай. Тиймээс зорилготой ашигла.

### 3. Claude Free

Үүнийг дараах ажилд сайн ашиглаж болно:

- төлөвлөгөө гаргах
- муу бичвэрийг сайжруулах
- хэцүү английг энгийн болгох
- rough idea-гаас цэвэр draft гаргах
- техникийн зүйлийг энгийнээр тайлбарлуулах

Чухал:
Claude Free бол эхлэхэд хэрэгтэй.
Claude Code бол үнэгүй үндсэн зам биш.

### 4. ChatGPT Free

Үүнийг ашигла:

- санаа гаргах
- бичвэр хувилбарлуулах
- сонголт харьцуулах
- бага хэмжээний coding help
- limited Codex туршилт

Чухал:
Free ChatGPT ашигтай боловч Codex-ийн гүн хэрэглээ хязгаартай.

### 5. Google AI Studio / Gemini

Үнэгүйгээр нэлээд хүчтэй туршилт хийх боломжтой хэрэгсэл.
Ашиглах зүйлс:

- prompt турших
- content generation
- code generation
- model output харьцуулах
- structured workflow турших

### 6. Perplexity Free

Энэ нь судалгаанд хамгийн ашигтай.
Ашиглах зүйлс:

- эх сурвалж олох
- fact check хийх
- citation-тай summary авах
- эхний research draft бэлдэх

Тайлбар:
Perplexity Labs нь free-first зам биш.

## Хамгийн энгийн default workflow

Хэрэв олон tool-оос болж толгой эргэж байвал ингэж яв:

1. Research-ээ Perplexity дээр хий.
2. Claude эсвэл ChatGPT дээр plan, draft гаргуул.
3. Файл, HTML, CSS, code орж ирвэл VS Code + Copilot ашигла.
4. Google AI Studio дээр output-аа харьцуул.
5. Эцэст нь нэг tool-оор critique хийлгээд, нөгөөгөөр нь цэвэрлүүл.

## Нэг үдээс хойш хийх setup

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

Setup хийгээд зогсож болохгүй.
Жижиг бодит ажил шууд хий.

Жишээ project:

- `website-homepage-redraft`
- `lab-sop-cleanup`
- `public-info-note`

## Сайн prompt ямар байдаг вэ

Сайн prompt ихэвчлэн дараах 5 хэсэгтэй:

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

- tool-уудаа суулга
- Copilot Free идэвхжүүл
- Claude, ChatGPT, Google AI Studio, Perplexity-г нээ
- тус бүрээр нь нэг энгийн ажил тайлбарлуул

### 2 дахь өдөр

Байгууллагынхаа website-ийг audit хийлгэ.

Prompt:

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

Нэг reusable prompt library эхлүүл.

### 7 дахь өдөр

Нэг visible demo бэлд.

- before / after website text
- before / after document structure
- prototype
- хурдтай болсон workflow

## Эхний 30 хоногийн зорилго

### 1-р долоо хоног

- tool-уудаа сур
- жижиг win гарга

### 2-р долоо хоног

- өдөр бүр дор хаяж нэг бодит ажил дээр AI ашигла
- хоёр өөр tool-ыг ижил даалгаварт харьцуул

### 3-р долоо хоног

- нэг website draft
- нэг цэвэр internal document
- нэг summary эсвэл checklist

### 4-р долоо хоног

- before / after жишээнүүдээ цуглуул
- цаг хэмнэсэн тооцоогоо хий
- нэг богино demo бэлд

## Website ажлын playbook

Website бол visible win гаргахад хамгийн амархан талбар.

### Website task 1: одоогийн сайтаа audit хийх

> I want to improve my organization's website. Act like a UX reviewer, content strategist, and public-service communications editor. Review the text, structure, trust signals, clarity, and user journey. Give me: 1) the biggest problems, 2) quick wins, 3) a 30-day improvement plan.

### Website task 2: homepage copy-оо дахин бичүүлэх

> Rewrite this homepage copy for ordinary citizens. Use simple, trustworthy language. Keep it professional. Make the organization sound modern, capable, and public-service oriented. Give me 3 versions: conservative, modern, and stronger public-facing.

### Website task 3: page structure сайжруулах

> Here is the current page text. Reorganize it into a better website structure with a hero section, short explanation, key services, trust section, and contact section. Explain why your structure is better.

### Website task 4: simple prototype гаргах

> Create a simple, clean homepage prototype in HTML and CSS for a public veterinary organization website. The style should feel trustworthy, modern, and easy to read on mobile. Use placeholder text first. Keep the code simple and easy to edit.

### Website task 5: existing file-уудаа ойлгох

VS Code дээр Copilot-оос ингэж асуу:

> Read this project and explain it to me like I am new. Which file controls the homepage? Which files contain styles? Which files are safe to edit first if I only want to change text and layout?

### Website дээр boss-д үзүүлэх хамгийн зөв package

Дараах 4 зүйлийг хамт үзүүлбэл илүү мэргэжлийн харагдана:

1. Одоогийн асуудлын товч summary
2. Нэг чухал хуудсын сайжруулсан хувилбар
3. Энгийн mockup эсвэл prototype
4. Дараагийн алхмуудын priority list

## Лаборатори, мал эмнэлгийн ажлын playbook

Эндээс та хамгийн их ялгарч чадна.
AI зөвхөн программистад хэрэгтэй гэсэн ойлголт буруу.

### Use case 1: эмх замбараагүй note-оос SOP гаргах

> Turn these rough notes into a clear step-by-step procedure. Use numbered steps, clear warnings, required materials, and a short final checklist. Keep the wording formal but easy to follow.

### Use case 2: журам, зааврыг энгийнээр тайлбарлуулах

> Summarize this regulation in plain English for staff who are busy and not legal specialists. Give me: 1) what it requires, 2) what staff must do, 3) common mistakes to avoid, 4) a short version for training.

### Use case 3: internal email хурдан draft хийх

> Draft a professional internal email based on these points. Keep it respectful, concise, and clear. Give me one normal version and one more diplomatic version.

### Use case 4: иргэдэд зориулсан мэдээлэл боловсруулах

> Write a public information note for citizens about this veterinary topic. Use simple language. Avoid jargon. Keep it accurate and calm. Include a short headline, key points, and a clear action section.

### Use case 5: training material бэлдэх

> Create a short training handout for new staff based on this procedure. Use sections, bullet points, common errors, and 5 quick questions to check understanding.

### Use case 6: citation-тай research summary авах

Эхний pass-аа Perplexity дээр хий.

> Research this topic and give me a concise answer with sources. Separate well-supported facts from uncertain or changing information.

Дараа нь Claude эсвэл ChatGPT дээр:

> Rewrite this research summary into plain English for internal staff. Keep the meaning, but make it easier to understand.

## Өдөр тутмын agentic workflow

### Өглөө бүр

> Here are my tasks for today. Group them into: 1) deep work, 2) quick wins, 3) tasks that AI can help me draft first.

### Том ажил эхлэхээс өмнө

> Help me plan the fastest good-quality way to finish this task. Tell me what I should do myself, what AI should draft first, and what must be checked manually.

### Draft гарсны дараа

> Critique this draft. What is weak, unclear, repetitive, risky, or unprofessional? Then improve it.

### Өдөр дуусахад

Дараах 3 зүйлийг хадгал:

- нэг сайн prompt
- нэг сайн output
- нэг сургамж

## Free tier-ийг ухаалгаар ашиглах

- ажлаа жижиг хэсэгт хуваа
- tool бүрийг зөв ажилд нь ашигла
- сайн prompt-оо хадгал
- нэг бүтэц ажилласан бол дахин ашигла

## Нууцлал ба мэргэжлийн хариуцлага

Энэ хэсэг дээр буулт байхгүй.

Public AI tool руу дараах зүйлийг бүү оруул:

- нэр
- утас
- хувийн таних мэдээлэл
- дотоод нууц бичиг баримт
- мэдрэмтгий лабораторийн үр дүн
- батлагдаагүй тайлан

Хэрэв AI тусламж хэрэгтэй бол:

- нэрсийг аваад хая
- танигдах мэдээллийг устга
- тоонуудыг placeholder болго
- raw material paste хийхийн оронд case-ээ summary хэлбэрээр өг

## AI мэдэхгүй удирдлагад яаж value үзүүлэх вэ

"Би multi-agent workflow ашигласан" гэж хэлэх хэрэггүй.

Харин дараахийг үзүүл:

- homepage-ийн өмнөх ба дараах хувилбар
- илүү ойлгомжтой public info page
- илүү хурдан тайлангийн format
- нэг хуудасны executive summary
- clean checklist

Удирдлага ихэвчлэн дараахыг хардаг:

- хурд
- ойлгомжтой байдал
- мэргэжлийн өнгө аяс
- алдаа багассан эсэх
- иргэдэд харагдах чанар сайжирсан эсэх

## 30-60-90 хоногийн карьерын зураг

### 30 хоногт

- tool-уудаа ойлгосон байна
- хэдэн visible win гаргасан байна

### 60 хоногт

- бичих, summary хийх, draft гаргахдаа мэдэгдэхүйц хурдтай болно
- reusable prompt library-тай болно
- 3-5 бодит жишээтэй болно

### 90 хоногт

- бусад хүн чамаас асууж эхэлнэ
- website эсвэл communication improvement дээр өөртөө итгэлтэй оролцоно
- AI-first ажилладаг гэдгээ нотлох material-тай болно

Ийм үед илүү сайн боломжууд ойртож эхэлдэг.

## Энэ сайтыг яаж үнэгүй publish хийх вэ

Хамгийн амархан үнэгүй арга бол GitHub Pages.

Энэ repo аль хэдийн бэлэн бүтэцтэй:

- `index.html` — англи хувилбар
- `mn/index.html` — монгол хувилбар
- `styles.css` — нийт загвар
- `app.js` — жижиг интеракц

Publish хийх үндсэн алхам:

1. Энэ folder-оо Git repository болго.
2. GitHub дээр public repository үүсгэ.
3. `main` branch-ийн root-оос GitHub Pages идэвхжүүл.
4. Гарсан URL-аа share хий.

Local test хийх бол `index.html`-ээ browser-оор нээ.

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