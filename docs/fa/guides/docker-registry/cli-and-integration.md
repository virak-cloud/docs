# اتصال با Docker CLI و زیرساخت ویراک کلاد

در این راهنما مراحل اتصال به رجیستری خصوصی با **Docker CLI**، ارسال و دریافت ایمیج و استفاده از ایمیج‌های خصوصی در **سرورهای ابری** ویراک کلاد را می‌خوانید.

## پیش‌نیازها و دریافت اطلاعات دسترسی

پیش از شروع، موارد زیر را آماده کنید:

- یک رجیستری فعال در دیتاسنتر موردنظر (اگر هنوز رجیستری نساخته‌اید، ابتدا [ساخت رجیستری](./create.md) را دنبال کنید)
- نصب بودن Docker روی سیستم محلی یا محیط CI/CD
- اطلاعات اتصال از تب **جزئیات** در [صفحه جزئیات رجیستری](./details.md): **آدرس رجیستری (Host)**، **نام پروژه**، **نام کاربری** و **رمز عبور**

<DarkModeImage
  dark-src="/images/guides/fa/dark/docker-registry/registry-credentials-quickstart.webp"
  light-src="/images/guides/fa/light/docker-registry/registry-credentials-quickstart.webp"
  alt="اطلاعات دسترسی به رجیستری و راهنمای سریع دستورات داکر"
/>

## کار با Docker CLI

در تب **جزئیات**، کارت **راهنمای سریع دستورات داکر (Quickstart)** این چهار دستور را با مقادیر رجیستری شما آماده کرده است.

### ۱. ورود به رجیستری

برای احراز هویت می‌توانید از دستور Quickstart استفاده کنید:

```bash
docker login <registry_host> -u <username> -p <password>
```

برای اینکه رمز عبور در تاریخچه دستورات ترمینال یا لاگ‌های CI/CD ثبت نشود، بهتر است آن را با `--password-stdin` ارسال کنید:

```bash
echo "<password>" | docker login <registry_host> -u <username> --password-stdin
```

پس از نمایش پیام `Login Succeeded`، نشست شما آماده ارسال و دریافت ایمیج است.

### ۲. تگ‌گذاری یا ساخت ایمیج

آدرس ایمیج‌ها برای ارسال به رجیستری ویراک‌کلود باید به این صورت باشد:

```text
<registry_host>/<project_name>/<repository>:<tag>
```

اگر ایمیج از قبل روی سیستم شما وجود دارد، آن را تگ بزنید:

```bash
docker tag my-image:latest <registry_host>/<project_name>/my-image:latest
```

یا هنگام ساخت ایمیج، آدرس کامل را در دستور `docker build` وارد کنید:

```bash
docker build -t <registry_host>/<project_name>/my-image:v1.0.0 .
```

::: info نکته
نام تگ می‌تواند بین ۱ تا ۱۲۸ کاراکتر باشد، با حرف انگلیسی، عدد یا `_` شروع شود و شامل حروف انگلیسی، اعداد، `_`، `.` و `-` باشد.
:::

### ۳. ارسال ایمیج (`docker push`)

```bash
docker push <registry_host>/<project_name>/my-image:latest
```

اگر مخزن `my-image` هنوز وجود نداشته باشد، با اولین `docker push` به‌صورت خودکار در تب **مخازن** ساخته می‌شود.

### ۴. دریافت ایمیج (`docker pull`)

برای دریافت ایمیج با نام تگ:

```bash
docker pull <registry_host>/<project_name>/my-image:latest
```

برای دریافت دقیق یک نسخه بر اساس `Digest` تغییرناپذیر (قابل کپی از جزئیات Artifact در [جزئیات و مدیریت](./details.md)):

```bash
docker pull <registry_host>/<project_name>/my-image@sha256:<digest>
```

## استفاده در سرورهای ابری ویراک کلاد

### ۱. اتصال به سرور و نصب Docker

از صفحه [جزئیات سرور ابری](/fa/guides/instances/details) آدرس `IPv4` سرور را بردارید و با نام کاربری و رمز عبور یا کلید SSH به سرور وصل شوید:

```bash
ssh <server_user>@<server_ipv4>
```

اگر داکر روی سرور (اوبونتو / دبیان) نصب نیست، آن را نصب و فعال کنید:

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
```

### ۲. ورود به رجیستری و اجرای کانتینر

```bash
echo "<password>" | docker login <registry_host> -u <username> --password-stdin
docker pull <registry_host>/<project_name>/my-image:latest
docker run -d --name my-app --restart unless-stopped -p 80:8080 <registry_host>/<project_name>/my-image:latest
```

### ۳. نصب خودکار داکر هنگام ساخت سرور (`cloud-init`)

هنگام [ساخت سرور ابری](/fa/guides/instances/create/) می‌توانید با فعال کردن **اسکریپت اولیه** (`cloud-init`) نصب Docker را از همان ابتدا خودکار کنید:

```yaml
#cloud-config
package_update: true
packages:
  - docker.io
runcmd:
  - systemctl enable --now docker
```

::: tip نکته امنیتی
رمز عبور رجیستری را به‌صورت متن ساده داخل اسکریپت `cloud-init` قرار ندهید، زیرا ممکن است در متادیتای سرور یا لاگ‌ها باقی بماند. ورود به رجیستری را پس از بوت شدن سرور از طریق SSH یا ابزارهای CI/CD انجام دهید.
:::
