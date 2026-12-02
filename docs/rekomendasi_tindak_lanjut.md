# Rekomendasi Alokasi & Rencana Tindak Lanjut Smart Contracts SIPSI ZKP

Berdasarkan hasil audit on-chain Polygonscan, komparasi bytecode artifact, dan penelusuran snapshot VPS production (`sync/vps-production`), berikut adalah rekomendasi strategis untuk alokasi contract, penyesuaian kode, serta langkah operasionalnya:

---

## 1. Rekomendasi Alokasi Smart Contract

### Opsi A: Sinkronisasi Penuh dengan Server VPS Saat Ini (Jangka Pendek / Stabil Cepat)
Jika target Anda adalah **menyamakan backend lokal/docker agar langsung kompatibel 100% dengan VPS production yang sedang berjalan saat ini**:
- **Gunakan Contract:** `0x793Ff93EeC33ca8D8b4eE230b6941F0b5Ce0465e`
- **ABI File:** `IdentityMerkleZKP.json`
- **Kelebihan:** 
  - Tidak perlu migrasi data di VPS.
  - Snapshot data user & Merkle root (`0x0b8ce1d5...`) di `data/merkle_tree.json` sudah langsung cocok dengan on-chain.
  - Endpoint `getContractInfo()` bawaan controller lama dapat berjalan normal.

---

### Opsi B: Mengadopsi Arsitektur Baru (Model `leaf` - Jangka Panjang / Produksi Ideal)
Jika target Anda adalah **menerapkan arsitektur verifikasi yang lebih aman (double-layer check on-chain per leaf) dan memulai state bersih**:
- **Gunakan Contract:** `0xE11Ce1d593af1CF7AA1Ac1bcccA696b58b25fE10`
- **ABI File:** `IdentityMerkleZKPv0.5.json`
- **Kelebihan:**
  - Status contract masih bersih (**0 approved data**), ideal untuk peluncuran resmi data riil tanpa tercampur data uji coba.
  - Memiliki fungsi `viewLeaf(index)` dan `totalLeaves()`, mempermudah audit traversal tree.
  - Memvalidasi whitelist identitas secara on-chain (`approvedIdentities[leaf] == true`) sebelum memverifikasi Groth16 proof.

---

## 2. Checklist Penyesuaian Teknis (Code & Config)

Agar sistem tidak mengalami error `Contract failed to load` atau `cannot start up`, lakukan checklist berikut sesuai opsi yang Anda pilih:

### Jika Memilih Opsi A (Mengikuti VPS Lama `0x793F...`):
1. **File `.env`:**
   ```env
   MERKLE_ZKP_CONTRACT_ADDRESS=0x793Ff93EeC33ca8D8b4eE230b6941F0b5Ce0465e
   POLYGON_MAINNET_RPC_URL=https://polygon-bor-rpc.publicnode.com
   ```
2. **File `merkleZkpContract.js`:**
   Tetap me-require `IdentityMerkleZKP.json`.

---

### Jika Memilih Opsi B (Arsitektur Baru Model Leaf `0xE11C...`):
1. **File `.env`:**
   ```env
   MERKLE_ZKP_CONTRACT_ADDRESS=0xE11Ce1d593af1CF7AA1Ac1bcccA696b58b25fE10
   POLYGON_MAINNET_RPC_URL=https://polygon-bor-rpc.publicnode.com
   ```
2. **File `merkleZkpContract.js`:**
   Arahkan ABI ke `IdentityMerkleZKPv0.5.json` dan ekspor method `viewLeaf` serta `totalLeaves`.
3. **Data Lokal:**
   Kosongkan/reset `data/merkle_tree.json` dan `data/merkle_users.json` agar sinkron dengan state awal contract di blockchain.

---

## 3. Rekomendasi Alur Tindak Lanjut

1. **Konfirmasi Pilihan:** Tentukan apakah ingin menggunakan **Opsi A (Sinkron VPS Lama)** atau **Opsi B (Upgrade Arsitektur Baru)**.
2. **Eksekusi Penyesuaian:** Saya akan membantu menerapkan konfigurasi `.env` dan penyesuaian ABI loader di `merkleZkpContract.js` sesuai opsi yang Anda pilih.
3. **Uji Coba:** Menjalankan script test flow (`node scripts/debug/zkpTestFlow.js` atau curl status) untuk memastikan provider RPC dan contract terpanggil lancar tanpa error.
