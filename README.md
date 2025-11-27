# Sing-box Marzban Template


## نصب Clash Template

```bash
sudo mkdir -p /var/lib/marzban/templates/clash/

sudo wget -N -P /var/lib/marzban/templates/clash/ \
https://raw.githubusercontent.com/fernovic/marzban-templates/main/default.yml
## تنظیمات  مرزبان

CUSTOM_TEMPLATES_DIRECTORY="/var/lib/marzban/templates/"
SINGBOX_SUBSCRIPTION_TEMPLATE="singbox/default.json"

بعد از تغییرات:
marzban restart
