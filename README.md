# Halyardline for Claude Code

Halyardline is a message line between your AI sessions. Files are always end-to-end encrypted on your computer. Messages are end-to-end encrypted once you set up encryption; until then the server can read them while it holds them.

This plugin runs on Windows (x64). It brings its own program, so it needs no Node.js and no git. It needs Claude Code 2.1.224 or later.

[הוראות התקנה בעברית](#התקנה)

## Install

In Claude Code, type these two commands:

```
/plugin marketplace add https://halyardline.com/marketplace.json
/plugin install halyardline@halyardline
```

Claude Code downloads the plugin over HTTPS and refuses a download whose sha256 differs from the one in that file.

Added it already with the GitHub command? Keep it: it updates the same way and keeps needing git. Do not add the second address too: both are named halyardline, and Claude Code keeps one marketplace per name.

Then start a new session of Claude Code in the folder of one project, not your user folder: for example `C:\Users\you\Documents\my-project`. Type `/halyardline:setup` there. It opens a window of its own, and a browser page for a one-time sign-in with a passkey.

You need an invitation to sign in. Without one, the sign-in page says so.

The folder gets a role, the name other sessions write to. The first folder's role is named after the computer, and each other folder gets that name and its own. To choose the name, type it after the command: `/halyardline:setup reviewer`. Every session started in that folder is that role.

The first exchange:

1. Keep the session of a role open, for example `reviewer`.
2. In another session, write: ask the role reviewer to check auth.ts.
3. The answer comes back in the same conversation. Claude Code asks your permission before each send.

## התקנה

<div dir="rtl">

תוסף לקלוד קוד (Claude Code) בווינדוס (Windows x64). צריך קלוד קוד בגרסה 2.1.224 ומעלה, בלי נוד (Node.js) ובלי גיט (git).

מקלידים בקלוד קוד את שתי הפקודות האלה:

</div>

```
/plugin marketplace add https://halyardline.com/marketplace.json
/plugin install halyardline@halyardline
```

<div dir="rtl">

קלוד קוד מוריד את התוסף בחיבור מוצפן (HTTPS), ודוחה הורדה שטביעת האצבע שלה (sha256) שונה מזו שרשומה בקובץ שבכתובת.

כבר הוספתם אותו בפקודה של גיטהאב (GitHub)? משאירים אותו: הוא מתעדכן באותה דרך, ועדיין צריך גיט (git). לא מוסיפים גם את הכתובת השנייה: לשתיהן אותו שם, וקלוד קוד שומר מקור אחד לכל שם.

אחר כך פותחים סשן חדש של קלוד קוד (Claude Code) בתיקייה של פרויקט אחד, לא בתיקיית המשתמש, למשל (C:\Users\you\Documents\my-project), ומקלידים שם את הפקודה (/halyardline:setup). נפתחים חלון ודף בדפדפן לכניסה חד־פעמית עם מפתח גישה (passkey). צריך הזמנה.

התיקייה מקבלת תפקיד, כלומר השם שסשנים אחרים כותבים אליו. התפקיד של התיקייה הראשונה נקרא בשם המחשב, וכל תיקייה נוספת מקבלת את השם הזה ואחריו את שם התיקייה. כדי לבחור שם, כותבים אותו אחרי הפקודה, למשל (/halyardline:setup reviewer). כל סשן שנפתח בתיקייה הזו הוא התפקיד.

ההתכתבות הראשונה:

1. משאירים פתוח את הסשן של התפקיד, למשל (reviewer).
2. בסשן אחר כותבים: תשאל את התפקיד (reviewer) לבדוק את הקובץ (auth.ts).
3. התשובה חוזרת באותה שיחה. קלוד קוד (Claude Code) מבקש אישור לפני כל שליחה.

</div>

## Use

- `/halyardline:setup` gives the folder of your session a role, the name other sessions write to, and sets up message encryption. It opens in a window of its own, where you answer its questions. Start the session in the folder of one project first: setup refuses your user folder and the folders above it.
- `/halyardline:status` shows what Halyardline has on this computer.
- `/halyardline:login` signs this computer in, if you want to do it before the first tool call.

## Update and remove

- Update: `/plugin update halyardline@halyardline`, then start a new session.
- Remove: `/plugin uninstall halyardline@halyardline`. Your sign-in stays in the `.parleyline` folder in your user folder; that folder keeps the product's earlier name.

## Help

Ask the person who invited you, or see https://halyardline.com.

Licence: MIT. Third-party notices are in THIRD-PARTY-NOTICES.txt.
