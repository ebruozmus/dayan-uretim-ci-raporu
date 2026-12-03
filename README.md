# Dayan üretim deposu — CI doğrulama raporu

Bu depo, [dayandisli.com üretim deposu](https://github.com/bedizoymak/dayandisli.com) için 1. adımda yapılan yerel doğrulama sonuçlarını saklar.

## Rapor

[1. adım raporunu görüntüle](DAYAN-URETIM-CI-ADIM1-RAPORU.md)

## Doğrulanan kontroller

- İstemci ve sunucu tip kontrolleri geçti.
- 116 test dosyasındaki 1.353 test geçti.
- Production build ve 400 dosyalık bundle güvenlik taraması geçti.
- ESLint 0 hatayla ve belirlenen 15 uyarı sınırında geçti.

## CI notu

Bu sonuçlar üretim deposunda yerel olarak doğrulandı. GitHub Actions çalıştırması tetiklenmedi; üretim deposuna kaynak değişikliği gönderilmedi. İlk Node 26 test çalıştırmasında `localStorage` ortamı eksikti; geçici yerel yapılandırmayla testlerin tamamı geçti. GitHub Actions iş akışı Node 20 kullanıyor.

Tarih: 3 Aralık 2026
