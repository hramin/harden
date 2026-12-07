# امن‌سازی و آماده‌سازی سرورهای لینوکس (`preparing-ansible`)

[English](README.md)

پلی‌بوک سبک و Idempotent انسیبل برای امن‌سازی و آماده‌سازی سرورهای **Ubuntu 22.04 / 24.04 / 26.04 LTS** و **Rocky / Oracle Linux 8 و 9** بدون ایجاد اختلال در شبکه‌های Docker و Kubernetes.

---

## ۱. تنظیمات پیش‌فرض و پیش‌نیازهای سرور مقصد

- **پیکربندی آماده به اجرا (پیش‌فرض):** `target_os: ubuntu_22.04`، `workload_profile: docker`، `remote_user: irisa`، `become: true`.
- **پیش‌نیاز سرور مقصد:** کاربر `irisa` باید پیشاپیش با دسترسی `sudo` روی سرور مقصد ساخته شده باشد (در مرحله Preflight پیش از اعمال تنظیمات SSH بررسی و در صورت نبود کاربر اجرا متوقف می‌شود).
- **سیاست SSH:** تنظیم `PermitRootLogin no`، `AllowUsers irisa`، `AllowGroups irisa root`، `MaxSessions 10` و تقدم دستورات سخت‌سازی بر فایل‌های `cloud-init`. هیچ کلید یا رمز عبوری در مخزن ذخیره نمی‌شود.

---

## ۲. تغییر سیستم‌عامل، پروفایل کاری و احراز هویت فقط با کلید SSH

مقادیر زیر را در `inventories/group_vars/all/preparing.yaml` (یا برای هر هاست/گروه در `inventories/host.yaml`) تنظیم کنید:

- **`target_os`** (تطابق خانواده سیستم‌عامل در Preflight بررسی می‌شود):
  `ubuntu_22.04` *(پیش‌فرض)* | `ubuntu_24.04` | `ubuntu_26.04` | `rocky_8` | `rocky_9` | `oracle_8` | `oracle_9` | `auto`
- **`workload_profile`**:
  - `docker` *(پیش‌فرض)*: بارگذاری `overlay`/`br_netfilter`، تنظیم `ip_forward=1`، `rp_filter=2`، `inotify`/`vm.max_map_count`، افزایش `nofile`/`nproc`، مدیریت غیرمخرب `DOCKER-USER` و ادغام اختیاری `/etc/docker/daemon.json` (`docker_configure_daemon: true`).
  - `kubernetes`: پیش‌نیازهای Kubespray (`overlay`، `br_netfilter`، تنظیمات bridge، `swapoff`)، محدودسازی پورت‌های داخلی کلاستر به CIDRها و کنترل NodePort.
  - `base`: سرور عمومی سخت‌سازی‌شده (`ip_forward=0`، `rp_filter=1`، `/proc` با `hidepid=2` و `/tmp` با `noexec`).
- **`ssh_key_only_auth`**:
  - مقدار پیش‌فرض `false` ورود با رمز عبور را برای کاربر `irisa` حفظ می‌کند تا در اولین اجرا دسترسی قطع نشود.
  - پس از اطمینان از کارکرد کلید SSH برای `irisa`، مقدار آن را به `true` تغییر دهید (Preflight وجود فایل غیرخالی `~irisa/.ssh/authorized_keys` را پیش از اعمال `PasswordAuthentication no` و `KbdInteractiveAuthentication no` بررسی می‌کند).

---

## ۳. Inventory، پورت‌های مجاز و IP/CIDRهای مورد اعتماد

برای اجرای تکی هاست `docker-01` را در `inventories/host.yaml` ویرایش کنید، یا بخش نمونه گروهی (`docker_hosts` / `k8s_cluster`) را از حالت کامنت خارج کنید.

تنظیم استثناهای فایروال در `inventories/group_vars/all/preparing.yaml` (پورت SSH و `lo` همیشه حفظ می‌شوند و زنجیره‌های `nat`، `FORWARD`، `DOCKER*`، `KUBE-*` و `CNI-*` هرگز پاک نمی‌شوند):

```yaml
iptables:
  trusted_ips: ["192.0.2.50"]
  trusted_cidrs: ["10.0.0.0/24"]
  allowed_ports:
    - 80
    - "8000:8010/tcp"                                    # رنج‌ها را حتماً در گیومه بگذارید
    - { port: 8080, proto: tcp, source: "10.0.0.0/24" }  # محدودسازی پورت به مبدا مشخص

# فقط در پروفایل kubernetes:
k8s_nodeport_enabled: true
k8s_nodeport_range: "30000:32767"
k8s_nodeport_ports: []                                   # پورت‌ها یا زیررنج‌های سفارشی
```

---

## ۴. اجرای ایزوله روی سیستم اپراتور با Docker

بدون نیاز به نصب Ansible روی سیستم مبدا، از داخل پوشه `preparing-ansible/` یک کانتینر ایزوله اجرا کنید:

**اجرای کانتینر کنترل‌نود** (انتخاب بین مانت فقط‌خواندنی کلید SSH *یا* فوروارد `ssh-agent`):

```bash
# روش الف: مانت فقط‌خواندنی کلیدهای SSH سیستم اپراتور (بدون ذخیره کلید در مخزن)
docker run --rm -it \
  -v "$(pwd)":/work -w /work \
  -v "$HOME/.ssh":/root/.ssh:ro \
  python:3.12-slim bash

# روش ب: فوروارد ssh-agent محلی به‌جای مانت فایل‌های کلید
docker run --rm -it \
  -v "$(pwd)":/work -w /work \
  -v "$SSH_AUTH_SOCK":/ssh-agent -e SSH_AUTH_SOCK=/ssh-agent \
  python:3.12-slim bash
```

**نصب پیش‌نیازهای حداقلی داخل کانتینر:**

```bash
apt-get update && apt-get install -y --no-install-recommends openssh-client sshpass \
  && pip install --no-cache-dir ansible-core \
  && ansible-galaxy collection install ansible.posix community.general
```

**اجرای بررسی و پلی‌بوک:**

```bash
# بررسی سینتکس
ansible-playbook -i inventories/host.yaml --syntax-check preparing.yaml

# اجرای آزمایشی (Dry-run) همراه با نمایش تغییرات
ansible-playbook -i inventories/host.yaml --check --diff preparing.yaml

# اجرا با کلید SSH یا ssh-agent
ansible-playbook -i inventories/host.yaml preparing.yaml

# اجرای اولیه با رمز عبور کاربر irisa و sudo (زمانی که ssh_key_only_auth: false است)
ansible-playbook -i inventories/host.yaml -k -K preparing.yaml
```
