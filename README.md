# Sing-box Marzban Template

تمپلیت آماده‌ی **Sing-box** برای استفاده در پنل **Marzban**  
مخصوص سابسکریپشن Sing-box 

## نصب Sing-box Template روی سرور

```bash
sudo mkdir -p /var/lib/marzban/templates/singbox/
```
```
sudo wget -N -P /var/lib/marzban/templates/singbox/ \
https://raw.githubusercontent.com/fernovic/Sing-box-template/main/singbox/default.json
```

## تنظیمات .env در Marzban
فایل .env مرزبان (مثلاً /opt/marzban/.env) را ویرایش کنید و این خطوط را اضافه/اصلاح کنید:

```bash
CUSTOM_TEMPLATES_DIRECTORY="/var/lib/marzban/templates/"
```
```
SINGBOX_SUBSCRIPTION_TEMPLATE="singbox/default.json"
```


سپس Marzban را ریستارت کنید:
```
marzban restart
```
