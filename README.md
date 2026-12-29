<img src="docs/hero.png" alt="Bu yıl yaptıklarım: tick what you did this year and turn it into a story-size image. Left: the title. Right: the real checklist and the image it produces." width="100%">

<p align="center">
  <a href="https://huseyinbaranisik.github.io/This_Year/"><b>Live demo</b></a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#türkçe">Türkçe</a>
</p>

**Bu yıl yaptıklarım** ("Things I did this year") is a small year-end checklist. Tick what you did, add your own items and save the result as a 1080×1920 story image. The interface is in Turkish and English.

**Built with:** HTML · CSS · JavaScript · Canvas. No framework, no build step.

<p align="center"><img src="docs/ekranlar.png" alt="Fig. 1: three real phone screens. The checklist in Turkish with 13 of 34 items ticked, the same list in English, and the finished image showing only the ticked items." width="100%"></p>

<p align="center"><sub><b>Fig. 1</b> · The checklist in Turkish, the same ticks in English and the finished image.</sub></p>

## What it does

<table>
  <tr><td><b>Checklist</b></td><td>34 ready items. Add your own (up to 60 in total), delete any, and undo a mistake.</td></tr>
  <tr><td><b>Two languages</b></td><td>Opens in Turkish or English to match your browser; switch with one tap. Ready items are translated and keep their ticks. Items you wrote stay as you wrote them.</td></tr>
  <tr><td><b>Story image</b></td><td>Show the whole list or only what you ticked. Download it as PNG, or share it directly where the browser supports it.</td></tr>
  <tr><td><b>Backgrounds</b></td><td>Eight gradients, used on both the page and the image.</td></tr>
  <tr><td><b>Private</b></td><td>Your list stays in your browser (<code>localStorage</code>). Nothing is uploaded, and the fonts ship with the site.</td></tr>
</table>

## Run it

```bash
git clone https://github.com/huseyinbaranisik/This_Year.git
```

Then open `index.html` in a browser. Everything is in that file; the fonts are in [`fonts/`](fonts/) under the SIL Open Font License.

---

## Türkçe

**Bu yıl yaptıklarım**, küçük bir yıl sonu kontrol listesi. Yaptıklarını işaretle, kendi maddelerini ekle, sonucu 1080×1920 hikâye görseli olarak kaydet.

**[Canlı demo](https://huseyinbaranisik.github.io/This_Year/)**

- **Liste:** 34 hazır madde. Kendi maddeni ekle (toplam en fazla 60), istemediğini sil, yanlışı geri al.
- **Dil:** Türkçe ve İngilizce. Hazır maddeler işaretleriyle birlikte çevrilir, kendi yazdıkların olduğu gibi kalır.
- **Görsel:** Tüm liste ya da sadece yaptıkların. PNG olarak indir, tarayıcın destekliyorsa doğrudan paylaş.
- **Arka plan:** Hem sayfada hem görselde kullanılan sekiz gradyan.
- **Gizlilik:** Listen tarayıcında kalır, hiçbir yere gönderilmez.

Çalıştırmak için repoyu indirip `index.html` dosyasını aç.
