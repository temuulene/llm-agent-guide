# Unsafe болсон сайт дээр ажиллах нэг хуудасны incident checklist

MotoCMS сайт Google Safe Browsing эсвэл Search Console дээр unsafe гэж гарсан үед энэ checklist-ийг ашигла.

## Зогсож, зөв нэрлэ

- [ ] Үүнийг энгийн website edit биш, security incident гэж үз.
- [ ] Байгууллагадаа шууд мэдэгд.
- [ ] Цаг, үйлдэл, үр дүнтэй incident log эхлүүл.

## Эхний 15 минут

- [ ] Яг аль site, аль URL affected болсныг баталгаажуул.
- [ ] Warning homepage дээр байна уу, admin login page дээр байна уу, эсвэл хоёуланд нь байна уу гэдгийг шалга.
- [ ] Боломжтой бол Search Console Security Issues-ээ нээ.
- [ ] Warning болон sample URL-уудын screenshot хадгал.

## Эхний 60 минут

- [ ] MotoCMS admin access хэнд байгааг баталгаажуул.
- [ ] Hosting control panel access хэнд байгааг баталгаажуул.
- [ ] SFTP эсвэл FTP access хэнд байгааг баталгаажуул.
- [ ] Database access хэнд байгааг баталгаажуул.
- [ ] Registrar болон DNS access хэнд байгааг баталгаажуул.
- [ ] Search Console access хэнд байгааг баталгаажуул.
- [ ] Цэвэрлэхээс өмнө full backup эсвэл hosting snapshot ав.

## Credential аюулгүй байдал

- [ ] MotoCMS admin password-уудаа соль.
- [ ] Hosting password-уудаа соль.
- [ ] SFTP эсвэл FTP password-уудаа соль.
- [ ] Боломжтой бол database password-уудаа соль.
- [ ] Registrar болон recovery email password-уудаа соль.
- [ ] Боломжтой газар хоёр шатлалт баталгаажуулалт асаа.

## Хамгийн чухал анхааруулга

- [ ] Хэрэв warning нь MotoCMS admin login page дээр өөр дээр нь гарч байвал password rotation, hosting-level inspection эхлээгүй байхад энгийн machine, browser-оос credential бүү оруул.

## Search Console дээр хийх зүйлс

- [ ] Security issue-ийн төрлийг тэмдэглэ.
- [ ] Sample affected URL-уудаа тэмдэглэ.
- [ ] Google issue илрүүлсэн огноог тэмдэглэ.
- [ ] Нэгээс олон issue listed байгаа эсэхийг шалга.

## MotoCMS admin дотор шалгах зүйлс

- [ ] Admin user болон role-уудаа шалга.
- [ ] Header, footer custom code-оо шалга.
- [ ] Analytics, tag manager snippet-ээ шалга.
- [ ] Custom HTML, script widget, popup, embed-үүдээ шалга.
- [ ] Uploaded file, сэжигтэй media asset-уудаа шалга.

## Hosting эсвэл file-level шалгалт

- [ ] Hosting provider-оос malware scan хүс.
- [ ] Сүүлд өөрчлөгдсөн file-уудын жагсаалт хүс.
- [ ] Hidden redirect, obfuscated JavaScript, танихгүй PHP file, injected iframe байгаа эсэхийг шалга.
- [ ] Ижил hosting account дээрх бусад site affected болсон эсэхийг шалга.

## Google review хүсэхээс өмнө

- [ ] Listed security issue-ууд бүгд fixed болсон эсэхийг баталгаажуул.
- [ ] Harmful redirect алга болсныг баталгаажуул.
- [ ] Suspicious user устсаныг баталгаажуул.
- [ ] Malicious file эсвэл script устсаныг баталгаажуул.
- [ ] Software болон integration update болсныг баталгаажуул.
- [ ] Яг юуг зассанаа баримтжуул.

## Review request дээр бичих зүйлс

- [ ] Ямар асуудал байсан бэ.
- [ ] Юуг яаж зассан бэ.
- [ ] Цэвэрлэгээний дараах эцсийн төлөв ямар болсон бэ.

## Эдгээрийг бүү хий

- [ ] Ганц улс эсвэл ганц browser дээр warning гарсан болохоор false гэж бүү үз.
- [ ] Цэвэрлэгээ дуусаагүй байхад Google review request бүү өг.
- [ ] MotoCMS admin access ганцаараа хангалттай гэж бүү бод.
- [ ] Credential эсвэл sensitive log-оо public AI tool руу бүү оруул.