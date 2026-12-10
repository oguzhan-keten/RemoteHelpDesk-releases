# RemoteHelpDesk

Uzak destek için Windows uygulaması: destek ekibi, sizin onayınızla ekranınızı görüp sorununuzu birlikte çözer.
Kurulum gerekmez; indirip açmanız yeterli.

**[En son sürümü indir](https://github.com/oguzhan-keten/RemoteHelpDesk-releases/releases/latest/download/RemoteHelpDesk.exe)**
· [Bütün sürümler](https://github.com/oguzhan-keten/RemoteHelpDesk-releases/releases)
· [remotehelpdesk.io](https://remotehelpdesk.io)

## Nasıl kullanılır

1. **RemoteHelpDesk.exe** dosyasını indirip açın.
2. Pencerede görünen 9 haneli **ID**'yi destek ekibine iletin.
3. Ekranınızda çıkan onay penceresinde **Kabul et**'e tıklayın.

Siz onay vermeden kimse bağlanamaz. Bağlantı sürerken ekranın üstünde kırmızı bir şerit görünür; şeritteki
**Bağlantıyı Kes** ile istediğiniz an bitirebilirsiniz. Görüntü, klavye, dosyalar ve sohbet iki bilgisayar arasında
uçtan uca şifrelenir.

## Gereksinimler

Windows 10 veya 11, 64-bit.

## Dosyanın doğruluğu

Her sürümde `RemoteHelpDesk.exe.sha256` dosyası da yer alır. İndirdiğiniz klasörde PowerShell açıp şunu yazın;
çıkan değer `.sha256` dosyasındakiyle aynıysa dosya değiştirilmemiştir:

```powershell
Get-FileHash .\RemoteHelpDesk.exe
```

“Windows bilgisayarınızı korudu” uyarısı çıkarsa **Ek bilgi** → **Yine de çalıştır**'a tıklayın.

© 2026 Nilvera
