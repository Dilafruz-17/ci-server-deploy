CI/CD loyiha fayllari

Ichida:
- index.html — serverga joylanadigan oddiy veb-sahifa
- .github/workflows/ci.yml — main branch'ga push bo‘lganda ishga tushadigan workflow

MUHIM:
1) \\192.168.100.244 manzilining o‘zi yetarli emas. To‘liq Windows share yo‘li kerak:
   \\192.168.100.244\SHARE_NAME
   SHARE_NAME o‘rniga serverdagi haqiqiy umumiy papka nomini yozing.
2) Workflow `self-hosted, windows` runner talab qiladi. Runner serverga yoki shu
   tarmoqdagi Windows kompyuterga o‘rnatilgan va GitHub repository'ga ulangan bo‘lishi kerak.
3) Runner ishlayotgan Windows hisobida share papkaga yozish ruxsati bo‘lishi kerak.
4) Fayllarni GitHub repository'ga joylang; `ci.yml` aynan:
   .github/workflows/ci.yml
   manzilida bo‘lsin.
5) `main` branch'ga push qiling. Actions bo‘limida workflow natijasini ko‘ring.

Bu workflow HTML faylni tekshiruvdan keyin Windows share papkaga ko‘chiradi.
