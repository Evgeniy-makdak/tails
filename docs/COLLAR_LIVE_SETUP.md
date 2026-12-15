# Живые координаты ошейника → Taily (гайд с нуля)

Цель: ошейник TK919 шлёт точку каждые **15 сек** → VPS (TCP) → Render → карта в приложении **live**.

Если вы никогда не поднимали VPS и Docker — идите строго по разделам **A → F**.

---

## Картина целиком (зачем VPS)

```
Ошейник TK919
   │  SMS adminip123456 ВАШ_IP 5001
   ▼
VPS (белый IP) + Docker
   слушает TCP :5001 / :5093
   │  HTTPS POST
   ▼
Render https://tailio-chat.onrender.com
   хранит last_location (+ чат, треки)
   │  GET /api/collars/<ID>/location
   ▼
Приложение Taily (GitHub Pages)
   карта, LOCATION_MODE=api
```

| Часть | Роль |
| --- | --- |
| Render | Уже есть: чат, история, API точки для приложения |
| VPS | Нужен новый: принимает «язык» ошейника (TCP). Render этого не умеет |
| Ваш телефон | Только пульт: шлёт SMS на номер SIM **в ошейнике** |

Пока VPS нет — live с ошейника в приложении **не появится**.

---

## A. Что купить / создать (VPS)

### A1. Хостинг (в этом проекте — Timeweb)
Панель входа: **https://hosting.timeweb.ru/**  
Создание облачного сервера: **https://timeweb.cloud/docs/cloud-servers/manage-servers/create-server**  
VPS Ubuntu: **https://timeweb.cloud/services/vps-ubuntu**

Нужен сервер с **публичным IPv4** (белый IP). Печатная шпаргалка: [TK919_SIM_SMS_шпаргалка_СПБ.pdf](./TK919_SIM_SMS_шпаргалка_СПБ.pdf).

Минимум на старте:
- 1 vCPU, 1 GB RAM (лучше 2 GB)
- 10–20 GB SSD
- ОС: **Ubuntu 22.04** или **24.04**
- Регион: ближе к вам (Москва / СПб / Европа — не критично)

### A2. Создайте сервер в панели
1. Зарегистрируйтесь / войдите.
2. «Создать VPS / Cloud Server».
3. Образ: **Ubuntu 22.04**.
4. Дождитесь статуса **Running**.
5. Найдите в карточке сервера:
   - **Public IPv4** → это и есть `ВАШ_IP`
   - логин (обычно `root`)
   - пароль или SSH-ключ

Запишите:
```text
ВАШ_IP = __. __. __. __
```

### A3. Откройте порты в фаерволе панели
В разделе Firewall / Security Groups разрешите входящие:

| Порт | Зачем |
| --- | --- |
| **22/tcp** | SSH (вход на сервер) |
| **5001/tcp** | ошейник (основной) |
| **5093/tcp** | ошейник (запасной) |
| **8787/tcp** | опционально, проверка API на VPS |

Без 5001 ошейник до Docker не достучится.

---

## B. Первый вход на VPS (SSH)

### С Mac
Откройте **Терминал** и выполните (подставьте IP):

```bash
ssh root@ВАШ_IP
```

При первом входе спросите `Are you sure...` → введите `yes`.  
Потом пароль из панели (символы при вводе не отображаются — это нормально).

Если вход по SSH-ключу — пароль не спросят.

Когда увидите приглашение вроде `root@...:~#` — вы на сервере.

---

## C. Установка Docker на Ubuntu (один раз)

Скопируйте **целиком** и вставьте в SSH-сессию:

```bash
apt-get update -y
apt-get install -y ca-certificates curl git
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" > /etc/apt/sources.list.d/docker.list
apt-get update -y
apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
docker --version
docker compose version
```

Ожидаете строки с версиями Docker / Compose без ошибок.

Что это значит простыми словами: Docker — «коробка», в которой уже собран наш сервер + TCP-приёмник ошейника. Вам не нужно руками ставить Node и настраивать порты внутри приложения.

---

## D. Развернуть шлюз из репозитория Taily

На том же VPS (всё ещё в SSH):

```bash
cd /root
git clone https://github.com/Evgeniy-makdak/tails.git
cd tails

export TAILIO_JWT_SECRET="$(openssl rand -hex 32)"
export COLLAR_FORWARD_BASE="https://tailio-chat.onrender.com"

docker compose -f docker-compose.collar.yml up -d --build
```

Первый запуск может занять несколько минут (скачивает образ, собирает).

### D1. Проверка, что контейнер жив

```bash
docker compose -f docker-compose.collar.yml ps
docker compose -f docker-compose.collar.yml logs --tail=80 taily
```

В логах ищите:

```text
[collar-tcp] listening 0.0.0.0:5001
[collar-tcp] listening 0.0.0.0:5093
```

Если контейнер `Exit` / `Restarting` — пришлите вывод `logs`, разберём.

### D2. Ещё раз убедитесь в IP

```bash
curl -4 ifconfig.me; echo
```

Это и есть `ВАШ_IP` для SMS.

---

## E. SMS с телефона → SIM в ошейнике

Пароль по умолчанию: **`123456`** (если не меняли).  
Каждая строка = **отдельное SMS**. Ждите ответ OK, потом следующую.

Подставьте:
- свой номер вместо `+79XXXXXXXXX`
- IP VPS вместо `ВАШ_IP`
- APN своего оператора

### Порядок (СПб, 15 сек)

```text
apn123456 internet.mts.ru
admin123456 +79XXXXXXXXX
timezone123456 +3
upload123456 15
adminip123456 ВАШ_IP 5001
check123456
```

### APN по операторам
| Оператор | SMS |
| --- | --- |
| МТС | `apn123456 internet.mts.ru` |
| МегаФон | `apn123456 internet` |
| Билайн | `apn123456 internet.beeline.ru` |
| Tele2 | `apn123456 internet.tele2.ru` |

### Если на 5001 тишина в логах Docker
```text
adminip123456 ВАШ_IP 5093
```

### Вернуть заводской Winnes
```text
adminip123456 47.112.97.221 30039
```

### Что смотреть в логах после adminip
Снова на VPS:

```bash
docker compose -f docker-compose.collar.yml logs -f taily
```

При успехе появятся строки вроде `connect ...`, `gps103 ...` / `watch ...`, `forward 201`.

Ошейник лучше вынести к окну / на улицу (GPS).

---

## F. Приложение Taily

1. На наклейке корпуса найдите **ID / IMEI** ошейника.
2. В приложении у питомца в поле ошейника / `collarId` укажите **этот же ID** (как в TCP).
3. PWA уже собирается с `LOCATION_MODE=api` и читает:

   `https://tailio-chat.onrender.com/api/collars/<COLLAR_ID>/location`

4. Карта обновляет точку примерно раз в **5 сек** (ошейник шлёт раз в **15 сек**).

### Проверка без приложения
В браузере или терминале (подставьте ID):

```bash
curl -sS "https://tailio-chat.onrender.com/api/collars/ВАШ_ID/location"
```

- Есть `latitude` / `longitude` → серверная цепочка ок, смотрите карту.
- `404` → ошейник ещё не доставил точку (APN, сеть, IP, порт, неверный ID).

---

## G. Чеклист «готово»

- [ ] VPS Ubuntu создан, известен `ВАШ_IP`
- [ ] В фаерволе открыты 22, 5001, 5093
- [ ] SSH вход работает
- [ ] Docker установлен
- [ ] `docker compose ... up -d --build` выполнен
- [ ] В логах `listening 0.0.0.0:5001`
- [ ] SMS: APN → admin → timezone +3 → upload 15 → adminip ВАШ_IP 5001 → check
- [ ] В логах видны входящие точки / forward 201
- [ ] `curl .../location` отдаёт координаты
- [ ] В приложении верный `collarId`
- [ ] На карте маркер двигается

Печатная шпаргалка SMS: [TK919_SIM_SMS_шпаргалка_СПБ.pdf](./TK919_SIM_SMS_шпаргалка_СПБ.pdf).

---

## H. Частые проблемы

| Симптом | Что проверить |
| --- | --- |
| SSH не пускает | IP, пароль, порт 22 в фаерволе |
| Docker: command not found | не доустановили пакеты из раздела C |
| Нет `listening :5001` | `docker compose ... logs`, контейнер упал |
| SMS OK, но в логах пусто | неверный IP, закрыт 5001, ошейник без LTE/APN |
| `forward 401` | на Render задан `COLLAR_INGEST_SECRET` — пропишите тот же в env compose |
| `location` 404 | не совпал ID корпуса с тем, что шлёт трекер; точка ещё не пришла |
| Карта пустая | в профиле другой `collarId`; hard refresh PWA |

---

## I. Что делать прямо сейчас (порядок на сегодня)

1. Купить/создать VPS Ubuntu → записать `ВАШ_IP`.  
2. Открыть порты 22 / 5001 / 5093.  
3. SSH → установить Docker (блок C).  
4. `git clone` + `docker compose ... up -d --build` (блок D).  
5. Дождаться `listening :5001`.  
6. Отправить SMS (блок E), подставив `ВАШ_IP`.  
7. Проверить `curl .../location` и карту в приложении.

Если на каком-то шаге застрянете — пришлите номер шага + текст ошибки / скрин панели VPS (без паролей).
