C-002: Advanced Persistent Attack - Multi-Stage
الحالة: مغلق - تم الكشف الجزئي
الخطورة: عالية
التاريخ: 30 نوفمبر 2026
المهاجم: Kali - 192.168.56.104
الضحية: Windows Server 2016 - 192.168.56.105 - WIN-6903S1RPP06
الدومين: N2local.com
المرحلة 1: Stealth Scan
الأمر: nmap -sS -T2 -p 1-1000 --open -Pn 192.168.56.105
المدة: 881.89 ثانية - 14 دقيقة و41 ثانية
النتيجة: 9 بورتات مفتوحة - 53, 88, 135, 139, 389, 445, 464, 593, 636
الكشف: لم يتم الكشف بمستوى 12 لأن السكان بطيء - درس: المهاجم المحترف يستخدم T2 عشان يتخفي
المرحلة 2: SMB Enumeration
smbclient -L //192.168.56.105 -N - فشل - Protocol negotiation timed out - Guest مرفوض
nxc smb 192.168.56.105 -u guest -p '' --shares - نجح جزئيا
النتائج: SMBv1: True - ثغرة قديمة، Signing: True، Null Auth: True، Guest: Disabled
RID Brute: فشل - STATUS_ACCESS_DENIED - السيرفر يمنع تعداد اليوزرات بدون مصادقة - إعداد سليم
المرحلة 2.5: EternalBlue Check
الأمر: nmap --script smb-vuln-ms17-010 -p 445 192.168.56.105
النتيجة: Not Vulnerable - السيرفر محدث رغم تشغيل SMBv1
المرحلة 4: Persistence - Scheduled Task
الأمر: schtasks /create /tn "WindowsUpdate" /tr "calc.exe" /sc onlogon /ru SYSTEM /f
النتيجة: SUCCESS - تم زرع مهمة ثبات باسم خادع WindowsUpdate
الكشف: فشل في البداية لأن Wazuh لم يكن يرسل Sysmon
الثغرة: Detection Gap - Sysmon لم يكن مفعل في ossec.conf
الإصلاح
تمت إضافة قناة 【entity-Microsoft¦canonical_name=Microsoft】-Windows-Sysmon/Operational في C:\Program Files (x86)\ossec-agent\ossec.conf
تم إصلاح مسافة زائدة في <location>
تم عمل Restart-Service WazuhSvc
بعد الإصلاح: Sysmon صار يرسل - 16 حدث في Wazuh
الدليل المحلي: Get-WinEvent -LogName 【entity-Microsoft¦canonical_name=Microsoft】-Windows-Sysmon/Operational - 5 أحداث Id 5
التوصيات
تعطيل SMBv1 نهائيا
تفعيل Sysmon في كل الأجهزة - كان معطل في Wazuh
تفعيل Audit لـ 4698 - Other Object Access Events
مراقبة إنشاء المهام المجدولة - Rule لـ 4698 و Sysmon Event 1
تنبيه على schtasks.exe مع CommandLine فيه /create
MITRE ATT&CK
T1595.001 - Active Scanning: Scanning IP Blocks
T1018 - Remote System Discovery
T1137 - Office Application Startup - Persistence via Scheduled Task
T1053.005 - Scheduled Task/Job
T1110 - Brute Force
