# İlan Panosu

**Hazırlayan:** Melike İrem Gevşemez

**Yayın adresi:** https://mellonamin21.github.io/webtek-ilan-panosu/

Web Teknolojileri dersi dönem ödevi olarak hazırladığım staj ve iş ilanı panosu.

## Yerelde çalıştırma

Sayfayı `index.html` üzerinde sağ tıklayıp **Open with Live Server** ile açın.
Çift tıklayarak (file://) açarsanız `fetch` ve modüller çalışmaz.

## Adımlar

- **Adım 0:** GitHub'da `webtek-ilan-panosu` deposunu açtım, bilgisayarıma klonladım, başlık içeren bir `index.html` gönderip GitHub Pages'i açtım.
- **Adım 1:** Sayfanın iskeletini `header`, `nav`, `main`, `section` ve `footer` ile kurdum. İlanlar ve başvuru için iki bölüm yaptım.
- **Adım 2:** Zorunlu alanları olan başvuru formunu yaptım. Telefon için `pattern`, bağlantı için `type="url"` kullandım. `form.js` ile sayfa yenilenmeden "Başvurunuz alındı." mesajı çıkıyor.
- **Adım 3:** `stil.css` dosyasında `--ton` değişkeniyle ana rengi belirledim. Başlık, bağlantı ve düğmelerde kullandım.
- **Adım 4:** İlan kartları için `grid` ve `auto-fit` ile duyarlı bir ızgara yaptım. Telefonda tek, geniş ekranda birden fazla sütun oluyor.
- **Adım 5:** `app.js` ile `ilanlar.json` dosyasını `fetch` ile okuyup kart olarak ekrana bastım. Hata ve JSON okuma boşluklarını doldurdum, iki yeni ilan ekledim.
- **Adım 6:** Alana göre süzgeç ve pozisyon/firma araması ekledim. İkisi birlikte çalışıyor, sonuç yoksa "bos" durumu görünüyor.
- **Adım 7:** Her karta "Listeme ekle / Listemden çıkar" düğmesi koydum. Liste `localStorage`'da tutuluyor ve sayaç güncelleniyor.
- **Adım 8:** İlan getirme kodunu `veri.js` modülüne taşıdım, `app.js`'te `import` ile kullandım.

## Dosyalar

- `index.html`: sayfanın iskeleti ve başvuru formu
- `stil.css`: renkler ve duyarlı ızgara
- `app.js`: ilanları çizer, süzgeç/arama ve başvuracaklarım listesi
- `veri.js`: `ilanlar.json` dosyasını getiren modül
- `form.js`: başvuru formunun gönderilmesi
- `ilanlar.json`: 10 ilan (2 tanesini ben ekledim)

## Yapay zekâ kullanımı

Yapay zekâ aracı (Claude) kullandım. Git ve GitHub kurulumunda, hata mesajlarını anlamada ve adımların kodlarını yazarken yardım aldım. Kodların ne yaptığını sorup anlamaya çalıştım, Deneyin kutularını kendi ekranımda denedim. Teslimden önce kodumu kontrol ettirdim.
