# SMB Kullanıcı Bilgilerinin İfşa Riski

Bu çalışma, Ağ ve Bilgi Güvenliği dersi kapsamında SMB (Server Message Block) protokolü üzerinden kullanıcı bilgilerinin ve paylaşılan kaynakların ifşa edilme riskini incelemek amacıyla gerçekleştirilmiştir.

Çalışmada, kontrollü bir laboratuvar ortamında Windows hedef sistem ile Ubuntu test sistemi kullanılarak SMB servisinin güvenlik durumu değerlendirilmiştir.

## Çalışmanın Kapsamı

- Ağ erişilebilirliğinin ICMP Ping ile doğrulanması
- Windows üzerinde test paylaşım klasörünün oluşturulması
- Nmap NSE betikleri ile SMB kullanıcı ve paylaşım bilgilerinin sorgulanması
- Anonim SMB bağlantısının test edilmesi
- Windows güvenlik ilkelerinin ve güvenlik duvarı yapılandırmasının incelenmesi
- Elde edilen sonuçların güvenlik açısından değerlendirilmesi

## Klasör Yapısı

```text
smb-user-information-disclosure/
│
├── BMG_Yasin_Ceyhan_234410181_17.docx
├── BMG_Yasin_Ceyhan_234410181_17.pdf
├── README.md
│
├── logs/
│   ├── firewall_status_off.txt
│   ├── nmap_smb_enum_shares.txt
│   ├── nmap_smb_enum_users.txt
│   ├── ping_test.txt
│   ├── smbclient_anonymous_firewall_off.txt
│   ├── smbclient_anonymous_test.txt
│   └── windows_share_permissions.txt
│
└── screenshots/
    ├── 00_windows_ipconfig.png
    ├── 01_ubuntu_ip_address.png
    ├── 02_windows_restrict_anonymous_policy.png
    ├── 03_windows_test_share_permissions.png
    └── 04_windows_smb_shares.png
```

## Dosyaların Açıklaması

### Raporlar
- `.docx`: Düzenlenebilir araştırma raporu.
- `.pdf`: Araştırma raporunun PDF çıktısı.

### logs/
Laboratuvar çalışması sırasında elde edilen komut çıktıları ve teknik kayıtlar bulunmaktadır.

### screenshots/
Laboratuvar ortamındaki ağ yapılandırmasını, Windows güvenlik ilkelerini ve paylaşım ayarlarını gösteren ekran görüntüleri bulunmaktadır.

## Kullanılan Araçlar

- Windows
- Ubuntu Linux
- Nmap
- Nmap NSE Scripts
- smbclient
- Windows PowerShell

## Çalışmanın Amacı

SMB protokolü üzerinden gerçekleştirilebilecek bilgi toplama faaliyetlerini incelemek, anonim erişim durumunu değerlendirmek ve elde edilen bulgular doğrultusunda olası bilgi ifşası risklerini ortaya koymaktır.

## Etik ve Güvenlik

Çalışma yalnızca kontrollü laboratuvar ortamında ve test amacıyla kullanılan sistemler üzerinde gerçekleştirilmiştir. İzinsiz sistem taraması veya erişim faaliyeti yapılmamıştır.

