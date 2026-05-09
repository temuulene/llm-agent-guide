# MotoCMS шалгах checklist

Энэ checklist нь MotoCMS admin дотор юуг шалгаж болох, hosting эсвэл server level дээр юуг заавал шалгах ёстойг салгаж өгнө.

## A хэсэг: MotoCMS admin panel доторх шалгалт

Ах чинь admin access-тэй бол эхлээд эдгээрийг шалгаж чадна.

### User ба access

- [ ] Бүх admin user-уудаа шалга.
- [ ] Танихгүй эсвэл ашигладаггүй admin user-уудаа устга.
- [ ] Role, permission-ууд гэнэт өөрчлөгдсөн эсэхийг шалга.

### Global code хэсгүүд

- [ ] Header custom code-оо шалга.
- [ ] Footer custom code-оо шалга.
- [ ] Analytics snippet-ээ шалга.
- [ ] Tag manager container эсвэл external tracking snippet-ээ шалга.

### Content ба widget

- [ ] Custom HTML block-уудаа шалга.
- [ ] Script widget-үүдээ шалга.
- [ ] Popup болон embedded content-оо шалга.
- [ ] Form болон external form handler-уудаа шалга.
- [ ] SEO field дотор injected script эсвэл suspicious redirect байгаа эсэхийг шалга.

### Media ба upload

- [ ] Сүүлд upload болсон файлуудаа шалга.
- [ ] Хачин нэртэй эсвэл хачин extension-тэй file байгаа эсэхийг шалга.
- [ ] Хэн ч танихгүй шинээр орсон asset байгаа эсэхийг шалга.

### Admin дотор сэжигтэй гэж тооцох зүйлс

- [ ] Танихгүй domain-оос ачаалж буй JavaScript.
- [ ] Hidden iframe embed.
- [ ] Зөвхөн mobile, зөвхөн зарим улс, эсвэл зөвхөн зарим referrer дээр redirect хийдэг код.
- [ ] Obfuscated буюу ойлгомжгүй, нуусан код.

## B хэсэг: Hosting эсвэл server level шалгалт

Эдгээр нь ихэвчлэн hosting panel, SFTP эсвэл FTP, database access, эсвэл provider-ийн тусламж шаарддаг.

### File system

- [ ] Сүүлд өөрчлөгдсөн PHP file-уудаа шалга.
- [ ] Сүүлд өөрчлөгдсөн JS file-уудаа шалга.
- [ ] Template болон include file-уудаа шалга.
- [ ] Upload directory дотор танихгүй file байгаа эсэхийг шалга.
- [ ] Хачин нэртэй duplicate core file байгаа эсэхийг шалга.

### Redirect ба execution path

- [ ] Redirect rule-уудаа шалга.
- [ ] Scheduled task эсвэл cron job-уудаа шалга.
- [ ] Page render болохоос өмнө ачаалагдаж буй external resource-уудыг шалга.
- [ ] Shared include дотор malicious code орсон эсэхийг шалга.

### Database ба config

- [ ] Configuration field-үүд дотор injected script value байгаа эсэхийг шалга.
- [ ] Боломжтой бол танихгүй database user байгаа эсэхийг шалга.
- [ ] Environment эсвэл config file-ууд сүүлд өөрчлөгдсөн эсэхийг шалга.

### Provider-оос хүсэх зүйлс

- [ ] Malware scan хүс.
- [ ] Changed-file list хүс.
- [ ] Ижил account дээр бусад site affected болсон эсэхийг асуу.
- [ ] Outgoing redirect эсвэл malicious request ажиглагдсан эсэхийг асуу.

## C хэсэг: Шийдвэр гаргах логик

Энэ богино хуваалтыг ашигла:

- Хэрэв suspicious content нь MotoCMS custom code эсвэл widget дотор харагдаж байвал admin дотроос цэвэрлэгээгээ эхлүүл.
- Хэрэв warning нь login page дээр өөр дээр нь гарч байвал асуудал admin content-оос гүн байж магадгүй гэж үз.
- Хэрэв admin cleanup хийсний дараа redirect үлдвэл hosting-level inspection руу шууд шилж.
- Хэрэв багт hosting access-тэй хүн байхгүй бол hosting account-ийг хянадаг хүн эсвэл provider рүү escalate хий.

## D хэсэг: Хадгалах evidence

- [ ] Warning-ийн screenshot.
- [ ] Search Console issue type болон sample URL-ууд.
- [ ] Suspicious admin user-уудын нэрс.
- [ ] Site ачаалж буй suspicious domain-уудын жагсаалт.
- [ ] Hosting-оос авсан recently modified file-уудын жагсаалт.
- [ ] Cleanup явцад хийсэн өөрчлөлтийн timeline.