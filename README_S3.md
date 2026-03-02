# 🛡️ ESPectre - Система Охорони з Telegram

## 📋 Що це?

Безконтактна система детекції руху на основі WiFi сигналів (CSI - Channel State Information). Без камер, без PIR датчиків - тільки аналіз WiFi сигналів!

**Як це працює:**

- ESP32-S3 постійно аналізує WiFi сигнали в приміщенні
- Коли людина рухається, вона змінює WiFi сигнал
- ESPectre виявляє ці зміни з точністю >95%
- Миттєво відправляє сповіщення в Telegram

---

## 🔧 Що потрібно

### Обладнання

- ✅ **ESP32-S3 N16R8** (ваша плата - ідеально підходить!)
- ✅ USB Type-C кабель
- ✅ Джерело живлення 5V (USB адаптер)

### Програмне забезпечення

- ✅ Docker Desktop (вже встановлено)
- ✅ esptool (вже встановлено)
- ✅ Telegram бот

---

## 🤖 Крок 1: Створення Telegram бота

### 1.1 Створити бота

1. Відкрийте Telegram і знайдіть **@BotFather**
2. Відправте команду `/newbot`
3. Введіть назву бота: `ESPectre Security Bot`
4. Введіть username: `espectre_security_bot` (або інший доступний)
5. **ЗБЕРІГІТЬ TOKEN** - щось на кшталт: `5035254331:AAEWRwD42pe6pLK4_cGt7TYHwEjoXYJ12VU`

### 1.2 Отримати Chat ID

**Для особистих повідомлень:**

1. Знайдіть бота **@userinfobot** в Telegram
2. Натисніть `/start`
3. Бот покаже ваш Chat ID (наприклад: `123456789`)

**Для групових повідомлень:**

1. Створіть групу в Telegram
2. Додайте свого бота в групу (зробіть адміном)
3. Знайдіть **@myidbot** в Telegram
4. Додайте його в групу
5. Відправте команду `/getgroupid`
6. Бот покаже Group Chat ID (наприклад: `-372699089`)

---

## 📁 Крок 2: Підготовка файлів

```bash
# Створіть каталог проекту
cd ~/Downloads
mkdir espectre-security
cd espectre-security

# Створіть файл конфігурації
nano espectre-security.yaml
```

Скопіюйте конфігурацію з артефакту **"ESPectre Security System with Telegram"** і:

**ВАЖЛИВО! Замініть в substitutions:**

```yaml
telegram_bot_token: "ВАШ_TOKEN_ВІД_BOTFATHER"
telegram_chat_id: "ВАШ_CHAT_ID"
```

**Створіть secrets.yaml:**

```bash
nano secrets.yaml
```

Вставте наступний вміст і замініть на свої дані:

```yaml
wifi_ssid: "НазваВашоїWiFi"
wifi_password: "ПарольВашоїWiFi"
api_encryption_key: "base64_key_here=="
ota_password: "ваш_пароль_для_ota"
```

**Згенеруйте api_encryption_key:**

```bash
# Згенерувати випадковий ключ
openssl rand -base64 32
```

Скопіюйте результат і замініть `base64_key_here==` в secrets.yaml

---

## 🔨 Крок 3: Компіляція прошивки

```bash
cd ~/Downloads/espectre-security

# Компіляція через Docker
docker run --rm -v "${PWD}":/config -it esphome/esphome compile espectre-security.yaml
```

**Очікуваний результат:** `[SUCCESS] Took XXX seconds`

---

## 📲 Крок 4: Завантаження на ESP32

### 4.1 Підключити плату

- Підключіть ESP32-S3 через USB Type-C
- Перевірте порт: `ls /dev/cu.*` (наприклад: `/dev/cu.usbmodem...`)

### 4.2 Завантажити прошивку

```bash
# Знайти порт
PORT=$(ls /dev/cu.usbmodem* | head -n 1)
echo "Використовується порт: $PORT"

# Очистити flash - only if  frameworktype was chenged, e.g. framework: type: esp-idf from arduino
python3 -m esptool --chip esp32s3 --port $PORT erase_flash

# Завантажити прошивку
python3 -m esptool --chip esp32s3 --port $PORT --baud 460800   write_flash -z 0x0 .esphome/build/espectre-telegram-final/.pioenvs/espectre-telegram-final/firmware.factory.bin

python3 -m esptool --chip esp32s3 --port $PORT --baud 460800   write_flash -z 0x0 .esphome/build/test-minimal/.pioenvs/test-minimal/firmware.factory.bin
```

---

## 🌐 Крок 5: Налаштування WiFi

### Варіант A: Через Captive Portal (рекомендовано)

1. Після завантаження відключіть USB та підключіть знову
2. Зачекайте 15-20 секунд
3. Знайдіть WiFi мережу **"ESPectre Security Setup"**
4. Пароль: `espectre123`
5. Підключіться - відкриється сторінка налаштування
6. Або вручну перейдіть на `http://192.168.4.1`
7. Введіть дані вашої WiFi
8. Натисніть "Save"

### Варіант B: Через secrets.yaml (якщо вже ввели)

Якщо ви правильно налаштували `secrets.yaml`, плата автоматично підключиться до WiFi після перезавантаження.

---

## ✅ Крок 6: Перевірка роботи

### 6.1 Перевірка підключення

```bash
# Дивитись логи
python3 -m serial.tools.miniterm $PORT 115200
Exit CTRL+]
OR
brew install esphome
esphome logs test-minimal.yml
```

**Має з'явитись:**

```
[INFO] WiFi Connected!
[INFO] IP Address: 192.168.X.XXX
[INFO] ESPectre initialized
[INFO] Motion detection started
```

### 6.2 Тест Telegram

1. Відкрийте ESPHome Web (якщо є Home Assistant)
2. Або через `curl`:

```bash
# Замініть IP_АДРЕСУ на IP вашої плати
curl -X POST http://IP_АДРЕСА/button/test_telegram_alert
```

3. **Має прийти тестове повідомлення в Telegram!** ✅

### 6.3 Тест детекції руху

1. Помахайте рукою перед платою
2. **Має прийти сповіщення про рух!** 🚨
3. Перевірте що світлодіод на платі блимає при детекції

---

## 🎛️ Налаштування чутливості

### Якщо багато помилкових спрацювань:

В `espectre-security.yaml` змініть:

```yaml
espectre:
  segmentation_threshold: 0.20 # Вище = менш чутливий (0.10-0.30)

motion_sensor:
  filters:
    - delayed_off: 10s # Збільшити затримку
```

### Якщо не виявляє рух:

```yaml
espectre:
  segmentation_threshold: 0.10 # Нижче = більш чутливий
```

Після змін перекомпілюйте та завантажте знову.

---

## 📱 Використання

### Керування через Telegram

Якщо додасте Home Assistant, можете керувати через нього. Без HA:

**Увімкнути/Вимкнути сповіщення:**

```bash
# Вимкнути
curl -X POST http://IP_АДРЕСА/switch/security_notifications/turn_off

# Увімкнути
curl -X POST http://IP_АДРЕСА/switch/security_notifications/turn_on
```

### Що приходить в Telegram:

```
🚨 СПОВІЩЕННЯ СИСТЕМИ ОХОРОНИ

📍 Локація: ESPectre Security
⏰ Час: 14:25:30

🏃 Виявлено рух у зоні спостереження!

Інтенсивність: 75%
```

---

## 🔄 OTA Оновлення (без USB)

Після першого налаштування можна оновлювати через WiFi:

```bash
docker run --rm -v "${PWD}":/config -it esphome/esphome run espectre-security.yaml
```

Виберіть "OTA" замість USB.

---

## 🚨 Розміщення в будинку

### Оптимальне розміщення:

✅ **ДОБРЕ:**

- 3-8 метрів від WiFi роутера
- В центрі кімнати на висоті 1.5-2м
- Відкритий простір без перешкод
- Зона покриття: ~50 м²

❌ **ПОГАНО:**

- Дуже близько до роутера (<2м)
- Дуже далеко (>10м)
- За металевими перегородками
- В закритих шафах

### Багато кімнат:

Для великого будинку встановіть декілька плат:

- 1 плата на 40-50 м²
- Кожна має унікальну назву в конфігу
- Всі відправляють повідомлення в одну групу Telegram

---

## 🔧 Налагодження

### Не приходять повідомлення:

1. **Перевірте токен бота:**

   ```bash
   curl "https://api.telegram.org/bot<TOKEN>/getMe"
   ```

   Має повернути інформацію про бота

2. **Перевірте Chat ID:**
   - Відправте `/start` боту
   - Перевірте що бот може вам писати

3. **Перевірте WiFi:**
   - ESP32 має бути в тій же мережі
   - Перевірте що є інтернет

### Постійні помилкові спрацювання:

1. Збільште `segmentation_threshold` до 0.25-0.30
2. Збільште `delayed_off` до 15-30 секунд
3. Перемістіть плату далі від роутера

### Не виявляє рух:

1. Зменште `segmentation_threshold` до 0.08-0.12
2. Перевірте що роутер працює на 2.4GHz
3. Перемістіть плату ближче до зони руху

---

## 📊 Моніторинг

### Веб-інтерфейс (якщо є Home Assistant):

```
http://IP_АДРЕСА
```

Показує:

- Поточний стан детекції
- Інтенсивність руху
- WiFi сигнал
- Час роботи

### Логи в реальному часі:

```bash
docker run --rm -v "${PWD}":/config -it esphome/esphome logs espectre-security.yaml
```

---

## 💡 Додаткові можливості

### Інтеграція з Home Assistant:

Якщо у вас є Home Assistant, плата автоматично з'явиться там після підключення до WiFi!

### Розклад сповіщень:

В Home Assistant можна налаштувати:

- Відправляти тільки вночі (22:00-07:00)
- Вимикати коли ви вдома
- Інтеграція з системою сигналізації

### Запис фото/відео:

Додайте ESP32-CAM для фото при русі:

```yaml
# В automation Home Assistant
- trigger:
    - platform: state
      entity_id: binary_sensor.espectre_security_motion_detected
      to: "on"
  action:
    - service: camera.snapshot
      target:
        entity_id: camera.esp32cam
```

---

## 🔒 Безпека

### Рекомендації:

1. **Змініть паролі:**
   - `ota_password` в secrets.yaml
   - Пароль WiFi AP (`espectre123`)

2. **Firewall:**
   - Обмежте доступ до порту 6053 (API)
   - Дозвольте тільки з локальної мережі

3. **Telegram:**
   - Не публікуйте токен бота
   - Використовуйте приватні групи

---

## 📞 Підтримка

**GitHub Issues:** https://github.com/francescopace/espectre/issues
**Документація:** https://github.com/francescopace/espectre

**Ваша конфігурація готова!** 🎉

Успіхів з системою охорони! 🛡️
