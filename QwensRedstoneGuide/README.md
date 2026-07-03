# Qwen's Redstone Guide - Minecraft Bedrock Resource Pack

## 📦 Kurulum

1. `QwensRedstoneGuide` klasörünü `.minecraft/behavior_packs/` veya `games/com.mojang/resource_packs/` dizinine kopyalayın
2. Minecraft'ı başlatın
3. Dünyanızı düzenleyin ve Resource Pack olarak "Qwen's Redstone Guide"ı aktif edin
4. Oyunda Pause menüsünden "How To Play" (Nasıl Oynanır) bölümüne gidin
5. Kategoriler arasında "Qwen's Redstone Guide"ı göreceksiniz

## 📚 İçerik

### Başlangıç Seviyesi
- Kızıltaş Tozu
- Kızıltaş Meşalesi
- Kızıltaş Tekrarlayıcı
- Kızıltaş Karşılaştırıcısı
- Gözlemci
- Kol
- Buton
- Basınç Plakası
- Basit Kablolama
- Basit Devreler

### Orta Seviye
- AND Kapısı (VE)
- OR Kapısı (VEYA)
- NOT Kapısı (DEĞİL)
- XOR Kapısı (Özel VEYA)
- Pulse (Darbe)
- Clock (Saat Devresi)
- T Flip Flop
- Binary (İkili Sistem)
- Sinyal Gücü
- Zamanlama
- Kompakt Kablolama

### Uzman Seviye
- Memory (Bellek)
- Register (Yazmaç)
- RAM
- ROM
- Bus (Veriyolu)
- Decoder (Kod Çözücü)
- Encoder (Kodlayıcı)
- ALU (Aritmetik Mantık Birimi)
- CPU Mantığı
- Screen Mantığı
- Binary Display
- Chunk Yükleme Etkileri
- Güncelleme Sırası
- Quasi Connectivity
- 0 Tick Tarihi
- Teknik Mekanikler

## 🎨 Tema Renkleri
- **Kırmızı**: #C83232 (Ana tema)
- **Koyu Gri**: #4A4A4A (Detaylar)
- **Beyaz**: #FFFFFF (Metin)

## 📝 Notlar

- Bu pack sadece Resource Pack olarak çalışır, Behavior Pack gerekmez
- Script API kullanılmaz
- Minecraft 1.16.0 ve üzeri sürümlerle uyumludur
- Tüm içerik Türkçe dilindedir

## 🔧 Geliştirme

Dosya yapısı:
```
QwensRedstoneGuide/
├── manifest.json
├── ui/
│   ├── _ui_profile.json
│   └── how_to_play/
│       └── qwen_redstone_guide/
│           ├── common.json
│           ├── categories.json
│           ├── button_mappings.json
│           ├── beginner/entries.json
│           ├── medium/entries.json
│           └── expert/entries.json
├── textures/ui/
│   ├── qwen_logo.png*
│   ├── qwen_banner.png*
│   └── *.png (diyagramlar)*
└── texts/
    └── tr_TR.json
```

* = Henüz oluşturulmadı, texture_list.txt'de açıklaması var

## 📄 Lisans

Kişisel kullanım için ücretsiz.
