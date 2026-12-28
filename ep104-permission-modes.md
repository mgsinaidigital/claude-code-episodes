# الحلقة ١٠٤ — أوضاع الصلاحيات

الملف الجاهز: [ep104-settings.json](ep104-settings.json)

## الأوضاع

| الوضع | بيعمل إيه |
| --- | --- |
| `default` | بيسألك قبل معظم الأفعال اللي بتعدّل ملفات أو تشغّل أوامر أو تلمس الشبكة. وبيتقبل `manual` كاسم تاني ليه. |
| `acceptEdits` | القراءة وتعديل الملفات وأوامر الملفات العادية زي `mkdir` و`touch` و`mv` و`cp`. |
| `plan` | القراءة، وأي أوامر مصنّف الوضع التلقائي بيراجعها ويوافق عليها. |
| `auto` | مصنّف بيراجع الأفعال بدالك بدل ما يسألك في كل مرة. |
| `dontAsk` | قراءة الملفات جوّه فولدرات شغلك والأدوات الموافق عليها قبل كده، وأي حاجة كانت هتسألك بتترفض. |
| `bypassPermissions` | كل حاجة، ما عدا استثناءات. للكونتينرات والأجهزة المعزولة بس. |

## تبدّل بينهم إزاي

- في التيرمنال: `Shift+Tab` بيلف على الأوضاع. من `auto` أول دوسة بترجعك لـ `default`، وبعدها اللفة بتمشي `default` → `acceptEdits`، وبعدين `plan` لو متاح.
- `dontAsk` مش بيظهر في اللفة خالص، بتظبطه بـ `--permission-mode dontAsk`.
- `bypassPermissions` بيظهر في اللفة بعد ما تبدأ بيه بـ `--permission-mode bypassPermissions` أو `--dangerously-skip-permissions`، أو من `defaultMode` في إعدادات المستخدم أو `--settings` أو الإعدادات المُدارة.
- من VS Code: مؤشر الوضع، أو `claudeCode.initialPermissionMode` في إعداداتك.
- من تطبيق الديسكتوب: قائمة الأوضاع.

## تخليه الوضع الافتراضي

في `~/.claude/settings.json` لكل جلسات الجهاز، أو في `.claude/settings.json` بتاع المشروع:

```json
{
  "permissions": {
    "defaultMode": "default"
  }
}
```

القيم المقبولة هي أسماء الأوضاع اللي فوق. وحاجة مهمة: لو حطيت `"auto"` أو `"bypassPermissions"` في `.claude/settings.json` أو `.claude/settings.local.json` القيمة دي مش بتتطبق.

## المصدر

توثيق كلود كود: https://code.claude.com/docs/en/permission-modes
