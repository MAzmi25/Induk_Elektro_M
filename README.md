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


    { "en": "Siapa Penemu Induksi Elektromagnetik?", "id": "Michael Faraday." },
    { "en": "Apa Yang Menghasilkan Arus Induksi?", "id": "Perubahan Fluks Magnetik." },
    { "en": "Apa Itu Fluks Magnetik?", "id": "Jumlah Garis Gaya Magnetik." },
    { "en": "Hukum Apa Yang Menjelaskan Induksi Elektromagnetik?", "id": "Hukum Induksi Faraday." },
    { "en": "Apa Satuan Fluks Magnetik?", "id": "Weber (Wb)." },
    { "en": "Apa Itu GGL Induksi?", "id": "Gaya Gerak Listrik Yang Diinduksi." },
    { "en": "Apa Satuan GGL Induksi?", "id": "Volt (V)." },
    { "en": "Bagaimana Cara Menginduksi Arus Dalam Kumparan?", "id": "Gerakkan Magnet Dekat Kumparan." },
    { "en": "Atau Gerakkan Kumparan Dekat?", "id": "Sebuah Magnet Diam." },
    { "en": "Atau Ubah Arus Di Kumparan Lain?", "id": "Dekat Kumparan Pertama." },
    { "en": "Apa Peran Gerakan Relatif?", "id": "Gerakan Relatif Menciptakan Perubahan Fluks." },
    { "en": "Hukum Apa Yang Menentukan Arah Arus Induksi?", "id": "Hukum Lenz." },
    { "en": "Apa Isi Hukum Lenz?", "id": "Arus Induksi Melawan Perubahan Penyebabnya." },
    { "en": "Jika Fluks Magnet Bertambah, Arus Induksi Bagaimana?", "id": "Menghasilkan Medan Magnet Yang Berlawanan." },
    { "en": "Jika Fluks Magnet Berkurang, Arus Induksi Bagaimana?", "id": "Menghasilkan Medan Magnet Yang Searah." },
    { "en": "Hukum Lenz Adalah Bentuk Kekekalan Apa?", "id": "Hukum Kekekalan Energi." },
    { "en": "Aturan Tangan Kanan Digunakan Untuk Apa?", "id": "Menentukan Arah Arus, Medan, Gaya." },
    { "en": "Apa Itu Induktansi Diri?", "id": "Sifat Kumparan Menginduksi GGL Sendiri." },
    { "en": "Penyebab Induktansi Diri?", "id": "Perubahan Arus Dalam Kumparan Itu Sendiri." },
    { "en": "Apa Satuan Induktansi?", "id": "Henry (H)." },
    { "en": "Komponen Apa Yang Memiliki Induktansi?", "id": "Induktor Atau Kumparan." },
    { "en": "Apa Simbol Untuk Induktor?", "id": "Serangkaian Loop Atau Lilitan." },
    { "en": "GGL Induksi Diri Melawan Apa?", "id": "Perubahan Arus Yang Melewatinya." },
    { "en": "Apa Itu Induktansi Bersama?", "id": "Efek Induksi Antara Dua Kumparan Berdekatan." },
    { "en": "Bagaimana Prinsip Kerja Transformator?", "id": "Berdasarkan Prinsip Induktansi Bersama." },
    { "en": "Apa Fungsi Transformator?", "id": "Menaikkan Atau Menurunkan Tegangan AC." },
    { "en": "Apa Itu Transformator Step-Up?", "id": "Transformator Yang Menaikkan Tegangan." },
    { "en": "Lilitan Sekunder Step-Up Lebih Banyak Atau Sedikit?", "id": "Lebih Banyak Dari Lilitan Primer." },
    { "en": "Apa Itu Transformator Step-Down?", "id": "Transformator Yang Menurunkan Tegangan." },
    { "en": "Lilitan Sekunder Step-Down Lebih Banyak Atau Sedikit?", "id": "Lebih Sedikit Dari Lilitan Primer." },
    { "en": "Apakah Transformator Bekerja Pada Arus DC?", "id": "Tidak, Hanya Bekerja Pada Arus AC." },
    { "en": "Mengapa Trafo Tidak Bekerja Pada DC?", "id": "Karena Arus DC Tidak Menghasilkan Perubahan Fluks." },
    { "en": "Apa Itu Generator Listrik?", "id": "Alat Pengubah Energi Mekanik Ke Listrik." },
    { "en": "Prinsip Kerja Generator?", "id": "Berdasarkan Induksi Elektromagnetik." },
    { "en": "Apa Bagian Utama Generator?", "id": "Magnet, Kumparan, Dan Cincin Selip." },
    { "en": "Apa Fungsi Cincin Selip?", "id": "Menghubungkan Kumparan Berputar Ke Sirkuit Luar." },
    { "en": "Generator AC Menghasilkan Tegangan Berbentuk Apa?", "id": "Gelombang Sinusoidal." },
    { "en": "Apa Itu Komutator?", "id": "Pengganti Cincin Selip Pada Generator DC." },
    { "en": "Apa Fungsi Komutator?", "id": "Mengubah Arus AC Internal Menjadi DC." },
    { "en": "Apa Itu Motor Listrik?", "id": "Alat Pengubah Energi Listrik Ke Mekanik." },
    { "en": "Prinsip Kerja Motor?", "id": "Kebalikan Dari Prinsip Kerja Generator." },
    { "en": "Apa Itu Arus Eddy?", "id": "Arus Induksi Yang Berputar Dalam Konduktor." },
    { "en": "Di Mana Arus Eddy Terbentuk?", "id": "Dalam Inti Besi Yang Mengalami Perubahan Fluks." },
    { "en": "Apakah Arus Eddy Merugikan?", "id": "Ya, Menyebabkan Pemanasan Dan Kehilangan Energi." },
    { "en": "Bagaimana Cara Mengurangi Arus Eddy?", "id": "Menggunakan Inti Besi Berlaminasi." },
    { "en": "Apa Itu Inti Besi Berlaminasi?", "id": "Inti Terdiri Dari Lempengan Logam Tipis." },
    { "en": "Lapisan Apa Yang Memisahkan Lempengan?", "id": "Lapisan Isolator Tipis." },
    { "en": "Di Mana Arus Eddy Dimanfaatkan?", "id": "Dalam Rem Magnetik Dan Kompor Induksi." },
    { "en": "Bagaimana Rem Magnetik Bekerja?", "id": "Arus Eddy Menciptakan Gaya Yang Melawan Gerakan." },
    { "en": "Bagaimana Kompor Induksi Bekerja?", "id": "Arus Eddy Memanaskan Langsung Dasar Panci." },
    { "en": "Apa Itu GGL Induksi Diri Balik?", "id": "GGL Yang Terjadi Pada Motor Listrik." },
    { "en": "Efek GGL Balik Pada Motor?", "id": "Membatasi Arus Yang Mengalir Ke Motor." },
    { "en": "Semakin Cepat Motor Berputar, GGL Balik Bagaimana?", "id": "Semakin Besar." },
    { "en": "Apa Itu Medan Magnet?", "id": "Daerah Di Sekitar Magnet." },
    { "en": "Apa Itu Medan Listrik?", "id": "Daerah Di Sekitar Muatan Listrik." },
    { "en": "Hubungan Antara Keduanya?", "id": "Perubahan Satu Medan Menghasilkan Medan Lainnya." },
    { "en": "Teori Ini Disebut Apa?", "id": "Teori Elektromagnetisme Maxwell." },
    { "en": "Gelombang Elektromagnetik Terdiri Dari Apa?", "id": "Medan Listrik Dan Magnet Yang Merambat." },
    { "en": "Apa Itu Gaya Lorentz?", "id": "Gaya Pada Muatan Bergerak Di Medan Magnet." },
    { "en": "Arah Gaya Lorentz Tegak Lurus Terhadap Apa?", "id": "Arah Kecepatan Dan Arah Medan Magnet." },
    { "en": "Prinsip Kerja Motor Listrik Menggunakan Gaya Apa?", "id": "Gaya Lorentz." },
    { "en": "Apa Yang Mempengaruhi Besar GGL Induksi?", "id": "Jumlah Lilitan Kumparan." },
    { "en": "Semakin Banyak Lilitan, GGL Induksi Bagaimana?", "id": "Semakin Besar GGL Induksi Yang Dihasilkan." },
    { "en": "Faktor Lain Yang Mempengaruhi GGL Induksi?", "id": "Kecepatan Perubahan Fluks Magnetik." },
    { "en": "Perubahan Fluks Lebih Cepat, GGL Induksi Bagaimana?", "id": "Semakin Besar GGL Induksi Yang Dihasilkan." },
    { "en": "Faktor Ketiga Yang Mempengaruhi GGL Induksi?", "id": "Kekuatan Medan Magnet." },
    { "en": "Medan Magnet Lebih Kuat, GGL Induksi Bagaimana?", "id": "Semakin Besar GGL Induksi Yang Dihasilkan." },
    { "en": "Apa Rumus GGL Induksi Faraday?", "id": "GGL = -N * (ΔΦ / Δt)." },
    { "en": "N Mewakili Apa?", "id": "Jumlah Lilitan Dalam Kumparan." },
    { "en": "ΔΦ / Δt Mewakili Apa?", "id": "Laju Perubahan Fluks Magnetik." },
    { "en": "Tanda Negatif Dalam Rumus Menunjukkan Apa?", "id": "Hukum Lenz (Arah Yang Berlawanan)." },
    { "en": "Apa Itu Solenoida?", "id": "Kumparan Kawat Panjang Berbentuk Tabung." },
    { "en": "Apa Itu Toroida?", "id": "Solenoida Yang Dibengkokkan Menjadi Lingkaran." },
    { "en": "Induktansi Solenoida Bergantung Pada Apa?", "id": "Jumlah Lilitan, Panjang, Dan Luas." },
    { "en": "Energi Yang Tersimpan Dalam Induktor Bergantung Apa?", "id": "Induktansi Dan Kuadrat Arus." },
    { "en": "Rumus Energi Induktor?", "id": "E = ½ * L * I²." },
    { "en": "Apa Itu Rangkaian RL?", "id": "Rangkaian Yang Mengandung Resistor Dan Induktor." },
    { "en": "Apa Itu Rangkaian LC?", "id": "Rangkaian Yang Mengandung Induktor Dan Kapasitor." },
    { "en": "Rangkaian LC Ideal Dapat Melakukan Apa?", "id": "Berisolasi, Memindahkan Energi Terus Menerus." },
    { "en": "Energi Berpindah Antara Apa?", "id": "Medan Magnet Induktor Dan Medan Listrik Kapasitor." },
    { "en": "Apa Itu Mikrofon Dinamis?", "id": "Mikrofon Yang Bekerja Berdasarkan Induksi." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Diafragma Menggerakkan Kumparan Dalam Medan Magnet." },
    { "en": "Apa Itu 'Magnetic Levitation'?", "id": "Mengangkat Benda Menggunakan Medan Magnet." },
    { "en": "Kereta Maglev Menggunakan Prinsip Apa?", "id": "Prinsip Tolak-Menolak Dan Tarik-Menarik Magnet." },
    { "en": "Apa Itu 'Wireless Charging'?", "id": "Pengisian Baterai Tanpa Kabel." },
    { "en": "'Wireless Charging' Menggunakan Prinsip Apa?", "id": "Prinsip Induksi Elektromagnetik." },
    { "en": "Dua Kumparan Apa Yang Digunakan?", "id": "Kumparan Pemancar Dan Kumparan Penerima." },
    { "en": "Apa Itu Metal Detector?", "id": "Alat Untuk Mendeteksi Keberadaan Logam." },
    { "en": "Bagaimana Cara Kerja Metal Detector?", "id": "Mendeteksi Perubahan Medan Akibat Arus Eddy." },
    { "en": "Apa Itu 'Quenching'?", "id": "Hilangnya Sifat Superkonduktor Secara Tiba-tiba." },
    { "en": "Apa Itu Superkonduktor?", "id": "Bahan Dengan Hambatan Listrik Nol." },
    { "en": "Medan Magnet Kuat Dihasilkan Oleh Apa?", "id": "Elektromagnet Superkonduktor." },
    { "en": "Di Mana Ini Digunakan?", "id": "Mesin MRI Dan Akselerator Partikel." },
    { "en": "Apa Itu Efek Hall?", "id": "Timbulnya Tegangan Melintang Pada Konduktor." },
    { "en": "Kapan Efek Hall Terjadi?", "id": "Saat Konduktor Berarus Dalam Medan Magnet." },
    { "en": "Sensor Efek Hall Digunakan Untuk Apa?", "id": "Mendeteksi Keberadaan Medan Magnet." },
    { "en": "Apa Itu Elektromagnet?", "id": "Magnet Yang Dibuat Dengan Aliran Listrik." },
    { "en": "Bagaimana Cara Membuat Elektromagnet Sederhana?", "id": "Lilitkan Kawat Pada Inti Besi." },
    { "en": "Apa Fungsi Inti Besi?", "id": "Memperkuat Medan Magnet Yang Dihasilkan." },
    { "en": "Kekuatan Elektromagnet Bergantung Pada Apa?", "id": "Jumlah Lilitan Dan Besar Arus." },
    { "en": "Semakin Besar Arus, Medan Magnet Bagaimana?", "id": "Semakin Kuat Medan Magnetnya." },
    { "en": "Aplikasi Elektromagnet?", "id": "Bel Listrik, Relay, Kunci Pintu Magnetik." },
    { "en": "Apa Itu Relay?", "id": "Saklar Yang Dikendalikan Secara Elektromagnetik." },
    { "en": "Bagaimana Relay Bekerja?", "id": "Elektromagnet Menarik Saklar Untuk Menutup Sirkuit." },
    { "en": "Apa Itu GGL Induksi Pada Kawat Lurus?", "id": "GGL Yang Timbul Saat Kawat Memotong Medan." },
    { "en": "Rumus GGL Induksi Kawat Lurus?", "id": "GGL = B * L * v." },
    { "en": "B Mewakili Apa?", "id": "Kuat Medan Magnet (Tesla)." },
    { "en": "L Mewakili Apa?", "id": "Panjang Kawat Dalam Medan." },
    { "en": "v Mewakili Apa?", "id": "Kecepatan Gerak Kawat." },
    { "en": "Syarat Agar GGL Timbul?", "id": "Kawat Harus Memotong Garis Gaya Magnet." },
    { "en": "Jika Kawat Bergerak Sejajar Medan, GGL nya?", "id": "Nol." },
    { "en": "Apa Itu Fluks Diri?", "id": "Fluks Magnetik Yang Dihasilkan Oleh Kumparan Sendiri." },
    { "en": "Induktansi Diri Adalah Rasio Antara Apa?", "id": "Fluks Diri Dan Arus Penyebabnya." },
    { "en": "Apa Yang Terjadi Saat Saklar Rangkaian RL Ditutup?", "id": "Arus Tidak Langsung Mencapai Maksimum." },
    { "en": "Mengapa Arus Naik Perlahan?", "id": "Karena GGL Induksi Diri Melawan Kenaikan Arus." },
    { "en": "Apa Yang Terjadi Saat Saklar Rangkaian RL Dibuka?", "id": "Timbul Percikan Api Pada Saklar." },
    { "en": "Mengapa Timbul Percikan Api?", "id": "Induktor Berusaha Mempertahankan Aliran Arus." },
    { "en": "Induktor Menghasilkan GGL Induksi Bagaimana?", "id": "Sangat Tinggi Untuk Meneruskan Arus." },
    { "en": "Fenomena Ini Digunakan Dalam Sistem Apa?", "id": "Sistem Pengapian Mobil Konvensional." },
    { "en": "Apa Itu Koil Pengapian?", "id": "Induktor Besar Untuk Menghasilkan Tegangan Tinggi." },
    { "en": "Apa Efek Penambahan Inti Besi Pada Induktansi?", "id": "Meningkatkan Nilai Induktansi Secara Drastis." },
    { "en": "Bahan Inti Besi Disebut Apa?", "id": "Bahan Feromagnetik." },
    { "en": "Contoh Bahan Feromagnetik?", "id": "Besi, Baja, Nikel, Kobalt." },
    { "en": "Apa Itu Permeabilitas Magnetik?", "id": "Kemampuan Bahan Untuk Dilewati Fluks Magnet." },
    { "en": "Bahan Feromagnetik Punya Permeabilitas Bagaimana?", "id": "Sangat Tinggi." },
    { "en": "Apa Itu Inti Udara (Air Core)?", "id": "Kumparan Tanpa Inti Feromagnetik." },
    { "en": "Induktansi Inti Udara Lebih Besar Atau Kecil?", "id": "Jauh Lebih Kecil." },
    { "en": "Kapan Inti Udara Digunakan?", "id": "Pada Rangkaian Frekuensi Sangat Tinggi." },
    { "en": "Mengapa Tidak Pakai Inti Besi Di Frekuensi Tinggi?", "id": "Karena Kehilangan Energi Akibat Arus Eddy." },
    { "en": "Apa Itu Kehilangan Histeresis?", "id": "Energi Yang Hilang Untuk Memagnetisasi Inti." },
    { "en": "Apa Prinsip Kerja Hard Drive?", "id": "Menyimpan Data Sebagai Pola Magnetik." },
    { "en": "Bagaimana Data Dibaca Dari Hard Drive?", "id": "Head Pembaca Mendeteksi Perubahan Medan Magnet." },
    { "en": "Proses Ini Menggunakan Prinsip Apa?", "id": "Induksi Elektromagnetik." },
    { "en": "Apa Itu Kartu Kredit/ATM?", "id": "Memiliki Strip Magnetik Untuk Menyimpan Data." },
    { "en": "Bagaimana Mesin Membaca Strip Magnetik?", "id": "Menggesekkannya Melewati Head Pembaca." },
    { "en": "Apa Itu Speaker Dinamis?", "id": "Speaker Yang Menggunakan Kumparan Dan Magnet." },
    { "en": "Bagaimana Speaker Bekerja?", "id": "Arus Sinyal Audio Menggerakkan Kumparan." },
    { "en": "Gerakan Kumparan Menggetarkan Apa?", "id": "Konus Speaker Untuk Menghasilkan Suara." },
    { "en": "Prinsip Ini Kebalikan Dari Apa?", "id": "Mikrofon Dinamis." },
    { "en": "Apakah Speaker Bisa Jadi Mikrofon?", "id": "Ya, Meskipun Kualitasnya Tidak Begitu Baik." },
    { "en": "Apa Itu Pickup Gitar Listrik?", "id": "Sensor Yang Mengubah Getaran Senar Menjadi Sinyal." },
    { "en": "Pickup Gitar Menggunakan Prinsip Apa?", "id": "Induksi Elektromagnetik." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Senar Bergetar Mengubah Fluks Magnet Kumparan." },
    { "en": "Apa Itu 'Ground Fault Circuit Interrupter' (GFCI)?", "id": "Alat Pengaman Dari Sengatan Listrik." },
    { "en": "Bagaimana GFCI Bekerja?", "id": "Mendeteksi Perbedaan Arus Yang Sangat Kecil." },
    { "en": "Perbedaan Arus Menandakan Apa?", "id": "Ada Arus Yang Bocor Ke Tanah." },
    { "en": "Apa Yang Dilakukan GFCI Saat Mendeteksi Kebocoran?", "id": "Segera Memutuskan Sirkuit Listrik." },
    { "en": "Apa Itu Kipas Angin Listrik?", "id": "Pada Dasarnya Adalah Sebuah Motor Listrik." },
    { "en": "Apa Itu Blender?", "id": "Juga Menggunakan Motor Listrik Universal." },
    { "en": "Apa Itu Sifat Magnet Bumi?", "id": "Bumi Bertindak Seperti Magnet Batang Raksasa." },
    { "en": "Apa Itu Deklinasi Magnetik?", "id": "Sudut Antara Utara Geografis Dan Utara Magnetik." },
    { "en": "Apa Itu Inklinasi Magnetik?", "id": "Sudut Medan Magnet Bumi Terhadap Horisontal." },
    { "en": "Apakah Medan Magnet Bumi Konstan?", "id": "Tidak, Terus Berubah Dan Bahkan Bisa Terbalik." },
    { "en": "Apa Fungsi Medan Magnet Bumi?", "id": "Melindungi Kita Dari Angin Matahari." },
    { "en": "Apa Itu Aurora?", "id": "Cahaya Indah Akibat Partikel Angin Matahari." },
    { "en": "Di Mana Aurora Terjadi?", "id": "Di Dekat Kutub Magnet Bumi." },
    { "en": "Apa Itu GGL Gerak?", "id": "GGL Induksi Akibat Gerakan Konduktor." },
    { "en": "Mengapa Elektron Bergerak Dalam Kawat?", "id": "Karena Gaya Lorentz Bekerja Pada Elektron." },
    { "en": "Apakah Hukum Faraday Berlaku Untuk Semua Kasus?", "id": "Ya, Bentuk Umum Dari Induksi." },
    { "en": "Apa Itu Fluks Magnetik Melalui Sebuah Loop?", "id": "Φ = B * A * cos(θ)." },
    { "en": "A Mewakili Apa?", "id": "Luas Area Loop." },
    { "en": "θ Mewakili Apa?", "id": "Sudut Antara Medan Dan Normal Area." },
    { "en": "Fluks Maksimum Terjadi Saat Sudut Berapa?", "id": "Nol Derajat (Medan Tegak Lurus Area)." },
    { "en": "Fluks Nol Terjadi Saat Sudut Berapa?", "id": "Sembilan Puluh Derajat (Medan Sejajar Area)." },
    { "en": "Tiga Cara Mengubah Fluks?", "id": "Ubah B, Ubah A, Atau Ubah θ." },
    { "en": "Generator Mengubah Apa?", "id": "Mengubah Sudut (θ) Dengan Memutar Kumparan." },
    { "en": "Bagaimana Besarnya GGL Bergantung Pada Kecepatan Putaran?", "id": "Berbanding Lurus Dengan Kecepatan Putaran." },
    { "en": "Semakin Cepat Diputar, GGL Bagaimana?", "id": "Semakin Besar Dan Frekuensi Semakin Tinggi." },
    { "en": "Apa Itu 'Slip Ring'?", "id": "Cincin Selip Pada Generator AC." },
    { "en": "Apa Itu 'Split Ring Commutator'?", "id": "Komutator Cincin Belah Pada Generator DC." },
    { "en": "Output Generator DC Berbentuk Apa?", "id": "Tegangan DC Yang Berdenyut (Pulsating DC)." },
    { "en": "Bagaimana Cara Menghaluskan Output DC?", "id": "Menggunakan Banyak Kumparan Dan Segmen Komutator." },
    { "en": "Apa Itu Armatur?", "id": "Bagian Generator Atau Motor Yang Berputar." },
    { "en": "Apa Itu Stator?", "id": "Bagian Generator Atau Motor Yang Diam." },
    { "en": "Apa Itu Arus Bolak-balik (AC)?", "id": "Arus Yang Arahnya Berubah Secara Periodik." },
    { "en": "Apa Itu Arus Searah (DC)?", "id": "Arus Yang Mengalir Dalam Satu Arah." },
    { "en": "Apa Itu Efisiensi Transformator?", "id": "Rasio Daya Output Terhadap Daya Input." },
    { "en": "Transformator Ideal Memiliki Efisiensi Berapa?", "id": "Seratus Persen (100%)." },
    { "en": "Penyebab Kehilangan Daya Pada Trafo Nyata?", "id": "Arus Eddy, Histeresis, Resistansi Kumparan." },
    { "en": "Bagaimana Rasio Tegangan Dan Lilitan Trafo?", "id": "Vp / Vs = Np / Ns." },
    { "en": "Bagaimana Rasio Arus Dan Lilitan Trafo Ideal?", "id": "Ip / Is = Ns / Np." },
    { "en": "Pada Trafo Step-Up, Arus Sekunder Bagaimana?", "id": "Lebih Kecil Dari Arus Primer." },
    { "en": "Pada Trafo Step-Down, Arus Sekunder Bagaimana?", "id": "Lebih Besar Dari Arus Primer." },
    { "en": "Prinsip Ini Menunjukkan Kekekalan Apa?", "id": "Kekekalan Daya (P_in = P_out)." },
    { "en": "Apa Itu Sikat (Brushes) Pada Motor?", "id": "Kontak Geser Untuk Menghantar Arus Ke Komutator." },
    { "en": "Apa Masalah Umum Sikat Motor?", "id": "Bisa Aus Dan Perlu Diganti." },
    { "en": "Apa Itu Motor Tanpa Sikat (Brushless Motor)?", "id": "Motor DC Yang Tidak Menggunakan Sikat." },
    { "en": "Keuntungan Motor Tanpa Sikat?", "id": "Lebih Efisien, Tahan Lama, Dan Tidak Berisik." },
    { "en": "Bagaimana Komutasinya Dilakukan?", "id": "Secara Elektronik Menggunakan Sensor." },
    { "en": "Apa Itu Medan Magnet Seragam?", "id": "Medan Magnet Dengan Arah Dan Kuat Sama." },
    { "en": "Bagaimana Garis Gaya Medan Magnet Seragam?", "id": "Sejajar Dan Rapatnya Sama." },
    { "en": "Di Mana Medan Magnet Paling Kuat?", "id": "Di Dekat Kutub Magnet." },
    { "en": "Arah Garis Gaya Magnet?", "id": "Dari Kutub Utara Ke Kutub Selatan." },
    { "en": "Apakah Garis Gaya Magnet Pernah Berpotongan?", "id": "Tidak, Tidak Pernah." },
    { "en": "Apa Itu 'Right-Hand Grip Rule'?", "id": "Aturan Genggaman Tangan Kanan Untuk Kawat." },
    { "en": "Ibu Jari Menunjukkan Arah Apa?", "id": "Arah Arus Listrik." },
    { "en": "Jari-jari Lain Menunjukkan Arah Apa?", "id": "Arah Medan Magnet Yang Melingkar." },
    { "en": "Aturan Ini Untuk Elektromagnet?", "id": "Ya, Untuk Menentukan Kutubnya." },
    { "en": "Jari-jari Mengikuti Arah Apa?", "id": "Arah Lilitan Arus." },
    { "en": "Ibu Jari Menunjuk Ke Arah Apa?", "id": "Kutub Utara Elektromagnet." },
    { "en": "Apa Itu Aturan Tangan Kiri Fleming?", "id": "Untuk Menentukan Arah Gaya Lorentz." },
    { "en": "Ibu Jari Menunjukkan Arah Apa?", "id": "Gaya (F)." },
    { "en": "Jari Telunjuk Menunjukkan Arah Apa?", "id": "Medan Magnet (B)." },
    { "en": "Jari Tengah Menunjukkan Arah Apa?", "id": "Arus (I)." },
    { "en": "Aturan Tangan Kanan Fleming Untuk Apa?", "id": "Untuk Menentukan Arah Arus Induksi." },
    { "en": "Apa Itu 'Motional EMF'?", "id": "Nama Lain Untuk GGL Induksi Gerak." },
    { "en": "Mengapa Disebut 'Motional'?", "id": "Karena Dihasilkan Oleh Gerakan (Motion)." },
    { "en": "Apa Itu Medan Magnet Remanen?", "id": "Sisa Magnetisme Setelah Medan Eksternal Hilang." },
    { "en": "Bahan Apa Yang Punya Remanensi Tinggi?", "id": "Baja (Untuk Magnet Permanen)." },
    { "en": "Bahan Apa Yang Punya Remanensi Rendah?", "id": "Besi Lunak (Untuk Inti Elektromagnet)." },
    { "en": "Apa Itu Siklus Histeresis?", "id": "Grafik Yang Menunjukkan Sifat Magnetik Bahan." },
    { "en": "Luas Loop Histeresis Menunjukkan Apa?", "id": "Energi Yang Hilang Sebagai Panas." },
    { "en": "Inti Trafo Sebaiknya Punya Loop Bagaimana?", "id": "Loop Histeresis Yang Sempit." },
    { "en": "Apa Itu Efek Barkhausen?", "id": "Loncatan Tiba-tiba Dalam Proses Magnetisasi." },
    { "en": "Penyebabnya?", "id": "Pergerakan Dinding Domain Magnetik." },
    { "en": "Apa Itu Domain Magnetik?", "id": "Daerah Kecil Di Mana Momen Magnet Searah." },
    { "en": "Pada Bahan Tak Bermagnet, Domain Bagaimana?", "id": "Arahnya Acak, Saling Menghilangkan." },
    { "en": "Saat Dimagnetisasi, Domain Bagaimana?", "id": "Menjadi Searah Dengan Medan Eksternal." },
    { "en": "Apa Itu Suhu Curie?", "id": "Suhu Di Atas Mana Bahan Feromagnetik Kehilangan Sifatnya." },
    { "en": "Apa Itu Bahan Paramagnetik?", "id": "Bahan Yang Sedikit Tertarik Magnet." },
    { "en": "Contoh Bahan Paramagnetik?", "id": "Aluminium, Platinum." },
    { "en": "Apa Itu Bahan Diamagnetik?", "id": "Bahan Yang Sedikit Ditolak Magnet." },
    { "en": "Contoh Bahan Diamagnetik?", "id": "Tembaga, Air, Bismut." },
    { "en": "Efek Diamagnetik Paling Kuat Pada Bahan Apa?", "id": "Superkonduktor (Efek Meissner)." },
    { "en": "Apa Itu Efek Meissner?", "id": "Penolakan Total Medan Magnet Oleh Superkonduktor." },
    { "en": "Apa Itu Persamaan Maxwell?", "id": "Empat Persamaan Yang Mendasari Elektromagnetisme." },
    { "en": "Hukum Faraday Termasuk Dalam Persamaan Maxwell?", "id": "Ya, Salah Satu Dari Keempatnya." },
    { "en": "Apa Yang Diprediksi Oleh Persamaan Maxwell?", "id": "Keberadaan Gelombang Elektromagnetik." },
    { "en": "Berapa Kecepatan Gelombang Elektromagnetik?", "id": "Sama Dengan Kecepatan Cahaya." },
    { "en": "Kesimpulannya?", "id": "Cahaya Adalah Gelombang Elektromagnetik." },
    { "en": "Apa Itu Energi Yang Tersimpan Di Medan Magnet?", "id": "Energi Yang Dibutuhkan Untuk Menciptakan Medan." },
    { "en": "Di Mana Energi Ini Disimpan?", "id": "Dalam Ruang Di Sekitar Arus." },
    { "en": "Apa Itu Kepadatan Energi Magnetik?", "id": "Energi Magnetik Per Satuan Volume." },
    { "en": "Apa Itu Rangkaian RLC?", "id": "Rangkaian Resistor, Induktor, Dan Kapasitor." },
    { "en": "Rangkaian RLC Dapat Berosilasi?", "id": "Ya, Jika Redamannya Kurang (Underdamped)." },
    { "en": "Induktor Berperan Sebagai Apa Dalam Osilasi?", "id": "Seperti Massa Dalam Sistem Pegas." },
    { "en": "Kapasitor Berperan Sebagai Apa?", "id": "Seperti Pegas." },
    { "en": "Resistor Berperan Sebagai Apa?", "id": "Sebagai Peredam (Gesekan)." },
    { "en": "Apa Itu 'Back EMF'?", "id": "Nama Lain Untuk GGL Induksi Diri." },
    { "en": "Mengapa Disebut 'Back'?", "id": "Karena Arahnya Melawan Arus Penyebabnya." },
    { "en": "Apa Itu 'Magnetic Damping'?", "id": "Peredaman Gerak Akibat Induksi Elektromagnetik." },
    { "en": "Contoh 'Magnetic Damping'?", "id": "Peredaman Pada Neraca Analitik." },
    { "en": "Bagaimana Cara Kerja Kartu RFID?", "id": "Menggunakan Induksi Untuk Daya Dan Komunikasi." },
    { "en": "Apakah Tag RFID Pasif Punya Baterai?", "id": "Tidak, Mendapat Daya Dari Pembaca." },
    { "en": "Apa Itu 'Near Field Communication' (NFC)?", "id": "Bentuk Komunikasi Jarak Sangat Dekat." },
    { "en": "NFC Berbasis Teknologi Apa?", "id": "Berbasis RFID Dan Induksi." },
    { "en": "Apa Itu 'Magnetic Core Memory'?", "id": "Bentuk Awal Memori Komputer." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Menggunakan Cincin Ferit Kecil Untuk Menyimpan Bit." },
    { "en": "Apa Itu 'Head' Perekam Kaset?", "id": "Elektromagnet Kecil Untuk Menulis Dan Membaca." },
    { "en": "Bagaimana Proses Merekam?", "id": "Mengubah Sinyal Audio Menjadi Pola Magnetik." },
    { "en": "Bagaimana Proses Memutar?", "id": "Pola Magnetik Menginduksi Arus Di 'Head'." },
    { "en": "Apa Itu Degaussing?", "id": "Proses Menghilangkan Magnetisme Yang Tidak Diinginkan." },
    { "en": "Bagaimana Cara Melakukannya?", "id": "Menggunakan Medan Magnet AC Yang Melemah." },
    { "en": "Apa Itu Pelindung Magnetik (Magnetic Shielding)?", "id": "Melindungi Area Dari Medan Magnet." },
    { "en": "Bahan Apa Yang Digunakan?", "id": "Bahan Permeabilitas Tinggi (Mu-metal)." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Membelokkan Garis Gaya Magnet Di Sekitarnya." },
    { "en": "Apa Itu Akselerator Partikel?", "id": "Alat Untuk Mempercepat Partikel Bermuatan." },
    { "en": "Bagaimana Magnet Digunakan Di Sana?", "id": "Untuk Membengkokkan Dan Memfokuskan Berkas Partikel." },
    { "en": "Apa Itu Magnetoresistansi?", "id": "Perubahan Resistansi Bahan Akibat Medan Magnet." },
    { "en": "Di Mana Efek Ini Digunakan?", "id": "Dalam 'Head' Pembaca Hard Drive Modern." },
    { "en": "Efeknya Disebut Apa?", "id": "Giant Magnetoresistance (GMR)." },
    { "en": "Penemuan GMR Mendapat Penghargaan Apa?", "id": "Hadiah Nobel Fisika." },
    { "en": "Apa Itu Relai Solid State (SSR)?", "id": "Relai Tanpa Bagian Bergerak." },
    { "en": "Bagaimana SSR Mengisolasi?", "id": "Menggunakan Optocoupler." },
    { "en": "Apa Itu Magnet Hidrodinamika (MHD)?", "id": "Studi Tentang Fluida Konduktif Dan Medan Magnet." },
    { "en": "Aplikasi Potensial MHD?", "id": "Pembangkit Listrik Dan Sistem Propulsi." },
    { "en": "Apa Itu 'Magnetic Stirrer'?", "id": "Alat Laboratorium Untuk Mengaduk Cairan." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Magnet Berputar Menggerakkan Batang Magnet Di Dalam Wadah." },
    { "en": "Apa Itu Efek Aharonov-Bohm?", "id": "Efek Kuantum Medan Magnet Pada Partikel." },
    { "en": "Apa Implikasinya?", "id": "Partikel 'Merasakan' Potensial Magnetik, Bukan Medan." },
    { "en": "Apakah Monopol Magnetik Ada?", "id": "Secara Teoretis Mungkin, Tapi Belum Terbukti." },
    { "en": "Apa Itu Monopol Magnetik?", "id": "Kutub Utara Atau Selatan Yang Terisolasi." },
    { "en": "Setiap Magnet Yang Kita Tahu Adalah?", "id": "Selalu Sebuah Dipol (Memiliki Dua Kutub)." },
    { "en": "Jika Magnet Dipotong, Hasilnya?", "id": "Dua Magnet Kecil, Masing-masing Punya Dua Kutub." },
    { "en": "Hukum Gauss Untuk Magnetisme Menyatakan Apa?", "id": "Tidak Ada Monopol Magnetik." },
    { "en": "Ini Juga Salah Satu Persamaan Maxwell?", "id": "Ya, Benar." },
    { "en": "Apa Itu 'Magnetic Field Lines'?", "id": "Garis Gaya Magnetik." },
    { "en": "Kerapatan Garis Menunjukkan Apa?", "id": "Kekuatan Medan Magnet." },
    { "en": "Apa Itu Torsi Pada Loop Arus?", "id": "Gaya Putar Yang Dialami Loop Di Medan Magnet." },
    { "en": "Prinsip Kerja Motor Listrik Berbasis Apa?", "id": "Torsi Pada Loop Arus." },
    { "en": "Torsi Maksimum Terjadi Saat Loop Bagaimana?", "id": "Saat Bidang Loop Sejajar Medan Magnet." },
    { "en": "Torsi Nol Terjadi Saat Loop Bagaimana?", "id": "Saat Bidang Loop Tegak Lurus Medan." },
    { "en": "Apa Itu Momen Dipol Magnetik?", "id": "Ukuran Kekuatan Dan Orientasi Magnet." },
    { "en": "Apa Itu Induktor?", "id": "Komponen Pasif Yang Menyimpan Energi Magnetik." },
    { "en": "Apa Sifat Utama Induktor?", "id": "Melawan Perubahan Arus Listrik." },
    { "en": "Bagaimana Hubungan Tegangan Dan Arus Di Induktor?", "id": "V = L * (dI/dt)." },
    { "en": "dI/dt Mewakili Apa?", "id": "Laju Perubahan Arus Terhadap Waktu." },
    { "en": "Jika Arus Konstan (DC), Tegangan Induktor Berapa?", "id": "Nol Volt." },
    { "en": "Jadi, Di Rangkaian DC, Induktor Bertindak Seperti Apa?", "id": "Seperti Hubung Singkat (Kawat)." },
    { "en": "Jika Arus Berubah Sangat Cepat, Tegangan Induktor Bagaimana?", "id": "Sangat Tinggi." },
    { "en": "Apa Itu Reaktansi Induktif (XL)?", "id": "Hambatan Induktor Terhadap Arus AC." },
    { "en": "Rumus Reaktansi Induktif?", "id": "XL = 2 * π * f * L." },
    { "en": "f Mewakili Apa?", "id": "Frekuensi Arus AC." },
    { "en": "Pada Frekuensi Tinggi, Reaktansi Induktif Bagaimana?", "id": "Sangat Tinggi." },
    { "en": "Pada Frekuensi Rendah (DC), Reaktansi Induktif Bagaimana?", "id": "Nol." },
    { "en": "Induktor Melewatkan DC Tapi Menghalangi AC?", "id": "Ya, Terutama AC Frekuensi Tinggi." },
    { "en": "Sifat Ini Digunakan Dalam Aplikasi Apa?", "id": "Sebagai Filter Lolos-Rendah (Low-pass Filter)." },
    { "en": "Apa Itu 'Choke'?", "id": "Induktor Yang Digunakan Untuk Memblokir AC." },
    { "en": "Dua Induktor Seri, Induktansinya Bagaimana?", "id": "Dijumlahkan (L_total = L1 + L2)." },
    { "en": "Dua Induktor Paralel, Induktansinya Bagaimana?", "id": "Dijumlahkan Secara Invers (Seperti Resistor)." },
    { "en": "Apa Itu Faktor Kualitas (Q) Induktor?", "id": "Ukuran Efisiensi Sebuah Induktor." },
    { "en": "Faktor Q Adalah Rasio Apa?", "id": "Rasio Reaktansi Terhadap Resistansi Internal." },
    { "en": "Induktor Ideal Memiliki Q Berapa?", "id": "Tak Terhingga (Resistansi Nol)." },
    { "en": "Induktor Praktis Selalu Memiliki Apa?", "id": "Resistansi Kumparan (Resistansi Seri)." },
    { "en": "Apa Itu 'Self-Resonant Frequency' (SRF)?", "id": "Frekuensi Di Mana Induktor Beresonansi Sendiri." },
    { "en": "Penyebab SRF?", "id": "Kapasitansi Parasitik Antar Lilitan." },
    { "en": "Di Atas SRF, Induktor Bertindak Seperti Apa?", "id": "Seperti Kapasitor." },
    { "en": "Apa Itu Inti Ferit?", "id": "Bahan Keramik Magnetik." },
    { "en": "Kapan Inti Ferit Digunakan?", "id": "Untuk Induktor Frekuensi Tinggi." },
    { "en": "Keuntungan Ferit Dibanding Besi?", "id": "Kehilangan Arus Eddy Jauh Lebih Rendah." },
    { "en": "Apa Itu 'Saturation' (Kejenuhan) Inti?", "id": "Kondisi Di Mana Inti Tidak Bisa Dimagnetisasi Lagi." },
    { "en": "Apa Dampak Kejenuhan?", "id": "Nilai Induktansi Menurun Drastis." },
    { "en": "Penyebab Kejenuhan?", "id": "Arus DC Yang Terlalu Besar." },
    { "en": "Bagaimana Cara Mencegah Kejenuhan?", "id": "Gunakan Inti Lebih Besar Atau Celah Udara." },
    { "en": "Apa Itu Celah Udara (Air Gap)?", "id": "Celah Kecil Dalam Jalur Magnetik Inti." },
    { "en": "Fungsi Celah Udara?", "id": "Meningkatkan Kemampuan Penyimpanan Energi." },
    { "en": "Apa Itu 'Skin Effect'?", "id": "Kecenderungan Arus AC Mengalir Di Permukaan." },
    { "en": "'Skin Effect' Meningkatkan Apa?", "id": "Resistansi Efektif Kawat Pada Frekuensi Tinggi." },
    { "en": "Apa Itu 'Proximity Effect'?", "id": "Distribusi Arus Yang Tidak Merata Akibat Kawat Berdekatan." },
    { "en": "Apa Itu Kawat Litz?", "id": "Kawat Terdiri Dari Banyak Untaian Terisolasi." },
    { "en": "Tujuan Kawat Litz?", "id": "Mengurangi 'Skin Effect' Dan 'Proximity Effect'." },
    { "en": "Apa Itu Koil Tesla?", "id": "Transformator Resonansi Untuk Menghasilkan Tegangan Sangat Tinggi." },
    { "en": "Apa Fenomena Yang Dihasilkan Koil Tesla?", "id": "Percikan Listrik Panjang Di Udara." },
    { "en": "Apa Itu 'Ballast' Lampu Neon?", "id": "Sebuah Induktor." },
    { "en": "Fungsi Ballast?", "id": "Membatasi Arus Dan Memberi Tegangan Awal." },
    { "en": "Apa Itu 'Magnetic Pickup'?", "id": "Sensor Berbasis Induksi (Contoh: Sensor ABS)." },
    { "en": "Apa Itu Magnetometer Fluksgate?", "id": "Sensor Sangat Sensitif Untuk Mengukur Medan Magnet." },
    { "en": "Bagaimana Induksi Memainkan Peran Dalam Aurora?", "id": "Perubahan Medan Magnet Menginduksi Arus Di Atmosfer." },
    { "en": "Apa Itu Badai Geomagnetik?", "id": "Gangguan Besar Pada Medan Magnet Bumi." },
    { "en": "Dampaknya?", "id": "Menginduksi Arus Berbahaya Di Jaringan Listrik." },
    { "en": "Peristiwa Carrington 1859 Menyebabkan Apa?", "id": "Kegagalan Sistem Telegraf Di Seluruh Dunia." },
    { "en": "Apakah Mungkin Membuat GGL Tanpa Menggerakkan Apapun?", "id": "Ya, Dengan Mengubah Kekuatan Medan Magnet." },
    { "en": "Apakah Hukum Faraday Hanya Tentang Gerakan?", "id": "Tidak, Tentang Perubahan Fluks Secara Umum." },
    { "en": "Apa Itu Betatron?", "id": "Akselerator Partikel Berbasis Induksi." },
    { "en": "Bagaimana Betatron Bekerja?", "id": "Perubahan Medan Magnet Menginduksi Medan Listrik." },
    { "en": "Apa Itu 'Magnetic Field Therapy'?", "id": "Metode Pengobatan Alternatif Yang Belum Terbukti." },
    { "en": "Apa Itu Transcranial Magnetic Stimulation (TMS)?", "id": "Merangsang Otak Menggunakan Medan Magnet Berdenyut." },
    { "en": "Aplikasi TMS?", "id": "Pengobatan Depresi Dan Penelitian Saraf." },
    { "en": "Apa Itu 'Eddy Current Brake'?", "id": "Rem Magnetik Yang Digunakan Di Kereta Cepat." },
    { "en": "Apa Itu 'Eddy Current Separator'?", "id": "Memisahkan Logam Non-Besi Dari Sampah." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Medan Magnet Berputar Menginduksi Arus Eddy." },
    { "en": "Arus Eddy Menciptakan Medan Yang Bagaimana?", "id": "Medan Yang Ditolak, Melemparkan Logam." },
    { "en": "Apa Itu 'Linear Motor'?", "id": "Motor Yang Menghasilkan Gerak Lurus." },
    { "en": "Prinsip Kerjanya?", "id": "Seperti Motor Rotasi Yang Dibuka Gulungannya." },
    { "en": "Digunakan Di Mana?", "id": "Kereta Maglev Dan 'Roller Coaster'." },
    { "en": "Apa Itu 'Railgun'?", "id": "Peluncur Proyektil Elektromagnetik." },
    { "en": "Prinsip Kerjanya?", "id": "Gaya Lorentz Pada Proyektil Konduktif." },
    { "en": "Apa Itu 'Homopolar Generator'?", "id": "Generator DC Sederhana (Cakram Faraday)." },
    { "en": "Karakteristiknya?", "id": "Menghasilkan Tegangan Rendah Tapi Arus Sangat Tinggi." },
    { "en": "Apa Itu 'Homopolar Motor'?", "id": "Motor DC Paling Sederhana." },
    { "en": "Terdiri Dari Apa?", "id": "Baterai, Magnet, Dan Sekrup." },
    { "en": "Apa Itu Magnet Permanen?", "id": "Benda Yang Menghasilkan Medan Magnetnya Sendiri." },
    { "en": "Apa Itu Elektromagnet?", "id": "Membutuhkan Arus Listrik Untuk Menjadi Magnet." },
    { "en": "Apa Keuntungan Elektromagnet?", "id": "Bisa Dihidupkan, Dimatikan, Dan Diatur Kekuatannya." },
    { "en": "Jika Arus AC Melewati Kawat, Apa Yang Terjadi?", "id": "Menghasilkan Medan Magnet Yang Berubah-ubah." },
    { "en": "Medan Magnet Berubah Ini Bisa Menginduksi Apa?", "id": "Arus Di Kawat Lain (Crosstalk)." },
    { "en": "Apa Itu Kabel Pasangan Berpilin (Twisted Pair)?", "id": "Dua Kawat Dipilin Bersama." },
    { "en": "Mengapa Kawat Dipilin?", "id": "Untuk Mengurangi Interferensi Elektromagnetik." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Gangguan Menginduksi Tegangan Sama Tapi Berlawanan." },
    { "en": "Sehingga Gangguan Saling Menghilangkan?", "id": "Ya, Benar." },
    { "en": "Apa Itu Sinyal Diferensial?", "id": "Mengirim Informasi Menggunakan Perbedaan Tegangan." },
    { "en": "Di Mana Ini Digunakan?", "id": "Ethernet, USB, HDMI." },
    { "en": "Apa Itu 'Common-mode Noise'?", "id": "Derau Yang Muncul Sama Di Kedua Kawat." },
    { "en": "Penerima Diferensial Menolak Derau Ini?", "id": "Ya, Sangat Efektif." },
    { "en": "Apa Itu 'Common-mode Choke'?", "id": "Filter Untuk Menekan 'Common-mode Noise'." },
    { "en": "Terdiri Dari Apa?", "id": "Dua Lilitan Pada Satu Inti Ferit." },
    { "en": "Apa Itu Permitivitas Listrik?", "id": "Ukuran Bagaimana Medan Listrik Mempengaruhi Dielektrik." },
    { "en": "Apa Itu Permeabilitas Magnetik?", "id": "Ukuran Bagaimana Medan Magnet Mempengaruhi Bahan." },
    { "en": "Keduanya Menentukan Apa?", "id": "Kecepatan Cahaya Dalam Bahan Tersebut." },
    { "en": "Apa Itu Vektor Poynting?", "id": "Menunjukkan Arah Dan Besaran Aliran Energi Elektromagnetik." },
    { "en": "Energi Dalam Gelombang Elektromagnetik Dibawa Oleh Siapa?", "id": "Oleh Medan Listrik Dan Magnet." },
    { "en": "Apa Itu Transformator Ideal?", "id": "Transformator Tanpa Kehilangan Energi Sama Sekali." },
    { "en": "Efisiensinya Berapa?", "id": "Seratus Persen (100%)." },
    { "en": "Daya Primer Sama Dengan Daya Apa?", "id": "Daya Sekunder." },
    { "en": "Rumusnya?", "id": "Vp * Ip = Vs * Is." },
    { "en": "Apa Saja Kehilangan Pada Trafo Nyata?", "id": "Kehilangan Tembaga, Kehilangan Inti." },
    { "en": "Apa Itu Kehilangan Tembaga?", "id": "Panas Akibat Resistansi Lilitan (I²R)." },
    { "en": "Bagaimana Menguranginya?", "id": "Gunakan Kawat Tembaga Yang Lebih Tebal." },
    { "en": "Apa Itu Kehilangan Inti?", "id": "Kehilangan Akibat Arus Eddy Dan Histeresis." },
    { "en": "Bagaimana Menguranginya?", "id": "Gunakan Inti Berlaminasi Dari Bahan Khusus." },
    { "en": "Apa Itu Trafo Arus?", "id": "Trafo Untuk Mengukur Arus AC Besar." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Mengubah Arus Besar Menjadi Arus Kecil." },
    { "en": "Apa Itu Trafo Tegangan?", "id": "Trafo Untuk Mengukur Tegangan AC Tinggi." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Mengubah Tegangan Tinggi Menjadi Tegangan Rendah." },
    { "en": "Di Mana Keduanya Digunakan?", "id": "Dalam Sistem Pengukuran Dan Proteksi Jaringan." },
    { "en": "Apa Itu Autotransformator?", "id": "Trafo Yang Hanya Memiliki Satu Lilitan." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Menggunakan Sadapan (Tap) Pada Lilitan." },
    { "en": "Keuntungan Autotrafo?", "id": "Lebih Kecil Dan Murah Untuk Rasio Dekat." },
    { "en": "Kerugian Autotrafo?", "id": "Tidak Ada Isolasi Listrik Antara Primer Dan Sekunder." },
    { "en": "Apa Itu Variac?", "id": "Autotransformator Dengan Sadapan Yang Bisa Digeser." },
    { "en": "Fungsi Variac?", "id": "Untuk Mengatur Tegangan AC Secara Kontinu." },
    { "en": "Apa Itu Trafo Tiga Fasa?", "id": "Trafo Untuk Sistem Tenaga Tiga Fasa." },
    { "en": "Konfigurasi Lilitannya?", "id": "Bintang (Wye) Atau Delta." },
    { "en": "Apa Itu Sistem Tenaga Listrik?", "id": "Jaringan Pembangkitan, Transmisi, Dan Distribusi." },
    { "en": "Mengapa Tegangan Dinaikkan Untuk Transmisi?", "id": "Untuk Mengurangi Kehilangan Daya (I²R)." },
    { "en": "Tegangan Transmisi Sangat Tinggi?", "id": "Ya, Bisa Ratusan Ribu Volt." },
    { "en": "Di Gardu Induk, Tegangan diapakan?", "id": "Diturunkan Secara Bertahap Untuk Distribusi." },
    { "en": "Semua Ini Mengandalkan Komponen Apa?", "id": "Transformator." },
    { "en": "Apa Itu Osilasi?", "id": "Gerakan Atau Perubahan Periodik." },
    { "en": "Apa Itu Rangkaian Osilator LC?", "id": "Rangkaian Induktor Dan Kapasitor." },
    { "en": "Bagaimana Osilasi Dimulai?", "id": "Dengan Memberi Muatan Awal Pada Kapasitor." },
    { "en": "Apa Yang Terjadi Selanjutnya?", "id": "Energi Berpindah Bolak-balik Antara L Dan C." },
    { "en": "Frekuensi Osilasi Resonansi Dirumuskan Bagaimana?", "id": "f = 1 / (2π * √LC)." },
    { "en": "Pada Osilator LC Nyata, Osilasi Berhenti?", "id": "Ya, Karena Energi Hilang Di Resistansi." },
    { "en": "Fenomena Ini Disebut Osilasi Apa?", "id": "Osilasi Teredam." },
    { "en": "Bagaimana Agar Osilasi Terus Berlangsung?", "id": "Perlu Menambahkan Energi Kembali Ke Rangkaian." },
    { "en": "Rangkaian Apa Yang Melakukan Ini?", "id": "Rangkaian Penguat Dengan Umpan Balik." },
    { "en": "Ini Adalah Prinsip Dasar Dari Apa?", "id": "Osilator Elektronik." },
    { "en": "Di Mana Osilator Digunakan?", "id": "Jam Tangan, Radio, Komputer." },
    { "en": "Apa Itu Penala Radio?", "id": "Rangkaian Resonansi LC Variabel." },
    { "en": "Bagaimana Cara Memilih Stasiun?", "id": "Mengubah Kapasitansi Untuk Menyesuaikan Frekuensi Resonansi." },
    { "en": "Apa Itu 'Magnetic Damping'?", "id": "Efek Pengereman Akibat Arus Eddy." },
    { "en": "Contoh Aplikasinya?", "id": "Pada Jarum Penunjuk Alat Ukur Analog." },
    { "en": "Tujuannya?", "id": "Agar Jarum Cepat Berhenti Tanpa Berayun." },
    { "en": "Apa Itu Dinamo Sepeda?", "id": "Generator Kecil Untuk Menyalakan Lampu." },
    { "en": "Energi Apa Yang Diubah?", "id": "Energi Gerak Roda Menjadi Energi Listrik." },
    { "en": "Apakah Medan Listrik Bisa Menginduksi Medan Magnet?", "id": "Ya, Medan Listrik Yang Berubah." },
    { "en": "Ini Adalah Kontribusi Siapa?", "id": "James Clerk Maxwell." },
    { "en": "Ini Melengkapi Hukum Apa?", "id": "Hukum Ampere." },
    { "en": "Hukum Ampere-Maxwell Menunjukkan Simetri Apa?", "id": "Simetri Antara Medan Listrik Dan Magnet." },
    { "en": "Apa Itu Arus Perpindahan (Displacement Current)?", "id": "Istilah Untuk Efek Medan Listrik Berubah." },
    { "en": "Apakah Ini Arus Nyata?", "id": "Bukan Aliran Muatan, Tapi Menghasilkan Efek Magnetik." },
    { "en": "Di Mana Arus Perpindahan Ada?", "id": "Di Antara Pelat Kapasitor Saat Mengisi." },
    { "en": "Apa Itu Gelombang Elektromagnetik?", "id": "Getaran Medan Listrik Dan Magnet." },
    { "en": "Arah Getar Keduanya Bagaimana?", "id": "Saling Tegak Lurus." },
    { "en": "Arah Rambat Gelombang Bagaimana?", "id": "Tegak Lurus Terhadap Kedua Medan." },
    { "en": "Apakah Gelombang Elektromagnetik Butuh Medium?", "id": "Tidak, Bisa Merambat Dalam Vakum." },
    { "en": "Contoh Gelombang Elektromagnetik?", "id": "Cahaya, Gelombang Radio, Sinar-X, Mikrogelombang." },
    { "en": "Apa Yang Membedakan Mereka?", "id": "Frekuensi Dan Panjang Gelombangnya." },
    { "en": "Bagaimana Hubungan Frekuensi Dan Panjang Gelombang?", "id": "c = f * λ." },
    { "en": "c Adalah Apa?", "id": "Kecepatan Cahaya." },
    { "en": "Frekuensi Tinggi Berarti Panjang Gelombang Bagaimana?", "id": "Panjang Gelombang Pendek." },
    { "en": "Antena Bekerja Dengan Prinsip Apa?", "id": "Mengubah Arus Listrik Menjadi Gelombang Elektromagnetik." },
    { "en": "Atau Sebaliknya?", "id": "Ya, Mengubah Gelombang Menjadi Arus Listrik." },
    { "en": "Panjang Antena Optimal Terkait Apa?", "id": "Terkait Dengan Panjang Gelombang Sinyal." },
    { "en": "Ukuran Umumnya?", "id": "Setengah Atau Seperempat Panjang Gelombang." },
    { "en": "Apa Itu Elektrolisis?", "id": "Penguraian Senyawa Kimia Dengan Listrik." },
    { "en": "Apa Itu Efek Termoelektrik?", "id": "Menghasilkan Tegangan Dari Perbedaan Suhu." },
    { "en": "Ini Adalah Prinsip Kerja Sensor Apa?", "id": "Termokopel." },
    { "en": "Apakah Ini Termasuk Induksi Elektromagnetik?", "id": "Tidak, Ini Adalah Fenomena Yang Berbeda." },
    { "en": "Apa Itu Efek Piezoelektrik?", "id": "Menghasilkan Tegangan Dari Tekanan Mekanis." },
    { "en": "Di Mana Ini Digunakan?", "id": "Pemantik Api, Mikrofon Kristal, Buzzer." },
    { "en": "Bagaimana Buzzer Piezo Bekerja?", "id": "Tegangan AC Membuat Kristal Bergetar." },
    { "en": "Apa Itu 'Magnetic Recording'?", "id": "Perekaman Data Pada Media Magnetik." },
    { "en": "Contoh Media?", "id": "Pita Kaset, Hard Disk, Strip Kartu." },
    { "en": "Apa Itu Koersivitas?", "id": "Ukuran Ketahanan Bahan Magnetik Terhadap Demagnetisasi." },
    { "en": "Media Perekam Butuh Koersivitas Bagaimana?", "id": "Koersivitas Tinggi Agar Data Tidak Mudah Hilang." },
    { "en": "Bagaimana Cara Menghapus Pita Kaset?", "id": "Menggunakan Medan Magnet Kuat (Bulk Eraser)." },
    { "en": "Apa Itu MRI?", "id": "Magnetic Resonance Imaging." },
    { "en": "MRI Menggunakan Medan Magnet Bagaimana?", "id": "Sangat Kuat Dan Seragam." },
    { "en": "Apa Yang Diukur MRI?", "id": "Sinyal Radio Dari Proton Dalam Tubuh." },
    { "en": "Medan Magnet Berubah Cepat Digunakan Untuk Apa?", "id": "Untuk Membuat 'Irisan' Gambar." },
    { "en": "Medan Magnet Ini Menginduksi Arus?", "id": "Ya, Dan Menghasilkan Suara Dengungan Keras." },
    { "en": "Mengapa Benda Logam Dilarang Dekat MRI?", "id": "Bisa Tertarik Dengan Gaya Sangat Kuat." },
    { "en": "Apa Itu Generator MHD?", "id": "Menghasilkan Listrik Dari Gas Panas Konduktif." },
    { "en": "Bagaimana Caranya?", "id": "Gas Dilewatkan Melalui Medan Magnet Kuat." },
    { "en": "Apa Itu 'Magnetic Shielding'?", "id": "Melindungi Peralatan Dari Medan Magnet." },
    { "en": "Bahan Apa Yang Digunakan?", "id": "Bahan Dengan Permeabilitas Sangat Tinggi." },
    { "en": "Contohnya?", "id": "Mu-metal." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Menyediakan Jalur Mudah Untuk Garis Gaya Magnet." },
    { "en": "Jadi Medan Dibelokkan, Bukan Diblokir?", "id": "Ya, Benar." },
    { "en": "Apa Itu Magnetosfer?", "id": "Wilayah Di Sekitar Bumi Yang Dipengaruhi Medannya." },
    { "en": "Apa Itu Sabuk Van Allen?", "id": "Zona Partikel Bermuatan Yang Terperangkap." },
    { "en": "Di Mana Lokasinya?", "id": "Di Dalam Magnetosfer." },
    { "en": "Apa Itu Arus Searah (DC)?", "id": "Arus Yang Mengalir Dalam Satu Arah." },
    { "en": "Apa Itu Arus Bolak-balik (AC)?", "id": "Arus Yang Arahnya Berubah Secara Periodik." },
    { "en": "Generator Menghasilkan Arus Apa?", "id": "Secara Alami Menghasilkan Arus AC." },
    { "en": "Komponen Apa Yang Mengubahnya Menjadi DC?", "id": "Komutator." },
    { "en": "Sistem Kelistrikan Rumah Menggunakan AC Atau DC?", "id": "Menggunakan Arus AC." },
    { "en": "Mengapa AC Dipilih Untuk Transmisi?", "id": "Mudah Diubah Tegangannya Dengan Trafo." },
    { "en": "Siapa Pendukung Utama Sistem AC?", "id": "Nikola Tesla." },
    { "en": "Siapa Pendukung Utama Sistem DC?", "id": "Thomas Edison." },
    { "en": "Konflik Ini Dikenal Sebagai Apa?", "id": "Perang Arus (War of Currents)." },
    { "en": "Apa Itu Frekuensi Jaringan Listrik?", "id": "Jumlah Siklus AC Per Detik." },
    { "en": "Berapa Frekuensi Di Indonesia Dan Eropa?", "id": "Lima Puluh Hertz (50 Hz)." },
    { "en": "Berapa Frekuensi Di Amerika Utara?", "id": "Enam Puluh Hertz (60 Hz)." },
    { "en": "Apa Itu Nilai Puncak (Peak Value)?", "id": "Amplitudo Maksimum Gelombang AC." },
    { "en": "Apa Itu Nilai RMS (Root Mean Square)?", "id": "Nilai Efektif Dari Gelombang AC." },
    { "en": "Nilai RMS Setara Dengan Nilai DC Apa?", "id": "Yang Menghasilkan Efek Pemanasan Sama." },
    { "en": "Tegangan 220V Di Rumah Adalah Nilai Apa?", "id": "Nilai RMS." },
    { "en": "Berapa Nilai Puncak Tegangan 220V RMS?", "id": "Sekitar 311 Volt." },
    { "en": "Hubungannya?", "id": "V_puncak = V_rms * √2." },
    { "en": "Apa Itu Penyearah (Rectifier)?", "id": "Rangkaian Untuk Mengubah AC Menjadi DC." },
    { "en": "Komponen Utama Penyearah?", "id": "Dioda." },
    { "en": "Apa Itu Penyearah Setengah Gelombang?", "id": "Hanya Melewatkan Setengah Siklus AC." },
    { "en": "Apa Itu Penyearah Gelombang Penuh?", "id": "Membalik Setengah Siklus Negatif Menjadi Positif." },
    { "en": "Output DC Masih Berdenyut?", "id": "Ya, Perlu Difilter." },
    { "en": "Komponen Apa Untuk Memfilter?", "id": "Kapasitor." },
    { "en": "Apa Fungsi Kapasitor Filter?", "id": "Menyimpan Muatan Dan Meratakan Tegangan." },
    { "en": "Apa Itu 'Ripple'?", "id": "Sisa Variasi AC Pada Tegangan DC." },
    { "en": "Kapasitor Lebih Besar, 'Ripple' Bagaimana?", "id": "Semakin Kecil." },
    { "en": "Apa Itu Inverter?", "id": "Rangkaian Pengubah DC Menjadi AC." },
    { "en": "Di Mana Inverter Digunakan?", "id": "UPS, Catu Daya Laptop, Panel Surya." },
    { "en": "Apa Itu Osilator?", "id": "Rangkaian Penghasil Sinyal AC Periodik." },
    { "en": "Bagaimana Induksi Terkait Dengan Petir?", "id": "Sambaran Petir Menciptakan Pulsa Elektromagnetik (EMP)." },
    { "en": "Apa Dampak EMP?", "id": "Menginduksi Tegangan Tinggi Yang Merusak Elektronik." },
    { "en": "Apa Itu Sangkar Faraday?", "id": "Perisai Konduktif Untuk Memblokir Medan Elektromagnetik." },
    { "en": "Mobil Adalah Sangkar Faraday Yang Baik?", "id": "Ya, Relatif Aman Dari Petir." },
    { "en": "Apa Itu 'Lenz's Law Cannon'?", "id": "Demonstrasi Hukum Lenz Menggunakan Cincin Aluminium." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Perubahan Fluks Cepat Menginduksi Arus Di Cincin." },
    { "en": "Arus Ini Menciptakan Medan Yang Bagaimana?", "id": "Medan Yang Menolak, Melontarkan Cincin." },
    { "en": "Apa Itu 'Jumping Ring' Experiment?", "id": "Nama Lain Untuk Demonstrasi Tersebut." },
    { "en": "Apa Itu Magnetisme?", "id": "Fenomena Yang Dihasilkan Oleh Muatan Bergerak." },
    { "en": "Setiap Elektron Berputar Adalah Magnet Kecil?", "id": "Ya, Memiliki Momen Dipol Magnetik." },
    { "en": "Mengapa Tidak Semua Benda Magnetis?", "id": "Karena Orientasi Momen Magnetnya Acak." },
    { "en": "Apa Yang Terjadi Pada Bahan Feromagnetik?", "id": "Momen Magnetnya Mudah Untuk Disearahkan." },
    { "en": "Apa Itu Reluktansi Magnetik?", "id": "Hambatan Terhadap Pembentukan Fluks Magnetik." },
    { "en": "Analogi Reluktansi Dalam Sirkuit Listrik?", "id": "Resistansi Atau Hambatan." },
    { "en": "Analogi Fluks Magnetik?", "id": "Arus Listrik." },
    { "en": "Analogi GGM (Gaya Gerak Magnetik)?", "id": "GGL (Gaya Gerak Listrik) Atau Tegangan." },
    { "en": "Sirkuit Ini Disebut Sirkuit Apa?", "id": "Sirkuit Magnetik." },
    { "en": "Analisis Sirkuit Magnetik Mirip Hukum Apa?", "id": "Mirip Dengan Hukum Ohm." },
    { "en": "Hukum Ini Disebut Hukum Hopkinson?", "id": "Ya, Benar." },
    { "en": "Apa Itu 'Eddy Current Testing'?", "id": "Metode Uji Non-destruktif." },
    { "en": "Untuk Apa Ini Digunakan?", "id": "Mendeteksi Retak Atau Cacat Pada Logam." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Retak Mengganggu Pola Aliran Arus Eddy." },
    { "en": "Apa Itu 'Induction Heating'?", "id": "Proses Pemanasan Logam Menggunakan Induksi." },
    { "en": "Di Mana 'Induction Heating' Digunakan?", "id": "Peleburan Logam, Pengerasan Permukaan." },
    { "en": "Apa Keuntungannya?", "id": "Pemanasan Cepat, Terlokalisasi, Dan Bersih." },
    { "en": "Apa Itu 'Induction Sealing'?", "id": "Menyegel Tutup Botol Menggunakan Induksi." },
    { "en": "Bagaimana Caranya?", "id": "Memanaskan Lapisan Foil Aluminium Di Dalam Tutup." },
    { "en": "Apa Itu Giroskop?", "id": "Alat Untuk Mengukur Atau Mempertahankan Orientasi." },
    { "en": "Bagaimana Giroskop Laser Bekerja?", "id": "Menggunakan Interferensi Cahaya Dalam Lintasan Tertutup." },
    { "en": "Efek Apa Yang Mendasarinya?", "id": "Efek Sagnac." },
    { "en": "Apakah Ini Terkait Induksi Elektromagnetik?", "id": "Tidak Secara Langsung, Tapi Terkait Gelombang EM." },
    { "en": "Apa Itu 'Magnetic Bearings'?", "id": "Bantalan (Bearing) Yang Menggunakan Levitasi Magnetik." },
    { "en": "Keuntungannya?", "id": "Tanpa Gesekan, Kecepatan Sangat Tinggi." },
    { "en": "Apa Itu 'Cyclotron'?", "id": "Jenis Awal Akselerator Partikel." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Menggunakan Medan Magnet Dan Listrik Untuk Mempercepat." },
    { "en": "Lintasan Partikel Berbentuk Apa?", "id": "Spiral." },
    { "en": "Apa Itu Sinkrotron?", "id": "Akselerator Partikel Modern Berbentuk Cincin." },
    { "en": "Medan Magnet Di Sinkrotron Bagaimana?", "id": "Ditingkatkan Seiring Energi Partikel." },
    { "en": "Apa Itu Radiasi Sinkrotron?", "id": "Cahaya Sangat Terang Yang Dipancarkan Partikel." },
    { "en": "Di Mana Ini Dimanfaatkan?", "id": "Dalam Penelitian Material Dan Biologi." },
    { "en": "Apa Itu 'Hall Effect Thruster'?", "id": "Jenis Pendorong Pesawat Luar Angkasa." },
    { "en": "Prinsip Kerjanya?", "id": "Menggunakan Medan Listrik Dan Magnet Untuk Mengionisasi Gas." },
    { "en": "Apa Itu Magnetar?", "id": "Bintang Neutron Dengan Medan Magnet Sangat Kuat." },
    { "en": "Seberapa Kuat Medannya?", "id": "Ratusan Triliun Kali Medan Magnet Bumi." },
    { "en": "Apa Itu Rekoneksi Magnetik?", "id": "Proses Di Mana Garis Gaya Magnet Bertata Ulang." },
    { "en": "Di Mana Ini Terjadi?", "id": "Dalam Lidah Api Matahari Dan Aurora." },
    { "en": "Proses Ini Melepaskan Apa?", "id": "Energi Dalam Jumlah Sangat Besar." },
    { "en": "Apa Itu 'Wiedemann-Franz Law'?", "id": "Menghubungkan Konduktivitas Listrik Dan Termal Logam." },
    { "en": "Apa Itu 'Galvanometer'?", "id": "Alat Ukur Sangat Sensitif Untuk Arus Kecil." },
    { "en": "Prinsip Kerjanya?", "id": "Torsi Pada Kumparan Berarus Di Medan Magnet." },
    { "en": "Ampermeter Dan Voltmeter Dibuat Dari Apa?", "id": "Modifikasi Dari Galvanometer Dasar." },
    { "en": "Bagaimana Membuat Ampermeter?", "id": "Pasang Resistor 'Shunt' Paralel." },
    { "en": "Bagaimana Membuat Voltmeter?", "id": "Pasang Resistor 'Multiplier' Seri." },
    { "en": "Apa Itu 'Shunt'?", "id": "Jalur Berhambatan Rendah." },
    { "en": "Tujuan 'Shunt'?", "id": "Membelokkan Sebagian Besar Arus." },
    { "en": "Apa Itu 'Multiplier'?", "id": "Resistor Bernilai Sangat Besar." },
    { "en": "Tujuan 'Multiplier'?", "id": "Membatasi Arus Yang Masuk Ke Meter." },
    { "en": "Apa Itu 'Crosstalk' Dalam Elektronika?", "id": "Interferensi Antara Jalur Sinyal Berdekatan." },
    { "en": "Penyebabnya?", "id": "Kopling Kapasitif Dan Induktif." },
    { "en": "Kopling Induktif Adalah Bentuk Induktansi Apa?", "id": "Induktansi Bersama." },
    { "en": "Apa Itu Medan Vektor?", "id": "Memberi Nilai Vektor Pada Setiap Titik Ruang." },
    { "en": "Medan Listrik Dan Magnet Adalah Medan Apa?", "id": "Medan Vektor." },
    { "en": "Apa Itu Operator Del (∇)?", "id": "Operator Diferensial Vektor." },
    { "en": "Apa Itu Gradien?", "id": "Mengukur Laju Dan Arah Perubahan Skalar." },
    { "en": "Apa Itu Divergensi?", "id": "Mengukur Sumber Atau Sungap Medan Vektor." },
    { "en": "Apa Itu Curl?", "id": "Mengukur Rotasi Atau Sirkulasi Medan Vektor." },
    { "en": "Divergensi Medan Magnet Selalu Berapa?", "id": "Selalu Nol." },
    { "en": "Ini Menyatakan Apa Secara Fisik?", "id": "Tidak Ada Monopol Magnetik." },
    { "en": "Hukum Faraday Dalam Bentuk Diferensial Menggunakan Apa?", "id": "Menggunakan Operator Curl." },
    { "en": "Isinya?", "id": "Curl Medan Listrik Sama Dengan Laju Perubahan Medan Magnet." },
    { "en": "Hukum Ampere-Maxwell Dalam Bentuk Diferensial?", "id": "Curl Medan Magnet Terkait Dengan Arus." },
    { "en": "Dan Terkait Dengan Apa Lagi?", "id": "Laju Perubahan Medan Listrik." },
    { "en": "Apa Itu Potensial Vektor Magnetik (A)?", "id": "Medan Vektor Di Mana Curl-nya Adalah Medan Magnet." },
    { "en": "Apa Itu Potensial Skalar Listrik (V)?", "id": "Energi Potensial Per Satuan Muatan." },
    { "en": "Medan Listrik Adalah Gradien Negatif Dari Apa?", "id": "Potensial Skalar Listrik." },
    { "en": "Apa Itu Transformasi Gauge?", "id": "Kebebasan Dalam Memilih Potensial." },
    { "en": "Apakah Potensial Unik?", "id": "Tidak, Tapi Medan Fisiknya Unik." },
    { "en": "Apa Itu Relativitas Khusus?", "id": "Teori Einstein Tentang Ruang, Waktu, Gerak." },
    { "en": "Bagaimana Relativitas Terkait Elektromagnetisme?", "id": "Medan Magnet Adalah Efek Relativistik Medan Listrik." },
    { "en": "Apa Artinya?", "id": "Listrik Dan Magnet Adalah Dua Sisi Koin Sama." },
    { "en": "Pengamat Bergerak Melihat Medan Berbeda?", "id": "Ya, Medan Listrik Bisa Terlihat Sebagai Medan Magnet." },
    { "en": "Keduanya Adalah Bagian Dari Apa?", "id": "Tensor Medan Elektromagnetik." },
    { "en": "Apa Itu Elektrodinamika Kuantum (QED)?", "id": "Teori Kuantum Tentang Cahaya Dan Materi." },
    { "en": "Dalam QED, Gaya Elektromagnetik Dibawa Oleh Apa?", "id": "Partikel Foton." },
    { "en": "Apa Itu Foton Virtual?", "id": "Partikel Pembawa Gaya Yang Tidak Bisa Diamati." },
    { "en": "QED Adalah Teori Yang Sangat Akurat?", "id": "Ya, Salah Satu Teori Paling Akurat Dalam Fisika." },
    { "en": "Apa Itu Induktansi Kinetik?", "id": "Induktansi Akibat Inersia Pembawa Muatan." },
    { "en": "Di Mana Ini Signifikan?", "id": "Dalam Superkonduktor." },
    { "en": "Apa Itu Efek Josephson?", "id": "Aliran Arus Superkonduktor Melintasi Isolator." },
    { "en": "Apa Itu SQUID?", "id": "Superconducting Quantum Interference Device." },
    { "en": "SQUID Digunakan Untuk Apa?", "id": "Mengukur Medan Magnet Yang Sangat Lemah." },
    { "en": "Aplikasi SQUID?", "id": "Magnetoensefalografi (Pencitraan Otak)." },
    { "en": "Apa Itu 'Flux Pinning'?", "id": "Terperangkapnya Fluks Magnet Dalam Superkonduktor." },
    { "en": "Efeknya?", "id": "Memungkinkan Levitasi Stabil." },
    { "en": "Apa Itu 'Wiedemann-Franz Law'?", "id": "Menghubungkan Konduktivitas Termal Dan Listrik Logam." },
    { "en": "Apa Itu 'Inductive Reactance'?", "id": "Nama Inggris Untuk Reaktansi Induktif." },
    { "en": "Apa Itu 'Capacitive Reactance'?", "id": "Nama Inggris Untuk Reaktansi Kapasitif." },
    { "en": "Apa Itu 'Impedance'?", "id": "Nama Inggris Untuk Impedansi." },
    { "en": "Apa Beda Resistansi Dan Reaktansi?", "id": "Resistansi Mendisipasi Energi, Reaktansi Menyimpannya." },
    { "en": "Energi Disipasi Menjadi Apa?", "id": "Menjadi Panas." },
    { "en": "Apa Itu Daya Nyata (Real Power)?", "id": "Daya Yang Didisipasi." },
    { "en": "Apa Itu Daya Reaktif (Reactive Power)?", "id": "Daya Yang Disimpan Dan Dilepaskan." },
    { "en": "Satuan Daya Nyata?", "id": "Watt." },
    { "en": "Satuan Daya Reaktif?", "id": "VAR (Volt-Ampere Reactive)." },
    { "en": "Dalam Trafo, Inti Besi Menyalurkan Apa?", "id": "Fluks Magnetik Dari Primer Ke Sekunder." },
    { "en": "Apa Itu Kopling Magnetik?", "id": "Ukuran Seberapa Baik Fluks Terhubung." },
    { "en": "Trafo Ideal Punya Kopling Sempurna?", "id": "Ya, Koefisien Koplingnya Satu." },
    { "en": "Apa Itu 'Leakage Flux'?", "id": "Fluks Yang Tidak Terhubung Ke Kumparan Lain." },
    { "en": "Ini Dimodelkan Sebagai Apa?", "id": "Induktansi Bocor (Leakage Inductance)." },
    { "en": "Apa Itu 'Magnetizing Inductance'?", "id": "Induktansi Lilitan Primer." },
    { "en": "Apa Itu 'Induction Motor'?", "id": "Motor AC Yang Paling Umum." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Medan Magnet Berputar Stator Menginduksi Arus." },
    { "en": "Arus Di Mana?", "id": "Di Batang Konduktor Rotor." },
    { "en": "Interaksi Ini Menghasilkan Apa?", "id": "Torsi Yang Memutar Rotor." },
    { "en": "Mengapa Disebut Asinkron?", "id": "Karena Rotor Berputar Sedikit Lebih Lambat." },
    { "en": "Lebih Lambat Dari Apa?", "id": "Dari Kecepatan Medan Magnet Berputar." },
    { "en": "Perbedaan Kecepatan Ini Disebut Apa?", "id": "Slip." },
    { "en": "Slip Penting Untuk Apa?", "id": "Tanpa Slip, Tidak Ada Induksi Dan Torsi." },
    { "en": "Motor Induksi Tiga Fasa Butuh Kapasitor?", "id": "Tidak, Medannya Berputar Secara Alami." },
    { "en": "Motor Induksi Satu Fasa Butuh Kapasitor?", "id": "Ya, Untuk Menciptakan Medan Magnet Berputar." },
    { "en": "Kapasitor Ini Disebut Kapasitor Apa?", "id": "Kapasitor Start Atau Kapasitor Jalan." },
    { "en": "Apa Itu Motor Universal?", "id": "Bisa Bekerja Pada AC Maupun DC." },
    { "en": "Contoh Penggunaannya?", "id": "Bor Listrik, Blender, Penyedot Debu." },
    { "en": "Apa Itu 'Shaded-Pole Motor'?", "id": "Motor AC Satu Fasa Berdaya Sangat Kecil." },
    { "en": "Contoh Penggunaannya?", "id": "Kipas Angin Meja Kecil." },
    { "en": "Apa Itu Motor Sinkron?", "id": "Motor Yang Rotornya Berputar Sinkron." },
    { "en": "Sinkron Dengan Apa?", "id": "Dengan Medan Magnet Berputar Stator." },
    { "en": "Di Mana Motor Sinkron Digunakan?", "id": "Jam Listrik, Aplikasi Kecepatan Konstan." },
    { "en": "Apa Itu Motor Stepper?", "id": "Motor Yang Berputar Dalam Langkah-langkah Diskrit." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Mengaktifkan Lilitan Stator Secara Berurutan." },
    { "en": "Di Mana Ini Digunakan?", "id": "Printer, Robotika, CNC." },
    { "en": "Apa Itu Motor Servo?", "id": "Motor Dengan Sistem Umpan Balik Posisi." },
    { "en": "Tujuannya?", "id": "Untuk Mengontrol Posisi Sudut Secara Akurat." },
    { "en": "Apa Itu 'Magnetic Hysteresis'?", "id": "Ketinggalan Respon Magnetisasi Terhadap Medan." },
    { "en": "Apa Itu Retentivitas?", "id": "Sisa Magnetisme Saat Medan Nol." },
    { "en": "Apa Itu Koersivitas?", "id": "Kuat Medan Balik Untuk Menghilangkan Magnetisme." },
    { "en": "Magnet Keras Punya Koersivitas Bagaimana?", "id": "Sangat Tinggi." },
    { "en": "Magnet Lunak Punya Koersivitas Bagaimana?", "id": "Sangat Rendah." },
    { "en": "Apa Itu Permalloy?", "id": "Paduan Nikel-Besi Dengan Permeabilitas Sangat Tinggi." },
    { "en": "Digunakan Untuk Apa?", "id": "Pelindung Magnetik Dan Inti Trafo." },
    { "en": "Apa Itu Magnet Neodymium?", "id": "Jenis Magnet Permanen Paling Kuat." },
    { "en": "Apa Itu 'Electromagnetic Pulse' (EMP)?", "id": "Ledakan Radiasi Elektromagnetik." },
    { "en": "Sumber EMP?", "id": "Ledakan Nuklir Atau Perangkat Khusus." },
    { "en": "Dampaknya?", "id": "Merusak Infrastruktur Elektronik." },
    { "en": "Apa Itu 'Faraday Cage'?", "id": "Sangkar Faraday, Untuk Melindungi Dari Medan Elektromagnetik." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Mendistribusikan Muatan Di Permukaan Luarnya." },
    { "en": "Ringkasan: Apa Itu Induksi Elektromagnetik?", "id": "Produksi GGL Akibat Perubahan Fluks Magnet." },
    { "en": "Ringkasan: Hukum Utama Induksi?", "id": "Hukum Faraday Dan Hukum Lenz." },
    { "en": "Ringkasan: Hukum Faraday Menentukan Apa?", "id": "Besarnya GGL Induksi." },
    { "en": "Ringkasan: Hukum Lenz Menentukan Apa?", "id": "Arah Arus Induksi." },
    { "en": "Ringkasan: Aplikasi Paling Penting?", "id": "Generator, Motor, Dan Transformator." },
    { "en": "Ringkasan: Apa Itu Induktor?", "id": "Komponen Yang Melawan Perubahan Arus." },
    { "en": "Ringkasan: Apa Itu Transformator?", "id": "Mengubah Tegangan AC Menggunakan Induksi Bersama." },
    { "en": "Ringkasan: Arus Eddy Itu Apa?", "id": "Arus Berputar Dalam Konduktor." },
    { "en": "Ringkasan: Arus Eddy Bisa Bermanfaat?", "id": "Ya, Dalam Rem Magnetik Dan Kompor Induksi." },
    { "en": "Ringkasan: Bagaimana Menguranginya?", "id": "Menggunakan Inti Berlaminasi." },
    { "en": "Apa Itu Tenaga Hidroelektrik?", "id": "Membangkitkan Listrik Dari Energi Air." },
    { "en": "Bagaimana Caranya?", "id": "Air Memutar Turbin Yang Terhubung Ke Generator." },
    { "en": "Apa Itu Tenaga Angin?", "id": "Membangkitkan Listrik Dari Energi Angin." },
    { "en": "Bagaimana Caranya?", "id": "Angin Memutar Baling-baling Yang Memutar Generator." },
    { "en": "Apa Itu Pembangkit Listrik Tenaga Uap?", "id": "Uap Memutar Turbin Untuk Menggerakkan Generator." },
    { "en": "Sumber Panas Uapnya?", "id": "Batu Bara, Gas Alam, Atau Tenaga Nuklir." },
    { "en": "Semua Pembangkit Ini Berbasis Prinsip Apa?", "id": "Induksi Elektromagnetik." },
    { "en": "Apa Itu 'Regenerative Braking'?", "id": "Sistem Pengereman Yang Mengubah Energi Kinetik." },
    { "en": "Diubah Menjadi Apa?", "id": "Menjadi Energi Listrik." },
    { "en": "Bagaimana Caranya?", "id": "Motor Bertindak Sebagai Generator Saat Mengerem." },
    { "en": "Di Mana Ini Digunakan?", "id": "Mobil Listrik, Hibrida, Dan Kereta Api." },
    { "en": "Tujuannya?", "id": "Meningkatkan Efisiensi Energi." },
    { "en": "Apakah Induksi Elektromagnetik Terjadi Di Alam?", "id": "Ya, Sangat Umum." },
    { "en": "Contohnya?", "id": "Medan Magnet Bumi, Badai Matahari." },
    { "en": "Bagaimana Ikan Hiu Mendeteksi Mangsa?", "id": "Mendeteksi Medan Listrik Lemah Dari Otot." },
    { "en": "Organ Sensornya Disebut Apa?", "id": "Ampullae of Lorenzini." },
    { "en": "Apa Itu 'Magnetic Stripe'?", "id": "Jalur Magnetik Di Kartu Kredit." },
    { "en": "Bagaimana Data Ditulis?", "id": "Dengan Mengatur Arah Partikel Magnetik Kecil." },
    { "en": "Bagaimana Data Dibaca?", "id": "Gerakan Melewati 'Head' Menginduksi Tegangan." },
    { "en": "Apa Itu 'Tape Degausser'?", "id": "Alat Untuk Menghapus Data Di Pita Magnetik." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Menggunakan Medan AC Kuat Untuk Mengacak Partikel." },
    { "en": "Apa Itu 'Linear Variable Differential Transformer' (LVDT)?", "id": "Sensor Untuk Mengukur Posisi Linear." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Gerakan Inti Mengubah Kopling Antar Kumparan." },
    { "en": "LVDT Adalah Sensor Yang Sangat Akurat?", "id": "Ya, Dan Sangat Andal." },
    { "en": "Apa Itu 'Synchro'?", "id": "Transformator Berputar Untuk Mengukur Sudut." },
    { "en": "Apa Itu 'Resolver'?", "id": "Mirip Dengan 'Synchro', Menghasilkan Output Sinus/Kosinus." },
    { "en": "Di Mana Keduanya Digunakan?", "id": "Sistem Kontrol Pesawat Dan Robotika." },
    { "en": "Apa Itu 'Fluxgate Compass'?", "id": "Kompas Elektronik Yang Sangat Sensitif." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Mengukur Efek Medan Magnet Bumi Pada Inti." },
    { "en": "Apa Itu 'Induction Cooktop'?", "id": "Kompor Induksi." },
    { "en": "Mengapa Permukaan Kompornya Tidak Panas?", "id": "Karena Pemanasan Terjadi Langsung Di Panci." },
    { "en": "Panci Jenis Apa Yang Dibutuhkan?", "id": "Panci Dengan Dasar Feromagnetik (Besi)." },
    { "en": "Apakah Panci Aluminium Bisa Digunakan?", "id": "Tidak, Karena Aluminium Bukan Feromagnetik." },
    { "en": "Apa Itu 'Magnetic Stirrer'?", "id": "Pengaduk Magnetik Di Laboratorium." },
    { "en": "Apa Itu Magnetorheological Fluid?", "id": "Cairan Yang Mengental Saat Terkena Medan Magnet." },
    { "en": "Aplikasinya?", "id": "Suspensi Mobil Adaptif, Kopling." },
    { "en": "Apa Itu 'Welding Transformer'?", "id": "Trafo Untuk Mesin Las." },
    { "en": "Karakteristiknya?", "id": "Menghasilkan Tegangan Sangat Rendah Dan Arus Sangat Tinggi." },
    { "en": "Apa Itu 'Plasma'?", "id": "Keadaan Materi Keempat, Gas Terionisasi." },
    { "en": "Bagaimana Medan Magnet Mempengaruhi Plasma?", "id": "Bisa Mengurung Dan Mengontrol Plasma." },
    { "en": "Di Mana Ini Penting?", "id": "Dalam Penelitian Reaktor Fusi Nuklir." },
    { "en": "Reaktor Fusi Disebut Juga Apa?", "id": "Tokamak." },
    { "en": "Apa Itu 'Magnetic Bottle'?", "id": "Konfigurasi Medan Untuk Menjebak Partikel Bermuatan." },
    { "en": "Apa Itu Sabuk Van Allen?", "id": "Contoh Alami Dari 'Magnetic Bottle'." },
    { "en": "Apa Itu 'Cathode Ray Tube' (CRT)?", "id": "Tabung Gambar Di TV Dan Monitor Lama." },
    { "en": "Bagaimana Gambar Dibuat?", "id": "Berkas Elektron Dibelokkan Oleh Medan Magnet." },
    { "en": "Kumparan Pembelok (Deflection Yoke) Menggunakan Prinsip Apa?", "id": "Elektromagnetisme." },
    { "en": "Apa Itu 'Degaussing Coil'?", "id": "Kumparan Untuk Menghilangkan Magnetisme Sisa Di CRT." },
    { "en": "Kapan Ini Diaktifkan?", "id": "Setiap Kali TV Dinyalakan." },
    { "en": "Dampaknya Apa Jika CRT Termagnetisasi?", "id": "Warna Menjadi Tidak Murni." },
    { "en": "Apa Itu 'Mass Spectrometer'?", "id": "Alat Untuk Mengukur Rasio Massa Terhadap Muatan." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Medan Magnet Membengkokkan Ion Dengan Laju Berbeda." },
    { "en": "Ion Lebih Berat Dibelokkan Bagaimana?", "id": "Dibelokkan Lebih Sedikit." },
    { "en": "Apa Itu 'Circuit Breaker'?", "id": "Saklar Pengaman Otomatis." },
    { "en": "Bagaimana 'Circuit Breaker' Bekerja?", "id": "Arus Berlebih Menciptakan Medan Magnet Untuk Memicu Saklar." },
    { "en": "Apa Itu 'Electromagnetic Flow Meter'?", "id": "Mengukur Aliran Cairan Konduktif." },
    { "en": "Bagaimana Caranya?", "id": "Mengukur GGL Induksi Pada Cairan Yang Bergerak." },
    { "en": "Apa Itu Gitar Listrik?", "id": "Menggunakan 'Pickup' Magnetik Untuk Menangkap Suara." },
    { "en": "Apa Itu 'Pickup Humbucker'?", "id": "Dua Kumparan Untuk Menghilangkan Derau 'Hum'." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Derau Diinduksi Sama Tapi Berlawanan Fasa." },
    { "en": "Apa Itu 'Electromagnetic Suspension'?", "id": "Suspensi Yang Menggunakan Elektromagnet." },
    { "en": "Di Mana Ini Digunakan?", "id": "Beberapa Mobil Mewah Dan Kereta Maglev." },
    { "en": "Apa Itu 'Magnetic Resonance'?", "id": "Penyerapan Energi Elektromagnetik Oleh Inti Atom." },
    { "en": "Ini Adalah Prinsip Dasar Dari Apa?", "id": "MRI Dan Spektroskopi NMR." },
    { "en": "Apa Itu Spektroskopi NMR?", "id": "Nuclear Magnetic Resonance, Untuk Analisis Kimia." },
    { "en": "Apa Itu Magnetisme Batuan?", "id": "Studi Tentang Sisa Magnetisme Di Batuan." },
    { "en": "Untuk Apa Ini Digunakan?", "id": "Mempelajari Sejarah Medan Magnet Bumi." },
    { "en": "Apa Bukti Pembalikan Kutub Magnet?", "id": "Pola Magnetik Di Dasar Laut." },
    { "en": "Apa Itu Dinamo?", "id": "Istilah Lama Untuk Generator DC." },
    { "en": "Apa Itu Alternator?", "id": "Generator AC." },
    { "en": "Di Mobil, Komponen Apa Yang Mengisi Aki?", "id": "Alternator." },
    { "en": "Output Alternator Diapakan?", "id": "Disearahkan Menjadi DC Untuk Mengisi Aki." },
    { "en": "Apa Itu Elektrodinamika?", "id": "Studi Tentang Medan Elektromagnetik Yang Berubah Waktu." },
    { "en": "Induksi Adalah Topik Sentral Di Dalamnya?", "id": "Ya, Benar Sekali." },
    { "en": "Apa Itu Kekekalan Fluks?", "id": "Dalam Konduktor Sempurna, Fluks Magnetik Konstan." },
    { "en": "Superkonduktor Adalah Konduktor Sempurna?", "id": "Ya, Mendemonstrasikan Kekekalan Fluks." },
    { "en": "Apa Kesimpulan Akhir Faraday?", "id": "Listrik Dan Magnet Saling Terkait Erat." },
    { "en": "Penemuannya Membuka Jalan Untuk Apa?", "id": "Seluruh Teknologi Listrik Modern." }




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
