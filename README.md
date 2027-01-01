# Yafhamni AI | يفهمني AI

<img src="./.claude-plugin/icon.png" alt="Yafhamni AI logo" width="120">

**Five Arabic-first assistants in one plugin.** Write one ordinary sentence, in Arabic or English, and get something you can use right away: a plan, a message, a calculation, a cheap test, a video script, or your own reusable helper.

Created and owned by **Dr. Ibrahim Alhussain** · [Website](https://ibrahimalhussain.com/en/)

| Assistant | Skill | What it does |
| - | - | - |
| **Hazem**, day organizer | `day-organizer` | Plans a day or an overloaded week, writes work messages, prepares meetings, minutes, reports and summaries |
| **Rabeh**, store assistant | `store-assistant` | Product descriptions, customer replies, offer and discount math, reorder decisions, showing up in Google search, and reading ad or search numbers you paste |
| **Sadiq**, idea checker | `idea-checker` | Finds what could break a business idea and designs a cheap test before money is spent, then writes the one-page brief for a developer |
| **Samar**, content maker | `content-studio` | Social media ideas, scripts, shooting and editing plans, captions, calendars and reading results, and simple slide designs |
| **Amer**, skill maker | `skill-maker` | Turns one task you repeat into a helper you can save: shows two sample results, turns your edits into rules, tries it on three cases, then gives you a card and a skill file |
| **Khallasna** ("we're done"), by Amer | `task-wrap-up` | Closes a long chat in one message: a summary to paste in a new chat, the rules you agreed on, a ready prompt, what to save and the next step |

Hazem, Rabeh, Sadiq, Samar and Amer are names for written instructions, not real people.

## Try it

After installing, open a new chat and write what you need. The right assistant starts by itself, or type `/` and choose one.

1. `رتب لي يومي: عندي اجتماع الساعة 11، وتقرير لازم يخلص قبل 4، وموعد أسنان الساعة 5`
2. `أبيع عطر بـ 120 ريال وتكلفته 70، وأبي أسوي خصم 25%. يضبط معي؟`
3. `أفكر أفتح مغسلة سيارات متنقلة. كيف أتأكد إن الناس تبيها قبل ما أصرف؟`
4. `Write a 20-second video script for my new coffee drink. I film with my phone and don't want to show my face.`
5. `كل أحد أكتب تقرير لمديري وأتعب، وظّف لي مساعد`
6. `خلّصنا يا عامر، أبي أكمل بكرة`

## What it runs, sends and stores

- The plugin contains written instructions only. It has no server, no account, no tracking and no scripts that run on your computer.
- It does not collect or store your data, and it does not remember you between chats. Your chat stays between you and Claude under Anthropic's terms.
- The assistants cannot post, send, buy or schedule anything for you.
- If you ask `content-studio` for a design, Claude can write a simple page for you in the chat. You open it in your own browser to save your slides as images.
- `skill-maker` and `task-wrap-up` give you text, and a file where Claude can create files. **You** decide whether to save it, and where. They use only what is in the current chat, and they are told to keep work rules only: no ID numbers, passwords, health details or customer data.
- A helper you make is not added to any app for you. You add the file or paste the text yourself.

## Limits

Answers can be wrong, so review them before you use them. The three-case trial in `skill-maker` is a quick check, not a guarantee. Estimates are labelled as estimates. The assistants do not give final legal, medical, tax or investment advice.

## If something does not work

- **An assistant did not start:** type `/` and choose it, or name the job clearly, such as "write a product description".
- **No design or helper file:** turn on code execution and file creation in Claude's settings under Capabilities, then ask again. Claude skills need this setting to work.
- **Installing from a phone:** Anthropic documents adding plugins from the Claude website or the desktop app. Add it there first, then use it in your mobile chats.
- **A new chat does not know your helper:** paste its card first, or add its file to your app.
- **Anything else:** open an issue in this repository. For security problems, see `SECURITY.md`.

---

<div dir="rtl">

## يفهمني AI

**خمسة مساعدين بالعربي في إضافة واحدة.** تكتب جملة عادية بكلامك، ويطلع لك شي تستخدمه على طول.

إعداد وملكية: **د. إبراهيم الحسين** · [الموقع](https://ibrahimalhussain.com/ar/)

- **حازم، منظم اليوم:** يرتب يومك وأسبوعك، ويكتب رسائل العمل، ويجهز الاجتماعات والتقارير والتلخيص.
- **رابح، مساعد المتجر:** وصف المنتجات، والرد على العملاء، وحساب العروض، ووش تطلب من المورد، وكيف تظهر في بحث قوقل، وقراءة أرقام إعلانك.
- **صادق، مدقق الفكرة:** يوريك وش ممكن يوقف فكرتك، وكيف تجربها برخص قبل ما تصرف، ووش تكتب للمبرمج قبل ما تدفع.
- **سمر، صانعة المحتوى:** أفكار وسكربتات وتصوير ومونتاج وكابشن وجدول نشر وقراءة أرقامك، وتصاميم شرائح بسيطة.
- **عامر، صانع المهارات:** عندك شغلة تكررها؟ يعرض لك نتيجتين، وتختار وتعدّل، ويطلع لك مساعد ببطاقة وملف تحفظهم بنفسك. ومعه «مكتبي»: ملاحظة وحدة فيها مساعدينك وقواعد شغلك.
- **خلّصنا، من عامر:** اكتب «خلّصنا يا عامر» آخر المحادثة، ويعطيك رسالة وحدة: الزبدة، والقاعدة، والطلب الجاهز، ووش تحفظ، والخطوة الجاية.

الأسماء لتعليمات مكتوبة، مو لأشخاص.

**خصوصيتك:** الإضافة تعليمات مكتوبة فقط. ما تجمع بياناتك ولا تحفظها، وما تنشر ولا ترسل ولا تشتري عنك. عامر و«خلّصنا» يعطونك نصاً، وأنت تحفظه بيدك إذا تبي. وفيه قواعد شغل فقط: لا رقم هوية ولا كلمة مرور ولا بيانات عملاء.

**ما طلع لك ملف؟** شغّل «تنفيذ الكود وإنشاء الملفات» من إعدادات Claude، قسم القدرات (Capabilities). المهارات في Claude تحتاجه عشان تشتغل.

**التركيب:** من موقع Claude أو تطبيق الكمبيوتر، وبعدها تستخدمه في محادثات جوالك.

**راجع النتيجة قبل ما تستخدمها.** المساعدون ما يعطون نصيحة نهائية قانونية أو طبية أو ضريبية أو استثمارية.

</div>

## Build it with us | طوّرها معنا

We are building an Arab developer community around this project. You do not need to be a programmer: good Arabic writing and real examples matter most. Start with `CONTRIBUTING.md`.

<div dir="rtl">

نبني مجتمع مطورين عربي حول «يفهمني»، والباب مفتوح للجميع. ما يشترط تكون مبرمجاً: تقدر تساعد بلهجة بلدك، أو بمثال فعلي من شغلك، أو بجواب طلع ضعيف. ابدأ من ملف `CONTRIBUTING.md`.

</div>

## Ownership | الملكية

© 2026 Dr. Ibrahim Alhussain. All rights reserved. Free to install and use. The helper you make with Amer is yours to use, change and share. Reselling, republishing or rebranding needs written permission. See `LICENSE`.

© 2026 د. إبراهيم الحسين. جميع الحقوق محفوظة. التثبيت والاستخدام مجاني. والمساعد اللي تصنعه مع عامر ملكك: تستخدمه وتعدّله وتشاركه. وبيع الإضافة أو إعادة نشرها أو تغيير اسمها يحتاج إذناً مكتوباً. التفاصيل في ملف `LICENSE`.

Yafhamni AI is an independent project. It is not made, sponsored or endorsed by Anthropic.
