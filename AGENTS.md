# Nova Dictation: kodlama ajanları için proje notları

Bu dosya, projede kullanılan bütün kodlama ajanlarının ortak giriş noktasıdır. Ayrıntılar `README.md`, `YOL_HARITASI.md` ve `docs/` altında; bu dosya onların kısa özeti ve çalışma kurallarıdır.

## Önce oku

- `YOL_HARITASI.md`: sıradaki işler, denenecekler ve ölçülüp elenenler (sonuçlarıyla). Bir işe başlamadan oku; denenmiş bir yolu yeniden önermeden önce "Denenip elenenler"e bak.
- `README.md`: kurulum, Whisper kurulumu, komutlar ve kod yapısı ("Geliştirme" bölümü).
- `docs/olcum-ve-test.md`: ölçüm kayıtları, uçtan uca test, ses taraması.

## Amaç ve teknoloji

Bilgisayarda çalışan Türkçe dikte uygulaması: konuşarak yazma ve aynı konuşmada "Nova, …" ya da ⌃ Control basılıyken verilen sesli komutlarla metni düzenleme. Konuşma tanıma bilgisayarda çalışan whisper.cpp (large-v3-turbo) ile yapılır; ses bilgisayardan çıkmaz.

- React 19, TypeScript 6, Vite 8, Vitest 5 (jsdom), Oxlint. Betikler Node 22.13+ ile `--experimental-strip-types` üzerinden doğrudan TypeScript olarak çalışır.
- macOS'ta çalışır; Windows desteği var ama elle denenmedi (CI'da Windows'ta da test edilir).
- Deneme sürümü (`build:demo`) Whisper'sız, tarayıcının konuşma tanımasıyla çalışır ve GitHub Pages'te yayınlanır.

## Komutlar

| İş | Komut |
|---|---|
| Kurulum | `npm install` (CI'da `npm ci`) |
| Uygulamayı açma | `npm start` (Whisper'ı ve geliştirme sunucusunu birlikte başlatır, http://localhost:5173) |
| Yalnız geliştirme sunucusu | `npm run dev` |
| Lint | `npm run lint` |
| Tip denetimi | `npm run typecheck` |
| Testler | `npm test` |
| Derleme | `npm run build` ve `npm run build:demo` |
| Uçtan uca test | `npm run test:e2e` (macOS, Whisper açıkken) |
| Ses taraması | `npm run scan:speech` (macOS, Whisper açıkken; kayıtlı sonuçlara göre yeni bozulanları gösterir) |
| Ölçüm | `npm run bench` (kullanıcının ölçüm kayıtlarıyla, Whisper açıkken) |

Whisper: `npm run whisper` 8178 portunda rastgele bir yol önekiyle başlar; adres `scripts/whisper-address.ts` içindeki `whisperUrl()` ile bulunur. Başlatmadan önce `lsof -nP -iTCP:8178 -sTCP:LISTEN` ile kullanıcının kendi sunucusu açık mı bak; açıksa onu kullan. Karşılaştırmalı ölçüm için kendi sunucunu başka bir portta (ör. 8181) aç ve işin bitince kapat. Kullanıcı uygulamayı aynı klasörden çalıştırıyor olabilir; senin dalındaki değişiklikler onun açık uygulamasına anında yansır, bunu söyle.

## Klasör yapısı

```
src/core/      Belge, metin işlemleri, komutların uygulanması, geri alma (arayüzden bağımsız)
src/commands/  Komut kalıpları (grammar.ts), hataya toleranslı eşleştirme, komut yardımı
src/speech/    Konuşma tanıma: Transcriber sözleşmesi, providers/ altındaki servisler, mikrofon, konuşma algılama
src/ui/        React bileşenleri ve kancalar
src/test/      Ortak test yardımcıları
scripts/       Başlatma, Whisper sunucusu, ölçüm, uçtan uca test, ses taraması, kısayol
docs/          Kullanım ve ölçüm belgeleri (Türkçe ve .en.md İngilizce)
```

Yeni komut: kalıbı `src/commands/grammar.ts`'ye, uygulamasını `src/core/apply.ts`'ye, açıklamasını `src/commands/help.ts`'ye ekle. Yeni konuşma tanıma servisi `src/speech/providers/` altına yazılır ve `describeTranscriberContract` sözleşme testlerinden geçer. README ve `docs/` iki dilli; birini değiştirince `.en.md` karşılığını da güncelle.

## Gizlilik kuralları

- Ses bilgisayardan çıkmaz. Ölçüm kayıtları `~/nova-test-recordings` altındadır; hiçbir yere taşınmaz, kopyalanmaz, repoya, PR'a ya da dış bir hizmete konmaz.
- Bu Mac'teki yerel git kancaları ses dosyalarını ve `test-recordings/` yollarını commit'ten ve push'tan çevirir. Kancaları atlatma (`--no-verify` vb.) ve değiştirme; değişmesi gerekiyorsa kullanıcıya söyle.
- Repo herkese açık. Kişisel konular (iş arayışı, mülakat hazırlığı vb.) hiçbir repo dosyasına, commit'e ya da PR'a yazılmaz.

## Dağıtım ve canlı ortam

- `ci.yml`: her PR'da ve `main`'e her push'ta Ubuntu ve Windows'ta `npm ci`, lint, typecheck, test, build ve build:demo. `main` korumalı: PR ve iki CI işi (`check (ubuntu-latest)`, `check (windows-latest)`) zorunlu.
- `pages.yml`: `main`'e giren her değişiklikten sonra deneme sürümünü https://mertkara256.github.io/nova-dictation/ adresine yayınlar.
- Asıl uygulama dağıtılmaz; kullanıcı kendi bilgisayarında `npm start` ile çalıştırır.

## Git, commit ve PR biçimi

- Her iş ayrı bir dalda ve ayrı bir PR'da. Başlamadan `git switch main && git pull --ff-only` yap ve `git status`'a bak: kullanıcı GitHub Desktop'la dal değiştirmiş ya da PR birleştirmiş olabilir.
- Dal önekleri: `feat/`, `fix/`, `docs/`, `test/`, `chore/`, `ci/`, `refactor/`; adın geri kalanı İngilizce ve açıklayıcı (`fix/command-key-release-word-end`).
- Commit ve PR başlığı İngilizce, Conventional Commits, uygun yerde kapsamla: `fix(speech): …`, `feat(ui): …`, `fix(core): …`, `docs: …`.
- PR açıklaması Türkçe. Kod PR'larında başta kısa bir özet, sonra `## Sorun`, `## Ne değişti`, gerekirse `## Ölçüm` ve `## İnceleyen için`, en sonda `## Denendi`. Sayılarla anlat; neyin denenmediğini yaz.
- Bir iş bitince ya da sırası değişince `YOL_HARITASI.md` aynı PR'da güncellenir.
- Commit mesajı, PR metni, kod yorumu ve dokümanlarda yapay zekâ aracı ya da model izi olmasın (`Co-Authored-By`, "Generated with", model adları vb.). Push'tan önce metinlerde ara. Dal adlarında araç ya da model adı kullanma. Dosyaları adıyla ekle, `git add .` kullanma.
- Repo iCloud ile eşitlenen bir klasörde: adı " 2" ile biten çakışma kopyaları çıkabilir. Bunları commit'leme; `git status`'ta görürsen kullanıcıya bildir.

## "Bitti" tanımı

1. `npm run lint`, `npm run typecheck`, `npm test`, `npm run build` ve `npm run build:demo` yerelde geçti.
2. Konuşma tanımayı ya da komutları etkileyen işlerde, Whisper açıkken `npm run test:e2e` ve gerekirse `npm run scan:speech` çalıştırıldı; sonuçlar PR'da.
3. Arayüz değişikliği tarayıcıda denendi (`npm run dev`).
4. `YOL_HARITASI.md` güncel, PR açık ve iki CI işi yeşil.

## PR birleştirme politikası

PR'ı kullanıcı "birleştir" demeden birleştirme; her seferinde onay iste. "Birleştir" denince `gh pr checks N` ile CI'a bir kez bak; iki iş de yeşilse merge commit ile birleştir (`gh pr merge N --merge`), değilse durumu bildir. Dal GitHub'da kendiliğinden silinir; yerel dalı `git branch -d` ile sil.
