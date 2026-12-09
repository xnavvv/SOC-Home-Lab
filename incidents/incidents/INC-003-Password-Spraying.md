# INC-003: Password Spraying + Kerberoasting Attempt

**الحالة:** مغلق - تم الكشف
**الخطورة:** عالية
**التاريخ:** 8 ديسمبر 2026
**المهاجم:** Kali - 192.168.56.104
**الضحية:** Windows Server 2016 - 192.168.56.105 - WIN-6903S1RPP06

## الهدف
تجربة باسورد واحد ضعيف على عدة يوزرات، وطلب تذاكر Kerberos، مثل المهاجم الحقيقي.

## المرحلة 1: إنشاء حسابات
- net user testuser Password123! /add /domain - نجح
- net user svc_sql Password123! /add /domain - نجح
- setspn -S MSSQLSvc/... svc_sql - فشل - Unable to locate account - 0x525

## المرحلة 2: Kerberoasting - فشل بسبب بيئة المختبر
- الأمر: impacket-GetUserSPNs -request -dc-ip 192.168.56.105 N2local.com/guest:''
- النتيجة: No route to host ثم invalidCredentials 52e
- السبب: السيرفر مو Domain Controller حقيقي، هو سيرفر عادي باسم N2local.com، ما فيه KDC حقيقي
- الدرس: Kerberoasting يحتاج دومين كونترولر حقيقي، مو سيرفر عادي

## المرحلة 3: Password Spraying - نجح جزئيا
- ملف: users.txt - testuser, svc_sql, Administrator, Guest
- باسورد واحد: Password123!
- النتائج:
    - testuser + Password123! -> SUCCESS - Enumerated shares ADMIN$, C$, IPC$, NETLOGON, SYSVOL
    - svc_sql + Password123! -> موجود Active Yes بس Last logon Never - ما يدخل بـ SMB، حساب خدمة
    - Administrator + Password123! -> LOGON_FAILURE
    - Guest -> ACCOUNT_DISABLED

## الكشف في Wazuh
- البحث عن 4625 لحاله: لا نتائج - لأن eventID مو كلمة بحث
- البحث عن Administrator: 21 ضربة - أحداث 4634 و 4624/4625
- البحث عن Sysmon: 16 ضربة بعد إصلاح ossec.conf
- الدليل: net user svc_sql /domain - Account active Yes, Last logon Never

## التوصيات
1. منع استخدام نفس الباسورد على عدة حسابات
2. تفعيل Account Lockout بعد 5 محاولات فاشلة
3. مراقبة Password Spraying: عدة يوزرات، نفس IP، نفس الوقت، باسورد واحد
4. فصل حسابات الخدمة عن حسابات الدخول - svc_sql ما يدخل بـ SMB
5. بناء Domain Controller حقيقي لـ Kerberoasting في المختبر القادم

## MITRE ATT&CK
- T1110.003 - Password Spraying
- T1558.003 - Kerberoasting
- T1078 - Valid Accounts
- T1018 - Remote System Discovery
