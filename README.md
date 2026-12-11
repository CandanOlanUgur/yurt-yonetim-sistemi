database/yurt_yonetim_db.sql dosyasını SSMS'te çalıştırın.

SQL Server Configuration Manager üzerinden TCP/IP protokolünü etkinleştirip 1433 portunu açın.

DatabaseConnection.java içindeki USER ve PASSWORD alanlarını kendi SQL Server bilgilerinize göre güncelleyin.



IntelliJ IDEA'nın sol üst veya sağ alt köşesindeki Git dal menüsünden main dalına geç ve Update Project (Ctrl + T) yap (terminalde: git checkout main ardından git pull origin main).
Doğrulama: Arkadaşlarının main'e eklediği son değişiklikler bilgisayarına inmiş olur.

Kendi görevin için yeni dal oluştur (Branch):
main üzerindeyken Git dal menüsünden New Branch seç ve yapacağın işe uygun kısa bir isim ver (örneğin feature/oda-filtreleme veya fix/izin-tablosu). Terminalde: git checkout -b feature/oda-filtreleme.
Doğrulama: IntelliJ'deki dal göstergesinde artık main yerine yeni açtığın dalın adı görünür.

Kodunu yaz, kaydet ve kendi dalına gönder (Commit & Push):
Değişikliklerini bitirdiğinde Commit (Ctrl + K / Alt + 0) ile açıklayıcı bir mesaj yazıp kaydet, ardından Push (Ctrl + Shift + K) ile sadece kendi dalını GitHub'a gönder (terminalde: git push -u origin feature/oda-filtreleme).
Doğrulama: GitHub'daki repo sayfasında yeni dalının eklendiğini belirten bir bildirim çıkar.

Pull Request (PR) ile main'e birleştir:
GitHub'da çıkan Compare & pull request butonuna bas. Değişiklikleri özetleyip PR oluştur. Çakışma yoksa Merge pull request diyerek kodunu main dalına aktar ve ardından Delete branch ile eski dalı temizle.
Doğrulama: Eklediğin kodlar artık main dalında görünür ve diğer iki arkadaşın Pull yaptığında bu kodları alabilir.
