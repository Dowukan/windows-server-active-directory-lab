# 🏰 Windows Server Active Directory Laboratuvarı

Bu proje, kurumsal bir IT ortamını simüle eden kapsamlı bir uygulama laboratuvarıdır. Microsoft Windows Server kullanılarak Active Directory Domain Services (AD DS), DNS, dosya paylaşımı, güvenlik grupları, Group Policy ve domaine dahil edilmiş istemci bilgisayar yapılandırılmıştır.

---

## 📌 Proje Özeti

Bu laboratuvar ortamında aşağıdaki bileşenler kurulmuş ve test edilmiştir:

* Active Directory Domain Services (AD DS)
* DNS yapılandırması
* Organizational Units (OU)
* Domain kullanıcıları ve güvenlik grupları
* NTFS ve Share izinleri
* Windows 10 Pro istemcinin domaine dahil edilmesi
* Group Policy Objects (GPO)

---

## 🏗️ Laboratuvar Mimarisi

```text
Etki Alanı Adı: technova.local

Domain Controller:
- DC01 (Windows Server 2022)

İstemci Bilgisayar:
- CLIENT02 (Windows 10 Pro)

Ağ Yapısı:
- Host-Only Network (192.168.56.0/24)

Sunucu IP Adresi:
- 192.168.56.10

DNS Sunucusu:
- 192.168.56.10
```

---

## 🛠️ Kullanılan Teknolojiler

* Microsoft Windows Server 2022 Standard Evaluation
* Windows 10 Pro
* Active Directory Domain Services
* DNS Server
* Group Policy Management
* NTFS Permissions
* Share Permissions
* Oracle VirtualBox

---

## 🌳 Active Directory Yapısı

### Organizational Units (OU)

```text
technova.local
├── IT
├── HR
├── Finance
├── Sales
├── Management
├── Computers
└── Groups
```

### Örnek Kullanıcılar

* dogukan.caliskan
* ali.yilmaz
* ayse.demir
* mehmet.kaya
* zeynep.celik
* ahmet.arslan

### Güvenlik Grupları

* GG_IT
* GG_HR
* GG_Finance
* GG_Sales
* GG_Management

---

## 📁 Paylaşımlı Klasörler

```text
C:\Shares
├── IT
├── HR
├── Finance
├── Sales
└── Management
```

Her klasöre yalnızca ilgili güvenlik grubunun erişmesine izin verilmiştir.

---

## 🖥️ İstemcinin Domaine Dahil Edilmesi

CLIENT02 bilgisayarı `technova.local` domain’ine başarıyla dahil edilmiştir.

Örnek oturum açma:

```text
TECHNOVA\dogukan.caliskan
```

---

## 🛡️ Group Policy Yapılandırması

### Denetim Masasını Devre Dışı Bırakma

`IT` OU’suna bağlı **Disable Control Panel** isimli bir GPO oluşturulmuştur.

Yapılandırılan ayar:

```text
User Configuration
└── Policies
    └── Administrative Templates
        └── Control Panel
            └── Prohibit access to Control Panel and PC settings
```

Sonuç:

* IT OU içindeki kullanıcılar Denetim Masası ve Ayarlar uygulamasını açamaz.

---

## 🧪 Doğrulama Testleri

* DNS çözümleme (`technova.local`)
* Domain join işlemi
* Domain kullanıcı oturumu
* Grup bazlı dosya erişimi
* Group Policy uygulaması
* Yetkisiz klasörlere erişim engelleme

---

## 📸 Ekran Görüntüleri

| Dosya                                     | Açıklama                              |
| ----------------------------------------- | ------------------------------------- |
| 01-server-manager.png                     | Server Manager görünümü               |
| 02-domain-created.png                     | Active Directory domain oluşturulması |
| 03-ou-structure.png                       | OU yapısı                             |
| 04-users-groups.png                       | Kullanıcılar ve güvenlik grupları     |
| 05-shared-folders.png                     | Departman klasörleri                  |
| 06-client-domain-joined.png               | CLIENT02’nin domaine dahil edilmesi   |
| 07-gpo-created.png                        | Group Policy oluşturulması            |
| 08-control-panel-blocked.png              | GPO’nun başarıyla uygulanması         |
| 09-domain-user-login-dogukan-caliskan.png | Domain kullanıcı giriş ekranı         |

---

## 📂 Proje Klasör Yapısı

```text
windows-server-active-directory-lab/
├── README.md
├── README_TR.md
├── docs/
│   ├── 01-installation.md
│   ├── 02-network-configuration.md
│   ├── 03-active-directory.md
│   ├── 04-users-and-groups.md
│   ├── 05-file-sharing.md
│   ├── 06-client-domain-join.md
│   ├── 07-group-policy.md
│   ├── 08-testing-and-validation.md
│   └── 09-troubleshooting.md
├── screenshots/
└── configs/
    └── environment-info.txt
```

---

## 🎯 Kazanımlar

* Windows Server Yönetimi
* Active Directory Domain Services
* DNS Yönetimi
* OU Tasarımı
* Kullanıcı ve Grup Yönetimi
* Dosya ve Klasör Yetkilendirme
* Group Policy Management
* Domain Join ve Client Administration
* Sorun Giderme ve Doğrulama

---

## 👤 Geliştirici

**Doğukan Çalışkan**
Bilgisayar Mühendisi

* GitHub: https://github.com/Dowukan
* LinkedIn: [https://www.linkedin.com/in/dogukancaliskantr/]

---

## ⭐ Proje Sonucu

Bu proje, sanallaştırılmış bir laboratuvar ortamında tam işlevsel bir kurumsal Active Directory altyapısının başarıyla kurulup yönetildiğini göstermektedir.
