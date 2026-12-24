# FocusFlow Pro — منصة الإنتاجية والتركيز الشاملة

تطبيق ويب سريع وخفيف في ملف واحد (`index.html`) مصمم للطلاب والمبرمجين والمستقلين. يجمع بين مؤقت بومودورو قابل للتخصيص، وإدارة مهام بالأولويات، وملاحظات سريعة، ونسخ احتياطي بصيغة JSON — بدون الحاجة لسيرفر أو قاعدة بيانات.

## المميزات الرئيسية
- **لوحة تحكم:** متابعة إجمالي المهام، المهام المكتملة، وعدد جلسات التركيز المنجزة.
- **مؤقت بومودورو مخصص:** التنقل بين التركيز والراحة القصيرة والطويلة مع تعديل الدقائق وصوت تنبيه مدمج.
- **إدارة مهام ذكية:** إضافة مهام بأولويات (عالية، متوسطة، عادية) مع بحث فوري وفلترة حسب الحالة.
- **ملاحظات سريعة:** حفظ تلقائي أثناء الكتابة عبر `localStorage`.
- **وضع داكن وفاتح:** تبديل فوري للثيم مع حفظ الاختيار.
- **نسخ احتياطي واستعادة:** تصدير البيانات كملف `JSON` أو استعادتها في أي وقت.

## طريقة التشغيل
1. فك ضغط الملفات.
2. افتح `index.html` بأي متصفح حديث.
3. ابدأ بإضافة المهام والجلسات — البيانات تُحفظ تلقائيًا في المتصفح.

## التعديل والهوية البصرية
- عدّل متغيرات الألوان في CSS (`:root` و `[data-theme="light"]`) داخل `index.html`.
- غيّر العنوان والشعار لتخصيص الأداة لعميل أو كورس معين.

## تنبيه مهم
- البيانات تُحفظ محليًا في متصفح المستخدم (`localStorage`)، لذلك يُنصح بتصدير نسخة `JSON` قبل مسح بيانات المتصفح.
# FocusFlow Pro — All-in-One Productivity & Focus Workspace

FocusFlow Pro is a fast, lightweight, single-file web application designed for students, developers, and freelancers. It combines a customizable Pomodoro timer, priority task management, quick notes, and JSON backup/restore — with zero backend required.

## Key Features
- **Dashboard Overview:** Track total tasks, completed tasks, and completed focus sessions at a glance.
- **Customizable Pomodoro Timer:** Switch between Focus, Short Break, and Long Break modes with custom durations and a built-in Web Audio chime.
- **Smart Task Manager:** Add tasks with priority levels (High, Medium, Low), search in real time, and filter by status (All, Pending, Done).
- **Quick Notes:** Auto-saving notepad powered by browser `localStorage`.
- **Dark & Light Themes:** Instant theme toggle saved automatically.
- **Backup & Restore:** Export all data as a `.json` file or import a previous backup anytime.

## How to Run
1. Extract the project files.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
3. Start adding tasks and sessions — data saves automatically in your browser.

## Customization
- Edit CSS variables (`:root` and `[data-theme="light"]`) inside `index.html` to change colors or branding.
- Update the `<title>` and header text to rebrand the app for clients or courses.

## Notes
- Data is stored locally in the user's browser (`localStorage`). Clearing browser data without exporting a JSON backup will remove saved items.
