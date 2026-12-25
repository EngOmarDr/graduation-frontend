# نظام إدارة المحاسبة والمخزون

واجهة أمامية مبنية باستخدام **Angular 19** لإدارة المبيعات والمشتريات والمخزون والحسابات والفروع والمستخدمين، ضمن نظام المؤسسة السورية للتجارة.

[![Angular](https://img.shields.io/badge/Angular-19-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/license-TBD-lightgrey)](#license)

---

## نظرة عامة

يوفر هذا المشروع واجهة ويب متكاملة لشبكة بيع وتوزيع ومحاسبة مؤسسية. يربط الواجهة بباك إند REST مبني على Spring Boot لتوفير العمليات المحاسبية والمخزنية والفواتير من نقطة البيع وحتى المركز الرئيسي، مع صلاحيات متعددة اللغات ودعم إدارتي عربية وإنجليزية.

## المميزات

- **لوحة تحكم ذكية:** عرض مؤشرات المبيعات والمشتريات والمرتجعات والمخزون والمرونة التشغيلية بالرسوم البيانية.
- **المحاسبة المالية:** شجرة حسابات، العملات، قيود اليومية، أنواع السندات، الأستاذ العام، ميزان المراجعة والتقارير المحاسبية.
- **المشتريات والمبيعات:** دورة المشتريات والفواتير وأنواعها والمبيعات والمرتجعات مع بيانات تفصيلية للمنتجات والكميات والأسعار.
- **إدارة المخزون:** المنتجات والمجموعات والوحدات والمستودعات والجرد وعمليات التحويل وحركة الأصناف اليومية والمستودعية.
- **نقطة البيع:** إعدادات الفواتير وإعلانات عرض الأسعار وطباعة الباركود ودعم واجهات البيع اليومية.
- **إدارة الفروع والمؤسسة:** الفروع والمستخدمين والأدوار والصلاحيات والإعدادات العامة للنظام.
- **التشغيل متعدد الفروع:** عرض البيانات والإحصاءات حسب الفروع، مع بنية خلفية تدعم المركز ونقاط البيع وتزامن البيانات اختياريًا عبر Kafka.
- **التنبيهات والتقارير:** التحقق من البيانات، تنبيهات الأخطاء والنجاح، وتقارير مخزون وحركة مالية قابلة للاستخدام الإداري.
- **التعريب والتصميم:** واجهة عربية وإنجليزية، دعم الاتجاه RTL واتصال متجاوب مع بيئة المؤسسة.
- **المصادقة والأمان:** تسجيل دخول JWT وحراس مسارات بحسب الدور واعتراضات طلبات HTTP ومعالجة أخطاء API.

## المشروع مرتبط بباك إند منفصل

هذه الواجهة لا تعمل بشكل كامل من دون خادم REST. استخدم مستودع الباك إند الرسمي:

[EngOmarDr/graduation-backend](https://github.com/EngOmarDr/graduation-backend)

الباك إند مبني على Spring Boot 3 وJava 21، ويقسم العمل إلى تطبيق مركزي وتطبيق نقطة بيع. يوفر قواعد البيانات REST للمصادقة والحسابات والمخزون والفواتير والمشتريات والفروع والإحصاءات والتقارير.

كما يرتبط النظام بمستودع [EngOmarDr/pos](https://github.com/EngOmarDr/pos)، والذي يمثل تطبيق نقطة البيع الخاص بالبرنامج. تتكامل نقطة البيع مع نظام المحاسبة والمخزون لإدارة المبيعات والفواتير وحركة الأصناف وتحديث المخزون ضمن الفروع.

## التقنيات والأدوات

| المجال | التقنية |
|---|---|
| إطار الواجهة | Angular 19 (Standalone Components) |
| اللغة | TypeScript 5.7 |
| التصميم | Tailwind CSS 4 وPostCSS |
| التوجيه | Angular Router مع Lazy Loading |
| طلبات API | Angular HttpClient وRxJS |
| الرسوم البيانية | ApexCharts وChart.js |
| النوافذ والتنبيهات | SweetAlert2 وngx-toastr |
| التعريب | ngx-translate |
| الاختبارات | Jasmine وKarma |
| الخادم المرتبط | Spring Boot 3 وJava 21 وREST وJWT وJPA |
| قاعدة البيانات | MySQL افتراضيًا مع دعم إعدادات قواعد بيانات أخرى |

## المتطلبات

- Node.js حديث يدعم Angular 19 (يوصى بـ LTS).
- npm.
- Java 21 لتشغيل باك إند Spring Boot.
- Maven، أو Maven Wrapper الموجود داخل مستودع الباك إند.
- MySQL أو قاعدة بيانات متوافقة تم إعدادها للباك إند.
- خادم REST يعمل افتراضيًا على `http://localhost:8080/api`.
- متصفح حديث يدعم تطبيقات الويب الحديثة.

تحقق من إصدار Node وnpm:

```bash
node --version
npm --version
```

## البدء السريع

### 1. استنساخ الواجهة والباك إند

انسخ الواجهة:

```bash
git clone https://github.com/EngOmarDr/graduation-frontend.git
cd graduation-frontend
```

ثم انسخ الباك إند في مجلد مستقل:

```bash
cd ..
git clone --branch master https://github.com/EngOmarDr/graduation-backend.git
cd graduation-backend
```

### 2. إعداد وتشغيل الباك إند

افتح مجلد التطبيق المركزي:

```bash
cd "Central App"
```

انسخ نموذج إعداد قاعدة البيانات إلى ملف الإعداد الفعلي إن لم يكن موجودًا:

```bash
copy src\main\resources\application.properties.example src\main\resources\application.properties
```

عدّل ملف `src/main/resources/application.properties` حسب إعدادات MySQL لديك، على الأقل:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/graduation_project
spring.datasource.username=YOUR_DATABASE_USERNAME
spring.datasource.password=YOUR_DATABASE_PASSWORD
spring.jpa.hibernate.ddl-auto=update
```

شغّل التطبيق المركزي:

```bash
..\mvnw.cmd -f pom.xml spring-boot:run -Dspring-boot.run.profiles=central-app
```

على Linux أو macOS استخدم:

```bash
../mvnw -f pom.xml spring-boot:run -Dspring-boot.run.profiles=central-app
```

بعد التشغيل، يجب أن يصبح خادم API متاحًا افتراضيًا على `http://localhost:8080/api`.

إذا أردت تشغيل وضع نقطة البيع أيضًا، أنشئ قاعدة بيانات منفصلة للتطبيق وافتح مجلد `POS App` وشغله بملف الـ profile الخاص به بعد ضبط إعداداته.

### 3. تثبيت اعتمادات الواجهة

ارجع إلى مجلد الواجهة:

```bash
cd ../graduation-frontend
```

يوصى باستخدام ملف القفل الموجود في المستودع:

```bash
npm ci
```

إذا واجهت تعارضًا في الاعتمادات الحالية، يمكن إجراء التثبيت مع تجاهل تعارضات peer dependencies:

```bash
npm install --legacy-peer-deps
```

### 4. إعداد عنوان الخادم

افتراضيًا، يستخدم المشروع عنوان API التالي:

```text
http://localhost:8080/api
```

يمكن تغيير عنوان الخادم من [src/environments/environment.ts](src/environments/environment.ts) لبيئة الإنتاج، ومن [src/environments/environment.development.ts](src/environments/environment.development.ts) لبيئة التطوير:

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080/api',
};
```

تأكد من تشغيل خادم الـ API وأن إعدادات CORS تسمح بالاتصال من عنوان الواجهة المحلي.

### 5. تشغيل المشروع

```bash
npm start
```

افتح المتصفح على:

```text
http://localhost:4200
```

سيتم تحديث التطبيق تلقائيًا عند حفظ تغييرات المصدر.

## أوامر المشروع

| الأمر | الوظيفة |
|---|---|
| `npm start` | تشغيل خادم التطوير |
| `npm run build` | إنشاء نسخة الإنتاج |
| `npm run watch` | البناء المستمر في وضع التطوير |
| `npm test` | تشغيل اختبارات Jasmine عبر Karma |
| `npx ng generate component <name>` | إنشاء مكوّن Angular جديد |

## البناء للإنتاج

```bash
npm run build
```

توجد ملفات الإصدار النهائي في:

```text
dist/graduation-project
```

احرص على ضبط عنوان الـ API وإعدادات النطاقات قبل نشر نسخة الإنتاج.

## الاختبارات

يشغل المشروع الاختبارات باستعمال Jasmine وKarma:

```bash
npm test
```

يفضل تشغيل الاختبارات بعد تعديل الخدمات أو الحراس أو المكوّنات المشتركة، خصوصًا بعد تغييرات المصادقة أو التوجيه.

## بنية المشروع المختصرة

```text
src/
├── app/
│   ├── core/                 # الحراس، الاعتراضات، الخدمات والثوابت
│   ├── modules/              # وحدات المحاسبة والمخزون والمشتريات والمستخدمين
│   └── app.routes.ts         # مسارات التطبيق الرئيسية
├── assets/
│   ├── i18n/                 # ملفات الترجمة العربية والإنجليزية
│   ├── fonts/                # خطوط الواجهة
│   └── icons/                # الأيقونات والصور
├── environments/             # إعدادات بيئات التطوير والإنتاج
└── styles.css                # التنسيقات العامة
```

## اللغات والتعريب

يدعم التطبيق اللغتين العربية والإنجليزية عبر ملفات الترجمة في:

- [src/assets/i18n/ar.json](src/assets/i18n/ar.json)
- [src/assets/i18n/en.json](src/assets/i18n/en.json)

عند إضافة نص جديد، يفضّل إضافته إلى الملفين للحفاظ على اتساق تجربة المستخدم.

## الصلاحيات والأدوار

يخضع الوصول إلى المسارات ومحتوى التطبيق لحراس Angular؛ مثل:

- مصادقة المستخدم باستخدام حارس تسجيل الدخول.
- تحديد صلاحيات المدير باستخدام حارس الأدمن.
- حماية لوحات وأنواع مسارات محددة حسب دور المستخدم.

يتم استخدام اعتراضات HTTP لإضافة رمز المصادقة ومعالجة أخطاء الـ API.

## License

لم يحدد ترخيص المستودع بعد. يُرجى عدم إعادة استخدام المشروع تجاريًا أو توزيعه إلى أن يتم إضافة ملف ترخيص واضح.
