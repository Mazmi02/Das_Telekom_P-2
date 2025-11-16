<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Kepanjangan Dari GUI (Graphical User Interface)?", "id": "Graphical User Interface." },
  { "en": "Apa Itu GUI (Graphical User Interface)?", "id": "Antarmuka Berbasis Grafis." },
  { "en": "Apa Itu Mode User EXEC (Cisco)?", "id": "Mode CLI Terbatas (User)." },
  { "en": "Apa Itu Mode Privileged EXEC (Cisco)?", "id": "Mode CLI Penuh (Enable)." },
  { "en": "Apa Itu Mode Global Configuration (Cisco)?", "id": "Mode Konfigurasi Perangkat Global." },
  { "en": "Apa Itu Mode Interface Configuration (Cisco)?", "id": "Mode Konfigurasi Port Spesifik." },
  { "en": "Apa Itu Running Configuration?", "id": "Konfigurasi Aktif Saat Ini (RAM)." },
  { "en": "Apa Itu Startup Configuration?", "id": "Konfigurasi Tersimpan (NVRAM)." },
  { "en": "Apa Kepanjangan Dari RAM (Random Access Memory)?", "id": "Random Access Memory." },
  { "en": "Apa Kepanjangan Dari NVRAM (Non-Volatile Random Access Memory)?", "id": "Non-Volatile Random Access Memory." },
  { "en": "Perintah Apa Menyimpan Konfigurasi (Cisco)?", "id": "Copy Running-Config Startup-Config." },
  { "en": "Apa Itu ROM (Read-Only Memory)?", "id": "Memori Simpan Bootstrap." },
  { "en": "Apa Itu Bootstrap?", "id": "Program Awal Pemuatan IOS." },
  { "en": "Apa Itu POST (Power-On Self-Test)?", "id": "Tes Perangkat Keras Saat Booting." },
  { "en": "Apa Kepanjangan Dari POST (Power-On Self-Test)?", "id": "Power-On Self-Test." },
  { "en": "Apa Itu Configuration Register?", "id": "Mengatur Proses Booting Router Cisco." },
  { "en": "Apa Itu ROM Monitor (ROMMON)?", "id": "Mode Pemulihan Dasar (Cisco)." },
  { "en": "Apa Itu Cisco Discovery Protocol (CDP)?", "id": "Protokol Penemuan Perangkat Cisco (L2)." },
  { "en": "Apa Kepanjangan Dari CDP (Cisco Discovery Protocol)?", "id": "Cisco Discovery Protocol." },
  { "en": "Apa Itu Link Layer Discovery Protocol (LLDP)?", "id": "Protokol Penemuan Perangkat Standar (L2)." },
  { "en": "Apa Kepanjangan Dari LLDP (Link Layer Discovery Protocol)?", "id": "Link Layer Discovery Protocol." },
  { "en": "Apa Beda CDP (Cisco Discovery Protocol) Dan LLDP (Link Layer Discovery Protocol)?", "id": "CDP Milik Cisco, LLDP Standar." },
  { "en": "Apa Kepanjangan Dari LLDP-MED (LLDP-Media Endpoint Discovery)?", "id": "LLDP-Media Endpoint Discovery." },
  { "en": "Apa Itu LLDP-MED (LLDP-Media Endpoint Discovery)?", "id": "Ekstensi LLDP Untuk Perangkat Media." },
  { "en": "Apa Kepanjangan Dari EAP (Extensible Authentication Protocol) Over LAN (EAPOL)?", "id": "Extensible Authentication Protocol Over LAN." },
  { "en": "Apa Itu EAPOL (EAP Over LAN)?", "id": "Protokol Transport EAP Di Jaringan LAN." },
  { "en": "Apa Itu Network Access Control (NAC)?", "id": "Solusi Keamanan Kontrol Akses Jaringan." },
  { "en": "Apa Kepanjangan Dari NAC (Network Access Control)?", "id": "Network Access Control." },
  { "en": "Apa Fungsi NAC (Network Access Control)?", "id": "Memverifikasi Kepatuhan Keamanan Perangkat." },
  { "en": "Apa Itu Posture Assessment (NAC)?", "id": "Pemeriksaan Status Keamanan Perangkat." },
  { "en": "Apa Itu Remediation (NAC)?", "id": "Proses Perbaikan Perangkat (Karantina)." },
  { "en": "Apa Itu Guest VLAN?", "id": "VLAN Khusus Tamu Akses Terbatas." },
  { "en": "Apa Itu Black Hole VLAN?", "id": "VLAN Membuang Semua Trafik (Keamanan)." },
  { "en": "Apa Itu Native VLAN?", "id": "VLAN Tanpa Tag Pada Trunk Port." },
  { "en": "Apa Itu VLAN 1?", "id": "Native VLAN Default Cisco." },
  { "en": "Apa Itu Voice VLAN?", "id": "VLAN Khusus Trafik Suara (VoIP)." },
  { "en": "Mengapa Voice VLAN Diperlukan?", "id": "Prioritas QoS Untuk Suara." },
  { "en": "Apa Kepanjangan Dari DTP (Dynamic Trunking Protocol)?", "id": "Dynamic Trunking Protocol." },
  { "en": "Apa Fungsi DTP (Dynamic Trunking Protocol)?", "id": "Negosiasi Mode Trunking Otomatis (Cisco)." },
  { "en": "Apa Itu Mode DTP (Dynamic Trunking Protocol) 'Dynamic Auto'?", "id": "Pasif, Menunggu Tawaran Trunk." },
  { "en": "Apa Itu Mode DTP (Dynamic Trunking Protocol) 'Dynamic Desirable'?", "id": "Aktif, Mengajak Menjadi Trunk." },
  { "en": "Apa Itu Mode DTP (Dynamic Trunking Protocol) 'Trunk'?", "id": "Mode Trunking Permanen." },
  { "en": "Apa Itu Mode DTP (Dynamic Trunking Protocol) 'Access'?", "id": "Mode Akses Permanen." },
  { "en": "Apa Itu VLAN Pruning?", "id": "Membatasi Penyebaran Trafik VLAN." },
  { "en": "Apa Keuntungan VLAN Pruning?", "id": "Mengurangi Trafik Broadcast Tidak Perlu." },
  { "en": "Apa Fungsi VTP (VLAN Trunking Protocol)?", "id": "Manajemen Database VLAN Terpusat (Cisco)." },
  { "en": "Apa Itu Mode VTP (VLAN Trunking Protocol) Server?", "id": "Membuat, Mengubah, Menghapus VLAN." },
  { "en": "Apa Itu Mode VTP (VLAN Trunking Protocol) Client?", "id": "Menerima, Meneruskan Database VLAN." },
  { "en": "Apa Itu Mode VTP (VLAN Trunking Protocol) Transparent?", "id": "Mengabaikan Database, Meneruskan Update." },
  { "en": "Apa Itu VTP (VLAN Trunking Protocol) Domain?", "id": "Nama Grup Switch VTP." },
  { "en": "Apa Itu VTP (VLAN Trunking Protocol) Revision Number?", "id": "Nomor Revisi Database VLAN." },
  { "en": "Apa Itu VTP (VLAN Trunking Protocol) Pruning?", "id": "Menggunakan VTP Mengoptimalkan Trafik." },
  { "en": "Apa Itu Root Bridge (STP)?", "id": "Switch Referensi Utama STP." },
  { "en": "Bagaimana Root Bridge Dipilih?", "id": "Bridge ID (Prioritas MAC) Terendah." },
  { "en": "Apa Itu Bridge ID (BID)?", "id": "Kombinasi Prioritas Bridge MAC Address." },
  { "en": "Apa Itu Root Port (STP)?", "id": "Port Menuju Root Bridge (Tercepat)." },
  { "en": "Apa Itu Designated Port (STP)?", "id": "Port Meneruskan Trafik Segmen LAN." },
  { "en": "Apa Itu Non-Designated Port (STP)?", "id": "Port Diblokir (Mencegah Loop)." },
  { "en": "Apa Itu Port State (STP) Blocking?", "id": "Port Diblokir (Tidak Meneruskan Data)." },
  { "en": "Apa Itu Port State (STP) Listening?", "id": "Mendengarkan BPDU (Membangun Topologi)." },
  { "en": "Apa Itu Port State (STP) Learning?", "id": "Mempelajari Alamat MAC Address." },
  { "en": "Apa Itu Port State (STP) Forwarding?", "id": "Port Aktif Meneruskan Data." },
  { "en": "Apa Itu Port State (STP) Disabled?", "id": "Port Dimatikan Administrator." },
  { "en": "Apa Kepanjangan Dari BPDU (Bridge Protocol Data Unit)?", "id": "Bridge Protocol Data Unit." },
  { "en": "Apa Fungsi BPDU (Bridge Protocol Data Unit)?", "id": "Pesan Komunikasi Antar Switch STP." },
  { "en": "Apa Itu Configuration BPDU (Bridge Protocol Data Unit)?", "id": "BPDU Dikirim Oleh Root Bridge." },
  { "en": "Apa Itu TCN (Topology Change Notification) BPDU?", "id": "BPDU Menginformasikan Perubahan Topologi." },
  { "en": "Apa Itu Hello Time (STP)?", "id": "Interval Pengiriman BPDU." },
  { "en": "Apa Itu Max Age (STP)?", "id": "Waktu Port Menunggu BPDU." },
  { "en": "Apa Itu Forward Delay (STP)?", "id": "Waktu Transisi Listening Learning." },
  { "en": "Apa Kepanjangan Dari PVST+ (Per-VLAN Spanning Tree Plus)?", "id": "Per-VLAN Spanning Tree Plus." },
  { "en": "Apa Itu PVST+ (Per-VLAN Spanning Tree Plus)?", "id": "STP Berjalan Per VLAN (Cisco)." },
  { "en": "Apa Kepanjangan Dari RPVST+ (Rapid Per-VLAN Spanning Tree Plus)?", "id": "Rapid Per-VLAN Spanning Tree Plus." },
  { "en": "Apa Itu RPVST+ (Rapid Per-VLAN Spanning Tree Plus)?", "id": "RSTP Berjalan Per VLAN (Cisco)." },
  { "en": "Apa Kepanjangan Dari MSTP (Multiple Spanning Tree Protocol)?", "id": "Multiple Spanning Tree Protocol." },
  { "en": "Apa Itu MSTP (Multiple Spanning Tree Protocol)?", "id": "STP Mengelompokkan VLAN (Instance)." },
  { "en": "Apa Itu PortFast?", "id": "Fitur STP (Percepat Port Akses)." },
  { "en": "Dimana PortFast Diaktifkan?", "id": "Port Terhubung Ke End Device." },
  { "en": "Apa Itu BPDU (Bridge Protocol Data Unit) Guard?", "id": "Fitur Keamanan (Blokir Port Terima BPDU)." },
  { "en": "Dimana BPDU (Bridge Protocol Data Unit) Guard Digunakan?", "id": "Port PortFast (Keamanan)." },
  { "en": "Apa Itu BPDU (Bridge Protocol Data Unit) Filter?", "id": "Fitur Mengabaikan BPDU (Masuk Keluar)." },
  { "en": "Apa Itu Root Guard?", "id": "Fitur Keamanan (Mencegah Port Jadi Root)." },
  { "en": "Apa Itu Loop Guard?", "id": "Fitur Keamanan (Mencegah Loop Akibat BPDU)." },
  { "en": "Apa Itu UDLD (UniDirectional Link Detection)?", "id": "Deteksi Link Satu Arah." },
  { "en": "Apa Kepanjangan Dari UDLD (UniDirectional Link Detection)?", "id": "UniDirectional Link Detection." },
  { "en": "Apa Itu Layer 3 Routing?", "id": "Proses Meneruskan Paket Antar Jaringan." },
  { "en": "Apa Itu Router on a Stick?", "id": "Satu Router Melakukan Inter-VLAN Routing." },
  { "en": "Apa Itu Sub-Interface?", "id": "Interface Virtual Pada Interface Fisik." },
  { "en": "Apa Fungsi Sub-Interface?", "id": "Inter-VLAN Routing (Router on a Stick)." },
  { "en": "Apa Itu Switched Virtual Interface (SVI)?", "id": "Interface VLAN Virtual (Switch L3)." },
  { "en": "Apa Kepanjangan Dari SVI (Switched Virtual Interface)?", "id": "Switched Virtual Interface." },
  { "en": "Apa Itu Routed Port (Switch L3)?", "id": "Port Fisik Berfungsi Seperti Router." },
  { "en": "Perintah Apa Mengubah Port (L3 Switch)?", "id": "No Switchport." },
  { "en": "Apa Itu Floating Static Route?", "id": "Rute Statis Cadangan (AD Tinggi)." },
  { "en": "Apa Itu Recursive Static Route?", "id": "Rute Statis (Next Hop Dicari Lagi)." },
  { "en": "Apa Itu Default Route?", "id": "Rute Tujuan Jaringan Tidak Dikenal." },
  { "en": "Bagaimana Notasi Default Route?", "id": "0.0.0.0 0.0.0.0." },
  { "en": "Apa Itu Quad Zero Route?", "id": "Nama Lain Default Route." },
  { "en": "Apa Itu Administrative Distance (AD) Terendah?", "id": "0 (Connected Interface)." },
  { "en": "Berapa AD (Administrative Distance) Static Route?", "id": "1 (Satu)." },
  { "en": "Berapa AD (Administrative Distance) EIGRP (Internal)?", "id": "90 (Sembilan Puluh)." },
  { "en": "Berapa AD (Administrative Distance) OSPF?", "id": "110 (Seratus Sepuluh)." },
  { "en": "Berapa AD (Administrative Distance) RIP?", "id": "120 (Seratus Dua Puluh)." },
  { "en": "Berapa AD (Administrative Distance) eBGP?", "id": "20 (Dua Puluh)." },
  { "en": "Berapa AD (Administrative Distance) iBGP?", "id": "200 (Dua Ratus)." },
  { "en": "Batas Hop Count RIP (Routing Information Protocol)?", "id": "15 (Lima Belas Hop)." },
  { "en": "Apa Itu Metrik 16 (RIP)?", "id": "Jaringan Dianggap Tidak Terjangkau." },
  { "en": "Apa Kepanjangan Dari RIPv1 (Routing Information Protocol version 1)?", "id": "Routing Information Protocol version 1." },
  { "en": "Apa Sifat RIPv1 (Routing Information Protocol version 1)?", "id": "Classful, Broadcast." },
  { "en": "Apa Kepanjangan Dari RIPv2 (Routing Information Protocol version 2)?", "id": "Routing Information Protocol version 2." },
  { "en": "Apa Sifat RIPv2 (Routing Information Protocol version 2)?", "id": "Classless, Multicast." },
  { "en": "Apa Kepanjangan Dari VLSM (Variable Length Subnet Masking)?", "id": "Variable Length Subnet Masking." },
  { "en": "Apa Itu Protokol Classful?", "id": "Protokol Tidak Mengirim Subnet Mask." },
  { "en": "Apa Itu Protokol Classless?", "id": "Protokol Mengirim Subnet Mask (VLSM)." },
  { "en": "Apa Itu Auto-Summary (Routing)?", "id": "Meringkas Rute Otomatis (Classful)." },
  { "en": "Apa Itu Manual Summary (Routing)?", "id": "Meringkas Rute Manual (Agregasi)." },
  { "en": "Apa Itu Passive Interface?", "id": "Interface Tidak Mengirim Update Routing." },
  { "en": "Tujuan Passive Interface?", "id": "Keamanan, Efisiensi Bandwidth." },
  { "en": "Apa Itu Split Horizon?", "id": "Mencegah Rute Dipelajari Kembali." },
  { "en": "Apa Itu Route Poisoning?", "id": "Mengumumkan Rute Gagal (Metrik Tak Terhingga)." },
  { "en": "Apa Itu Poison Reverse?", "id": "Kombinasi Route Poisoning Split Horizon." },
  { "en": "Apa Itu Holddown Timer (RIP)?", "id": "Waktu Mengabaikan Rute (Mencegah Loop)." },
  { "en": "Metrik Apa Digunakan EIGRP (Enhanced Interior Gateway Routing Protocol)?", "id": "Komposit (Bandwidth, Delay)." },
  { "en": "Apa Kepanjangan Dari DUAL (Diffusing Update Algorithm)?", "id": "Diffusing Update Algorithm." },
  { "en": "Apa Fungsi DUAL (Diffusing Update Algorithm)?", "id": "Algoritma EIGRP Mencari Jalur." },
  { "en": "Apa Itu Feasible Successor (EIGRP)?", "id": "Jalur Cadangan Bebas Loop (Backup)." },
  { "en": "Apa Itu Successor (EIGRP)?", "id": "Jalur Terbaik Menuju Tujuan." },
  { "en": "Apa Itu Feasible Distance (FD)?", "id": "Metrik Terendah Ke Tujuan (Successor)." },
  { "en": "Apa Itu Advertised Distance (AD) EIGRP?", "id": "Metrik Dilaporkan Tetangga Ke Tujuan." },
  { "en": "Apa Itu Feasibility Condition (EIGRP)?", "id": "Syarat Menjadi Feasible Successor." },
  { "en": "Apa Syarat Feasibility Condition (EIGRP)?", "id": "AD (Advertised Distance) Kurang Dari FD (Feasible Distance)." },
  { "en": "Apa Itu EIGRP (Enhanced Interior Gateway Routing Protocol) Hello Packet?", "id": "Pesan Menjaga Hubungan Tetangga." },
  { "en": "Apa Itu EIGRP (Enhanced Interior Gateway Routing Protocol) Update Packet?", "id": "Pesan Mengirim Informasi Rute." },
  { "en": "Apa Itu EIGRP (Enhanced Interior Gateway Routing Protocol) Query Packet?", "id": "Pesan Mencari Rute Alternatif." },
  { "en": "Apa Itu EIGRP (Enhanced Interior Gateway Routing Protocol) Reply Packet?", "id": "Pesan Balasan Query." },
  { "en": "Apa Itu EK (Enhanced Interior Gateway Routing Protocol) ACK (Acknowledgement) Packet?", "id": "Pesan Konfirmasi (RTP)." },
  { "en": "Protokol Transport Apa Digunakan EIGRP?", "id": "RTP (Reliable Transport Protocol)." },
  { "en": "Apa Kepanjangan Dari RTP (Reliable Transport Protocol)?", "id": "Reliable Transport Protocol." },
  { "en": "Apa Itu EIGRP (Enhanced Interior Gateway Routing Protocol) Autonomous System (AS)?", "id": "Nomor Identifikasi Grup Router EIGRP." },
  { "en": "Apa Itu EIGRP (Enhanced Interior Gateway Routing Protocol) Stub Routing?", "id": "Fitur Router Tepi (Efisiensi)." },
  { "en": "Apa Itu Variance (EIGRP)?", "id": "Fitur Load Balancing (Jalur Tak Sama)." },
  { "en": "MetK Apa Digunakan OSPF (Open Shortest Path First)?", "id": "Cost (Berdasarkan Bandwidth)." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Hello Packet?", "id": "Pesan Menjaga Hubungan Tetangga." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Router ID?", "id": "Identitas Unik Router OSPF." },
  { "en": "Bagaimana Router ID OSPF Dipilih?", "id": "Tertinggi Loopback, Tertinggi Interface Fisik." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Adjacency?", "id": "Hubungan Penuh Antar Tetangga OSPF." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Area?", "id": "Pembagian Jaringan OSPF (Skalabilitas)." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Area 0?", "id": "Area Backbone Utama." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Backbone Area?", "id": "Nama Lain Area 0." },
  { "en": "Apa Itu ABR (Area Border Router)?", "id": "Router Penghubung Area 0 Area Lain." },
  { "en": "Apa Kepanjangan Dari ABR (Area Border Router)?", "id": "Area Border Router." },
  { "en": "Apa Itu ASBR (Autonomous System Boundary Router)?", "id": "Router Penghubung OSPF Jaringan Eksternal." },
  { "en": "Apa Kepanjangan Dari ASBR (Autonomous System Boundary Router)?", "id": "Autonomous System Boundary Router." },
  { "en": "Apa Itu Internal Router (OSPF)?", "id": "Router Sepenuhnya Dalam Satu Area." },
  { "en": "Apa Itu Backbone Router (OSPF)?", "id": "Router Memiliki Interface Di Area 0." },
  { "en": "Apa Kepanjangan Dari LSA (Link-State Advertisement)?", "id": "Link-State Advertisement." },
  { "en": "Apa Fungsi LSA (Link-State Advertisement)?", "id": "Paket Informasi Topologi OSPF." },
  { "en": "Apa Kepanjangan Dari LSDB (Link-State Database)?", "id": "Link-State Database." },
  { "en": "Apa Itu LSDB (Link-State Database)?", "id": "Kumpulan LSA (Peta Topologi)." },
  { "en": "Algoritma Apa Digunakan OSPF?", "id": "Algoritma Dijkstra (Shortest Path First)." },
  { "en": "Apa Kepanjangan Dari SPF (Shortest Path First)?", "id": "Shortest Path First." },
  { "en": "Apa Itu LSA (Link-State Advertisement) Tipe 1 (Router LSA)?", "id": "Informasi Router Internal Area." },
  { "en": "Apa Itu LSA (Link-State Advertisement) Tipe 2 (Network LSA)?", "id": "Informasi Jaringan (Oleh DR)." },
  { "en": "Apa Itu LSA (Link-State Advertisement) Tipe 3 (Summary LSA)?", "id": "Informasi Rute Antar Area (Oleh ABR)." },
  { "en": "Apa Itu LSA (Link-State Advertisement) Tipe 4 (Summary ASBR LSA)?", "id": "Informasi Lokasi ASBR (Oleh ABR)." },
  { "en": "Apa Itu LSA (Link-State Advertisement) Tipe 5 (External LSA)?", "id": "Informasi Rute Eksternal (Oleh ASBR)." },
  { "en": "Apa Itu LSA (Link-State Advertisement) Tipe 7 (NSSA External LSA)?", "id": "LSA Tipe 5 Untuk Area NSSA." },
  { "en": "Apa Itu DR (Designated Router)?", "id": "Router Pilihan Di Jaringan Multi-Access." },
  { "en": "Apa Kepanjangan Dari DR (Designated Router)?", "id": "Designated Router." },
  { "en": "Apa Itu BDR (Backup Designated Router)?", "id": "Router Cadangan DR." },
  { "en": "Apa Kepanjangan Dari BDR (Backup Designated Router)?", "id": "Backup Designated Router." },
  { "en": "Mengapa DR/BDR (Designated Router/Backup Designated Router) Diperlukan?", "id": "Mengurangi Adjacency Di Jaringan Broadcast." },
  { "en": "Bagaimana DR (Designated Router) Dipilih?", "id": "Prioritas Tertinggi, Router ID Tertinggi." },
  { "en": "Jaringan OSPF (Open Shortest Path First) Apa Memerlukan DR (Designated Router)?", "id": "Broadcast, Non-Broadcast Multi-Access (NBMA)." },
  { "en": "Apa Itu Jaringan OSPF (Open Shortest Path First) Point-to-Point?", "id": "Koneksi Langsung Dua Router." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Stub Area?", "id": "Area Tidak Menerima LSA Tipe 5." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Totally Stubby Area?", "id": "Area Tidak Menerima LSA 3, 4, 5." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) NSSA (Not-So-Stubby Area)?", "id": "Area Stub Yang Mengizinkan ASBR." },
  { "en": "Apa Kepanjangan Dari NSSA (Not-So-Stubby Area)?", "id": "Not-So-Stubby Area." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Totally NSSA?", "id": "Area NSSA (Blokir LSA 3)." },
  { "en": "Apa Itu OSPFv2 (Open Shortest Path First version 2)?", "id": "OSPF Untuk Jaringan IPV4." },
  { "en": "Apa Itu OSPFv3 (Open Shortest Path First version 3)?", "id": "OSPF Untuk Jaringan IPV6." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Virtual Link?", "id": "Menghubungkan Area Terpisah Ke Area 0." },
  { "en": "Apa Itu OSPF (Open Shortest Path First) Path Selection?", "id": "Prioritas (Intra-Area, Inter-Area, Eksternal)." },
  { "en": "Apa Itu Rute OSPF (Open Shortest Path First) Intra-Area (O)?", "id": "Rute Dalam Satu Area." },
  { "en": "Apa Itu Rute OSPF (Open Shortest Path First) Inter-Area (O IA)?", "id": "Rute Dari Area Lain." },
  { "en": "Apa Itu Rute OSPF (Open Shortest Path First) External Tipe 1 (E1)?", "id": "Metrik Eksternal Ditambah Metrik Internal." },
  { "en": "Apa Itu Rute OSPF (Open Shortest Path First) External Tipe 2 (E2)?", "id": "Metrik Eksternal Saja (Default)." },
  { "en": "Apa Itu Redistribusi Rute?", "id": "Berbagi Rute Antar Protokol Routing." },
  { "en": "Masalah Apa Terjadi Saat Redistribusi?", "id": "Routing Loop, Metrik Tidak Cocok." },
  { "en": "Apa Itu Route Tagging?", "id": "Menandai Rute Saat Redistribusi." },
  { "en": "Apa Itu Route Filtering?", "id": "Membatasi Rute Yang Diiklankan Diterima." },
  { "en": "Bagaimana Cara Route Filtering?", "id": "Distribute List, Prefix List, Route Map." },
  { "en": "Apa Itu Distribute List?", "id": "Filter Rute Menggunakan Access List." },
  { "en": "Apa Itu Prefix List?", "id": "Filter Rute Lebih Fleksibel (IP Prefix)." },
  { "en": "Apa Itu Route Map?", "id": "Filter Rute Sangat Kuat (Memanipulasi Atribut)." },
  { "en": "Apa Itu Policy-Based Routing (PBR)?", "id": "Routing Berdasarkan Kebijakan (Selain Tujuan)." },
  { "en": "Apa Kepanjangan Dari PBR (Policy-Based Routing)?", "id": "Policy-Based Routing." },
  { "en": "Apa Fungsi BGP (Border Gateway Protocol)?", "id": "Protokol Routing Antar Autonomous System." },
  { "en": "Apa Itu iBGP (Internal BGP)?", "id": "BGP Antar Router Satu AS." },
  { "en": "Apa Itu eBGP (External BGP)?", "id": "BGP Antar Router Beda AS." },
  { "en": "Apa Itu BGP (Border Gateway Protocol) Path Vector Protocol?", "id": "BGP Menggunakan Atribut Jalur (Path)." },
  { "en": "Apa Itu BGP (Border Gateway Protocol) Path Attribute?", "id": "Informasi Rute BGP (AS-Path, Next-Hop)." },
  { "en": "Apa Itu Atribut AS-Path?", "id": "Daftar AS Yang Dilewati Rute." },
  { "en": "Apa Fungsi AS-Path?", "id": "Mekanisme Pencegahan Loop BGP." },
  { "en": "Apa Itu Atribut Next-Hop?", "id": "Alamat IP Router Berikutnya." },
  { "en": "Apa Itu Atribut Origin (BGP)?", "id": "Asal Rute (IGP, EGP, Incomplete)." },
  { "en": "Apa Itu Atribut Local Preference (BGP)?", "id": "Menentukan Jalur Keluar Terbaik (Internal AS)." },
  { "en": "Apa Itu Atribut MED (Multi-Exit Discriminator)?", "id": "Menentukan Jalur Masuk Pilihan (Antar AS)." },
  { "en": "Apa Itu BGP (Border Gateway Protocol) Weight?", "id": "Atribut BGP (Lokal Router, Cisco)." },
  { "en": "Apa Itu BGP (Border Gateway Protocol) Community?", "id": "Penanda Rute (Tagging) BGP." },
  { "en": "Apa Itu BGP (Border Gateway Protocol) Peer?", "id": "Router Tetangga BGP (Sesi TCP)." },
  { "en": "Port TCP Apa Digunakan BGP?", "id": "Port 179 (Seratus Tujuh Puluh Sembilan)." },
  { "en": "Apa Itu Aturan Split Horizon iBGP?", "id": "Rute iBGP Tidak Diiklankan Sesama iBGP." },
  { "en": "Tujuan Aturan Split Horizon iBGP?", "id": "Mencegah Loop Routing Internal." },
  { "en": "Apa Solusi Split Horizon iBGP?", "id": "Full Mesh, Route Reflector, Confederations." },
  { "en": "Apa Itu BGP (Border Gateway Protocol) Full Mesh?", "id": "Semua Router iBGP Saling Peer." },
  { "en": "Apa Itu BGP (Border Gateway Protocol) Route Reflector (RR)?", "id": "Memantulkan Rute iBGP (Skalabilitas)." },
  { "en": "Apa Kepanjangan Dari RR (Route Reflector)?", "id": "Route Reflector." },
  { "en": "Apa Itu BGP (Border Gateway Protocol) Confederations?", "id": "Membagi AS Besar Menjadi Sub-AS." },
  { "en": "Apa Itu Internet Exchange Point (IXP)?", "id": "Titik Pertukaran Trafik Antar ISP." },
  { "en": "Apa Kepanjangan Dari IXP (Internet Exchange Point)?", "id": "Internet Exchange Point." },
  { "en": "Apa Itu Peering (BGP)?", "id": "Koneksi Langsung Antar AS (BGP)." },
  { "en": "Apa Itu Transit (BGP)?", "id": "Membayar ISP Akses Internet Global." },
  { "en": "Apa Itu MPLS (Multiprotocol Label Switching)?", "id": "Teknik Switching Berbasis Label." },
  { "en": "Apa Keuntungan MPLS (Multiprotocol Label Switching)?", "id": "Cepat, QoS, VPN Lapis 3." },
  { "en": "Apa Itu Label (MPLS)?", "id": "Identifier Pendek Penentu Jalur." },
  { "en": "Apa Itu Label Switched Path (LSP)?", "id": "Jalur Paket MPLS." },
  { "en": "Apa Itu Label Switching Router (LSR)?", "id": "Router Di Jaringan MPLS." },
  { "en": "Apa Itu Label Edge Router (LER)?", "id": "Router Tepi Jaringan MPLS." },
  { "en": "Apa Nama Lain LER (Label Edge Router)?", "id": "Provider Edge (PE) Router." },
  { "en": "Apa Itu P (Provider) Router?", "id": "Router Inti MPLS (Hanya Switching Label)." },
  { "en": "Apa Itu CE (Customer Edge) Router?", "id": "Router Milik Pelanggan." },
  { "en": "Apa Kepanjangan Dari LDP (Label Distribution Protocol)?", "id": "Label Distribution Protocol." },
  { "en": "Apa Fungsi LDP (Label Distribution Protocol)?", "id": "Protokol Distribusi Label MPLS." },
  { "en": "Apa Itu Penultimate Hop Popping (PHP)?", "id": "Pelepasan Label Di Hop Terakhir." },
  { "en": "Apa Kepanjangan Dari PHP (Penultimate Hop Popping)?", "id": "Penultimate Hop Popping." },
  { "en": "Apa Itu MPLS (Multiprotocol Label Switching) VPN?", "id": "Layanan VPN Lapis 3 (BGP/MPLS)." },
  { "en": "Apa Kepanjangan Dari VRF (Virtual Routing and Forwarding)?", "id": "Virtual Routing and Forwarding." },
  { "en": "Apa Fungsi VRF (Virtual Routing and Forwarding)?", "id": "Membuat Tabel Routing Virtual (Isolasi)." },
  { "en": "Apa Itu VRF (Virtual Routing and Forwarding) Lite?", "id": "VRF Tanpa MPLS." },
  { "en": "Apa Itu Route Distinguisher (RD)?", "id": "Nilai Unik (Membedakan Rute VPN)." },
  { "en": "Apa Kepanjangan Dari RD (Route Distinguisher)?", "id": "Route Distinguisher." },
  { "en": "Apa Itu Route Target (RT)?", "id": "Atribut BGP (Kontrol Import Export Rute)." },
  { "en": "Apa Kepanjangan Dari RT (Route Target)?", "id": "Route Target." },
  { "en": "Apa Kepanjangan Dari MP-BGP (Multiprotocol BGP)?", "id": "Multiprotocol BGP." },
  { "en": "Apa Fungsi MP-BGP (Multiprotocol BGP)?", "id": "BGP Membawa Rute (IPV6, VPN)." },
  { "en": "Apa Itu VPLS (Virtual Private LAN Service)?", "id": "Layanan VPN Lapis 2 (Ethernet)." },
  { "en": "Apa Kepanjangan Dari VPLS (Virtual Private LAN Service)?", "id": "Virtual Private LAN Service." },
  { "en": "Apa Itu EoMPLS (Ethernet over MPLS)?", "id": "Layanan L2 Point-to-Point (MPLS)." },
  { "en": "Apa Tujuan QoS (Quality of Service)?", "id": "Memberi Prioritas Trafik Jaringan." },
  { "en": "Sebutkan Parameter QoS (Quality of Service)?", "id": "Bandwidth, Latency, Jitter, Loss." },
  { "en": "Apa Itu Best-Effort Delivery?", "id": "Pengiriman Tanpa Jaminan (Default)." },
  { "en": "Apa Itu Integrated Services (IntServ)?", "id": "Model QoS (Reservasi Bandwidth, RSVP)." },
  { "en": "Apa Kepanjangan Dari RSVP (Resource Reservation Protocol)?", "id": "Resource Reservation Protocol." },
  { "en": "Apa Itu Differentiated Services (DiffServ)?", "id": "Model QoS (Prioritas Berbasis Kelas)." },
  { "en": "Apa Kepanjangan Dari DSCP (Differentiated Services Code Point)?", "id": "Differentiated Services Code Point." },
  { "en": "Apa Fungsi DSCP (Differentiated Services Code Point)?", "id": "Nilai Penanda Prioritas QoS (Lapis 3)." },
  { "en": "Apa Itu Class of Service (CoS)?", "id": "Nilai Penanda Prioritas QoS (Lapis 2)." },
  { "en": "Apa Kepanjangan Dari CoS (Class of Service)?", "id": "Class of Service." },
  { "en": "Apa Itu Trust Boundary?", "id": "Batas Jaringan (Penandaan QoS Dipercaya)." },
  { "en": "Apa Itu Klasifikasi (QoS)?", "id": "Proses Identifikasi Trafik." },
  { "en": "Apa Itu Penandaan (QoS)?", "id": "Proses Menandai Trafik (CoS/DSCP)." },
  { "en": "Apa Itu Policing (QoS)?", "id": "Membatasi Bandwidth (Membuang Kelebihan)." },
  { "en": "Apa Itu Shaping (QoS)?", "id": "Membatasi Bandwidth (Menahan Kelebihan, Buffer)." },
  { "en": "Beda Policing Dan Shaping?", "id": "Policing Buang, Shaping Tahan." },
  { "en": "Apa Itu Token Bucket?", "id": "Algoritma Policing Shaping." },
  { "en": "Apa Kepanjangan Dari CAR (Committed Access Rate)?", "id": "Committed Access Rate." },
  { "en": "Apa Itu CAR (Committed Access Rate)?", "id": "Mekanisme Policing Cisco." },
  { "en": "Apa Kepanjangan Dari CIR (Committed Information Rate)?", "id": "Committed Information Rate." },
  { "en": "Apa Itu CIR (Committed Information Rate)?", "id": "Laju Bandwidth Dijamin." },
  { "en": "Apa Itu Burst Size?", "id": "Jumlah Data Diizinkan Meledak." },
  { "en": "Apa Itu Queuing (Antrian)?", "id": "Proses Mengelola Antrian Paket." },
  { "en": "Apa Itu FIFO (First-In, First-Out)?", "id": "Antrian Default (Datang Pertama, Keluar Pertama)." },
  { "en": "Apa Kepanjangan Dari FIFO (First-In, First-Out)?", "id": "First-In, First-Out." },
  { "en": "Apa Itu Priority Queuing (PQ)?", "id": "Antrian Prioritas (Tinggi Didahulukan)." },
  { "en": "Apa Masalah Priority Queuing (PQ)?", "id": "Starvation (Antrian Rendah Terabaikan)." },
  { "en": "Apa Itu Custom Queuing (CQ)?", "id": "Antrian Berbasis Pembagian Bandwidth." },
  { "en": "Apa Itu Weighted Fair Queuing (WFQ)?", "id": "Antrian Adil (Prioritas Aliran Rendah)." },
  { "en": "Apa Kepanjangan Dari CBWFQ (Class-Based Weighted Fair Queuing)?", "id": "Class-Based Weighted Fair Queuing." },
  { "en": "Apa Itu CBWFQ (Class-Based Weighted Fair Queuing)?", "id": "Antrian WFQ Berbasis Kelas." },
  { "en": "Apa Kepanjangan Dari LLQ (Low Latency Queuing)?", "id": "Low Latency Queuing." },
  { "en": "Apa Itu LLQ (Low Latency Queuing)?", "id": "CBWFQ Dengan Antrian Prioritas (VoIP)." },
  { "en": "Apa Itu Congestion Avoidance?", "id": "Menghindari Kepadatan (Sebelum Terjadi)." },
  { "en": "Apa Kepanjangan Dari RED (Random Early Detection)?", "id": "Random Early Detection." },
  { "en": "Apa Fungsi RED (Random Early Detection)?", "id": "Membuang Paket Acak (Menghindari Kepadatan)." },
  { "en": "Apa Kepanjangan Dari WRED (Weighted Random Early Detection)?", "id": "Weighted Random Early Detection." },
  { "en": "Apa Itu WRED (Weighted Random Early Detection)?", "id": "RED Berbasis Prioritas (DSCP)." },
  { "en": "Apa Itu Link Fragmentation and Interleaving (LFI)?", "id": "Teknik QoS Link Lambat (VoIP)." },
  { "en": "Apa Kepanjangan Dari LFI (Link Fragmentation and Interleaving)?", "id": "Link Fragmentation and Interleaving." },
  { "en": "Apa Itu Network Address Translation (NAT)?", "id": "Menerjemahkan Alamat IP." },
  { "en": "Apa Itu Static NAT?", "id": "Pemetaan Satu-Satu IP Privat Publik." },
  { "en": "Apa Itu Dynamic NAT?", "id": "Pemetaan Banyak-Banyak (Pool IP)." },
  { "en": "Apa Itu NAT Overload?", "id": "Nama Lain PAT." },
  { "en": "Apa Itu Port Address Translation (PAT)?", "id": "Pemetaan Banyak-Satu (Menggunakan Port)." },
  { "en": "Apa Kepanjangan Dari PAT (Port Address Translation)?", "id": "Port Address Translation." },
  { "en": "Apa Itu NAT (Network Address Translation) Inside Local?", "id": "Alamat IP Privat Pengirim." },
  { "en": "Apa Itu NAT (Network Address Translation) Inside Global?", "id": "Alamat IP Publik Pengirim." },
  { "en": "Apa Itu NAT (Network Address Translation) Outside Local?", "id": "Alamat IP Privat Penerima (Lokal)." },
  { "en": "Apa Itu NAT (Network Address Translation) Outside Global?", "id": "Alamat IP Publik Penerima." },
  { "en": "Apa Itu NAT (Network Address Translation) Traversal?", "id": "Teknik Aplikasi Bekerja Dibalik NAT." },
  { "en": "Apa Kepanjangan Dari STUN (Session Traversal Utilities for NAT)?", "id": "Session Traversal Utilities for NAT." },
  { "en": "Apa Kepanjangan Dari TURN (Traversal Using Relays around NAT)?", "id": "Traversal Using Relays around NAT." },
  { "en": "Apa Kepanjangan Dari ICE (Interactive Connectivity Establishment)?", "id": "Interactive Connectivity Establishment." },
  { "en": "Apa Itu NAT64?", "id": "Menerjemahkan Alamat IPV6 Ke IPV4." },
  { "en": "Apa Itu DNS64?", "id": "DNS Server Bekerja Dengan NAT64." },
  { "en": "Apa Itu Access Control List (ACL)?", "id": "Daftar Aturan Filter Paket." },
  { "en": "Apa Itu Standard ACL (Access Control List)?", "id": "Filter Berbasis Alamat IP Sumber." },
  { "en": "Apa Itu Extended ACL (Access Control List)?", "id": "Filter (Sumber, Tujuan, Port, Protokol)." },
  { "en": "Nomor Berapa Standard ACL (Access Control List)?", "id": "1-99, 1300-1999." },
  { "en": "Nomor Berapa Extended ACL (Access Control List)?", "id": "100-199, 2000-2699." },
  { "en": "Apa Itu Named ACL (Access Control List)?", "id": "ACL Menggunakan Nama (Bukan Angka)." },
  { "en": "Apa Itu Time-Based ACL (Access Control List)?", "id": "ACL Aktif Berdasarkan Waktu." },
  { "en": "Apa Itu Dynamic ACL (Access Control List) (Lock and Key)?", "id": "ACL Dinamis (Autentikasi Telnet)." },
  { "en": "Apa Itu Reflexive ACL (Access Control List)?", "id": "ACL Memantau Koneksi Keluar (Stateful)." },
  { "en": "Apa Itu Aturan 'Implicit Deny Any'?", "id": "Aturan Terakhir ACL (Blokir Semua)." },
  { "en": "Dimana Standard ACL (Access Control List) Ditempatkan?", "id": "Sedekat Mungkin Dengan Tujuan." },
  { "en": "Dimana Extended ACL (Access Control List) Ditempatkan?", "id": "Sedekat Mungkin Dengan Sumber." },
  { "en": "Apa Itu Wildcard Mask?", "id": "Mask Kebalikan Subnet (Untuk ACL)." },
  { "en": "Bagaimana Wildcard Mask 'Host'?", "id": "0.0.0.0." },
  { "en": "Bagaimana Wildcard Mask 'Any'?", "id": "255.255.255.255." },
  { "en": "Apa Itu DNS (Domain Name System) Server?", "id": "Server Penerjemah Nama Domain." },
  { "en": "Apa Itu DNS (Domain Name System) Root Server?", "id": "Server DNS Tertinggi (13 Server)." },
  { "en": "Apa Itu TLD (Top-Level Domain) Server?", "id": "Server DNS Untuk TLD (.com, .org)." },
  { "en": "Apa Itu Authoritative DNS (Domain Name System) Server?", "id": "Server DNS Pemegang Rekor Asli." },
  { "en": "Apa Itu Recursive DNS (Domain Name System) Server?", "id": "Server DNS Mencari Jawaban (ISP)." },
  { "en": "Apa Itu Caching DNS (Domain Name System) Server?", "id": "Server DNS Menyimpan Cache Jawaban." },
  { "en": "Apa Itu DNS (Domain Name System) Query?", "id": "Permintaan Informasi DNS." },
  { "en": "Apa Itu DNS (Domain Name System) Recursive Query?", "id": "Query (Server Mencari Sampai Dapat)." },
  { "en": "Apa Itu DNS (Domain Name System) Iterative Query?", "id": "Query (Server Memberi Rujukan)." },
  { "en": "Apa Itu DNS (Domain Name System) Zone?", "id": "Bagian Namespace DNS Dikelola." },
  { "en": "Apa Itu DNS (Domain Name System) Zone File?", "id": "File Teks Berisi Rekor DNS." },
  { "en": "Apa Itu DNS (Domain Name System) Record A?", "id": "Memetakan Hostname Ke Alamat IPV4." },
  { "en": "Apa Itu DNS (Domain Name System) Record AAAA?", "id": "Memetakan Hostname Ke Alamat IPV6." },
  { "en": "Apa Itu DNS (Domain Name System) Record CNAME?", "id": "Memetakan Alias Hostname Ke Hostname." },
  { "en": "Apa Itu DNS (Domain Name System) Record MX?", "id": "Menentukan Server Email (Mail Exchange)." },
  { "en": "Apa Itu DNS (Domain Name System) Record NS?", "id": "Menentukan Authoritative Server (Name Server)." },
  { "en": "Apa Itu DNS (Domain Name System) Record PTR?", "id": "Memetakan IP Ke Hostname (Reverse DNS)." },
  { "en": "Apa Itu DNS (Domain Name System) Record TXT?", "id": "Rekor Teks (SPF, DKIM)." },
  { "en": "Apa Itu DNS (Domain Name System) Record SOA?", "id": "Informasi Utama Otoritas Zone." },
  { "en": "Apa Kepanjangan Dari SOA (Start of Authority)?", "id": "Start of Authority." },
  { "en": "Apa Itu DNS (Domain Name System) Record SRV?", "id": "Menentukan Lokasi Layanan (Service)." },
  { "en": "Apa Itu DNS (Domain Name System) Zone Transfer?", "id": "Proses Sinkronisasi Antar Server DNS." },
  { "en": "Apa Itu Primary DNS (Domain Name System) Server?", "id": "Server DNS Utama (Master)." },
  { "en": "Apa Itu Secondary DNS (Domain Name System) Server?", "id": "Server DNS Cadangan (Slave)." },
  { "en": "Apa Kepanjangan Dari AXFR (Full Zone Transfer)?", "id": "Full Zone Transfer." },
  { "en": "Apa Kepanjangan Dari IXFR (Incremental Zone Transfer)?", "id": "Incremental Zone Transfer." },
  { "en": "Apa Itu DNS (Domain Name System) Caching Poisoning?", "id": "Serangan Meracuni Cache DNS." },
  { "en": "Apa Itu DNS (Domain Name System) Spoofing?", "id": "Serangan Memalsukan Jawaban DNS." },
  { "en": "Apa Kepanjangan Dari DNSSEC (Domain Name System Security Extensions)?", "id": "Domain Name System Security Extensions." },
  { "en": "Apa Fungsi DNSSEC (Domain Name System Security Extensions)?", "id": "Mengamankan DNS (Validasi Tanda Tangan)." },
  { "en": "Apa Itu Split-Horizon DNS?", "id": "Memberi Jawaban DNS Berbeda (Internal/Eksternal)." },
  { "en": "Apa Itu nslookup?", "id": "Alat CLI Menguji DNS." },
  { "en": "Apa Itu dig (Domain Information Groper)?", "id": "Alat CLI DNS (Lebih Canggih)." },
  { "en": "Apa Itu File 'hosts'?", "id": "File Lokal Pemetaan Hostname IP." },
  { "en": "Port UDP/TCP Apa Digunakan DNS?", "id": "Port 53 (Lima Puluh Tiga)." },
  { "en": "Kapan DNS (Domain Name System) Gunakan TCP?", "id": "Zone Transfer, Respon Besar." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol)?", "id": "Protokol Konfigurasi IP Otomatis." },
  { "en": "Apa Itu Proses DORA (DHCP)?", "id": "Discover, Offer, Request, Acknowledge." },
  { "en": "Apa Kepanjangan Dari DORA (Discover, Offer, Request, Acknowledge)?", "id": "Discover, Offer, Request, Acknowledge." },
  { "en": "Port UDP Apa Digunakan Server DHCP?", "id": "Port 67 (Enam Puluh Tujuh)." },
  { "en": "Port UDP Apa Digunakan Klien DHCP?", "id": "Port 68 (Enam Puluh Delapan)." },
  { "en": "Apa Itu FTP (File Transfer Protocol)?", "id": "Protokol Transfer File." },
  { "en": "Port TCP Apa Digunakan FTP (File Transfer Protocol)?", "id": "Port 20 (Data), 21 (Kontrol)." },
  { "en": "Apa Itu FTP (File Transfer Protocol) Active Mode?", "id": "Server Memulai Koneksi Data." },
  { "en": "Apa Itu FTP (File Transfer Protocol) Passive Mode?", "id": "Klien Memulai Koneksi Data." },
  { "en": "Mode FTP (File Transfer Protocol) Apa Ramah Firewall?", "id": "Passive Mode." },
  { "en": "Apa Itu TFTP (Trivial File Transfer Protocol)?", "id": "Protokol Transfer File Sederhana (UDP)." },
  { "en": "Port UDP Apa Digunakan TFTP?", "id": "Port 69 (Enam Puluh Sembilan)." },
  { "en": "Kapan TFTP (Trivial File Transfer Protocol) Digunakan?", "id": "Boot Jaringan, Backup Konfigurasi." },
  { "en": "Apa Itu SMTP (Simple Mail Transfer Protocol)?", "id": "Protokol Pengiriman Email." },
  { "en": "Port TCP Apa Digunakan SMTP (Simple Mail Transfer Protocol)?", "id": "Port 25 (Dua Puluh Lima)." },
  { "en": "Apa Itu POP3 (Post Office Protocol 3)?", "id": "Protokol Pengambilan Email (Unduh)." },
  { "en": "Port TCP Apa Digunakan POP3?", "id": "Port 110 (Seratus Sepuluh)." },
  { "en": "Apa Itu IMAP (Internet Message Access Protocol)?", "id": "Protokol Pengambilan Email (Sinkronisasi)." },
  { "en": "Port TCP Apa Digunakan IMAP?", "id": "Port 143 (Seratus Empat Puluh Tiga)." },
  { "en": "Apa Beda POP3 Dan IMAP?", "id": "POP3 Unduh, IMAP Sinkronisasi Server." },
  { "en": "Apa Itu SMTPS (Simple Mail Transfer Protocol Secure)?", "id": "SMTP Menggunakan SSL/TLS." },
  { "en": "Port Apa Digunakan SMTPS (Simple Mail Transfer Protocol Secure)?", "id": "Port 465 (Empat Ratus Enam Puluh Lima)." },
  { "en": "Apa Itu POP3S (POP3 Secure)?", "id": "POP3 Menggunakan SSL/TLS." },
  { "en": "Port Apa Digunakan POP3S?", "id": "Port 995 (Sembilan Ratus Sembilan Puluh Lima)." },
  { "en": "Apa Itu IMAPS (IMAP Secure)?", "id": "IMAP Menggunakan SSL/TLS." },
  { "en": "Port Apa Digunakan IMAPS?", "id": "Port 993 (Sembilan Ratus Sembilan Puluh Tiga)." },
  { "en": "Apa Itu STARTTLS?", "id": "Metode Upgrade Koneksi (TLS)." },
  { "en": "Port Apa Digunakan SMTP STARTTLS?", "id": "Port 587 (Lima Ratus Delapan Puluh Tujuh)." },
  { "en": "Apa Kepanjangan Dari MTA (Mail Transfer Agent)?", "id": "Mail Transfer Agent." },
  { "en": "Apa Fungsi MTA (Mail Transfer Agent)?", "id": "Server Pengirim Penerima Email." },
  { "en": "Apa Kepanjangan Dari MUA (Mail User Agent)?", "id": "Mail User Agent." },
  { "en": "Apa Itu MUA (Mail User Agent)?", "id": "Aplikasi Klien Email (Outlook, Gmail)." },
  { "en": "Apa Kepanjangan Dari MDA (Mail Delivery Agent)?", "id": "Mail Delivery Agent." },
  { "en": "Apa Itu Open Relay (SMTP)?", "id": "Server SMTP Menerima Email (Spam)." },
  { "en": "Apa Kepanjangan Dari SPF (Sender Policy Framework)?", "id": "Sender Policy Framework." },
  { "en": "Apa Fungsi SPF (Sender Policy Framework)?", "id": "Validasi Server Pengirim Email (DNS)." },
  { "en": "Apa Kepanjangan Dari DKIM (DomainKeys Identified Mail)?", "id": "DomainKeys Identified Mail." },
  { "en": "Apa Fungsi DKIM (DomainKeys Identified Mail)?", "id": "Validasi Integritas Email (Tanda Tangan)." },
  { "en": "Apa Kepanjangan Dari DMARC (Domain-based Message Authentication, Reporting and Conformance)?", "id": "Domain-based Message Authentication Reporting Conformance." },
  { "en": "Apa Fungsi DMARC (Domain-based Message Authentication, Reporting and Conformance)?", "id": "Kebijakan Email (SPF, DKIM)." },
  { "en": "Apa Itu HTTP (Hypertext Transfer Protocol)?", "id": "Protokol Transfer Halaman Web." },
  { "en": "Port TCP Apa Digunakan HTTP?", "id": "Port 80 (Delapan Puluh)." },
  { "en": "Apa Itu HTTPS (Hypertext Transfer Protocol Secure)?", "id": "HTTP Menggunakan Enkripsi SSL/TLS." },
  { "en": "Port TCP Apa Digunakan HTTPS?", "id": "Port 443 (Empat Ratus Empat Puluh Tiga)." },
  { "en": "Apa Itu HTTP (Hypertext Transfer Protocol) Request Method?", "id": "Metode Permintaan (GET, POST)." },
  { "en": "Apa Itu Metode GET (HTTP)?", "id": "Meminta Data Dari Server." },
  { "en": "Apa Itu Metode POST (HTTP)?", "id": "Mengirim Data Ke Server (Body)." },
  { "en": "Apa Itu HTTP (Hypertext Transfer Protocol) Status Code?", "id": "Kode Respon Server (200, 404)." },
  { "en": "Apa Arti Status Code 200 (HTTP)?", "id": "OK (Permintaan Berhasil)." },
  { "en": "Apa Arti Status Code 301 (HTTP)?", "id": "Moved Permanently (Pindah Permanen)." },
  { "en": "Apa Arti Status Code 404 (HTTP)?", "id": "Not Found (Tidak Ditemukan)." },
  { "en": "Apa Arti Status Code 500 (HTTP)?", "id": "Internal Server Error." },
  { "en": "Apa Itu Cookie (HTTP)?", "id": "Data Disimpan Browser (Sisi Klien)." },
  { "en": "Apa Itu Session (HTTP)?", "id": "Data Disimpan Server (Sisi Server)." },
  { "en": "Apa Itu HTTP/1.1?", "id": "Versi HTTP (Koneksi Persistent)." },
  { "en": "Apa Itu HTTP/2?", "id": "Versi HTTP (Multiplexing, Cepat)." },
  { "en": "Apa Itu HTTP/3?", "id": "Versi HTTP (Berbasis QUIC)." },
  { "en": "Apa Itu QUIC (Quick UDP Internet Connections)?", "id": "Protokol Transport Google (Berbasis UDP)." },
  { "en": "Apa Itu Telnet?", "id": "Protokol Akses Jarak Jauh (Teks)." },
  { "en": "Port TCP Apa Digunakan Telnet?", "id": "Port 23 (Dua Puluh Tiga)." },
  { "en": "Apakah Telnet Aman?", "id": "Tidak (Data Tidak Dienkripsi)." },
  { "en": "Apa Itu SSH (Secure Shell)?", "id": "Protokol Akses Jarak Jauh Aman." },
  { "en": "Port TCP Apa Digunakan SSH?", "id": "Port 22 (Dua Puluh Dua)." },
  { "en": "Apa Itu SSH (Secure Shell) Key?", "id": "Kunci Kriptografi (Autentikasi SSH)." },
  { "en": "Apa Itu Port Forwarding (SSH)?", "id": "Tunneling Port Jaringan Lewat SSH." },
  { "en": "Apa Itu SCP (Secure Copy Protocol)?", "id": "Transfer File Aman Lewat SSH." },
  { "en": "Apa Kepanjangan Dari SCP (Secure Copy Protocol)?", "id": "Secure Copy Protocol." },
  { "en": "Apa Itu SFTP (SSH File Transfer Protocol)?", "id": "Protokol Transfer File Lewat SSH." },
  { "en": "Apa Beda SCP (Secure Copy Protocol) Dan SFTP (SSH File Transfer Protocol)?", "id": "SFTP Lebih Interaktif (Mirip FTP)." },
  { "en": "Apa Itu SNMP (Simple Network Management Protocol)?", "id": "Protokol Manajemen Jaringan." },
  { "en": "Port UDP Apa Digunakan SNMP?", "id": "Port 161 (Agen), 162 (Trap)." },
  { "en": "Apa Itu SNMP (Simple Network Management Protocol) Manager?", "id": "Perangkat Lunak NMS (Memantau)." },
  { "en": "Apa Itu SNMP (Simple Network Management Protocol) Agent?", "id": "Perangkat Lunak Di Perangkat (Dipantau)." },
  { "en": "Apa Itu MIB (Management Information Base)?", "id": "Database Informasi Objek Terkelola." },
  { "en": "Apa Itu OID (Object Identifier)?", "id": "Alamat Unik Objek MIB." },
  { "en": "Apa Kepanjangan Dari OID (Object Identifier)?", "id": "Object Identifier." },
  { "en": "Apa Itu Perintah SNMP (Simple Network Management Protocol) Get?", "id": "Meminta Nilai Satu OID." },
  { "en": "Apa Itu Perintah SNMP (Simple Network Management Protocol) GetNext?", "id": "Meminta Nilai OID Berikutnya." },
  { "en": "Apa Itu Perintah SNMP (Simple Network Management Protocol) Set?", "id": "Mengubah Nilai OID." },
  { "en": "Apa Itu SNMP (Simple Network Management Protocol) Trap?", "id": "Pesan Asinkron Dari Agen (Notifikasi)." },
  { "en": "Apa Itu SNMP (Simple Network Management Protocol) Inform?", "id": "Pesan Trap Dengan Konfirmasi ACK." },
  { "en": "Apa Itu SNMPv1 (Simple Network Management Protocol version 1)?", "id": "Versi SNMP (Dasar, Community String)." },
  { "en": "Apa Itu SNMPv2c (Simple Network Management Protocol version 2c)?", "id": "Versi SNMP (GetBulk, Community String)." },
  { "en": "Apa Itu SNMPv3 (Simple Network Management Protocol version 3)?", "id": "Versi SNMP (Aman, Enkripsi, Autentikasi)." },
  { "en": "Apa Itu Community String (SNMP)?", "id": "Password Teks (SNMPv1, v2c)." },
  { "en": "Apa Itu Keamanan 'noAuthNoPriv' (SNMPv3)?", "id": "Tidak Ada Autentikasi Privasi." },
  { "en": "Apa Itu Keamanan 'authNoPriv' (SNMPv3)?", "id": "Autentikasi, Tanpa Enkripsi." },
  { "en": "Apa Itu Keamanan 'authPriv' (SNMPv3)?", "id": "Autentikasi Dan Enkripsi (Paling Aman)." },
  { "en": "Apa Kepanjangan Dari RMON (Remote Monitoring)?", "id": "Remote Monitoring." },
  { "en": "Apa Fungsi RMON (Remote Monitoring)?", "id": "Ekstensi SNMP (Monitoring Lapis 2)." },
  { "en": "Apa Itu NetFlow?", "id": "Teknologi Cisco Monitoring Trafik IP." },
  { "en": "Apa Itu Aliran (Flow) NetFlow?", "id": "Trafik Searah (7 Atribut Kunci)." },
  { "en": "Sebutkan 7 Atribut Kunci NetFlow?", "id": "IP Sumber, IP Tujuan, Port Sumber, Port Tujuan, Protokol, Interface, TOS." },
  { "en": "Apa Itu NetFlow Collector?", "id": "Server Penerima Data NetFlow." },
  { "en": "Apa Itu NetFlow Analyzer?", "id": "Aplikasi Analisis Data NetFlow." },
  { "en": "Versi NetFlow Paling Umum?", "id": "Versi 5, Versi 9 (Fleksibel)." },
  { "en": "Apa Itu IPFIX (IP Flow Information Export)?", "id": "Standar IETF (Mirip NetFlow v9)." },
  { "en": "Apa Kepanjangan Dari IPFIX (IP Flow Information Export)?", "id": "IP Flow Information Export." },
  { "en": "Apa Itu sFlow (Sampled Flow)?", "id": "Teknologi Monitoring (Sampling Paket)." },
  { "en": "Apa Beda NetFlow Dan sFlow?", "id": "NetFlow Agregasi Aliran, sFlow Sampling." },
  { "en": "Apa Itu Syslog?", "id": "Protokol Standar Pengiriman Log." },
  { "en": "Port UDP Apa Digunakan Syslog?", "id": "Port 514 (Lima Ratus Empat Belas)." },
  { "en": "Apa Itu Syslog Server?", "id": "Server Penerima Pesan Log." },
  { "en": "Apa Itu Fasilitas (Facility) Syslog?", "id": "Kategori Sumber Pesan Log." },
  { "en": "Apa Itu Level Keparahan (Severity) Syslog?", "id": "Tingkat Keparahan Log (0-7)." },
  { "en": "Level 0 (Syslog)?", "id": "Emergency (Sistem Tidak Dapat Digunakan)." },
  { "en": "Level 1 (Syslog)?", "id": "Alert (Tindakan Segera)." },
  { "en": "Level 2 (Syslog)?", "id": "Critical (Kondisi Kritis)." },
  { "en": "Level 3 (Syslog)?", "id": "Error (Kondisi Kesalahan)." },
  { "en": "Level 4 (Syslog)?", "id": "Warning (Kondisi Peringatan)." },
  { "en": "Level 5 (Syslog)?", "id": "Notice (Kondisi Normal, Signifikan)." },
  { "en": "Level 6 (Syslog)?", "id": "Informational (Pesan Informasi)." },
  { "en": "Level 7 (Syslog)?", "id": "Debug (Pesan Debugging)." },
  { "en": "Apa Itu NTP (Network Time Protocol)?", "id": "Protokol Sinkronisasi Waktu Jaringan." },
  { "en": "Port UDP Apa Digunakan NTP?", "id": "Port 123 (Seratus Dua Puluh Tiga)." },
  { "en": "Apa Itu Stratum (NTP)?", "id": "Level Hierarki Server NTP." },
  { "en": "Apa Itu Stratum 0 (NTP)?", "id": "Sumber Waktu Akurat (Jam Atomik)." },
  { "en": "Apa Itu Stratum 1 (NTP)?", "id": "Server Terhubung Langsung Stratum 0." },
  { "en": "Apa Itu Stratum 2 (NTP)?", "id": "Server Sinkronisasi Dengan Stratum 1." },
  { "en": "Apa Kepanjangan Dari SNTP (Simple Network Time Protocol)?", "id": "Simple Network Time Protocol." },
  { "en": "Apa Beda NTP Dan SNTP?", "id": "SNTP Versi Sederhana (Klien)." },
  { "en": "Apa Itu IP SLA (Service Level Agreement)?", "id": "Fitur Cisco Monitoring Kinerja Jaringan." },
  { "en": "Apa Kepanjangan Dari IP SLA (Service Level Agreement)?", "id": "IP Service Level Agreement." },
  { "en": "Apa Fungsi IP SLA (Service Level Agreement)?", "id": "Mengukur Latency, Jitter, Packet Loss." },
  { "en": "Apa Itu Responden IP SLA?", "id": "Perangkat Target Operasi IP SLA." },
  { "en": "Apa Itu Object Tracking (IP SLA)?", "id": "Melacak Status Objek (IP SLA)." },
  { "en": "Kapan Object Tracking Digunakan?", "id": "Kombinasi Floating Static Route, HSRP." },
  { "en": "Apa Itu SPAN (Switched Port Analyzer)?", "id": "Fitur Mirroring Trafik Switch Cisco." },
  { "en": "Apa Kepanjangan Dari SPAN (Switched Port Analyzer)?", "id": "Switched Port Analyzer." },
  { "en": "Apa Fungsi SPAN (Switched Port Analyzer)?", "id": "Menyalin Trafik Ke Port Monitor." },
  { "en": "Apa Itu Port Mirroring?", "id": "Nama Lain SPAN." },
  { "en": "Apa Itu Source Port (SPAN)?", "id": "Port Yang Trafiknya Dimonitor." },
  { "en": "Apa Itu Destination Port (SPAN)?", "id": "Port Penerima Salinan Trafik." },
  { "en": "Apa Itu RSPAN (Remote SPAN)?", "id": "SPAN Antar Switch (Lewat VLAN)." },
  { "en": "Apa Kepanjangan Dari RSPAN (Remote SPAN)?", "id": "Remote Switched Port Analyzer." },
  { "en": "Apa Itu ERSPAN (Encapsulated Remote SPAN)?", "id": "RSPAN Menggunakan Enkapsulasi GRE." },
  { "en": "Apa Kepanjangan Dari ERSPAN (Encapsulated Remote SPAN)?", "id": "Encapsulated Remote Switched Port Analyzer." },
  { "en": "Apa Itu TAP (Test Access Point) Jaringan?", "id": "Perangkat Keras Mirroring Trafik." },
  { "en": "Apa Beda TAP Dan SPAN?", "id": "TAP Perangkat Keras, SPAN Fitur Switch." },
  { "en": "Apa Itu Kunci Sesi (Session Key)?", "id": "Kunci Enkripsi Temporer Satu Sesi." },
  { "en": "Apa Itu Diffie-Hellman?", "id": "Protokol Pertukaran Kunci Kriptografi." },
  { "en": "Apa Fungsi Diffie-Hellman?", "id": "Menghasilkan Kunci Rahasia Bersama." },
  { "en": "Apa Itu Perfect Forward Secrecy (PFS)?", "id": "Keamanan Kunci Sesi Masa Lalu." },
  { "en": "Apa Kepanjangan Dari PFS (Perfect Forward Secrecy)?", "id": "Perfect Forward Secrecy." },
  { "en": "Apa Kepanjangan Dari DSA (Digital Signature Algorithm)?", "id": "Digital Signature Algorithm." },
  { "en": "Apa Itu DSA (Digital Signature Algorithm)?", "id": "Algoritma Standar Tanda Tangan Digital." },
  { "en": "Apa Kepanjangan Dari HMAC (Hash-based Message Authentication Code)?", "id": "Hash-based Message Authentication Code." },
  { "en": "Apa Fungsi HMAC (Hash-based Message Authentication Code)?", "id": "Autentikasi Pesan Menggunakan Hash Kunci." },
  { "en": "Apa Itu Jaringan PSTN (Public Switched Telephone Network)?", "id": "Jaringan Telepon Kabel Publik." },
  { "en": "Apa Itu Local Loop?", "id": "Saluran Telepon Rumah Ke Sentral." },
  { "en": "Apa Itu Sentral Telepon?", "id": "Pusat Peralihan Panggilan Telepon." },
  { "en": "Apa Kepanjangan Dari CO (Central Office)?", "id": "Central Office." },
  { "en": "Apa Itu CO (Central Office)?", "id": "Nama Lain Sentral Telepon." },
  { "en": "Apa Kepanjangan Dari SS7 (Signaling System 7)?", "id": "Signaling System 7." },
  { "en": "Apa Fungsi SS7 (Signaling System 7)?", "id": "Protokol Pensinyalan Jaringan Telepon." },
  { "en": "Apa Itu Pensinyalan (Signaling)?", "id": "Proses Kontrol Panggilan Telekomunikasi." },
  { "en": "Apa Itu In-Band Signaling?", "id": "Pensinyalan Dalam Saluran Suara." },
  { "en": "Apa Itu Out-of-Band Signaling?", "id": "Pensinyalan Saluran Terpisah (Contoh SS7)." },
  { "en": "Apa Kepanjangan Dari BRI (Basic Rate Interface)?", "id": "Basic Rate Interface." },
  { "en": "Apa Itu ISDN (Integrated Services Digital Network) BRI?", "id": "Layanan ISDN (Dua B Satu D)." },
  { "en": "Apa Kepanjangan Dari PRI (Primary Rate Interface)?", "id": "Primary Rate Interface." },
  { "en": "Apa Itu ISDN (Integrated Services Digital Network) PRI?", "id": "Layanan ISDN Kapasitas Besar." },
  { "en": "Apa Itu B-Channel (Bearer Channel)?", "id": "Saluran Pembawa Data Suara (ISDN)." },
  { "en": "Apa Itu D-Channel (Data Channel)?", "id": "Saluran Pensinyalan Kontrol (ISDN)." },
  { "en": "Apa Kepanjangan Dari ISUP (ISDN User Part)?", "id": "ISDN User Part." },
  { "en": "Apa Fungsi ISUP (ISDN User Part)?", "id": "Bagian SS7 Mengatur Panggilan ISDN." },
  { "en": "Apa Kepanjangan Dari MTP (Message Transfer Part)?", "id": "Message Transfer Part." },
  { "en": "Apa Fungsi MTP (Message Transfer Part)?", "id": "Bagian SS7 Transport Pesan Sinyal." },
  { "en": "Apa Itu T1 (T-carrier 1)?", "id": "Standar Transmisi Digital Amerika Utara." },
  { "en": "Berapa Kecepatan T1 (T-carrier 1)?", "id": "1.544 Mega Bit Per Detik." },
  { "en": "Berapa Saluran Suara T1?", "id": "24 Saluran (DS0)." },
  { "en": "Apa Itu E1 (E-carrier 1)?", "id": "Standar Transmisi Digital Eropa." },
  { "en": "Berapa Kecepatan E1 (E-carrier 1)?", "id": "2.048 Mega Bit Per Detik." },
  { "en": "Berapa Saluran Suara E1?", "id": "30 Suara, 2 Sinyal (32 Total)." },
  { "en": "Apa Kepanjangan Dari DS0 (Digital Signal 0)?", "id": "Digital Signal 0." },
  { "en": "Apa Itu DS0 (Digital Signal 0)?", "id": "Satu Saluran Suara Digital (64 Kbps)." },
  { "en": "Apa Itu T3 (T-carrier 3)?", "id": "Setara 28 T1." },
  { "en": "Apa Itu E3 (E-carrier 3)?", "id": "Setara 16 E1." },
  { "en": "Apa Kepanjangan Dari PDH (Plesiochronous Digital Hierarchy)?", "id": "Plesiochronous Digital Hierarchy." },
  { "en": "Apa Itu PDH (Plesiochronous Digital Hierarchy)?", "id": "Hierarki Transmisi Digital (T1, E1)." },
  { "en": "Apa Itu Jitter Buffer?", "id": "Buffer Mengurangi Variasi Delay Paket." },
  { "en": "Apa Kepanjangan Dari MOS (Mean Opinion Score)?", "id": "Mean Opinion Score." },
  { "en": "Apa Itu MOS (Mean Opinion Score)?", "id": "Ukuran Kualitas Subjektif Suara." },
  { "en": "Berapa Nilai MOS (Mean Opinion Score) Sempurna?", "id": "5.0 (Lima Titik Nol)." },
  { "en": "Apa Itu Kodek G.711?", "id": "Kodek Suara PCM (64 Kbps, Kualitas Tinggi)." },
  { "en": "Apa Itu Kodek G.729?", "id": "Kodek Suara Terkompresi (8 Kbps, Efisien)." },
  { "en": "Apa Kepanjangan Dari NIC (Network Interface Card)?", "id": "Network Interface Card." },
  { "en": "Apa Itu NIC (Network Interface Card)?", "id": "Kartu Antarmuka Jaringan (Perangkat Keras)." },
  { "en": "Apa Itu Transceiver?", "id": "Perangkat Pengirim Penerima Sinyal." },
  { "en": "Apa Kepanjangan Dari SFP (Small Form-factor Pluggable)?", "id": "Small Form-factor Pluggable." },
  { "en": "Apa Itu SFP (Small Form-factor Pluggable)?", "id": "Modul Transceiver Optik Modular (1G)." },
  { "en": "Apa Kepanjangan Dari SFP+ (Small Form-factor Pluggable Plus)?", "id": "Small Form-factor Pluggable Plus." },
  { "en": "Apa Itu SFP+ (Small Form-factor Pluggable Plus)?", "id": "Modul Transceiver (10G)." },
  { "en": "Apa Kepanjangan Dari QSFP (Quad Small Form-factor Pluggable)?", "id": "Quad Small Form-factor Pluggable." },
  { "en": "Apa Itu QSFP (Quad Small Form-factor Pluggable)?", "id": "Transceiver Kecepatan Tinggi (40G, 100G)." },
  { "en": "Apa Kepanjangan Dari DAC (Direct Attach Cable)?", "id": "Direct Attach Cable." },
  { "en": "Apa Itu DAC (Direct Attach Cable)?", "id": "Kabel Tembaga Kecepatan Tinggi." },
  { "en": "Apa Kepanjangan Dari AOC (Active Optical Cable)?", "id": "Active Optical Cable." },
  { "en": "Apa Itu AOC (Active Optical Cable)?", "id": "Kabel Optik Aktif Pra-Terminasi." },
  { "en": "Apa Kepanjangan Dari MDI (Medium Dependent Interface)?", "id": "Medium Dependent Interface." },
  { "en": "Apa Itu MDI (Medium Dependent Interface)?", "id": "Port Ethernet Standar (PC, Router)." },
  { "en": "Apa Kepanjangan Dari MDI-X (Medium Dependent Interface Crossover)?", "id": "Medium Dependent Interface Crossover." },
  { "en": "Apa Itu MDI-X (Medium Dependent Interface Crossover)?", "id": "Port Ethernet Crossover (Switch, Hub)." },
  { "en": "Apa Itu Auto-MDIX?", "id": "Fitur Deteksi Kabel Otomatis." },
  { "en": "Apa Itu Physical Layer?", "id": "Lapis 1 OSI (Transmisi Bit)." },
  { "en": "Apa Itu Data Link Layer?", "id": "Lapis 2 OSI (Framing, MAC)." },
  { "en": "Apa Itu Network Layer?", "id": "Lapis 3 OSI (Routing, IP)." },
  { "en": "Apa Itu Transport Layer?", "id": "Lapis 4 OSI (Koneksi, TCP/UDP)." },
  { "en": "Apa Itu Session Layer?", "id": "Lapis 5 OSI (Manajemen Sesi)." },
  { "en": "Apa Itu Presentation Layer?", "id": "Lapis 6 OSI (Format, Enkripsi)." },
  { "en": "Apa Itu Application Layer?", "id": "Lapis 7 OSI (Aplikasi Pengguna)." },
  { "en": "Apa Kepanjangan Dari PDU (Protocol Data Unit)?", "id": "Protocol Data Unit." },
  { "en": "Apa Itu PDU (Protocol Data Unit)?", "id": "Unit Data Spesifik Per Lapis." },
  { "en": "Apa PDU (Protocol Data Unit) Lapis 1?", "id": "Bit." },
  { "en": "Apa PDU (Protocol Data Unit) Lapis 2?", "id": "Frame." },
  { "en": "Apa PDU (Protocol Data Unit) Lapis 3?", "id": "Packet." },
  { "en": "Apa PDU (Protocol Data Unit) Lapis 4?", "id": "Segment (TCP), Datagram (UDP)." },
  { "en": "Apa PDU (Protocol Data Unit) Lapis 5 Ke Atas?", "id": "Data." },
  { "en": "Apa Itu Proses Enkapsulasi?", "id": "Proses Menambahkan Header Turun Lapis." },
  { "en": "Apa Itu Proses Dekapsulasi?", "id": "Proses Melepas Header Naik Lapis." },
  { "en": "Apa Itu Model TCP/IP?", "id": "Model Jaringan Praktis (Empat Lapis)." },
  { "en": "Sebutkan Empat Lapis TCP/IP (Model Update)?", "id": "Link, Internet, Transport, Application." },
  { "en": "Lapis Apa (TCP/IP) Setara Lapis 1 Dan 2 OSI?", "id": "Lapis Link (Network Access)." },
  { "en": "Lapis Apa (TCP/IP) Setara Lapis 3 OSI?", "id": "Lapis Internet." },
  { "en": "Lapis Apa (TCP/IP) Setara Lapis 4 OSI?", "id": "Lapis Transport." },
  { "en": "Lapis Apa (TCP/IP) Setara Lapis 5, 6, 7 OSI?", "id": "Lapis Application." },
  { "en": "Apa Kepanjangan Dari RFC (Request for Comments)?", "id": "Request for Comments." },
  { "en": "Apa Itu RFC (Request for Comments)?", "id": "Dokumen Standarisasi Internet (IETF)." },
  { "en": "Apa Kepanjangan Dari IETF (Internet Engineering Task Force)?", "id": "Internet Engineering Task Force." },
  { "en": "Apa Fungsi IETF (Internet Engineering Task Force)?", "id": "Badan Standarisasi Protokol Internet." },
  { "en": "Apa Kepanjangan Dari IANA (Internet Assigned Numbers Authority)?", "id": "Internet Assigned Numbers Authority." },
  { "en": "Apa Fungsi IANA (Internet Assigned Numbers Authority)?", "id": "Mengelola Alokasi IP, Port, Domain." },
  { "en": "Apa Kepanjangan Dari ICANN (Internet Corporation for Assigned Names and Numbers)?", "id": "Internet Corporation for Assigned Names and Numbers." },
  { "en": "Apa Fungsi ICANN (Internet Corporation for Assigned Names and Numbers)?", "id": "Mengawasi IANA Dan Sistem Domain." },
  { "en": "Apa Kepanjangan Dari RIR (Regional Internet Registry)?", "id": "Regional Internet Registry." },
  { "en": "Apa Fungsi RIR (Regional Internet Registry)?", "id": "Mengelola Alokasi IP Per Wilayah." },
  { "en": "Apa Kepanjangan Dari APNIC (Asia-Pacific Network Information Centre)?", "id": "Asia-Pacific Network Information Centre." },
  { "en": "Apa Itu APNIC (Asia-Pacific Network Information Centre)?", "id": "RIR Untuk Wilayah Asia Pasifik." },
  { "en": "Apa Kepanjangan Dari ARIN (American Registry for Internet Numbers)?", "id": "American Registry for Internet Numbers." },
  { "en": "Apa Kepanjangan Dari RIPE NCC (Réseaux IP Européens Network Coordination Centre)?", "id": "Réseaux IP Européens Network Coordination Centre." },
  { "en": "Apa Kepanjangan Dari LACNIC (Latin America and Caribbean Network Information Centre)?", "id": "Latin America Caribbean Network Information Centre." },
  { "en": "Apa Kepanjangan Dari AfriNIC (African Network Information Centre)?", "id": "African Network Information Centre." },
  { "en": "Apa Kepanjangan Dari LIR (Local Internet Registry)?", "id": "Local Internet Registry." },
  { "en": "Apa Itu LIR (Local Internet Registry)?", "id": "Organisasi Pendaftar (ISP, Perusahaan)." },
  { "en": "Berapa Jumlah Host Di Subnet /24?", "id": "254 Host Yang Dapat Digunakan." },
  { "en": "Berapa Jumlah Host Di Subnet /30?", "id": "2 Host Yang Dapat Digunakan." },
  { "en": "Kapan Subnet /30 Digunakan?", "id": "Koneksi Point-to-Point Antar Router." },
  { "en": "Berapa Jumlah Host Di Subnet /32?", "id": "1 Host (Satu Alamat IP)." },
  { "en": "Kapan Subnet /32 Digunakan?", "id": "Alamat Loopback, Rute Sangat Spesifik." },
  { "en": "Apa Itu Subnet Mask /16?", "id": "255.255.0.0." },
  { "en": "Apa Itu Subnet Mask /8?", "id": "255.0.0.0." },
  { "en": "Berapa Jumlah Prefix IPV6 /64?", "id": "Standar Subnet Untuk LAN IPV6." },
  { "en": "Apa Itu Alamat EUI-64?", "id": "Alamat IPV6 Dihasilkan Dari MAC." },
  { "en": "Apa Itu SLAAC (Stateless Address Autoconfiguration)?", "id": "Konfigurasi Alamat IPV6 Otomatis." },
  { "en": "Apa Itu Router Solicitation (RS)?", "id": "Pesan Klien Meminta Info Router." },
  { "en": "Apa Itu Router Advertisement (RA)?", "id": "Pesan Router Mengiklankan Jaringan." },
  { "en": "Apa Itu Neighbor Discovery Protocol (NDP)?", "id": "Protokol Penemuan Tetangga IPV6." },
  { "en": "Apa Fungsi NDP (Neighbor Discovery Protocol)?", "id": "Menggantikan ARP Di IPV6." },
  { "en": "Apa Itu Neighbor Solicitation (NS)?", "id": "Pesan Mencari MAC Address IPV6." },
  { "en": "Apa Itu Neighbor Advertisement (NA)?", "id": "Pesan Balasan Alamat MAC IPV6." },
  { "en": "Apa Itu DHCPv6 (Dynamic Host Configuration Protocol for IPv6)?", "id": "DHCP Untuk Jaringan IPV6." },
  { "en": "Apa Itu DHCPv6 (Dynamic Host Configuration Protocol for IPv6) Stateful?", "id": "DHCPv6 Memberikan Alamat Lengkap." },
  { "en": "Apa Itu DHCPv6 (Dynamic Host Configuration Protocol for IPv6) Stateless?", "id": "DHCPv6 Memberi Info (Tanpa Alamat)." },
  { "en": "Apa Itu Tunneling 6to4?", "id": "Membawa Paket IPV6 Dalam IPV4." },
  { "en": "Apa Itu Tunneling Teredo?", "id": "Tunneling IPV6 Melewati NAT IPV4." },
  { "en": "Apa Itu ISATAP (Intra-Site Automatic Tunnel Addressing Protocol)?", "id": "Tunneling IPV6 Dalam Jaringan Internal." },
  { "en": "Apa Itu Dual Stack (IPV4/IPV6)?", "id": "Menjalankan IPV4 IPV6 Bersamaan." },
  { "en": "Apa Itu DNS (Domain Name System) Record AAAA?", "id": "Rekor DNS Untuk Alamat IPV6." },
  { "en": "Apa Itu Port Address Translation (PAT)?", "id": "NAT Yang Menggunakan Port." },
  { "en": "Apa Itu Overloading (NAT)?", "id": "Nama Lain PAT (Port Address Translation)." },
  { "en": "Apa Itu Inside Local?", "id": "Alamat IP Privat Sisi Internal." },
  { "en": "Apa Itu Inside Global?", "id": "Alamat IP Publik Sisi Internal." },
  { "en": "Apa Itu Outside Global?", "id": "Alamat IP Publik Sisi Eksternal." },
  { "en": "Apa Itu Outside Local?", "id": "Alamat IP Privat Sisi Eksternal." },
  { "en": "Apa Itu Standard ACL (Access Control List)?", "id": "ACL Filter Berbasis IP Sumber." },
  { "en": "Apa Itu Extended ACL (Access Control List)?", "id": "ACL Filter (Sumber, Tujuan, Port)." },
  { "en": "Apa Itu Named ACL (Access Control List)?", "id": "ACL Yang Menggunakan Nama." },
  { "en": "Apa Itu 'Implicit Deny Any'?", "id": "Aturan Terakhir ACL (Blokir Semua)." },
  { "en": "Dimana Menempatkan Standard ACL (Access Control List)?", "id": "Sedekat Mungkin Dengan Tujuan." },
  { "en": "Dimana Menempatkan Extended ACL (Access Control List)?", "id": "Sedekat Mungkin Dengan Sumber." },
  { "en": "Apa Itu Wildcard Mask?", "id": "Mask Untuk Mencocokkan Bit IP." },
  { "en": "Apa Wildcard Mask Untuk Satu Host?", "id": "0.0.0.0." },
  { "en": "Apa Wildcard Mask Untuk Semua Host?", "id": "255.255.255.255." },
  { "en": "Apa Itu First Hop Redundancy Protocol (FHRP)?", "id": "Protokol Redundansi Gateway." },
  { "en": "Apa Itu HSRP (Hot Standby Router Protocol)?", "id": "Protokol FHRP Milik Cisco." },
  { "en": "Apa Itu Router Aktif (HSRP)?", "id": "Router Yang Meneruskan Trafik." },
  { "en": "Apa Itu Router Standby (HSRP)?", "id": "Router Cadangan (Backup)." },
  { "en": "Apa Itu Virtual IP (HSRP)?", "id": "Alamat IP Gateway Virtual." },
  { "en": "Apa Itu Virtual MAC (HSRP)?", "id": "Alamat MAC Gateway Virtual." },
  { "en": "Apa Itu VRRP (Virtual Router Redundancy Protocol)?", "id": "Protokol FHRP Standar (Non-Cisco)." },
  { "en": "Apa Beda HSRP (Hot Standby Router Protocol) Dan VRRP (Virtual Router Redundancy Protocol)?", "id": "HSRP Milik Cisco, VRRP Standar." },
  { "en": "Apa Itu Router Master (VRRP)?", "id": "Sama Seperti Router Aktif HSRP." },
  { "en": "Apa Kelebihan GLBP (Gateway Load Balancing Protocol)?", "id": "Redundansi Sekaligus Load Balancing." },
  { "en": "Apa Itu Active Virtual Gateway (AVG)?", "id": "Router Master Di GLBP." },
  { "en": "Apa Itu Active Virtual Forwarder (AVF)?", "id": "Router Yang Meneruskan Trafik (GLBP)." },
  { "en": "Apa Itu Network Time Protocol (NTP)?", "id": "Protokol Sinkronisasi Waktu Jaringan." },
  { "en": "Port UDP Apa Digunakan NTP (Network Time Protocol)?", "id": "Port 123 (Seratus Dua Puluh Tiga)." },
  { "en": "Apa Itu Stratum (NTP)?", "id": "Level Hierarki Server Waktu." },
  { "en": "Apa Itu Stratum 0 (NTP)?", "id": "Sumber Waktu Presisi (Jam Atomik)." },
  { "en": "Apa Itu Syslog?", "id": "Standar Protokol Pencatatan Log." },
  { "en": "Apa Itu Level Severity (Syslog)?", "id": "Tingkat Keparahan Pesan Log (0-7)." },
  { "en": "Level Severity 0 (Syslog)?", "id": "Emergency." },
  { "en": "Level Severity 7 (Syslog)?", "id": "Debug." },
  { "en": "Apa Itu SNMP (Simple Network Management Protocol) Manager?", "id": "Pusat Manajemen (NMS)." },
  { "en": "Apa Itu SNMP (Simple Network Management Protocol) Agent?", "id": "Perangkat Lunak Di Perangkat Terkelola." },
  { "en": "Apa Itu MIB (Management Information Base)?", "id": "Database Objek Terkelola." },
  { "en": "Port UDP Apa Digunakan SNMP (Simple Network Management Protocol)?", "id": "Port 161 (Manager Ke Agen)." },
  { "en": "Port UDP Apa Digunakan SNMP (Simple Network Management Protocol) Trap?", "id": "Port 162 (Agen Ke Manager)." },
  { "en": "Apa Itu SNMP (Simple Network Management Protocol) Trap?", "id": "Notifikasi Peringatan Dari Agen." },
  { "en": "Apa Itu Perintah 'Get' (SNMP)?", "id": "Manager Meminta Nilai OID." },
  { "en": "Apa Itu Perintah 'Set' (SNMP)?", "id": "Manager Mengubah Nilai OID." },
  { "en": "Apa Itu Community String?", "id": "Password Dasar SNMPv1 Dan SNMPv2c." },
  { "en": "Apa Itu SNMPv1 (Simple Network Management Protocol version 1)?", "id": "Versi Pertama (Dasar, Tidak Aman)." },
  { "en": "Apa Itu SNMPv2c (Simple Network Management Protocol version 2c)?", "id": "Versi Dua (GetBulk, Tidak Aman)." },
  { "en": "Apa Itu SNMPv3 (Simple Network Management Protocol version 3)?", "id": "Versi Tiga (Aman, Enkripsi, Autentikasi)." },
  { "en": "Apa Itu Cisco Discovery Protocol (CDP)?", "id": "Protokol Penemuan Tetangga (Cisco)." },
  { "en": "Di Lapis Berapa CDP (Cisco Discovery Protocol) Bekerja?", "id": "Lapis 2 (Data Link)." },
  { "en": "Apa Itu Link Layer Discovery Protocol (LLDP)?", "id": "Protokol Penemuan Tetangga (Standar)." },
  { "en": "Apa Itu NetFlow?", "id": "Fitur Cisco Monitoring Trafik Jaringan." },
  { "en": "Apa Itu NetFlow Collector?", "id": "Server Pengumpul Data Aliran NetFlow." },
  { "en": "Apa Itu IPFIX (IP Flow Information Export)?", "id": "Standar IETF Untuk Aliran Data." },
  { "en": "Apa Itu SPAN (Switched Port Analyzer)?", "id": "Fitur Port Mirroring Cisco." },
  { "en": "Apa Itu Port Mirroring?", "id": "Menyalin Trafik Port Ke Port Lain." },
  { "en": "Apa Itu Source Port (SPAN)?", "id": "Port Yang Trafiknya Dipantau." },
  { "en": "Apa Itu RSPAN (Remote SPAN)?", "id": "SPAN Antar Switch Berbeda." },
  { "en": "Apa Itu Configuration Register?", "id": "Nilai Mengatur Proses Boot Router." },
  { "en": "Bagaimana Nilai Password Recovery Register?", "id": "0x2142." },
  { "en": "Apa Itu ROMMON (ROM Monitor)?", "id": "Mode Recovery Router Cisco." },
  { "en": "Apa Itu File IOS (Internetwork Operating System)?", "id": "File Sistem Operasi Cisco." },
  { "en": "Dimana IOS (Internetwork Operating System) Disimpan?", "id": "Memori Flash." },
  { "en": "Dimana Running Configuration Disimpan?", "id": "RAM (Random Access Memory)." },
  { "en": "Dimana Startup Configuration Disimpan?", "id": "NVRAM (Non-Volatile RAM)." },
  { "en": "Apa Itu Power Over Ethernet (PoE)?", "id": "Listrik Melalui Kabel Ethernet." },
  { "en": "Apa Kepanjangan Dari PoE (Power Over Ethernet)?", "id": "Power Over Ethernet." },
  { "en": "Apa Standar IEEE (Institute of Electrical and Electronics Engineers) Untuk PoE (Power Over Ethernet)?", "id": "IEEE 802.3af." },
  { "en": "Apa Standar IEEE (Institute of Electrical and Electronics Engineers) Untuk PoE+ (Power Over Ethernet Plus)?", "id": "IEEE 802.3at." },
  { "en": "Apa Itu Topologi WAN (Wide Area Network) Hub-and-Spoke?", "id": "Satu Titik Pusat Terhubung Cabang." },
  { "en": "Apa Itu Topologi WAN (Wide Area Network) Full Mesh?", "id": "Semua Titik Terhubung Satu Sama Lain." },
  { "en": "Apa Itu Topologi WAN (Wide Area Network) Partial Mesh?", "id": "Beberapa Titik Terhubung Penuh." },
  { "en": "Apa Keuntungan Leased Line?", "id": "Koneksi Dedicated, Bandwidth Terjamin." },
  { "en": "Apa Kekurangan Leased Line?", "id": "Biaya Sangat Mahal." },
  { "en": "Apa Kepanjangan Dari CSU/DSU (Channel Service Unit/Data Service Unit)?", "id": "Channel Service Unit/Data Service Unit." },
  { "en": "Apa Fungsi CSU/DSU (Channel Service Unit/Data Service Unit)?", "id": "Perangkat Terminasi Sirkuit Digital (T1)." },
  { "en": "Apa Itu Frame Relay?", "id": "Teknologi WAN Packet-Switching (Lama)." },
  { "en": "Apa Kepanjangan Dari PVC (Permanent Virtual Circuit)?", "id": "Permanent Virtual Circuit." },
  { "en": "Apa Itu PVC (Permanent Virtual Circuit)?", "id": "Koneksi Virtual Tetap (Frame Relay)." },
  { "en": "Apa Kepanjangan Dari SVC (Switched Virtual Circuit)?", "id": "Switched Virtual Circuit." },
  { "en": "Apa Itu SVC (Switched Virtual Circuit)?", "id": "Koneksi Virtual Temporer (Dibuat Saat Perlu)." },
  { "en": "Apa Kepanjangan Dari DLCI (Data Link Connection Identifier)?", "id": "Data Link Connection Identifier." },
  { "en": "Apa Fungsi DLCI (Data Link Connection Identifier)?", "id": "Identifikasi Sirkuit Virtual (Frame Relay)." },
  { "en": "Apa Kepanjangan Dari LMI (Local Management Interface)?", "id": "Local Management Interface." },
  { "en": "Apa Fungsi LMI (Local Management Interface)?", "id": "Protokol Status Frame Relay." },
  { "en": "Apa Itu Metro Ethernet?", "id": "Layanan Ethernet Di Area Metropolitan." },
  { "en": "Apa Keuntungan Metro Ethernet?", "id": "Sederhana, Murah, Bandwidth Tinggi." },
  { "en": "Apa Itu Dark Fiber?", "id": "Serat Optik Cadangan (Belum Aktif)." },
  { "en": "Apa Itu VSAT (Very Small Aperture Terminal)?", "id": "Terminal Satelit Antena Kecil." },
  { "en": "Kapan VSAT (Very Small Aperture Terminal) Digunakan?", "id": "Lokasi Terpencil Tanpa Koneksi Darat." },
  { "en": "Apa Itu Latensi Satelit?", "id": "Waktu Tunda Sinyal Satelit (Tinggi)." },
  { "en": "Apa Itu Satelit GEO (Geostationary Earth Orbit)?", "id": "Satelit Mengorbit Tetap Di Atas Ekuator." },
  { "en": "Apa Itu Satelit LEO (Low Earth Orbit)?", "id": "Satelit Mengorbit Rendah (Latensi Rendah)." },
  { "en": "Apa Itu Satelit MEO (Medium Earth Orbit)?", "id": "Satelit Antara GEO Dan LEO." },
  { "en": "Apa Itu Konstelasi Satelit?", "id": "Kumpulan Satelit Bekerja Bersama." },
  { "en": "Apa Itu Uplink (Satelit)?", "id": "Sinyal Dari Bumi Ke Satelit." },
  { "en": "Apa Itu Downlink (Satelit)?", "id": "Sinyal Dari Satelit Ke Bumi." },
  { "en": "Apa Itu Footprint (Satelit)?", "id": "Area Cakupan Sinyal Satelit Di Bumi." },
  { "en": "Apa Itu Transponder (Satelit)?", "id": "Penerima Pemancar Ulang Sinyal Satelit." },
  { "en": "Apa Itu Network Automation (Otomasi Jaringan)?", "id": "Penggunaan Perangkat Lunak Otomatisasi Jaringan." },
  { "en": "Apa Keuntungan Network Automation?", "id": "Cepat, Konsisten, Mengurangi Kesalahan." },
  { "en": "Apa Itu Ansible?", "id": "Alat Otomasi Jaringan (Agentless)." },
  { "en": "Apa Itu Puppet?", "id": "Alat Otomasi Berbasis Model (Agen)." },
  { "en": "Apa Itu Chef?", "id": "Alat Otomasi Berbasis Skrip (Agen)." },
  { "en": "Apa Itu SaltStack?", "id": "Alat Otomasi Kinerja Tinggi." },
  { "en": "Apa Itu Python (Bahasa Pemrograman)?", "id": "Bahasa Pemrograman Populer Otomasi." },
  { "en": "Apa Fungsi API (Application Programming Interface)?", "id": "Antarmuka Komunikasi Antar Perangkat Lunak." },
  { "en": "Apa Itu REST (Representational State Transfer) API?", "id": "API Yang Menggunakan Standar HTTP." },
  { "en": "Apa Itu JSON (JavaScript Object Notation)?", "id": "Format Data Ringan (Mudah Dibaca)." },
  { "en": "Apa Itu XML (Extensible Markup Language)?", "id": "Format Data Berbasis Teks (Struktur)." },
  { "en": "Apa Itu YAML (YAML Ain't Markup Language)?", "id": "Format Data (Konfigurasi, Mudah Dibaca)." },
  { "en": "Apa Itu IaaS (Infrastructure as a Service)?", "id": "Layanan Cloud (Infrastruktur Virtual)." },
  { "en": "Apa Itu PaaS (Platform as a Service)?", "id": "Layanan Cloud (Platform Aplikasi)." },
  { "en": "Apa Itu SaaS (Software as a Service)?", "id": "Layanan Cloud (Aplikasi Jadi)." },
  { "en": "Apa Itu Virtualisasi?", "id": "Membuat Versi Virtual Perangkat Keras." },
  { "en": "Apa Itu Hypervisor?", "id": "Perangkat Lunak Pembuat Mesin Virtual." },
  { "en": "Apa Itu Virtual Machine (VM)?", "id": "Mesin Virtual (Simulasi Komputer)." },
  { "en": "Apa Kepanjangan Dari VM (Virtual Machine)?", "id": "Virtual Machine." },
  { "en": "Apa Itu Hypervisor Tipe 1 (Bare Metal)?", "id": "Hypervisor Berjalan Langsung Di Keras." },
  { "en": "Apa Itu Hypervisor Tipe 2 (Hosted)?", "id": "Hypervisor Berjalan Di Atas OS." },
  { "en": "Apa Itu vSwitch (Virtual Switch)?", "id": "Switch Virtual Untuk VM." },
  { "en": "Apa Itu VPC (Virtual Private Cloud)?", "id": "Jaringan Pribadi Virtual Di Cloud." },
  { "en": "Apa Itu Security Group (Cloud)?", "id": "Firewall Virtual Untuk Instance Cloud." },
  { "en": "Apa Itu AWS (Amazon Web Services) Transit Gateway?", "id": "Hub Jaringan Penghubung VPC." },
  { "en": "Apa Itu Standar IEEE 802.11a?", "id": "Standar Wi-Fi (5 GHz, 54 Mbps)." },
  { "en": "Apa Itu Standar IEEE 802.11b?", "id": "Standar Wi-Fi (2.4 GHz, 11 Mbps)." },
  { "en": "Apa Itu Standar IEEE 802.11g?", "id": "Standar Wi-Fi (2.4 GHz, 54 Mbps)." },
  { "en": "Apa Itu Standar IEEE 802.11n?", "id": "Standar Wi-Fi (2.4/5 GHz, MIMO)." },
  { "en": "Apa Itu Standar IEEE 802.11ac?", "id": "Standar Wi-Fi (5 GHz, VHT)." },
  { "en": "Apa Itu Standar IEEE 802.11ax?", "id": "Standar Wi-Fi (Wi-Fi 6, OFDMA)." },
  { "en": "Apa Itu Wi-Fi 6?", "id": "Nama Pemasaran IEEE 802.11ax." },
  { "en": "Apa Itu Wi-Fi 5?", "id": "Nama Pemasaran IEEE 802.11ac." },
  { "en": "Apa Itu Wi-Fi 4?", "id": "Nama Pemasaran IEEE 802.11n." },
  { "en": "Apa Itu Interferensi Co-Channel (Wi-Fi)?", "id": "Gangguan Dari AP Channel Sama." },
  { "en": "Apa Itu Interferensi Adjacent-Channel (Wi-Fi)?", "id": "Gangguan Dari AP Channel Berdekatan." },
  { "en": "Channel 2.4 GHz Yang Tidak Tumpang Tindih?", "id": "1, 6, 11 (Satu, Enam, Sebelas)." },
  { "en": "Apa Itu Site Survey (Nirkabel)?", "id": "Proses Perencanaan Penempatan AP." },
  { "en": "Apa Itu Heatmap (Wi-Fi)?", "id": "Peta Visual Kekuatan Sinyal." },
  { "en": "Apa Itu SSID (Service Set Identifier) Cloaking?", "id": "Menyembunyikan Nama Jaringan Wi-Fi." },
  { "en": "Apakah Menyembunyikan SSID (Service Set Identifier) Aman?", "id": "Tidak, Bukan Fitur Keamanan." },
  { "en": "Apa Itu MAC (Media Access Control) Filtering?", "id": "Membatasi Akses Berdasarkan Alamat MAC." },
  { "en": "Apakah MAC (Media Access Control) Filtering Aman?", "id": "Tidak, MAC Mudah Dipalsukan." },
  { "en": "Apa Kepanjangan Dari WEP (Wired Equivalent Privacy)?", "id": "Wired Equivalent Privacy." },
  { "en": "Apakah WEP (Wired Equivalent Privacy) Aman?", "id": "Sangat Tidak Aman, Mudah Dibobol." },
  { "en": "Apa Kepanjangan Dari WPA (Wi-Fi Protected Access)?", "id": "Wi-Fi Protected Access." },
  { "en": "Protokol Enkripsi Apa Digunakan WPA?", "id": "TKIP (Temporal Key Integrity Protocol)." },
  { "en": "Apa Kepanjangan Dari WPA2 (Wi-Fi Protected Access 2)?", "id": "Wi-Fi Protected Access 2." },
  { "en": "Protokol Enkripsi Apa Digunakan WPA2?", "id": "AES-CCMP (Lebih Kuat)." },
  { "en": "Apa Itu WPA (Wi-Fi Protected Access) Personal?", "id": "Mode WPA Menggunakan PSK (Password)." },
  { "en": "Apa Itu WPA (Wi-Fi Protected Access) Enterprise?", "id": "Mode WPA Menggunakan 802.1X (RADIUS)." },
  { "en": "Apa Itu PSK (Pre-Shared Key)?", "id": "Password Jaringan Wi-Fi Personal." },
  { "en": "Apa Fungsi EAP (Extensible Authentication Protocol)?", "id": "Kerangka Kerja Autentikasi (WPA Enterprise)." },
  { "en": "Apa Fungsi Server RADIUS?", "id": "Server Autentikasi Terpusat (WPA Enterprise)." },
  { "en": "Apa Kelebihan WPA3 (Wi-Fi Protected Access 3)?", "id": "Keamanan Lebih Kuat Dari WPA2." },
  { "en": "Apa Itu Diagram Jaringan Fisik?", "id": "Diagram Menggambarkan Lokasi Fisik Perangkat." },
  { "en": "Apa Itu Diagram Jaringan Logis?", "id": "Diagram Menggambarkan Aliran Data (IP, VLAN)." },
  { "en": "Apa Itu Rack Unit (U)?", "id": "Satuan Ukuran Tinggi Perangkat Rak." },
  { "en": "Berapa Tinggi 1U (Satu Rack Unit)?", "id": "1.75 Inci." },
  { "en": "Apa Itu Patch Panel?", "id": "Panel Terminasi Kabel Jaringan." },
  { "en": "Apa Fungsi Patch Panel?", "id": "Mengatur Kerapian Kabel Di Rak." },
  { "en": "Apa Itu Kabel UTP (Unshielded Twisted Pair)?", "id": "Kabel Pasangan Terpilin Tanpa Pelindung." },
  { "en": "Apa Itu Kabel STP (Shielded Twisted Pair)?", "id": "Kabel Pasangan Terpilin Dengan Pelindung." },
  { "en": "Apa Keuntungan STP (Shielded Twisted Pair) Dari UTP (Unshielded Twisted Pair)?", "id": "Tahan Terhadap Interferensi (EMI)." },
  { "en": "Apa Itu Standar T568A?", "id": "Standar Urutan Warna Kabel Ethernet." },
  { "en": "Apa Itu Standar T568B?", "id": "Standar Urutan Warna (Paling Umum)." },
  { "en": "Kapan Kabel Rollover Digunakan?", "id": "Koneksi Konsol Ke Perangkat Jaringan." },
  { "en": "Apa Itu Alat Crimper?", "id": "Alat Pemasang Konektor RJ45." },
  { "en": "Apa Itu Punch-Down Tool?", "id": "Alat Terminasi Kabel Ke Patch Panel." },
  { "en": "Apa Itu Cable Tester?", "id": "Alat Penguji Konektivitas Kabel." },
  { "en": "Apa Itu Tone Generator And Probe?", "id": "Alat Pelacak Kabel (Pencari Kabel)." },
  { "en": "Apa Itu Perintah 'Ping'?", "id": "Menguji Konektivitas Jaringan (ICMP)." },
  { "en": "Apa Itu Perintah 'Traceroute' (Tracert)?", "id": "Melacak Rute Paket Ke Tujuan." },
  { "en": "Apa Itu Perintah 'Ipconfig' (Windows)?", "id": "Menampilkan Konfigurasi IP Windows." },
  { "en": "Apa Itu Perintah 'Ifconfig' (Linux)?", "id": "Menampilkan Konfigurasi IP Linux." },
  { "en": "Apa Itu Perintah 'Nslookup'?", "id": "Menguji Kueri DNS (Domain Name System)." },
  { "en": "Apa Itu Perintah 'Netstat'?", "id": "Menampilkan Statistik Koneksi Jaringan." },
  { "en": "Apa Itu Perintah 'Arp -a'?", "id": "Menampilkan Tabel ARP (Address Resolution Protocol)." },
  { "en": "Apa Itu Troubleshooting Model OSI (Open Systems Interconnection)?", "id": "Metode Lapis Demi Lapis." },
  { "en": "Apa Itu Troubleshooting Bottom-Up?", "id": "Memulai Dari Lapis Fisik Ke Atas." },
  { "en": "Apa Itu Troubleshooting Top-Down?", "id": "Memulai Dari Lapis Aplikasi Ke Bawah." },
  { "en": "Apa Itu Troubleshooting Divide-and-Conquer?", "id": "Memulai Dari Lapis Tengah (Internet)." },
  { "en": "Masalah Apa Di Lapis Fisik?", "id": "Kabel Putus, Port Rusak, Sinyal Lemah." },
  { "en": "Masalah Apa Di Lapis Data Link?", "id": "Error MAC, Masalah Switch, Loop STP." },
  { "en": "Masalah Apa Di Lapis Jaringan?", "id": "Routing Salah, ACL, Subnet Mask." },
  { "en": "Masalah Apa Di Lapis Transport?", "id": "Port Diblokir Firewall, Masalah TCP." },
  { "en": "Masalah Apa Di Lapis Aplikasi?", "id": "Konfigurasi DNS, Layanan Mati." },
  { "en": "Apa Kepanjangan Dari DCE (Data Communications Equipment)?", "id": "Data Communications Equipment." },
  { "en": "Apa Itu DCE (Data Communications Equipment)?", "id": "Perangkat Penyedia Clock (Modem, CSU/DSU)." },
  { "en": "Apa Kepanjangan Dari DTE (Data Terminal Equipment)?", "id": "Data Terminal Equipment." },
  { "en": "Apa Itu DTE (Data Terminal Equipment)?", "id": "Perangkat Penerima Clock (Router, PC)." },
  { "en": "Koneksi Apa Menggunakan DCE (Data Communications Equipment)/DTE (Data Terminal Equipment)?", "id": "Koneksi Serial WAN." },
  { "en": "Sisi Mana Yang Mengatur Clock Rate?", "id": "Sisi DCE (Data Communications Equipment)." },
  { "en": "Apa Itu HDLC (High-Level Data Link Control)?", "id": "Protokol Enkapsulasi WAN Serial (Default Cisco)." },
  { "en": "Apakah HDLC (High-Level Data Link Control) Cisco Standar?", "id": "Tidak, Bersifat Proprietary (Milik Cisco)." },
  { "en": "Apa Itu PPP (Point-to-Point Protocol)?", "id": "Protokol Enkapsulasi WAN Standar (Terbuka)." },
  { "en": "Apa Kelebihan PPP (Point-to-Point Protocol) Dari HDLC (High-Level Data Link Control)?", "id": "Autentikasi, Kompresi, Multi-Protokol." },
  { "en": "Apa Fungsi LCP (Link Control Protocol)?", "id": "Membangun Mengelola Link Fisik PPP." },
  { "en": "Apa Fungsi NCP (Network Control Protocol)?", "id": "Mengkonfigurasi Protokol Lapis 3 (IP)." },
  { "en": "Apa Saja Tahapan Sesi PPP (Point-to-Point Protocol)?", "id": "Link Establishment, Autentikasi, Network." },
  { "en": "Apa Kepanjangan Dari PAP (Password Authentication Protocol)?", "id": "Password Authentication Protocol." },
  { "en": "Apa Itu PAP (Password Authentication Protocol)?", "id": "Autentikasi PPP (Kirim Password Teks)." },
  { "en": "Apakah PAP (Password Authentication Protocol) Aman?", "id": "Tidak Aman (Clear Text)." },
  { "en": "Apa Kepanjangan Dari CHAP (Challenge Handshake Authentication Protocol)?", "id": "Challenge Handshake Authentication Protocol." },
  { "en": "Apa Itu CHAP (Challenge Handshake Authentication Protocol)?", "id": "Autentikasi PPP (Tiga Arah, Terenkripsi)." },
  { "en": "Bagaimana CHAP (Challenge Handshake Authentication Protocol) Bekerja?", "id": "Challenge, Response (Hash), Verifikasi." },
  { "en": "Mana Lebih Aman, PAP (Password Authentication Protocol) Atau CHAP (Challenge Handshake Authentication Protocol)?", "id": "CHAP (Challenge Handshake Authentication Protocol)." },
  { "en": "Apa Kepanjangan Dari PPPoE (PPP over Ethernet)?", "id": "Point-to-Point Protocol over Ethernet." },
  { "en": "Apa Fungsi PPPoE (PPP over Ethernet)?", "id": "Menjalankan Sesi PPP Di Jaringan Ethernet." },
  { "en": "Dimana PPPoE (PPP over Ethernet) Umum Digunakan?", "id": "Koneksi Internet DSL (Digital Subscriber Line)." },
  { "en": "Apa Itu Server PPPoE (PPP over Ethernet)?", "id": "Server Menerima Koneksi PPPoE (ISP)." },
  { "en": "Apa Itu Klien PPPoE (PPP over Ethernet)?", "id": "Klien Memulai Koneksi (Router Rumah)." },
  { "en": "Apa Itu Virtualisasi Server?", "id": "Menjalankan Banyak Server Virtual Satu Fisik." },
  { "en": "Apa Itu Virtualisasi Jaringan?", "id": "Membuat Jaringan Virtual (VLAN, VRF)." },
  { "en": "Apa Itu Virtualisasi Penyimpanan?", "id": "Menggabungkan Penyimpanan Fisik (SAN)." },
  { "en": "Apa Itu VMware?", "id": "Perusahaan Perangkat Lunak Virtualisasi Populer." },
  { "en": "Apa Itu VMware ESXi?", "id": "Hypervisor Tipe 1 (Bare Metal) VMware." },
  { "en": "Apa Itu vCenter Server?", "id": "Manajemen Terpusat Infrastruktur VMware." },
  { "en": "Apa Itu Microsoft Hyper-V?", "id": "Platform Virtualisasi Milik Microsoft." },
  { "en": "Apa Itu KVM (Kernel-based Virtual Machine)?", "id": "Solusi Virtualisasi Di Kernel Linux." },
  { "en": "Apa Kepanjangan Dari KVM (Kernel-based Virtual Machine)?", "id": "Kernel-based Virtual Machine." },
  { "en": "Apa Itu VirtualBox?", "id": "Hypervisor Tipe 2 (Hosted) Gratis." },
  { "en": "Apa Itu Kontainer (Containerization)?", "id": "Virtualisasi Lapis Sistem Operasi (Ringan)." },
  { "en": "Apa Itu Docker?", "id": "Platform Populer Untuk Kontainer." },
  { "en": "Apa Itu Kubernetes (K8s)?", "id": "Platform Orkestrasi Kontainer (Manajemen)." },
  { "en": "Apa Kepanjangan Dari K8s (Kubernetes)?", "id": "Kubernetes." },
  { "en": "Apa Beda VM (Virtual Machine) Dan Kontainer?", "id": "VM Punya OS, Kontainer Berbagi OS." },
  { "en": "Apa Itu Microservices?", "id": "Arsitektur Aplikasi (Layanan Kecil Independen)." },
  { "en": "Apa Itu Cloud Publik (Public Cloud)?", "id": "Layanan Cloud Oleh Pihak Ketiga (AWS)." },
  { "en": "Apa Itu Cloud Privat (Private Cloud)?", "id": "Layanan Cloud Internal Satu Organisasi." },
  { "en": "Apa Itu Cloud Hibrida (Hybrid Cloud)?", "id": "Gabungan Cloud Publik Dan Privat." },
  { "en": "Apa Itu Cloud Komunitas (Community Cloud)?", "id": "Cloud Dibagi Antar Organisasi." },
  { "en": "Apa Itu Multi-Cloud?", "id": "Menggunakan Beberapa Penyedia Cloud Publik." },
  { "en": "Apa Itu AWS (Amazon Web Services)?", "id": "Penyedia Layanan Cloud Publik Amazon." },
  { "en": "Apa Itu Microsoft Azure?", "id": "Penyedia Layanan Cloud Publik Microsoft." },
  { "en": "Apa Itu GCP (Google Cloud Platform)?", "id": "Penyedia Layanan Cloud Publik Google." },
  { "en": "Apa Itu Region (Cloud)?", "id": "Area Geografis (Kumpulan AZ)." },
  { "en": "Apa Itu Elasticity (Cloud)?", "id": "Kemampuan Skala Otomatis Cepat." },
  { "en": "Apa Itu Scalability (Cloud)?", "id": "Kemampuan Menambah Kapasitas." },
  { "en": "Apa Itu Vertical Scaling (Scale Up)?", "id": "Menambah Sumber Daya (CPU, RAM) Server." },
  { "en": "Apa Itu Horizontal Scaling (Scale Out)?", "id": "Menambah Jumlah Server." },
  { "en": "Apa Itu Pay-As-You-Go?", "id": "Model Pembayaran Cloud (Sesuai Pemakaian)." },
  { "en": "Apa Itu Serverless Computing?", "id": "Model Cloud (Fungsi Tanpa Server)." },
  { "en": "Apa Itu FaaS (Function as a Service)?", "id": "Kategori Layanan Serverless Computing." },
  { "en": "Apa Kepanjangan Dari FaaS (Function as a Service)?", "id": "Function as a Service." },
  { "en": "Apa Itu AWS (Amazon Web Services) Lambda?", "id": "Layanan FaaS Milik AWS." },
  { "en": "Apa Itu CDN (Content Delivery Network)?", "id": "Jaringan Server Cache Konten." },
  { "en": "Apa Fungsi CDN (Content Delivery Network)?", "id": "Mempercepat Pengiriman Konten Global." },
  { "en": "Apa Itu Edge Location (CDN)?", "id": "Lokasi Server CDN Dekat Pengguna." },
  { "en": "Apa Itu IoT (Internet of Things)?", "id": "Jaringan Perangkat Fisik Terhubung Internet." },
  { "en": "Apa Itu Sensor?", "id": "Perangkat Pengukur Data Fisik." },
  { "en": "Apa Itu Aktuator?", "id": "Perangkat Penggerak (Merespon Sinyal)." },
  { "en": "Apa Itu Gateway IoT (Internet of Things)?", "id": "Perantara Perangkat IoT Ke Cloud." },
  { "en": "Apa Kepanjangan Dari MQTT (Message Queuing Telemetry Transport)?", "id": "Message Queuing Telemetry Transport." },
  { "en": "Apa Itu MQTT (Message Queuing Telemetry Transport)?", "id": "Protokol Pesan IoT (Ringan)." },
  { "en": "Apa Itu Model Publish/Subscribe (MQTT)?", "id": "Model Komunikasi MQTT (Broker)." },
  { "en": "Apa Itu Broker (MQTT)?", "id": "Server Pusat Pesan MQTT." },
  { "en": "Apa Kepanjangan Dari CoAP (Constrained Application Protocol)?", "id": "Constrained Application Protocol." },
  { "en": "Apa Itu CoAP (Constrained Application Protocol)?", "id": "Protokol IoT (Mirip HTTP, Ringan)." },
  { "en": "Apa Itu LPWAN (Low-Power Wide-Area Network)?", "id": "Jaringan IoT Jarak Jauh Daya Rendah." },
  { "en": "Contoh Teknologi LPWAN (Low-Power Wide-Area Network)?", "id": "LoRaWAN, Sigfox, NB-IoT." },
  { "en": "Apa Itu Topologi Bintang (LoRaWAN)?", "id": "Gateway Terhubung Ke Server Pusat." },
  { "en": "Apa Itu Sigfox?", "id": "Teknologi LPWAN (Low-Power Wide-Area Network) Ultra-Narrowband." },
  { "en": "Apa Itu NB-IoT (Narrowband-IoT)?", "id": "Standar IoT (Internet of Things) Seluler (LTE)." },
  { "en": "Apa Kepanjangan Dari NB-IoT (Narrowband-Internet of Things)?", "id": "Narrowband-Internet of Things." },
  { "en": "Apa Itu LTE-M (Long-Term Evolution for Machines)?", "id": "Standar IoT (Internet of Things) Seluler (LTE)." },
  { "en": "Apa Kepanjangan Dari LTE-M (Long-Term Evolution for Machines)?", "id": "Long-Term Evolution for Machines." },
  { "en": "Apa Beda NB-IoT Dan LTE-M?", "id": "LTE-M Mendukung Suara Mobilitas." },
  { "en": "Apa Itu Z-Wave?", "id": "Protokol Nirkabel Jaringan Mesh (Rumah Pintar)." },
  { "en": "Apa Itu Zigbee?", "id": "Standar Nirkabel (IEEE 802.15.4) Mesh." },
  { "en": "Frekuensi Apa Digunakan Zigbee?", "id": "2.4 Giga Hertz (GHz) (Umumnya)." },
  { "en": "Apa Itu Thread (Protokol Jaringan)?", "id": "Protokol Mesh IPV6 Untuk IoT." },
  { "en": "Apa Itu Matter (Standar)?", "id": "Standar Interoperabilitas Perangkat Rumah Pintar." },
  { "en": "Apa Itu Fog Computing?", "id": "Lapisan Komputasi Antara Edge Cloud." },
  { "en": "Apa Beda Edge Dan Fog Computing?", "id": "Fog Lapisan Agregasi, Edge Di Perangkat." },
  { "en": "Apa Itu Keamanan Siber (Cybersecurity)?", "id": "Praktik Melindungi Sistem Jaringan Data." },
  { "en": "Apa Itu CIA (Confidentiality, Integrity, Availability) Triad?", "id": "Tiga Prinsip Dasar Keamanan Informasi." },
  { "en": "Apa Itu Confidentiality (Kerahasiaan)?", "id": "Menjaga Data Rahasia (Akses Ilegal)." },
  { "en": "Apa Itu Integrity (Integritas)?", "id": "Menjaga Keaslian Akurasi Data." },
  { "en": "Apa Itu Availability (Ketersediaan)?", "id": "Memastikan Data Sistem Dapat Diakses." },
  { "en": "Apa Itu Ancaman (Threat)?", "id": "Potensi Bahaya Yang Mengeksploitasi Kerentanan." },
  { "en": "Apa Itu Kerentanan (Vulnerability)?", "id": "Kelemahan Dalam Sistem Jaringan." },
  { "en": "Apa Itu Risiko (Risk)?", "id": "Kemungkinan Ancaman Mengeksploitasi Kerentanan." },
  { "en": "Apa Itu Exploit?", "id": "Metode Memanfaatkan Kerentanan." },
  { "en": "Apa Itu Zero-Day Attack?", "id": "Serangan Terhadap Kerentanan Belum Diketahui." },
  { "en": "Apa Itu Malware?", "id": "Perangkat Lunak Berbahaya (Virus, Worm)." },
  { "en": "Apa Itu Virus?", "id": "Malware Memerlukan Inang (File) Menyebar." },
  { "en": "Apa Itu Worm?", "id": "Malware Menyebar Sendiri Antar Jaringan." },
  { "en": "Apa Itu Trojan?", "id": "Malware Menyamar Sebagai Perangkat Lunak Legal." },
  { "en": "Apa Itu Adware?", "id": "Malware Menampilkan Iklan Tidak Diinginkan." },
  { "en": "Apa Itu Rootkit?", "id": "Malware Menyembunyikan Diri (Akses Root)." },
  { "en": "Apa Itu Keylogger?", "id": "Malware Merekam Setiap Ketukan Tombol." },
  { "en": "Apa Itu Botnet?", "id": "Jaringan Komputer Terinfeksi (Zombie)." },
  { "en": "Apa Itu Serangan DDoS (Distributed Denial of Service)?", "id": "Serangan Banjir Trafik Dari Botnet." },
  { "en": "Apa Itu Serangan DoS (Denial of Service)?", "id": "Serangan Banjir Trafik (Satu Sumber)." },
  { "en": "Apa Itu Phishing?", "id": "Penipuan Mendapatkan Informasi Sensitif (Email)." },
  { "en": "Apa Itu Spear Phishing?", "id": "Phishing Tertarget Pada Individu Tertentu." },
  { "en": "Apa Itu Whaling?", "id": "Spear Phishing Menargetkan Eksekutif Tinggi." },
  { "en": "Apa Itu Vishing?", "id": "Phishing Melalui Panggilan Suara (Voice)." },
  { "en": "Apa Itu Smishing?", "id": "Phishing Melalui Pesan Teks (SMS)." },
  { "en": "Apa Itu Social Engineering?", "id": "Manipulasi Psikologis Mendapatkan Akses." },
  { "en": "Apa Itu Tailgating (Piggybacking)?", "id": "Mengikuti Orang Lain Masuk Area Aman." },
  { "en": "Apa Itu Shoulder Surfing?", "id": "Mengintip Informasi Rahasia (Layar, Papan Ketik)." },
  { "en": "Apa Itu Dumpster Diving?", "id": "Mencari Informasi Berharga Di Sampah." },
  { "en": "Apa Itu Man-in-the-Middle (MITM) Attack?", "id": "Serangan Pencegatan Komunikasi Dua Pihak." },
  { "en": "Apa Kepanjangan Dari MITM (Man-in-the-Middle)?", "id": "Man-in-the-Middle." },
  { "en": "Apa Itu ARP (Address Resolution Protocol) Poisoning?", "id": "Metode MITM (Memalsukan Cache ARP)." },
  { "en": "Apa Itu DNS (Domain Name System) Poisoning?", "id": "Metode MITM (Memalsukan Cache DNS)." },
  { "en": "Apa Itu SQL (Structured Query Language) Injection?", "id": "Serangan Menyisipkan Perintah SQL Jahat." },
  { "en": "Apa Itu Cross-Site Scripting (XSS)?", "id": "Serangan Menyisipkan Skrip Jahat Website." },
  { "en": "Apa Itu Stored XSS (Cross-Site Scripting)?", "id": "Skrip Jahat Disimpan Permanen Di Server." },
  { "en": "Apa Itu Reflected XSS (Cross-Site Scripting)?", "id": "Skrip Jahat Dipantulkan (Link, URL)." },
  { "en": "Apa Itu DOM-based XSS (Cross-Site Scripting)?", "id": "Serangan Terjadi Sepenuhnya Di Sisi Klien." },
  { "en": "Apa Kepanjangan Dari CSRF (Cross-Site Request Forgery)?", "id": "Cross-Site Request Forgery." },
  { "en": "Apa Itu CSRF (Cross-Site Request Forgery)?", "id": "Serangan Memaksa Pengguna (Aksi Ilegal)." },
  { "en": "Apa Itu Brute Force Attack?", "id": "Serangan Menebak Password (Semua Kombinasi)." },
  { "en": "Apa Itu Dictionary Attack?", "id": "Serangan Menebak Password (Daftar Kata)." },
  { "en": "Apa Itu Rainbow Table Attack?", "id": "Serangan Menggunakan Hash Password (Tabel)." },
  { "en": "Apa Itu Salting (Password)?", "id": "Menambahkan Data Acak Sebelum Hashing." },
  { "en": "Apa Fungsi Salting?", "id": "Mencegah Serangan Rainbow Table." },
  { "en": "Apa Itu Firewall?", "id": "Perangkat Keamanan Penyaring Lalu Lintas." },
  { "en": "Apa Itu Stateless Firewall?", "id": "Firewall Memeriksa Header Paket (Statik)." },
  { "en": "Apa Itu Stateful Firewall?", "id": "Firewall Melacak Status Koneksi Aktif." },
  { "en": "Apa Itu Next-Generation Firewall (NGFW)?", "id": "Firewall (Stateful, DPI, IPS)." },
  { "en": "Apa Itu Web Application Firewall (WAF)?", "id": "Firewall Khusus Melindungi Aplikasi Web." },
  { "en": "Apa Itu Intrusion Detection System (IDS)?", "id": "Sistem Pendeteksi Aktivitas Mencurigakan." },
  { "en": "Apa Itu Intrusion Prevention System (IPS)?", "id": "Sistem Pendeteksi Pencegah Intrusi." },
  { "en": "Apa Beda IDS (Intrusion Detection System) Dan IPS (Intrusion Prevention System)?", "id": "IDS Mendeteksi, IPS Mencegah (Blokir)." },
  { "en": "Apa Itu NIDS (Network IDS)?", "id": "IDS Yang Memantau Lalu Lintas Jaringan." },
  { "en": "Apa Itu HIDS (Host-based IDS)?", "id": "IDS Yang Memantau Aktivitas Host." },
  { "en": "Apa Itu Signature-Based Detection (IDS/IPS)?", "id": "Deteksi Berbasis Pola Serangan Dikenal." },
  { "en": "Apa Itu Anomaly-Based Detection (IDS/IPS)?", "id": "Deteksi Berbasis Penyimpangan Perilaku Normal." },
  { "en": "Apa Itu False Positive (IDS/IPS)?", "id": "Peringatan Palsu (Aktivitas Normal Dianggap Serangan)." },
  { "en": "Apa Itu False Negative (IDS/IPS)?", "id": "Kegagalan Deteksi (Serangan Dianggap Normal)." },
  { "en": "Apa Itu Honeynet?", "id": "Jaringan Berisi Beberapa Honeypot." },
  { "en": "Apa Itu DMZ (DeMilitarized Zone)?", "id": "Zona Jaringan Terisolasi (Server Publik)." },
  { "en": "Apa Tujuan DMZ (DeMilitarized Zone)?", "id": "Melindungi Jaringan Internal Dari Eksternal." },
  { "en": "Apa Itu Air Gap?", "id": "Isolasi Fisik Jaringan (Tidak Terhubung)." },
  { "en": "Apa Itu Zero Trust Architecture (ZTA)?", "id": "Model Keamanan (Jangan Percaya, Verifikasi)." },
  { "en": "Apa Prinsip Least Privilege?", "id": "Memberikan Hak Akses Minimal." },
  { "en": "Apa Itu Defense in Depth?", "id": "Strategi Keamanan Berlapis-Lapis." },
  { "en": "Apa Itu Penetration Testing (Pentest)?", "id": "Simulasi Serangan Etis (Uji Keamanan)." },
  { "en": "Apa Itu Vulnerability Assessment?", "id": "Proses Identifikasi Kerentanan." },
  { "en": "Apa Beda Pentest Dan Vulnerability Assessment?", "id": "Pentest Eksploitasi, Assessment Identifikasi." },
  { "en": "Apa Itu White Box Testing?", "id": "Pengujian Dengan Pengetahuan Penuh Sistem." },
  { "en": "Apa Itu Black Box Testing?", "id": "Pengujian Tanpa Pengetahuan Sistem." },
  { "en": "Apa Itu Grey Box Testing?", "id": "Pengujian Dengan Pengetahuan Terbatas Sistem." },
  { "en": "Apa Itu Threat Actor?", "id": "Pihak Yang Melakukan Ancaman Siber." },
  { "en": "Apa Itu Script Kiddie?", "id": "Peretas Pemula Menggunakan Alat Orang Lain." },
  { "en": "Apa Itu Hacktivist?", "id": "Peretas Dengan Motivasi Politik Sosial." },
  { "en": "Apa Itu Insider Threat?", "id": "Ancaman Dari Dalam Organisasi (Karyawan)." },
  { "en": "Apa Itu Advanced Persistent Threat (APT)?", "id": "Serangan Canggih Jangka Panjang (Tersembunyi)." },
  { "en": "Apa Kepanjangan Dari APT (Advanced Persistent Threat)?", "id": "Advanced Persistent Threat." },
  { "en": "Apa Itu Cyber Kill Chain?", "id": "Tahapan Model Serangan Siber." },
  { "en": "Sebutkan Tahap Awal Cyber Kill Chain?", "id": "Reconnaissance (Pengintaian)." },
  { "en": "Sebutkan Tahap Akhir Cyber Kill Chain?", "id": "Actions on Objectives (Tujuan Akhir)." },
  { "en": "Apa Itu MITRE ATT&CK Framework?", "id": "Database Taktik Teknik Serangan." },
  { "en": "Apa Kepanjangan Dari TTP (Tactics, Techniques, and Procedures)?", "id": "Tactics, Techniques, and Procedures." },
  { "en": "Apa Itu TTP (Tactics, Techniques, and Procedures)?", "id": "Metodologi Yang Digunakan Penyerang." },
  { "en": "Apa Itu Threat Intelligence?", "id": "Informasi Intelijen Mengenai Ancaman Siber." },
  { "en": "Apa Itu Open-Source Intelligence (OSINT)?", "id": "Intelijen Dari Sumber Terbuka Publik." },
  { "en": "Apa Kepanjangan Dari OSINT (Open-Source Intelligence)?", "id": "Open-Source Intelligence." },
  { "en": "Apa Kepanjangan Dari IOC (Indicator of Compromise)?", "id": "Indicator of Compromise." },
  { "en": "Apa Itu IOC (Indicator of Compromise)?", "id": "Bukti Forensik Terjadinya Insiden." },
  { "en": "Sebutkan Contoh IOC (Indicator of Compromise)?", "id": "Alamat IP, Hash File, Domain." },
  { "en": "Apa Kepanjangan Dari IOA (Indicator of Attack)?", "id": "Indicator of Attack." },
  { "en": "Apa Itu IOA (Indicator of Attack)?", "id": "Indikator Serangan Sedang Berlangsung." },
  { "en": "Apa Itu SIEM (Security Information and Event Management)?", "id": "Manajemen Informasi Peristiwa Keamanan." },
  { "en": "Apa Itu Korelasi Log?", "id": "Menghubungkan Peristiwa Log Berbeda." },
  { "en": "Apa Itu SOAR (Security Orchestration, Automation, Response)?", "id": "Otomatisasi Respon Insiden Keamanan." },
  { "en": "Apa Kepanjangan Dari SOAR (Security Orchestration, Automation, Response)?", "id": "Security Orchestration, Automation, Response." },
  { "en": "Apa Itu Playbook (SOAR)?", "id": "Alur Kerja Otomatis Respon Insiden." },
  { "en": "Apa Itu Incident Response (IR)?", "id": "Proses Menanggapi Insiden Keamanan." },
  { "en": "Apa Kepanjangan Dari IR (Incident Response)?", "id": "Incident Response." },
  { "en": "Sebutkan Tahapan Incident Response (IR)?", "id": "Preparation, Identification, Containment, Eradication." },
  { "en": "Apa Itu Tahap Containment (IR)?", "id": "Tahap Pembatasan Penyebaran Insiden." },
  { "en": "Apa Itu Tahap Eradication (IR)?", "id": "Tahap Penghapusan Akar Penyebab Insiden." },
  { "en": "Apa Itu Tahap Recovery (IR)?", "id": "Tahap Pemulihan Sistem Normal." },
  { "en": "Apa Itu Tahap Lessons Learned (IR)?", "id": "Tahap Pembelajaran Pasca Insiden." },
  { "en": "Apa Itu Forensik Digital?", "id": "Ilmu Investigasi Bukti Digital." },
  { "en": "Apa Itu Chain of Custody?", "id": "Catatan Kronologis Penanganan Barang Bukti." },
  { "en": "Apa Itu Order of Volatility?", "id": "Urutan Pengumpulan Data (Volatil Dahulu)." },
  { "en": "Apa Data Paling Volatil?", "id": "Register CPU, Cache, RAM." },
  { "en": "Apa Itu Data Non-Volatil?", "id": "Data Tersimpan Permanen (Hard Disk)." },
  { "en": "Apa Itu Hashing (Forensik)?", "id": "Membuat Sidik Jari Digital File." },
  { "en": "Apa Fungsi Hashing (Forensik)?", "id": "Memvalidasi Integritas Barang Bukti." },
  { "en": "Apa Itu Image Forensik?", "id": "Salinan Bit-Per-Bit Media Penyimpanan." },
  { "en": "Apa Itu Slack Space?", "id": "Ruang Sisa Cluster File." },
  { "en": "Apa Itu Unallocated Space?", "id": "Ruang Disk Belum Digunakan (Berisi Data)." },
  { "en": "Apa Itu Steganografi?", "id": "Seni Menyembunyikan Data Dalam Media." },
  { "en": "Apa Itu Kriptografi?", "id": "Ilmu Mengamankan Pesan (Enkripsi)." },
  { "en": "Apa Itu Enkripsi Simetris?", "id": "Enkripsi Menggunakan Satu Kunci Sama." },
  { "en": "Contoh Algoritma Simetris?", "id": "AES, DES, 3DES, RC4." },
  { "en": "Apa Itu Enkripsi Asimetris?", "id": "Enkripsi Menggunakan Dua Kunci Berbeda." },
  { "en": "Nama Lain Enkripsi Asimetris?", "id": "Kriptografi Kunci Publik." },
  { "en": "Contoh Algoritma Asimetris?", "id": "RSA, ECC, Diffie-Hellman." },
  { "en": "Apa Itu Kunci Publik (Public Key)?", "id": "Kunci Untuk Enkripsi (Boleh Dibagi)." },
  { "en": "Apa Itu Kunci Privat (Private Key)?", "id": "Kunci Untuk Dekripsi (Harus Rahasia)." },
  { "en": "Apa Itu Tanda Tangan Digital?", "id": "Membuktikan Keaslian Integritas Pesan." },
  { "en": "Bagaimana Tanda Tangan Digital Dibuat?", "id": "Hash Pesan Dienkripsi Kunci Privat." },
  { "en": "Bagaimana Tanda Tangan Digital Diverifikasi?", "id": "Dekripsi Kunci Publik, Bandingkan Hash." },
  { "en": "Apa Itu Algoritma Hashing?", "id": "Fungsi Satu Arah (Membuat Hash)." },
  { "en": "Sebutkan Contoh Algoritma Hashing?", "id": "MD5, SHA-1, SHA-256." },
  { "en": "Apakah MD5 (Message Digest 5) Aman?", "id": "Tidak, Rentan Kolisi (Collision)." },
  { "en": "Apa Itu SHA-256 (Secure Hash Algorithm 256)?", "id": "Algoritma Hash Aman (256-bit)." },
  { "en": "Apa Itu Kolisi (Hash Collision)?", "id": "Dua Input Berbeda Menghasilkan Hash Sama." },
  { "en": "Apa Fungsi PKI (Public Key Infrastructure)?", "id": "Mengelola Kunci Publik Sertifikat Digital." },
  { "en": "Apa Itu Sertifikat Digital?", "id": "Identitas Digital Mengikat Kunci Publik." },
  { "en": "Apa Standar Sertifikat Digital?", "id": "X.509." },
  { "en": "Apa Fungsi CA (Certificate Authority)?", "id": "Menerbitkan Memverifikasi Sertifikat Digital." },
  { "en": "Apa Itu Intermediate CA (Certificate Authority)?", "id": "Otoritas Sertifikat Perantara (Bawahan Root)." },
  { "en": "Apa Itu CRL (Certificate Revocation List)?", "id": "Daftar Sertifikat Yang Dicabut (Tidak Valid)." },
  { "en": "Apa Itu OCSP (Online Certificate Status Protocol) Stapling?", "id": "Optimalisasi OCSP (Mengurangi Beban)." },
  { "en": "Apakah SSL (Secure Sockets Layer) Masih Aman?", "id": "Tidak, Sudah Digantikan TLS." },
  { "en": "Apa Fungsi TLS (Transport Layer Security)?", "id": "Mengamankan Komunikasi (HTTPS, SMTPS)." },
  { "en": "Apa Itu TLS (Transport Layer Security) Handshake?", "id": "Proses Negosiasi Sesi Aman TLS." },
  { "en": "Apa Itu Cipher Suite?", "id": "Kombinasi Algoritma Keamanan TLS." },
  { "en": "Apa Itu Manajemen Risiko?", "id": "Proses Identifikasi Evaluasi Risiko." },
  { "en": "Apa Itu Penilaian Risiko (Risk Assessment)?", "id": "Proses Menganalisis Dampak Kemungkinan Risiko." },
  { "en": "Apa Itu Penilaian Kualitatif?", "id": "Penilaian Risiko (Rendah, Sedang, Tinggi)." },
  { "en": "Apa Itu Penilaian Kuantitatif?", "id": "Penilaian Risiko (Nilai Finansial, Angka)." },
  { "en": "Apa Kepanjangan Dari SLE (Single Loss Expectancy)?", "id": "Single Loss Expectancy." },
  { "en": "Apa Itu SLE (Single Loss Expectancy)?", "id": "Kerugian Finansial Satu Insiden." },
  { "en": "Apa Kepanjangan Dari ARO (Annualized Rate of Occurrence)?", "id": "Annualized Rate of Occurrence." },
  { "en": "Apa Itu ARO (Annualized Rate of Occurrence)?", "id": "Frekuensi Insiden Terjadi Per Tahun." },
  { "en": "Apa Kepanjangan Dari ALE (Annualized Loss Expectancy)?", "id": "Annualized Loss Expectancy." },
  { "en": "Apa Itu ALE (Annualized Loss Expectancy)?", "id": "Total Kerugian Finansial Per Tahun." },
  { "en": "Apa Rumus ALE (Annualized Loss Expectancy)?", "id": "SLE (Single Loss Expectancy) Dikali ARO." },
  { "en": "Apa Itu Risk Acceptance (Penerimaan Risiko)?", "id": "Menerima Risiko (Tidak Ambil Tindakan)." },
  { "en": "Apa Itu Risk Avoidance (Penghindaran Risiko)?", "id": "Menghindari Aktivitas Penyebab Risiko." },
  { "en": "Apa Itu Risk Mitigation (Mitigasi Risiko)?", "id": "Mengurangi Dampak Kemungkinan Risiko (Kontrol)." },
  { "en": "Apa Itu Risk Transference (Transfer Risiko)?", "id": "Memindahkan Risiko (Asuransi)." },
  { "en": "Apa Itu Kontrol Keamanan?", "id": "Tindakan Mengurangi Risiko." },
  { "en": "Apa Itu Kontrol Preventif?", "id": "Kontrol Mencegah Insiden (Firewall, Kunci)." },
  { "en": "Apa Itu Kontrol Detektif?", "id": "Kontrol Mendeteksi Insiden (IDS, CCTV)." },
  { "en": "Apa Itu Kontrol Korektif?", "id": "Kontrol Memperbaiki Dampak (Backup, Antivirus)." },
  { "en": "Apa Itu Kontrol Deterrent?", "id": "Kontrol Mencegah Penyerang (Peringatan)." },
  { "en": "Apa Itu Kontrol Kompensasi?", "id": "Kontrol Alternatif (Menggantikan Kontrol Lain)." },
  { "en": "Apa Itu Kontrol Fisik?", "id": "Kontrol Keamanan Fisik (Kunci, Pagar)." },
  { "en": "Apa Itu Kontrol Teknis (Logis)?", "id": "Kontrol Keamanan (Firewall, Enkripsi)." },
  { "en": "Apa Itu Kontrol Administratif?", "id": "Kontrol Keamanan (Kebijakan, Prosedur)." },
  { "en": "Apa Itu Kebijakan Keamanan?", "id": "Dokumen Aturan Keamanan Organisasi." },
  { "en": "Apa Itu Standar Keamanan?", "id": "Persyaratan Wajib (Mendukung Kebijakan)." },
  { "en": "Apa Itu Pedoman (Guideline)?", "id": "Rekomendasi Praktik Terbaik (Opsional)." },
  { "en": "Apa Itu Prosedur?", "id": "Langkah Detail Melakukan Tugas." },
  { "en": "Apa Kepanjangan Dari AUP (Acceptable Use Policy)?", "id": "Acceptable Use Policy." },
  { "en": "Apa Itu AUP (Acceptable Use Policy)?", "id": "Kebijakan Penggunaan Aset Teknologi." },
  { "en": "Apa Itu BCP (Business Continuity Plan)?", "id": "Rencana Keberlangsungan Operasi Bisnis." },
  { "en": "Apa Kepanjangan Dari DRP (Disaster Recovery Plan)?", "id": "Disaster Recovery Plan." },
  { "en": "Apa Itu DRP (Disaster Recovery Plan)?", "id": "Rencana Pemulihan Pasca Bencana (Fokus IT)." },
  { "en": "Apa Beda BCP (Business Continuity Plan) Dan DRP (Disaster Recovery Plan)?", "id": "BCP Bisnis, DRP Teknologi Informasi." },
  { "en": "Apa Kepanjangan Dari BIA (Business Impact Analysis)?", "id": "Business Impact Analysis." },
  { "en": "Apa Fungsi BIA (Business Impact Analysis)?", "id": "Menganalisis Dampak Gangguan Bisnis." },
  { "en": "Apa Itu RTO (Recovery Time Objective)?", "id": "Target Waktu Maksimal Pemulihan Layanan." },
  { "en": "Apa Itu RPO (Recovery Point Objective)?", "id": "Target Toleransi Kehilangan Data Maksimal." },
  { "en": "Apa Itu MTBF (Mean Time Between Failures)?", "id": "Rata-Rata Waktu Antar Kegagalan." },
  { "en": "Apa Itu MTTR (Mean Time To Repair)?", "id": "Rata-Rata Waktu Perbaikan Kerusakan." },
  { "en": "Apa Itu High Availability (HA)?", "id": "Ketersediaan Sistem Sangat Tinggi." },
  { "en": "Apa Kepanjangan Dari HA (High Availability)?", "id": "High Availability." },
  { "en": "Bagaimana Mengukur Ketersediaan (Availability)?", "id": "Menggunakan Persentase (Contoh 99.9%)." },
  { "en": "Apa Itu 'Five Nines'?", "id": "Ketersediaan 99.999%." },
  { "en": "Apa Itu Fault Tolerance?", "id": "Kemampuan Sistem Tetap Beroperasi (Gagal)." },
  { "en": "Apa Itu Redundansi?", "id": "Duplikasi Komponen Kritis (Cadangan)." },
  { "en": "Apa Itu Clustering?", "id": "Mengelompokkan Server (Failover, Load Balancing)." },
  { "en": "Apa Itu Active-Passive Cluster?", "id": "Satu Server Aktif, Lainnya Pasif (Cadangan)." },
  { "en": "Apa Itu Active-Active Cluster?", "id": "Semua Server Aktif (Load Balancing)." },
  { "en": "Apa Itu Backup?", "id": "Penyalinan Data Cadangan." },
  { "en": "Apa Itu Differential Backup?", "id": "Menyalin Data Berubah (Sejak Full Terakhir)." },
  { "en": "Apa Itu Incremental Backup?", "id": "Menyalin Data Berubah (Sejak Backup Terakhir)." },
  { "en": "Mana Paling Cepat Proses Backup?", "id": "Incremental Backup." },
  { "en": "Mana Paling Cepat Proses Restore?", "id": "Full Backup." },
  { "en": "Apa Itu Snapshot?", "id": "Gambaran Status Sistem (VM) Sesaat." },
  { "en": "Apa Itu Hot Site?", "id": "Situs Pemulihan Bencana (Siap Pakai)." },
  { "en": "Apa Itu Cold Site?", "id": "Situs Pemulihan Bencana (Fasilitas Kosong)." },
  { "en": "Apa Itu Warm Site?", "id": "Situs Pemulihan Bencana (Setengah Siap)." },
  { "en": "Apa Fungsi UPS (Uninterruptible Power Supply)?", "id": "Daya Cadangan Jangka Pendek (Baterai)." },
  { "en": "Apa Itu Generator?", "id": "Daya Cadangan Jangka Panjang (Bahan Bakar)." },
  { "en": "Apa Itu Surge Protector?", "id": "Pelindung Lonjakan Listrik." },
  { "en": "Apa Itu PDU (Power Distribution Unit)?", "id": "Distributor Daya Listrik Di Rak." },
  { "en": "Apa Itu Keamanan Fisik?", "id": "Melindungi Gedung, Aset, Manusia." },
  { "en": "Contoh Kontrol Keamanan Fisik?", "id": "Kunci, Pagar, CCTV, Penjaga." },
  { "en": "Apa Itu Mantraps?", "id": "Sistem Pintu Ganda Keamanan Tinggi." },
  { "en": "Apa Itu Biometrik?", "id": "Autentikasi Berbasis Ciri Fisik (Sidik Jari)." },
  { "en": "Apa Itu Access Control Vestibule?", "id": "Nama Lain Mantraps." },
  { "en": "Apa Itu RFID (Radio-Frequency Identification) Badge?", "id": "Kartu Akses Menggunakan RFID." },
  { "en": "Apa Itu Proximity Card?", "id": "Kartu Akses (Tap, Jarak Dekat)." },
  { "en": "Apa Itu Smart Card?", "id": "Kartu Akses Dengan Chip Internal." },
  { "en": "Apa Itu Cable Lock?", "id": "Kunci Pengaman Fisik (Laptop)." },
  { "en": "Apa Itu Server Lock?", "id": "Kunci Pengaman Rak Server." },
  { "en": "Apa Itu Privacy Screen?", "id": "Filter Layar (Mencegah Shoulder Surfing)." },
  { "en": "Apa Itu Faraday Cage?", "id": "Ruangan Pelindung Sinyal Elektromagnetik." },
  { "en": "Apa Fungsi Faraday Cage?", "id": "Mencegah Penyadap Sinyal Nirkabel." },
  { "en": "Apa Itu Air Gapping?", "id": "Isolasi Fisik Jaringan (Tidak Terhubung)." },
  { "en": "Apa Itu Sistem Pemadam Api?", "id": "Sistem Proteksi Kebakaran (Sprinkler)." },
  { "en": "Apa Itu FM-200?", "id": "Gas Pemadam Api (Aman Elektronik)." },
  { "en": "Apa Kepanjangan Dari HVAC (Heating, Ventilation, and Air Conditioning)?", "id": "Heating, Ventilation, and Air Conditioning." },
  { "en": "Apa Fungsi HVAC (Heating, Ventilation, and Air Conditioning)?", "id": "Mengatur Suhu Kelembaban Ruangan." },
  { "en": "Apa Itu Hot Aisle?", "id": "Lorong Pembuangan Udara Panas Rak." },
  { "en": "Apa Itu Cold Aisle?", "id": "Lorong Pemasukan Udara Dingin Rak." },
  { "en": "Apa Itu Containment (Data Center)?", "id": "Pemisahan Udara Panas Dingin." },
  { "en": "Apa Itu EMI (Electro-Magnetic Interference)?", "id": "Gangguan Elektromagnetik." },
  { "en": "Apa Kepanjangan Dari EMI (Electro-Magnetic Interference)?", "id": "Electro-Magnetic Interference." },
  { "en": "Apa Itu RFI (Radio-Frequency Interference)?", "id": "Gangguan Frekuensi Radio." },
  { "en": "Apa Kepanjangan Dari RFI (Radio-Frequency Interference)?", "id": "Radio-Frequency Interference." },
  { "en": "Apa Itu Shielding (Pelindung)?", "id": "Melindungi Kabel Dari EMI/RFI." },
  { "en": "Apa Itu Grounding (Pentanahan)?", "id": "Menghubungkan Sirkuit Ke Tanah (Keamanan)." },
  { "en": "Apa Itu ESD (Electrostatic Discharge)?", "id": "Pelepasan Listrik Statis (Merusak Komponen)." },
  { "en": "Apa Kepanjangan Dari ESD (Electrostatic Discharge)?", "id": "Electrostatic Discharge." },
  { "en": "Bagaimana Mencegah ESD (Electrostatic Discharge)?", "id": "Gunakan Gelang Anti-Statis." },
  { "en": "Apa Itu Standar ISO (International Organization for Standardization) 27001?", "id": "Standar Manajemen Keamanan Informasi (ISMS)." },
  { "en": "Apa Kepanjangan Dari ISMS (Information Security Management System)?", "id": "Information Security Management System." },
  { "en": "Apa Itu NIST (National Institute of Standards and Technology) Cybersecurity Framework?", "id": "Kerangka Kerja Keamanan Siber NIST." },
  { "en": "Apa Kepanjangan Dari NIST (National Institute of Standards and Technology)?", "id": "National Institute of Standards and Technology." },
  { "en": "Apa Kepanjangan Dari PCI DSS (Payment Card Industry Data Security Standard)?", "id": "Payment Card Industry Data Security Standard." },
  { "en": "Apa Itu PCI DSS (Payment Card Industry Data Security Standard)?", "id": "Standar Keamanan Data Kartu Pembayaran." },
  { "en": "Apa Kepanjangan Dari HIPAA (Health Insurance Portability and Accountability Act)?", "id": "Health Insurance Portability and Accountability Act." },
  { "en": "Apa Itu HIPAA (Health Insurance Portability and Accountability Act)?", "id": "Standar Keamanan Data Kesehatan (AS)." },
  { "en": "Apa Kepanjangan Dari GDPR (General Data Protection Regulation)?", "id": "General Data Protection Regulation." },
  { "en": "Apa Itu GDPR (General Data Protection Regulation)?", "id": "Regulasi Privasi Data Uni Eropa." },
  { "en": "Apa Kepanjangan Dari PII (Personally Identifiable Information)?", "id": "Personally Identifiable Information." },
  { "en": "Apa Itu PII (Personally Identifiable Information)?", "id": "Informasi Identifikasi Pribadi (Nama, Alamat)." },
  { "en": "Apa Kepanjangan Dari PHI (Protected Health Information)?", "id": "Protected Health Information." },
  { "en": "Apa Itu PHI (Protected Health Information)?", "id": "Informasi Kesehatan Pribadi (HIPAA)." },
  { "en": "Apa Itu Data Masking?", "id": "Menyamarkan Data Sensitif (Menjadi XXXXX)." },
  { "en": "Apa Itu Tokenization?", "id": "Mengganti Data Sensitif Dengan Token." },
  { "en": "Apa Itu Data Minimization?", "id": "Mengumpulkan Data Minimal Yang Diperlukan." },
  { "en": "Apa Itu Data Retention Policy?", "id": "Kebijakan Penyimpanan Data." },
  { "en": "Apa Itu Aturan 3-2-1 (Backup)?", "id": "Tiga Salinan, Dua Media, Satu Offsite." },
  { "en": "Apa Itu Kepatuhan (Compliance)?", "id": "Mematuhi Aturan Regulasi Standar." },
  { "en": "Apa Kepanjangan Dari SOX (Sarbanes-Oxley Act)?", "id": "Sarbanes-Oxley Act." },
  { "en": "Apa Itu SOX (Sarbanes-Oxley Act)?", "id": "Regulasi Keuangan Pelaporan (Integritas Data)." },
  { "en": "Apa Kepanjangan Dari SOC (Service Organization Control)?", "id": "Service Organization Control." },
  { "en": "Apa Itu Laporan SOC (Service Organization Control) 2?", "id": "Laporan Audit Keamanan Ketersediaan Cloud." },
  { "en": "Apa Itu FedRAMP (Federal Risk and Authorization Management Program)?", "id": "Standar Keamanan Cloud Pemerintah AS." },
  { "en": "Apa Kepanjangan Dari FedRAMP (Federal Risk and Authorization Management Program)?", "id": "Federal Risk Authorization Management Program." },
  { "en": "Apa Kepanjangan Dari FISMA (Federal Information Security Management Act)?", "id": "Federal Information Security Management Act." },
  { "en": "Apa Itu FISMA (Federal Information Security Management Act)?", "id": "Hukum Keamanan Informasi Federal AS." },
  { "en": "Apa Itu Tata Kelola Data (Data Governance)?", "id": "Manajemen Ketersediaan Integritas Keamanan Data." },
  { "en": "Apa Itu Pemilik Data (Data Owner)?", "id": "Pihak Bertanggung Jawab Atas Data." },
  { "en": "Apa Itu Penjaga Data (Data Steward)?", "id": "Pihak Mengelola Kualitas Data Harian." },
  { "en": "Apa Itu Pengelola Data (Data Custodian)?", "id": "Pihak Teknis Penyimpanan Keamanan Data." },
  { "en": "Apa Itu Klasifikasi Data?", "id": "Pengelompokan Data Berdasarkan Sensitivitas." },
  { "en": "Contoh Level Klasifikasi Data?", "id": "Publik, Internal, Rahasia." },
  { "en": "Apa Itu Siklus Hidup Data?", "id": "Tahapan Data (Create, Store, Use, Share)." },
  { "en": "Apa Itu Penghancuran Data (Data Destruction)?", "id": "Proses Menghapus Data Secara Permanen." },
  { "en": "Apa Itu Degaussing?", "id": "Menghapus Data (Menghilangkan Medan Magnet)." },
  { "en": "Apa Itu Sanitasi Data (Data Sanitization)?", "id": "Proses Membersihkan Data Dari Media." },
  { "en": "Apa Itu Enkripsi Saat Diam (Encryption at Rest)?", "id": "Enkripsi Data Yang Disimpan (Disk)." },
  { "en": "Apa Itu Enkripsi Saat Transit (Encryption in Transit)?", "id": "Enkripsi Data Yang Dikirim (Jaringan)." },
  { "en": "Apa Itu Enkripsi Saat Digunakan (Encryption in Use)?", "id": "Enkripsi Data Saat Di RAM (Jarang)." },
  { "en": "Apa Itu Manajemen Kunci (Key Management)?", "id": "Pengelolaan Siklus Hidup Kunci Kriptografi." },
  { "en": "Apa Itu Key Escrow?", "id": "Penyimpanan Kunci Kriptografi Pihak Ketiga." },
  { "en": "Apa Itu Key Stretching?", "id": "Membuat Kunci Lebih Kuat (Iterasi Hash)." },
  { "en": "Apa Itu PBKDF2 (Password-Based Key Derivation Function 2)?", "id": "Contoh Algoritma Key Stretching." },
  { "en": "Apa Itu Bcrypt?", "id": "Algoritma Hashing Password (Key Stretching)." },
  { "en": "Apa Itu Scrypt?", "id": "Algoritma Hashing (Tahan Serangan GPU)." },
  { "en": "Apa Itu Block Cipher?", "id": "Algoritma Enkripsi Bekerja Per Blok." },
  { "en": "Apa Itu Stream Cipher?", "id": "Algoritma Enkripsi Bekerja Per Bit/Byte." },
  { "en": "Contoh Block Cipher?", "id": "AES (Advanced Encryption Standard), DES." },
  { "en": "Contoh Stream Cipher?", "id": "RC4, ChaCha20." },
  { "en": "Apa Itu Mode Operasi (Block Cipher)?", "id": "Cara Menggunakan Block Cipher (ECB, CBC)." },
  { "en": "Apa Kepanjangan Dari ECB (Electronic Codebook)?", "id": "Electronic Codebook." },
  { "en": "Apa Itu Mode ECB (Electronic Codebook)?", "id": "Mode Operasi Paling Sederhana (Tidak Aman)." },
  { "en": "Apa Kepanjangan Dari CBC (Cipher Block Chaining)?", "id": "Cipher Block Chaining." },
  { "en": "Apa Itu Mode CBC (Cipher Block Chaining)?", "id": "Mode Operasi (Blok Terkait Sebelumnya)." },
  { "en": "Apa Itu Initialization Vector (IV)?", "id": "Blok Acak (Memulai Enkripsi CBC)." },
  { "en": "Apa Kepanjangan Dari IV (Initialization Vector)?", "id": "Initialization Vector." },
  { "en": "Apa Kepanjangan Dari GCM (Galois/Counter Mode)?", "id": "Galois/Counter Mode." },
  { "en": "Apa Itu Mode GCM (Galois/Counter Mode)?", "id": "Mode Enkripsi (Autentikasi Integritas)." },
  { "en": "Apa Kepanjangan Dari AEAD (Authenticated Encryption with Associated Data)?", "id": "Authenticated Encryption with Associated Data." },
  { "en": "Apa Itu AEAD (Authenticated Encryption with Associated Data)?", "id": "Enkripsi Yang Menyertakan Autentikasi." },
  { "en": "Apa Itu Ephemeral Key (Kunci Fana)?", "id": "Kunci Sesi Unik (Untuk PFS)." },
  { "en": "Apa Itu Diffie-Hellman Ephemeral (DHE)?", "id": "Pertukaran Kunci Fana (PFS)." },
  { "en": "Apa Kepanjangan Dari DHE (Diffie-Hellman Ephemeral)?", "id": "Diffie-Hellman Ephemeral." },
  { "en": "Apa Itu Elliptic Curve Diffie-Hellman Ephemeral (ECDHE)?", "id": "DHE Menggunakan Kurva Eliptik (ECC)." },
  { "en": "Apa Kepanjangan Dari ECDHE (Elliptic Curve Diffie-Hellman Ephemeral)?", "id": "Elliptic Curve Diffie-Hellman Ephemeral." },
  { "en": "Apa Itu Identity and Access Management (IAM)?", "id": "Manajemen Identitas Akses Pengguna." },
  { "en": "Apa Kepanjangan Dari IAM (Identity and Access Management)?", "id": "Identity and Access Management." },
  { "en": "Apa Itu Identifikasi (Identification)?", "id": "Proses Klaim Identitas (Username)." },
  { "en": "Apa Itu Autentikasi (Authentication)?", "id": "Proses Verifikasi Identitas (Password)." },
  { "en": "Apa Itu Otorisasi (Authorization)?", "id": "Proses Pemberian Hak Akses (Izin)." },
  { "en": "Apa Itu Akuntabilitas (Accountability)?", "id": "Proses Pelacakan Aktivitas (Logging)." },
  { "en": "Apa Beda Autentikasi Dan Otorisasi?", "id": "Autentikasi Siapa, Otorisasi Apa." },
  { "en": "Apa Itu Multi-Factor Authentication (MFA)?", "id": "Autentikasi Menggunakan Banyak Faktor." },
  { "en": "Apa Itu Faktor Pengetahuan (Something You Know)?", "id": "Contoh: Password, PIN." },
  { "en": "Apa Itu Faktor Kepemilikan (Something You Have)?", "id": "Contoh: Token, Ponsel, Smart Card." },
  { "en": "Apa Itu Faktor Inherensi (Something You Are)?", "id": "Contoh: Biometrik (Sidik Jari, Wajah)." },
  { "en": "Apa Itu Faktor Lokasi (Somewhere You Are)?", "id": "Contoh: Lokasi Geografis (GPS)." },
  { "en": "Apa Itu Faktor Waktu (Something You Do)?", "id": "Contoh: Pola Mengetik, Tanda Tangan." },
  { "en": "Apa Itu Identitas Federasi (Federated Identity)?", "id": "SSO (Single Sign-On) Antar Organisasi." },
  { "en": "Apa Kepanjangan Dari SAML (Security Assertion Markup Language)?", "id": "Security Assertion Markup Language." },
  { "en": "Apa Itu SAML (Security Assertion Markup Language)?", "id": "Standar Federasi (Otorisasi Autentikasi)." },
  { "en": "Apa Itu Identity Provider (IdP)?", "id": "Pihak Penyedia Identitas (SAML)." },
  { "en": "Apa Kepanjangan Dari IdP (Identity Provider)?", "id": "Identity Provider." },
  { "en": "Apa Itu Service Provider (SP)?", "id": "Pihak Penyedia Layanan (SAML)." },
  { "en": "Apa Kepanjangan Dari SP (Service Provider)?", "id": "Service Provider." },
  { "en": "Apa Itu SAML (Security Assertion Markup Language) Assertion?", "id": "Pernyataan Keamanan (Login Berhasil)." },
  { "en": "Apa Itu OAuth (Open Authorization)?", "id": "Standar Delegasi Otorisasi (Bukan Autentikasi)." },
  { "en": "Apa Fungsi OAuth (Open Authorization)?", "id": "Memberi Izin Akses Terbatas Aplikasi." },
  { "en": "Apa Itu OpenID Connect (OIDC)?", "id": "Lapis Autentikasi Di Atas OAuth." },
  { "en": "Apa Kepanjangan Dari OIDC (OpenID Connect)?", "id": "OpenID Connect." },
  { "en": "Apa Itu Access Control Model (Model Kontrol Akses)?", "id": "Kerangka Kerja Pemberian Akses." },
  { "en": "Apa Itu Discretionary Access Control (DAC)?", "id": "Kontrol Akses (Pemilik Menentukan Izin)." },
  { "en": "Apa Kepanjangan Dari DAC (Discretionary Access Control)?", "id": "Discretionary Access Control." },
  { "en": "Apa Itu Mandatory Access Control (MAC)?", "id": "Kontrol Akses (Sistem Menentukan Izin)." },
  { "en": "Apa Kepanjangan Dari MAC (Mandatory Access Control)?", "id": "Mandatory Access Control." },
  { "en": "Apa Itu Role-Based Access Control (RBAC)?", "id": "Kontrol Akses Berbasis Peran Pengguna." },
  { "en": "Apa Kepanjangan Dari RBAC (Role-Based Access Control)?", "id": "Role-Based Access Control." },
  { "en": "Apa Itu Attribute-Based Access Control (ABAC)?", "id": "Kontrol Akses Berbasis Atribut (Konteks)." },
  { "en": "Apa Kepanjangan Dari ABAC (Attribute-Based Access Control)?", "id": "Attribute-Based Access Control." },
  { "en": "Apa Itu Rule-Based Access Control?", "id": "Kontrol Akses Berbasis Aturan (Firewall)." },
  { "en": "Apa Itu AAA (Authentication, Authorization, Accounting)?", "id": "Kerangka Kerja Manajemen Akses Jaringan." },
  { "en": "Apa Kepanjangan Dari AAA (Authentication, Authorization, Accounting)?", "id": "Authentication, Authorization, Accounting." },
  { "en": "Apa Itu RADIUS (Remote Authentication Dial-In User Service)?", "id": "Protokol AAA (Network Access, VPN)." },
  { "en": "Protokol Apa Digunakan RADIUS (Remote Authentication Dial-In User Service)?", "id": "UDP (User Datagram Protocol)." },
  { "en": "Apa Itu TACACS+ (Terminal Access Controller Access-Control System Plus)?", "id": "Protokol AAA (Manajemen Perangkat, Cisco)." },
  { "en": "Protokol Apa Digunakan TACACS+?", "id": "TCP (Transmission Control Protocol)." },
  { "en": "Apa Beda RADIUS Dan TACACS+?", "id": "TACACS+ Pisahkan AAA, Enkripsi Penuh." },
  { "en": "Apa Itu Key Distribution Center (KDC)?", "id": "Server Pusat Kerberos." },
  { "en": "Apa Kepanjangan Dari KDC (Key Distribution Center)?", "id": "Key Distribution Center." },
  { "en": "Apa Itu Ticket-Granting Ticket (TGT)?", "id": "Tiket Awal Kerberos (Autentikasi)." },
  { "en": "Apa Kepanjangan Dari TGT (Ticket-Granting Ticket)?", "id": "Ticket-Granting Ticket." },
  { "en": "Apa Itu Lightweight Directory Access Protocol (LDAP)?", "id": "Protokol Akses Layanan Direktori." },
  { "en": "Apa Itu Layanan Direktori?", "id": "Database Informasi (Pengguna, Komputer)." },
  { "en": "Contoh Layanan Direktori?", "id": "Microsoft Active Directory." },
  { "en": "Port TCP Apa Digunakan LDAP (Lightweight Directory Access Protocol)?", "id": "Port 389 (Tiga Ratus Delapan Puluh Sembilan)." },
  { "en": "Port TCP Apa Digunakan LDAPS (LDAP Secure)?", "id": "Port 636 (Enam Ratus Tiga Puluh Enam)." },
  { "en": "Apa Itu Active Directory (AD)?", "id": "Layanan Direktori Jaringan Microsoft." },
  { "en": "Apa Kepanjangan Dari AD (Active Directory)?", "id": "Active Directory." },
  { "en": "Apa Itu Domain Controller (DC)?", "id": "Server Yang Menjalankan Active Directory." },
  { "en": "Apa Kepanjangan Dari DC (Domain Controller)?", "id": "Domain Controller." },
  { "en": "Apa Itu Domain (Active Directory)?", "id": "Kumpulan Objek (Pengguna, Komputer)." },
  { "en": "Apa Itu Forest (Active Directory)?", "id": "Kumpulan Satu Atau Lebih Domain." },
  { "en": "Apa Itu Tree (Active Directory)?", "id": "Hierarki Domain Dalam Satu Forest." },
  { "en": "Apa Itu Organizational Unit (OU)?", "id": "Kontainer Objek Dalam Domain." },
  { "en": "Apa Kepanjangan Dari OU (Organizational Unit)?", "id": "Organizational Unit." },
  { "en": "Apa Fungsi OU (Organizational Unit)?", "id": "Menerapkan Group Policy, Delegasi." },
  { "en": "Apa Itu Group Policy Object (GPO)?", "id": "Kumpulan Pengaturan Kebijakan (AD)." },
  { "en": "Apa Kepanjangan Dari GPO (Group Policy Object)?", "id": "Group Policy Object." },
  { "en": "Apa Itu Microsoft Azure AD (Active Directory)?", "id": "Layanan Identitas Berbasis Cloud." },
  { "en": "Apa Itu Kebijakan BYOD (Bring Your Own Device)?", "id": "Karyawan Menggunakan Perangkat Pribadi." },
  { "en": "Apa Itu Mobile Device Management (MDM)?", "id": "Pengelolaan Perangkat Seluler (Keamanan)." },
  { "en": "Apa Itu Mobile Application Management (MAM)?", "id": "Pengelolaan Aplikasi Seluler (Bukan Perangkat)." },
  { "en": "Apa Itu Containerization (MDM)?", "id": "Pemisahan Data Kerja Data Pribadi." },
  { "en": "Apa Itu Remote Wipe?", "id": "Menghapus Data Perangkat Jarak Jauh." },
  { "en": "Apa Itu Geofencing?", "id": "Batas Geografis Virtual (Keamanan)." },
  { "en": "Apa Itu Jailbreaking (iOS)?", "id": "Menghilangkan Batasan Sistem Operasi iOS." },
  { "en": "Apa Itu Rooting (Android)?", "id": "Mendapatkan Akses Root Sistem Android." },
  { "en": "Apa Risiko Rooting Jailbreaking?", "id": "Keamanan Menurun, Rentan Malware." },
  { "en": "Apa Itu Sideloading (Aplikasi)?", "id": "Instalasi Aplikasi Dari Luar Toko." },
  { "en": "Apa Itu Hardening Sistem?", "id": "Proses Pengerasan Keamanan Sistem." },
  { "en": "Contoh Hardening Sistem?", "id": "Mematikan Layanan, Mengubah Password Default." },
  { "en": "Apa Itu Baseline Keamanan?", "id": "Standar Konfigurasi Keamanan Minimum." },
  { "en": "Apa Itu Patch Management?", "id": "Proses Mengelola Pembaruan Keamanan." },
  { "en": "Apa Itu Patch?", "id": "Perbaikan Perangkat Lunak (Menutup Celah)." },
  { "en": "Apa Itu Vulnerability Management?", "id": "Proses Identifikasi Penilaian Kerentanan." },
  { "en": "Apa Itu Vulnerability Scanner?", "id": "Alat Pemindai Celah Keamanan." },
  { "en": "Sebutkan Contoh Vulnerability Scanner?", "id": "Nessus, OpenVAS, Qualys." },
  { "en": "Apa Kepanjangan Dari CVE (Common Vulnerabilities and Exposures)?", "id": "Common Vulnerabilities and Exposures." },
  { "en": "Apa Itu CVE (Common Vulnerabilities and Exposures)?", "id": "Daftar Standar Kerentanan Keamanan." },
  { "en": "Apa Kepanjangan Dari CVSS (Common Vulnerability Scoring System)?", "id": "Common Vulnerability Scoring System." },
  { "en": "Apa Itu CVSS (Common Vulnerability Scoring System)?", "id": "Sistem Peringkat Keparahan Kerentanan." },
  { "en": "Apa Itu Configuration Management?", "id": "Manajemen Konfigurasi Sistem Konsisten." },
  { "en": "Apa Kepanjangan Dari CMDB (Configuration Management Database)?", "id": "Configuration Management Database." },
  { "en": "Apa Itu Change Management (Manajemen Perubahan)?", "id": "Proses Pengelolaan Perubahan Sistem (ITIL)." },
  { "en": "Apa Kepanjangan Dari ITIL (Information Technology Infrastructure Library)?", "id": "Information Technology Infrastructure Library." },
  { "en": "Apa Itu ITIL (Information Technology Infrastructure Library)?", "id": "Kerangka Kerja Manajemen Layanan IT." },
  { "en": "Apa Itu Layanan Help Desk?", "id": "Titik Kontak Bantuan Teknis." },
  { "en": "Apa Itu Service Level Agreement (SLA)?", "id": "Perjanjian Tingkat Layanan." },
  { "en": "Apa Itu Tiket (Help Desk)?", "id": "Catatan Laporan Insiden Permintaan." },
  { "en": "Apa Itu Basis Pengetahuan (Knowledge Base)?", "id": "Database Solusi Masalah Umum." },
  { "en": "Apa Itu Remote Desktop Protocol (RDP)?", "id": "Protokol Remote Desktop Microsoft." },
  { "en": "Apa Kepanjangan Dari RDP (Remote Desktop Protocol)?", "id": "Remote Desktop Protocol." },
  { "en": "Port TCP Apa Digunakan RDP (Remote Desktop Protocol)?", "id": "Port 3389 (Tiga Ribu Tiga Ratus Delapan Puluh Sembilan)." },
  { "en": "Apa Itu Virtual Network Computing (VNC)?", "id": "Sistem Remote Desktop (Grafis)." },
  { "en": "Apa Kepanjangan Dari VNC (Virtual Network Computing)?", "id": "Virtual Network Computing." },
  { "en": "Port TCP Apa Digunakan VNC (Virtual Network Computing)?", "id": "Port 5900 (Lima Ribu Sembilan Ratus)." },
  { "en": "Apa Beda RDP (Remote Desktop Protocol) Dan VNC (Virtual Network Computing)?", "id": "RDP Sesi Baru, VNC Sesi Sama." },
  { "en": "Apa Itu Screen Sharing?", "id": "Berbagi Tampilan Layar (Kolaborasi)." },
  { "en": "Apa Itu Konferensi Video (Video Conferencing)?", "id": "Komunikasi Video Audio Real-Time." },
  { "en": "Apa Kepanjangan Dari H.323?", "id": "Standar Protokol Konferensi Video." },
  { "en": "Apa Itu SIP (Session Initiation Protocol)?", "id": "Protokol Pensinyalan (VoIP, Video)." },
  { "en": "Apa Itu Media Gateway?", "id": "Perangkat Konversi Jaringan (PSTN VoIP)." },
  { "en": "Apa Itu SIP (Session Initiation Protocol) Trunking?", "id": "Koneksi VoIP (SIP) Antar PBX." },
  { "en": "Apa Itu Unified Communications (UC)?", "id": "Integrasi Alat Komunikasi (Suara, Data)." },
  { "en": "Apa Kepanjangan Dari UC (Unified Communications)?", "id": "Unified Communications." },
  { "en": "Apa Itu Presence (UC)?", "id": "Informasi Status Ketersediaan Pengguna." },
  { "en": "Apa Itu Instant Messaging (IM)?", "id": "Layanan Pesan Instan (Chat)." },
  { "en": "Apa Kepanjangan Dari XMPP (Extensible Messaging and Presence Protocol)?", "id": "Extensible Messaging and Presence Protocol." },
  { "en": "Apa Itu XMPP (Extensible Messaging and Presence Protocol)?", "id": "Protokol Terbuka Untuk Instant Messaging." },
  { "en": "Apa Itu WebRTC (Web Real-Time Communication)?", "id": "Komunikasi Real-Time (Browser Web)." },
  { "en": "Apa Kepanjangan Dari WebRTC (Web Real-Time Communication)?", "id": "Web Real-Time Communication." },
  { "en": "Apa Itu Jitter?", "id": "Variasi Waktu Tiba Paket." },
  { "en": "Apa Dampak Jitter Tinggi?", "id": "Kualitas Suara Video Buruk." },
  { "en": "Apa Itu Jitter Buffer?", "id": "Buffer Mengurangi Dampak Jitter." },
  { "en": "Apa Itu Packet Loss?", "id": "Paket Data Hilang Saat Transmisi." },
  { "en": "Apa Itu Latency (Tunda)?", "id": "Waktu Tunda Pengiriman Paket." },
  { "en": "Apa Itu One-Way Latency?", "id": "Tunda Satu Arah (Sumber Tujuan)." },
  { "en": "Apa Itu Round-Trip Time (RTT)?", "id": "Tunda Dua Arah (Bolak-Balik)." },
  { "en": "Apa Kepanjangan Dari RTT (Round-Trip Time)?", "id": "Round-Trip Time." },
  { "en": "Apa Itu MOS (Mean Opinion Score)?", "id": "Skor Subjektif Kualitas Suara." },
  { "en": "Skala Berapa MOS (Mean Opinion Score)?", "id": "1 (Satu) Sampai 5 (Lima)." },
  { "en": "Nilai MOS (Mean Opinion Score) Berapa Dianggap Bagus?", "id": "Di Atas 4.0 (Empat Titik Nol)." },
  { "en": "Apa Itu Bandwidth?", "id": "Kapasitas Maksimal Transmisi Data." },
  { "en": "Apa Itu Throughput?", "id": "Laju Data Aktual Yang Ditransfer." },
  { "en": "Apa Beda Bandwidth Dan Throughput?", "id": "Bandwidth Teori, Throughput Aktual." },
  { "en": "Apa Itu Goodput?", "id": "Data Berguna Diterima (Tanpa Overhead)." },
  { "en": "Apa Itu Overhead (Jaringan)?", "id": "Data Tambahan (Header) Bukan Data Asli." },
  { "en": "Apa Itu Traffic Shaping?", "id": "Mengatur Aliran Trafik (Menghaluskan)." },
  { "en": "Tujuan Traffic Shaping?", "id": "Mencegah Kepadatan, Menjamin QoS." },
  { "en": "Apa Itu Traffic Policing?", "id": "Menegakkan Batas Trafik (Membuang)." },
  { "en": "Beda Shaping Dan Policing?", "id": "Shaping Menunda (Buffer), Policing Membuang." },
  { "en": "Apa Itu Committed Information Rate (CIR)?", "id": "Laju Bandwidth Yang Dijamin." },
  { "en": "Apa Itu Burst Size?", "id": "Jumlah Data Diizinkan Melebihi CIR." },
  { "en": "Apa Itu Token Bucket?", "id": "Algoritma Implementasi Shaping Policing." },
  { "en": "Apa Itu Antrian (Queueing)?", "id": "Mekanisme Penanganan Paket Saat Padat." },
  { "en": "Apa Itu FIFO (First-In, First-Out) Queueing?", "id": "Antrian (Datang Pertama, Dilayani Pertama)." },
  { "en": "Apa Itu Priority Queueing (PQ)?", "id": "Antrian Berbasis Prioritas (Tinggi Duluan)." },
  { "en": "Apa Itu Fair Queueing (FQ)?", "id": "Antrian Membagi Bandwidth Adil Antar Aliran." },
  { "en": "Apa Itu Weighted Fair Queueing (WFQ)?", "id": "Antrian Adil Dengan Pembobotan." },
  { "en": "Apa Itu Class-Based Weighted Fair Queueing (CBWFQ)?", "id": "WFQ Berbasis Kelas Trafik." },
  { "en": "Apa Kepanjangan Dari CBWFQ (Class-Based Weighted Fair Queueing)?", "id": "Class-Based Weighted Fair Queueing." },
  { "en": "Apa Itu Low Latency Queueing (LLQ)?", "id": "CBWFQ Dengan Antrian Prioritas (VoIP)." },
  { "en": "Apa Kepanjangan Dari LLQ (Low Latency Queueing)?", "id": "Low Latency Queueing." },
  { "en": "Apa Itu Tail Drop?", "id": "Membuang Paket Baru Saat Antrian Penuh." },
  { "en": "Apa Itu Random Early Detection (RED)?", "id": "Membuang Paket Acak (Sebelum Penuh)." },
  { "en": "Apa Tujuan RED (Random Early Detection)?", "id": "Menghindari Kepadatan Global TCP." },
  { "en": "Apa Itu Weighted RED (WRED)?", "id": "RED Berbasis Prioritas Paket (DSCP)." },
  { "en": "Apa Itu QPSK (Quadrature Phase Shift Keying)?", "id": "Modulasi Digital Menggunakan Empat Fasa." },
  { "en": "Berapa Bit Per Simbol QPSK (Quadrature Phase Shift Keying)?", "id": "Dua Bit Per Simbol." },
  { "en": "Apa Itu 8-PSK (8-Phase Shift Keying)?", "id": "Modulasi Digital Menggunakan Delapan Fasa." },
  { "en": "Berapa Bit Per Simbol 8-PSK (8-Phase Shift Keying)?", "id": "Tiga Bit Per Simbol." },
  { "en": "Apa Itu 16-QAM (16-Quadrature Amplitude Modulation)?", "id": "Modulasi Fasa Dan Amplitudo (16)." },
  { "en": "Berapa Bit Per Simbol 16-QAM (16-Quadrature Amplitude Modulation)?", "id": "Empat Bit Per Simbol." },
  { "en": "Apa Itu 64-QAM (64-Quadrature Amplitude Modulation)?", "id": "Modulasi Fasa Dan Amplitudo (64)." },
  { "en": "Berapa Bit Per Simbol 64-QAM (64-Quadrature Amplitude Modulation)?", "id": "Enam Bit Per Simbol." },
  { "en": "Apa Itu Diagram Konstelasi?", "id": "Visualisasi Titik Simbol Modulasi." },
  { "en": "Apa Yang Ditampilkan Diagram Konstelasi?", "id": "Amplitudo Dan Fasa Sinyal." },
  { "en": "Apa Itu Error Vector Magnitude (EVM)?", "id": "Ukuran Akurasi Modulasi Sinyal." },
  { "en": "Apa Itu Spread Spectrum?", "id": "Teknik Menebarkan Sinyal (Spektrum Luas)." },
  { "en": "Apa Tujuan Spread Spectrum?", "id": "Anti-Jamming, Keamanan." },
  { "en": "Apa Itu Direct Sequence Spread Spectrum (DSSS)?", "id": "Spread Spectrum Menggunakan Kode Chipping." },
  { "en": "Apa Kepanjangan Dari DSSS (Direct Sequence Spread Spectrum)?", "id": "Direct Sequence Spread Spectrum." },
  { "en": "Apa Itu Chipping Code (DSSS)?", "id": "Kode Penebar Sinyal." },
  { "en": "Apa Itu Frequency Hopping Spread Spectrum (FHSS)?", "id": "Spread Spectrum (Lompatan Frekuensi)." },
  { "en": "Apa Kepanjangan Dari FHSS (Frequency Hopping Spread Spectrum)?", "id": "Frequency Hopping Spread Spectrum." },
  { "en": "Dimana FHSS (Frequency Hopping Spread Spectrum) Digunakan?", "id": "Bluetooth, Wi-Fi Awal." },
  { "en": "Apa Itu Processing Gain?", "id": "Ukuran Kinerja Spread Spectrum." },
  { "en": "Apa Itu Orthogonal Frequency Division Multiplexing (OFDM)?", "id": "Modulasi Banyak Sub-carrier Orthogonal." },
  { "en": "Apa Kepanjangan Dari OFDM (Orthogonal Frequency Division Multiplexing)?", "id": "Orthogonal Frequency Division Multiplexing." },
  { "en": "Apa Keuntungan OFDM (Orthogonal Frequency Division Multiplexing)?", "id": "Tahan Terhadap Multipath Fading." },
  { "en": "Apa Itu Cyclic Prefix (CP) OFDM?", "id": "Salinan Akhir Simbol (Ditambahkan Awal)." },
  { "en": "Apa Fungsi Cyclic Prefix (CP) OFDM?", "id": "Mencegah Interferensi Antar Simbol (ISI)." },
  { "en": "Apa Itu Single-Carrier Frequency Division Multiple Access (SC-FDMA)?", "id": "Akses Multi (Mirip OFDM, PAPR Rendah)." },
  { "en": "Apa Kepanjangan Dari SC-FDMA (Single-Carrier Frequency Division Multiple Access)?", "id": "Single-Carrier Frequency Division Multiple Access." },
  { "en": "Dimana SC-FDMA (Single-Carrier Frequency Division Multiple Access) Digunakan?", "id": "Uplink Jaringan 4G LTE." },
  { "en": "Apa Itu Peak-to-Average Power Ratio (PAPR)?", "id": "Rasio Daya Puncak Ke Rata-Rata." },
  { "en": "Apa Masalah PAPR (Peak-to-Average Power Ratio) Tinggi?", "id": "Membutuhkan Amplifier Linear (Mahal)." },
  { "en": "Apa Itu Path Loss (Rugi-Rugi Lintasan)?", "id": "Pelemahan Sinyal Akibat Jarak." },
  { "en": "Apa Itu Model Propagasi Free-Space?", "id": "Model Path Loss Ruang Bebas." },
  { "en": "Apa Itu Fading Skala Kecil (Small-Scale Fading)?", "id": "Fluktuasi Sinyal Cepat (Jarak Pendek)." },
  { "en": "Apa Itu Fading Skala Besar (Large-Scale Fading)?", "id": "Fluktuasi Sinyal Lambat (Jarak Jauh)." },
  { "en": "Apa Itu Multipath Fading?", "id": "Fading Akibat Pantulan Sinyal Ganda." },
  { "en": "Apa Penyebab Multipath Fading?", "id": "Pantulan Sinyal (Gedung, Gunung)." },
  { "en": "Apa Itu Rayleigh Fading?", "id": "Model Fading (Tanpa Jalur LOS)." },
  { "en": "Kapan Rayleigh Fading Terjadi?", "id": "Area Urban Padat (Non-LOS)." },
  { "en": "Apa Itu Rician Fading?", "id": "Model Fading (Ada Jalur LOS)." },
  { "en": "Kapan Rician Fading Terjadi?", "id": "Area Terbuka (Ada LOS)." },
  { "en": "Apa Efek Doppler Shift?", "id": "Merusak Sinyal Penerima Bergerak." },
  { "en": "Apa Itu Coherence Time?", "id": "Durasi Kanal Dianggap Stabil." },
  { "en": "Apa Itu Flat Fading?", "id": "Fading Seragam (Bandwidth Sempit)." },
  { "en": "Apa Itu Frequency-Selective Fading?", "id": "Fading Berbeda (Bandwidth Lebar)." },
  { "en": "Apa Itu Teknik Diversity?", "id": "Teknik Melawan Fading." },
  { "en": "Apa Tujuan Teknik Diversity?", "id": "Meningkatkan Keandalan Sinyal." },
  { "en": "Apa Itu Space Diversity (Antena)?", "id": "Menggunakan Beberapa Antena Terpisah." },
  { "en": "Apa Itu Frequency Diversity?", "id": "Menggunakan Beberapa Frekuensi Berbeda." },
  { "en": "Apa Itu Time Diversity?", "id": "Mengirim Ulang Sinyal Waktu Berbeda." },
  { "en": "Apa Itu Polarization Diversity?", "id": "Menggunakan Dua Polarisasi Berbeda." },
  { "en": "Apa Itu Multiple Input Multiple Output (MIMO)?", "id": "Sistem Antena Ganda (Pemancar Penerima)." },
  { "en": "Apa Kepanjangan Dari MIMO (Multiple Input Multiple Output)?", "id": "Multiple Input Multiple Output." },
  { "en": "Apa Keuntungan MIMO (Multiple Input Multiple Output)?", "id": "Kapasitas Data Keandalan Tinggi." },
  { "en": "Apa Itu Spatial Multiplexing (MIMO)?", "id": "Mengirim Aliran Data Berbeda (Kapasitas)." },
  { "en": "Apa Itu Transmit Diversity (MIMO)?", "id": "Mengirim Sinyal Sama (Keandalan)." },
  { "en": "Apa Itu Beamforming?", "id": "Teknik Fokus Sinyal Antena (Arah)." },
  { "en": "Apa Tujuan Beamforming?", "id": "Meningkatkan Jangkauan Kekuatan Sinyal." },
  { "en": "Apa Itu Multi-User MIMO (MU-MIMO)?", "id": "MIMO Melayani Banyak Pengguna Bersamaan." },
  { "en": "Apa Kepanjangan Dari MU-MIMO (Multi-User Multiple Input Multiple Output)?", "id": "Multi-User Multiple Input Multiple Output." },
  { "en": "Apa Itu Massive MIMO (MIMO)?", "id": "Sistem MIMO Jumlah Antena Sangat Banyak." },
  { "en": "Dimana Massive MIMO (MIMO) Digunakan?", "id": "Jaringan Seluler 5G." },
  { "en": "Apa Itu Base Station Controller (BSC)?", "id": "Pengontrol Beberapa BTS (2G)." },
  { "en": "Apa Fungsi BSC (Base Station Controller)?", "id": "Mengelola Handover, Alokasi Saluran." },
  { "en": "Apa Itu Mobile Switching Center (MSC)?", "id": "Pusat Penyambungan Jaringan Seluler (Suara)." },
  { "en": "Apa Fungsi MSC (Mobile Switching Center)?", "id": "Menghubungkan Panggilan Ke PSTN." },
  { "en": "Apa Itu Home Location Register (HLR)?", "id": "Database Utama Informasi Pelanggan." },
  { "en": "Apa Fungsi HLR (Home Location Register)?", "id": "Menyimpan Lokasi, Profil Pelanggan." },
  { "en": "Apa Itu Visitor Location Register (VLR)?", "id": "Database Temporer Pelanggan Roaming." },
  { "en": "Apa Fungsi VLR (Visitor Location Register)?", "id": "Menyimpan Info Pelanggan Di Area MSC." },
  { "en": "Apa Itu Authentication Center (AUC)?", "id": "Pusat Autentikasi Keamanan Pelanggan." },
  { "en": "Apa Kepanjangan Dari AUC (Authentication Center)?", "id": "Authentication Center." },
  { "en": "Apa Itu Equipment Identity Register (EIR)?", "id": "Database Validasi Identitas Perangkat (IMEI)." },
  { "en": "Apa Kepanjangan Dari EIR (Equipment Identity Register)?", "id": "Equipment Identity Register." },
  { "en": "Apa Itu Handover (Seluler)?", "id": "Proses Perpindahan Panggilan Antar Sel." },
  { "en": "Apa Itu Soft Handover?", "id": "Handover (Make-Before-Break) CDMA." },
  { "en": "Apa Itu Hard Handover?", "id": "Handover (Break-Before-Make) GSM/LTE." },
  { "en": "Apa Itu General Packet Radio Service (GPRS)?", "id": "Layanan Data Paket Jaringan 2G." },
  { "en": "Apa Itu Serving GPRS Support Node (SGSN)?", "id": "Node GPRS (Mengelola Mobilitas Data)." },
  { "en": "Apa Itu Gateway GPRS Support Node (GGSN)?", "id": "Node GPRS (Gerbang Ke Internet)." },
  { "en": "Apa Itu Pita C (C-Band) Satelit?", "id": "Frekuensi Satelit (4-8 Giga Hertz)." },
  { "en": "Apa Itu Pita Ku (Ku-Band) Satelit?", "id": "Frekuensi Satelit (12-18 Giga Hertz)." },
  { "en": "Apa Itu Pita Ka (Ka-Band) Satelit?", "id": "Frekuensi Satelit (26.5-40 Giga Hertz)." },
  { "en": "Apa Keuntungan Pita Ka (Ka-Band)?", "id": "Kapasitas Bandwidth Sangat Besar." },
  { "en": "Apa Kerugian Pita Ka (Ka-Band)?", "id": "Sangat Rentan Terhadap Hujan (Rain Fade)." },
  { "en": "Apa Itu Rain Fade (Fading Hujan)?", "id": "Pelemahan Sinyal Satelit Akibat Hujan." },
  { "en": "Pita Apa Paling Terdampak Rain Fade?", "id": "Pita Ka (Ka-Band) Dan Ku (Ku-Band)." },
  { "en": "Apa Itu FCAPS (Network Management Model)?", "id": "Model Manajemen Jaringan ISO." },
  { "en": "Apa Kepanjangan Dari FCAPS (Fault, Configuration, Accounting, Performance, Security)?", "id": "Fault, Configuration, Accounting, Performance, Security." },
  { "en": "Apa Itu Fault Management (FCAPS)?", "id": "Manajemen Deteksi Isolasi Kesalahan." },
  { "en": "Apa Itu Configuration Management (FCAPS)?", "id": "Manajemen Konfigurasi Perangkat Jaringan." },
  { "en": "Apa Itu Accounting Management (FCAPS)?", "id": "Manajemen Pelacakan Penggunaan Sumber Daya." },
  { "en": "Apa Itu Performance Management (FCAPS)?", "id": "Manajemen Pemantauan Kinerja Jaringan." },
  { "en": "Apa Itu Security Management (FCAPS)?", "id": "Manajemen Kontrol Keamanan Jaringan." },
  { "en": "Apa Itu Network Operations Center (NOC)?", "id": "Pusat Pemantauan Jaringan Terpusat." },
  { "en": "Apa Kepanjangan Dari NOC (Network Operations Center)?", "id": "Network Operations Center." },
  { "en": "Apa Itu Security Operations Center (SOC)?", "id": "Pusat Pemantauan Keamanan Terpusat." },
  { "en": "Apa Kepanjangan Dari SOC (Security Operations Center)?", "id": "Security Operations Center." },
  { "en": "Apa Beda NOC (Network Operations Center) Dan SOC (Security Operations Center)?", "id": "NOC Kinerja, SOC Keamanan." },
  { "en": "Apa Itu Trouble Ticket System?", "id": "Sistem Pelacakan Insiden Gangguan." },
  { "en": "Apa Itu Escalation (Eskalasi)?", "id": "Peningkatan Insiden Ke Level Teknisi." },
  { "en": "Apa Itu Root Cause Analysis (RCA)?", "id": "Analisis Mencari Akar Penyebab Masalah." },
  { "en": "Apa Itu Service Level Agreement (SLA)?", "id": "Perjanjian Tingkat Layanan (Provider)." },
  { "en": "Apa Itu Uptime?", "id": "Waktu Operasi Normal Sistem." },
  { "en": "Apa Itu Ketersediaan (Availability)?", "id": "Persentase Waktu Sistem Bekerja." },
  { "en": "Apa Itu 'Five Nines'?", "id": "Ketersediaan 99.999 Persen." },
  { "en": "Apa Itu Universal Mobile Telecommunications System (UMTS)?", "id": "Standar Teknologi Jaringan 3G." },
  { "en": "Apa Itu Node B?", "id": "Nama Lain BTS Jaringan 3G." },
  { "en": "Apa Itu Radio Network Controller (RNC)?", "id": "Pengontrol Node B (Mirip BSC)." },
  { "en": "Apa Kepanjangan Dari RNC (Radio Network Controller)?", "id": "Radio Network Controller." },
  { "en": "Apa Itu Core Network (Jaringan Inti)?", "id": "Jaringan Pusat Telekomunikasi." },
  { "en": "Apa Itu Radio Access Network (RAN)?", "id": "Jaringan Akses (BTS, RNC)." },
  { "en": "Apa Kepanjangan Dari RAN (Radio Access Network)?", "id": "Radio Access Network." },
  { "en": "Apa Itu Evolved Packet Core (EPC)?", "id": "Jaringan Inti Paket (4G LTE)." },
  { "en": "Apa Itu Evolved Node B (eNodeB)?", "id": "Nama Lain BTS Jaringan 4G LTE." },
  { "en": "Apa Fungsi eNodeB (Evolved Node B)?", "id": "Menggabungkan Fungsi Node B RNC." },
  { "en": "Apa Itu Mobility Management Entity (MME)?", "id": "Pengelola Mobilitas Sesi (4G)." },
  { "en": "Apa Itu Serving Gateway (S-GW)?", "id": "Gerbang Data Pengguna (Internal EPC)." },
  { "en": "Apa Itu PDN Gateway (P-GW)?", "id": "Gerbang Jaringan Data Paket (Internet)." },
  { "en": "Apa Itu Policy and Charging Rules Function (PCRF)?", "id": "Fungsi Aturan Kebijakan QoS." },
  { "en": "Apa Kepanjangan Dari PCRF (Policy and Charging Rules Function)?", "id": "Policy Charging Rules Function." },
  { "en": "Apa Itu Home Subscriber Server (HSS)?", "id": "Database Pelanggan Terpusat (4G)." },
  { "en": "Apa Kepanjangan Dari HSS (Home Subscriber Server)?", "id": "Home Subscriber Server." },
  { "en": "Apa Fungsi HSS (Home Subscriber Server)?", "id": "Menggabungkan Fungsi HLR AUC." },
  { "en": "Apa Itu IP Multimedia Subsystem (IMS)?", "id": "Arsitektur Layanan Multimedia (VoLTE)." },
  { "en": "Apa Itu Voice over LTE (VoLTE)?", "id": "Layanan Suara Melalui Jaringan LTE." },
  { "en": "Apa Keuntungan VoLTE (Voice over LTE)?", "id": "Kualitas Suara HD, Koneksi Cepat." },
  { "en": "Apa Itu Circuit-Switched Fallback (CSFB)?", "id": "Panggilan Suara Jatuh Ke 2G/3G." },
  { "en": "Apa Kepanjangan Dari CSFB (Circuit-Switched Fallback)?", "id": "Circuit-Switched Fallback." },
  { "en": "Apa Itu 5G New Radio (NR)?", "id": "Standar Antarmuka Udara Jaringan 5G." },
  { "en": "Apa Kepanjangan Dari NR (New Radio)?", "id": "New Radio." },
  { "en": "Apa Itu 5G Core (5GC)?", "id": "Jaringan Inti Berbasis Layanan 5G." },
  { "en": "Apa Itu Arsitektur Berbasis Layanan (SBA)?", "id": "Arsitektur 5G Core (Modular)." },
  { "en": "Apa Kepanjangan Dari SBA (Service-Based Architecture)?", "id": "Service-Based Architecture." },
  { "en": "Apa Itu gNodeB (Next Generation Node B)?", "id": "Nama Lain BTS Jaringan 5G." },
  { "en": "Apa Kepanjangan Dari gNodeB (Next Generation Node B)?", "id": "Next Generation Node B." },
  { "en": "Apa Itu Access and Mobility Management Function (AMF)?", "id": "Pengelola Mobilitas Akses 5G." },
  { "en": "Apa Kepanjangan Dari AMF (Access and Mobility Management Function)?", "id": "Access Mobility Management Function." },
  { "en": "Apa Itu Session Management Function (SMF)?", "id": "Pengelola Sesi Data Pengguna 5G." },
  { "en": "Apa Kepanjangan Dari SMF (Session Management Function)?", "id": "Session Management Function." },
  { "en": "Apa Itu User Plane Function (UPF)?", "id": "Fungsi Penerusan Paket Data 5G." },
  { "en": "Apa Kepanjangan Dari UPF (User Plane Function)?", "id": "User Plane Function." },
  { "en": "Apa Itu Network Slicing (5G)?", "id": "Membuat Jaringan Virtual Logis (Slices)." },
  { "en": "Apa Tujuan Network Slicing?", "id": "Layanan Berbeda (IoT, Mobile Broadband)." },
  { "en": "Apa Itu Enhanced Mobile Broadband (eMBB)?", "id": "Kasus Penggunaan 5G (Kecepatan Tinggi)." },
  { "en": "Apa Kepanjangan Dari eMBB (Enhanced Mobile Broadband)?", "id": "Enhanced Mobile Broadband." },
  { "en": "Apa Itu Ultra-Reliable Low-Latency Communication (URLLC)?", "id": "Kasus Penggunaan 5G (Andal, Latensi Rendah)." },
  { "en": "Apa Kepanjangan Dari URLLC (Ultra-Reliable Low-Latency Communication)?", "id": "Ultra-Reliable Low-Latency Communication." },
  { "en": "Contoh Penggunaan URLLC (Ultra-Reliable Low-Latency Communication)?", "id": "Mobil Otonom, Bedah Jarak Jauh." },
  { "en": "Apa Itu Massive Machine-Type Communication (mMTC)?", "id": "Kasus Penggunaan 5G (Koneksi Masif IoT)." },
  { "en": "Apa Kepanjangan Dari mMTC (Massive Machine-Type Communication)?", "id": "Massive Machine-Type Communication." },
  { "en": "Apa Itu Frekuensi Sub-6 GHz (5G)?", "id": "Frekuensi 5G Di Bawah 6 GHz." },
  { "en": "Apa Keuntungan Frekuensi Sub-6 GHz?", "id": "Cakupan Luas, Keseimbangan Baik." },
  { "en": "Apa Itu Frekuensi Milimeter Wave (mmWave)?", "id": "Frekuensi 5G Sangat Tinggi (Di Atas 24 GHz)." },
  { "en": "Apa Keuntungan mmWave (Milimeter Wave)?", "id": "Kecepatan Sangat Tinggi, Kapasitas Besar." },
  { "en": "Apa Kerugian mmWave (Milimeter Wave)?", "id": "Jangkauan Sangat Pendek, Mudah Terhalang." },
  { "en": "Apa Itu 5G Non-Standalone (NSA)?", "id": "Implementasi 5G (Core 4G, Radio 5G)." },
  { "en": "Apa Kepanjangan Dari NSA (Non-Standalone)?", "id": "Non-Standalone." },
  { "en": "Apa Itu 5G Standalone (SA)?", "id": "Implementasi 5G (Core 5G, Radio 5G)." },
  { "en": "Apa Kepanjangan Dari SA (Standalone)?", "id": "Standalone." },
  { "en": "Apa Itu Open RAN (O-RAN)?", "id": "Arsitektur Jaringan Akses Radio Terbuka." },
  { "en": "Apa Kepanjangan Dari O-RAN (Open Radio Access Network)?", "id": "Open Radio Access Network." },
  { "en": "Apa Tujuan O-RAN (Open Radio Access Network)?", "id": "Interoperabilitas Vendor, Fleksibilitas." },
  { "en": "Apa Itu Centralized Unit (CU) O-RAN?", "id": "Unit Terpusat (Lapis Atas)." },
  { "en": "Apa Kepanjangan Dari CU (Centralized Unit)?", "id": "Centralized Unit." },
  { "en": "Apa Itu Distributed Unit (DU) O-RAN?", "id": "Unit Terdistribusi (Dekat Radio)." },
  { "en": "Apa Kepanjangan Dari DU (Distributed Unit)?", "id": "Distributed Unit." },
  { "en": "Apa Itu Radio Unit (RU) O-RAN?", "id": "Unit Radio (Fisik Antena)." },
  { "en": "Apa Kepanjangan Dari RU (Radio Unit)?", "id": "Radio Unit." },
  { "en": "Apa Itu Small Cell?", "id": "BTS Kecil Berdaya Rendah." },
  { "en": "Apa Tujuan Small Cell?", "id": "Meningkatkan Kapasitas Jangkauan Area Padat." },
  { "en": "Apa Itu Femtocell?", "id": "Small Cell (Rumah, Kantor Kecil)." },
  { "en": "Apa Itu Picocell?", "id": "Small Cell (Gedung, Area Publik)." },
  { "en": "Apa Itu Macrocell?", "id": "Sel Besar (BTS Tradisional)." },
  { "en": "Apa Itu Distributed Antenna System (DAS)?", "id": "Sistem Antena Terdistribusi (Indoor)." },
  { "en": "Apa Kepanjangan Dari DAS (Distributed Antenna System)?", "id": "Distributed Antenna System." },
  { "en": "Tujuan DAS (Distributed Antenna System)?", "id": "Memperbaiki Sinyal Dalam Gedung." },
  { "en": "Apa Itu Common Public Radio Interface (CPRI)?", "id": "Standar Antarmuka BTS (Baseband Radio)." },
  { "en": "Apa Kepanjangan Dari CPRI (Common Public Radio Interface)?", "id": "Common Public Radio Interface." },
  { "en": "Apa Itu eCPRI (Evolved Common Public Radio Interface)?", "id": "Versi CPRI (Lebih Efisien, Untuk 5G)." },
  { "en": "Apa Kepanjangan Dari eCPRI (Evolved Common Public Radio Interface)?", "id": "Evolved Common Public Radio Interface." },
  { "en": "Apa Itu Fronthaul?", "id": "Koneksi Antara Unit Baseband Radio." },
  { "en": "Apa Itu Backhaul?", "id": "Koneksi Antara RAN Jaringan Inti." },
  { "en": "Apa Itu Midhaul?", "id": "Koneksi Antara CU DU (O-RAN)." },
  { "en": "Apa Itu Mobile Backhaul?", "id": "Koneksi Transport Jaringan Seluler." },
  { "en": "Opsi Teknologi Backhaul?", "id": "Microwave, Serat Optik." },
  { "en": "Apa Itu Synchronization (Sinkronisasi)?", "id": "Penyelarasan Waktu Frekuensi Jaringan." },
  { "en": "Mengapa Sinkronisasi Penting?", "id": "Menghindari Interferensi, Menjaga Kualitas." },
  { "en": "Apa Kepanjangan Dari PTP (Precision Time Protocol)?", "id": "Precision Time Protocol." },
  { "en": "Apa Fungsi PTP (Precision Time Protocol)?", "id": "Protokol Sinkronisasi Waktu Sangat Akurat." },
  { "en": "Apa Itu Standar IEEE 1588?", "id": "Standar Untuk PTP (Precision Time Protocol)." },
  { "en": "Apa Itu Synchronous Ethernet (SyncE)?", "id": "Sinkronisasi Frekuensi Lewat Lapis Fisik." },
  { "en": "Apa Kepanjangan Dari SyncE (Synchronous Ethernet)?", "id": "Synchronous Ethernet." },
  { "en": "Apa Beda PTP (Precision Time Protocol) Dan NTP (Network Time Protocol)?", "id": "PTP Jauh Lebih Akurat Daripada NTP." },
  { "en": "Apa Itu Public Safety Network?", "id": "Jaringan Komunikasi Darurat Publik." },
  { "en": "Contoh Jaringan Public Safety?", "id": "Polisi, Pemadam Kebakaran, Ambulans." },
  { "en": "Apa Itu LMR (Land Mobile Radio)?", "id": "Sistem Radio Komunikasi Dua Arah." },
  { "en": "Apa Kepanjangan Dari LMR (Land Mobile Radio)?", "id": "Land Mobile Radio." },
  { "en": "Apa Itu PTT (Push-to-Talk)?", "id": "Tombol Untuk Berbicara (Radio LMR)." },
  { "en": "Apa Kepanjangan Dari PTT (Push-to-Talk)?", "id": "Push-to-Talk." },
  { "en": "Apa Itu Mission-Critical Communication?", "id": "Komunikasi Sangat Andal (Darurat)." },
  { "en": "Apa Kepanjangan Dari MCPTT (Mission-Critical Push-to-Talk)?", "id": "Mission-Critical Push-to-Talk." },
  { "en": "Apa Itu MCPTT (Mission-Critical Push-to-Talk)?", "id": "PTT Standar 3GPP (LTE/5G)." },
  { "en": "Apa Kepanjangan Dari 3GPP (3rd Generation Partnership Project)?", "id": "3rd Generation Partnership Project." },
  { "en": "Apa Fungsi 3GPP (3rd Generation Partnership Project)?", "id": "Organisasi Standarisasi Seluler." },
  { "en": "Apa Itu FirstNet (First Responder Network)?", "id": "Jaringan LTE Khusus Darurat (AS)." },
  { "en": "Apa Itu Network Slicing (Public Safety)?", "id": "Slice Jaringan Khusus Layanan Darurat." },
  { "en": "Apa Itu Device-to-Device (D2D) Communication?", "id": "Komunikasi Langsung Antar Perangkat." },
  { "en": "Apa Kepanjangan Dari D2D (Device-to-Device)?", "id": "Device-to-Device." },
  { "en": "Apa Fungsi D2D (Device-to-Device) (Public Safety)?", "id": "Komunikasi Langsung Tanpa Jaringan." },
  { "en": "Apa Itu Proximity Services (ProSe)?", "id": "Layanan Komunikasi Jarak Dekat (D2D)." },
  { "en": "Apa Kepanjangan Dari ProSe (Proximity Services)?", "id": "Proximity Services." },
  { "en": "Apa Itu Radio Over IP (RoIP)?", "id": "Mengirim Sinyal Radio Lewat Jaringan IP." },
  { "en": "Apa Kepanjangan Dari RoIP (Radio Over IP)?", "id": "Radio Over IP." },
  { "en": "Apa Itu Interoperabilitas (Interoperability)?", "id": "Kemampuan Sistem Berbeda Bekerja Sama." },
  { "en": "Apa Itu Gateway (RoIP)?", "id": "Penghubung Jaringan Radio Berbeda." },
  { "en": "Apa Itu Regulatory Body (Badan Regulasi)?", "id": "Lembaga Pemerintah Pengatur Telekomunikasi." },
  { "en": "Apa Itu Alokasi Spektrum?", "id": "Penetapan Pita Frekuensi (Layanan Tertentu)." },
  { "en": "Apa Itu Lisensi Spektrum?", "id": "Izin Resmi Menggunakan Spektrum." },
  { "en": "Apa Itu Spektrum Tidak Berlisensi?", "id": "Frekuensi Bebas Digunakan (Wi-Fi, Bluetooth)." },
  { "en": "Apa Itu Spektrum Berlisensi?", "id": "Frekuensi Eksklusif (Seluler, Siaran)." },
  { "en": "Apa Itu Lelang Spektrum?", "id": "Proses Penjualan Hak Lisensi Spektrum." },
  { "en": "Apa Itu Universal Service Obligation (USO)?", "id": "Kewajiban Layanan Universal (Pemerataan Akses)." },
  { "en": "Apa Itu Terminasi Panggilan?", "id": "Proses Pengakhiran Panggilan (Penerima)." },
  { "en": "Apa Itu Biaya Interkoneksi?", "id": "Biaya Dibayar Antar Operator (Panggilan)." },
  { "en": "Apa Itu Mobile Number Portability (MNP)?", "id": "Memindahkan Nomor Telepon Antar Operator." },
  { "en": "Apa Kepanjangan Dari MNP (Mobile Number Portability)?", "id": "Mobile Number Portability." },
  { "en": "Apa Itu International Mobile Equipment Identity (IMEI)?", "id": "Nomor Identitas Unik Perangkat Seluler." },
  { "en": "Apa Fungsi IMEI (International Mobile Equipment Identity)?", "id": "Identifikasi Perangkat, Blokir Pencurian." },
  { "en": "Apa Itu SIM (Subscriber Identity Module) Card?", "id": "Kartu Identitas Pelanggan Seluler." },
  { "en": "Apa Itu IMSI (International Mobile Subscriber Identity)?", "id": "Nomor Identitas Unik Pelanggan (SIM)." },
  { "en": "Apa Kepanjangan Dari IMSI (International Mobile Subscriber Identity)?", "id": "International Mobile Subscriber Identity." },
  { "en": "Apa Itu ICCID (Integrated Circuit Card Identifier)?", "id": "Nomor Seri Unik Kartu SIM." },
  { "en": "Apa Kepanjangan Dari ICCID (Integrated Circuit Card Identifier)?", "id": "Integrated Circuit Card Identifier." },
  { "en": "Apa Itu SIM (Subscriber Identity Module) Lock?", "id": "Penguncian Perangkat Ke Operator Tertentu." },
  { "en": "Apa Itu PUK (Personal Unblocking Key)?", "id": "Kode Membuka SIM (Subscriber Identity Module)." },
  { "en": "Apa Kepanjangan Dari PUK (Personal Unblocking Key)?", "id": "Personal Unblocking Key." },
  { "en": "Apa Itu eSIM (Embedded SIM)?", "id": "SIM (Subscriber Identity Module) Digital Tertanam." },
  { "en": "Apa Kepanjangan Dari eSIM (Embedded SIM)?", "id": "Embedded Subscriber Identity Module." },
  { "en": "Apa Keuntungan eSIM (Embedded SIM)?", "id": "Mudah Ganti Operator, Tanpa Fisik." },
  { "en": "Apa Itu iSIM (Integrated SIM)?", "id": "SIM (Subscriber Identity Module) Terintegrasi CPU." },
  { "en": "Apa Kepanjangan Dari iSIM (Integrated SIM)?", "id": "Integrated Subscriber Identity Module." },
  { "en": "Apa Itu Mobile Virtual Network Operator (MVNO)?", "id": "Operator Seluler (Menumpang Jaringan Fisik)." },
  { "en": "Apa Itu Mobile Network Operator (MNO)?", "id": "Operator Pemilik Infrastruktur Jaringan." },
  { "en": "Apa Kepanjangan Dari MNO (Mobile Network Operator)?", "id": "Mobile Network Operator." },
  { "en": "Apa Itu Roaming?", "id": "Menggunakan Layanan Seluler Di Luar Jaringan." },
  { "en": "Apa Itu Roaming Internasional?", "id": "Roaming Di Negara Lain." },
  { "en": "Apa Itu Roaming Nasional?", "id": "Roaming Di Jaringan Lain (Satu Negara)." },
  { "en": "Apa Itu Billing (Penagihan)?", "id": "Proses Penagihan Layanan Telekomunikasi." },
  { "en": "Apa Itu Layanan Prabayar (Prepaid)?", "id": "Layanan (Bayar Di Muka, Isi Ulang)." },
  { "en": "Apa Itu Layanan Pascabayar (Postpaid)?", "id": "Layanan (Bayar Di Akhir, Tagihan)." },
  { "en": "Apa Itu Average Revenue Per User (ARPU)?", "id": "Pendapatan Rata-Rata Per Pengguna." },
  { "en": "Apa Kepanjangan Dari ARPU (Average Revenue Per User)?", "id": "Average Revenue Per User." },
  { "en": "Apa Itu Churn Rate?", "id": "Tingkat Pelanggan Berhenti Berlangganan." },
  { "en": "Apa Itu Over-The-Top (OTT) Service?", "id": "Layanan Konten Lewat Internet (Netflix)." },
  { "en": "Apa Kepanjangan Dari OTT (Over-The-Top)?", "id": "Over-The-Top." },
  { "en": "Apa Dampak OTT (Over-The-Top) Pada Operator?", "id": "Persaingan (Layanan Suara, SMS)." },
  { "en": "Contoh OTT (Over-The-Top) Messaging?", "id": "WhatsApp, Telegram." },
  { "en": "Contoh OTT (Over-The-Top) Streaming?", "id": "Netflix, YouTube." },
  { "en": "Apa Itu Net Neutrality (Netralitas Jaringan)?", "id": "Prinsip Perlakuan Setara Semua Trafik." },
  { "en": "Apa Itu Throttling (Jaringan)?", "id": "Pembatasan Kecepatan Internet (Sengaja)." },
  { "en": "Apa Itu Fair Usage Policy (FUP)?", "id": "Kebijakan Penggunaan Wajar (Batas Kuota)." },
  { "en": "Apa Kepanjangan Dari FUP (Fair Usage Policy)?", "id": "Fair Usage Policy." },
  { "en": "Apa Itu Zero-Rating?", "id": "Layanan Data Gratis (Aplikasi Tertentu)." },
  { "en": "Apa Itu Digital Divide (Kesenjangan Digital)?", "id": "Kesenjangan Akses Teknologi Informasi." },
  { "en": "Apa Itu Last Mile (Mil Terakhir)?", "id": "Segmen Jaringan Terakhir Ke Pelanggan." },
  { "en": "Tantangan Last Mile?", "id": "Biaya Mahal, Medan Sulit." },
  { "en": "Apa Itu Wireless Local Loop (WLL)?", "id": "Solusi Nirkabel Untuk Last Mile." },
  { "en": "Apa Itu Fixed Wireless Access (FWA)?", "id": "Akses Internet Tetap (Nirkabel)." },
  { "en": "Apa Kepanjangan Dari FWA (Fixed Wireless Access)?", "id": "Fixed Wireless Access." },
  { "en": "Contoh FWA (Fixed Wireless Access)?", "id": "Internet Nirkabel (5G, LTE) Rumah." },
  { "en": "Apa Itu International Telecommunication Union (ITU)?", "id": "Badan Standarisasi Telekomunikasi PBB." },
  { "en": "Apa Kepanjangan Dari ITU (International Telecommunication Union)?", "id": "International Telecommunication Union." },
  { "en": "Apa Itu ITU-T (Telecommunication Standardization Sector)?", "id": "Sektor Standarisasi Teknis ITU." },
  { "en": "Apa Itu ITU-R (Radiocommunication Sector)?", "id": "Sektor Standarisasi Spektrum Radio ITU." },
  { "en": "Apa Itu ITU-D (Development Sector)?", "id": "Sektor Pengembangan Telekomunikasi ITU." },
  { "en": "Apa Itu Kode Negara (Telepon)?", "id": "Kode Panggilan Internasional (Contoh +62)." },
  { "en": "Apa Itu Kode Area (Telepon)?", "id": "Kode Geografis Dalam Satu Negara." },
  { "en": "Apa Itu E.164?", "id": "Standar ITU (International Telecommunication Union) Penomoran Telepon." },
  { "en": "Apa Itu World Telecommunication Day?", "id": "Hari Telekomunikasi Sedunia (17 Mei)." },
  { "en": "Apa Itu Telemedicine?", "id": "Layanan Kesehatan Jarak Jauh (Telekomunikasi)." },
  { "en": "Apa Itu Kabel Kategori 5 (Cat 5)?", "id": "Kabel UTP (Unshielded Twisted Pair) 100 Mbps." },
  { "en": "Apa Itu Kabel Kategori 5e (Cat 5e)?", "id": "Kabel UTP (Unshielded Twisted Pair) 1 Gbps." },
  { "en": "Apa Itu Kabel Kategori 6 (Cat 6)?", "id": "Kabel UTP (Unshielded Twisted Pair) 10 Gbps (Pendek)." },
  { "en": "Apa Perbedaan Cat 6 Dan Cat 5e?", "id": "Cat 6 Frekuensi Lebih Tinggi." },
  { "en": "Apa Itu Konektor RJ11 (Registered Jack 11)?", "id": "Konektor Standar Kabel Telepon." },
  { "en": "Berapa Pin Konektor RJ45 (Registered Jack 45)?", "id": "Delapan (8) Pin." },
  { "en": "Berapa Pin Konektor RJ11 (Registered Jack 11)?", "id": "Empat (4) Atau Enam (6) Pin." },
  { "en": "Apa Itu Standar EIA/TIA (Electronic Industries Alliance/Telecommunications Industry Association)?", "id": "Standar Pengkabelan Jaringan." },
  { "en": "Apa Urutan Warna T568B?", "id": "Oranye-Putih, Oranye, Hijau-Putih, Biru." },
  { "en": "Apa Lanjutan Urutan T568B?", "id": "Biru-Putih, Hijau, Coklat-Putih, Coklat." },
  { "en": "Apa Itu Near-End Crosstalk (NEXT)?", "id": "Interferensi Sinyal Di Ujung Pengirim." },
  { "en": "Apa Kepanjangan Dari NEXT (Near-End Crosstalk)?", "id": "Near-End Crosstalk." },
  { "en": "Apa Itu Far-End Crosstalk (FEXT)?", "id": "Interferensi Sinyal Di Ujung Penerima." },
  { "en": "Apa Kepanjangan Dari FEXT (Far-End Crosstalk)?", "id": "Far-End Crosstalk." },
  { "en": "Apa Itu Attenuation-to-Crosstalk Ratio (ACR)?", "id": "Rasio Perbandingan Sinyal Redaman Crosstalk." },
  { "en": "Apa Kepanjangan Dari ACR (Attenuation-to-Crosstalk Ratio)?", "id": "Attenuation-to-Crosstalk Ratio." },
  { "en": "Apa Itu Kabel Plenum?", "id": "Kabel Tahan Api (Area Ventilasi)." },
  { "en": "Apa Itu Kabel Riser?", "id": "Kabel Antar Lantai Gedung (Vertikal)." },
  { "en": "Apa Itu Kabel Fiber Optik (Serat Optik)?", "id": "Kabel Transmisi Data Berbasis Cahaya." },
  { "en": "Apa Itu Inti (Core) Serat Optik?", "id": "Bagian Tengah Serat (Tempat Cahaya)." },
  { "en": "Apa Itu Cladding (Serat Optik)?", "id": "Lapisan Luar Inti (Memantulkan Cahaya)." },
  { "en": "Apa Itu Buffer (Serat Optik)?", "id": "Lapisan Pelindung Fisik Serat." },
  { "en": "Apa Itu Serat Optik Single-Mode (SMF)?", "id": "Serat Optik (Inti Kecil, Jarak Jauh)." },
  { "en": "Apa Kepanjangan Dari SMF (Single-Mode Fiber)?", "id": "Single-Mode Fiber." },
  { "en": "Apa Itu Serat Optik Multi-Mode (MMF)?", "id": "Serat Optik (Inti Besar, Jarak Pendek)." },
  { "en": "Apa Kepanjangan Dari MMF (Multi-Mode Fiber)?", "id": "Multi-Mode Fiber." },
  { "en": "Apa Sumber Cahaya SMF (Single-Mode Fiber)?", "id": "Laser." },
  { "en": "Apa Sumber Cahaya MMF (Multi-Mode Fiber)?", "id": "LED (Light Emitting Diode) Atau VCSEL." },
  { "en": "Apa Itu Dispersi (Serat Optik)?", "id": "Penyebaran Pulsa Cahaya (Membatasi Jarak)." },
  { "en": "Apa Itu Dispersi Kromatik?", "id": "Dispersi Akibat Beda Kecepatan Cahaya." },
  { "en": "Apa Itu Dispersi Modal?", "id": "Dispersi Akibat Beda Jalur Cahaya." },
  { "en": "Dispersi Apa Terjadi Di MMF (Multi-Mode Fiber)?", "id": "Dispersi Modal (Utama)." },
  { "en": "Apa Itu Konektor SC (Subscriber Connector)?", "id": "Konektor Optik (Kotak, Dorong-Tarik)." },
  { "en": "Apa Itu Konektor LC (Lucent Connector)?", "id": "Konektor Optik (Kecil, Mirip RJ45)." },
  { "en": "Apa Itu Konektor ST (Straight Tip)?", "id": "Konektor Optik (Bulat, Putar-Kunci)." },
  { "en": "Apa Itu Fusion Splicing?", "id": "Penyambungan Serat Optik (Peleburan)." },
  { "en": "Apa Itu Mechanical Splicing?", "id": "Penyambungan Serat Optik (Mekanis)." },
  { "en": "Apa Itu Optical Time-Domain Reflectometer (OTDR)?", "id": "Alat Uji (Lokasi Gangguan Serat)." },
  { "en": "Apa Itu Visual Fault Locator (VFL)?", "id": "Alat Pencari Putus Serat (Laser Merah)." },
  { "en": "Apa Itu Passive Optical Network (PON)?", "id": "Jaringan Optik Pasif (Tanpa Listrik)." },
  { "en": "Apa Itu Optical Line Terminal (OLT)?", "id": "Perangkat Pusat Jaringan PON (Provider)." },
  { "en": "Apa Itu Optical Network Terminal (ONT)?", "id": "Perangkat Akhir Jaringan PON (Pelanggan)." },
  { "en": "Apa Itu Optical Network Unit (ONU)?", "id": "Mirip ONT (Optical Network Terminal) (Multi-User)." },
  { "en": "Apa Kepanjangan Dari ONU (Optical Network Unit)?", "id": "Optical Network Unit." },
  { "en": "Apa Itu Optical Splitter (PON)?", "id": "Pembagi Sinyal Optik Pasif." },
  { "en": "Apa Itu Wavelength Division Multiplexing (WDM)?", "id": "Multiplexing Berbasis Panjang Gelombang." },
  { "en": "Apa Itu Dense WDM (DWDM)?", "id": "WDM (Wavelength Division Multiplexing) Saluran Sangat Rapat." },
  { "en": "Apa Itu Coarse WDM (CWDM)?", "id": "WDM (Wavelength Division Multiplexing) Saluran Renggang." },
  { "en": "Apa Itu Optical Amplifier (Penguat Optik)?", "id": "Perangkat Penguat Sinyal Cahaya." },
  { "en": "Apa Itu EDFA (Erbium-Doped Fiber Amplifier)?", "id": "Penguat Optik (Menggunakan Erbium)." },
  { "en": "Apa Fungsi Kabel Bawah Laut?", "id": "Menghubungkan Jaringan Antar Benua." },
  { "en": "Apa Itu SONET (Synchronous Optical Networking)?", "id": "Standar Transport Optik Amerika Utara." },
  { "en": "Apa Itu SDH (Synchronous Digital Hierarchy)?", "id": "Standar Transport Optik Internasional (ITU)." },
  { "en": "Apa Itu Optical Carrier (OC) Level?", "id": "Level Kecepatan Sinyal SONET." },
  { "en": "Apa Itu OC-1 (Optical Carrier 1)?", "id": "Kecepatan Dasar SONET (51.84 Mbps)." },
  { "en": "Apa Itu OC-3 (Optical Carrier 3)?", "id": "Kecepatan SONET (155.52 Mbps)." },
  { "en": "Apa Itu OC-12 (Optical Carrier 12)?", "id": "Kecepatan SONET (622.08 Mbps)." },
  { "en": "Apa Itu OC-48 (Optical Carrier 48)?", "id": "Kecepatan SONET (2.488 Gbps)." },
  { "en": "Apa Itu OC-192 (Optical Carrier 192)?", "id": "Kecepatan SONET (9.953 Gbps)." },
  { "en": "Apa Itu Synchronous Transport Module (STM)?", "id": "Level Kecepatan Sinyal SDH." },
  { "en": "Apa Kepanjangan Dari STM (Synchronous Transport Module)?", "id": "Synchronous Transport Module." },
  { "en": "Apa Itu STM-1 (Synchronous Transport Module 1)?", "id": "Kecepatan SDH (Setara OC-3)." },
  { "en": "Apa Itu STM-4 (Synchronous Transport Module 4)?", "id": "Kecepatan SDH (Setara OC-12)." },
  { "en": "Apa Itu STM-16 (Synchronous Transport Module 16)?", "id": "Kecepatan SDH (Setara OC-48)." },
  { "en": "Apa Itu STM-64 (Synchronous Transport Module 64)?", "id": "Kecepatan SDH (Setara OC-192)." },
  { "en": "Apa Itu Optical Transport Network (OTN)?", "id": "Standar Transport Optik Modern (Pengganti)." },
  { "en": "Apa Itu Forward Error Correction (FEC) OTN?", "id": "Koreksi Error Di Lapis Optik." },
  { "en": "Apa Itu Virtual Private Network (VPN)?", "id": "Jaringan Pribadi Virtual (Koneksi Aman)." },
  { "en": "Apa Itu Tunneling (VPN)?", "id": "Proses Membungkus Paket Data." },
  { "en": "Apa Itu VPN (Virtual Private Network) Remote Access?", "id": "VPN Untuk Pengguna Jarak Jauh." },
  { "en": "Apa Itu VPN (Virtual Private Network) Site-to-Site?", "id": "VPN Antar Dua Lokasi Jaringan." },
  { "en": "Apa Itu Internet Protocol Security (IPsec)?", "id": "Protokol Keamanan VPN Lapis 3." },
  { "en": "Apa Itu Authentication Header (AH)?", "id": "Bagian IPsec (Autentikasi, Integritas)." },
  { "en": "Apa Itu Encapsulating Security Payload (ESP)?", "id": "Bagian IPsec (Enkripsi, Autentikasi)." },
  { "en": "Apa Itu Tunnel Mode (IPsec)?", "id": "Mode IPsec (Enkripsi Seluruh Paket IP)." },
  { "en": "Apa Itu Transport Mode (IPsec)?", "id": "Mode IPsec (Enkripsi Payload Saja)." },
  { "en": "Apa Itu Internet Key Exchange (IKE)?", "id": "Protokol Negosiasi Kunci IPsec." },
  { "en": "Apa Itu Security Association (SA)?", "id": "Kesepakatan Keamanan Antar Peer IPsec." },
  { "en": "Apa Itu SSL/TLS (Secure Sockets Layer/Transport Layer Security) VPN?", "id": "VPN Menggunakan Protokol SSL/TLS." },
  { "en": "Apa Keuntungan SSL/TLS (Secure Sockets Layer/Transport Layer Security) VPN?", "id": "Mudah Lewati Firewall (Port 443)." },
  { "en": "Apa Itu Point-to-Point Tunneling Protocol (PPTP)?", "id": "Protokol VPN Sederhana (Lama, Tidak Aman)." },
  { "en": "Apa Itu Layer 2 Tunneling Protocol (L2TP)?", "id": "Protokol VPN (Gabungan PPTP L2F)." },
  { "en": "Apakah L2TP (Layer 2 Tunneling Protocol) Menyediakan Enkripsi?", "id": "Tidak, Harus Digabung IPsec." },
  { "en": "Apa Itu L2TP (Layer 2 Tunneling Protocol) Over IPsec?", "id": "Kombinasi VPN Umum (L2TP IPsec)." },
  { "en": "Apa Itu OpenVPN?", "id": "Solusi VPN Open-Source (Berbasis SSL/TLS)." },
  { "en": "Apa Itu Generic Routing Encapsulation (GRE)?", "id": "Protokol Tunneling Sederhana Cisco." },
  { "en": "Apakah GRE (Generic Routing Encapsulation) Menyediakan Enkripsi?", "id": "Tidak, Hanya Tunneling Saja." },
  { "en": "Bagaimana Mengamankan GRE (Generic Routing Encapsulation) Tunnel?", "id": "Menggunakan IPsec (Internet Protocol Security)." },
  { "en": "Apa Itu Dynamic Multipoint VPN (DMVPN)?", "id": "Solusi VPN (Virtual Private Network) Skalabel Cisco." },
  { "en": "Komponen Apa Saja Dalam DMVPN (Dynamic Multipoint VPN)?", "id": "mGRE, NHRP, IPsec." },
  { "en": "Apa Fungsi mGRE (Multipoint GRE)?", "id": "Satu Interface Untuk Banyak Tunnel." },
  { "en": "Apa Fungsi NHRP (Next Hop Resolution Protocol)?", "id": "Memetakan Alamat Tunnel Ke Publik." },
  { "en": "Apa Itu Hub (DMVPN)?", "id": "Router Pusat (Titik Pertemuan)." },
  { "en": "Apa Itu Spoke (DMVPN)?", "id": "Router Cabang (Remote)." },
  { "en": "Apa Itu DMVPN (Dynamic Multipoint VPN) Phase 1?", "id": "Komunikasi Spoke-to-Spoke Melalui Hub." },
  { "en": "Apa Itu DMVPN (Dynamic Multipoint VPN) Phase 2?", "id": "Komunikasi Spoke-to-Spoke Langsung (Dinamis)." },
  { "en": "Apa Itu DMVPN (Dynamic Multipoint VPN) Phase 3?", "id": "Penyederhanaan Phase 2 (NHRP Redirect)." },
  { "en": "Apa Itu Software-Defined Networking (SDN)?", "id": "Arsitektur Jaringan (Control Plane Terpisah)." },
  { "en": "Apa Itu Control Plane (SDN)?", "id": "Bagian Jaringan (Pengambilan Keputusan, Otak)." },
  { "en": "Apa Itu Data Plane (SDN)?", "id": "Bagian Jaringan (Penerusan Paket, Otot)." },
  { "en": "Apa Keuntungan SDN (Software-Defined Networking)?", "id": "Terpusat, Terprogram, Fleksibel." },
  { "en": "Apa Itu SDN (Software-Defined Networking) Controller?", "id": "Pengontrol Terpusat Jaringan SDN." },
  { "en": "Apa Itu Southbound Interface (SDN)?", "id": "Antarmuka Controller Ke Data Plane." },
  { "en": "Contoh Protokol Southbound?", "id": "OpenFlow." },
  { "en": "Apa Itu OpenFlow?", "id": "Protokol Standar Komunikasi Southbound." },
  { "en": "Apa Itu Northbound Interface (SDN)?", "id": "Antarmuka Controller Ke Aplikasi." },
  { "en": "Contoh Protokol Northbound?", "id": "REST (Representational State Transfer) API." },
  { "en": "Apa Itu Network Functions Virtualization (NFV)?", "id": "Virtualisasi Fungsi Jaringan (Firewall, Router)." },
  { "en": "Apa Tujuan NFV (Network Functions Virtualization)?", "id": "Mengurangi Ketergantungan Perangkat Keras." },
  { "en": "Apa Itu Virtual Network Function (VNF)?", "id": "Fungsi Jaringan Virtual (vFirewall)." }


        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
