# مُساعد ردود وكالة السفر — Travel Agency Reply Tool

أداة بسيطة لوكالات السفر الصغيرة: تحط بيانات العميل والرحلة، وتطلعلك رد جاهز بالعربي والإنجليزي تقدر تعدّله وتنسخه وتبعته.

A simple reply-drafting tool for small travel agencies: fill in the customer and trip details, get a ready-to-send reply in Egyptian-business Arabic and English, edit it, copy it, send it.

---

## بالعربي

### الأداة بتعمل إيه

بتختار نوع الرد، وبتحط البيانات مرة واحدة، والأداة تكتب لك الرسالة كاملة:

| نوع الرد | بيستخدمه إمتى |
| --- | --- |
| عرض سعر | عميل سأل عن رحلة، وعايز عرض بالتفاصيل والسعر والشروط |
| تأكيد حجز | بعد ما الحجز يتم، وبتتبعت للعميل برقم الحجز والتفاصيل |
| إلغاء / استرداد | عميل طلب إلغاء، ومحتاج يعرف سياسته والمبلغ المسترد ومدته |
| استفسار عام | أي سؤال تاني (تأشيرة، شنطة، مواعيد، مستندات) |

كل رد بيطلع بنسختين: عربي (بأسلوب الشغل المصري) وإنجليزي، والاتنين قابلين للتعديل والنسخ.

**مهم:** الأداة مش بتخترع أي معلومة. أي حاجة مش مكتوبة بتظهر بين أقواس مربعة زي `[اسم الوجهة]` أو `[Price]`، ومكتوب تحت الرد كام حقل ناقص، فتعرف بالظبط تكتب إيه قبل ما تبعت.

### طريقة التشغيل

مفيش تنزيل ولا تسجيل ولا إنترنت مطلوب. الملف `index.html` شغال لوحده.

1. نزّل الريبو (Code ← Download ZIP) أو نزّل ملف `index.html` بس.
2. افتح `index.html` بأي متصفح — دبل كليك على الكمبيوتر، أو من تطبيق الملفات على الموبايل.
3. خلاص. بيشتغل حتى لو النت قاطع.

### حاجات صغيرة بتوفر وقت

- بيانات الوكالة (الاسم، التليفون، الإيميل) بتتحفظ على جهازك، مش هتكتبها كل مرة.
- عدد الليالي بيتحسب لوحده من تواريخ السفر.
- خانة «بيانات النسخة الإنجليزية» لو عايز اسم العميل والوجهة يطلعوا بالإنجليزي في النسخة الإنجليزية.
- زرار «نسخ الردين» بينسخ العربي والإنجليزي مع بعض.
- لو عدّلت الرد بيدك، الأداة مش هتمسح تعديلك؛ هي بس تعرضلك «استرجاع الأصل» لو حبيت.

### الخصوصية

كل حاجة بتحصل جوه المتصفح. مفيش سيرفر، مفيش API، مفيش تتبع، ومفيش بيانات بتطلع من جهازك. البيانات المحفوظة بتتشال بزرار «مسح البيانات المحفوظة».

### النسخة الجاية (v2)

- **كتابة بالذكاء الاصطناعي:** بدل القوالب، الأداة تقرا رسالة العميل وتكتب الرد بنفسها، وتقترح السعر والمشمول من بياناتك.
- **قوالب الوكالة:** كل وكالة تحط أسلوبها وشروطها مرة واحدة، وكل الردود تطلع على نفس النبرة.
- **حفظ العملاء والرحلات:** ترجع لعميل قديم وتلاقي حجزه السابق.
- **إرسال من الأداة:** واتساب وإيميل بضغطة، بدل النسخ واللصق.
- **متابعة الردود:** تذكير بالعروض اللي عدّت مدتها من غير رد.

---

## English

### What it does

Pick a reply type, fill the details once, and the tool writes the whole message:

| Reply type | When it is used |
| --- | --- |
| Price quote | A customer asks about a trip and needs the full offer, price and terms |
| Booking confirmation | After the booking is made, sent with the reference and details |
| Cancellation / refund | A customer cancels and needs the policy, refund amount and timeline |
| General enquiry | Anything else: visas, baggage, schedules, documents |

Every reply comes out twice, in Arabic and English, both editable, both copyable.

**No invented facts.** Anything you did not fill in appears as a clearly marked placeholder, such as `[Destination]` or `[تاريخ السفر]`, and the tool lists how many fields are still missing, so you know exactly what to write before sending.

### How to open it

No install, no sign-up, no internet. The single file `index.html` is the whole app.

1. Download the repo (Code → Download ZIP) or just download `index.html`.
2. Open `index.html` in any browser: double-click on desktop, or open it from a file manager on a phone.
3. That's it. It keeps working offline.

### Small things that save time

- Agency details (name, phone, email) are saved on your device, so you do not retype them.
- The number of nights is calculated from the travel dates.
- Optional English versions of the customer name, destination and inclusions for the English reply.
- One button copies both languages together.
- If you edit a reply by hand, the tool will not overwrite your edit; it offers a "reset" instead.

### Privacy

Everything runs in the browser. No server, no API, no tracking, nothing leaves the device. Saved details can be cleared with one button.

### What version two adds

- **AI drafting:** the tool reads the customer's message and writes the reply itself, suggesting price and inclusions from your own data.
- **Agency voice:** each agency sets its tone and terms once, and every reply follows them.
- **Customer and trip history:** look up a returning customer's previous booking.
- **Sending from the tool:** WhatsApp and email in one click instead of copy and paste.
- **Follow-up:** reminders for quotes that passed their validity date without a reply.
