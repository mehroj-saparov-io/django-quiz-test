### PUBLIC SAHIFALAR (Kirish talab qilinmaydi – Django URLconf'da middleware orqali cheklanmaydi)

- `/` yoki `/home/`  
  Asosiy sahifa (landing page).  
  Ko'rinadi: Eng yangi va popular public testlar ro'yxati (masalan, "Top 10 solved tests", "New quizzes"). Headerda: Login, Register tugmalari. Qidiruv maydoni (public testlar uchun). Harakat: Testni bosganda agar public bo'lsa ko'rish mumkin, lekin yechish uchun login/register talab qilinadi (redirect bilan). Footerda: About, Terms, Privacy links.

- `/explore/` yoki `/tests/public/`  
  Barcha public testlarni ko'rish sahifasi.  
  Filter va sort: Yangi, Popular (solved count bo'yicha), Kategoriya (optional, keyin qo'shish). Pagination bilan. Harakat: Testni tanlash → agar yechmoqchi bo'lsa login/register so'raydi.

- `/login/`  
  Kirish sahifasi.  
  Form: Email + Password (Variant A) yoki Email kiritgandan keyin OTP code yuboriladi (Variant B – zamonaviy, tavsiya etaman). Qo'shimcha: "Google bilan kirish" tugmasi (OAuth 2.0 orqali, django-allauth bilan). Muvaffaqiyatli bo'lsa → /@[username]/ dashboard'ga redirect. Xato bo'lsa: Error message + resend code option.

- `/register/`  
  Ro'yxatdan o'tish sahifasi.  
  Form: Email, Username, Password (optional, chunki OTP bilan ishlaydi). "Google bilan ro'yxatdan o'tish" tugmasi (OAuth orqali, email avto-verified bo'ladi). Submitdan keyin: User inactive yaratiladi, emailga 6 xonali OTP code yuboriladi (Celery yoki simple SMTP bilan), redirect → /verify-email/. Google bilan bo'lsa: Skip verify, to'g'ridan login.

- `/verify-email/`  
  Email tasdiqlash sahifasi (OTP code kiritish).  
  Form: 6 xonali code. To'g'ri bo'lsa: user.is_active = True, avto-login, redirect → /@[username]/. Noto'g'ri bo'lsa: Error + resend code tugmasi. Time limit: 5-10 minut (Django cache bilan cheklash). Google OAuth bilan register bo'lsa: Bu sahifa skip bo'ladi.

- `/password/reset/`  
  Parolni unutdim sahifasi.  
  Form: Email kiritish. Submitdan keyin: Emailga reset link yoki OTP code yuboriladi, redirect → /password/reset/done/. (django.contrib.auth.views.PasswordResetView ishlatish tavsiya).

- `/password/reset/done/`  
  Parol tiklash so'rovi yuborilgani haqida tasdiqlash sahifasi.  
  Matn: "Emailga link/code keldi, tekshiring". Back to login link.

- `/password/reset/confirm/<uidb64>/<token>/`  
  Yangi parol o'rnatish sahifasi (token orqali).  
  Form: Yangi password + confirm. Muvaffaqiyatli bo'lsa → login va redirect dashboard'ga.

- `/tests/<slug>/`  
  Public/private testni ko'rish sahifasi.  
  Agar public bo'lsa: Test haqida info (title, description, solved count). "Start quiz" tugmasi → login talab qiladi agar kirilmagan bo'lsa. Agar private bo'lsa: Password kiritish formi ochiladi, to'g'ri bo'lsa → start.

### AUTHENTICATED SAHIFALAR (Kirish talab qilinadi – LoginRequiredMixin yoki decorator bilan cheklash)

- `/@<username>/` yoki `/dashboard/`  
  Shaxsiy dashboard.  
  Tabs yoki sections:  
  - Global tests: Eng yangi public testlar (explore kabi, lekin personalized recommendations optional).  
  - My tests: Yaratgan testlar ro'yxati (title, public/private, attempts count).  
  - Create test: Yangi test yaratish tugmasi → redirect /@<username>/tests/new/.  
  - My results: Yechgan testlar va natijalar (score, date).  
  - Profile: Profil sozlamalari linki → /profile/.  
  Headerda: Logout, Search (shaxsiy testlar uchun).

- `/@<username>/tests/`  
  Mening testlarim ro'yxati sahifasi.  
  Ro'yxat: Har bir test – title, slug, public/private, attempts count, actions (edit, delete, results). Filter: Active/archived (optional).

- `/@<username>/tests/new/`  
  Yangi test yaratish sahifasi.  
  Form: Title, Description (optional), Questions (multiple: text + choices + correct one), Public/Private toggle, Password (agar private bo'lsa). Submitdan keyin: Slug auto-generate, redirect → /@<username>/test/<slug>/.

- `/@<username>/test/<slug>/`  
  Test boshqarish paneli (faqat author uchun).  
  Ko'rinadi: Test info, questions list. Actions: Edit test (questions add/remove), Public/Private o'zgartirish, Password set/reset, Delete (confirm bilan), Results link → /@<username>/test/<slug>/results/.

- `/@<username>/test/<slug>/edit/`  
  Test tahrirlash sahifasi.  
  Form: Title, questions edit (AJAX bilan dynamic add/remove), privacy sozlamalari. Save bo'lsa → redirect back to /@<username>/test/<slug>/.

- `/@<username>/test/<slug>/results/`  
  Natijalar va leaderboard sahifasi (faqat author uchun).  
  Table: Yechgan user (username), Score/percentage, Date. Leaderboard: Sort by score DESC, time ASC. Export option (CSV, optional). Pagination agar ko'p bo'lsa.

- `/tests/<slug>/start/`  
  Test yechish sahifasi (kirgan foydalanuvchilar uchun).  
  Flow: Savollar ketma-ket (radio buttons), Next/Previous (optional), Submit. Private bo'lsa: Password check oldin. Real-time save (optional, AJAX bilan). Tugagach → redirect /tests/<slug>/result/.

- `/tests/<slug>/result/`  
  Natija sahifasi.  
  Ko'rinadi: Your score, percentage, correct/wrong answers (optional show). Leaderboard link (agar public bo'lsa). "Retake" tugmasi.

- `/profile/` yoki `/@<username>/profile/`  
  Profil ko'rish va tahrirlash sahifasi.  
  Ko'rinadi: Username, Email (verified/not), Created tests count, Solved tests count. Edit form: Username change (unique check), Password change (old + new + confirm), Email change (quyidagi flow bilan). Save bo'lsa: Success message.

- `/profile/email/change/`  
  Email o'zgartirish sahifasi (xavfsiz flow – industry standard).  
  Form: Yangi email kiritish. Submitdan keyin: Eski email saqlanib turadi, yangi emailga OTP code yuboriladi, redirect → /verify-email-change/. Ogohlantirish matni: "Yangi email tasdiqlangandan keyin faollashadi. Tasdiqlanmasa, eski email qoladi. Eski emaildan bildirishnoma keladi (masalan: 'Sizning emailingiz o'zgartirilmoqda, agar bu siz bo'lmasangiz, e'tibor bering')."  
  Idea: Agar yangi email tasdiqlansa, eski emailga "Emailingiz muvaffaqiyatli o'zgartirildi" bildirishnomasi yuboriladi (xavfsizlik uchun). Avto-o'chirish yo'q – faqat tasdiqlanganda o'zgartiriladi.

- `/verify-email-change/`  
  Yangi email tasdiqlash sahifasi (OTP code).  
  Form: Code kiritish. To'g'ri bo'lsa: Email yangilanadi, session update, redirect → /profile/ bilan success message. Noto'g'ri: Error + resend. Eski email saqlanib qoladi agar tasdiqlanmasa.

- `/logout/`  
  Chiqish sahifasi.  
  Session clear, redirect → /login/ yoki /.

### Muhim Takliflar va To'g'rilashlar (Senior darajadagi maslahatlar)
- **Google OAuth**: `/login/` va `/register/` da "Google bilan" tugmasi qo'shing. Pathlar: `/accounts/google/login/` (django-allauth standart), callback → `/accounts/google/login/callback/`. Google Console'da redirect URI qo'shing. Foydalanuvchi yaratilganda email avto-verified.
- **Security**: Barcha authenticated pathlarda author check (quiz.author == request.user). Private test uchun password hash (make_password bilan). Rate limit login/register uchun (django-ratelimit).
- **URL Struktura**: @username ishlatish – SEO va share uchun yaxshi (masalan, GitHub kabi). Slug – unique va auto (django.utils.text.slugify).
- **Kamchilik To'g'rilash**: Oldingi variantlarda inbox/today kabi qo'shimcha yo'q – faqat muhimlar (test yaratish/yechish, profile edit, auth). Email change flow – ogohlantirish bilan xavfsiz.
- **Deployment Maslahat**: Django 5.x, allauth uchun social auth, email uchun SendGrid/Mailgun. Frontend: Bootstrap/Tailwind uchun responsive.

