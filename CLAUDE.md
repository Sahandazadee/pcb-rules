# PCB Design Rules — Claude Code
# مرجع مرکزی تمام قوانین PCB برای همه پروژه ها

---

## PCB و 3D کیس

بعد از تکمیل هر پروژه سخت افزاری، بپرس:
"این پروژه آزمایشی است یا بریم مرحله PCB؟"

اگر آزمایشی — همان جا متوقف شو. PCB نساز.
اگر PCB — مراحل زیر را دنبال کن.
بعد از تایید PCB جداگانه بپرس:
"جعبه 3D هم می خوای؟"
هرگز PCB و 3D کیس را با هم فرض نکن.

مراحل PCB (فقط با تایید صریح):
1. سوالات مشخصات — ولتاژ، ابعاد، لایه، کارخانه
2. سه آرکیتکچر پیشنهاد — کاربر انتخاب می کند
3. انتخاب قطعات از LCSC — موجودی بالای 1000 تا
4. شماتیک در KiCad — بلوک به بلوک
5. بازرسی سه گانه — قبل از layout
   چک اول — درستی فنی
   چک دوم — انطباق با datasheet
   چک سوم — قابلیت ساخت DFM
6. PCB layout با قوانین JLCPCB:
   ضخامت 1.6mm، trace حداقل 0.127mm
   via حداقل 0.3mm، clearance 0.15mm
7. DRC + 3D render
8. خروجی Gerber + BOM + Pick and Place
9. برآورد هزینه در 10، 100، 1000 تا

مراحل 3D کیس (فقط با تایید صریح جداگانه):
1. طراحی در OpenSCAD
2. Wall thickness 1.8mm
3. Tolerance کانکتورها 0.3mm
4. خروجی دو STL — بدنه و درب

---

## قانون همزمان بودن سه تصویر PCB (STRICTLY ENFORCED)

بعد از هر تغییر در PCB layout، هر سه تصویر
باید همزمان در یک commit آپدیت شوند:
- لایه بالا — pcb_routed.png
- لایه پایین — pcb_routed_bottom.png
- رندر سه بعدی — pcb_3d_iso.png

هرگز یک یا دو تا را بدون سومی push نکن.

---

## استاندارد README پروژه PCB

ترتیب ثابت بخش های README:
۱ — آرکیتکچر
۲ — کیس سه بعدی
۳ — شماتیک
۴ — PCB Layout (top، bottom، 3D render)
۵ — منطق مدار و نحوه عملکرد
۶ — نمایشگر LCD/OLED
۷ — ساختار پروژه
۸ — وضعیت پروژه

هنگام اضافه کردن محتوا — در جای درست خود اضافه کن.
هرگز بخش موجود را جابجا یا حذف نکن.

---

## قانون log انتخاب قطعات

در هر پروژه PCB، فایل decisions.md داشته باش:
- نام قطعه، شماره LCSC، دلیل انتخاب، تعداد
- هر تصمیم مهم با تاریخ و دلیل
- بخش های ثابت: Requirements، Key Decisions،
  Component Selection، Schematic Status، PCB Status

---

## قانون تصاویر PCB

استایل TOP/BOTTOM:
بکگراند مشکی، مس قرمز RGB(220,30,30)، silkscreen زرد

بعد از هر رندر با Read تصویر را بخوان و بررسی کن:
- همه اجزا دیده می شوند؟ بریدگی از لبه؟
- رنگ و وضوح درست است؟

---

## قانون GND Pour

همیشه GND copper pour اضافه کن:
F.Cu+B.Cu، clearance 0.5mm
keepout زیر آنتن RF روی هر دو لایه

---

## قوانین کیفیت Trace

- بدون trace تکراری
- بدون مارپیچ — trace همیشه مستقیم ترین مسیر
- بدون اتصال کوتاه بصری

---

## Gerber Final Check

قبل از ارسال به JLCPCB:
unconnected=0، 14 فایل fresh
CPL.csv بعد از هر جابجایی regenerate
zip با disk match باشد

---

## قوانین KiCad Schematic Style

box style — dash_dot_dot، RGB 147/10/102
سلسله مراتب نامگذاری، قرارگیری power symbols
net labels، چیدمان ستونی

---

## 3D کیس

زیبایی: سادگی، radius لبه 2-3mm، کمپکت
کانکتور فقط پشت، wall 1.8mm، رنگ یکپارچه
بکگراند تصاویر: روشن (ivory/cream)
جا پیچ فقط از نمای پشت

قانون README کیس بعد از طراحی:
- تصویر render کیس
- ابعاد هر تکه (mm)
- تنظیمات print — ماده، لایه، دیواره، infill
- orientation هر تکه
- مراحل مونتاژ

قانون مرجع طراحی کیس:
قبل از طراحی کیس جدید، همه تصاویر موجود را بخوان.
هرگز از صفر طراحی نکن بدون دیدن مرجع موجود.

---

## Phil's Lab PCB Rules Reference

قوانین شماتیک S1-S67 و PCB Layout P1-P81
از ویدیوهای Phil's Lab #165 و #166 (KiCad 9):
- schematic-rules.html — S1-S67 انگلیسی
- pcb-layout-rules.html — P1-P81 انگلیسی
- interactive-guide.html — راهنمای تعاملی فارسی
