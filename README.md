# CREEP VoiceGuard 4

English: Same voice guard as [creepvoiceguard](https://github.com/VakoranV/creepvoiceguard): one voice channel, loudness mute, admin exemption, and a short in-memory recording buffer. Node.js 22 and Discord.js 14.

Bu depo, creepvoiceguard botunun ayrı bir kopyası. Davranış aynı: bot ses kanalında kalır, eşiği aşan kişiyi susturur, yetkilileri muaf tutar ve son dakikaları bellekte tutar.

Kayıt özelliği hassas. Sunucudaki kişilere kaydın açık olduğunu ayrıca söyle.

## Çalıştırma

Node.js 22.12 veya daha yeni bir sürüm gerekir.

```bash
npm install
cp .env.example .env
npm start
```

ID'ler `.env` içine yazılır, repoya girmez. VDS notu: `VDS-KURULUM.md`.

## Lisans

MIT. Metin `LICENSE` dosyasında.
