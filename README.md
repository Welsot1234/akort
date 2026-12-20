# Akort

Telli çalgılar için mikrofonla çalışan akort cihazı ve metronom. Tarayıcıda çalışır, telefona uygulama olarak kurulabilir ve internetsiz açılır.

## Akort
- Elektro gitar, akustik/klasik gitar, elektro bas, bağlama, ukulele, keman, viyola, çello, kontrbas, mandolin, banjo
- Her çalgı için hazır akort düzenleri (Drop D/C/B, 7–8 telli, BEAD, DADGAD, Open G/D/E/C, bağlama ve bozuk düzen…)
- Kromatik mod: ud, kanun, tambur gibi listede olmayan her çalgı için
- Teli otomatik bulma, elle tel seçme, referans ses, A4 = 415–466 Hz ayarı, Do Re Mi / C D E

## Metronom
- 20–300 BPM, tıklayarak tempo bulma
- 2/4, 3/4, 4/4, 5/4, 6/8 ve aksak ölçüler: 5/8, 7/8, 9/8, 10/8
- Sekizlik, triyole, onaltılık bölme; vuruş başına vurgu; klik / tahta / bip sesi

## Yayına alma (GitHub Pages)
Depo ayarlarında **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)** seçin.
Mikrofon yalnızca https üzerinden çalışır; GitHub Pages bunu sağlar.

Yerelde denemek için:

```bash
python3 -m http.server 8000
```

ve tarayıcıda `http://localhost:8000` adresini açın.
