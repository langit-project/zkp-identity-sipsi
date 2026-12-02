# Dokumentasi Komparatif Smart Contracts SIPSI ZKP Identity
**Jaringan: Polygon Mainnet (Chain ID 137)**

Dokumen ini menyajikan pemetaan objektif seluruh smart contract ZKP yang tersedia di workspace dan remote repository (`sync/vps-production`), membandingkan arsitektur verifikasi, status on-chain, serta karakteristik masing-masing tanpa asumsi hierarki versi.

---

## 1. Pemetaan Akun Admin (Signer)

- **Admin Wallet:** [`0x1082f6bF761FCe2B585A87a7E787123aD3D5F8a3`](https://polygonscan.com/address/0x1082f6bF761FCe2B585A87a7E787123aD3D5F8a3)
- **Tipe:** EOA (Dompet Backend)
- **Status On-Chain:** 
  - Memiliki hak akses `onlyAdmin` pada **semua** contract Merkle ZKP (`0xE11Ce...`, `0x793F...`, `0x7f69...`, `0xf0f4...`).
  - Memiliki role `SUPER_ADMIN`, `ADMIN`, `PANTERA`, dan `MAJELIS` pada smart contract Sengketa (`0x34EE...`).
- **Riwayat Nonce / Transaksi:** 421 transaksi di Polygon Mainnet.

---

## 2. Tabel Komparasi Smart Contracts Merkle ZKP

| No | Contract Address | File ABI / Build yang Cocok | Model Parameter `verifyIdentity` | Data On-Chain (Approved) | Merkle Root On-Chain | Catatan Penggunaan |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- |
| **A** | [`0xE11Ce1d593af1CF7AA1Ac1bcccA696b58b25fE10`](https://polygonscan.com/address/0xE11Ce1d593af1CF7AA1Ac1bcccA696b58b25fE10) | `IdentityMerkleZKPv0.5.json` (Exact 100%) | `(a, b, c, bytes32 leaf)` | **0** | `0x1bb68d0f0609ceac7c9f8cabd6c373abf5d9875d18ac6f508a7905ad1468350b` | State bersih (clean), memiliki getter `viewLeaf(index)` & `totalLeaves()`. |
| **B** | [`0x793Ff93EeC33ca8D8b4eE230b6941F0b5Ce0465e`](https://polygonscan.com/address/0x793Ff93EeC33ca8D8b4eE230b6941F0b5Ce0465e) | `IdentityMerkleZKP.json` | `(a, b, c, bytes32 merkleRoot)` | **3** | `0x0b8ce1d5b436551626a3a5a5263ceae806e2f8c33a550c7e4898e34251e391fd` | Terbukti aktif di branch `sync/vps-production`, menerima transaksi `Verify Identity` & `Update Merkle Root` hingga 03 Juni 2026. |
| **C** | [`0x7f6979426Bf7eBcA11C81025359D123b8B9C5Baf`](https://polygonscan.com/address/0x7f6979426Bf7eBcA11C81025359D123b8B9C5Baf) | `IdentityMerkleZKP.json` | `(a, b, c, bytes32 merkleRoot)` | **391** | `0x2ac176f8117eb6413263a8872b27d34c771a49482f3ad3b3d29af095af151409` | Menerima transaksi `Update Merkle Root` & `Verify Identity` (Februari 2026, 391 data). |
| **D** | [`0xf0f4C67E51A611180D4f1C82008f3dC494989083`](https://polygonscan.com/address/0xf0f4C67E51A611180D4f1C82008f3dC494989083) | `IdentityMerkleZKP.json` | `(a, b, c, bytes32 merkleRoot)` | **10** | `0x12d8d1031c7a4b4a2d5d378892c8a1be21435cc0c5c0d1a043803316f3337c73` | Kumpulan 10 data approved identities (Desember 2025). |

---

## 3. Komparasi Smart Contracts Identity Non-Merkle & Sengketa

| No | Contract Address | File ABI / Build yang Cocok | Tipe / Method Transaksi |
| :-: | :--- | :--- | :--- |
| **1** | [`0xe6061D411fA47Af77bD48EFB84A85775c426536f`](https://polygonscan.com/address/0xe6061D411fA47Af77bD48EFB84A85775c426536f) | Variant Build Bytecode (3,016 chars) | Identity Single User Proof |
| **2** | [`0xF99024c6E16c2dCCA305DAF4406b17D93F22a72f`](https://polygonscan.com/address/0xF99024c6E16c2dCCA305DAF4406b17D93F22a72f) | `IdentityZKP.json` (Exact 100%) | `submitHashByUser`, `approveIdentity`, `submitProof` |
| **3** | [`0x34EE74C8FD0Eb8aeDA39b91fB66c6600a61cb9Cb`](https://polygonscan.com/address/0x34EE74C8FD0Eb8aeDA39b91fB66c6600a61cb9Cb) | `SengketaContract.json` (Sengketa Module) | `pembuatanSidangPemeriksaanAwal`, `menerimaSengketa`, dll. |

---

## 4. Riwayat Interaksi Transaksi Akun Admin (On-Chain Audit)

Dari total 421 transaksi yang dilakukan oleh akun Admin (`0x1082...F8a3`), ditemukan transaksi pemanggilan method sebagai berikut:

1. **Ke Merkle ZKP `0x793Ff93EeC33ca8D8b4eE230b6941F0b5Ce0465e`:**
   - Method: `Verify Identity` (Terakhir: **03 Juni 2026, 10:44 UTC**)
   - Method: `Update Merkle Root With Identities` (Terakhir: **03 Juni 2026, 09:31 UTC**)
2. **Ke Merkle ZKP `0x7f6979426Bf7eBcA11C81025359D123b8B9C5Baf`:**
   - Method: `Verify Identity` (Terakhir: **12 Februari 2026, 05:10 UTC**)
   - Method: `Update Merkle Root With Identities` (Terakhir: **12 Februari 2026, 03:16 UTC**)
3. **Ke Sengketa Backend `0x34EE74C8FD0Eb8aeDA39b91fB66c6600a61cb9Cb`:**
   - Method: `Pembuatan Sidang...` (Terakhir: **03 Juni 2026, 07:44 UTC**)
4. **Ke Merkle ZKP `0xE11Ce1d593af1CF7AA1Ac1bcccA696b58b25fE10`:**
   - Transaksi: Deployment Contract (Fresh state, belum pernah dipanggil transaksi update/verify).

> [!NOTE]
> **Kesimpulan Interaksi:**
> Admin wallet menggunakan private key yang sama untuk mengeksekusi method di smart contract **ZKP Identity** (`Verify Identity` & `Update Merkle Root`) dan smart contract **Sengketa** (`Pembuatan Sidang...`). Tidak ada contract asing di luar daftar di atas yang berinteraksi dengan method tersebut.

---

## 5. Ringkasan Konfigurasi RPC

- **RPC Polygon Mainnet Aktif:** `https://polygon-bor-rpc.publicnode.com` *(Tanpa batasan API key)*
- **RPC Alternatif:** `https://1rpc.io/matic`
