# Araştırma Soruları

Artık yeni iş yerindeki ilk görevini gerçekleştirmek için hazırsın! Kullandığımız araçları biraz daha iyi anlama zamanı. Yapman istenilen şey, bu dokümanı güncelleyerek, aşağıdaki soruları soruları cevaplaman. Böylece Git yapısına biraz daha aşina olmaya başlayacaksın.

Soruları cevaplarken takıldığın yerlerde [GitHub docs](https://docs.github.com/en)'u kullanabilirsin. Docs, (ingilizce documentation'ın kısaltılmış halidir) bir programı veya dilin nasıl kullanılacağını anlatan dokümandır. Yazılım dünyasında sıkça kullanılır. Bir yazılımcı olarak _zamanınızın büyük çoğunluğu da bu tarz dokümanları okumakla ve üzerinde çalışmakla geçecek_.

![READ THE DOCS](https://github.com/Workintech/FSWeb-S1G1-Projesi-Web-Development-Projesi-icin-Git/blob/main/read-the-docs-wit.gif?raw=true)

Eğer aradığın soruların cevapları GitHub docs'ta yoksa, Google'lama becerileriniz size yardımcı olacak. Google'ı iyi kullanabilmek de aslında büyük bir dikkat ve çalışma gerektiriyor. Zamanla bu konuda da daha iyileştiğini göreceksin :)

## Sorular

1. Git nedir?

**Cevap:** Git, dosyalardaki değişiklikleri zaman içinde kaydeden ücretsiz ve açık kaynaklı bir sürüm kontrol sistemidir. Projenin her anının "fotoğrafını" (commit) saklar; böylece istediğimiz eski sürüme dönebilir, kimin neyi ne zaman değiştirdiğini görebiliriz. Bilgisayarımızda yerel olarak çalışır, internete ihtiyaç duymaz.

2. Git ile GitHub arasında ne fark var?

**Cevap:** Git, bilgisayarımızda çalışan sürüm kontrol aracıdır. GitHub ise Git repolarını internette barındıran bir platformdur. Git'i GitHub olmadan da kullanabiliriz; GitHub, projelerimizi uzakta saklamamızı, başkalarıyla paylaşmamızı ve Pull Request, Issues gibi araçlarla birlikte çalışmamızı sağlar.

3. Neden bir branch oluşturuyoruz?

**Cevap:** Branch, ana koddan (main) ayrılan bağımsız bir çalışma koludur. Yeni bir özelliği ya da düzeltmeyi main'i bozmadan, ayrı bir yerde geliştirmek için branch açarız. İş bitip kontrol edildikten sonra main'e birleştiririz. Böylece birden fazla kişi aynı projede birbirini etkilemeden çalışabilir.

4. Pull Request'in amacı nedir?

**Cevap:** Pull Request (PR), bir branch'te yaptığımız değişikliklerin başka bir branch'e (genelde main) birleştirilmesi için açılan bir istektir. Ekip arkadaşları değişiklikleri inceler, yorum yapar ve onay verir; böylece kod main'e girmeden önce kontrol edilmiş olur.

5. Bir Branchten diğerine geçmek için kullandığın KOMUT nedir? Mesela `isim-soyisim` branch'inde çalıştığını hayal et ve main branch'ine geçmek istiyorsun, ne yaparsın?

**Cevap:** `git checkout main` ya da daha yeni olan `git switch main`. `isim-soyisim` branch'indeyken bu komutlardan biriyle main'e geçeriz. Geçmeden önce yaptığımız değişiklikleri commit etmek ya da `git stash` ile kenara almak gerekir.

6. `git fetch`, `git merge` ve `git pull` arasındaki farklıarı açıklayınız. Bu konutlar ne yapar açıklayınız.

**Cevap:**

- `git fetch`: Uzak repodaki (origin) yeni değişiklikleri indirir ama bizim dosyalarımıza dokunmaz; sadece "neler değişmiş" bilgisini getirir.
- `git merge`: Bir branch'teki değişiklikleri, içinde bulunduğumuz branch'e birleştirir (örneğin `git merge origin/main`).
- `git pull`: `git fetch` + `git merge` işlemini tek seferde yapar; uzaktaki değişiklikleri hem indirir hem de bulunduğumuz branch'e birleştirir.

7. Merge conflict nedir?

**Cevap:** İki branch'te aynı dosyanın aynı satırları farklı şekilde değiştirildiğinde, Git hangisinin doğru olduğuna kendisi karar veremez. Birleştirme durur; buna merge conflict (birleştirme çakışması) denir.

8. Merge conflict'i nasıl çözeriz?

**Cevap:** Git, çakışan dosyada iki versiyonu `<<<<<<<`, `=======` ve `>>>>>>>` işaretleriyle gösterir. Dosyayı açıp hangi kodun kalacağına karar verir (birini seçer ya da ikisini birleştiririz) ve işaretleri sileriz. Sonra `git add dosya-adi` ve `git commit` ile çözümü kaydederiz. VS Code gibi editörler bu işi "Accept Current / Accept Incoming" butonlarıyla kolaylaştırır.
