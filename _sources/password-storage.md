---
title: "«المفروض الموقع ميحفظش الباسورد بتاعك»"
channel: فهم
date: 2026-12-31 22:00:00 +0200
published: "٣١ ديسمبر ٢٠٢٦، ١٠:٠٠ م (توقيت القاهرة)"
basis: "سكريبت الشورت (١٤ سطر) + وصف الفيديو المنشور"
youtube: https://www.youtube.com/watch?v=8ry2jbve7II
origin: "من سلسلة «الإنترنت والأمان» على القناة: «إيه اللي بيحصل لما بتكتب باسورد؟».\nالمرجع اللي بيحكم الفيديو كله هو **NIST SP 800-63B-4** (٢٦ أغسطس ٢٠٢٥) — هو مصدر الرقم الوحيد في الشورت (الطول)، وهو اللي بيحوّل السؤال من «إزاي أختار باسورد قوي» لـ«إزاي المفروض يتخزن»."
sources:
  - claim: "الموقع بيوصله باسوردك فعلًا؛ وHTTPS بتشفّر الطريق بين المتصفح والموقع وبس"
    source: ""
    urls:
      - "https://www.cloudflare.com/learning/ssl/what-is-https/"
    read: "١ يناير ٢٠٢٧"
  - claim: "المفروض الموقع ميخزّنش الباسورد زي ما هو، ولا كنص صريح أصلًا"
    source: ""
    urls:
      - "https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html"
    read: "١ يناير ٢٠٢٧"
  - claim: "الهاش عملية اتجاه واحد: سهل تتحسب، وصعب ترجع منها للكلمة"
    source: ""
    urls:
      - "https://en.wikipedia.org/wiki/Cryptographic_hash_function"
    read: "١ يناير ٢٠٢٧"
  - claim: "من غير ملح، نفس الباسورد بيدّي نفس البصمة، فالهاكر بيحسب مرة ويقارن على كل الحسابات"
    source: ""
    urls:
      - "https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html"
    read: "١ يناير ٢٠٢٧"
  - claim: "الملح سلسلة عشوائية فريدة لكل مستخدم، فالكسر بيبقى واحد واحد، وكسر واحد ميفيدش في التاني"
    source: ""
    urls:
      - "https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html"
    read: "١ يناير ٢٠٢٧"
  - claim: "الهاش السريع عيب: SHA-256 مش مناسب لتخزين الباسوردات، والمطلوب خوارزميات بطيئة عن قصد زي Argon2id وbcrypt وPBKDF2"
    source: ""
    urls:
      - "https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html"
    read: "١ يناير ٢٠٢٧"
  - claim: "٢٠ باسورد شهير بيفتحوا حوالي ١٠٪ من الحسابات"
    source: ""
    urls:
      - "https://ebac2018.sites.pomona.edu/classes/cs181s/2024sp/lectures/14-passwords/passwords.pdf"
    read: "١ يناير ٢٠٢٧"
  - claim: "الحد الأدنى بقى ١٥ حرف لو الباسورد لوحده، و٨ لو جزء من عاملين (مع خطوة تانية)"
    source: ""
    urls:
      - "https://pages.nist.gov/800-63-4/sp800-63b.html"
    read: "١ يناير ٢٠٢٧"
unsourced: "- **«لو موقع بعتلك باسوردك في إيميل، يبقى مش مخزّنه كهاش من الأصل»** — استنتاج منطقي مباشر من إن الهاش مش بيرجع (سطر ٣)، مفيش صفحة بتنص على الجملة نفسها. الاستنتاج سليم، بس مش متسجل كمصدر.\n- **«١٠٪ من الحسابات»** جاية من محاضرة جامعية (CS181S، Pomona) مش من دراسة أصلية. لو الموقع عايز مصدر أقوى، ده يحتاج الرجوع للدراسة اللي المحاضرة بتقتبسها.\n- **حد الـ١٥ حرف** هو **متطلب** على الأنظمة اللي بتشتغل بقواعد NIST، مش قانون عالمي؛ الفيديو بيقول «الحد الأدنى القياسي» وده التوصيف الصح."
---
