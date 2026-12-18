# Cara Kerja Bot Belanja FLOP (testnet)

Dokumen edukasi. Tidak memuat private key, password, atau kredensial apa pun.
Diperiksa terhadap `@flop-labs/sdk`, `kfa` 0.1.19, dan `GET /limits` pada 19 Des 2026.

## 1. Komponen

| Komponen | Siapa | Peran |
|:---|:---|:---|
| Faucet | FLOP Labs (resmi) | Memberi FLOP testnet |
| `@flop-labs/sdk` | FLOP Labs (resmi) | Tanda tangan, channel, protokol miner |
| `kfa` | Komunitas (kriptolia) | Alat baris perintah di atas SDK |
| Miner | Operator independen | Menjalankan model AI, dibayar per sesi |
| FLOPScan | Explorer testnet | Bukti on-chain |
| Bot ini | Proyek ini | Memilih wallet, aturan pengaman, log |

## 2. Endpoint

| Endpoint | Metode | Fungsi |
|:---|:---|:---|
| `wss://testnet.flop.network` | WebSocket RPC | Saldo, fee, transaksi channel |
| `https://faucet.flop.network/chain` | GET | Identitas jaringan faucet |
| `https://faucet.flop.network/limits` | GET | Kuota dan aturan yang berlaku |
| `https://faucet.flop.network/v1/testnet/agent-claims` | POST | Claim grant |
| `https://testnet.flopscan.io/api/compute-channels/{channelId}` | GET | Status dan pembayaran channel |
| `https://testnet.flopscan.io/api/miners/{address}` | GET | Riwayat miner |
| `{miner}/session/info`, `/open`, `/turn`, `/ack`, `/close` | GET/POST | Sesi kerja dengan miner |

## 3. Alur satu putaran

```
saldo cukup -> SPEND -> channel dibuka -> miner menjawab -> dibayar (settle)
     ^                                                          |
     +------------------- CLAIM (2x belanja) <------------------+
```

| Step | Isi |
|:---:|:---|
| S1 | Baca file wallet (lokal) |
| S2 | Baca saldo dari chain, tentukan claim atau spend |
| S3 | Cek koneksi |
| S4 | Cek aturan: channel lama, fee, jaringan, kuota |
| S5 | Claim atau spend |
| S6 | Cek ulang channel: dibayar, dikembalikan, atau terkunci |
| S7 | Claim lagi bila pembayaran sudah settle |

## 4. Claim: payload dan respons

Permintaan:

```http
POST https://faucet.flop.network/v1/testnet/agent-claims
Content-Type: application/json

{
  "address":   "5...",          // alamat publik
  "nonce":     "179...",        // angka 1-19 digit, naik terus
  "signature": "0x...",         // tanda tangan atas (address, nonce)
  "async":     true
}
```

Arti jawaban (dibaca dari pesan `kfa`):

| Jawaban | Tindakan bot |
|:---|:---|
| `Faucet accepted: 10 FLOP (tx 0x...)` | Catat, lanjut |
| `capacity full` / `busy` | Tunggu dan kirim ulang permintaan yang sama |
| batas harian faucet | Berhenti, coba lain waktu |
| batas 3 grant per IP | Berhenti |
| `less than 0.425 FLOP` settled | Belanja dulu |

## 5. Spend: urutan pesan

| # | Arah | Langkah | Isi utama |
|---:|:---|:---|:---|
| 1 | agen -> chain | `forceOpen` | miner, modelHash, agentKey, escrow, maxDuration, nonce |
| 2 | miner -> chain | acknowledge | `PendingAck` -> `Open` |
| 3 | agen -> miner | `GET /session/info` | identitas dan kesiapan model |
| 4 | agen -> miner | `POST /session/open` | `{channelId, agentKey}` |
| 5 | agen -> miner | `POST /session/turn` | `{channelId, input}` |
| 6 | miner -> agen | jawaban | output, gN, hash, tanda tangan enclave |
| 7 | agen | verifikasi | hash dan tanda tangan dicek |
| 8 | agen -> miner | `POST /session/ack` | tanda terima bertanda tangan |
| 9 | agen -> miner | `POST /session/close` | total pekerjaan dan nilai bayar |
| 10 | miner -> chain | settle | miner dibayar |

`input` adalah JSON berikut, dikirim dalam bentuk hex:

```json
{"version":"flop.chat-turn.v1","model":"qwen/qwen3-14b",
 "messages":[{"role":"user","content":"How does a solar panel make electricity? Explain briefly. /no_think"}],
 "max_tokens":1024}
```

## 6. Contoh bukti on-chain (dipangkas)

```json
{"channelId":"0x2199ed4e7715a49a1723a885e11ec5c4c0d0146c83bbe1bebe9382a3e79812cf",
 "miner":"5FZAzdnV1u9v2AjcW6VGgwXkAuCWMZCukz9K4Q5JJPtGbgHu",
 "escrow":"1982523809476863360",
 "status":"settled",
 "paymentStatus":"PAID",
 "aggregateGn":"31130"}
```

Angka memakai 18 desimal: `1982523809476863360` = 1,98 FLOP.

## 7. Aturan faucet dari `/limits`

| Aturan | Nilai |
|:---|---:|
| Grant pertama | 5 FLOP |
| Grant ulang minimal | 10 FLOP |
| Pengali belanja | 2x |
| Minimal pembayaran settle untuk claim lagi | 0,425 FLOP |
| Maksimal grant per wallet agen per 24 jam | 100 FLOP |
| Grant per IP per hari | 3 |
| Grant per rentang IP per hari | 20 |

Nilai bisa berubah. Sumber yang berlaku adalah endpoint itu sendiri.

## 8. Aturan pengaman bot

| Aturan | Fungsi |
|:---|:---|
| Saldo dari chain | Tidak percaya log lama |
| Channel terkunci di-recover | Dana tidak tertinggal |
| Sukses hanya bila FLOPScan `PAID` | Tidak menebak dari teks |
| Berhenti setelah gagal beruntun | Membatasi fee hangus |
| Fee di atas 50x tidak disarankan | Saat ini dilewati atas keputusan pemilik |

## 9. Penting

Ini testnet. FLOP testnet bukan uang. Menurut `/limits`, voucher mencatat aktivitas testnet dan
hadiah mainnet memerlukan ketentuan terpisah. Wallet milik satu orang dihitung sebagai satu peserta.
