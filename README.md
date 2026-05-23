<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dark Shadow Fixed Price POS</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html5-qrcode/2.3.8/html5-qrcode.min.js"></script>
    <style>
        :root {
            --bg-color: #0b0c10;
            --card-bg: #151a21;
            --neon-red: #ff0055;
            --neon-green: #00ffcc;
            --text-main: #ffffff;
            --text-muted: #9aa0a6;
        }

        body {
            font-family: 'Segoe UI', Roboto, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        header {
            width: 100%;
            padding: 15px 0;
            text-align: center;
            background: #11141a;
            border-bottom: 2px solid var(--neon-red);
        }

        header h1 { font-size: 20px; font-weight: 900; color: var(--neon-red); margin: 0; }
        header p { font-size: 11px; color: var(--text-muted); margin: 5px 0 0 0; }

        .container {
            width: 100%;
            max-width: 800px;
            padding: 20px;
            box-sizing: border-box;
        }

        .btn-init {
            background: linear-gradient(135deg, var(--neon-red), #b3003b);
            color: #fff; border: none; padding: 14px; font-size: 16px;
            font-weight: bold; border-radius: 10px; cursor: pointer; width: 100%;
            box-shadow: 0 5px 20px rgba(255, 0, 85, 0.4); margin-bottom: 15px;
        }

        .scanner-container {
            position: relative; width: 100%; max-width: 400px; height: 220px;
            background: #000; border-radius: 16px; overflow: hidden;
            border: 2px solid #222b35; margin: 0 auto 20px auto; display: none;
        }

        #camera-view { width: 100%; height: 100%; object-fit: cover; }

        .table-wrapper {
            background-color: var(--card-bg);
            border-radius: 12px; padding: 15px;
            border: 1px solid #222b35; overflow-x: auto;
            box-shadow: 0 8px 25px rgba(0,0,0,0.4);
        }

        .table-wrapper h3 { margin-top: 0; color: var(--neon-green); font-size: 16px; }

        table { width: 100%; border-collapse: collapse; text-align: left; font-size: 14px; }
        th { background-color: #1c232d; color: var(--neon-green); padding: 12px; border-bottom: 2px solid #222b35; }
        td { padding: 12px; border-bottom: 1px solid #222b35; color: #fff; }
        tr:hover { background-color: #1a212a; }

        .total-box {
            display: flex; justify-content: space-between; align-items: center;
            margin-top: 15px; padding-top: 15px; border-top: 2px dashed #222b35;
            font-size: 18px; font-weight: bold;
        }
        .total-harga { color: var(--neon-green); font-family: monospace; }
    </style>
</head>
<body>

    <header>
        <h1>DARK SHADOW POS - FIXED PRICE SYSTEM</h1>
        <p>Database Harga Riil Toko Mandiri • Aktif, Bngst!</p>
    </header>

    <div class="container">
        <button class="btn-init" id="startBtn">BUKA KAMERA KASIR</button>

        <div class="scanner-container" id="scannerZone">
            <div id="camera-view"></div>
        </div>

        <div class="table-wrapper">
            <h3>🛒 DAFTAR BELANJAAN</h3>
            <table>
                <thead>
                    <tr>
                        <th style="width: 5%;">No</th>
                        <th style="width: 45%;">Nama Produk</th>
                        <th style="width: 10%; text-align: center;">Jumlah</th>
                        <th style="width: 20%;">Harga Satuan</th>
                        <th style="width: 20%;">Harga Akhir</th>
                    </tr>
                </thead>
                <tbody id="kasirTableBody">
                    <tr id="emptyRow"><td colspan="5" style="text-align: center; color: var(--text-muted);">Belum ada barang yang di-scan.</td></tr>
                </tbody>
            </table>

            <div class="total-box">
                <span>TOTAL BELANJA:</span>
                <span class="total-harga" id="grandTotal">Rp 0</span>
            </div>
        </div>
    </div>

    <script>
        // =========================================================================
        // TEMPAT ATUR HARGA TOKO LU, TAI!
        // Salin nomor barcode asli barang (13 angka biasanya), lalu set harganya di sini.
        // =========================================================================
        const DATABASE_HARGA_LOKAL = {
            "8992761111111": 3500,  // Contoh Barcode Indomie Goreng, harganya Rp 3.500
            "8999999190724": 4000,  // Contoh Barcode Aqua Botol, harganya Rp 4.000
            "8992696404456": 12000, // Contoh Barcode Pringles, harganya Rp 12.000
            "00123456": 30000,       // Jasa Desain Logo Wisz, Rp 30.000
            "252525": 25000         // Infografis / Poster, Rp 25.000
        };

        let html5QrCode;
        let keranjang = []; 
        let scanCooldown = false;

        document.getElementById('startBtn').addEventListener('click', function() {
            this.style.display = 'none';
            document.getElementById('scannerZone').style.display = 'block';
            
            html5QrCode = new Html5Qrcode("camera-view");
            const config = {
                fps: 24,
                qrbox: (width, height) => { return { width: Math.floor(width * 0.8), height: Math.floor(height * 0.6) }; },
                videoConstraints: { facingMode: "environment", width: { ideal: 1280 }, height: { ideal: 720 } }
            };

            html5QrCode.start({ facingMode: "environment" }, config, onScanSuccess)
            .catch(err => alert("Gagal akses kamera! Wajib HTTPS, bngst!"));
        });

        function onScanSuccess(decodedText, decodedResult) {
            if (scanCooldown) return;
            scanCooldown = true;
            setTimeout(() => { scanCooldown = false; }, 2000); // Cooldown 2 detik

            // 1. Cek dulu apakah barcodenya ada di daftar harga lokal lu
            let hargaToko = DATABASE_HARGA_LOKAL[decodedText];
            
            // Kalau barcode kagak lu daftarin di atas, kasih harga default (misal Rp 5.000)
            if (hargaToko === undefined) {
                hargaToko = 5000; 
            }

            // 2. Ambil nama produknya dari internet secara otomatis
            fetch(`https://world.openfoodfacts.org/api/v0/product/${decodedText}.json`)
                .then(res => res.json())
                .then(data => {
                    let namaBarang = "Barang Umum (" + decodedText + ")";
                    if (data.status === 1 && data.product.product_name) {
                        namaBarang = data.product.product_name;
                    }
                    tambahKeTabel(decodedText, namaBarang, hargaToko);
                })
                .catch(err => {
                    tambahKeTabel(decodedText, "Produk Lokal / Offline", hargaToko);
                });
        }

        function tambahKeTabel(barcode, nama, harga) {
            let barangAda = keranjang.find(item => item.barcode === barcode);

            if (barangAda) {
                barangAda.jumlah += 1;
                barangAda.hargaAkhir = barangAda.jumlah * barangAda.hargaSatuan;
            } else {
                keranjang.push({
                    barcode: barcode,
                    nama: nama,
                    jumlah: 1,
                    hargaSatuan: harga,
                    hargaAkhir: harga
                });
            }
            renderTabel();
        }

        function renderTabel() {
            const tbody = document.getElementById("kasirTableBody");
            tbody.innerHTML = "";

            if (keranjang.length === 0) {
                tbody.innerHTML = `<tr id="emptyRow"><td colspan="5" style="text-align: center; color: var(--text-muted);">Belum ada barang yang di-scan.</td></tr>`;
                document.getElementById("grandTotal").innerText = "Rp 0";
                return;
            }

            let totalBelanja = 0;
            keranjang.forEach((item, index) => {
                totalBelanja += item.hargaAkhir;
                let row = `<tr>
                    <td>${index + 1}</td>
                    <td style="font-weight: 600;">${item.nama}</td>
                    <td style="text-align: center; font-family: monospace;">${item.jumlah}</td>
                    <td>Rp ${item.hargaSatuan.toLocaleString('id-ID')}</td>
                    <td style="color: var(--neon-green); font-weight: bold;">Rp ${item.hargaAkhir.toLocaleString('id-ID')}</td>
                </tr>`;
                tbody.innerHTML += row;
            });

            document.getElementById("grandTotal").innerText = "Rp " + totalBelanja.toLocaleString('id-ID');
        }
    </script>
</body>
</html>
