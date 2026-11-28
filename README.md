# Zamansal Müşteri Risk Modeli

[![Verify](https://github.com/olcayto-akbudak/temporal-churn-risk/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/olcayto-akbudak/temporal-churn-risk/actions/workflows/ci.yml)

**Depo adı:** `temporal-churn-risk` · Python 3.12+ · bağımsız çalışır · dış paket gerekmez.

Henüz bilinmeyen gelecek etiketlerinin eğitim setine sızmasını engelleyerek risk skorlamak.

## Teknik kapsam

Lojistik regresyon, label olgunlaşması, holdout. Bu depo çalıştırılabilir bir mühendislik laboratuvarıdır. Ağ erişimi, özel hesap veya gerçek müşteri verisi gerektirmez. Örneklerde kasıtlı hatalar da bulunur; BLOCK, REVIEW veya false sonucu bazı senaryolarda beklenen davranıştır.

## Hızlı başlangıç

Depo kökünde:

```bash
python -m unittest -v
python app.py demo
python app.py demo --input scenario.json --output custom-report.json
```

`sample-report.json` gerçekten çalıştırılmış örnek çıktıdır. Yeniden çalıştırma sonucu `report.json` olur. Zamanlama ölçümleri hariç sabit seed ve girdiyle tekrarlanabilir. Kurulum için `pip install` gerekmez.

## Mimari ve kararlar

İşlem hattı: Historical cutoff → train-only scaling → regularized gradient descent → future evaluation.

Temel varsayım: Etiket zamanı cutoff öncesinde olmalıdır; holdout gözlem zamanı cutoff sonrasındadır.

Alan motoru ve komut satırı `app.py`, kabul senaryosu `scenario.json`, sınır ve hata testleri `test_core.py` içindedir. Yapılandırma veri sözleşmesi [data-contract.md](data-contract.md), ayrıntılı akış [architecture.md](architecture.md), işletim adımları [runbook.md](runbook.md) içinde açıklanır.

## Doğrulama ve değerlendirme

Testler yalnız örneğin çalışmasını kontrol etmez; projenin davranışına özgü kabul ve ret koşullarını sınar. Örnek senaryoda gözlenen sonuçlar [results.md](results.md) içinde kayıtlıdır. CI Python 3.12/3.13, Ubuntu/Windows için tanımlıdır; yerel doğrulama Python 3.12 üzerinde yapılmıştır. GitHub'da ilk push sonrasında CI ayrıca çalışmalıdır.

## Sınırlar ve üretime geçiş

Sentetik veri ve basit modeldir; gerçek müşteride grup ayrımı, kalibrasyon ve model yönetişimi gerekir.

Bu sürümde otomatik canlı entegrasyon, kullanıcı kimlik doğrulama, izleme altyapısı ve gerçek veriyle performans garantisi yoktur. İş kuralları sentetik kabul senaryolarıyla görünür hale getirilmiştir. Üretime geçmeden örnek sözleşmeyi gerçek alanlarla eşleyin, aşağıdaki deneyleri uygulayın ve sonuçları sürümleyin.

## Zorlaştırma deneyleri

1. Müşteri kimliği ekleyip zamansal holdoutta grup sızıntısı kontrol edin.
2. Ayrı geçmiş validation penceresinde maliyet bazlı eşik seçin.
3. Model parametrelerini ve scalerı JSON sürümüyle dışa aktarın.
4. Gerçek etiketli veriyle kalibrasyon ve segment başına hata maliyetini raporlayın.

## GitHub'a taşıma

```bash
git init
git add .
git commit -m "Initial working analysis laboratory"
git branch -M main
git remote add origin https://github.com/olcayto-akbudak/temporal-churn-risk.git
git push -u origin main
```

Kendi hesabınıza taşırken `olcayto-akbudak` alanını değiştirin. Hesap bilgisi veya erişim anahtarı kaynak koda koymayın. Çalışan kaynak kod, testler ve teknik belgeler bu depoda yayımlanmıştır.

## Depo yerleşimi

GitHub sürümü dosyaları depo kökünde tutar; `app.py` alan motorunu ve CLI girişini içerir. `test_core.py` doğrudan bu modülü test eder. Belgeler ve örnek veriler aynı kökte yer alır.

## İlgili çalışmalar

- [E-ticaret abonelik churn analizi](https://github.com/olcayto-akbudak/ecommerce-subscription-churn-sql)
- [CDC ve SCD2 veri ambarı](https://github.com/olcayto-akbudak/cdc-scd2-warehouse)
- [Veri temizleme hattı](https://github.com/olcayto-akbudak/data-cleaning-pipeline-pandas)
