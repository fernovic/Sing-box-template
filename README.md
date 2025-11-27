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
یا
```bash
sudo sed -i '/CUSTOM_TEMPLATES_DIRECTORY/d' /opt/marzban/.env
sudo sed -i '/SINGBOX_SUBSCRIPTION_TEMPLATE/d' /opt/marzban/.env

echo 'CUSTOM_TEMPLATES_DIRECTORY="/var/lib/marzban/templates/"' | sudo tee -a /opt/marzban/.env
echo 'SINGBOX_SUBSCRIPTION_TEMPLATE="singbox/default.json"' | sudo tee -a /opt/marzban/.env

```

سپس Marzban را ریستارت کنید:
```
marzban restart
```
