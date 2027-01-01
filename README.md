# RunMortyRun

![Unity](https://img.shields.io/badge/Unity-6000.5.1f1-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Scripts%20(18)-239120?logo=csharp&logoColor=white)
![Genre](https://img.shields.io/badge/Genre-Hyper--Casual%20Crowd%20Runner-FF6B35)
![Platform](https://img.shields.io/badge/Platform-Mobile%20%2F%203D-4A90E2)

**RunMortyRun**, Unity 6 ve C# ile geliştirilmiş, **matematik kapıları (`+`, `-`, `×`, `÷`)**, **kalabalık (crowd) klon yönetimi**, **düşman çarpışmaları** ve **bitiş merdiveni çarpan bonusu** mekaniklerini birleştiren bir 3B hyper-casual mobil runner oyunudur.

---

## Oyun Döngüsü & Temel Mekanikler

```mermaid
flowchart LR
    START["Dokun / Kaydır Başlat<br/>(GameManager: Start → Playing)"] --> RUN["Yatay Joystick / Klavye Kontrolü<br/>(PlayerMovement + Joystick)"]
    RUN --> GATES["Matematik Kapıları<br/>(+ / - / × / ÷)<br/>(Gate → PlayerManager)"]
    RUN --> CLASH["Engeller & Düşman Grupları<br/>(Obstacle, Enemy, CloneDeathEffect, CameraShake)"]
    GATES --> FINISH["Bitiş Çizgisi & Sinematik Kamera<br/>(FinishLine → CameraController)"]
    CLASH --> FINISH
    FINISH --> STAIRS["Raycast Merdiven Tırmanışı & Çarpan<br/>(MultiplierStep, StairEndTrigger)"]
    STAIRS --> REWARD["Dinamik Yıldız (1–3★) & Altın Ödülü<br/>(RewardManager → UIManager)"]
```

- **Durum Makinesi (`GameManager.cs`):** `Start`, `Playing`, `LevelComplete` ve `GameOver` durumları üzerinden zaman ölçeği, UI geçişleri, kamera sarsıntısı ve bölüm yeniden başlatma akışını yönetir.
- **Matematik Kapıları (`Gate.cs` & `PlayerManager.cs`):** Toplama (`+`), çıkarma (`-`), çarpma (`×`) ve bölme (`÷`) kapıları; tek tetikleme koruması (`isUsed` + collider devre dışı bırakma) sayesinde aynı kapının birden fazla klon tarafından çift işlenmesini engeller.
- **Hareket & Raycast Merdiven Tırmanışı (`PlayerMovement.cs`):** Mobil sanal `Joystick` + klavye yatay eksen desteği, yumuşatılmış eğilme dönüşü (`Slerp`) ve bitiş sonrası `Physics.RaycastAll` ile dinamik merdiven yükseklik takibi.
- **Çarpanlı Bölüm Sonu & Ödül Sistemi (`FinishLine.cs`, `MultiplierStep.cs`, `RewardManager.cs`):** Bitişte sinematik kamera açısına geçer, ulaşılan çarpan seviyesine (`x1.5`–`x10`) göre 1–3 yıldız ve altın ödülü hesaplar; merdivene ulaşılamaması durumunda güvenlik zaman aşımı (`SafetyTimeoutRoutine`) ile bölümün kilitlenmesini önler.

---

## Script Mimarisi (`Assets/Scripts/` — 18 Özel C# Scripti)

### Yöneticiler (`Assets/Scripts/Managers/` — 6 Script)

| Script | Görev |
| :--- | :--- |
| `GameManager.cs` | Singleton oyun durum makinesi (`Start`, `Playing`, `LevelComplete`, `GameOver`) ve sahne sıfırlama |
| `PlayerManager.cs` | Kalabalık (klon) dizilimi, kapı işlemlerinin uygulanması, kinematik geçiş ve animasyon yönetimi |
| `LevelManager.cs` | Bölüm ilerleyişi, parkur segmentleri ve seviye geçiş kontrolü |
| `UIManager.cs` | Başlangıç, oyun içi, bölüm sonu (yıldız/altın/çarpan) ve Game Over arayüz akışları |
| `AudioManager.cs` | Pozitif/negatif kapı ve bölüm kazanma ses efektleri |
| `RewardManager.cs` | Bölüm sonu ödül ve altın birikimi yönetimi |

### Oynanış, Fizik & Kamera (`Assets/Scripts/` — 12 Script)

| Script | Görev |
| :--- | :--- |
| `PlayerMovement.cs` | İleri otomatik koşu, joystick/klavye yatay kontrol, eğilme animasyonu ve raycast merdiven tırmanışı |
| `Gate.cs` | `Add` / `Subtract` / `Multiply` / `Divide` kapı mantığı ve TextMeshPro etiket güncellemesi |
| `Enemy.cs` | Düşman kalabalığı algılama ve oyuncu klonlarıyla birebir çarpışma mantığı |
| `Obstacle.cs` | Parkur engelleri ve klon eksiltme çarpışmaları |
| `FinishLine.cs` | Bitiş çizgisi tetikleyicisi, bonus koşu başlatma, çarpan/yıldız/altın hesabı ve güvenlik zamanlayıcısı |
| `MultiplierStep.cs` & `StairEndTrigger.cs` | Bitiş merdiveni basamak çarpanları ve tırmanış bitiş tetikleyicisi |
| `LevelSegment.cs` | Modüler parkur segment bileşeni |
| `Joystick.cs` | Mobil dokunmatik yatay kontrol arayüzü |
| `CameraController.cs` & `CameraShake.cs` | Takip kamerası, bitiş sinematik kamera açısı ve çarpışma sarsıntı efekti |
| `CloneDeathEffect.cs` | Klon kaybı görsel/parçacık geri bildirimi |

---

## Kurulum & Çalıştırma

### Gereksinimler
- **Unity Hub** ve **Unity `6000.5.1f1`**

### Adımlar
1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/MuhammetFurkanErdem/RunMortyRun.git
   ```
2. **Unity Hub** üzerinden **Add → Add project from disk** ile proje klasörünü açın.
3. `Assets/Scenes/Parkur.unity` (ana koşu sahnesi) veya `Assets/Scenes/Puzzle.unity` sahnesini açıp **Play** tuşuna basın.
4. Mobil build için **File → Build Profiles** üzerinden Android/iOS platformuna geçip derleyebilirsiniz.
