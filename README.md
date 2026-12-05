# Lock Command — Lock and Unlock Channels

> A ready /lock slash command: locks sending for everyone in a channel or unlocks it with one option, works on the current channel or one you pick, and resets the permission to default on unlock instead of force-allowing it.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/lock-command)

**Language:** JavaScript  
`Discord` `Discord.js` `Slash Commands` `Lock` `Moderation` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `lock.js` file inside the `commands` folder of your bot project (works with the command handler on this site)
2. Give the bot the Manage Channels permission, and make sure its role is above the roles affected by the lock
3. Start it with the {{Run command}} then use `/lock action:Lock` or `/lock action:Unlock channel:#channel`

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `lock.js` داخل مجلد `commands` في مشروع البوت (يعمل مع هاندلر الأوامر الموجود في الموقع)
2. أعطِ البوت صلاحية Manage Channels، وتأكد إن رتبته أعلى من الرتب اللي تتأثر بالقفل
3. شغّل المشروع عن طريق {{أمر التشغيل}} ثم استخدم `/lock action:قفل` أو `/lock action:فتح channel:#روم`

## 💻 Code

See [`lock.js`](lock.js).

## 📝 بالعربي

**كود أمر قفل وفتح الروم**

أمر سلاش /lock جاهز: يقفل الكتابة على الجميع في روم أو يفتحها بخيار واحد، يشتغل على الروم الحالي أو روم تحدده، ويرجع الصلاحية للوضع الطبيعي عند الفتح بدل ما يسمح بها بالقوة.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/lock-command/releases)
