
## دستورات پایه

- ساخت و تغییر نام Vlan
vlan 10
name Mali

**دستور** vlan 20  **یک** Vlan **لایه دویی میسازد که می توانید در** Show vlan brief **ان را ببینید** **(البته یک** Name **به آن اختصاص دهید)**

**دستور**  int vlan 20 **باعث ایجاد یک اینترفیس مجازی لایه سه ای (**SVI**) میشود که در** show ip interface brief **قابل رویت است و جهت** IP **دادن به** Vlan **کاربرد دارد.**


**1-1-1**   **نحوه** Monitoring **در** Vlan**ها**

·      دستور Show IP interface vlan1:

Switch# Show IP Interface Vlan 1

نتیجه زیر در دستور show ip interface vlan 1 حاصل می‌شود:

·      نمایش IP و Subnetmask یک VLAN خاص. البته در صورتی که به Vlanی بیای IP دهید

Switch# show run int vlan 1
فقط کافی است که بجای ip بنویسی run همین (طبق دستور بالایی)
·      کدام پورت ها عضو یک Vlan خاص هستند:

Switch#  Show vlan id 10
اینطور حفظ شود: ما برای نمایش این که چه پورت هایی عضو چه vlanهایی هستند چیکار می کنیم: میگیم show vlan brief پس ابتتدای دستور ما show vlan است حال یک id هم انتهاش میاد.

·      بدست آوردن قسمت Perfix یک IP یعنی /24 و...

Switch#  show  int vlan 10


مبحث SSh
چک لیست سریع در یک نگاه
![[Pasted image 20261128194938.png]]












----------------------------------------------------------------------------------------------------------------------------------------------------

مبحث کار با GNS3


کار را GNS3
برای کار با آن به دو تا برنامه نیاز داریم ][[DOC - VMware]]
یکی خود gns3 و دیگری gns3 vm که داخل VMware اجرا میشه [[Doc - Monitoring (PRTG)]]




======================================================================
  مستند عیب‌یابی و رفع مشکل اتصال GNS3 به GNS3 VM (خطای vmrun.exe)
======================================================================

۱. شرح مسئله (Problem Statement):
---------------------------------
هنگامی که نرم‌افزار VMware Workstation در مسیری غیر از درایو پیش‌فرض (C)
-مانند درایو D- نصب می‌شود، برنامه GNS3 نمی‌تواند ابزار کنترلی vmrun.exe را پیدا کند.
در نتیجه:
- خطای "VMware vmrun tool could not be found" نمایش داده می‌شود.
- وضعیت GNS3 VM در پنجره Servers Summary خاکستری و خیلی از مواقع قرمز (قطع) باقی می‌ماند.

۲. علت ریشه‌ای (Root Cause):
----------------------------
برنامه GNS3 به صورت پیش‌فرض مسیر پیش‌فرض VMware را در درایو C بررسی می‌کند.
اگر برنامه در درایو D نصب باشد، برای اینکه سیستم‌عامل و GNS3 بتوانند دستورات
کنترلی ماشین مجازی را اجرا کنند، مسیر پوشه حاوی vmrun.exe باید در متغیر محیطی
سیستم (System Environment Variables - PATH) تعریف شده باشد.

۳. مراحل گام‌به‌گام رفع مشکل (Step-by-Step Resolution):
------------------------------------------------------
گام اول: استخراج مسیر پوشه VMware
  - به مسیر نصب VMware در درایو D بروید.
  - پوشه‌ای که فایل vmrun.exe در آن قرار دارد را پیدا کنید.
  - مسیر آن پوشه را کپی کنید (دقت کنید فقط مسیر پوشه، نه نام فایل!).
    مثال:
    D:\Program Files\VMware\VMware Workstation

گام دوم: افزودن به متغیرهای سیستمی ویندوز (Environment Variables)
  - کلیدهای Win + S را فشرده و عبارت زیر را جستجو کنید:
    Edit the system environment variables
  - در پنجره باز شده، در سربرگ Advanced، روی دکمه Environment Variables کلیک کنید.
  - در بخش پایینی یعنی System variables، متغیر Path را پیدا کرده و روی Edit بزنید.
  - روی دکمه New کلیک کنید و مسیر پوشه کپی‌شده را Paste کنید.
  - تمام پنجره‌ها را با OK تأیید کنید و ببندید.

گام سوم: تست و راستی‌آزمایی در CMD
  - یک پنجره Command Prompt (CMD) باز کرده و دستور زیر را اجرا کنید:
      where vmrun
  - البته در CMD باید در مسیر D:\Program Files\VMware\VMware Workstation قرار بگیرد و اگر مسیر فایل vmrun.exe چاپ شد، یعنی ویندوز با موفقیت آن را می‌شناسد.

گام چهارم: اعمال در GNS3
  - برنامه GNS3 را کاملاً ببندید و مجدداً باز کنید.
  - وارد مسیر زیر شوید:
      Edit -> Preferences -> GNS3 VM
  - گزینه "Enable the GNS3 VM" را فعال کرده و نوع Virtualization engine را VMware انتخاب کنید.
  - نام ماشین مجازی (VM name) را بر روی GNS3 VM قرار داده و Apply و OK کنید.

۴. نتیجه نهایی (Outcome):
-------------------------
ارتباط برقرار شده و هر دو گزینه (Local Server و GNS3 VM) در Servers Summary با چراغ سبز مشخص خواهند شد.


# راهنمای رفع خطای Nested Virtualization در VMware برای GNS3 VM

هدف:
این راهنما برای زمانی است که گزینهٔ
“Virtualize Intel VT-x/EPT or AMD-V/RVI”
را در تنظیمات VMware برای ماشین مجازی، مثل GNS3 VM، فعال می‌کنیم اما ماشین روشن نمی‌شود و خطایی مشابه موارد زیر می‌گیریم:

Feature 'hv.capable' was 0, but must be at least 0x1.
Module 'FeatureCompatLate' power on failed.

یا:

Virtualized Intel VT-x/EPT is not supported on this platform.

این مشکل ممکن است به فعال بودن VBS یا Hypervisor ویندوز مربوط باشد؛ در این وضعیت VMware نمی‌تواند قابلیت مجازی‌سازی سخت‌افزاری را به ماشین مجازی منتقل کند.

هشدار:
خاموش کردن VBS، Credential Guard یا Memory Integrity می‌تواند بعضی قابلیت‌های امنیتی ویندوز را غیرفعال کند. اگر رایانه سازمانی است، قبل از تغییر تنظیمات با مدیر IT هماهنگ کنید.

مرحلهٔ ۱: فعال کردن Nested Virtualization در VMware

1. ماشین مجازی را کاملاً خاموش کنید؛ آن را Suspend نکنید.
2. در VMware به مسیر زیر بروید:
   VM > Settings > Processors
3. گزینهٔ زیر را فعال کنید:
   Virtualize Intel VT-x/EPT or AMD-V/RVI
4. تنظیمات را ذخیره کنید و ماشین را روشن کنید.
5. اگر خطای بالا ظاهر شد، مراحل بعدی را انجام دهید.

مرحلهٔ ۲: خاموش کردن Memory Integrity

1. از منوی Start ویندوز، Core isolation را جست‌وجو و باز کنید.
2. گزینهٔ Memory integrity را روی Off بگذارید.
3. فعلاً سیستم را Restart نکنید؛ ابتدا مراحل بعدی را هم انجام دهید.

مرحلهٔ ۳: خاموش کردن Hypervisor ویندوز از طریق CMD

1. از منوی Start عبارت cmd را جست‌وجو کنید.
2. روی Command Prompt راست‌کلیک کنید و Run as administrator را بزنید.
3. دستور زیر را اجرا کنید:

bcdedit /set hypervisorlaunchtype off

4. برای بررسی نتیجه، دستور زیر را اجرا کنید:

bcdedit /enum {current}

5. در خروجی بررسی کنید که مقدار زیر وجود داشته باشد:

hypervisorlaunchtype    Off

مرحلهٔ ۴: بررسی وضعیت VBS

1. کلیدهای Win + R را فشار دهید.
2. عبارت زیر را وارد کنید و Enter بزنید:

msinfo32

3. در پنجرهٔ System Information، در  انتهای لیست، مقدار روبه‌روی عنوان زیر را بررسی کنید:

Virtualization-based security

اگر وضعیت Not enabled بود، به مرحلهٔ ۶ بروید.
اگر وضعیت Running بود، مرحلهٔ ۵ را انجام دهید.

مرحلهٔ ۵: غیرفعال کردن VBS و Credential Guard، اگر VBS هنوز Running است

الف) غیرفعال کردن VBS در Local Group Policy

1. کلیدهای Win + R را فشار دهید.
2. عبارت زیر را وارد کنید و Enter بزنید:

gpedit.msc

3. در Local Group Policy Editor به مسیر زیر بروید:

Computer Configuration
> Administrative Templates
> System
> Device Guard

4. گزینهٔ زیر را باز کنید:

Turn On Virtualization Based Security

5. آن را روی Disabled قرار دهید و Apply و سپس OK را بزنید.

نکته:
اگر تنظیمات رایانه توسط سازمان مدیریت می‌شود، Group Policy سازمان ممکن است این تغییر را برگرداند. در این حالت با مدیر IT هماهنگ کنید.

ب) اجرای دستورات رجیستری

در Command Prompt که با دسترسی Administrator باز شده است، دستورات زیر را یکی‌یکی اجرا کنید:

reg add "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v "LsaCfgFlags" /t REG_DWORD /d 0 /f

reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard" /v "LsaCfgFlags" /t REG_DWORD /d 0 /f

reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard" /v "EnableVirtualizationBasedSecurity" /t REG_DWORD /d 0 /f

مرحلهٔ ۶: Restart و بررسی مجدد

1. ویندوز را Restart کنید.
2. دوباره msinfo32 را باز کنید و مقدار Virtualization-based security را بررسی کنید.
3. وضعیت مورد انتظار برای این راهکار، غیرفعال بودن VBS است؛ معمولاً به شکل زیر نمایش داده می‌شود:

Virtualization-based security: Not enabled

4. در VMware، ماشین GNS3 VM را روشن کنید و بررسی کنید خطا برطرف شده باشد.
5. اگر GNS3 VM بالا آمد، بررسی کنید KVM در دسترس باشد. برای IOSvL2 و بعضی Applianceهای مشابه، در دسترس بودن KVM لازم است.

اگر مشکل هنوز باقی بود:

- متن کامل خطای جدید را یادداشت کنید.
- در msinfo32 وضعیت Virtualization-based security را دوباره بررسی کنید.
- مطمئن شوید پس از تغییر تنظیمات، ویندوز را Restart کرده‌اید.
- پشتیبانی پردازنده از مجازی‌سازی و فعال بودن Intel VT-x یا AMD-V در BIOS/UEFI را بررسی کنید.
- نسخهٔ VMware Workstation و مدل پردازنده را یادداشت کنید؛ Nested Virtualization به پشتیبانی پردازنده، تنظیمات Firmware و نسخهٔ VMware وابسته است.
- گزینهٔ Continue without virtualized Intel VT-x/EPT را برای دور زدن خطا انتخاب نکنید؛ ممکن است ماشین بالا بیاید اما KVM در GNS3 در دسترس نباشد.

بازگرداندن Hypervisor ویندوز:

برای فعال کردن دوبارهٔ Hypervisor ویندوز، در Command Prompt با دسترسی Administrator دستور زیر را اجرا کنید:

bcdedit /set hypervisorlaunchtype auto

سپس سیستم را Restart کنید. فعال کردن مجدد Hypervisor یا VBS ممکن است دوباره با Nested Virtualization در VMware تداخل داشته باشد.

منبع مایکروسافت:
https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure
