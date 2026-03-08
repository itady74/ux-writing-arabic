# ux-writing-arabic

**دليل احترافي لكتابة نصوص واجهة المستخدم بالعربية**
An expert guide for writing Arabic UI text — buttons, errors, empty states, microcopy, and more.

---

## ما هو هذا المشروع؟ · What is this?

مهارة ذكاء اصطناعي تحمّل دليل أسلوب المحتوى العربي الكامل مباشرةً داخل أي محادثة مع الـ AI.
بمجرد تثبيتها، يعرف الـ agent كيف يكتب ويراجع أي نص عربي في الواجهات بشكل صحيح.

An AI skill that injects a complete Arabic content style guide into any agent conversation.
Once installed, the agent knows how to write and review any Arabic UI text correctly.

**يُستخدم لـ · Use for:**

- أزرار، تسميات، إشعارات · Buttons, labels, notifications
- رسائل الخطأ والنجاح · Error & success messages
- الحالات الفارغة · Empty states
- النصوص المصغّرة (Microcopy) · Microcopy
- تدفقات الإعداد · Onboarding flows

---

## التثبيت · Installation

### عن طريق الشات (مباشرةً مع الـ agent) · Via agent chat

اكتب في أي محادثة مع Claude / Antigravity / OpenCode / Cursor / Windsurf:
Type in any Claude / Antigravity / OpenCode / Cursor / Windsurf chat:

```
npx skills add arabixuxwriting/ux-writing-arabic
```

الـ agent سيشغّل الأمر ده ويثبّت المهارة تلقائيًا.
The agent will run this command and install the skill automatically.

---

### عن طريق git (قبل النشر / local) · Via git (pre-publish / local)

```bash
# Clone the skill into your project's .skills folder
git clone https://github.com/arabixuxwriting/ux-writing-arabic.git .skills/ux-writing-arabic
```

أو اكتب في الشات:
Or type in chat:

```
git clone https://github.com/arabixuxwriting/ux-writing-arabic.git .skills/ux-writing-arabic
```

---

### الـ agents المدعومة · Supported agents

| Agent               | طريقة التثبيت                                                     |
| ------------------- | ----------------------------------------------------------------- |
| **Antigravity**     | اكتب في الشات: `npx skills add arabixuxwriting/ux-writing-arabic` |
| **Claude Code**     | اكتب في الشات: `npx skills add arabixuxwriting/ux-writing-arabic` |
| **OpenCode**        | اكتب في الشات: `npx skills add arabixuxwriting/ux-writing-arabic` |
| **Cursor**          | اكتب في الشات: `npx skills add arabixuxwriting/ux-writing-arabic` |
| **Windsurf**        | اكتب في الشات: `npx skills add arabixuxwriting/ux-writing-arabic` |
| **VS Code Copilot** | اكتب في الشات: `npx skills add arabixuxwriting/ux-writing-arabic` |
| **Terminal مباشر**  | `npx skills add arabixuxwriting/ux-writing-arabic`                |

> [!NOTE]
> المهارة لسه مش منشورة على skills.sh. استخدم طريقة git في الوقت الحالي.
> Skill not yet published on skills.sh. Use the git method for now.

---

## الاستخدام · Usage

بعد التثبيت، اكتب في الشات:
After installing, type in chat:

```
/ux-writing-arabic راجع نص الزر ده: "إرسال"
/ux-writing-arabic اكتب رسالة خطأ لفشل الدفع
/ux-writing-arabic هل الحالة الفارغة دي صح: "لا توجد نتائج"
```

أو بالإنجليزي:

```
/ux-writing-arabic review this button: "إرسال"
/ux-writing-arabic write an error message for failed payment in Arabic
/ux-writing-arabic check empty state: "لا توجد نتائج"
```

---

## محتوى المهارة · Skill Contents

| الملف          | المحتوى                    |
| -------------- | -------------------------- |
| `SKILL.md`     | الدليل الكامل — 8 أقسام    |
| `checklist.md` | قائمة مراجعة قبل الإطلاق   |
| `examples.md`  | أمثلة تطبيقية موسعة        |
| `glossary.md`  | مسرد المصطلحات ثنائي اللغة |
| `reference.md` | مرجع سريع للمصطلحات        |

---

## الجمهور المستهدف · Audience

كتّاب UX · مصممو منتجات · مطورو واجهات عربية · مديرو منتجات · استراتيجيو المحتوى

---

_v1.0.0 · MIT · arabixuxwriting_
