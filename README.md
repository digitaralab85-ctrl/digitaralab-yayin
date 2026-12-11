# digitaralab-yayin

@digitara_lab Instagram hesabı için otomatik yayın (digipark-yayin ile aynı düzen).

- `takvim.json`: yayın takvimi. Yalnızca `"durum": "onayli"` öğeler yayınlanır; saatler İstanbul saatidir.
- `medya` dalı: haftanın görsel/videoları.
- `.github/workflows/yayin.yml`: 08:07–21:52 arası her 15 dakikada zamanı gelen onaylı öğeleri yayınlar, sonucu takvime yazar.
- `.github/workflows/seslendir.yml`: takvimde `seslendirme` alanı olan Reels'i Gemini TTS (Kore / Charon) + fon müziğiyle seslendirir.
- `.github/workflows/baglanti-testi.yml`: token kontrolü (yalnızca okuma).

Gizli anahtarlar (Settings → Secrets and variables → Actions): `IG_TOKEN`, `IG_ID`, `GEMINI_API_KEY`. Kodda gizli bilgi yoktur.

Elle yayın: Actions → "Instagram yayını" → Run workflow → `sadece_id` alanına öğe id'si.
